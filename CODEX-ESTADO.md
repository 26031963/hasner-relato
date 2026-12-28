# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 22:41** · publicado em **27/12/2026 22:41** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 22:41 · sessao 16c9072356f7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir V1-V14, plantar mutantes e certificar a suite | onde: app/chamados/services/validacao.py:1257

## Decisões

- **D-1.** Classificação restrita à abertura da marcação e às respostas da página. `app/chamados/views_resolver.py:265,368`
- **D-2.** Reutilização de `_pode_validar_lote` com a guarda da Resolver. `app/chamados/views_resolver.py:294,302`
- **D-3.** Envelope assinado com usuário, recorte, pergunta, disputa, cartão, colaborador, instante e `resposta_vista`. `app/chamados/views_resolver.py:259`; `app/chamados/services/validacao.py:1212,1252`
- **D-4.** Validação integral pela disputa aberta eleita para o chamado, incluindo respostas destinadas a outros cartões dela. `app/chamados/services/validacao.py:1220,1227`; `app/chamados/views_cobrar.py:176,233`
- **D-5.** Executor comum para os itens confirmados, com classe A exigida na marcação da lista. `app/chamados/services/validacao.py:1257,1351`
- **D-6.** Reconferência da principal e da irmã sob a trava do plantio, com identificação das confirmações e materializações. `app/chamados/services/validacao.py:1328,1345,1393`
- **D-7.** Trilha `validou_lote_tela` compartilhada, com quantidades e resultados individuais. `app/chamados/views_cobrar.py:405,426`
- **D-8.** Reutilização de `RespostaParaTela`, `resposta_vista`, assinatura Django e autoridades do plantio. `app/chamados/views_resolver.py:9,22`; `app/chamados/services/validacao.py:1212,1277`
- **D-9.** Endereços fornecidos pela view, conservação de `contexto_volta`, prévias e atualização da lista. `app/chamados/views_resolver.py:286,390,467`; `app/templates/chamados/partials/_js_resolver.html:654,682`

## Encaixe com a F4

A BASE contém a leitura coerente da resposta lavrada em `app/chamados/services/resolver_lavrado.py:128,138,144`. A marcação compara essa leitura com a identidade da resposta corrente. `app/chamados/views_resolver.py:275`

A rota nova entra no reconhecimento dos avisos por ato da F4. `app/chamados/services/lista_resolver_lavrada.py:296,305`; `app/chamados/signals.py:424`

## RED-CERTO

Os testes foram escritos. As quedas na BASE abaixo são previstas por leitura estática. A execução dos REDs e dos mutantes está **[nao verificado]**. [nao verificado]

Todos os testes estão em `app/chamados/tests/test_resolver_validacao_lote.py`.

| RED | Asserção e queda prevista na BASE | Defeito a plantar |
|---|---|---|
| V1 | Botão presente sem chamada ao classificador. `:79` | `marcando = pode_marcar and request.GET.get('marcar') == '1'` → `marcando = pode_marcar`. `views_resolver.py:368` |
| V2 | DP exclusiva recebe 403, ausência de acesso Resolver recebe 404 e supervisão valida. `:83` | `_fora = recusa_de_area(request.user, departamento='supervisao')` → `_fora = None`. `views_cobrar.py:368` |
| V3 | Três respostas validadas, três identidades aceitas, baixa da lista, pílulas e trilha. `:109` | `for ref in refs:` → `for ref in refs[:1]:`. `services/validacao.py:1296` |
| V4 | Somente A da página aparece e pode ser executada. `:124` | `confirmados = {pk: identidade for pk, identidade in itens if str(pk) in escolhidas}` → `confirmados = {p.pk: validacao.identidade_confirmada(RespostaParaTela(p)) for p in PerguntaDisputa.objects.filter(pk__in=escolhidas)}`. `views_resolver.py:307` |
| V5 | Resposta alterada durante a aquisição da trava é recusada, outras duas seguem. `:146` | `_recusa_confirmacao(request, perg, confirmados, chamado)` → `_recusa_confirmacao(request, achadas[ref], confirmados, chamado)`. `services/validacao.py:1338` |
| V6 | Envelope adulterado recusado e texto distinto com instante igual recusado. `:162` | Remover `resposta_vista(tela)` da lista retornada por `identidade_confirmada`. `services/validacao.py:1216` |
| V7 | Duas respostas fora de A são validadas pela porta integral, inclusive outro destino. `:215` | `if chamado is None and classe_do_lote(perg)[0] != LOTE_A:` → `if classe_do_lote(perg)[0] != LOTE_A:`. `services/validacao.py:1351` |
| V8 | Disputa fechada, desvinculada ou alheia recebe recusa. Confirmação indevida de implausibilidade recebe o motivo da porta. `:224,233,246` | Trocar `d = _disputa_do_chamado(chamado)` por `d = DisputaSupervisao.objects.filter(chamado_id=chamado.pk).first()` ou por `d = DisputaSupervisao.objects.filter(colaborador_id=chamado.colaborador_id, fechada_em__isnull=True).first()`. Para implausibilidade, remover os dois `request.POST.pop(...)`. `services/validacao.py:1223,1356` |
| V9 | Resposta nova após a prévia permanece sem validação. `:268` | Substituir a seleção assinada por `confirmados = {p.pk: validacao.identidade_confirmada(RespostaParaTela(p)) for p in validacao.pendentes_inline(validacao.disputa_do_inline(chamado))}` no integral. `views_resolver.py:307` |
| V10 | As duas metades confirmadas gravam e contam como aceitas. `:293` | Remover `if ref in pelo_par: validadas += 1; continue`. `services/validacao.py:1297` |
| V11 | Irmã fora da seleção impede o ato dependente. `:300` | `if recusa or (chamado is None and classe_do_lote(q)[0] != LOTE_A):` → `if chamado is None and classe_do_lote(q)[0] != LOTE_A:`. `services/validacao.py:1346` |
| V12 | Irmã alterada após prévia impede o par. `:306` | `recusa = _recusa_confirmacao(request, q, confirmados, chamado)` → `recusa = None if q.pk in confirmados else 'Resposta fora da confirmação.'`. `services/validacao.py:1345` |
| V13 | Recusa do escritor conserva motivo e contagem pelo carimbo, incluindo caso real de paridade. `:173,313` | `if validada:` → `if True:` e `if resultado.get('tipo') != 'sucesso':` → `if False:`. `services/validacao.py:1381,1384` |
| V14 | Aviso presente ao término de cada ato real, sem lavra integral no clique. `:183` | Retirar `'chamados:resolver_validar'` de `_PORTAS_RESOLVER` e emitir os avisos somente depois de `resultado = validacao.validar_lote_classe_a(...)`. `services/lista_resolver_lavrada.py:296`; `views_resolver.py:308` |

## Teto

| Arquivo | Entradas | Retiradas |
|---|---:|---:|
| `app/chamados/services/validacao.py` | 110 | 10 |
| `app/chamados/views_resolver.py` | 81 | 4 |
| `app/chamados/views_cobrar.py` | 18 | 15 |
| `app/chamados/services/lista_resolver_lavrada.py` | 1 | 1 |
| `app/chamados/urls.py` | 1 | 0 |
| `app/templates/chamados/resolver.html` | 14 | 2 |
| `app/templates/chamados/partials/_resolver_pessoa.html` | 14 | 0 |
| `app/templates/chamados/partials/_js_resolver.html` | 49 | 0 |
| **Produto** | **288** | **32** |
| **Testes** | **324** | **0** | [nao verificado]

Contagem obtida pelo diff e pelo tamanho do arquivo novo. Produto com **320 linhas de alteração total** e testes com **324/400 linhas**. [nao verificado]

## Imports e leitores

- Imports de apresentação, assinatura e guardas em `app/chamados/views_resolver.py:9,12,22,24,27`.
- Imports locais de identidade, seletor da disputa e trava do plantio em `app/chamados/services/validacao.py:1212,1220,1234,1277`.
- Extração dos leitores e da trilha compartilhada em `app/chamados/views_cobrar.py:176,405`.

Os testes vizinhos permanecem com suas expectativas originais. A Central e a IA conservam suas chamadas legadas ao executor. `app/chamados/views_cobrar.py:289,425`; `app/core/views_ia.py:145,186`

## Conferência pendente

HEAD conferido em `ae669b74f656690259d842c5dd0b15f57d0b7ee3`. Análise sintática Python por AST e `git diff --check` concluídos.

**[nao verificado]** Execução dos REDs, mutantes, testes vizinhos, suíte inteira, navegador, desempenho e import tardio contra o ar. [nao verificado]

LEI-AKITA: origem=app/chamados/services/validacao.py:1257 (BASE:1212), testemunha=app/chamados/services/lista_resolver_lavrada.py:305, RED=V1-V14, quem-mais-le=fila antiga/fio/IA, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:34 · sessao f5364b46f8f6 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | bloqueios confirmados 3 de 4 | perguntas de lei 1 | produto 7, testes 3 | proximo: construir volta 1 | onde: app/folha/management/commands/regerar_txt_dominio.py:92

## 1. Os quatro bloqueios

### B1 — Lista mensal diferente do arquivo. CONFIRMADO.

A sequência é possível pelas portas existentes:

1. O comando trava a empresa. `app/folha/management/commands/regerar_txt_dominio.py:65-70`
2. O classificador consulta os fechamentos e guarda o código Domínio 127 no item. `app/folha/export.py:922-928,978`
3. A edição do cadastro pode trocar o código para 456, travando o colaborador. `app/colaboradores/views.py:1575-1584`, `app/colaboradores/services/colaborador.py:72-91,152-162`
4. O montador consulta novamente os fechamentos, lê 456 e emite a linha. `app/folha/export.py:844-857`
5. O escritor guarda 127 na lista e 456 no arquivo. `app/folha/management/commands/regerar_txt_dominio.py:131-133`, `app/folha/models.py:224-240`

Isso viola a obrigação de guardar o código e a empresa usados na emissão. `app/docs/CORTES.md:2216`

**Cura na origem:** materializar uma única leitura dos fechamentos com seus colaboradores e entregar os mesmos objetos ao classificador e ao montador. Preservar a ordenação e os filtros existentes. `app/folha/export.py:844-857,922-928`, `app/ponto/models.py:489`

Quem mais faz essas leituras:

| Chamador | Situação | Onde |
|---|---|---|
| Tela mensal | Já compartilha os objetos | `app/folha/views.py:258-269,311,365` |
| Comando | Duas leituras | `app/folha/management/commands/regerar_txt_dominio.py:92-93` |
| PDF de validação | Duas leituras | `app/folha/validacao_pdf.py:65-73` |
| Vigia do TXT | Duas leituras | `app/folha/services/vigia_txt.py:231-232` |
| Simulação pelo gravado | Duas leituras e outra para os retidos | `app/folha/management/commands/simular_folha.py:64-88,120-134,153` |
| Montagem sem argumentos | Duas leituras internamente | `app/folha/export.py:842-851` |

A prévia mensal atual consulta o classificador, mas constrói um informativo de dias e motivos. A gaveta de rescisão atual ainda apresenta a posição do espelho. `app/folha/previa.py:45-105`, `app/folha/views_rescisao.py:53-58`

A simulação pelo lido e o comando de materialização do passivo já fornecem os fechamentos em mãos. `app/folha/management/commands/simular_folha.py:129-134`, `app/chamados/management/commands/materializar_passivo_validado.py:291-293`

### B2 — Lista posterior transforma incerteza em ausência. CONFIRMADO.

- Uma pessoa pode participar do mensal sem produzir linha. `app/folha/tests/test_lista_do_mensal.py:31,119-133`
- Depois do desligamento, o classificador a exclui. Os bytes podem permanecer idênticos. `app/folha/export.py:1004-1009`
- O comando completa o registro legado com a seleção atual e a origem `comando`. `app/folha/management/commands/regerar_txt_dominio.py:122-125`, `app/folha/models.py:233-245`
- `_mensais` olha a existência da lista e da pessoa, ignorando a origem. A falsa ausência elimina a exigência de confirmação. `app/folha/services/rescisao_veredito.py:34-38,85-99`

O contrato x₂, seção **O que barra**, responde expressamente ao caso da pessoa desligada entre as duas gerações. A incerteza do arquivo antigo permanece, conforme `app/docs/CORTES.md:2216`.

| Origem da lista | Pessoa presente | Pessoa ausente |
|---|---|---|
| `geracao` | Participação registrada | Ausência comprovada |
| `comando` posterior | Participação reconhecida pelo contrato | Desconhecido |
| Sem lista | Desconhecido | Desconhecido |

Fontes da distinção: `app/folha/models.py:134-141,228-245`, `app/docs/CORTES.md:2216`, contrato x₂ fornecido.

O único leitor funcional encontrado da tabela nova é `_mensais`. O comando consulta o carimbo para decidir se completa a lista. `app/folha/services/rescisao_veredito.py:25-38`, `app/folha/management/commands/regerar_txt_dominio.py:123`

### B3 — HE autorizada desaparece do informativo. CONFIRMADO.

1. A porta grava a autorização e agenda o recálculo após o ato. `app/ponto/portas/he.py:232-250`
2. A autorização pode permanecer gravada enquanto o recálculo está pendente ou falhou. `app/ponto/services/fechamento.py:2408-2430`
3. O comando de lavratura, na exportada, chama `retratar_exportada`. `app/ponto/management/commands/lavrar_dias_pagos.py:117-128`
4. O retrato atualiza os minutos da grade, a origem e `lavrado_em`, preservando as rubricas diárias de dinheiro. `app/ponto/services/dia_pago.py:551-557,604-611`
5. `_he_de_fora` considera suficiente o carimbo posterior à autorização. `app/folha/services/rescisao_txt.py:33-40`

**A prova monetária** está nas rubricas do `DiaPago` da versão motor, do colaborador e do dia correspondente:

- HE50 e HE100, lidas por `rubricas_do_dia`, sem somar novamente os subconjuntos noturno e feriado. `app/ponto/services/dia_pago.py:917-940,994-1021`
- Folga trabalhada, quando for essa a rubrica que contém a hora autorizada. `app/ponto/services/dia_pago.py:951-961`, `app/folha/export.py:457-463`

O carimbo também é atualizado pela apuração isolada de furo. Acrescentar somente um teste de `evento_origem` seria insuficiente. `app/ponto/services/dia_pago.py:738-750`

A quantidade lavrada precisa sustentar a incorporação da HE. Uma HE anterior de outra origem, mesmo com minutos suficientes, não prova por si só a incorporação dessa autorização. O modelo guarda totais diários e a decisão guarda a fotografia dos minutos autorizados. Lastro individual ligando aqueles minutos à lavratura [nao verificado]. `app/ponto/models.py:333-385,1355-1368`

Quando a incorporação estiver incerta, conservar a informação dos minutos excluídos. A autoridade do dinheiro continua sendo a lavratura. `app/docs/LEIS.md:115`, `app/docs/CORTES.md:2214`

### B4 — Dois desligamentos na mesma competência. RISCO CONFIRMADO EM MEMÓRIA.

A leitura integral do contrato x₂, dos cortes e das leis dá estas respostas:

- Uma montagem e uma fonte para os números. `app/docs/LEIS.md:60,115`
- Identidade da pessoa pelo cadastro. `app/docs/LEIS.md:109`, `app/docs/CORTES.md:2216`
- Vigência por pessoa e desligamento, correção com motivo escrito. `app/docs/CORTES.md:2214-2215`

Sequência:

1. Desligar grava a data da saída. `app/colaboradores/services/desligamento.py:230`
2. Reativar volta a pessoa para ativa e limpa essa data. `app/colaboradores/services/desligamento.py:315-337`
3. Desligar novamente aceita outra data. `app/colaboradores/services/desligamento.py:57-99`
4. O veredito reconhece apenas o episódio da data atual. `app/folha/services/rescisao_veredito.py:72-76,109-118`
5. A montagem volta ao início da competência e soma os dias inclusive. `app/folha/services/rescisao_txt.py:50,97`, `app/ponto/services/dia_pago.py:869-874`

**O mensal:** a pessoa reativada pode voltar à seleção normal, pois o veto de rescisão olha a data de demissão atual. O classificador não consulta a tabela de rescisões. O contrato manda preservar esse comportamento. `app/folha/export.py:57-63,1004-1009`

**Aplicação do princípio 7b:** esta cópia possui os modelos e a leitura individual, mas ainda não possui escritor de arquivo de rescisão. As rotas existentes geram o PDF do espelho. O único produtor encontrado dos registros de rescisão é a preparação dos testes. `app/folha/models.py:261-289`, `app/folha/urls.py:13-19`, `app/folha/views_rescisao.py:90-104`, `app/folha/tests/test_rescisao_veredito.py:39-44`

B4 perde a condição de bloqueio por reprodução com produtor existente. B2 e B3 têm produtores reais dos estados que provocam os defeitos e contrariam entregas expressas do contrato. Nenhuma emissão indevida de rescisão em produção foi demonstrada. `CLAUDE.md:166-173`

### Pergunta de lei única

Para uma pessoa, na mesma competência, dois desligamentos em datas diferentes podem admitir duas rescisões vigentes. Em uma janela com corte fixo há de 28 a 31 datas distintas, e o banco limita a vigência por pessoa e data da saída. Frequência real [nao verificado]. `app/ponto/janelas.py:23-47`, `app/folha/models.py:286-289`

Exemplo com 60 minutos já incluídos na primeira rescisão e 30 minutos adicionais antes da segunda: o desenho atual permite emitir 60 e depois 90, totalizando 150 minutos em arquivos referentes a 90 minutos lavrados. `app/folha/services/rescisao_txt.py:50,97`, `app/ponto/services/dia_pago.py:869-874`

- **A. Recusar nova rescisão de outro episódio na mesma competência**, informando o arquivo anterior. Custo potencial de 30 minutos a acertar pelo DP.
- **B. Permitir uma segunda rescisão com recorte exclusivo após a primeira saída.** Custo de tratar os intervalos, alterações de datas e vigências, exigindo regra adicional aprovada.

A opção A é a guarda mais restritiva que pode ser construída para impedir os 60 minutos duplicados. A decisão definitiva sobre o tratamento desses episódios permanece [nao verificado]. `CLAUDE.md:166-173`, `app/docs/CORTES.md:2214`

## 2. Fila

- **NOVO_ em disco.** Confirmado. O comando grava o arquivo antes da operação transacional da lista. O rollback do banco não desfaz essa escrita. Fila do comando mensal, cujo arquivo também serve à conferência em leitura. Consequência operacional em produção [nao verificado]. `app/folha/management/commands/regerar_txt_dominio.py:108-136`
- **Rubrica fora do catálogo homologado.** Fila da homologação da Folha, a conferir antes da emissão efetiva da rescisão. O mensal tem o crivo, enquanto a rescisão passa diretamente pela montagem e pela validação de layout. Exigência específica e ocorrência real na rescisão [nao verificado]. `app/folha/export.py:1123-1129,1185-1210`, `app/folha/services/rescisao_txt.py:115-125`

## 3. PEDIDO DA CONSTRUÇÃO

PAPEL: construir  
OBRA: TXT-RESCISAO-DOMINIO — fatia 1, volta 1 de 2  
APETITE: produto 7 arquivos, testes 3 arquivos, exclusivamente o recorte abaixo.   [nao verificado]
BASE: @H@  
COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: fotografia divergente no mensal, falso conhecimento retroativo, HE autorizada ainda sem dinheiro incorporado e proteção provisória contra segunda rescisão sobreposta. `app/folha/management/commands/regerar_txt_dominio.py:92-125`, `app/folha/services/rescisao_txt.py:33-40`, `app/folha/services/rescisao_veredito.py:72-99`

ARQUIVOS:

- `app/folha/export.py:807` — compartilhar a leitura dos fechamentos.
- `app/folha/management/commands/regerar_txt_dominio.py:92` — usar essa leitura.
- `app/folha/validacao_pdf.py:65` — usar essa leitura.
- `app/folha/services/vigia_txt.py:231` — usar essa leitura.
- `app/folha/management/commands/simular_folha.py:120` — compartilhar a leitura no ramo gravado, inclusive com os retidos.
- `app/folha/services/rescisao_veredito.py:34` — preservar a incerteza e recusar provisoriamente outro episódio sobreposto.
- `app/folha/services/rescisao_txt.py:33` — conferir a incorporação monetária da HE.
- `app/folha/tests/test_lista_do_mensal.py:153,231,251`.
- `app/folha/tests/test_rescisao_veredito.py:61,125`.
- `app/folha/tests/test_rescisao_txt.py:323`.

leitores:

- Tela mensal — `app/folha/views.py:268,311`.
- Comando, PDF, vigia e simulador — `app/folha/management/commands/regerar_txt_dominio.py:92`, `app/folha/validacao_pdf.py:65`, `app/folha/services/vigia_txt.py:231`, `app/folha/management/commands/simular_folha.py:133`.
- Veredito mensal por pessoa — `app/folha/services/rescisao_veredito.py:25-38`.
- Dinheiro diário — `app/ponto/services/dia_pago.py:917,994`.

escritores:

- Mensal e participantes — `app/folha/models.py:214-245`.
- Cadastro — `app/colaboradores/services/colaborador.py:152-162`.
- Decisão de HE — `app/ponto/portas/he.py:232-250`.
- Lavratura monetária e retrato — `app/ponto/services/dia_pago.py:147,478`.
- Futuro escritor de rescisão — previsto em `app/folha/models.py:261-289`.

decisoes:

- Preservar a fotografia originais de código, empresa e pessoa, inclusive participantes sem linha. `app/docs/CORTES.md:2216`.
- Ausência histórica incerta exige confirmação e motivo. `app/folha/services/rescisao_veredito.py:90-99`, contrato x₂.
- Conservar a HE autorizada sem incorporação comprovada. `app/docs/LEIS.md:115`, `app/docs/CORTES.md:2214`.
- Guarda provisória do B4 por pessoa, mês e ano, entre empresas, sem retirar a segunda via nem a correção do mesmo episódio. `app/folha/services/rescisao_veredito.py:72-76,109-114`.
- Preservar o campo E1 na cópia indicada e sua precedência. `app/folha/services/rescisao_veredito.py:66-70,149`.

RED:

1. **B1.** Regra escrita: lista e linha têm o cadastro da mesma leitura. Alterar código 127 para 456 entre classificação e montagem, pelo caminho do comando. Conferir linha literal, hash e participante. Repetir a prova nos leitores afetados. Defeito a plantar: `linhas, _ = montar_linhas_export(e, MES, ANO, itens=itens)` com releitura do gravado. `app/folha/management/commands/regerar_txt_dominio.py:93`, `app/folha/tests/test_lista_do_mensal.py:231-285`.

2. **B2.** Regra escrita: completar lista retrospectiva não comprova a ausência. Gerar mensal legado com participante sem linha, desligá-lo, completar pelo comando idêntico, exigir confirmação e motivo. Provar também ausência com origem `geracao` e presença com origem `comando`. Defeito a plantar: `'ausente' if not a.participou else` ignorando a origem. `app/folha/services/rescisao_veredito.py:36`, `app/folha/tests/test_lista_do_mensal.py:153`, `app/folha/tests/test_rescisao_veredito.py:61`.

3. **B3.** Regra escrita: autorização permanece no informativo até haver incorporação monetária demonstrada. Caso de 30 minutos, com outra rubrica emitível, autorização, retrato apenas da grade, HE preexistente e posterior lavratura monetária efetiva. Após mudar somente a grade, trocar a expectativa `{}` pela permanência dos 30 minutos, pois nenhuma rubrica da HE mudou. Defeito a plantar: `if linha is None or decisao.atualizada_em > linha.lavrado_em:`. `app/folha/services/rescisao_txt.py:35`, `app/folha/tests/test_rescisao_txt.py:323-347`.

4. **B4.** Regra provisória restritiva antes do escritor: uma primeira vigência sobreposta impede nova emissão de outro episódio. Criar o histórico inicial, exercer reativação e novo desligamento, conferir recusa explícita e preservação da correção do mesmo episódio. Provar também competência distinta. Defeito a plantar: `p.data_demissao == saida and p.substituido_por_id is None` como única pesquisa de vigência impeditiva. `app/folha/services/rescisao_veredito.py:75`, `app/folha/tests/test_rescisao_veredito.py:125`.

GUARDA: mesmo mensal, mesmas linhas na mesma ordem, mesmos bytes CRLF com terminador final, mesmo SHA-256, mesma seleção, nome e carimbo de aprovação. Preservar o teste literal do mensal. `app/folha/export.py:556-584`, `app/folha/tests/test_lista_do_mensal.py:31,113-117,212-229`.

perguntas de lei: 1 — disposição definitiva da segunda rescisão na mesma competência.

PROIBIDO: motor_calculo_v2, qualquer escrita em competência exportada além da lista legada já aprovada, py_compile, criar __pycache__, except que engula erro, afrouxar ou pular teste, relógio solto, import novo dentro de função, rodar suite ou migrate, commit, incluir os dois itens da fila, alterar a regra do mensal. [nao verificado]

ENTREGA: diff dos arquivos autorizados, REDs literais, defeitos plantados e restaurados, guarda mensal e censo dos chamadores. A decisão definitiva do B4 precede a abertura do escritor de rescisão. `CLAUDE.md:166-177`

**Limite da conferência:** leitura estática. A cópia fornecida não contém metadados Git acessíveis para conferir HEAD ou árvore limpa. Hash do checkout, execução dos REDs, igualdade de bytes em produção e frequência dos quatro casos [nao verificado].

## 27/12 22:29 · sessao 182c192cde78 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | produto no total da volta: 75 de 100 | testes 313 | quedas explicadas 25 de 34 | proximo: identificar os avisos divergentes e o SQL residual | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:567

As 34 quedas se dividem em **9 de A, 14 de B e 11 de C**. B e C têm conserto localizado. Em A, oito quedas têm o mecanismo identificado, mas falta identificar os avisos divergentes. A nona excede efetivamente o teto de consultas restantes. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333,567`

A cópia veio sem `.git`. A contagem parte do diff fornecido em x_2. HEAD e limpeza da árvore [nao verificado].

## 1. A — As nove quedas

`sql_sem_avisos` exige primeiro uma quantidade exata de INSERTs de aviso. Depois retira três comandos SQL por aviso. A primeira asserção interrompe oito dos nove testes antes de verificar o custo restante. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333`

A operação emitida pelo escritor tem esta forma, reconstruída pela chamada ORM em `app/chamados/services/lista_resolver_lavrada.py:381-386`.

```sql
SAVEPOINT ...;
INSERT INTO "chamados_avisoresolver" (...) VALUES (...)
    ON CONFLICT DO NOTHING;
RELEASE SAVEPOINT ...;
```

| Queda | Causa imediata | Onde |
|---|---|---|
| A1. `test_uma_entrada_por_chamado_1_furo` | 8 avisos, esperava 6 | `app/chamados/tests/test_e4b_c12_uma_entrada.py:50` |
| A2. `test_uma_entrada_por_chamado_3_furos` | 10 avisos, esperava 8 | `app/chamados/tests/test_e4b_c12_uma_entrada.py:53` |
| A3. `test_RED_lote_da_tranca_remove_periodo_avulso_no_chokepoint` | 8 avisos, esperava 6 | `app/chamados/tests/test_e4b_c4_orm.py:114` |
| A4. `test_gate_da_premissa_fecha_com_dia_e_celula` | 2 avisos, esperava 1 | `app/ponto/tests/test_selo_chokepoint_escrita.py:487` |
| A5. `test_o_gate_custa_constante_por_chamado_no_chokepoint` | 8 avisos, esperava 6 | `app/ponto/tests/test_selo_chokepoint_escrita.py:590` |
| A6. `test_registrar_batida_com_1_furo_vivo_que_ela_fecha` | 8 avisos, esperava 6 | `app/ponto/tests/test_selo_chokepoint_escrita.py:525` |
| A7. `test_registrar_batida_com_1_furo_vivo_que_fica` | 4 avisos, esperava 5 | `app/ponto/tests/test_selo_chokepoint_escrita.py:560` |
| A8. `test_registrar_batida_com_3_furos_vivos_que_ela_fecha` | 10 avisos, esperava 8 | `app/ponto/tests/test_selo_chokepoint_escrita.py:530` |
| A9. `test_registrar_batida_com_3_furos_vivos_que_ficam` | 226 SQL restantes, teto 225 | `app/ponto/tests/test_selo_chokepoint_escrita.py:567` |

### Quem emite os avisos

- Tipo 4, julgamento da célula. Pode ocorrer também na batida comum, sem furo aberto. `app/ponto/portas/celula.py:1750-1752,1805-1807`
- Tipo 5, nascimento do chamado. `app/chamados/signals.py:220`
- Tipo 6, transição de estado do chamado. `app/chamados/models.py:338-341`
- Tipo 8, alteração do espelho dos marcos faltantes. `app/ponto/management/commands/detectar_ausencias.py:563`
- Tipo 9, fechamento da disputa. `app/chamados/signals.py:141`
- Tipos 10, 11 e 12, nascimento e decisão da pergunta. `app/chamados/signals.py:301-307`, `app/chamados/models.py:5365`

Os INSERTs dos avisos excedentes e do aviso ausente não aparecem integralmente no rastro fornecido. Sua atribuição individual [nao verificado].

A mudança para `Signal` conserva a emissão síncrona e o INSERT na mesma tabela. O seletor de `sql_sem_avisos` continua reconhecendo a consulta. `app/chamados/services/avisos_resolver.py:7-11`, `app/chamados/signals.py:19`

A9 passou pela retirada dos dez tripletos. Há uma consulta acima do teto restante. A consulta exata, seu escritor e sua incidência sem furo [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:557,567`

### Conserto de A

- A1–A8. Conferir tipo, escopo, pessoa, dia e origem de cada aviso. Corrigir duplicidade ou omissão na porta emissora, se houver. Só corrigir a expectativa quando estiver provada a legitimidade do aviso. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333`
- A3 e A5. A primeira medição já abortou. As pernas avulsa e sem gate precisam da mesma conferência. `app/chamados/tests/test_e4b_c4_orm.py:114`, `app/ponto/tests/test_selo_chokepoint_escrita.py:583-593`
- A9. Capturar SQL integral e origem com `connection.execute_wrapper`. Comparar a mesma fixture, relógio e memo frio. Se for carga diferida, carregar o campo na consulta de origem. Identificação e preço dessa cura [nao verificado].

**Batida de chão.** O aval admite a gravação curta isolada na transação e manda medir a mediana de 200 batidas antes e depois, com aumento máximo de 20 ms. O rastro não contém essa medição. `app/docs/CORTES.md:2495`

A eliminação integral do custo SQL do aviso exigiria mudar o desenho da gravação síncrona com ponto de retorno próprio. `app/docs/CORTES.md:2495`

## 2. B — As 14 quedas

### Nove registros deslocados

O próprio contrato declara que a linha integra a identidade do sítio e que deslocamentos exigem revisão do registro `CORPO`. Os nove sítios conservam função e operação, sem alteração de decorador demonstrada pelo diff x_2. `app/chamados/tests/e4b_c12_ast.py:17-29`

| Queda | Sítio registrado → atual | Conserto |
|---|---|---|
| B1 | `transicionar` 231 → 232 | Atualizar registro de `_aplicar` |
| B2 | `_aplicar` 502 → 503 | Atualizar registro de `_gravar_estado` |
| B3 | `_gravar_estado` 337 → 338 | Atualizar registro de `save` |
| B4 | `reconciliar` 709 → 710 | Atualizar registro de `_gravar_estado` |
| B5 | `cancelar` 881 → 882 | Atualizar registro de `_gravar_estado` |
| B6 | `analisar` 901 → 902 | Atualizar registro de `_gravar_estado` |
| B7 | `reabrir` 1547 → 1548 | Atualizar registro de `_gravar_estado` |
| B8 | `encerrar` 1845 → 1846 | Atualizar registro de `_gravar_estado` |
| B9 | `encerrar_por_competencia_trancada` 1865 → 1866 | Atualizar registro de `_gravar_estado` |

As linhas atuais são de `app/chamados/models.py`. As antigas estão em `app/chamados/tests/e4b_c12_ast.py:20-28`.

B10. `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` acusa os mesmos nove sítios. A atualização de `CORPO` resolve a identidade corrente, conservando o manifesto, a base congelada e `EXCECOES` vazio. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`, `app/chamados/tests/e4b_c12_ast.py:30`

### Quatro quedas da catraca do dia do fato

| Queda | Caso | Onde |
|---|---|---|
| B11 | `test_escritor_grava_o_dia_do_juiz`, `_nascer` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:342` |
| B12 | `test_a_catraca_MORDE`, `gravar_dia_do_fato(p, data_evento)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |
| B13 | Mesmo teste, mutante `gravar_dia_do_fato(p, _dia_fato)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |
| B14 | Mesmo teste, mutante `setattr(cls, 'data_evento', data_evento)` | `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:445` |

A catraca interpreta a keyword `data_evento=` em `dict(...)` como escrita. A linha acusada guarda a fotografia anterior da pergunta para avisar a origem após a costura. `app/chamados/models.py:3637,3681`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126-136`

Conserto de uma linha, em `app/chamados/models.py:3637`.

```python
anterior = {'chamado_destino_id': ex.chamado_destino_id, 'colaborador_id': ex.colaborador_id, 'data_evento': ex.data_evento}
```

A escrita real permanece em `gravar_dia_do_fato`, na linha 3691. O RED de fotografia anterior já existe em `app/chamados/tests/test_e4_expand.py:391-421`.

## 3. C — As 11 quedas

| Queda | Caso | Onde |
|---|---|---|
| C1 | Escolha das 19h, avulsa | `app/ponto/tests/test_justificativa_entrada_c13.py:212` |
| C2 | Escolha das 19h, lote | `app/ponto/tests/test_justificativa_entrada_c13.py:212` |
| C3 | Formulário de 48h, avulsa | `app/ponto/tests/test_justificativa_entrada_c13.py:201` |
| C4 | Formulário de 48h, lote | `app/ponto/tests/test_justificativa_entrada_c13.py:201` |
| C5 | Resposta à justificativa pendente | `app/ponto/tests/test_justificativa_entrada_c13.py:223` |
| C6 | Célula ligada, dia canônico | `app/ponto/tests/test_justificativa_celula_c14.py:51` |
| C7 | Preservação da entrada vinculada | `app/ponto/tests/test_justificativa_celula_c14.py:81` |
| C8 | Cobrança sem célula | `app/ponto/tests/test_justificativa_celula_c14.py:68` |
| C9 | Entrada do turno aberto | `app/ponto/tests/test_dia_batida_leitores_c10.py:297` |
| C10 | Entrada pelo dia do turno | `app/ponto/tests/test_dia_batida_leitores_c10.py:291` |
| C11 | Anotação que destroca tipo | `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:220` |

C1–C10 compartilham o mesmo dublê `Chamado`. A porta de vínculo agora usa `atualizado_em` e `colaborador_id` para emitir o aviso 8 depois do save. Ambos existem no modelo ORM, com `atualizado_em` declarado `auto_now=True`. `app/ponto/tests/test_justificativa_entrada_c13.py:57-64`, `app/chamados/services/vinculos.py:82-92`, `app/chamados/models.py:53,83`

Conserto comum. Acrescentar ao dublê `colaborador_id = 7` e `atualizado_em = instante(DIA, 8)`. O segundo atributo faltante provocaria outra exceção após corrigir o primeiro. `app/ponto/tests/test_justificativa_entrada_c13.py:57,120`

C11. A função real `dias_do_salvamento` tem `criada=False` por padrão. O dublê exige o argumento. Corrigir a assinatura da lambda para `lambda b, *, criada=False:`. `app/ponto/turnos.py:3302-3306`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:84`

Os objetos e as chamadas desses caminhos produtivos estão conformes ao contrato real. `app/ponto/services/justificativa.py:106-124`, `app/ponto/registro_batida.py:387-392`

## 4. O preço

| Alteração | Produto adicional no diff da volta | Teste adicional | [nao verificado]
|---|---:|---:|
| Nove posições de `CORPO` | 0 | 9 |
| Literal `anterior`, models.py:3637 | 0¹ | 0 |
| Dois atributos do dublê C13 | 0 | 2 |
| Assinatura do dublê C15n | 0 | 1 |
| A1–A8, três substituições de expectativas, se justificadas | 0 | 0² |
| A9, cura na origem | [nao verificado] | [nao verificado] |
| RED adicional do aviso 8 na justificativa, `test_porta_vinculos.py:242` | 0 | 2 |

¹ A linha substituída já integra as 75 entradas do x_2.
² As três expectativas já integram linhas novas do x_2.

**Subtotal dos consertos comprovados: 75 linhas de produto e 325 de teste.** Com o RED adicional, 327 de teste. Restam 25 linhas de produto para A. Contagem derivada do x_2 fornecido, mais as alterações acima. [nao verificado]

As 313 entradas de teste atuais já excedem o teto de 220 em 93. Isso vai ao RELATO conforme x_1, item 4. O teto de produto permanece 100. O preço fechado de A [nao verificado]. [nao verificado]

## 5. Vizinhos fora dos três apps

Módulos identificados pela cobrança de escritores, identidade, consultas ou portas relacionadas. A execução individual dos 99 contratos [nao verificado].

- `core.tests.test_censo_escritas` — `app/core/tests/test_censo_escritas.py:182-253`
- `core.tests.test_contract_escritores_estado` — `app/core/tests/test_contract_escritores_estado.py:227`
- `core.tests.test_contract_trilha` — `app/core/tests/test_contract_trilha.py:62`
- `core.tests.test_contract_direcao_a16` — `app/core/tests/test_contract_direcao_a16.py:24`
- `core.tests.test_o20_contrato_julga_codigo` — `app/core/tests/test_o20_contrato_julga_codigo.py:66`
- `core.tests.test_tripwire_contagem_de_pendencia` — `app/core/tests/test_tripwire_contagem_de_pendencia.py:368`
- `core.tests.test_selo_performance` — `app/core/tests/test_selo_performance.py:406-414`
- `core.tests.test_expiracao_aberta_leitores` — `app/core/tests/test_expiracao_aberta_leitores.py:150`
- `api.tests.test_f2_teto_consultas_app` — `app/api/tests/test_f2_teto_consultas_app.py:54`
- `api.tests.test_rotulo_da_espera_no_app` — `app/api/tests/test_rotulo_da_espera_no_app.py:275`
- `api.tests.test_contract_mensageria_le_o_juiz` — `app/api/tests/test_contract_mensageria_le_o_juiz.py:52`
- `colaboradores.tests.test_situacional_um_montador` — `app/colaboradores/tests/test_situacional_um_montador.py:206`
- `folha.tests.test_dono_cadastral_do_dia` — `app/folha/tests/test_dono_cadastral_do_dia.py:958`
- `pautas.tests.test_atomicidade_contador` — `app/pautas/tests/test_atomicidade_contador.py:13-16`

## 6. Pedido ao construtor

**PAREI no preço.** As nove quedas de A ainda impedem fechar a lista de curas e garantir o teto de produto. O dado necessário é a sequência integral dos SQLs, com a identidade dos avisos, nos cenários de `app/ponto/tests/test_selo_chokepoint_escrita.py:496-593`.

Emitir agora um pedido de construção fechado exigiria assumir a legitimidade dos avisos divergentes e a origem do SQL excedente. Ambos [nao verificado].

## 27/12 22:28 · sessao bcd57bb7d399 · - · - · origem=Ronald (tmux)

A tem nove quedas. Oito são de expectativa exata sobre INSERT de aviso, e uma é de teto residual. `app/ponto/tests/test_selo_chokepoint_escrita.py:322-333,363,487,522,557,567`.

- Seis quedas por expectativa `n+5`: foram 8 e 10 INSERTs, contra 6 e 8 esperados. A comparação falha antes da retirada dos avisos. `app/ponto/tests/test_selo_chokepoint_escrita.py:522`.
- Uma por expectativa 1, com 2 INSERTs no fechamento isolado. `app/ponto/tests/test_selo_chokepoint_escrita.py:487`.
- Uma por expectativa 5, com 4 INSERTs no cenário em que um furo permanece. `app/ponto/tests/test_selo_chokepoint_escrita.py:557`.
- Uma com 226 consultas restantes, contra teto 225, após retirada dos dez tripletos de aviso. O SQL excedente, sua autoria e sua existência sem furo são [não verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:557,567`.

Cada aviso síncrono custa `SAVEPOINT`, `INSERT INTO "chamados_avisoresolver" ... ON CONFLICT DO NOTHING`, `RELEASE SAVEPOINT`. A mudança para `Signal` conserva essa escrita. `app/chamados/services/avisos_resolver.py:7-11`, `app/chamados/signals.py:19`, `app/chamados/services/lista_resolver_lavrada.py:371-386`.

Os tipos possíveis são 4 da célula julgada, 5 do chamado nascido, 6 da transição, 8 do espelho de marcos alterado, 9 da disputa fechada, 10 da pergunta criada e 11/12 do ato da pergunta. A identificação exata dos avisos excedentes e ausentes é [não verificado]. `app/ponto/portas/celula.py:1750-1752,1805-1807`, `app/chamados/signals.py:141,220,301-307`, `app/chamados/models.py:341,5365`, `app/ponto/management/commands/detectar_ausencias.py:563`.

O aviso de célula também pode existir na batida comum. A batida em si não recebe aviso de nascimento. `app/ponto/registro_batida.py:237-244`, `app/ponto/signals.py:168-171`, `app/chamados/tests/test_avisos_resolver_chamados.py:89-103`. O aval original admite a gravação curta isolada na transação e exige comparação de medianas de 200 batidas, com limite de aumento de 20 ms. `app/docs/CORTES.md:2495`. A medição de latência é [não verificado].

Corte provisório de teste de três linhas para as expectativas 2, `n+7` e 4 no caso de um furo, condicionado à identificação dos avisos e às pernas restantes dos mutantes. O preço do produto para a consulta residual permanece [não verificado]. Plantar RED da atribuição com `execute_wrapper`, preservar contagens exatas, tripletos, callbacks, comparação dos ramos reais/mutados e teto residual. A prova do SQL excedente antecede qualquer cura na origem. [nao verificado]

## 27/12 22:28 · sessao 855d9dc6c8ac · TXT-RESCISAO-DOMINIO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 2 | commit 6284adc57565861012a0aa4abae51a449ac755f7 | proximo: primeira volta de correcao | onde: app/folha/management/commands/regerar_txt_dominio.py:92

**Bloqueios**

1. **B1b — lista mensal pode divergir do arquivo.** O comando classifica, depois consulta novamente os fechamentos e os códigos dos colaboradores. Entre essas consultas, a edição do cadastro pode trocar o código de 127 para 456. O TXT leva 456 e a lista guarda 127. A edição trava o colaborador, enquanto o comando trava a empresa. Viola a fotografia exigida pelo contrato. `app/folha/management/commands/regerar_txt_dominio.py:69,92-93` · `app/folha/export.py:844-857,978` · `app/colaboradores/views.py:1575-1584` · `app/colaboradores/services/colaborador.py:72-91`.
   - RED: ampliar `test_codigo_e_empresa_sao_os_do_dia` para o comando, com edição entre classificação e montagem. O teste atual muda o cadastro depois da montagem. `app/folha/tests/test_lista_do_mensal.py:231-246`.

2. **B1d — lista retroativa transforma incerteza em ausência comprovada.** Gerar mensal legado com uma pessoa que entrou sem emitir linha; desligá-la; executar `regerar_txt_dominio --aplicar` com bytes idênticos; consultar sua rescisão. O comando completa a lista conforme a seleção atual. O veredito ignora a origem `comando`, declara ausência comprovada e pode liberar sem confirmação. Contraria o tratamento da incerteza do passado aprovado em x₃. `app/folha/management/commands/regerar_txt_dominio.py:122-125` · `app/folha/models.py:233-245` · `app/folha/services/rescisao_veredito.py:34-38,85-99`.
   - RED: combinar `test_comando_identico_completa_lista_legada` com R4, desligando a pessoa sem linhas antes de completar a lista. Esperar confirmação obrigatória. `app/folha/tests/test_lista_do_mensal.py:153` · `app/folha/tests/test_rescisao_veredito.py:61`.

3. **B1c — HE autorizada desaparece do informativo sem incorporação ao dinheiro lavrado.** Após autorização ainda pendente de recálculo, o comando `lavrar_dias_pagos`, numa competência exportada, pode atualizar somente a grade e o carimbo. `_he_de_fora` passa a considerar a HE incorporada. Havendo outra rubrica a lançar, a rescisão pode sair omitindo essa HE do registro do que ficou de fora. `app/ponto/portas/he.py:232-250` · `app/ponto/management/commands/lavrar_dias_pagos.py:125` · `app/ponto/services/dia_pago.py:551-557,604-611` · `app/folha/services/rescisao_txt.py:33-40`.
   - O próprio teste reproduz a condição e cobra a resposta errada, `{}`, após mudar somente a grade. A expectativa contratual de conservar a HE excluída falharia em `test_he_autorizada_ainda_nao_lavrada`. `app/folha/tests/test_rescisao_txt.py:323-344`.

4. **B1d/B1c — dois desligamentos na mesma competência podem repetir dinheiro.** Gerar rescisão, reativar a pessoa e desligá-la novamente com outra data na mesma competência. A segunda saída ganha outro episódio e soma novamente os dias anteriores já incluídos na primeira rescisão. A mesma sequência permite que uma correção da data da saída seja tratada como geração nova. `app/colaboradores/services/desligamento.py:230,315-337` · `app/folha/services/rescisao_veredito.py:72-76,109-127` · `app/folha/services/rescisao_txt.py:50,97` · `app/ponto/services/dia_pago.py:869-874`.
   - RED: ampliar R10 para duas saídas na mesma competência, com uma rubrica lavrada antes da primeira. O contrato não fecha o tratamento desse dinheiro sobreposto. Dúvida bloqueia pelo `CLAUDE.md:166-172`. `app/folha/tests/test_rescisao_veredito.py:125`.

**Fila**

- **B1b:** falha da lista desfaz o registro no banco, mas o comando já deixou o TXT `NOVO_` em disco. O teste de atomicidade cobre a tela e o escritor, faltando o comando. `app/folha/management/commands/regerar_txt_dominio.py:108-136` · `app/folha/tests/test_lista_do_mensal.py:190-210`.
- **B1c:** rubrica mapeada, numérica e fora do catálogo homologado passa na rescisão. O mensal a retém. O efeito na importação e a exigência específica de homologação na rescisão estão [nao verificado]. `app/folha/export.py:1123-1129,1185-1210` · `app/folha/services/rescisao_txt.py:115-125`.

**Demais conferências**

- **Mensal:** a montagem, a serialização e o hash permanecem os mesmos pelo diff. A tela registra a lista junto ao arquivo. O comando idêntico com lista conhecida preserva o registro. Igualdade em produção [nao verificado]. `app/folha/views.py:311,335,362-366` · `app/folha/models.py:214-245` · `app/folha/tests/test_lista_do_mensal.py:153-187,212-229`.
- **Exportada:** a única escrita nova em registro anterior completa os três campos da lista legada, expressamente autorizada. A migration acrescenta campos anuláveis e tabelas, preservando o acervo inclusive na reversão. `app/folha/models.py:242-245` · `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:24-105`.
- **Soma:** versão motor, linhas diárias, intervalo inclusivo, cobertura por grade/falta/turno fechado, recusa por buraco e arredondamento por parcela. DSR e banco ficam fora. `app/folha/services/rescisao_txt.py:71-119` · `app/ponto/services/dia_pago.py:836-874` · `app/ponto/services/fechamento.py:1233-1289`.
- **Resposta:** precedência da data de início, veto do mensal vigente, marca externa, confirmação por histórico/transferência registrada e saída parcial estão presentes. Correção exige motivo e episódio vigente. `app/folha/services/rescisao_veredito.py:41-52,66-127`.
- **Identidade:** mensal e rescisão cruzam por PK da pessoa, inclusive entre empresas. Código Domínio é usado na emissão. `app/folha/services/rescisao_veredito.py:25-38,72-76` · `app/folha/models.py:235-240`.
- **Trava:** empresas por PK, depois colaborador, releitura do cadastro e novo veredito dentro da transação do chamador. A leitura pública não contém escrita direta. `app/folha/services/rescisao_veredito.py:55-149`.
- **Testes:** há expectativas literais de linhas, bytes, motivos e identidade. A exceção relevante encontrada é a expectativa da HE do bloqueio 3. `app/folha/tests/test_lista_do_mensal.py:212-229` · `app/folha/tests/test_rescisao_txt.py:98-159,323-344`.

Leitura estática. Execução dos REDs, os 38 defeitos declarados, estado de produção e confirmação independente do hash do checkout [nao verificado].

## 27/12 22:28 · sessao 6f73a1c3be37 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e guardas, opus verificar E1 | onde: app/colaboradores/models.py:47

E1 construído na BASE indicada. [Entrega completa em r.md](/tmp/tmp.Tfrw7xiDqv/r.md), com as oito decisões, os nove testes, os mutantes literais, as consultas e a dependência para E2. [nao verificado]

| Inclusões | Linhas | Teto |
|---|---:|---:|
| Produção | 81 | 180 |
| Testes | 180 | 180 | [nao verificado]
| **Total** | **261** | **360** |

**Mutantes descritos para o Code**

- Aceitar data nula, trocar `>` por `>=` ou dispensar o corte na correção e competência anterior. `app/folha/services/rescisao_veredito.py:72-75`.
- Converter POST omitido em nulo ou usar o relógio como default. `app/colaboradores/views.py:631`.
- Retirar a permissão, a trilha estrita ou restaurar o `save()` integral. `app/colaboradores/views.py:600`, `app/colaboradores/services/estrutura.py:28,46-48`.
- Liberar o campo no admin. `app/colaboradores/admin.py:20`.
- Antecipar a leitura à trava ou aplicar o corte ao mensal. `app/folha/services/rescisao_veredito.py:139-153`, `app/folha/export.py:958`.

O leitor para E2 é `ler_data_inicio_rescisao`, definido em `app/folha/services/rescisao_veredito.py:55`.

AST e `git diff --check` conferidos. RED na BASE, morte dos mutantes, suíte, migrations e medições de consultas **[nao verificado]**. [nao verificado]

Juízes novos = 0. Escritores novos = 0. `app/core/portas.py:460`, `app/colaboradores/services/estrutura.py:32-49`.

## 27/12 22:27 · sessao 982d07858540 · - · - · origem=Ronald (tmux)

B: 14 quedas explicadas, com custo de 9 linhas novas de teste e nenhuma linha adicional no diff de produto. [nao verificado]

- Nove registros de `CORPO` deslocados em uma linha. O próprio contrato exige a revisão dessas posições, conservando os nove escritores nominais e a lista de exceções vazia (`app/chamados/tests/e4b_c12_ast.py:17-30,222-225`).
- A décima queda verifica os mesmos nove registros na árvore atual (`app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`). A base congelada e o manifesto permanecem válidos.
- As quatro restantes são provocadas por `dict(data_evento=ex.data_evento, ...)`, uma leitura que a catraca interpreta como escrita (`app/chamados/models.py:3637`, `app/chamados/tests/test_e1_v15_escritor_pelo_juiz.py:126-136`). Trocar por literal de dicionário mantém a fotografia anterior e preserva a cobrança do escritor real em `models.py:3691`. Essa linha já integra as 75 entradas de produto.
- O RED da fotografia anterior existe em `app/chamados/tests/test_e4_expand.py:391-421`, com a asserção do aviso da origem anterior.

Execução dos consertos e mutantes [nao verificado].

## 27/12 22:27 · sessao 9a3d5fbdacdf · - · - · origem=Ronald (tmux)

- C13: cinco quedas em `app/ponto/tests/test_justificativa_entrada_c13.py:192,205,216`. C14: três em `app/ponto/tests/test_justificativa_celula_c14.py:47,66,76`. C10: duas em `app/ponto/tests/test_dia_batida_leitores_c10.py:289,293`. Todas usam o mesmo dublê `Chamado` de C13:57.
- A porta passa a ler `atualizado_em` e `colaborador_id` para emitir o aviso 8 após o save. Ambos existem no modelo real (`app/chamados/services/vinculos.py:66,82-92`, `app/chamados/models.py:53,83`). O ORM entrega o chamado pelos caminhos de `app/ponto/services/justificativa.py:16-40,106-124`. O `auto_now` já é cobrado pelo teste ORM em `app/chamados/tests/test_porta_vinculos.py:237-242`.
- Conserto comum, duas linhas de teste em C13:57: `colaborador_id = 7` e `atualizado_em = instante(DIA, 8)`. A primeira previne a próxima exceção que surgiria após resolver a segunda. Os três conjuntos usam colaborador 7 (`C13:120`, `C14:14`, `C10:303`). [nao verificado]
- C15n: uma queda em `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:214-223`. A chamada produtiva de `dias_do_salvamento(batida)` é legítima para batida existente (`app/ponto/registro_batida.py:338-346,387-392`), pois `criada=False` é o padrão real (`app/ponto/turnos.py:3302-3306`). Uma linha de teste em C15n:84, acrescentando esse padrão à lambda.

Preço mínimo C: **0 produto, 3 teste**. Acrescentar duas linhas em `app/chamados/tests/test_porta_vinculos.py:242` para verificar `criado_em` do aviso 8 igual a `ch.atualizado_em` mata o mutante que suprime o aviso específico da justificativa. O aviso 2 já é cobrado pelos atos de retratar/restaurar/apagar em `app/chamados/tests/test_avisos_resolver_chamados.py:104-121`. Nenhum teste executado [nao verificado].

## 27/12 22:18 · sessao fe078bac0aac · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: A e B entregues na cópia | próximo: RED-CERTO, mutantes e verificação pela sessão | onde: app/api/views.py:1180

## A — Confirmação de leitura

**A1.** O GET grava os carimbos da fotografia, consulta a quantidade restante e renderiza a resposta dentro da mesma transação. Uma exceção durante a montagem provoca rollback. `app/api/views.py:1180-1193`

**A2.** As confirmações unitária e em lote constroem o JSON dentro de `transaction.atomic()`. O lote conserva o número efetivamente atualizado pelo escritor. `app/chamados/views.py:1253-1268`

**A3.** Os detalhes local e GLPI continuam utilizando o confirmador existente após a renderização. `app/chamados/views.py:249-254,307,587`

### REDs A

Todos os resultados de execução abaixo estão [nao verificado]. As quedas são previstas por inspeção.

| RED | Queda esperada na BASE | Mutante a plantar |
|---|---|---|
| A-R1 | M1 permanece carimbada após falha do renderizador. `test_chamado_interno_fatia2.py:235` | Trocar `with transaction.atomic():` por `if True:` no GET. `app/api/views.py:1180` |
| A-R2 | A fotografia já era protegida na BASE. O teste combinado com B-R4 falha pela ausência do número posterior. `test_chamado_interno_fatia2.py:248` | Retirar `pk__in=followup_ids` do escritor. Em mutação separada, retirar `**{campo + '__isnull': True}` do escritor canônico. `app/api/views.py:1182`, `app/chamados/services/nota.py:138` |
| A-R3 | A mensagem fica carimbada quando `JsonResponse` lança exceção. `test_chamado_interno_fatia2.py:283` | Trocar `with transaction.atomic():` por `if True:` na unitária. `app/chamados/views.py:1253` |
| A-R4 | A falha do JSON deixa o lote carimbado. `test_chamado_interno_fatia2.py:291` | Trocar `with transaction.atomic():` por `if True:` no lote. `app/chamados/views.py:1265` |

O teste de A-R2 também exige uma única chamada ao escritor, uma única renderização e preservação do primeiro carimbo após a repetição. `app/chamados/tests/test_chamado_interno_fatia2.py:248-281`

## B — Seleção, gaveta e número

- **B1.** O predicado compartilhado exige autoria DP/RH humana e carimbo nulo. A seleção parte do universo autorizado e conta chamados distintos, independentemente do estado. `app/chamados/services/pergunta_no_app.py:134-160`
- **B2.** Os cartões e as abas utilizam as mensagens previamente carregadas, avaliadas pelo mesmo predicado. `app/chamados/services/fio.py:621-625`, `app/chamados/views.py:696,739-740`
- **B3 e B4.** A gaveta apresenta primeiro todos os marcados. O histórico recebe os filtros de data, o limite de 50 e os chamados correntes com notas legadas. Ambos utilizam o destino local ou GLPI. `app/chamados/views_arquivar.py:209-224`, `app/templates/chamados/partials/_meus_arquivados.html:8-42`
- **B5.** O GET conserva a novidade da fotografia entregue e inclui `chamados_nao_lidos` calculado após o carimbo. `app/api/views.py:1117-1132,1180-1193`
- **B6 e B7.** Android 35 e PWA recebem a quantidade verdadeira. Os dois kernels entregam zero na chave legada e preservam o badge de perguntas. A projeção mantém a prioridade consumida pelo painel do colaborador. `app/api/painel_do_app.py:49-50`, `app/core/views.py:253-273`, `app/api/views.py:329-387`, `app/api/views_core.py:311-367`, `app/chamados/services/pergunta_no_app.py:160-171`

### REDs B

| RED | Queda esperada na BASE e teste | Mutante literal proposto | [nao verificado]
|---|---|---|
| B-R1 | Número diferente de 4. `app/chamados/tests/test_chamado_interno_fatia2.py:358` | Substituir a contagem de chamados pela contagem dos followups elegíveis. Separadamente, acrescentar `status_local__in=VIVOS`, substituir `chamados_do_colab(colab)` por `ChamadoColaborador.objects.all()` ou retirar `origem_mensagem_dp='pessoa'`. `app/chamados/services/pergunta_no_app.py:136-160` |
| B-R2 | Seção de marcados ausente. `app/chamados/tests/test_c3_meus_arquivados.py:73` | Aplicar os filtros `criado_em__date__gte` e `criado_em__date__lte` aos marcados, acrescentar `[:50]` à seleção superior ou retirar `.exclude(pk__in=[c.pk for c in marcados])` do histórico. `app/chamados/views_arquivar.py:209-224` |
| B-R3 | Número inicial e seção superior ausentes. `app/chamados/tests/test_chamado_interno_fatia2.py:372` | Trocar o seletor de destino da seção superior por `{% url 'chamados:detalhe_local' c.pk as detalhe %}`. Separadamente, acrescentar uma exclusão de `ENCERRADOS` à confirmação de leitura do detalhe. `app/templates/chamados/partials/_meus_arquivados.html:11`, `app/chamados/views.py:249-254` |
| B-R4 | `chamados_nao_lidos` ausente da resposta. `app/chamados/tests/test_chamado_interno_fatia2.py:248` | Mover a expressão `chamados_nao_lidos_do_colab(colab).count()` para antes do escritor ou retirar `pk__in=followup_ids`. Outra mutação consiste em atribuir o número a `resposta.data` após `resposta.render()`. `app/api/views.py:1180-1193` |
| B-R5 | O renderizador deixa de receber o número posterior esperado. `app/chamados/tests/test_chamado_interno_fatia2.py:301` | Trocar `with transaction.atomic():` por `if True:`. `app/api/views.py:1180` |
| B-R6 | Mensagens automáticas ou legadas recebem marcador. `app/chamados/tests/test_meu_atendimento_caracterizacao.py:94` | Trocar `fu.novo_colaborador` por `fu.autor_tipo == 'dp_rh' and not fu.lido_colaborador_em`. Separadamente, restaurar a supressão persistente por `chamLidos` após o primeiro POST bem-sucedido. `app/templates/chamados/partials/_card_atendimento.html:61`, `app/templates/chamados/meu_atendimento.html:170-191` |
| B-R7 | Ícone Chamados recebe zero e chaves legadas apresentam a conta anterior. `app/core/tests/test_dashboard_badge.py:83` | Trocar `numero=chamados` por `numero=avisos` ou `numero=0`. Restaurar `'chamados_nao_lidos': chamados_nao_lidos` nos kernels. `app/api/painel_do_app.py:50`, `app/api/views.py:372`, `app/api/views_core.py:354` |
| B-R8 | A autoria indeterminada entra na conta antiga. `app/core/tests/test_dashboard_badge.py:83` | Retirar `origem_mensagem_dp='pessoa'` do predicado ou substituir `chamados_nao_lidos_do_colab(colab).count()` por `0` na projeção. `app/chamados/services/pergunta_no_app.py:136,160` |

Execução dos REDs e morte dos mutantes [nao verificado].

### Controles

Os testes abrangem os seis módulos internos, titular alheio, titular gestor, consulta administrativa, pergunta vinculada a interno, repetição da leitura e preservação de carimbos antigos. `app/chamados/tests/test_chamado_interno_fatia2.py:167-202,248-281,358-444`

A gaveta tem uma comparação de quantidade de consultas com um e 53 chamados marcados. O custo efetivo está [nao verificado]. `app/chamados/tests/test_c3_meus_arquivados.py:85-108`

## Testes vizinhos alterados de propósito [nao verificado]

| Arquivo | Alteração autorizada pelo aval |
|---|---|
| `app/chamados/tests/test_chamado_interno_fatia2.py:77,235-445` | Autoria humana, confirmação transacional, alcance e supressão legada. “O carimbo do GET do app valer so para o que ele entregou.” |
| `app/chamados/tests/test_c3_meus_arquivados.py:73` | Marcados visíveis independentemente das datas e do limite do histórico. “Mostra em cima, marcados [...] de qualquer data.” |
| `app/chamados/tests/test_meu_atendimento_caracterizacao.py:86-117` | Segunda mensagem humana volta a marcar. “Mensagem nova em chamado ja visto na lista tambem marca.” |
| `app/chamados/tests/test_e3_app_orm.py:28-78` | Encerrados incluídos, conta verdadeira e apresentação legada suprimida. “O numero [...] e so o que a pessoa consegue achar e zerar.” |
| `app/core/tests/test_dashboard_badge.py:42-138` | Chamados e Avisos apresentam suas quantidades, com dois chamados e três perguntas. “O numero volta ao icone Chamados no app e na PWA.” |
| `app/core/tests/test_tela_do_colab_navegador_chromium.py:59-85,274` | Fotografia dos dublês com autoria humana, registros automáticos e legados. “Texto que o sistema escreve sozinho [...] nao conta.” |
| `app/api/tests/test_painel_do_app.py:145-158` | Número verdadeiro no painel 35 e supressão legada. “O numero volta ao icone Chamados no app.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74-110,141-188` | Extração AST da seleção compartilhada e equivalência dos kernels. “O numero conta as escritas depois do pouso.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:115-191` | Painel com quantidade verdadeira e contratos legados revistos. Mesmo aval do número alcançável. |
| `app/colaboradores/tests/ui_painel_fontes.py:31-35` | Atualização dos alvos literais dos mutantes de precedência, acompanhando as chaves legadas. |
| `app/core/tests/test_tripwire_contagem_de_pendencia.py:81,141,371-377` | Declaração de contagem por estado retirada e teto reduzido de 24 para 23, conforme a inclusão de encerrados e a regra do próprio selo. |

O alvo de autoria da E3 continua situado dentro de uma definição de função, compatível com seu instrumento de mutação. `app/chamados/services/pergunta_no_app.py:134-136`, `app/chamados/tests/e3_mutantes.py:89-90,181-192`

## Apetite

Contagem por `git diff --numstat`, com registro de A antes da construção de B.

| Parte | Produção entram | Produção saem | Testes entram | Testes saem | [nao verificado]
|---|---:|---:|---:|---:|
| A | 22/45 | 12 | 35/100 | 1 |
| B | 78/200 | 47 | 256/350 | 68 |
| Total | 100 | 59 | 291 | 69 |

## Conferência e entrega

- Análise sintática dos arquivos Python alterados, equivalência AST dos dois `api_me` e `git diff --check` conferidos por inspeção estática.
- A instalação local do DRF não estava disponível ao interpretador. O projeto declara a versão 3.17.1. A integração efetiva da renderização está [nao verificado]. `app/requirements.txt:14`
- Caso de origem em produção, consultas efetivas, RED antecedente, mutantes, navegador e suíte inteira [nao verificado]. [nao verificado]

**LEI-AKITA.** Origem em `app/chamados/services/pergunta_no_app.py:134-160`, testemunha em `app/chamados/services/janela_colab.py:49-53`, escritor em `app/chamados/services/nota.py:132-139`. Juízes novos = 0.

Próximo portão da sessão conforme `CLAUDE.md:150-177` e `app/docs/CORTES.md:2279-2281`.

## 27/12 22:18 · sessao 8e278cd6a88f · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED 54 e 71, mutante e suite | onde: app/chamados/services/resolver.py:82

- **D1.** `folha_paga=False` nasce em `casos_de_he`. Removido o laço de `montar_casos`. Um escritor para a marca da HE. (`resolver.py:80-82,168-169`)
- **D2.** Conferidos todos os campos consumidos por `_linha`. Nenhum outro campo obrigatório ausente. (`lista_resolver_lavrada.py:153-176`)
- **D3.** Procurei comparações do dicionário inteiro nos testes de Resolver, gaveta, lavra e reconstrução. Encontrei comparações de campos selecionados, sem necessidade de ajuste. (`test_resolver.py:279-281`, `test_resolver_lavrado.py:31-41`, `test_resolver_lista_autoridades.py:936-952`, `test_lista_resolver_lavrada.py:65-109`) [nao verificado]

**D2 — campos conferidos**

| Campo | Origem |
|---|---|
| `colab`, `posto`, `praca`, `chamado` | `_caso`, resolver.py:50-53 |
| `lado`, `motivo`, `dia`, `abertura` | `casos_de_he`, resolver.py:80 |
| `empresa_id`, `minutos`, `competencia_he` | `casos_de_he`, resolver.py:81 |
| `folha_paga` | `casos_de_he`, resolver.py:82 |
| `resposta_pergunta_id`, `resposta_em` | `preencher_resposta`, resolver.py:256-258 |
| `competencia` | `enriquecer_casos`, resolver_caso.py:433 |
| `pergunta_exibida_id` | `enriquecer_casos`, resolver_caso.py:430 |
| `frase_calculada`, `frase_origem`, `frase_ausencia_id` | `frase_do_caso`, resolver_caso.py:157-158 |
| `verbo`, `dia_do_fato` | Opcionais na HE, lidos por `.get`, lista_resolver_lavrada.py:161-162 |

**RED**

- 54 — queda na BASE demonstrada pelo anexo x_2 em `test_resolver_lavrado.py:311`.
- 71 — escrito com relógio congelado, retrato anterior à publicação e entrada da competência na virada local do dia. Exige os 35 minutos e a indicação de tabela atualizada. (`test_resolver_lavrado.py:653-663`)

**Defeito a plantar**

Antes, `resolver.py:81-82`:

```python
competencia_he=(recorte['mes'], recorte['ano']),
folha_paga=False)
```

Depois:

```python
competencia_he=(recorte['mes'], recorte['ano']))
```

Falha esperada nos testes 54 e 71: `KeyError: 'folha_paga'` em `lista_resolver_lavrada.py:165`. [nao verificado]

**Teto**

- Produção — 2/6 linhas inseridas.
- Teste — 12/12 linhas inseridas. [nao verificado]
- `git diff --check` sem erros.

RED 71, GREEN, mutante, suite e comportamento em produção [nao verificado]. Certificação pelo Code e opus. [nao verificado]

LEI-AKITA: origem=resolver.py:64-83, testemunha=lista_resolver_lavrada.py:165, RED=test_resolver_lavrado.py:302,653, quem-mais-le=resolver.py:182-184,296-298 e resolver_lavrado.py:98-99, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:15 · sessao 669a8bdb4363 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, verificador e opus final | onde: app/chamados/views.py:855

### Entrega na cópia

- Predicado de acesso compartilhado entre Central e Resolver. `app/chamados/views.py:53`, `app/chamados/views_resolver.py:42`.
- Pílula Resolver sem número, com empresa selecionada, lado correspondente e espera visível, junto ao Raio-X. `app/templates/chamados/painel_gestao.html:252,393`.
- Retorno integral pelos filtros efetivos dos parciais HTMX. O envelope acompanha motivo, lado, filtros e paginação, preservando a assinatura do recorte. `app/chamados/views_resolver.py:271,305,314`, `app/templates/chamados/resolver.html:40,109`.

### Matriz RED e mutantes

| RED | Teste e queda esperada na BASE | Mutante a plantar | [nao verificado]
|---|---|---|
| L1 | Pílula ausente para gestor autorizado. `app/chamados/tests/test_resolver.py:155` | Em `views.py:53`, substituir o predicado por `return _is_gestor(user)`. |
| L2 | Link ausente para os três verbos. `app/core/tests/test_setas_voltar_origem.py:143` | Em `painel_gestao.html:401`, substituir o mapeamento de lado por `lado: 'resolver'`. |
| L3 | Retorno pelos filtros do parcial ausente. `app/core/tests/test_setas_voltar_origem.py:156` | Em `painel_gestao.html:396`, substituir a leitura de `efetivos` por `location.search.slice(1)`. |
| L4 | Envelope perdido na troca de motivo. `app/chamados/tests/test_resolver.py:187` | Em `views_resolver.py:314`, substituir `{**filtros, **origem}` por `filtros`. |
| L5 | Envelope perdido após a troca de lado. `app/chamados/tests/test_resolver.py:210` | Em `core/respostas.py:89`, substituir `permitida = _destino_permitido(request, origem)` por `permitida = bool(origem)`. |
| L6 | Pílula ausente. `app/chamados/tests/test_resolver.py:166` | Em `views.py:855`, importar `resolver` no topo e acrescentar `resolver.fila({}, '', None, timezone.now(), user=request.user)` para obter uma contagem global. |

Execução dos REDs, mutantes e suíte inteira reservada ao Code e ao verificador, conforme `app/docs/CORTES.md:2939`. Resultados [nao verificado].

### Apetite

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 66 | 120 |
| Testes | 137 | 150 | [nao verificado]

Contagem por `git diff --numstat` dos seis arquivos alterados.

### Imports novos

Todos no topo dos módulos.

- `tem_acao`, `reverse` — `app/chamados/views.py:13,19`.
- `_pode_abrir_resolver`, `contexto_volta` — `app/chamados/views_resolver.py:25,31`.
- `patch`, auxiliares de URL e `Pagina` — `app/chamados/tests/test_resolver.py:3,24`.
- `ChamadoColaborador` — `app/core/tests/test_setas_voltar_origem.py:19`.

### Conferência

A, B e C preservados pelo envelope da casa, com validação do destino em `app/core/respostas.py:80-121`. Sintaxe Python conferida por AST e `git diff --check` sem achados. Navegador e sintaxe JavaScript por Node [nao verificado], executáveis indisponíveis na cópia.

LEI-AKITA: origem=app/templates/chamados/partials/_lista_chamados.html:2, testemunha=app/core/respostas.py:80, RED=L1-L6, quem-mais-le=Central/Resolver, juizes novos=0, padrao=Single Source of Truth

## 27/12 22:09 · sessao a1a3f169e917 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: despachar E1 e, depois, E2 com a guarda integral da prévia e do episódio efetivo | onde: app/folha/services/rescisao_veredito.py:109-149

A entrada travada do B1d existe. O escritor pode reutilizá-la. Há três encaixes que precisam constar dos pedidos: o cadastro da data de início, a repetição de um clique cujo veredito já passou a `ja_gerada` e a identificação de dois desligamentos efetivos com a mesma data civil. `app/colaboradores/models.py:40-175`, `app/folha/services/rescisao_veredito.py:72-76,109-149`, `app/colaboradores/services/desligamento.py:57-101,315-339`.

A cópia foi examinada pelo caminho fornecido. Ela não contém `.git`. A identidade do HEAD e o conteúdo da main `952cabf7b` estão [nao verificado].

## 1. E1 — Cadastro da data de início

| Pergunta | Resposta |
|---|---|
| Onde mora? | Em `Empresa`. Proponho `data_inicio_rescisao`, `DateField(null=True, blank=True)`. O campo ainda inexiste. `app/colaboradores/models.py:40-175`. |
| Quem vê o cadastro? | Usuário autenticado com `ver_cadastro`. `app/colaboradores/views.py:588-595`. |
| Quem edita? | Usuário com `editar_cadastro`, pela tela de inclusão e edição de empresa. `app/colaboradores/views.py:595-654`, `app/colaboradores/mixins.py:315-325`. |
| Qual tela? | `app/templates/colaboradores/empresa_form.html:12-59`. |
| Quem grava? | `criar_empresa` e `atualizar_empresa`, da porta de estrutura. `app/colaboradores/services/estrutura.py:17-32`, `app/core/portas.py:455-461`. |
| Qual trilha existe? | Esses dois escritores atualmente não registram autoria, antes e depois. A trilha do campo novo deve usar `evento`, com ator e modo estrito, na mesma transação. `app/colaboradores/services/estrutura.py:17-26`, `app/core/observ.py:94-155`. |
| Empresa sem data | Campo vazio no cadastro. Na rescisão, recusa `sem_data_inicio`. `app/folha/services/rescisao_veredito.py:68-83`. |
| Quem lê a data? | O veredito B1d exige a data explícita e a entrada travada exige um leitor aplicado à empresa relida. `app/folha/services/rescisao_veredito.py:55-57,135-149`. |

O dia de entrada da tela no ar será uma data civil cadastrada. A migration deve admitir nulo e preservar os cadastros existentes. O dia efetivo desse pouso está [nao verificado]. A ausência de data já tem resposta própria no veredito. `app/folha/services/rescisao_veredito.py:68-83`.

### Os dois cuidados do cadastro

**Sobrescrita concorrente.** `atualizar_empresa` faz `save()` da instância inteira. Um chamador com objeto antigo pode escrever por cima da data nova mesmo sem tê-la recebido como argumento. É necessário preservar campos omitidos e obter o valor anterior verdadeiro para a trilha. `app/colaboradores/services/estrutura.py:22-26`, `app/colaboradores/views.py:619-635`.

**Segunda porta pelo admin.** `EmpresaAdmin` deixa os campos editáveis por padrão, com exceção declarada para `regime_trabalhista`. O campo novo precisa ficar somente para leitura nessa porta. A gravação dos demais campos pelo admin também precisa preservar a data quando omitida. `app/colaboradores/admin.py:7-19`.

### Teto de tempo

O novo campo interfere exclusivamente na elegibilidade da rescisão individual, inclusive na competência anterior e na correção. A comparação é com a data da saída. `app/folha/services/rescisao_veredito.py:58-83`.

| Outros leitores do cadastro | Resposta que deve ser preservada |
|---|---|
| `app/ponto/janelas.py:48-84` | Corte e janela da competência. |
| `app/core/regua_cct.py:404-425` | Escolha entre piso legal e CCT. |
| `app/ponto/motor_calculo_v2.py:1622-1638` | Vigência e parâmetros da janela de HE. |
| `app/folha/export.py:1130-1158` | Retenção por HE no mensal. |
| `app/colaboradores/queries.py:78-87` | Universo de empresas visíveis e ativas. |
| `app/folha/export.py:57-63` | Destino mensal ou rescisório, H12. |

O censo de configuração enumera os campos atuais da empresa. O novo campo precisa entrar como `CONSUMIDO`, com seu leitor declarado e uma prova causal pelo veredito. `app/core/configuracao_efeito.py:201-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:93-123,230-263`.

## 2. E2 — A transação inteira

| Ordem | Ato | Porta existente ou trabalho necessário |
|---:|---|---|
| 1 | Abrir a transação | `transaction.atomic`, pelo escritor E2. Precedente em `app/folha/services/competencia_paga.py:93-113`. |
| 2 | Enumerar todas as empresas por PK | `_empresas`. `app/folha/services/rescisao_veredito.py:131-132`. |
| 3 | Travar todas, inclusive inativas e antigas | `travar_entrega`, já chamada pela entrada B1d. `app/folha/services/rescisao_veredito.py:137-143`, `app/folha/export.py:604-624`. |
| 4 | Travar a pessoa | `PerguntaDisputa.trava_na_ordem`. `app/folha/services/rescisao_veredito.py:144`, `app/chamados/models.py:3246-3256`. |
| 5 | Reler pessoa, empresa e catálogo | Entrada B1d, com rollback se o catálogo mudar durante a aquisição. `app/folha/services/rescisao_veredito.py:145-148`. |
| 6 | Reler permissão e escopo | Falta encaixar nessa entrada, antes do veredito: ator fresco, `tem_acao` e `get_colaboradores_visiveis`. `app/colaboradores/mixins.py:231-259,315-326`. |
| 7 | Reler data de início | Leitor E1, obrigatório na entrada travada. `app/folha/services/rescisao_veredito.py:149`. |
| 8 | Reler episódio, histórico, mensal, marca e veredito | `veredito_rescisao`. `app/folha/services/rescisao_veredito.py:55-128`. |
| 9 | Montar as linhas e exclusões | `montar_rescisao_txt`. `app/folha/services/rescisao_txt.py:44-125`. |
| 10 | Comparar a prévia mostrada | Falta P-7. O precedente de comparação sob transação está em `app/ponto/services/autorizacao_he_periodo.py:330-357`. |
| 11 | Gravar arquivo e participação | Modelos B1a disponíveis. Falta o escritor. `app/folha/models.py:261-289`. |
| 12 | Gravar trilha | `core.observ.evento`, estrito. `app/core/observ.py:94-155`. |
| 13 | Fechar a transação | Saída do mesmo `atomic`, depois da trilha. Precedente em `app/folha/services/competencia_paga.py:93-113`. |

A permissão precisa ser relida sobre uma instância nova do usuário. Há cache no objeto usado para determinar as competências do perfil, além da leitura de permissões nativas. `app/colaboradores/mixins.py:123-174,315-326`.

Os escritores concorrentes já conhecidos são o mensal da tela, o comando de regeração, a marca de paga fora e a edição cadastral da pessoa. `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136`, `app/folha/services/competencia_paga.py:93-137`, `app/colaboradores/services/colaborador.py:152-162`.

O E2 chama uma vez a entrada travada do B1d. A ordem de aquisição fica naquela função. O novo escritor mantém o `atomic` aberto até terminar a gravação. `app/folha/services/rescisao_veredito.py:135-149`.

## 3. O episódio

| Ato | Como a casa registra |
|---|---|
| Agendamento | Guarda data e motivo, conserva a situação anterior e registra histórico com `MARCA_AGENDAMENTO`. `app/colaboradores/services/desligamento.py:191-205`. |
| Somente data registrada | `com_estado_do_desligamento` distingue essa situação do agendamento e da efetivação. `app/colaboradores/services/desligamento.py:104-121`. |
| Efetivação | Grava situação desligada, fecha vínculo e cria histórico efetivo, cujo PK entra na trilha. `app/colaboradores/services/desligamento.py:230-232,260-266`. |
| Reativação | Limpa a data e o motivo, volta a ativo, registra histórico de reativação. `app/colaboradores/services/desligamento.py:315-339`. |

Hoje o B1a guarda `colaborador_id` e `data_demissao`, e o B1d usa esse par para encontrar a rescisão vigente. `app/folha/models.py:273-289`, `app/folha/services/rescisao_veredito.py:72-76`.

**Achado H1.** A porta permite uma nova demissão com a mesma data depois de reativar a pessoa. A unicidade atual e o critério de leitura confundiriam os dois episódios. A ocorrência desse caso em produção está [nao verificado]. `app/colaboradores/services/desligamento.py:57-101,315-339`, `app/folha/models.py:285-289`.

A solução técnica proposta é guardar também o PK do histórico efetivo, excluindo os agendamentos e respeitando a sequência de reativação. Há campo `criado_em` nesse histórico e o escritor da efetivação já fornece seu PK. `app/colaboradores/models.py:570-589`, `app/colaboradores/services/desligamento.py:24,260-266`.

Para registros antigos sem histórico efetivo identificável, preservar a identidade disponível por pessoa e data. A compatibilidade desse caso com o acervo real está [nao verificado].

## 4. Repetição e correção

O B1a já oferece conteúdo integral, autoria, data, quantidade de linhas, empresa, código, HE excluída, índices das linhas, motivo e vínculo de substituição. `app/folha/models.py:261-289`.

A sequência de troca está escrita no teste do B1a: [nao verificado]

1. Criar o novo participante com `substituido_por=antigo`.
2. Alterar o antigo para `substituido_por=novo`.
3. Limpar `substituido_por` do novo.
4. Confirmar a transação.

A restrição condicional impede dois vigentes em qualquer passo. O desenho comporta um intervalo interno sem vigente. O rollback restaura o anterior. `app/folha/tests/test_rescisao_esquema.py:82-96`, `app/folha/models.py:285-289`.

O mesmo desenho deve aplicar-se à identidade efetiva do episódio, com compatibilidade para os registros anteriores à nova coluna. A execução da prova de banco está [nao verificado].

## 5. Prévia que mudou — P-7

O clique deve transportar uma representação canônica da prévia mostrada, contendo:

- Pessoa, empresa, episódio, competência, código usado e recorte. `app/folha/services/rescisao_veredito.py:61-65,77-81`, `app/folha/services/rescisao_txt.py:50-60`.
- Linhas em ordem, HE excluída por dia, minutos e motivo, dias sem decisão, avisos e recusas. `app/folha/services/rescisao_txt.py:22-41,54-58,106-125`.
- Momento, possibilidade de gerar, motivos, exigência de confirmação e referências mensais pertinentes. `app/folha/services/rescisao_veredito.py:85-128`.
- Identificador da participação vigente mostrada, quando for correção. `app/folha/services/rescisao_veredito.py:72-76`.

A comparação deve ocorrer dentro de H2. Para o conteúdo literal, a casa dispõe de `conteudo_do_txt` e `hash_do_txt`. A comparação integral também precisa das exclusões e da situação. `app/folha/export.py:556-584`, `app/ponto/services/autorizacao_he_periodo.py:330-357`.

**Achado da repetição.** Ao encontrar vigente, o B1d devolve `ja_gerada` antes da montagem. Comparar literalmente esse retorno com a prévia final do primeiro clique faria o segundo clique idêntico ser recusado. `app/folha/services/rescisao_veredito.py:109-118`.

Além disso, o esquema atual guarda a HE excluída e os índices das linhas, porém não possui uma fotografia completa da situação e das exclusões mostradas. `app/folha/models.py:270-289`.

E2 deve guardar a representação canônica da emissão e a versão apresentada no clique. Assim, pode reconhecer uma repetição da mesma solicitação, recompor pela mesma autoridade sob trava e devolver o arquivo guardado quando a entrada continua equivalente. Se as linhas, exclusões ou situação mudarem, retorna a prévia atual com indicação de mudança, sem nova gravação. Essa é a implementação proposta de P-7 sobre `app/folha/services/rescisao_veredito.py:104-128,135-149`.

Se a permissão deixou de existir, a resposta é de acesso recusado. `app/colaboradores/mixins.py:315-340`.

## 6. O que fica para B1f

| B1f | E2 deixa pronto |
|---|---|
| Exibir parcial, final e já gerada | Veredito, montagem e fotografia guardada. `app/folha/services/rescisao_veredito.py:55-128`. |
| Gerar pela rota | Serviço que verifica permissão, P-7 e todas as recusas, inclusive chamada direta. `app/folha/views_rescisao.py:27-57`, `app/folha/urls.py:13-19`. |
| Download e segunda via | Conteúdo literal guardado, nome, autoria, data e participação vigente. `app/folha/models.py:261-289`. |
| Mostrar correção ao lado do anterior e aviso de retirada na Domínio | Cadeia de substituição e identificação do episódio. `app/folha/models.py:281-289`. |
| Tradução das linhas | Conteúdo e índices da pessoa, empresa usada. O tradutor atual precisa receber a pessoa identificada pelo cadastro. `app/folha/pdf_export.py:69-149`. |
| Decidir HE na gaveta | Exclusões por dia e minutos. B1f usa a porta existente. `app/folha/services/rescisao_txt.py:22-41`, `app/ponto/portas/he.py:178`. |
| Renomear atalho e título | Alteração reservada ao pouso do botão, no ponto atual `app/folha/views_gestao.py:127-133`, com navegador em `app/folha/tests/test_smoke_gestao_folha.py:548-551`. |

A remissão específica ao corte da rescisão, exigida pelo contrato para o fechamento da fatia 1, ainda está pendente ao lado do DINHEIRO item 3. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2215-2216`.

---

# 7. PEDIDOS PRONTOS

## E1 — Data de início da rescisão no cadastro

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1e, E1.

APETITE: uma passada, até 180 linhas de produção e 180 de teste, total máximo de 360 inclusões. Contar somente linhas que entram. Teto proposto nesta leitura [nao verificado]. A fatia inteira conserva suas duas voltas de correção, conforme x_1. [nao verificado]

BASE: @H@ (B1d aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1: contrato aprovado, que manda.  
x_2: pedido anterior B1e.  
x_3: emenda da prévia.  
x_4: decisões da sessão, especialmente decisão 3.  
x_5: entrega B1d, leitor obrigatório da data.  
x_6: modelo de forma.

CASO-DE-ORIGEM: competências 10 e 11 anteriores à data de início cadastrada → rescisão recusada pela data, sem gravar marca de paga; empresa sem data também recusa. `app/folha/services/rescisao_veredito.py:68-83`, `app/docs/LEIS.md:763`.

ARQUIVOS:

- `app/colaboradores/models.py:40-175`.
- `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py` (nova, número proposto).
- `app/colaboradores/views.py:595-654`.
- `app/templates/colaboradores/empresa_form.html:12-59`.
- `app/colaboradores/services/estrutura.py:17-32`.
- `app/colaboradores/admin.py:7-19`.
- `app/folha/services/rescisao_veredito.py:55-57,135-149`.
- `app/core/configuracao_efeito.py:201-236`.
- `app/core/tests/test_contract_configuracao_nao_mente.py:230-263`.
- `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py` (novo).

leitores:
- `app/folha/services/rescisao_veredito.py:55-83,135-149` — condição inicial e entrada travada que recebe o leitor obrigatório.
- `app/colaboradores/views.py:588-654` — cadastro pela tela.
- `app/ponto/janelas.py:48-84` — leitor da janela da competência.
- `app/core/regua_cct.py:404-425` — leitor da régua por empresa.
- `app/ponto/motor_calculo_v2.py:1622-1638`, `app/folha/export.py:1130-1158` — parâmetros próprios de HE.
- `app/colaboradores/queries.py:78-87` — universo das empresas.

escritores:
- `app/colaboradores/services/estrutura.py:17-32` — escritor único da empresa.
- `app/core/portas.py:455-461` — inscrição existente desse escritor.
- `app/colaboradores/views.py:631-653` — chamadores da criação e edição.
- `app/core/observ.py:94-155` — escritor único da trilha, com `estrito=True`.
- `app/colaboradores/admin.py:7-19` — porta administrativa que precisa impedir edição direta do novo campo.

decisoes:
- E1-1. Criar `Empresa.data_inicio_rescisao`, `DateField(null=True, blank=True)`, por migration própria em colaboradores. Preservar as empresas existentes. A data de pouso será cadastrada explicitamente. `app/colaboradores/models.py:40-175`, `app/colaboradores/migrations/0030_empresa_dia_inicio_competencia.py:8-17`, `app/docs/LEIS.md:64`.
- E1-2. Na tela da empresa, fornecer campo de data com a explicação de que, vazio, a empresa não gera TXT de rescisão. Exigir a permissão de edição cadastral existente. `app/colaboradores/views.py:595-654`, `app/templates/colaboradores/empresa_form.html:12-59`.
- E1-3. Data inválida recusa a gravação e reexibe o formulário. Chave omitida preserva o valor cadastrado. Vazio explícito grava nulo. Aceitar data civil válida. `app/colaboradores/views.py:619-629`, `app/core/tests/test_contract_form_nao_descarta.py:59-90`.
- E1-4. Gravar pela porta de estrutura, com ator autenticado na mudança do campo. Reler o anterior sob a trava existente da empresa, escrever apenas os campos recebidos, conservar a normalização cadastral e registrar antes/depois em ISO ou nulo. Trilha estrita na mesma transação. `app/colaboradores/services/estrutura.py:17-32`, `app/colaboradores/models.py:172-175`, `app/folha/export.py:604-624`, `app/core/observ.py:94-155`.
- E1-5. Preservar a assinatura dos chamadores anteriores da porta. Proteger o campo no admin e impedir sobrescrita por uma instância antiga que esteja editando outros campos. `app/colaboradores/admin.py:7-19`, `app/colaboradores/services/estrutura.py:22-26`, `app/ponto/management/commands/aplicar_janela_he_total.py:119`.
- E1-6. Disponibilizar `ler_data_inicio_rescisao(empresa)` para a entrada B1d, aplicado à empresa realmente relida. A leitura pública continua sem gravação e a travada continua exigindo leitor. `app/folha/services/rescisao_veredito.py:55-57,135-149`.
- E1-7. Data nula ou posterior à saída recusa antes dos demais critérios. Igual à saída satisfaz essa condição. Mesma regra para competência anterior e correção. `app/folha/services/rescisao_veredito.py:66-83`.
- E1-8. Declarar o campo como `CONSUMIDO`, família `folha/export`, com leitor real da rescisão. Atualizar os contadores literais de 45 para 46 consumidos e de 72 para 73 declarações. Provar causalmente o efeito pelo veredito. `app/core/configuracao_efeito.py:215-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:239-263`.

RED

Os esperados abaixo vêm do contrato x_1 e da decisão 3 de x_4.

| Teste | Esperado pela regra | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_inicio_nulo_e_anterior_ao_corte` | Nulo recusa. Saída 26/12 com início 27/12 recusa. Saída 27/12 satisfaz a condição inicial. `app/folha/services/rescisao_veredito.py:68-83`. | Aceitar nulo ou trocar `>` por `>=`. |
| `test_inicio_precede_anterior_e_correcao` | O corte inicial recusa também nesses dois atos. `app/folha/services/rescisao_veredito.py:77-83`. | Aplicar o corte apenas à primeira geração da competência atual. |
| `test_cadastro_valida_e_preserva_ausente` | Data válida persiste, inválida recusa, POST antigo conserva, vazio explícito limpa. `app/colaboradores/views.py:619-654`. | Usar o dia corrente como default ou converter chave ausente em nulo. |
| `test_empresa_inicio_permissao_e_trilha` | Sem `editar_cadastro`, nenhuma alteração. Com permissão, ator e valores exatos antes/depois. `app/colaboradores/mixins.py:315-340`, `app/core/observ.py:94-155`. | Retirar a guarda ou a trilha. |
| `test_falha_da_trilha_desfaz_data` | Falha na auditoria conserva a data anterior. `app/core/observ.py:94-110`. | Engolir a falha ou gravar fora do `atomic`. |
| `test_cadastro_antigo_nao_sobrescreve_inicio` | Objeto carregado antes de nova data, ao editar outro campo, conserva a data nova. `app/colaboradores/services/estrutura.py:22-26`. | Restaurar `save()` integral da instância antiga. |
| `test_admin_nao_edita_inicio` | Campo novo somente para leitura no admin e gravado pela tela própria. `app/colaboradores/admin.py:7-19`. | Retirar o campo do `readonly_fields`. |
| `test_leitor_real_sob_trava` | Data cadastrada, alterada antes da aquisição, é a data que decide. `app/folha/services/rescisao_veredito.py:135-149`. | Ler o objeto antigo antes da trava. |
| `test_inicio_nao_altera_mensal_e_regua` | Mesma janela, mesma régua, mesma seleção, mesmas linhas e hash mensais ao variar somente a data inicial. `app/ponto/janelas.py:48-84`, `app/folha/tests/test_lista_do_mensal.py:212-225,250-271`. | Usar a data rescisória para filtrar o mensal. |

GUARDA: configuração, formulário, admin, porta cadastral, B1d R8 e leitores indicados na seção 8. Datas e instantes explicitamente fixados.

JUNÇÃO: na cópia, a última migration de colaboradores é `0059_ligacao_conta`, logo `0060` é a numeração proposta. Conferir a ponta real 

[truncado em 20000 de 43973 caracteres]

## 27/12 22:06 · sessao 5f061d24be0b · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite | onde: app/chamados/tests/test_resolver_lavrado.py:285

- **D1.** Permissão criada na fixture do teste 52. Conferi os demais testes, que usam o superusuário de `test_resolver.py:48`, os motivos declarativos de `catalogo/modulos.py:206` e o catálogo de ausências em `ponto/catalogo/ausencias.py:269`. (`test_resolver_lavrado.py:290`)
- **D2.** Pílula identificada pelo rótulo HE, com expectativas `não medida` e `0`. (`test_resolver_lavrado.py:306,319`)
- **D3.** Ana e Bia distinguem os dois cenários concorrentes. Asserções preservadas. (`test_resolver_lavrado.py:471`)
- **D4.** A função de contagem mediu **77 na BASE**. São 72 anteriores, três do aviso na foto e dois da reversão por aviso de terceiro. Registrado 77. (`test_e4c_f5_duble_conforme.py:35`, `test_e4b_c4v7_memoria.py:441,510,511,524,525`)
- **D5.** As duas mudanças de `CLASSIFICAR` conferem com o censo real executado na BASE. (`core/tests/test_medida_turno_do_par.py:350,359`)

**Teto:** 0/0 linhas de produção e 14/30 linhas de teste, distribuídas em 10 + 2 + 2 nos três arquivos autorizados. [nao verificado]

**Mutantes a conferir:**

- 52 — trocar `return chamados` por `return linhas`. (`resolver_lavrado.py:74`)
- 53 — medir HE somente quando houver casos de HE. (`views_resolver.py:299`)
- 56 — retirar `agora=` da chamada a `DecisaoPergunta.composta`. (`resolver_lavrado.py:138`)

AST dos três arquivos e `git diff --check` conferidos. Suite e execução dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=resolver_lavrado.py:69, testemunha=views_resolver.py:140, RED=test_resolver_lavrado.py:285, quem-mais-le=core/tests/test_medida_turno_do_par.py:631, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:05 · sessao 3d4b60cf005d · - · - · origem=Ronald (tmux)

Achados para os pedidos:

- **E1:** o novo campo exige declaração de efeito pelo leitor da rescisão, incluindo os contadores de campos consumidos (45→46) e declarados (72→73). `app/core/configuracao_efeito.py:181-235`, `app/core/tests/test_contract_configuracao_nao_mente.py:39-97,239-261`.
- O escritor cadastral salva a instância inteira, permitindo sobrescrita por objeto antigo. Preservar a data quando omitida pelos demais chamadores. O Django admin precisa manter o campo somente para leitura. `app/colaboradores/services/estrutura.py:22-26`, `app/colaboradores/admin.py:7-19`.
- **E2:** declarar ambos os modelos rescisórios na família `folha/export` e estender o teste do escritor único. Novo módulo declarado precisa de inscrição de bolha. `app/core/portas.py:505-520`, `app/folha/tests/test_chokepoint_folha_gate.py:32-79`, `app/core/tests/test_selo_mapa_contrato.py:41-58`.
- A sequência segura de substituição está provada no teste existente, criando o sucessor provisoriamente substituído pelo anterior, invertendo o apontamento do anterior e liberando a vigência do sucessor. `app/folha/tests/test_rescisao_esquema.py:82-96`.
- Uma coluna adicional para guardar a prévia exige ajuste no teste de esquema e no teste que aplica e desfaz manualmente a migration 0015. `app/folha/tests/test_rescisao_esquema.py:56-80,137-200`.
- Precedente real de concorrência com conexões separadas e sincronização por evento. `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:16-24,34-59`.
- Os testes AST de formulário, desligamento e censo usam posições calculadas da fonte. Nenhuma âncora física rígida dos arquivos candidatos foi identificada na busca. `app/core/tests/test_contract_form_nao_descarta.py:59-90`, `app/core/tests/test_selo_leitores_de_desligamento.py:183-216`, `app/core/tests/test_censo_escritas.py:268,275`. Outras âncoras permanecem [nao verificado].

Execução, suíte, banco e produção [nao verificado]. Nenhum arquivo foi gravado. [nao verificado]

## 27/12 22:05 · sessao e8721d2f3bbc · - · - · origem=Ronald (tmux)

E2 está preparado para aproveitar `veredito_rescisao_travado`, com quatro encaixes técnicos a resolver. `app/folha/services/rescisao_veredito.py:135-149`.

- **Transação e permissão.** O escritor abre `transaction.atomic`, chama a entrada travada existente e confere a permissão sobre uma instância nova do usuário e o escopo da pessoa, depois da aquisição e releitura cadastral. A trilha usa `evento(..., estrito=True)` antes do commit. `app/folha/export.py:604-624`, `app/colaboradores/mixins.py:231-259,315-326`, `app/core/observ.py:94-155`.
- **P-7 e repetição.** A resposta `ja_gerada` atualmente termina sem montagem. Acrescentar à mesma autoridade a possibilidade de recompor a entrada original sob trava, preservando os vetos respectivos. Guardar a representação canônica da prévia e a versão que o clique pretende substituir, permitindo distinguir repetição idêntica de correção sobre versão vencida. `app/folha/services/rescisao_veredito.py:63-65,104-128`, `app/folha/models.py:261-289`.
- **Episódio.** O esquema atual usa pessoa e `data_demissao`. A porta permite nova demissão com a mesma data depois de reativar, deixando uma possível colisão dessa identidade. O histórico efetivo tem PK próprio, distingue o marcador de agendamento e registra a reativação. A ocorrência desse caso em produção está [nao verificado]. `app/folha/models.py:273-289`, `app/colaboradores/services/desligamento.py:57-121,191-205,230-232,260-266,315-339`.
- **Correção atômica.** Criar a nova participação inicialmente apontada para a antiga, mudar a antiga para apontar à nova e retirar o apontamento da nova. O banco mantém a restrição durante toda a troca. Esse procedimento já está provado no desenho do teste B1a, cuja execução não foi feita nesta leitura. `app/folha/tests/test_rescisao_esquema.py:82-96`.

Arquivos adicionais necessários para a guarda P-7 são o modelo, a migration aditiva correspondente e o teste que declara exatamente os campos. Registrar os dois novos escritores nas famílias e nas portas. `app/folha/models.py:261-289`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:23-69,109-139`, `app/folha/tests/test_rescisao_esquema.py:56-79,137-178`, `app/core/portas.py:73-79,505-520`.

Reaproveitar o precedente de duas conexões PostgreSQL sincronizadas por evento, presente em `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:17-59`.

Leitura feita sem gravação ou execução de testes. Resultados dos REDs, concorrência real, migrations em produção e código da main 952cabf7b [nao verificado].

## 27/12 22:04 · sessao a07ca3ecb1b3 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: resolver choque de fixtures e executar RED-CERTO pelo Code | onde: app/core/tests/test_painel_campo.py:55-63

## Entrega parcial — A CHAVE

Diff construído sobre a BASE `e83d56de4a6b8f0b07adcf6a75888f40e2f456f4`.

**Ap​​etite respeitado.** Entraram 391 linhas de produto e 720 de testes, dos limites respectivos de 400 e 800. O selo principal está em `app/core/tests/test_chave_contas.py:1`.

### Decisões tomadas

- Escritas de privilégio exigem `tem_acao(ator)` sem argumentos. Leitura mantém a autorização vigente. `app/core/views_usuarios.py:215`, `app/core/views_quadro.py:22`.
- Credenciais de conta superusuária são protegidas no escritor compartilhado, com releitura sob transação. `app/core/credenciais.py:53-68`.
- Cadastro ordinário preserva perfil, usuário associado e exigência de troca de senha vigentes. `app/colaboradores/services/colaborador.py:163-166`.
- User e Group receberam administradores próprios, com proteção por operação e campo. `app/core/admin.py:113-210`.
- O censo passou a identificar escritas explícitas de privilégios, inclusive M2M, flags e relações through. `app/core/censo_escritas.py:849-901`.

## Bloqueios

1. **Fixtures fora dos arquivos autorizados.** `app/core/tests/test_painel_campo.py:55-63` promove duas contas a superusuário e prepara a ligação usando o ator comum definido em `app/colaboradores/tests/test_ligacao_conta.py:39,58`. Há também POSTs de escrita reservada com esse ator em `app/core/tests/test_smoke_supervisao_campo.py:1561,1563,1567`. A incompatibilidade com a nova guarda é identificável no código. Falhas efetivas da suíte [nao verificado].

2. **RED 56 incompleto na tela de supervisores.** O contexto da tela é produzido por `app/core/views_painel_campo.py:108-116` e a gaveta oferece exclusão em `app/templates/core/partials/_supervisor_gaveta.html:42`. Ambos estão fora da lista autorizada. A proteção no servidor foi implementada em `app/colaboradores/services/estrutura.py:397-447`.

3. **Certificação pendente.** RED na BASE, mutantes executados, suíte inteira, comportamento efetivo do Django Admin, verificador e APROVA-DIFF [nao verificado]. [nao verificado]

4. **Caso JSP06.** Fixture sintética de Supervisão e DP com comparação das 33 ações escrita em `app/core/tests/test_chave_contas.py:636`. Igualdade dos 891 booleanos em produção [nao verificado].

## Mutantes a plantar pelo Code

Os trechos abaixo são as substituições propostas sobre a cura. Sua execução e mordida [nao verificado].

| RED | Sítio | Antes → depois |
|---|---|---|
| 01 | `views_usuarios.py:215` | `if not tem_acao(request.user):` → `if not tem_acao(request.user) and request.POST.get('acao') != 'add':` |
| 02 | Mesmo sítio | Substituir `'add'` por `'remove'` no mutante anterior. |
| 03 | `views_quadro.py:22` | `if not tem_acao(request.user):` → `if not tem_acao(request.user) and request.POST.get('valor') != '1':` |
| 04 | Mesmo sítio | Substituir `'1'` por `'0'`. |
| 05 | `views_usuarios.py:266` | `if not tem_acao(request.user):` → `if False:` |
| 06–08 | `views_usuarios.py:386` | A mesma guarda → `if not tem_acao(request.user) and request.POST.get('acao') != 'renomear':`, respectivamente `'toggle_ativo'` e `'excluir'`. |
| 09–10 | `views_usuarios.py:287,87` | `if not tem_acao(request.user):` → `if False:` em cada porta. |
| 11 | `views_usuarios.py:359` | `user = credenciais._travar_alvo(user.pk, request.user)` → `user = User.objects.select_for_update().get(pk=user.pk)` |
| 12–13 | `credenciais.py:229,242` | `user = _travar_alvo(user.pk, getattr(request, 'user', None))` → `user = User.objects.select_for_update().get(pk=user.pk)` |
| 14 | `credenciais.py:168` | `if not tem_acao(getattr(request, 'user', None)):` → `if False:` |
| 15 | `colaboradores/views.py:1601` | `if _cpf_trocou:` → `if False:` |
| 16–18 | `credenciais.py:84,102,120` | `u = _travar_alvo_colaborador(colaborador, request)` → `u = colaborador.usuario` |
| 19 | `credenciais.py:196` | `_travar_alvo_colaborador(colaborador, request)` → `pass` |
| 20–21 | `colaboradores/views.py:1818,1844` | Retirar a respectiva chamada a `_travar_alvo_colaborador`, substituindo por `pass`. |
| 22 | `services/desligamento.py:173` | `credenciais._travar_alvo_colaborador(dono, request)` → `pass`. O selo observa também a primeira escrita. |
| 23 | `services/desligamento.py:323` e `credenciais.py:142` | Retirar a conferência prévia e substituir `u = _travar_alvo_colaborador(colaborador, request)` por `u = colaborador.usuario` em `definir_acesso`. |
| 24 | `services/estrutura.py:414` | `_conferir_conta_protegida(usuario_id, ator)` → `pass` |
| 25, 27 | `services/estrutura.py:446` | `(usuario_id, substituta)` → `(substituta,)` |
| 26 | `services/estrutura.py:446,414` | `(usuario_id, substituta)` → `(usuario_id,)` e retirar a conferência da substituta em `ligar_conta`. |
| 28 | `views_supervisao_campo.py:231` | `estrutura._conferir_conta_protegida(conta, ator)` → `pass`. O teste observa também se o movimento de postos chegou a ser chamado. | [nao verificado]
| 29 | `admin.py:117` | `return tem_acao(request.user) and super().has_add_permission(request)` → `return super().has_add_permission(request)` |
| 30–33 | `admin.py:114,143-150` | Retirar, individualmente, `'groups'`, `'user_permissions'`, `'is_staff'` ou `'is_superuser'` de `campos_privilegio` e da respectiva conferência em `_privilegios_alterados`. |
| 34, 36 | `admin.py:120,126` | Retirar `(obj is None or not obj.is_superuser or tem_acao(request.user)) and` e substituir `if obj is not None and obj.is_superuser:` por `if False:`. |
| 35 | `admin.py:120` | Retirar a condição sobre a conta superusuária de `has_change_permission`. |
| 37–38 | `admin.py:132` | `if obj.is_superuser or obj.is_staff or obj.groups.exists() or obj.user_permissions.exists():` → `if False:` |
| 39–41 | `admin.py:188-203` | Retirar `tem_acao(request.user) and` da permissão correspondente. Para edição, retirar também a restrição de campos e, para exclusão em massa, a guarda do POST na listagem. |
| 42 | `admin.py:208` | `admin.site.register(User, ContasAdmin)` → `admin.site.register(User, UserAdmin)` |
| 52 | `views_usuarios.py:215` | `if not tem_acao(request.user):` → `if not _requer_admin(request):` |
| 53 | `services/colaborador.py:163-166` | Restaurar o `colab.save()` completo da BASE. |
| 54 | `credenciais.py:229` | `user = _travar_alvo(user.pk, getattr(request, 'user', None))` → `user = user` |
| 55 | `censo_escritas.py:771` | Retirar o `v.achados.extend(...)` das escritas de privilégio. |
| 56 | `templates/core/config/_ficha_setor.html:40` | `{% if not pode_escrever_privilegios %}disabled{% endif %}` → trecho vazio. Nas demais fichas, substituir individualmente a condição de autoridade pela condição `{% if request.user.is_authenticated %}`. |

### Mutantes de preservação

| RED | Substituição proposta |
|---|---|
| 57–58 | Exigir `tem_acao(request.user)` nos GETs de Contas, setores, quadro e gestão de usuários. `views_usuarios.py:107,163,236`, `views_quadro.py:14`, `colaboradores/views.py:1735`. |
| 59–60 | `if not _requer_admin(request):` → `if not tem_acao(request.user):` em `views_usuarios.py:349`. |
| 61–63, 66, 68–69 | `if usuario.is_superuser and not tem_acao(ator):` → `if not tem_acao(ator):` em `credenciais.py:57`. |
| 64–65 | Retirar `'editar_cadastro'` da chamada a `tem_acao` nas respectivas portas de admissão e edição. `colaboradores/views.py:1338,1492`. |
| 70 | Antes de `user.set_password(senha_nova)`, inserir `if not tem_acao(user): raise ContaProtegida('Recusado')`. `credenciais.py:267`. |
| 71 | `if conta is not None and conta.is_superuser and not tem_acao(ator):` → `if conta is not None and not tem_acao(ator):`. `services/estrutura.py:399`. |
| 72 | `not tem_acao(quem, 'gerir_usuarios')` → `not tem_acao(quem)`. `core/services/carga_semanal.py:27`. |
| 73 | `if not user or not user.is_authenticated or not user.is_active:` → `if not user or not user.is_authenticated:`. `colaboradores/mixins.py:320`. |
| 78 | `permitidas = alvo & user.get_all_permissions()` → `permitidas = set()`. `colaboradores/mixins.py:325`. |

## Linhas que entram por arquivo

Contagem de adições do diff local.

| Produto | Linhas |
|---|---:|
| `app/colaboradores/services/colaborador.py` | 9 |
| `app/colaboradores/services/desligamento.py` | 6 |
| `app/colaboradores/services/estrutura.py` | 10 |
| `app/colaboradores/views.py` | 43 |
| `app/core/admin.py` | 108 |
| `app/core/censo_escritas.py` | 63 |
| `app/core/credenciais.py` | 53 |
| `app/core/portas.py` | 22 |
| `app/core/views_quadro.py` | 3 |
| `app/core/views_supervisao_campo.py` | 2 |
| `app/core/views_usuarios.py` | 36 |
| `app/templates/colaboradores/editar.html` | 5 |
| `app/templates/colaboradores/gestao_usuarios.html` | 4 |
| `app/templates/core/config/_ficha_setor.html` | 9 |
| `app/templates/core/config/_ficha_usuario.html` | 10 |
| `app/templates/core/config/usuarios_ad.html` | 8 |
| **Total** | **391** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/core/tests/test_chave_contas.py` | 681 |
| `app/core/tests/test_f2_setores_cutover.py` | 3 |
| `app/core/tests/test_novo_usuario_admin.py` | 7 |
| `app/core/tests/test_quadro_setores.py` | 3 |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py` | 9 |
| `app/core/tests/test_supervisao_campo.py` | 6 |
| `app/core/tests/test_u3b_vinculos.py` | 5 |
| `app/core/tests/test_u4bc_grupo_super.py` | 3 |
| `app/core/tests/test_u5_criar_usuario_ad.py` | 3 |
| **Total** | **720** |

## Conferência realizada

- Análise sintática AST dos arquivos Python alterados concluída.
- Censo estático de privilégios retornou zero escritas explícitas fora do registro. `app/core/censo_escritas.py:886-901`, `app/core/portas.py:548`.
- `git diff --check` concluído sem apontamentos.

Essas verificações são estáticas. A cura permanece pendente de homologação pelo Code e pelo opus, conforme `.claude/skills/cura-e-selos/SKILL.md:34-54`.

## 27/12 22:04 · sessao 6b5df9e71959 · - · - · origem=Ronald (tmux)

E1 exige o campo persistido, tela, escritor com trilha, proteção do admin, declaração no censo e leitor real do B1d. O nome proposto é `Empresa.data_inicio_rescisao`, `DateField(null=True, blank=True)`, sem preenchimento automático. `app/colaboradores/models.py:40-175`, `app/folha/services/rescisao_veredito.py:55,135-149`.

Achados relevantes:

- O escritor existente atualiza a empresa usando `save()` sem trilha. Deve preservar o novo campo quando ausente no pedido e registrar autoria, antes/depois e rollback da gravação quando a trilha falhar. `app/colaboradores/services/estrutura.py:17-32`, `app/core/observ.py:94-140`.
- O admin deixaria o novo campo editável. Acrescentar o campo ao `readonly_fields` e conservar a porta existente de cadastro. `app/colaboradores/admin.py:7-19`.
- O censo exige declarar a chave como `CONSUMIDO`, com a autoridade real da rescisão. A contagem literal deverá passar de 45 para 46 campos consumidos e de 72 para 73 declarações. `app/core/configuracao_efeito.py:201-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:93-123,230-263`.
- A migration própria seria `0060` na cópia. A de folha existente é `0015`, dependente da `0059` de colaboradores. Os números do lado `952cabf7b` estão [nao verificado]. `app/colaboradores/migrations/0059_ligacao_conta.py:7-15`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:73-77`.

Leitura realizada sem gravações ou testes. [nao verificado]

## 27/12 22:03 · sessao 0336d9b9dc34 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: achado | proximo: corrigir passo 3, volta 2 de 2, e construir passo 4 de 4 | onde: app/api/views.py:1182

A cópia contém o código descrito em x_4 e x_5. A identidade Git do commit está [nao verificado], pois a cópia não contém o repositório Git. [nao verificado]

## 1. O LAÇO

**mesma classe? nao**

- **x_6, primeiro bloqueio:** “a condição `not gestor` impede o carimbo”. Era a exclusão indevida de um titular autorizado.
- **x_6, segundo bloqueio:** “redireciona para o detalhe local, que exige ticket nulo e responde 404”. Era um erro no destino da abertura.
- **x_5, bloqueio atual:** “Se essa renderização falhar, as mensagens estarão carimbadas sem entrega”. É um erro na ordem da confirmação de leitura.

Os dois primeiros bloqueios foram corrigidos. O terceiro exige completar a entrega do passo 3. O gatilho por classe, portanto, não dispara. Cabe a última volta autorizada pelo contrato. `app/chamados/views.py:220,248-306,583-586`, `app/api/views.py:1178-1184`, `CLAUDE.md:216-233`, `app/docs/CORTES.md:2279`

### Existe conteúdo produzido pelo GET que não pode virar JSON?

Não encontrei produtor de valor de tipo incompatível com JSON no caminho de produção examinado.

| Conteúdo da resposta | Tipo e origem |
|---|---|
| Identificadores, quantidades, reaberturas | Inteiros ou `None`. `app/api/views.py:1133,1143,1173-1174` |
| Assunto, descrição, estado, urgência | Strings de campos do modelo ou rótulos. `app/chamados/models.py:54-90`, `app/api/views.py:63-67,1134-1139` |
| Mensagens | Strings, booleano `novo` e data formatada como string. `app/chamados/models.py:1895-1904`, `app/api/views.py:1125-1131` |
| Datas do chamado e perguntas | Strings produzidas por `strftime` ou `isoformat`, ou `None`. `app/api/views.py:1140-1142,1157-1158,1166` |
| Opções e resposta da pergunta | `JSONField`, texto e rótulo obtido das opções, nome do posto ou escala. `app/chamados/models.py:3056-3063,4488-4512` |
| Marcos projetados | Dicionários de strings, booleanos e `None`. A hora do marco já nasce como string. `app/chamados/services/declaracao_texto.py:130-141,497-508`, `app/api/views.py:1087-1095` |
| Anexo pendente e permissões | Dicionário de inteiro e strings, `None`, booleanos. `app/api/views.py:1053-1058,1144-1145,1175` |

O `contexto_json` inteiro, objetos de modelo, datas cruas, querysets e arquivos não entram nesse corpo. `app/api/views.py:1040-1058,1125-1181`

**Conclusão:** falha efetiva de serialização causada por um valor produzido nessas portas [nao verificado]. A ordem incorreta do carimbo está demonstrada pelo código. O RED do renderizador prova a garantia de entrega exigida pelo contrato, mesmo sem um caso real de JSON inválido identificado. `app/api/views.py:1178-1184`, `app/chamados/tests/test_chamado_interno_fatia2.py:230-250`

## 2. COMO É HOJE

### A. Portas de leitura

| Porta | Quem abre, o que entrega e quando carimba |
|---|---|
| GET `/api/chamados/v2/` | Titular autenticado. Entrega a janela autorizada, com followups pré-carregados. Recolhe IDs DP/RH efetivamente serializados. Constrói `Response`, carimba e retorna para renderização. `app/api/views.py:962-975,1009-1010,1117-1131,1178-1184` |
| Gaveta Arquivados | Titular, inclusive gestor na própria tela. Entrega links para os chamados fora da lista. Abrir a gaveta não carimba. `app/chamados/views_arquivar.py:200-222` |
| Detalhe local | Materializa mensagens, renderiza HTML e chama o escritor posteriormente, sob guarda de GET, resposta 200 e titularidade. `app/chamados/views.py:248-253,583-586` |
| Detalhe GLPI | Resolve o ticket, incorpora mensagens locais do titular autorizado, renderiza e chama o mesmo confirmador. `app/chamados/views.py:257-306` |
| Unitária | POST autenticado, chamado do titular e `followup_ids`. Carimba antes de construir `JsonResponse`. `app/chamados/views.py:1242-1257` |
| Lote | POST, colaborador vinculado, filtro pelo universo autorizado e pelos IDs apresentados. Carimba e depois monta JSON com a quantidade atualizada `n`. `app/chamados/views.py:1260-1268` |

O detalhe já segue a ordem correta. Unitária e lote têm a mesma vulnerabilidade de ordenação do GET, embora seus corpos JSON sejam compostos apenas de strings e, no lote, um inteiro. A entrega das mensagens web antecede o POST confirmador. `app/chamados/views.py:248-253,1255-1268`, `app/templates/chamados/meu_atendimento.html:170-191`

### B. Número e gaveta

Há **dois cálculos concorrentes da quantidade de chamados não lidos**.

| Leitor | Cálculo atual |
|---|---|
| Meu Atendimento e suas abas | Chamados da janela com qualquer followup `dp_rh` sem carimbo. Soma separadamente Pendências e Solicitações. `app/chamados/views.py:684,695-707,735-742` |
| Projeção comum dos dois `/api/me/` e painel do colaborador | Chamados distintos do universo autorizado, somente `VIVOS`, com qualquer followup `dp_rh` sem carimbo. Perguntas pendentes têm prioridade no badge. `app/chamados/services/pergunta_no_app.py:131-162` |

Os demais leitores estão assim.

- **Gaveta:** complemento da lista corrente, seguido dos filtros de data, total e limite de 50. Nenhuma seção marcada. `app/chamados/views_arquivar.py:209-222`
- **Cartão web:** qualquer nota DP/RH sem carimbo recebe destaque e publica `data-followup-id`. A aba aberta confirma seus IDs pelo lote. `app/templates/chamados/partials/_card_atendimento.html:53-66`, `app/templates/chamados/meu_atendimento.html:156-191`
- **Cartão nativo:** `novo` e `nao_lidos` contam mensagens DP/RH da fotografia anterior ao carimbo. Falta o número geral posterior ao carimbo. `app/api/views.py:1117-1131,1143,1178-1184`
- **App 35:** `painel` fornece número para Avisos. Chamados recebe zero pelo default de `_icone`. `app/api/painel_do_app.py:23-27,41-50`
- **PWA:** a view fornece o número de perguntas. Somente Avisos exibe número. `app/core/views.py:237-255,265-274`, `app/templates/core/dashboard_colaborador_v2.html:74-83`
- **Painel do colaborador:** consome a projeção e renderiza seu badge com a prioridade existente. `app/colaboradores/views.py:1169-1170`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196`
- **Android 34 e iPhone:** o servidor entrega as chaves antigas `chamados_nao_lidos` e `chamados_badge` com a conta atual. A existência de navegação utilizável até Arquivados nos binários instalados está [nao verificado]. `app/api/views.py:325-329,370-372`, `app/api/views_core.py:309-313,354-356`, `app/docs/CORTES.md:1812,1906-1908`

## 3. O MENOR CAMINHO

### A. Corrigir a confirmação

No GET DRF, registrar a chamada de `nota.marcar_lidas` como callback posterior à renderização da própria resposta, por `add_post_render_callback`. A interface da biblioteca instalada está [nao verificado]. O construtor deve comprová-la pelo RED da porta real. O ponto de encaixe é `app/api/views.py:1178-1184`.

Para a parte B, há uma particularidade: o número precisa nascer **depois do carimbo** e aparecer no corpo efetivamente enviado. O callback deve executar, numa transação:

1. O escritor existente, uma vez, sobre a fotografia entregue.
2. A leitura da conta canônica posterior ao carimbo.
3. A atualização de `response.data` e dos bytes renderizados da resposta.

Uma falha na renderização final deve desfazer a transação. Alterar somente `.data` depois da renderização deixaria o corpo entregue desatualizado. Esse encaixe técnico precisa de RED próprio. `app/api/views.py:1178-1184`, `app/chamados/services/nota.py:132-139`

Na unitária, construir antecipadamente o `JsonResponse` de sucesso. No lote, envolver a escrita e a construção do JSON que contém `n` em `transaction.atomic`, para que eventual falha desfaça a leitura. O escritor canônico já devolve a quantidade efetivamente atualizada. `app/chamados/views.py:1255-1268`, `app/chamados/services/nota.py:132-139`

### B. Corrigir na origem

A autoridade permanece em `pergunta_no_app.py`, usando `chamados_do_colab` e o campo de autoria já entregue pelo passo 1. `app/chamados/services/pergunta_no_app.py:131-150`, `app/chamados/services/janela_colab.py:49-53`, `app/chamados/models.py:1897-1903`

Extrair a seleção existente para servir aos leitores, com um único predicado:

- `autor_tipo='dp_rh'`;
- `origem_mensagem_dp='pessoa'`;
- `lido_colaborador_em IS NULL`;
- chamado pertencente ao universo autorizado do titular.

A unidade de contagem é o chamado distinto. Retirar `VIVOS`. Reutilizar o predicado na carga dos followups para os marcadores e fotografias das abas, sem consulta por cartão ou mensagem. A projeção conta a seleção de chamados e os demais leitores consomem seus resultados. `app/chamados/services/pergunta_no_app.py:146-150`, `app/chamados/services/fio.py:588-594`, `app/api/views.py:1009-1010,1120-1122`

Na gaveta, a seção marcada vem primeiro, inclusive para chamados da lista corrente. O histórico recebe o complemento da lista e os chamados correntes com notas DP/RH legadas. Excluir os destacados do histórico antes de aplicar datas e limite de 50. Reutilizar `url_detalhe_chamado` e `next_para`. `app/chamados/views_arquivar.py:209-222`, `app/templates/chamados/partials/_meus_arquivados.html:29-30`, `app/chamados/utils.py:4-7`

Nos dois kernels, passar a quantidade verdadeira ao `painel` do app 35. Nas chaves de apresentação legadas, entregar zero e somente o badge de perguntas quando existir. A PWA e o painel do colaborador leem a quantidade verdadeira da projeção. `app/api/views.py:325-329,370-385`, `app/api/views_core.py:309-313,354-367`, `app/core/views.py:253-255`, `app/colaboradores/views.py:1169-1170`

## 4. PEDIDO INTEGRAL DO CONSTRUTOR

PAPEL: construir

OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, correção do passo 3 na volta 2 de 2, seguida do passo 4 de 4.

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

**APETITE**

| Parte | Produção, linhas que entram | Testes, linhas que entram | [nao verificado]
|---|---:|---:|
| A — confirmação após renderização | 45 | 100 |
| B — seleção, gaveta e número | 200 | 350 |

Tetos propostos por inspeção. Cabimento efetivo [nao verificado]. Registrar também as linhas retiradas, conforme a forma de entrega de x_4. Teto da obra continua sendo duas voltas. `app/docs/CORTES.md:2279-2281`, `CLAUDE.md:231-233`

CASO-DE-ORIGEM: chamado comum antigo do grupo de 173 da sonda fornecida, com nova mensagem humana após o pouso → aparece marcado em Arquivados mesmo fora da busca por datas, número 1, abre a conversa, número 0; ID do chamado e quantidade efetiva de mensagens humanas em produção [nao verificado]. `app/docs/CORTES.md:2279`, `app/chamados/services/janela_colab.py:49-53`

**ARQUIVOS**

A — produção

- `app/api/views.py`
- `app/chamados/views.py`

A — testes [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py`

B — produção

- `app/chamados/services/pergunta_no_app.py`
- `app/chamados/services/fio.py`
- `app/chamados/views.py`
- `app/chamados/views_arquivar.py`
- `app/api/views.py`
- `app/api/views_core.py`
- `app/api/painel_do_app.py`
- `app/core/views.py`
- `app/templates/chamados/partials/_meus_arquivados.html`
- `app/templates/chamados/partials/_card_atendimento.html`
- `app/templates/core/dashboard_colaborador_v2.html`

B — testes e respectivos instrumentos de mutação existentes [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py`
- `app/chamados/tests/test_c3_meus_arquivados.py`
- `app/chamados/tests/test_meu_atendimento_caracterizacao.py`
- `app/chamados/tests/test_e3_app_orm.py`
- `app/core/tests/test_dashboard_badge.py`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py`
- `app/api/tests/test_painel_do_app.py`
- `app/colaboradores/tests/test_ui_painel_mostra_o_app.py`
- `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py`
- `app/colaboradores/tests/ui_painel_fontes.py`
- `app/core/tests/test_tripwire_contagem_de_pendencia.py`

Conjunto proposto pelos sítios citados abaixo. Necessidade de alteração adicional [nao verificado].

leitores:

- Universo autorizado do titular e janela corrente. `app/chamados/services/janela_colab.py:30-76`
- Projeção do app e prioridade das perguntas. `app/chamados/services/pergunta_no_app.py:131-162`
- API nativa, fotografia e resposta. `app/api/views.py:1009-1010,1117-1184`
- Os dois `/api/me/` e o painel do app 35. `app/api/views.py:325-385`, `app/api/views_core.py:309-367`, `app/api/painel_do_app.py:41-50`
- PWA e painel do colaborador. `app/core/views.py:253-274`, `app/templates/core/dashboard_colaborador_v2.html:74-83`, `app/colaboradores/views.py:1169-1170`
- Gaveta, detalhes, abas, cartões e confirmação web. `app/chamados/views_arquivar.py:209-222`, `app/chamados/views.py:248-253,695-742,1242-1268`, `app/templates/chamados/meu_atendimento.html:156-191`

escritores:

- Escritor único de `lido_colaborador_em`, com atualização restrita a campo nulo. `app/chamados/services/nota.py:132-139`
- GET nativo, unitária, lote e detalhes chamam esse escritor. `app/api/views.py:1182`, `app/chamados/views.py:250-252,1255-1268`
- A autoria humana ou automática já nasce explicitamente na porta de mensagens. `app/chamados/services/nota.py:75-101`, `app/chamados/models.py:1897-1903`

decisoes:

- A1. Transferir o carimbo do GET para depois da renderização bem-sucedida. Preservar IDs da fotografia, autoria DP/RH e universo autorizado. `app/api/views.py:1117-1131,1178-1184`
- A2. Construir previamente o JSON unitário. Garantir atomicidade entre atualização e JSON de confirmação do lote, preservando `n` real e idempotência. `app/chamados/views.py:1242-1268`
- A3. Reutilizar detalhes local e GLPI, que já renderizam antes de chamar o confirmador. A gaveta entrega links. `app/chamados/views.py:248-306,583-586`, `app/chamados/views_arquivar.py:219-222`
- B1. Centralizar a seleção de mensagens humanas pós-pouso ainda não lidas na autoridade existente. Contar chamados distintos do universo A1, incluindo encerrados, antigos e arquivados. `app/chamados/services/pergunta_no_app.py:146-150`
- B2. Alimentar as abas e marcadores com a mesma seleção, aproveitando a pré-carga dos followups. Mensagens automáticas e legadas continuam disponíveis na conversa. `app/chamados/services/fio.py:588-594`, `app/chamados/views.py:695-742`, `app/templates/chamados/partials/_card_atendimento.html:53-66`
- B3. Separar na gaveta todos os marcados, sem recorte temporal ou limite. Histórico com datas, limite de 50 e chamados correntes que tenham notas legadas, sem duplicação da seção superior. `app/chamados/views_arquivar.py:209-222`
- B4. Reutilizar destino local/GLPI e origem de retorno já corrigidos. `app/chamados/utils.py:4-7`, `app/templates/chamados/partials/_meus_arquivados.html:29-30`
- B5. No GET nativo, preservar `novo` e `nao_lidos` da fotografia humana entregue. Carimbar somente IDs efetivamente serializados, inclusive as notas DP/RH de consulta entregues. Acrescentar `chamados_nao_lidos` após a escrita, garantindo rollback caso a montagem final falhe. `app/api/views.py:1117-1184`
- B6. Entregar o número real ao ícone Chamados do Android 35 e da PWA. `app/api/painel_do_app.py:49-50`, `app/core/views.py:253-274`, `app/templates/core/dashboard_colaborador_v2.html:82`
- B7. Suprimir a quantidade de mensagens nas chaves legadas dos dois kernels, mantendo a prioridade de perguntas. A projeção comum conserva a conta verdadeira para o painel do colaborador. `app/api/views.py:325-329,370-385`, `app/api/views_core.py:309-313,354-367`, `app/chamados/services/pergunta_no_app.py:151-162`

**RED — parte A**

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| A-R1. GET com M1, falha em `JSONRenderer.render` | M1 continua nula | Mover o escritor para antes da renderização. `app/api/views.py:1178-1184` |
| A-R2. GET bem-sucedido, chegada de M2 após a fotografia, repetição | Uma chamada ao escritor na primeira resposta; M1 lida, M2 nula; carimbo anterior preservado | Retirar o filtro pelos IDs ou escrever novamente sobre carimbo não nulo. `app/api/views.py:1182-1183`, `app/chamados/services/nota.py:138-139` |
| A-R3. Unitária, falha de construção do JSON | M1 nula | Construir JSON depois da atualização sem rollback. `app/chamados/views.py:1255-1257` |
| A-R4. Lote, falha de construção do JSON; lote seguinte válido e repetido | Falha mantém nulos; lote válido retorna `n=1`; repetição retorna `n=0` | Retirar a transação que protege a atualização. `app/chamados/views.py:1266-1268` |

**RED — parte B**

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| B-R1. Duas mensagens humanas no mesmo chamado, mais um encerrado, um antigo e um arquivado, controles automático, legado, lido, interno e alheio | Número **4**. Avisos conserva sua conta própria | Contar mensagens, restaurar `VIVOS`, retirar guarda do titular ou aceitar autoria legada/automática. `app/chamados/services/pergunta_no_app.py:146-162` |
| B-R2. Gaveta com marcado antigo, marcado corrente e 51 históricos recentes; busca exclui as datas dos marcados | Ambos marcados acima da busca, histórico limitado a 50, sem duplicação | Aplicar datas, limite ou complemento da lista aos marcados. `app/chamados/views_arquivar.py:209-222` |
| B-R3. Gaveta → detalhe local e GLPI, inclusive encerrado e colisão PK/ticket → PWA e `/api/me/` | Dois chamados marcados, número 2 → 1 → 0; detalhe 200 e conteúdo correto | Reintroduzir link local para ticket ou impedir leitura do encerrado. `app/chamados/views.py:257-306,583-586`, `app/chamados/utils.py:4-7` |
| B-R4. GET entrega M1; M2 chega após a fotografia; outro chamado antigo ficou fora | Cartão entrega `novo=True`, `nao_lidos=1`; número geral posterior=2, M1 lida e M2/antigo nulos | Contar antes do carimbo, carimbar chamado inteiro ou atualizar somente `.data`. `app/api/views.py:1117-1184` |
| B-R5. Falha na renderização final, depois da leitura dentro da transação | M1 nula após a falha | Retirar a proteção transacional da atualização e renderização final. `app/api/views.py:1178-1184` |
| B-R6. Abas com chamado que recebe segunda mensagem humana após primeira leitura, além de nota automática e legada | Nova mensagem volta a marcar; notas automática e legada somam zero | Restaurar `chamLidos`, usar predicado antigo ou marcar antes da confirmação | `app/chamados/views.py:695-742`, `app/templates/chamados/partials/_card_atendimento.html:53-66`, `app/templates/chamados/meu_atendimento.html:170-191` |
| B-R7. Dois kernels, PWA e painel do colaborador, com duas conversas não lidas e três perguntas | Chamados=2 no `painel` do 35 e PWA; Avisos=3; legado `chamados_nao_lidos=0`, badge de perguntas=3; painel do colaborador mantém prioridade=3 | Usar badge de perguntas como quantidade de Chamados, manter zero no 35 ou devolver mensagens nas chaves legadas. `app/api/painel_do_app.py:49-50`, `app/chamados/services/pergunta_no_app.py:151-162`, `app/core/views.py:253-255` |
| B-R8. Legado sem perguntas; uma conversa humana e histórico de autoria indeterminada | Chaves antigas com zero e `None`; número verdadeiro=1 na projeção, PWA e painel 35; legado consultável | Promover histórico a humano ou suprimir a conta canônica inteira. `app/chamados/models.py:1897-1903`, `app/api/views.py:370-385`, `app/api/views_core.py:354-367` |

Controles obrigatórios nos REDs pertinentes: seis módulos internos, outro titular, titular gestor, consulta administrativa, pergunta de Avisos vinculada a interno, repetição da leitura e preservação de carimbos antigos. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/views.py:248-260`, `app/docs/CORTES.md:2275-2276`

perguntas de lei: 0

**PROIBIDO:** segundo escritor, segundo juiz, segunda lista de internos, reescrita histórica, mudança da janela corrente, redução de cobertura dos testes, mudança de poderes administrativos, motor, `ponto/`, `folha/`, migration adicional, arquivos fora de ARQUIVOS, rodar suíte ou navegador pelo construtor, criar `__pycache__`, commit ou tocar produção. `app/docs/CORTES.md:2276,2280`, `CLAUDE.md:193-196`, `app/docs/LEIS.md:59-65`

**ENTREGA:** `r.md` com RESUMO na primeira linha, A e B em ordem, decisões e REDs com arquivo:l

[truncado em 20000 de 28317 caracteres]

## 27/12 22:01 · sessao f37fb1e427c1 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:90

Construção concluída sobre a BASE `4426388bf9ba493d0d44f7a168b5d585d8c47449`, dentro dos dois tetos. O verde refere-se à conferência estática.

## Decisões

- **D1.** Segunda pergunta criada para `self.bia`, preservando as asserções. `app/chamados/tests/test_resolver_decide.py:298`
- **D2.** Releitura da pergunta antes do hash. `app/chamados/tests/test_avisos_resolver.py:114`
- **D3.** Motivo próprio e ativo por cenário da matriz. `app/chamados/tests/test_avisos_resolver.py:224`
- **D4.** FK sintética corrigida, delta exato exigido e prova de rollback preservada. `app/chamados/tests/test_e4b_c4v7_memoria.py:465,510,513`
- **D5.** Duas dependências acrescentadas ao carregador compartilhado. `app/ponto/tests/test_resolver_passa_na_frente.py:174–178`
- **D6.** As três consultas de vínculos operam sobre a união dos alcances a cada rodada. `app/chamados/services/lista_resolver_lavrada.py:90–132`
- **D7.** Cada pessoa conserva seu alcance, incluindo os chamados citados nos próprios avisos. `app/chamados/services/resolver_lavrado.py:45–54`
- **D8.** A regravação individual usa a mesma função de alcance. `app/chamados/services/lista_resolver_lavrada.py:424`

## REDs e mutantes a plantar

Execução experimental de todos os REDs e mutantes abaixo **[nao verificado]**.

| RED | Queda esperada sobre a BASE | Trecho vigente → mutante |
|---|---|---|
| 68 | `self.assertEqual(custos, [custos[0]] * 3)` | `alcances = lavra._alcances(referencias)` → `alcances = {pk: lavra._alcances({pk: ids})[pk] for pk, ids in referencias.items()}`. `app/chamados/services/resolver_lavrado.py:49`, `app/chamados/tests/test_resolver_lavrado.py:612` |
| 69 | `buscar.assert_called_once()` | Substituir ambos os `alcances[int(pk)]` por `alcance` na comparação de `restantes`. A igualdade do marcador da sessão deve cair. `app/chamados/services/resolver_lavrado.py:54`, `app/chamados/tests/test_resolver_lavrado.py:627–628` |
| 70 | `buscar.assert_called_once()` | `if aviso.chamado_id:` → `if False:`. A igualdade do alcance contendo as três pessoas deve cair. `app/chamados/services/resolver_lavrado.py:47`, `app/chamados/tests/test_resolver_lavrado.py:641–644` |
| 19 | Colisão da identidade da pergunta antes da asserção | `caso = self.chamado(self.bia, 'turno_aberto', DIA, contexto={` → `caso = self.chamado(self.ana, 'turno_aberto', DIA, contexto={`. `app/chamados/tests/test_resolver_decide.py:298` |
| 17 | Asserção de retorno `'sucesso'` | Remover `p.refresh_from_db()`. `app/chamados/tests/test_avisos_resolver.py:114,124–126` |
| 31 | Consulta do motivo antes do POST | `motivo = MotivoRetratacao.objects.create(nome=f'Motivo do teste {minuto}', ativo=True)` → `motivo = MotivoRetratacao.objects.get(nome='Espuria / engano')`. `app/chamados/tests/test_avisos_resolver.py:224` |
| 36 | Igualdade do conjunto do delta | `chamado_destino_id=12)` seguido de `p.disputa = d` → `chamado_destino_id=12, disputa=d)`. `app/chamados/tests/test_e4b_c4v7_memoria.py:465–466,510` |
| 55 quedas | Importação de `validacao.py`, antes das asserções de negócio | Retirar `AvisoResolver=NS(TipoAto=NS(DECIDIR_PERGUNTA=12)),` e, independentemente, retirar o módulo sintético `chamados.services.lista_resolver_lavrada`. `app/ponto/tests/test_resolver_passa_na_frente.py:174–178` |

Os REDs 69 e 70 também verificam a chamada única ao resolvedor de alcances. Suas asserções semânticas protegem o comportamento existente contra os mutantes de D7. `app/chamados/tests/test_resolver_lavrado.py:627–644`

### Mutantes adicionais do bloco 2

| RED | Trecho vigente → mutante | Prova que deve cair |
|---|---|---|
| 19 | `avisar_ato_resolver(request, ato, instance.colaborador_id, pergunta_id=instance.pk)` → `return`. `app/chamados/signals.py:438` | Existência do aviso 12. `app/chamados/tests/test_resolver_decide.py:306` |
| 17 | `if campos & {'validada_em', 'data_conferida_em'}:` → `if campos & {'data_conferida_em'}:`. `app/chamados/signals.py:434` | Existência do aviso dentro do atomic. `app/chamados/tests/test_avisos_resolver.py:120–121` |
| 31 | `agora=agora, **referencias):` → `agora=agora, chave_evento=UUID(int=colaborador_id), **referencias):`. `app/chamados/services/lista_resolver_lavrada.py:324` | Identidades distintas dos atos. `app/chamados/tests/test_avisos_resolver.py:235–236` |
| 36 | `if not linha['aviso_do_colaborador']:` → `if False:`. `app/chamados/services/foto_e4b.py:158` | Recusa do aviso de terceiro e rollback. `app/chamados/tests/test_e4b_c4v7_memoria.py:511,526` |
| 36 | `if not alcances:` → `if not alcances and not chave.startswith('avisos_resolver:'):`. `app/chamados/services/foto_e4b.py:189` | Recusa do aviso sem fato. `app/chamados/tests/test_e4b_c4v7_memoria.py:511` |

## Apetite

Contagem pelo `git diff --numstat`.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 37 | 40 |
| Testes | 41 | 45 | [nao verificado]

AST dos sete arquivos alterados e `git diff --check` passaram.

**Pendências:** suíte, motivo experimental dos REDs, mordida dos mutantes, igualdade efetiva das consultas em 1, 5 e 20 pessoas, custo da regravação individual e desempenho em produção **[nao verificado]**. A certificação cabe ao Code e ao opus verificador, conforme `.claude/skills/codex-e-agentes/SKILL.md:22–23`.

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:90, testemunha=app/chamados/services/resolver_lavrado.py:49, RED=17,19,31,36,55 quedas,68,69,70, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:424, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:56 · sessao a948a5bcedc6 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: vermelho | produto 62 de 62 | teste 108 | proximo: sessao resolver pendencias e medir na pista | onde: app/core/tests/test_contract_direcao_a16.py:123

Código guardado na cópia. O limite de produto foi atingido.

## Construção

| Decisão | Alteração |
|---|---|
| D1 | Emissores transferidos para `app/chamados/services/avisos_resolver.py:7`. Receptor síncrono em `app/chamados/signals.py:19`. |
| D2 | Relógio próprio da emissão e conservação do carimbo disponível. `app/ponto/portas/celula.py:406,1725,1807`. |
| D3 | Três travas anteriores aos saves. `app/chamados/models.py:2448,2619,2639`. |
| D4 | Duas consultas eliminadas por vivo. `app/chamados/services/feriado_reavaliar.py:21`, `app/chamados/signals.py:208`. |
| D5 | Reuso das autoridades de vigência, incluindo vínculo desativado sem fim. `app/chamados/services/lista_resolver_lavrada.py:433`. |
| D6 | Captura anterior em memória e consulta preservada nos demais chamadores. `app/chamados/models.py:3637,3681`, `app/chamados/services/fio.py:1257`. |
| D7–D9 | Dublês, cobranças SQL e selos ajustados. Aprovação [nao verificado]. |

## SQL

Cada aviso tem uma tripla de SAVEPOINT, INSERT e RELEASE. O selo confere também a identidade do savepoint. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`.

| Cenário | Teto original | Avisos previstos | Teto mais avisos |
|---|---:|---:|---:|
| Um furo fecha | 254 | 6 | 272 |
| Três furos fecham | 318 | 8 | 342 |
| Um furo fica | 148 | 5 | 163 |
| Três furos ficam | 225 | 10 | 255 |
| Estado sem pergunta | 30 | 1 | 33 |
| Gate fecha | 62 | 1 | 65 |
| Fronteira | 10 | 1 | 13 |

Referências `app/ponto/tests/test_selo_chokepoint_escrita.py:454,487,522,557,609`. Os quatro números de batida são estimativas estáticas cuja decomposição integral permanece [nao verificado].

- **E2:** 340 − (20 × 2) = 300 consultas adicionais previstas. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. [nao verificado]
- **Vinculação:** 9 − 1 = 8 consultas, com delta diferido de 2. `app/chamados/tests/test_porta_vinculos.py:81,381`. [nao verificado]
- **C20:** 2 SQL originais + 3 do aviso = delta 5 quando fecha. `app/chamados/tests/test_c20_juiz3_outbox.py:194`. [nao verificado]

## REDs e mutantes

| Prova | Mutante a plantar |
|---|---|
| Transporte síncrono | Desligar receptor, duplicar receptor ou emitir em `on_commit`. `app/chamados/tests/test_avisos_resolver_chamados.py:402`. |
| Falha da emissão | Falhar INSERT inicial e depois ambos os INSERTs. `app/chamados/tests/test_avisos_resolver.py:78,86`. |
| Vigência | Remover o ramo sem vigência declarada ou restaurar o predicado duplicado. `app/chamados/tests/test_avisos_resolver.py:381`. |
| Status obsoleto | Retirar a guarda ou permitir que ela alcance save de status. `app/chamados/tests/test_porta_vinculos.py:381`. |
| E2 | Restaurar isoladamente cada SELECT eliminado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. |
| Reuso | Consultar novamente o alcance anterior, perder o destino anterior ou antecipar o evento. `app/chamados/tests/test_e4_expand.py:391`. |
| Reversão | Retirar o evento, antecipá-lo ao UPDATE ou deslocá-lo para fora do atomic. `app/chamados/tests/test_e4_expand.py:335`. |
| SQL | Duplicar aviso, trocar identificador do RELEASE ou acrescentar SELECT. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`. |
| P3 e P4 | Retirar separadamente o atomic exterior. `app/chamados/tests/test_e1_v15g_portas.py:123,200`. |
| Disputa | Retirar separadamente cada uma das três travas. `app/chamados/models.py:2448,2619,2639`. |
| Catraca do relógio | Restaurar separadamente cada leitura interior. `app/ponto/tests/test_cadastro_futuro_c5e.py:373`. |

Execução dos REDs, mutantes e vizinhos [nao verificado].

## Import tardio e carga

A inspeção AST dos 37 arquivos alterados encontrou zero imports tardios dos emissores. O transporte depende somente de `Signal`, UUID e relógio durante a carga dos modelos. O escritor é conectado no `ready` existente, após essa carga. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/apps.py:8-10`, `app/chamados/signals.py:18-19`.

## pendencias:

1. **Bloqueio A16.** O novo serviço inerte precisa entrar na lista reconhecida pela catraca. O arquivo está fora do escopo autorizado. `app/core/tests/test_contract_direcao_a16.py:39-44,123-137`.
2. Confirmar na pista as quantidades individuais de avisos nos quatro cenários de batida e a mordida do SELECT excedente. `app/ponto/tests/test_selo_chokepoint_escrita.py:522,557`. [nao verificado]
3. Certificar REDs, mutantes, vizinhos e abrir leitura do verificador conforme o rito. [nao verificado]

**RELATO:** excedente de nove inclusões de teste sobre as 99 previstas. Produto no limite de 62 linhas. [nao verificado na pista] [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:1887 (BASE), testemunha=app/chamados/services/lista_resolver_lavrada.py:371, juizes novos=0, padrao=Single Source of Truth.

_7713 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
