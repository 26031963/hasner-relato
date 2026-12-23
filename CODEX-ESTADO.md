# CODEX-ESTADO

> Ultima resposta processada: **23/12/2026 04:29** · publicado em **23/12/2026 04:30** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 23/12 04:29 · sessao d771f8b1591a · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus verificador | onde: bin/tests/test_censo_antes_da_vaga.sh:270

LEI-AKITA: origem=certificado:270, testemunha=Git e recibos:277, RED=caso_copia:574, quem-mais-le=decidir:345 e pai:1000, juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11).

- **Cura:** recibos localizados na principal pelo diretório comum do Git. Entradas conferidas na candidata. (`bin/tests/test_censo_antes_da_vaga.sh:277`, `:352`)
- **BASE:** R1 devolveu vazio; R6 aceitou indevidamente o SHA. R2–R5 verdes. (`:574–606`)
- **Mutante 1:** restaura `raiz/logs`; morto pelas asserções de R1 e R6. (`:807`)
- **Mutante 2:** retira `entradas_iguais`; morto por R2 e R3. (`:809`)
- `_testa_prova_entrada` executado com `falhas=0`, rc 3 esperado. Incluídos controles de symlink, Git separado e repositório nu. (`:593–606`, `:994`)

Bateria de host, selo integral e tempo ≤ 200 s [nao verificado].

## 23/12 04:24 · sessao 29b6a33eb48c · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: devolver H ao chat pelo teto de uma volta | onde: app/chamados/services/disputa_emissao.py:820

## 1. Regra antes do teste [nao verificado]

R = regularizável pela guarda H. V = retirado da fábrica por turno fechado na virada. A referência é a jornada julgada, a identidade do fato cobrado e a existência de furo. `app/docs/LEIS.md:76,119,122,138,151,155`.

| Caso | Resposta pela regra | Conferência da asserção |
|---|---|---|
| H1 | V — jornada fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:114` |
| H2 | V — 468 min pertencem a D. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:108,118` |
| H3 | R — entrada sem saída. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:123` |
| H4 | R — saída sem entrada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:128` |
| H5 | R — novo turno independente. | Confere, inclusive sem carimbo. `app/chamados/tests/test_guard_cross_meianoite.py:134,139` |
| H6 | R — terceira marca continua aberta. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:143` |
| H7 | R — identidade ambígua, com furo existente. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:147` |
| H8 | V para o fechado, R para o aberto. | Confere com carimbos atuais. `app/chamados/tests/test_guard_cross_meianoite.py:151-152` |
| H9 | V — fonte legada única e fechada. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:157-158` |
| H10 | R — saída órfã concorrente ou fonte ambígua. | Confere nos dois arranjos testados. `app/chamados/tests/test_guard_cross_meianoite.py:160-176` |
| H11 | V — jornada de 20/12, competência 12. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:185-186` |
| H12 | R — turno do novo vínculo aberto. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:196-198` |
| H13 | R — identidade desconhecida exige julgamento pelas demais autoridades. | Confere para carimbo inexistente. `app/chamados/tests/test_guard_cross_meianoite.py:200-204` |
| H14 | R — intervalo atravessado, saída final ausente. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:31-38` |
| H15 | R — guarda H inaplicável ao turno comercial. | Confere. `app/chamados/tests/test_cross_meianoite_nucleo.py:48-54` |
| H16 | Preservar encerramento, nunca bateu e marco nomeado pela ata. | Confere, condicionado ao relógio. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| H17 | R acima de 26h, V no limite, pelo contrato herdado. | Confere. `app/chamados/tests/test_guard_cross_meianoite.py:223-233` |

## 2. BLOQUEIA 1 — carimbo mutável usado como identidade do fato

O emissor guarda o instante da entrada no chamado. A regularização externa pode posteriormente corrigir o timestamp da **mesma PK de batida**. A guarda nova passa a exigir igualdade textual com o timestamp atual. `app/ponto/management/commands/processar_alertas_turno.py:338-352`; `app/chamados/services/regularizacao_ext.py:147-162`; `app/chamados/services/disputa_emissao.py:820-823`.

Contraprova pela regra:

- Entrada D 19:00, chamado emitido com esse carimbo, correção da entrada para D 19:05 e saída D+1 07:00. A jornada continua fechada, mas a fábrica devolve R. A BASE devolvia V pela virada física. `app/chamados/services/regularizacao_ext.py:157`; `app/chamados/services/disputa_emissao.py:816-824`.
- A mesma classe alcança H8 quando dois turnos coexistem e a entrada do fechado foi corrigida. O chamado do fechado perde o reconhecimento individual que a cura promete. `app/chamados/tests/test_guard_cross_meianoite.py:149-152`; `app/chamados/services/disputa_emissao.py:820`.
- O reconciliador reavalia a premissa após a batida. O fechamento pode ser recusado quando o dia continua furado e aquele chamado é a cobrança sobrevivente. Portanto existe caminho de produção que mantém o chamado vivo após o fato novo. `app/ponto/signals.py:245-257`; `app/chamados/models.py:812-857`.

Há também um problema na renovação da cobrança. O escritor `abrir` procura o chamado pela data e pode devolver o existente ou reabri-lo, conservando o contexto anterior. Um carimbo do primeiro turno pode sobreviver à cobrança posterior do mesmo dia. `app/ponto/management/commands/processar_alertas_turno.py:335-352`; `app/chamados/models.py:1005-1024,1093-1125`.

**Produtores reais:** cron de turno aberto, regularização externa e porta de reabertura. O efeito na elegibilidade é demonstrável pelo código. Pergunta efetivamente reemitida e quantidade de pessoas atingidas [nao verificado].

### Retratação, reapresentação e mudança do dia

A retratação exclui a entrada do universo apurável. A restauração da mesma marca preserva seu timestamp e pode recuperar o casamento. Uma correção de horário pode rompê-lo definitivamente. `app/ponto/turnos.py:2997-3030`; `app/ponto/registro_batida.py:392-422`.

`dia_do_fato` prioriza a célula vinculada e o contexto declarado. Uma nova geometria pode atribuir a marca a outro dia, mas a guarda exige também `t.data_turno == dref`, salvo a exceção de saída legada. A célula anteriormente vinculada permanece como primeira referência do chamado. `app/chamados/juizes.py:90-141`; `app/chamados/services/vinculos.py:93-104`; `app/chamados/services/disputa_emissao.py:822`.

H13 testa um carimbo artificialmente desconhecido. Falta o percurso de uma identidade anteriormente válida alterada por ato de produção. `app/chamados/tests/test_guard_cross_meianoite.py:200-204`.

## 3. FILA 1 — fuso dos carimbos

Os três escritores atuais identificados usam timestamps de batidas carregadas do banco. Um usa `str`, os demais `isoformat`. A configuração estabelece `USE_TZ=True`. `app/ponto/management/commands/processar_alertas_turno.py:76-80,350`; `app/ponto/management/commands/processar_alertas_avancados.py:59-66,136`; `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:89-105,128`; `app/config/settings/base.py:94-96`.

`chave_do_turno` troca `T` por espaço e corta aos 19 caracteres. Assim, `19:00:00-03:00` e `22:00:00+00:00`, representações do mesmo instante, produzem chaves diferentes. Um chamado antigo em hora local perderia o casamento com o próprio turno fechado. `app/chamados/juizes.py:2457-2464`; `app/chamados/services/disputa_emissao.py:820`.

Produtor histórico que gravasse esse formato local e presença dele no acervo [nao verificado]. A fixture força UTC, portanto não exerce essa possibilidade. `app/chamados/tests/test_guard_cross_meianoite.py:31`.

## 4. Chamado sem carimbo e aberto concorrente

A proteção H7 é conservadora conforme a L-088. Ela pode manter vivo o chamado do primeiro turno enquanto o segundo continua aberto. `app/docs/LEIS.md:122`; `app/chamados/services/disputa_emissao.py:805-808`.

Há testemunha da classe na própria triagem, com o caso histórico de dois turnos do mesmo dia. A saída que fecha um deles deixa de encerrar o chamado enquanto existe outro aberto. O encerramento posterior cabe ao reconciliador acionado pela batida ou pelo evento da célula. `app/ponto/services/triagem_batida.py:562-583`; `app/ponto/signals.py:245-254`; `app/chamados/reconciliador.py:1848-1877`.

A execução periódica de `reconciliar_chamados` está configurada como vigia por `--alarme`. `app/config/crons.py:430`.

Caso atual de cobrança indevida conservada especificamente pela mudança H [nao verificado].

## 5. FILA 2 — exceção legada possui uma brecha

A unicidade de `fontes_legadas` pode ser contornada pelo primeiro ramo do `or` da linha 822. Considere:

- S órfã fisicamente em D+1, atribuída pelo juiz a D.
- Outro turno fechado, julgado em D+1, com saída em D+2.
- Chamado legado `saida_sem_entrada` referindo-se ao dia físico D+1.

A saída órfã escapa da guarda da linha 806 porque seu dia julgado é D. O segundo turno satisfaz `t.data_turno == dref` e absolve a cobrança. `app/chamados/services/disputa_emissao.py:806-823`.

O juiz efetivamente admite saída órfã atribuída à véspera. A triagem possui produtor real dessa ocorrência, e a migração histórica reconhece perguntas gravadas no dia físico da saída. `app/ponto/turnos.py:302-325`; `app/ponto/services/triagem_batida.py:739-757`; `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:17-23,95-109`.

A migração documenta o acervo de perguntas. Um chamado legado de categoria `saida_sem_entrada` com essa combinação precisa de testemunha própria [nao verificado].

H10 testa a órfã cujo dia julgado coincide com `dref` e duas fontes fechadas atribuídas à véspera. Falta a combinação acima. `app/chamados/tests/test_guard_cross_meianoite.py:160-176`.

## 6. FILA 3 — custo do repasse

**Uma carga por avaliação da guarda. Duas avaliações por chamado admitido nos dois passes.** `app/chamados/services/disputa_emissao.py:803-808,1200-1202,1227-1229`.

Cada avaliação pode carregar:

- Histórico apurável de batidas. `app/ponto/turnos.py:3172-3182`.
- Células e vínculos, com consulta adicional para geradoras faltantes. `app/ponto/turnos.py:3205-3243`; `app/escala/alimentacao.py:54-82,150-162`.

O admin e os alertas também filtram antes de chamar o repasse. Isso pode acrescentar uma terceira avaliação. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:375-385`.

A duplicação entre passes já existia na BASE. H17 confirma uma carga por avaliação isolada. `app/chamados/tests/test_guard_cross_meianoite.py:228-230`.

Custo total medido e eventual aumento de consultas [nao verificado].

## 7. FILA 4 — alcance das provas

As três asserções antigas da guarda foram preservadas. As do núcleo receberam a nova assinatura, mantendo seus valores esperados. `app/chamados/tests/test_guard_cross_meianoite.py:49-67`; `app/chamados/tests/test_cross_meianoite_nucleo.py:31-54`.

O `bulk_create` tem consequência relevante para a certificação. Ele omite os efeitos de nascimento, junção com célula, recomputação, relavra e reconciliação acionados pelas portas normais. `app/chamados/tests/test_guard_cross_meianoite.py:28-48,80-91`; `app/chamados/models.py:1051-1079`; `app/chamados/signals.py:203-249`; `app/ponto/signals.py:45-51,167-179,245-257`.

O teste H16 depende de 20/11/2026 já estar no passado. A fábrica consulta o relógio real para a precedência dos marcos nomeados. O teste deve congelar esse instante. `app/chamados/tests/test_guard_cross_meianoite.py:15,206-221`; `app/chamados/services/disputa_emissao.py:845-852`.

O anexo X5 informa:

- Controle com 175 testes verdes. [nao verificado]
- RED com nove falhas de asserção e quatro erros de assinatura.
- Oito mutantes mortos por asserção.
- Suíte de 21.518 testes, zero vermelhos. [nao verificado]

`x_5_provas.txt:2-14`, dado fornecido. Reexecução nesta cópia [nao verificado].

Os mutantes cobrem os predicados principais. Permanecem descobertos carimbo corrigido, mudança posterior do dia julgado, fuso legado, ambiguidade descrita na fila 2 e efeitos completos do repasse. `app/chamados/tests/test_guard_cross_meianoite.py:130-233`.

## 8. FILA 5 — consumidores, lote e proteção do gravado

Os consumidores observam efeitos concretos da elegibilidade modificada:

- Modal e fio alteram a contagem e o desenlace da cobrança. `app/chamados/views.py:927-929`; `app/chamados/services/fio.py:759-761,832`.
- Admin, alertas e detector podem iniciar repasse. `app/chamados/services/acoes_disputa.py:249-252`; `app/ponto/management/commands/processar_alertas_turno.py:382-385`; `app/ponto/management/commands/detectar_ausencias.py:815-830`.
- O reparo em massa admite chamados que passem a `fabrica_nao_rodou`, caso satisfaçam ata, cobertura e deduplicação. O `--apply` executa o repasse por colaborador. `app/chamados/services/pergunta_no_app.py:186-206,284-303`; `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:20-32`.

A proteção explícita de competência entregue no segundo passe está condicionada ao ramo de `marco_sem_par_do_chamado`. Os caminhos ordinários admitem nascimento de perguntas, conforme a L-113. `app/chamados/services/disputa_emissao.py:1230-1245,1593-1598`; `app/docs/LEIS.md:160-161`.

**Há efeito indireto que merece prova.** O repasse pode fechar automaticamente uma disputa, acionando o receiver que retoma regularizações externas confirmadas. Estas podem corrigir batidas e disparar recálculo por evento. `app/chamados/services/disputa_emissao.py:1456-1466`; `app/chamados/signals.py:132-156`; `app/chamados/services/regularizacao_ext.py:147-162,214-230`; `app/ponto/registro_batida.py:381-388`.

Produtor real do efeito: regularização externa pendente retomada pelo fechamento da disputa. Alcance novo desta cadeia por H, proteção integral do gravado exportado e DIFF financeiro [nao verificado]. H11 verifica apenas a competência escolhida e o retorno da guarda. `app/chamados/tests/test_guard_cross_meianoite.py:178-186`.

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Reutiliza T1 para a geometria e C12 para elegibilidade. `app/chamados/services/disputa_emissao.py:802-824,897-903` |
| Derivação paralela | Resta projeção civil na seleção da fonte legada, com a brecha da fila 2. `app/chamados/services/disputa_emissao.py:812-822` |
| Relógio | Fila 4, H16. `app/chamados/tests/test_guard_cross_meianoite.py:206-221` |
| Selo sem mordida | Os mutantes fornecidos mordem os predicados registrados. A catraca estrutural confere ocorrência, enquanto a classificação P depende da correção semântica. `app/ponto/tests/test_contract_no_batida_date.py:142,173,429-435` |
| Fallback | Exceção civil legada sob a ressalva da fila 2. `app/chamados/services/disputa_emissao.py:822` |
| Except que engula | O `except` de data inválida permanece herdado. `app/chamados/services/disputa_emissao.py:793-796` |
| Campo com dois significados | O legado admite dia físico e dia julgado no contexto de cobrança. `app/chamados/juizes.py:113-126`; `app/chamados/services/disputa_emissao.py:809-814` |
| Identidade do turno, jga6 | H6 e H8 verdes para carimbos atuais. BLOQUEIA 1 para a identidade alterada após emissão. `app/chamados/tests/test_guard_cross_meianoite.py:141-152,200-204` |

## 10. Frota e escopo

O diff fornecido alcança a guarda H e quatro arquivos de teste. O registro passa de dois J para um P, com B1 de duas para uma ocorrência. `app/chamados/services/disputa_emissao.py:786-824,888-891`; `app/ponto/tests/test_contract_no_batida_date.py:173`; `app/core/tests/test_medida_turno_do_par.py:267`.

A verificação independente dos hashes da cópia e da BASE ficou indisponível porque a cópia não contém metadados Git [nao verificado].

**X6 não foi fornecido.** Quantidade de chamados, colaboradores, competências, perguntas e minutos efetivamente alterados na frota [nao verificado].

A causa H fica bloqueada pela identidade mutável usada na decisão de cobrança. O retorno ao chat respeita o limite de uma volta do aval fornecido. `app/chamados/services/disputa_emissao.py:820`; `app/chamados/services/regularizacao_ext.py:157-162`.

Revisão entregue em texto, somente leitura.

## 23/12 04:21 · sessao f8ad779a71d9 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: DIFF das comps 10, 11 e 12 na sombra e opus final | onde: app/ponto/services/cartorio.py:1439

## 1. A regra e a bateria

| Caso | Piso pela regra | Conferência |
|---|---|---|
| G1. Diurno | D | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:137` |
| G2. Noturno, entrada após meia-noite | D, dia do turno | Correto. `app/docs/LEIS.md:119`, `app/ponto/tests/test_pisos_adesao_f5.py:142` |
| G3. Entrada aberta | D, mesmo sem saída | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:156` |
| G4. Saída sem entrada | D, quando reclamada pelo turno de D | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:166` |
| G5. Primeira retratada | Dia da primeira viva, D+2 | Correto. `app/docs/LEIS.md:76`, `app/ponto/tests/test_pisos_adesao_f5.py:172` |
| G6. Ninguém bateu | Ausente, inclusive se todas foram retratadas | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:179` |
| G7. Primeira marca sem reclamante, seguida de par da véspera | D+1 | Correto. `app/docs/CORTES.md:446`, `app/ponto/tests/test_pisos_adesao_f5.py:443` |
| G8. Virada da competência | 20/12, competência 12 | Correto. `app/docs/LEIS.md:125`, `app/ponto/tests/test_pisos_adesao_f5.py:200` |
| G9. Primeira marca após meia-noite junto à troca de vínculo | D, se reclamada pelo vínculo anterior | Caso combinado sem prova específica. [nao verificado] |
| G10. Troca de vínculo, pares 22–02 e 06–11 | D, com jornadas separadas | Correto. `app/docs/LEIS.md:155`, `app/ponto/tests/test_pisos_adesao_f5.py:210` |
| G11. Marca sem turno reclamante | Dia local da marca publicado pelo juiz | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:230` |
| G12. Falha técnica | Exceção propagada pela porta de julgamento | Correto dentro do cartório. `app/ponto/tests/test_pisos_adesao_f5.py:237` |
| G13. Primeira marca fora da janela | Dia histórico da primeira marca | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:248` |
| G14. Trabalho anterior à adesão | Pré-adoção | Correto. `app/ponto/tests/test_pisos_adesao_f5.py:254` |

## 2. Ordem do mapa

**Confirmada para a chamada de G.**

- A consulta histórica ordena por `colaborador_id, timestamp, pk`. `app/ponto/turnos.py:3176`
- O mapa nasce nessa ordem. O juiz substitui valores de chaves existentes, preservando sua posição. `app/ponto/turnos.py:3201,3119-3128`
- Reapresentação, evento, recorte e teto possuem argumentos próprios. G usa a chamada integral, sem esses argumentos. `app/ponto/turnos.py:3173-3197,3241-3247`, `app/ponto/services/cartorio.py:1439`

O piso seleciona corretamente a primeira PK apurável, inclusive quando seu dia é maior que o menor dia do mapa. `app/ponto/tests/test_pisos_adesao_f5.py:449-452`

## 3. Fonte única e leitores remanescentes

Cartório, supra-juiz e emissor retroativo usam `dia_das_batidas(c, None, None)` e o primeiro valor. O reconciliador da grade consome o mesmo carregador histórico em lote. `app/ponto/services/cartorio.py:1439-1440`, `app/ponto/management/commands/supra_juiz.py:110-115`, `app/ponto/management/commands/emitir_furo_retroativo.py:60-65`, `app/ponto/management/commands/reconciliar_grade.py:104-107`

O censo por AST e texto encontrou os quatro fornecimentos produtivos de `em_operacao_desde`. `app/ponto/services/cartorio.py:1517,1752`, `app/ponto/management/commands/supra_juiz.py:197`, `app/ponto/management/commands/emitir_furo_retroativo.py:110`

A antiga `data_de_adesao` conserva a data civil. Nenhum chamador produtivo identificado, inclusive mediante importação com apelido. Sua retirada pertence à E. `app/ponto/services/adesao.py:31-45`, `app/docs/CORTES.md:1200`

## 4. Segundo leitor de pré-adoção e retenção

**FILA 1 — estoque, relavratura e retenção.**

Antecipar o piso de P para D pode acender `PREVISTO_COM_DIA_INDEFINIDO` nos dias entre D inclusive e P exclusive, havendo célula de trabalho sem vínculo válido, previsto zero, dia passado, ausência de cobrança viva e ausência de cobertura integral. `app/ponto/supra_juiz.py:243-247,344,535-537`

O produtor real é o cartório, que carrega o cadastro e fornece o piso ao classificador. O protesto pode produzir veredito `indefinida` e motivo `espelho_indefinida` na retenção. `app/ponto/services/cartorio.py:1343-1346,1752`, `app/escala/models.py:1773,1927`, `app/folha/export.py:1418-1425,1478-1482`

O controle novo demonstra a mudança do classificador. Ele usa insumos sintéticos. O dado fornecido informa zero divergências de piso nas comps 11 e 12, em 601 pessoas. Colaborador real atingido pelo segundo ramo, mudança de retenção e estado efetivo do gravado [nao verificado]. `app/ponto/tests/test_pisos_adesao_f5.py:263-270`

## 5. Impressão e competência exportada

A FILA 1 possui produtor concreto. A impressão permanece igual quando somente o piso muda. Uma célula anteriormente julgada pode ser pulada antes da classificação. `app/ponto/services/cartorio.py:504-519,1657-1668,1682-1685`

A relavratura forçada existe no `processar_cartorio` e no comando de relavratura da janela. A passagem ordinária depende da mudança dos insumos impressos. `app/ponto/management/commands/processar_cartorio.py:69-71`, `app/ponto/management/commands/celula_veredito_velho.py:172-173`

**A proteção de exportada merece conferência no DIFF.** O cartório protege especificamente células fora do vínculo em competência fechada e atas sem par em competência entregue. Uma célula ordinária pode alcançar a lavratura existente. `app/ponto/services/cartorio.py:1313-1330,1637,1677-1685,2209-2239`

O fechamento mensal possui a guarda da 09/2026, com recusa das empresas efetivamente guardadas. Alteração financeira exportada atribuível a G [nao verificado]. `app/ponto/services/fechamento.py:39-53,862-864,1120-1145`

## 6. Custo

**FILA 2 — custo histórico fora dos cenários medidos.**

A leitura ocorre uma vez por passada do corpo. Existem até três passadas produtivas por julgamento, multiplicando a carga histórica. `app/ponto/services/cartorio.py:1130,1165,1222,1439`

- Cron diário, por colaborador com células passadas. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:51-71`
- Vigia a cada dez minutos, por célula candidata. `app/config/crons.py:402`, `app/ponto/services/vigia_de_hora.py:183`
- Evento de batida, por dia afetado. `app/ponto/signals.py:113-114,168-171`

A carga pode acrescentar a consulta complementar de vínculos geradores. `app/escala/alimentacao.py:150-162`

O teto 225 está justificado na linha autorizada, com medição declarada de 223 → 225. Os selos passaram conforme x_5. Custo de tempo, memória e consultas dos lotes e cron [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`

## 7. Falha do juiz

**FILA 3 — alcance da prova de falha.**

No lote diário, o cartório adquire as travas, relê as células e consulta os insumos antes da nova leitura histórica. A primeira lavratura sucede essa leitura. A exceção aciona a saída da transação com rollback. `app/ponto/services/cartorio.py:1086-1130,1300-1440,1258-1285,1540`

Na porta unitária, o contexto transacional envolve o julgamento e a publicação da precedência. `app/ponto/services/cartorio.py:2509-2532`

No evento completo de batida, entretanto:

- A própria batida já foi criada. `app/ponto/registro_batida.py:223-229`
- O signal do núcleo pode ter materializado turnos. `app/ponto/signals.py:19-48`, `app/ponto/nucleo.py:61-70`
- A falha do cartório é registrada pela fronteira best-effort. `app/ponto/signals.py:97-114`, `app/core/observ.py:86-91`

Essa fronteira é anterior à cura e está expressamente amparada pela L-030. O G12 prova a falha sem lavratura na porta unitária. Falha injetada numa segunda passada ou num segundo dia do mesmo evento, com conferência de todo o gravado, [nao verificado]. `app/docs/LEIS.md:78`, `app/ponto/tests/test_selo_engolir_conta.py:78-85`, `app/ponto/tests/test_pisos_adesao_f5.py:237-246`

## 8. Dublês, catracas e certificação

**FILA 4 — lacunas da certificação.**

Nenhuma asserção removida foi identificada em x_1. Os dublês passam a representar a nova resposta do juiz. `app/chamados/tests/test_o66_classe_c_memoria.py:110`, `app/ponto/tests/test_ausencia_ata_dispensa.py:149`

A catraca civil perdeu somente o J curado. A catraca B1 baixou de 2 para 1 e conserva a igualdade estrita. `app/ponto/tests/test_contract_no_batida_date.py:319,429-435`, `app/core/tests/test_medida_turno_do_par.py:296,551-557`

Os seis mutantes de x_5 possuem falhas comportamentais específicas, ainda que alguns também tenham falhas de importação ou de teto. Suas provas correspondem às asserções de G2–G8, G12, G13 e G7. `app/ponto/tests/test_pisos_adesao_f5.py:142-208,237-252,449-452`

Lacunas:

- G9 combinado, alteração da primeira marca durante a leitura e falha em passadas posteriores [nao verificado].
- Relavratura ordinária com impressão antiga e mudança efetiva de retenção [nao verificado].
- A inteira de x_5 rodou em `924aa2aa5`, com dois vermelhos posteriormente curados pelos recortes G2 e G3. Inteira executada no hash final [nao verificado].

## 9. Classes de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | Nenhum introduzido. `app/ponto/services/cartorio.py:1438-1440` |
| Segundo escritor | Lavratura existente. `app/ponto/services/cartorio.py:2209,2238` |
| Relógio | Nenhuma leitura nova de relógio no piso. `app/ponto/services/cartorio.py:1439` |
| Derivação paralela | Eliminada no sítio de G. `app/ponto/services/cartorio.py:1439-1440` |
| Selo sem mordida | M1–M6 apresentam falhas específicas em x_5. `app/ponto/tests/test_pisos_adesao_f5.py:142-270,443-452` |
| Fallback | Histórico vazio tratado pelo mapa. `app/ponto/services/cartorio.py:1440` |
| Except que engula | Nenhum novo no diff. Fronteira preexistente registrada na FILA 3. `app/ponto/signals.py:102` |
| Campo com dois significados | Piso permanece dia de adesão publicado pelo juiz. `app/ponto/services/cartorio.py:1440,1752` |

**Conclusão:** a troca da fonte está correta. As quatro filas tratam do alcance da relavratura, custo histórico, prova de falha e cobertura da certificação. Nenhum defeito novo bloqueante demonstrado pelo código e pelo dado fornecido. `app/ponto/services/cartorio.py:1438-1440`

Identidade Git da cópia [nao verificado]. Nenhum arquivo criado, editado ou apagado. Uma janela de leitura excedeu o limite solicitado em `app/ponto/services/cartorio.py:1290-1442`.

## 23/12 04:21 · sessao b0e52054b6cb · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: medir volta com entrada ja certificada | onde: bin/tests/test_censo_antes_da_vaga.sh:192

### 1. Condições para aceitar a prova

- Ocasião `intermediaria` e raiz correspondente ao repositório Git. (`bin/tests/test_censo_antes_da_vaga.sh:336-347`)
- `main` válida, diretório `logs` presente e versão atual do selo encontrada no histórico de `main`. (`bin/tests/test_censo_antes_da_vaga.sh:270-283`)
- Pouso colhido no `RELATO.md` de `main`, com `r.rc` verde, SHA completo, `deploy ok` e referências ao commit concordantes. (`bin/tests/test_censo_antes_da_vaga.sh:284-321`)
- Na mesma obra, procura recibos `.log` e `.out` diretamente nas etapas `host*`, `inteira*` ou `pouso*`, cujo `r.rc` esteja verde. (`bin/tests/test_censo_antes_da_vaga.sh:222-250`)
- Recibo de host com uma única linha integral de 168 mutantes executados e mortos, SHA válido e contagem verde correspondente a todos os selos da árvore certificada. (`bin/tests/test_censo_antes_da_vaga.sh:252-267`)
- Recibo Django `CERTIFICA` com `rc=0 oom=0`. As árvores certificadas pelo host e pelo Django devem coincidir com a do pouso em caminhos, blobs e modos, excetuando `app/docs/**`. (`bin/tests/test_censo_antes_da_vaga.sh:230-235,323-332`)
- Seleciona o primeiro pouso certificado encontrado na ordem do histórico de `main`. Depois compara a entrada da candidata com esse pouso. (`bin/tests/test_censo_antes_da_vaga.sh:311-344`)
- Exige igualdade byte a byte dos 17 arquivos de `ENTRADAS`, todos regulares. Recusa variáveis de ambiente interferentes, módulos concorrentes, caches suspeitos e módulos Python novos nos diretórios examinados, mesmo fora de `ENTRADAS`. (`bin/tests/test_censo_antes_da_vaga.sh:133-141,167-220`)

### 2. O que falhou na a16d

**O principal candidato é `bin/registro_job.py`.** O diff apresenta 940 linhas acrescentadas nesse arquivo. Caso ele esteja ausente da árvore certificada, a guarda de módulo novo recusa a prova. (`x_2_medidas.txt:10`, `bin/tests/test_censo_antes_da_vaga.sh:192-195`)

Dos arquivos de `bin/` alterados que o anexo lista, nenhum pertence diretamente a `ENTRADAS`. (`x_2_medidas.txt:8-16`, `bin/tests/test_censo_antes_da_vaga.sh:133-141`)

Sobra outro candidato. A existência de um certificado integral utilizável da p4 ainda está [nao verificado]. O x_1 comprova a linha dos mutantes do host, mas faltam os recibos completos e a comparação das árvores. (`x_1_recibos.txt:7`, `bin/tests/test_censo_antes_da_vaga.sh:252-332`)

Uma linha, executada na raiz da a16d sob o mesmo ambiente de leitura do selo, distingue os dois casos usando as próprias funções existentes:

```bash
python3 -I -c 'from pathlib import Path; r=Path.cwd().resolve(); n={"__name__":"sonda"}; exec("\n".join((r/"bin/tests/test_censo_antes_da_vaga.sh").read_text().splitlines()[123:414]),n); s=n["certificado"](r); print(s or "sem certificado", n["entradas_iguais"](r,s) if s else None, n["git"](r,"ls-tree",s,"--","bin/registro_job.py") if s else None)'
```

(`bin/tests/test_censo_antes_da_vaga.sh:270,336`)

### 3. Esperado ou defeito?

Se confirmado o módulo novo ausente do certificado, **é esperado**. Existe inclusive caso negativo para essa guarda. (`bin/tests/test_censo_antes_da_vaga.sh:531-532,838-839`)

A prova casaria numa volta intermediária que alterasse, por exemplo, um documento de `app/docs/`, preservando as entradas certificadas e as condições de importação. (`bin/suite_impacto.py:199-218`, `bin/tests/test_censo_antes_da_vaga.sh:167-220`)

O x_1 ainda não demonstra um casamento real em produção. Todas as dispensas exibem `bbbb…`, precisamente o SHA artificial usado pelo teste de propagação da ocasião. A origem de cada uma dessas linhas permanece [nao verificado]. (`x_1_recibos.txt:2-4,9`, `bin/tests/test_suite_impacto.py:15,710-725`)

### 4. Tempo

Dos 251 s, a parcela dos mutantes e a parcela restante estão ambas [nao verificado]. O anexo só fornece o tempo agregado. (`x_2_medidas.txt:4-6`)

A prova elimina a execução dos 168 mutantes, mantendo o porteiro, as oito famílias de origem e as oito de controle. Há quatro lotes paralelos. (`bin/tests/test_censo_antes_da_vaga.sh:33-34,943-953,3030-3076`)

Para atingir o teto de 200 s, são necessários pelo menos 51 s de economia líquida. Se a prova proporciona essa economia, [nao verificado].

### 5. Passo único

**0 linhas de código.** Medir o selo numa volta intermediária com entrada certificada preservada, VM livre, exigindo SHA real em `prova=`, `mutantes_por_prova=168` e tempo ≤ 200 s. (`bin/tests/test_censo_antes_da_vaga.sh:336-344,395-399`, `x_2_medidas.txt:4-6`)

Com os dados atuais, uma cura de código ainda carece de caso vermelho demonstrado. [nao verificado]

## 23/12 04:19 · sessao f6cde92b6a4b · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: achado | proximo: conferir marcas e lavratura diária com DP | onde: app/ponto/motor_calculo_v2.py:2798-2849

**1. col297 — 21/09, comp 10.** Os 1.040,11 minutos juntam dois turnos que a própria sonda distingue:

- `turno dia 2026-09-21 E 06:56:07 S 23:15:33` — 979,43 min.
- `turno dia 2026-09-22 E 01:56:08 S 02:56:49` — 60,68 min.

Pela L-085, pertencem a dias distintos. As marcas das 06:56 e 23:15 sugerem papéis invertidos perante o horário cadastrado 23h–07h. O devido real permanece [nao verificado]. `app/docs/LEIS.md:119,121,138`

**2. col1109 — 19/12, comp 12.** Há **373,42 minutos brutos** sustentados pelo turno da sonda `E 00:55:22 S 07:08:47`. É uma jornada distinta da anterior, que terminou às 19:16 de 18/12. A marca intermediária `186145 S 01:58:26` deixa a pausa indefinida. O líquido devido depende dessa confirmação. `app/docs/LEIS.md:79,119,155`

**3. col369 — 07/12, comp 12.** São **291,28 minutos confirmados** pelo turno `E 22:07:00 S 02:58:17`. A cópia estende a contagem até 04:55:04, incluindo 116,78 minutos. A sonda apresenta essa última marca como saída órfã. Se 04:10:06–04:55:04 for trabalho confirmado pelo DP, o dia alcança 336,25 minutos, descontada a pausa. Os 408,10 minutos integrais permanecem [nao verificado]. `app/docs/LEIS.md:121,138,158`

**4. col155 — comp 10.** Confirmado, diferença de **zero minuto**. O `x_1 COMP 10 col155` informa `inconsistencias 5->4 | dias igual`. O gravado da sonda registra oito inconsistências.

**5. Causa comum.** As três ocorrências são no primeiro dia de uma vigência:

| Pessoa | Vínculo iniciado | Véspera |
|---|---|---|
| col297 | 1457, 21/09 | Folga, marcos nulos |
| col1109 | 1766, 19/12 | Sem vínculo ou célula apresentados |
| col369 | 1723, 07/12 | Folga, marcos nulos |

Fonte: linhas `vinculo` e `celula` da sonda.

O fechamento inclui a véspera na fatia. O motor pode herdar o dia anterior quando o intervalo entre períodos é de até seis horas e descarta jornadas atribuídas fora da vigência. O O85 considera o dia já coberto. Isso explica o mecanismo de perda. O percurso exato de cada par permanece [nao verificado]. `app/ponto/services/fechamento.py:319-335,400-424,1044-1048` · `app/ponto/motor_calculo_v2.py:2798-2851`

**Gravado já paga?** Nos três casos, [nao verificado]. A sonda fornece totais mensais, sem a lavratura financeira individual desses dias. Em col297, inclusive, o gravado é 200,15 h contra 198,31 h do HOJE no DIFF. `app/ponto/services/diff_frota.py:111-118` · `app/ponto/services/dia_pago.py:977-1004`

**6. Saída existente sem obra.**

- **Batida errada:** regularização E/S pelo Flip, com trilha e reapuração. `app/ponto/views.py:3492-3503` · `app/ponto/registro_batida.py:373-388`
- **Vigência errada:** correção pelo cadastro do vínculo, com regeneração das células. Especialmente pertinente ao col1109, cuja sonda mostra trabalho anterior ao início cadastrado. `app/colaboradores/services/vinculo.py:347-374`
- **Diferença residual:** Pauta DP ancorada no dia para acerto financeiro. `app/pautas/services.py:176-212`

O abono cobre ausência justificada pelo previsto. O pagamento dos minutos residuais pelo sistema atual, após essas regularizações, permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:3034-3050`

## 23/12 04:19 · sessao c131af2da705 · DIA-FILA-ABANDONO-COMPETENCIA · leitura · origem=Code

RESUMO: achado | proximo: encerrar | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:95

## (1) O sistema erra para a classe?

**Sim.** O comando vigente pula a consulta de competência entregue para os dias que já alcançava anteriormente, permitindo criar ou reabrir faltas nesses dias. `app/ponto/management/commands/marcar_abandono_provisorio.py:95-112`.

- **Cron:** fora do pipeline, classificado como ação de RH sob ordem. `app/config/crons.py:825,1520`.
- **Tela e outros comandos:** nenhum chamador identificado no censo do código. Chamadores indiretos em produção [nao verificado].
- **Trilha:** a criação registra o ator `sistema_bot` e a descrição `[ABANDONO_PROVISORIO]`. A trilha é consequência da execução. `app/ponto/management/commands/marcar_abandono_provisorio.py:34-39,104-112`; `app/ponto/services/ausencia.py:753-767`.
- **Execuções efetivas em produção:** [nao verificado].

## (2) Quanto afeta?

| Medição | Resultado | Fonte |
|---|---|---|
| Fronteira do apply, 16/12 | 152 linhas, 9 colabs | `app/docs/BACKLOG.md:3389` |
| Varredura | 543 colabs, 259 candidatos, 21,7 segundos | `app/docs/BACKLOG.md:3389` |
| Simulação do comando | **2.045 dias em competências entregues, 60 colabs**, sem gravação | `app/docs/RELATO.md:2585,2663` |

A classe ampla ultrapassa o limite de 10 colabs previsto no LACO-MEDE-IMPACTO. A redução automática por baixo impacto não se aplica. `CLAUDE.md:250-253`.

Faltam medir dias e minutos por competência, estratificação pela causa, sobreposição das populações, dinheiro errado efetivamente exportado e contenção atual das transações. [nao verificado]. `CLAUDE.md:263-269`.

## (3) Cabe na saída existente?

**Sim.** Manter o comando sob ordem, exigir conferência das competências antes de qualquer `--apply`, evitar sua execução durante a geração do TXT e encaminhar a lista ao DP. Essa saída já está registrada. `app/docs/BACKLOG.md:1946,3389`.

O tratamento individual pela porta do admin permanece disponível, conforme decisão já registrada para esta obra. `app/docs/RELATO.md:2668`.

## (4) Menor cura, caso autorizada

**Sim.** Adquirir o tipo em `FOR SHARE` depois de `trava_na_ordem`, invalidar o cache e consultar `em_aberto_permitido('falta')` sob essa trava, antes inclusive de derivar os fins das rejeitadas e consultar K6. `app/ponto/services/ausencia.py:91-103,2041`; `app/ponto/management/commands/marcar_abandono_provisorio.py:101,130-141` (ab4, anexos fornecidos).

### Ordem das travas explícitas

| Caminho | Ordem |
|---|---|
| Porta de ausência | Empresa (`FOR NO KEY UPDATE`) → Colaborador (`FOR NO KEY UPDATE`) → Ausência existente (`FOR UPDATE`) → Tipo (`FOR SHARE`). `app/folha/export.py:601-619`; `app/chamados/models.py:3283-3306`; `app/ponto/services/ausencia.py:503,540-564` |
| Comando ab4 | Tipo (`FOR UPDATE`) → todas as Empresas em ordem crescente → todos os Colaboradores em ordem crescente → porta de ausência. `app/ponto/management/commands/marcar_abandono_provisorio.py:44-45,97-101,141` (ab4) |
| Cura condicional | Todas as Empresas → todos os Colaboradores → Tipo (`FOR SHARE`) → releitura do catálogo → K6 → porta de ausência, com retomada das travas já adquiridas. Mesmas referências acima. |

Quando a porta recebe o Colaborador já travado, evita pedir Empresa posteriormente. `app/ponto/services/ausencia.py:115-125`.

### Outros ciclos

- **Fechamento:** Empresa → Colaborador → FechamentoMensal. `app/ponto/services/fechamento.py:786-797,1129-1146,1204-1208`.
- **TXT:** Empresa antes das consultas e processamento do lote. `app/folha/views.py:198-206,237-243`.
- **Justificativa:** Empresa → Colaborador → Disputa → Chamado → Justificativa. Há riscos concorrentes preexistentes documentados na própria porta. `app/ponto/services/justificativa.py:291-326,367-369`; `app/chamados/models.py:3243-3256`.
- **Batida:** revisão humana segue Empresa → Colaborador → Batida. Anotação e exclusão seguem Colaborador → Batida. `app/ponto/services/flip_batida.py:21-33`; `app/ponto/registro_batida.py:346-348,433-435`.
- **Cartório:** respeita Empresa → Colaborador e adia a lavra quando a aquisição de Empresa inverteria a ordem. `app/ponto/services/cartorio.py:1064-1102,2454-2481`.

Nenhum ciclo adicional relacionado à trava corrigida do tipo foi identificado nesses caminhos. A comprovação concorrente permanece [nao verificado].

O RED devido, caso a cura prossiga, seria o de duas conexões descrito em x_1, acompanhado da inversão do teste que hoje sela a ordem errada e da asserção de releitura do catálogo após a trava. `app/ponto/tests/test_lost_update_ausencia_c5.py:140-189`; `app/ponto/tests/test_abandono_nucleo.py:424-449` (ab4). Execução [nao verificado].

## (5) Teto e decisão

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5): encerrar sem pouso | contestavel.** [nao verificado]

O item (3) determina a adoção da saída existente quando suficiente. O item (5) exige teto escrito, e o item (6) estende essa revisão às obras vivas. Criar agora uma volta adicional sem teto contratual carece de autorização. `CLAUDE.md:270-289`; `app/docs/CORTES.md:972`.

Há precedente de encerramento sem pouso pela mesma combinação dos itens (3) e (5), na REABRIR-QUESTIONARIO-DESTRUTIVO. `app/docs/RELATO.md:992`.

**Destino:** lista ao DP, restrição operacional do comando e encerramento da obra sem pousar a ab4. A regressão concorrente impede seu pouso pelo PRINCÍPIO. `app/docs/BACKLOG.md:1946,3389`; `CLAUDE.md:166-174,270-283`.

## 23/12 04:19 · sessao b338211bb294 · - · - · origem=Ronald (tmux)

A cura condicional é coerente com a ordem existente.

- **Porta de ausência:** Empresa → Colaborador (`FOR NO KEY UPDATE`) → Ausência existente (`FOR UPDATE`) → TipoAusencia (`FOR SHARE`). `app/folha/export.py:601-619`, `app/chamados/models.py:3301-3306`, `app/ponto/services/ausencia.py:115-125,503,540-564,91-103`.
- **Comando ab4:** tipo (`FOR UPDATE`) → empresas por PK → colaboradores por PK → porta. `x_1_laudo_final.md`, comando nas linhas 44-45,97-101,141.
- **Cura:** empresas por PK → colaboradores por PK → tipo em `FOR SHARE` → invalidar cache e consultar `em_aberto_permitido` → calcular os fins e consultar K6 → porta. A edição cadastral toma `FOR UPDATE` e apenas lê as referências de ausência. `app/ponto/services/ausencia.py:2041-2054`.
- A reabertura retoma as travas já adquiridas sobre os donos e a própria ausência. `app/ponto/services/ausencia.py:604-605,1549-1554,369-379,128-142`.

Nenhum ciclo adicional envolvendo a trava corrigida foi identificado nos caminhos examinados:

- Fechamento: Empresa → Colaborador → FechamentoMensal. `app/ponto/services/fechamento.py:1129-1146,1204-1208`.
- TXT: Empresa antes da leitura e aprovação do mensal. `app/folha/views.py:163,203-206,237-243`.
- Justificativa humana: Empresa → Colaborador → Disputa → Chamado → Justificativa. A documentação registra possíveis ciclos preexistentes em outros caminhos da justificativa. `app/ponto/services/justificativa.py:291-297,306-326,367-369`.
- Revisão humana de batida: Empresa → Colaborador → Batida. `app/ponto/services/flip_batida.py:21-33`. Fechamento por evento após commit. `app/ponto/services/fechamento.py:2393-2396`.
- Cartório adia a lavra que exige Empresa quando o Colaborador já está travado sem ela. `app/ponto/services/cartorio.py:2454-2481,2539-2543`.

Execução concorrente, contenção efetiva e exaustividade dos caminhos indiretos [nao verificado].

## 23/12 04:18 · sessao 08ea76607000 · - · - · origem=Ronald (tmux)

**(1)** Há defeito no comando vigente. Os dias do alcance antigo pulam K6 e chegam à porta de ausência, mesmo em competência entregue. `app/ponto/management/commands/marcar_abandono_provisorio.py:95-112`. O comando está fora do cron, como ação de RH sob ordem. `app/config/crons.py:825,1520`. O censo literal encontrou referências em comentários e testes. Nenhum chamador de tela ou outro comando foi identificado. Execuções efetivas em produção [nao verificado].

A trilha é consequência da criação, com ator `sistema_bot`. `app/ponto/management/commands/marcar_abandono_provisorio.py:34-39,104-112` e `app/ponto/services/ausencia.py:753-767,780-789`.

**(2)** São duas medidas distintas.

- 152 linhas de 9 colaboradores, 543 colaboradores varridos, 259 candidatos e 21,7 segundos, em 16/12. `app/docs/BACKLOG.md:3389`.
- 2.045 dias em competências entregues, 60 colaboradores, caso o `--apply` fosse executado naquela fotografia. Simulação sem gravação. `app/docs/RELATO.md:2585,2663`.

Faltam a distribuição por competência, os minutos, dinheiro efetivamente afetado, sobreposição das populações, duração atual e espera efetiva por TXT [nao verificado]. `CLAUDE.md:250-269`.

**(3)** Cabe encerrar sem pouso, mantendo a restrição operacional e encaminhando a lista ao DP. Essa saída já está registrada em `app/docs/BACKLOG.md:1946,3389`. A lei manda aplicar saída existente quando suficiente, e o contrato sem teto impede nova abertura. `CLAUDE.md:270-283`.

## 23/12 04:17 · sessao 012a274746e1 · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5): encerrar sem pouso | contestável.** `CLAUDE.md:271-289`. [nao verificado]

- A sonda da classe mediu **60 colaboradores e 2.045 dias** que seriam lançados em competências entregues, em simulação sem gravação. Os 9 colaboradores e 152 linhas pertencem à medição da fronteira transacional do `--apply`. `app/docs/RELATO.md:2663`; `app/docs/BACKLOG.md:3389`.
- A redução automática por impacto inferior a 10 colaboradores não se aplica à classe ampla. `CLAUDE.md:250-253`.
- Cabe manter o comando sob ordem, exigir conferência das competências e encaminhar a lista ao DP pelas saídas existentes. `app/docs/BACKLOG.md:1946,3389`; `app/docs/RELATO.md:2668`.
- Sem teto contratual, uma volta adicional carece de autorização pelo item (5), cuja revisão alcança obras vivas pelo item (6). `CLAUDE.md:277-289`; `app/docs/CORTES.md:972`.
- A regressão da ab4 bloqueia seu pouso pelo PRINCÍPIO. O encerramento sem pouso respeita esse portão. `CLAUDE.md:166-174`. [nao verificado]

Impacto por competência, minutos, dinheiro efetivamente exportado errado e execução real do command [nao verificado].

## 23/12 03:09 · sessao 3de17a18d8b8 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessao rodar RED, mutantes, suite e sonda na sombra | onde: app/chamados/services/disputa_emissao.py:786

## 1. Cura construída

A fábrica lê `data_turno` e `cross_meianoite` do juiz, confronta o carimbo pela `chave_do_turno`, conserva a cobrança diante de aberto concorrente e reconhece a fonte histórica única de `saida_sem_entrada`. Uma carga de turnos e teto de 26 horas. `app/chamados/services/disputa_emissao.py:786-824,890`.

LEI-AKITA juizes novos=0 | padrao=Single Source of Truth | autoridade C12: `app/core/juizes.py:306`.

except/fallback novos no diff: 0, esperado 0. `app/chamados/services/disputa_emissao.py:786-824`.

**Catracas medidas na cópia**

| Medida | BASE | Cópia |
|---|---:|---:|
| Dívida J | 28 | 26 |
| Funções B1 | 44 | 44 |
| Derivações de dia, incluindo nomeadas | 98 | 97 |

A projeção civil remanescente recebeu registro P pela identificação da fonte legada. Quatro verificações puras das catracas executadas com sucesso. `app/ponto/tests/test_contract_no_batida_date.py:173,408,429`; `app/core/tests/test_medida_turno_do_par.py:209,267,499,525,555`.

## 2. RED-CERTO

V = `turno_fechado_na_virada`. R = `None`, cobrança regularizável.

Resultados abaixo conferidos em memória com as funções reais de BASE e cura, alimentadas por turnos de teste. Execução das fixtures com banco [nao verificado]. [nao verificado]

| Caso | BASE | Regra | Asserção no teste | [nao verificado]
|---|---|---|---|
| H1 | V | V | `test_guard_cross_meianoite.py:114` |
| H2 | R | V — 468 min em D | `test_guard_cross_meianoite.py:118` |
| H3 | R | R | `test_guard_cross_meianoite.py:123` |
| H4 | R | R | `test_guard_cross_meianoite.py:128` |
| H5 | V | R | `test_guard_cross_meianoite.py:134` |
| H5 sem carimbo | V | R | `test_guard_cross_meianoite.py:139` |
| H6 | R | R — mata M2 | `test_guard_cross_meianoite.py:143` |
| H7 | R | R | `test_guard_cross_meianoite.py:147` |
| H8 | R | V para o fechado, R para o aberto | `test_guard_cross_meianoite.py:151-152` |
| H9 | V | V | `test_guard_cross_meianoite.py:157-158` |
| H10 | V | R | `test_guard_cross_meianoite.py:166` |
| H10 duas fontes | V | R | `test_guard_cross_meianoite.py:176` |
| H11 | R | V, competência 12 | `test_guard_cross_meianoite.py:185-186` |
| H12 | V | R | `test_guard_cross_meianoite.py:196-198` |
| H13 | V | R | `test_guard_cross_meianoite.py:204` |
| H14 | False | False | `test_cross_meianoite_nucleo.py:36` |
| H15 | False | False | `test_cross_meianoite_nucleo.py:52` |
| H16 | Precedência preservada por inspeção | Idem | `test_guard_cross_meianoite.py:206-221` |
| H17 | R acima de 26h | R acima de 26h, V no limite | `test_guard_cross_meianoite.py:229-233` |

H2, H5, H6, H8, H10, H11, H12 e H13 entram pela fábrica real. As fixtures gravam batidas e chamados sem disparar a relavra por pós-save. `app/chamados/tests/test_guard_cross_meianoite.py:28-48,116-204`.

As asserções antigas foram preservadas. As chamadas diretas do núcleo foram adaptadas à nova assinatura. Na reconstrução do RED sobre a BASE, os controles diretos usam a assinatura da BASE. `app/chamados/tests/test_cross_meianoite_nucleo.py:31-61`.

## 3. Mutantes

Patches independentes sobre a função da cópia em `app/chamados/services/disputa_emissao.py`. Todos os patches foram conferidos sintaticamente. Morte por asserção na suíte [nao verificado].

**M1 — voltar às datas civis.** H2 e H11 esperam V e receberão R.

```diff
@@ -821,3 +821,5 @@
             continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if (de != ds and dref in (de, ds)) or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
             return True
```

**M2 — apenas dia julgado e virada.** H6, linha 143, espera R e receberá V.

```diff
@@ -791,3 +791,2 @@
     import datetime as _d
-    from django.utils import timezone as _tz
     try:
@@ -804,12 +803,2 @@
                              dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
-    chave = chave_do_turno(chamado)
-    if chave is None and any(t.data_turno == dref and (
-            t.aberto or (motivo == 'saida_sem_entrada' and t.entrada is None)) for t in turnos):
-        return False
-    # O acervo legado de saida_sem_entrada pode ter guardado o dia fisico da
-    # saida. A fonte historica precisa ser unica, inclusive entre saidas orfas.
-    fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
-        fontes_legadas = [t for t in turnos if t.saida is not None
-                          and _tz.localtime(t.saida.timestamp).date() == dref]
     for t in turnos:
@@ -819,5 +808,3 @@
             continue
-        if chave is not None and chave_do_turno(entrada_timestamp=t.entrada.timestamp) != chave:
-            continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        if t.data_turno == dref:
             return True
```

**M3 — retirar proteção do aberto sem carimbo.** H7, linha 147, espera R e receberá V.

```diff
@@ -806,3 +806,3 @@
     if chave is None and any(t.data_turno == dref and (
-            t.aberto or (motivo == 'saida_sem_entrada' and t.entrada is None)) for t in turnos):
+            motivo == 'saida_sem_entrada' and t.entrada is None) for t in turnos):
         return False
```

**M4 — qualquer fechado responde pelo carimbo.** H6, linha 143, e H8, linha 152, esperam R e receberão V.

```diff
@@ -818,4 +818,2 @@
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
-            continue
-        if chave is not None and chave_do_turno(entrada_timestamp=t.entrada.timestamp) != chave:
             continue
```

**M5 — legado para qualquer motivo.** H5 sem carimbo, linha 139, espera R e receberá V.

```diff
@@ -811,3 +811,3 @@
     fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
+    if True:
         fontes_legadas = [t for t in turnos if t.saida is not None
```

**M6 — eliminar legado.** H9, linha 157, espera V e receberá R.

```diff
@@ -791,3 +791,2 @@
     import datetime as _d
-    from django.utils import timezone as _tz
     try:
@@ -808,8 +807,2 @@
         return False
-    # O acervo legado de saida_sem_entrada pode ter guardado o dia fisico da
-    # saida. A fonte historica precisa ser unica, inclusive entre saidas orfas.
-    fontes_legadas = []
-    if motivo == 'saida_sem_entrada':
-        fontes_legadas = [t for t in turnos if t.saida is not None
-                          and _tz.localtime(t.saida.timestamp).date() == dref]
     for t in turnos:
@@ -821,3 +814,3 @@
             continue
-        if t.data_turno == dref or (len(fontes_legadas) == 1 and t is fontes_legadas[0]):
+        if t.data_turno == dref:
             return True
```

**M7 — marca desconhecida absolve.** H13, linha 204, espera R e receberá V.

```diff
@@ -805,2 +805,5 @@
     chave = chave_do_turno(chamado)
+    if chave is not None and not any(t.entrada is not None and
+            chave_do_turno(entrada_timestamp=t.entrada.timestamp) == chave for t in turnos):
+        chave = None
     if chave is None and any(t.data_turno == dref and (
```

**M8 — retirar teto.** H17, linha 229, espera R e receberá V.

```diff
@@ -816,4 +816,2 @@
         if t.aberto or t.entrada is None or t.saida is None or not t.cross_meianoite:
-            continue
-        if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
```

## 4. Quem-mais-lê

- Repasse e suas guardas — `app/chamados/services/disputa_emissao.py:1201,1228`.
- Causa e dono — `app/chamados/services/pergunta_no_app.py:39,186`.
- Admin, modal e fio — `app/chamados/services/acoes_disputa.py:249`; `app/chamados/views.py:927`; `app/chamados/services/fio.py:744,799`.
- Alertas e ausências — `app/ponto/management/commands/processar_alertas_turno.py:382`; `app/ponto/management/commands/processar_alertas_avancados.py:189`; `app/ponto/management/commands/detectar_ausencias.py:815`.
- Escritores existentes — `app/chamados/services/disputa_emissao.py:947,1224,1263`.

Varredura dos dublês realizada. Nenhuma incompatibilidade externa identificada estaticamente. Os dublês da fábrica conservam sua assinatura pública, inclusive `app/chamados/tests/test_e1_v9.py:439` e `app/ponto/tests/test_atela_pergunta_sem_par.py:642`. Compatibilidade na suíte [nao verificado].

## 5. Sonda somente leitura

Para executar nas duas árvores da sombra. Universo e classificação pelas fontes existentes em `app/chamados/catalogo/motor.py:24`, `app/chamados/models.py:4624-4643` e `app/chamados/juizes.py:90,2651`.

```python
import json
import logging

from django_tenants.utils import schema_context
from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato, competencia_do_chamado
from chamados.models import (
    ChamadoColaborador,
    MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA,
    MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA,
)
from chamados.services.disputa_emissao import motivo_fora_da_fabrica

logging.disable(logging.CRITICAL)

with schema_context('juliani'):
    chamados = (
        ChamadoColaborador.objects.filter(status_local__in=VIVOS)
        .select_related('colaborador__empresa', 'celula')
        .order_by('pk')
    )
    for ch in chamados.iterator(chunk_size=200):
        cat = (ch.categoria or '').lower().strip()
        sub = (ch.subcategoria or '').lower().strip()
        motivo = (
            MAPA_CATEGORIA_PARA_MOTIVO_DISPUTA.get(cat)
            or MAPA_SUBCATEGORIA_PARA_MOTIVO_DISPUTA.get(sub)
        )
        if motivo not in ('orfao_14h', 'saida_sem_entrada'):
            continue
        dia = dia_do_fato(ch)
        comp = competencia_do_chamado(ch)
        print(json.dumps({
            'colab': f'col{ch.colaborador_id:03d}',
            'chamado': ch.pk,
            'dia_do_fato': dia.isoformat() if dia else None,
            'competencia': f'{comp.ano:04d}-{comp.mes:02d}' if comp else None,
            'retorno': motivo_fora_da_fabrica(ch),
        }))

print('FIM')
```

## 6. Pendências da sessão

RED com banco, morte dos oito mutantes, Ruff, suíte inteira, repercussão da O121 e quantidade de colaboradores afetados [nao verificado]. [nao verificado]

Construção entregue para certificação pelo Code e opus verificador, conforme L-126. `app/docs/LEIS.md:148`.

## 23/12 02:52 · sessao 7b7d03d0bfb4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: certificacao pelo Code e opus | onde: app/core/tests/test_medida_turno_do_par.py:296

- Baixa registrada em B1, de 2 para 1. Única diferença no censo.
- Medidos: pareadores=9, derivações=47, A1=6, A2=15, B1=44, B2=165, nomeados=3, ocorrências de derivação=97. `app/core/medida_turno_do_par.py:335`
- RED reproduzido antes da alteração. Mutante: restaurar a contagem 2, reproduzindo a falha de igualdade. `app/core/tests/test_medida_turno_do_par.py:552`
- Quatro testes puros passaram após a alteração. Diff restrito à linha 296, com asserções preservadas. Suite inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/cartorio.py:1439, testemunha=app/core/medida_turno_do_par.py:335, RED=app/core/tests/test_medida_turno_do_par.py:555, juizes novos=0, padrao=Single Source of Truth

except/fallback novos no diff: 0, esperado 0. `app/core/tests/test_medida_turno_do_par.py:296`

## 23/12 02:44 · sessao 992c3c5096d6 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: bin/sonda_leitura.sh:235

- O lançador aceita `SONDA_ARVORE`, mas não encaminha `SONDA_EMPRESAS` e `SONDA_COMPS` ao container. Para recortes, a sessão precisa encaminhar essas duas variáveis ao Python. Vazias abrangem toda a frota das competências 11 e 12. (`bin/sonda_leitura.sh:232-241`)
- O universo oficial de x_1 considera situação e demissão. A sonda seleciona todos com marca ou célula na janela e registra a diferença perante o universo oficial. (`app/ponto/services/fechamento.py:511-568`)
- Execução e impacto na frota [nao verificado].

```python
import json
import logging
import os
import sys
from collections import defaultdict
from datetime import datetime, time, timedelta

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Empresa, Colaborador
from escala.models import CelulaDia
from escala.utils import montar_grade_prevista_periodo
from ponto.models import Batida
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.marcos import chaves_de_ocorrencia
from ponto.services.cartorio import lampadas_do_dia
from ponto.services.fechamento import universo_da_competencia
from ponto.turnos import batidas_apuraveis, CargaDaJanela

AGORA = datetime.fromisoformat("2026-12-23T00:00:00-03:00")
CAMPOS = ("minutos_realizados", "minutos_previstos", "tipo_dia",
          "realizado_turno_aberto", "realizado_sem_turno", "periodo_parcial")


def filtro(nome):
    return os.getenv(nome, "").replace(",", " ").split()


def col(cid):
    return f"col{cid:03d}"


def emitir(obj):
    print(json.dumps(obj, ensure_ascii=True, allow_nan=False), flush=True)


def fotografar(grade, ini, fim):
    # escala/utils.py:1988-2030,2246-2287
    dias = grade["dias"]
    if len(dias) != (fim - ini).days + 1:
        raise ValueError("Janela incompleta")

    marcos = grade["marcos"]
    # ponto/marcos.py:12
    chaves = list(chaves_de_ocorrencia(
        (m["tipo"], m["hora"]) for m in marcos
    ))
    resultado = {}
    for i, dia in enumerate(dias):
        cels = dia["celulas"]
        if len(cels) != len(marcos):
            raise ValueError("Regua divergente")

        # ponto/services/cartorio.py:637-776
        # Projecao das lampadas publicadas pela propria grade. [nao verificado]
        lamps = lampadas_do_dia(cels, marcos=marcos, orfas=dia.get("orfas"))
        presentes = [k for k, c in zip(chaves, cels) if isinstance(c, dict)]
        lampadas = [
            {"marco": k, "tipo": l["tipo"], "acesa": l["acesa"],
             "hora": "missing" if l["acesa"] is False else l["luz"]}
            for k, l in zip(presentes, lamps, strict=True)
        ]
        # escala/utils.py:1028-1058; escala/orfa_classe.py:121-125
        resultado[(fim - timedelta(days=i)).isoformat()] = {
            **{k: dia.get(k) for k in CAMPOS},
            "lampadas": lampadas,
            "orfas": [{"hora": o["hora"], "batida_id": o["batida_id"]}
                      for o in dia.get("razoes_orfas", ())],
        }
    return resultado


def coletar():
    erros = 0
    comps = sorted({int(x.removeprefix("2026-"))
                    for x in filtro("SONDA_COMPS")} or {11, 12})
    if not set(comps) <= {11, 12}:
        raise ValueError("Competencia fora do escopo")

    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cur:
            cur.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cur.execute("SELECT current_database(), current_schema(), current_user")
            if cur.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError("Escopo incorreto")
            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError("Transacao gravavel")

        # colaboradores/models.py:40,283,321
        empresas = Empresa.objects.all().order_by("pk")
        ids_emp = {int(x) for x in filtro("SONDA_EMPRESAS")}
        if ids_emp:
            empresas = empresas.filter(pk__in=ids_emp)
        empresas = list(empresas)
        if ids_emp and ids_emp != {e.pk for e in empresas}:
            raise ValueError("Empresa desconhecida")

        for mes in comps:
            comp = f"2026-{mes:02d}"
            for emp in empresas:
                # ponto/janelas.py:66
                ini, fim = janela_fechamento(mes, 2026, emp)
                inicio = timezone.make_aware(datetime.combine(ini, time.min))
                limite = timezone.make_aware(
                    datetime.combine(fim + timedelta(days=1), time.min))

                # Universo do molde x_1: ponto/services/fechamento.py:511
                oficial = set(universo_da_competencia(
                    mes, 2026, emp.pk).values_list("pk", flat=True))

                # ponto/models.py:12,27-28; escala/models.py:1793,1839-1843
                fatos = set(Batida.objects.filter(
                    colaborador__empresa_id=emp.pk,
                    timestamp__gte=inicio, timestamp__lt=limite
                ).values_list("colaborador_id", flat=True))
                fatos.update(CelulaDia.objects.filter(
                    colaborador__empresa_id=emp.pk, data__range=(ini, fim)
                ).values_list("colaborador_id", flat=True))

                pessoas = list(Colaborador.objects.filter(
                    pk__in=fatos).select_related("empresa").order_by("pk"))
                emitir({"escopo": {
                    "comp": comp, "empresa": emp.pk,
                    "ini": ini.isoformat(), "fim": fim.isoformat(),
                    "pessoas": [col(c.pk) for c in pessoas],
                    "fora_molde": len(fatos - oficial),
                    "molde_sem_fato": len(oficial - fatos),
                    "grade_por_turno": settings.GRADE_POR_TURNO,
                }})

                # Bordas de apuracao: ponto/janelas.py:12
                lo, hi = limites_das_batidas_da_apuracao(ini, fim)
                marcas = defaultdict(list)
                # ponto/turnos.py:3002
                for b in batidas_apuraveis(None, lo, hi).filter(
                    colaborador_id__in=fatos
                ).order_by("colaborador_id", "timestamp", "pk"):
                    marcas[b.colaborador_id].append(b)

                # ponto/turnos.py:3314-3350; escala/utils.py:2541-2556
                carga = CargaDaJanela(pessoas, ini, fim, dias_anteriores=1)
                for c in pessoas:
                    try:
                        with transaction.atomic():
                            # escala/utils.py:2299-2308
                            g = montar_grade_prevista_periodo(
                                c, marcas[c.pk], dias=(fim - ini).days + 1,
                                ref=fim, agora=AGORA, carga=carga)
                            linha = {
                                "comp": comp, "empresa": emp.pk, "col": col(c.pk),
                                "dias": fotografar(g, ini, fim),
                                # escala/utils.py:2283-2287
                                "sobras_sem_dia": g.get("sobras_sem_dia", []),
                            }
                            serial = json.dumps(linha, allow_nan=False)
                        print(serial, flush=True)
                    except Exception as erro:
                        erros += 1
                        print("ERRO", type(erro).__name__, col(c.pk),
                              comp, file=sys.stderr, flush=True)
    return erros


logging.disable(logging.CRITICAL)
try:
    erros = coletar()
except Exception as erro:
    print("ERRO_COLETA", type(erro).__name__, file=sys.stderr)
    raise SystemExit(1) from None

if erros:
    print("ERROS", erros, flush=True)
    raise SystemExit(1)
print("FIM", flush=True)
```

```python
import json
import sys
from collections import defaultdict
from datetime import date, timedelta


def exigir(ok, motivo):
    if not ok:
        raise SystemExit(motivo)


def ler(path):
    with open(path, encoding="utf-8") as f:
        linhas = [x.strip() for x in f if x.strip()]
    exigir(linhas and linhas[-1] == "FIM" and linhas.count("FIM") == 1,
           "Coleta incompleta")

    escopos, pessoas = {}, {}
    for linha in linhas:
        if not linha.startswith("{"):
            continue
        r = json.loads(linha)
        if "escopo" in r:
            e = r["escopo"]
            k = e["comp"], e["empresa"]
            exigir(k not in escopos, "Escopo duplicado")
            escopos[k] = e
        else:
            k = r["comp"], r["empresa"], r["col"]
            exigir(k not in pessoas, "Pessoa duplicada")
            pessoas[k] = r

    exigir(bool(escopos), "Sem escopo")
    esperado = set()
    for k, e in escopos.items():
        ini, fim = map(date.fromisoformat, (e["ini"], e["fim"]))
        dias = {(ini + timedelta(days=i)).isoformat()
                for i in range((fim - ini).days + 1)}
        for c in e["pessoas"]:
            chave = (*k, c)
            esperado.add(chave)
            exigir(chave in pessoas and set(pessoas[chave]["dias"]) == dias,
                   f"Janela divergente {chave}")
    exigir(esperado == set(pessoas), "Universo incompleto")
    return escopos, pessoas


def enderecos(pessoa):
    out = defaultdict(set)
    for dia, linha in pessoa["dias"].items():
        for sobra in linha["orfas"]:
            if sobra["batida_id"] is not None:
                out[sobra["batida_id"]].add(dia)
    return out


def chave_lampadas(linha):
    return {tuple(l["marco"]): l["acesa"] for l in linha["lampadas"]}


def mostrar(classe, registros):
    print(classe, "dias", len(registros),
          "pessoas", len({r[0] for r in registros}))
    for r in registros if classe in "ADE" else registros[:10]:
        print(classe, json.dumps(r, ensure_ascii=True))


ea, a = ler(sys.argv[1])
eb, b = ler(sys.argv[2])
exigir(ea == eb and set(a) == set(b), "Universos divergentes")

for comp in sorted({k[0] for k in ea}):
    classes = {c: [] for c in "ABCDE"}
    pessoas = dias = fa = fb = 0
    fpa, fpb, fm = set(), set(), set()

    for k in sorted(a):
        if k[0] != comp:
            continue
        c = k[2]
        x, y = a[k], b[k]
        pessoas += 1
        dias += len(x["dias"])

        fa += len(x["sobras_sem_dia"])
        fb += len(y["sobras_sem_dia"])
        if x["sobras_sem_dia"]:
            fpa.add(c)
        if y["sobras_sem_dia"]:
            fpb.add(c)
        if x["sobras_sem_dia"] != y["sobras_sem_dia"]:
            fm.add(c)

        ox, oy = enderecos(x), enderecos(y)
        movidos = set()
        for pk in ox.keys() & oy.keys():
            saiu, entrou = ox[pk] - oy[pk], oy[pk] - ox[pk]
            if saiu and entrou:
                movidos.update(saiu | entrou)

        for d, p in sorted(x["dias"].items()):
            q = y["dias"][d]
            lp, lq = chave_lampadas(p), chave_lampadas(q)
            pares = [(lp[m], lq[m]) for m in lp.keys() & lq.keys()]
            if any(u is True and v is False for u, v in pares):
                classes["A"].append((c, d, p["lampadas"], q["lampadas"]))
            if any(u is False and v is True for u, v in pares):
                classes["B"].append((c, d, p["lampadas"], q["lampadas"]))
            if d in movidos:
                classes["C"].append((c, d, p["orfas"], q["orfas"]))
            for cls, campo in (("D", "minutos_realizados"), ("E", "periodo_parcial")):
                if p[campo] != q[campo]:
                    classes[cls].append((c, d, p[campo], q[campo]))

    print("COMP", comp, "PESSOAS", pessoas, "DIAS", dias)
    for cls, registros in classes.items():
        mostrar(cls, registros)
    print("F", "sobras antes/depois", fa, fb,
          "pessoas antes/depois", len(fpa), len(fpb),
          "pessoas alteradas", len(fm))

    for grupo in ("AB", "ABCDE"):
        uniao = {(r[0], r[1]) for cls in grupo for r in classes[cls]}
        print("UNIAO", grupo, "dias", len(uniao),
              "pessoas", len({c for c, d in uniao}))
    print("UNIAO PESSOAS A-F", len({r[0] for rs in classes.values()
                                   for r in rs} | fm))
```

## 23/12 02:41 · sessao d1bb34869c15 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: DIFF 10/11/12 | onde: app/ponto/tests/test_contract_no_batida_date.py:257

1. **Sim, pelo delta fornecido.** Apenas a linha 257 passa de P para J, com novo motivo. Nenhum arquivo de produção aparece no patch. Comparação independente entre hashes [nao verificado]. `x_1_delta.patch:1-13`

2. **Motivo verdadeiro quanto ao dia de turno das marcas.** As quatro portas foram conferidas:

   - Escritor: dia transportado ou T1 pela tentativa. `app/ponto/registro_batida.py:210-215`
   - Flip: T1 da marca existente. `app/ponto/services/flip_batida.py:65-72`
   - Materialização: dia da pergunta ou âncora validada. A primeira entrada confirmada conserva a exceção civil. `app/chamados/services/materializacao.py:636-656,953-963,1874-1884`
   - O121: representante da competência previamente selecionada, inclusive de fato civil declarado. `app/ponto/services/fechamento.py:2082-2090`

   Nenhuma outra substituição indevida do dia julgado foi identificada nesse delta.

3. **Catraca íntegra.** Executei `_registro()` em memória: **26 lugares J**. Lugar novo e lugar desaparecido geram diferenças rejeitadas. Linha repetida levanta `ValueError`. Controle de 52 testes verde e M_1 vermelho conforme anexo. `app/ponto/tests/test_contract_no_batida_date.py:390-435`; `x_5_provas.txt:2-4`

4. **B1 deixa de bloquear.** O aval autoriza conservar J com motivo quando falta prova. Nenhum outro bloqueio consta de x_3. `x_4_aval.txt:10,18`; `x_3_laudo_E.md:1`

   Permanecem as duas filas anteriores:

   - **FILA F1:** portas herdadas fora de F6, incluindo regularização externa confirmada. `app/chamados/services/regularizacao_ext.py:67-98`
   - **FILA F2:** selo comprova presença do argumento, sem comprovar seu conteúdo. O produtor concreto continua sendo a materialização da primeira entrada, cujo lugar permanece J. `app/ponto/tests/test_contract_no_batida_date.py:445-452`; `app/chamados/services/materializacao.py:1874-1884`

5. **Mensagem do pouso:** guarda e normalizadores da causa E, com dívida J em 26. A primeira entrada confirmada ainda entrega o dia civil à guarda e permanece J. `app/ponto/tests/test_contract_no_batida_date.py:257,343-344`

DIFF 10/11/12 e inteira no hash final [nao verificado].

## 23/12 02:40 · sessao 59559ad50a77 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: fechar testes da F e declarar saldos | onde: CLAUDE.md:166-175 [nao verificado]

**1. F6**

- **(a)** Com troca, 420/170 pela L-132: “par depois da troca e jornada NOVA do dia seguinte”. Sem troca, 590/0 pela L-085 e pelo envelope vigente. (app/docs/LEIS.md:155,119; app/ponto/turnos.py:306-317)
- **(b)** Os dois vínculos chegam à carga real, inclusive o encerrado. O defeito está adiante: cada segmento recebe batidas com pad e o DNA da janela inteira. `_vespera` recupera os marcos anteriores sem verificar a fronteira do vínculo. A fixture em memória fornece ambos os vínculos, mas simula ata vazia. Resultado com banco real [nao verificado]. (app/escala/alimentacao.py:150-160; app/ponto/turnos.py:3234-3245,1920-1968,1283-1291; app/ponto/tests/dia_batida_c1_apoio.py:126-147)
- **(c)** Sim. O x_2 registra 590/0 na base e na cópia. O x_1 preserva o julgamento do pareador. Confirmação independente da main [nao verificado]. (app/ponto/turnos.py:306-317)
- **(d)** A cura pertence à autoridade do pareamento. O saldo vivo mais próximo é DIA-ULTIMO-DIA-SALDO, item 6: “a L-132 [...] ainda nao chegou ao motor”. Sua extensão ao juiz T1 exige aval próprio. F trata destino da sobra e D trata fatia e descoberta de órfãos. (app/docs/BACKLOG.md:1944; app/docs/CORTES.md:1208-1210,1215)

**2. F9**

O corte declara “hora_fim < hora_ini = o periodo cruza a meia-noite e pertence ao dia de INICIO do turno”. Para 02:00–03:00 inteiramente em D+1, a representação civil é cadastro em D+1. A cobertura dessa parcial na jornada de D tem BO próprio registrado. (app/docs/CORTES.md:591; app/docs/BACKLOG.md:1353)

Com 1560, a main já devolve `fora` para ambas as direções. A F melhora o transporte do instante e mantém a limitação do juiz. Na base, a sobra convertida indevidamente em 120 podia dar `dentro` para E. (app/ponto/turnos.py:2710-2767,2802-2808; x_1)

**3. Legacy**

O único chamador direto de produção encontrado é o dispatcher legacy. O comentário que atribui chamada direta a `detectar_intervalo_ausente` está desatualizado: o detector lê a célula. (app/escala/utils.py:1112,2292-2308; app/ponto/management/commands/detectar_intervalo_ausente.py:29-90)

Pode ficar como saldo declarado do rollback, sujeito aos demais portões. O aval conta um J para F e a ocorrência legacy já está registrada como E. A justificativa desse E permanece defeituosa. “Satisfeitos os demais portoes, a obra pousa com a lista do que falta.” (app/docs/CORTES.md:1210,1217; app/ponto/tests/test_contract_no_batida_date.py:233; CLAUDE.md:169-175)

**4. Destino dos testes** [nao verificado]

Pela L-110, “o codigo de hoje nao e gabarito do codigo novo”. (app/docs/LEIS.md:138)

| Teste | Decisão | [nao verificado]
|---|---|
| F6, ambos os arquivos | Retirar da entrega, registrar saldo com expectativa 420/170. (app/docs/BACKLOG.md:1944) |
| F9, período integral | Corrigir a expectativa para `fora/fora` com 1560. Preservar a prova direcional 23:00–02:00 e registrar o BO da madrugada integral. (app/docs/CORTES.md:591,766; app/docs/BACKLOG.md:1353) |
| F4/F5 legacy | Retirar da entrega com saldo explícito de rollback. (CLAUDE.md:169-175; app/docs/CORTES.md:1210) |

**5. Volta**

Fecho da mesma volta, enquanto se trata da certificação da mesma entrega. O rito prevê “vermelho volta ao construtor sem gastar verificador”. Nova construção fica sujeita ao teto expresso do aval. (CLAUDE.md:150-154; app/docs/CORTES.md:1201)

**6. DECIDIDO PELA LEI L-110, L-132 e CLAUDE.md:166-175:** fechar a F com a prova do destino julgado, corrigir testes e dublês, declarar os saldos e respeitar o teto. Pouso condicionado à suíte e demais portões, ainda [nao verificado]. [nao verificado]

## 23/12 02:37 · sessao 7e9842aa1f83 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: verificador e suite pela sessao | onde: app/ponto/tests/test_contract_no_batida_date.py:257

- Alterada exatamente uma linha de P para J. `_so_a_data` permanece P (:343–344).
- Contagem pela função `_registro`: 25 → **26 lugares J** (:390–409).
- Sem teto fixo de J (:620).
- Mutante: restaurar P na linha 257 devolve 25 lugares J. Suite e RED [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0, padrao=Policy Enforcement Point (:257).

except/fallback novos no diff: 0, esperado 0 (:257).

## 23/12 02:36 · sessao 2bdedc2a2600 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: suite pela sessao | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:291

Diff conferido. Uma linha alterada, teto 224→225, justificativa C8 acrescentada e histórico preservado.

Mutante 224 reprova com 225 consultas segundo a medição fornecida. Execução da suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/services/cartorio.py:1439, juizes novos=0, padrao=Single Source of Truth (app/ponto/turnos.py:3041).

except/fallback novos no diff: 0, esperado 0 (app/ponto/tests/test_selo_chokepoint_escrita.py:291).

## 23/12 02:35 · sessao 5e07d814a04a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir os bloqueios F6, F9 e legacy | onde: app/escala/tests/test_dia_batida_c1.py:464

**Uma volta encerrada, com cura parcial.** O [r.md](/tmp/tmp.0FmLWqpfzJ/r.md) contém os REDs, patches dos mutantes, inversões de expectativas e censo de dublês.

### Resultado observado

- Caso de origem F2: **380 minutos em D**, nenhuma sobra em D+1. Nasceu verde na BASE, pois o raio limita o envelope inteiro do turno (`app/escala/utils.py:217-223,661-665`).
- A bateria sem banco registrou 21 testes passando e uma falha, F6 (`app/escala/tests/test_dia_batida_c1.py:464`).
- A catraca por sítio passou (`app/ponto/tests/test_contract_no_batida_date.py:430-438`).

### Bloqueios

- **F6:** o juiz atribuiu os dois pares a D, produzindo 590/0 minutos, contra os 420/170 exigidos (`app/ponto/turnos.py:73-90,306-316`).
- **F9:** o deslocamento 1560 foi preservado. O juiz atual ainda responde `fora` para E02:00 no período 02:00–03:00 da madrugada seguinte (`app/ponto/turnos.py:2730-2737`).
- **Legacy:** antecipar o julgamento acrescentaria pelo menos um SELECT no caminho sem carga e sem sobra anterior. O sítio civil permanece explícito (`app/escala/utils.py:843,1139-1144`).
- **Convergência com ata real, tetos de consultas, suite inteira e DIFF de minutos:** [nao verificado]. [nao verificado]

### Mutantes

| Mutante | Alteração ensaiada | Resultado local |
|---|---|---|
| M1 | Data civil na sobra livre | F14 falhou |
| M2 | Linha produtora na sobra alinhada | F3 falhou |
| M3 | Saída procurada em D+1 | F2 simétrico falhou |
| M4 | Vigia pela data civil | Sonda perdeu a ocorrência |
| M5 | Identidade por HH:MM | F8 removeu a PK errada |
| M6 | Minuto civil da órfã | F9 recebeu 120 |
| M7 | Direção descartada | F9 recebeu `None` |
| M8 | Dia desconhecido preenchido | F11 fabricou sobra na vizinha |
| M9 | Madrugada inteira na véspera | F3 falhou |
| M10 | Data civil no legacy | Equivalente ao código ainda vigente |

Patches e asserções individualizados no [r.md](/tmp/tmp.0FmLWqpfzJ/r.md). Certificação pelo Code e opus [nao verificado].

LEI-AKITA: origem=app/escala/utils.py:1965,2031; testemunha=app/ponto/turnos.py:3119; RED=app/escala/tests/test_dia_batida_c1.py:375-484; quem-mais-le=censo no r.md; juizes novos=0; padrao=Single Source of Truth.

except/fallback novos no diff: **0, esperado 0**.

## 23/12 02:26 · sessao e39f86697f12 · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: encerrar pela opção (b) do aval | onde: app/templates/chamados/meu_atendimento.html:567

## Bloqueios

**1. BLOQUEIA — a atualização pode descartar outra resposta em andamento.**

O controle de concorrência considera apenas POSTs iniciados. Preencher outra pergunta ou abrir sua confirmação não altera `revisao`. O sucesso da primeira pergunta pode, portanto, substituir todos os cartões enquanto a segunda está sendo respondida. `app/templates/chamados/meu_atendimento.html:557-568,575-579,622-623`

Há dois efeitos comprováveis pelo código:

- Uma hora preenchida em outra pergunta desaparece quando o novo relógio é montado com os campos vazios. Perder rascunhos durante uma recarga completa já era possível na base. `app/templates/chamados/partials/_card_atendimento.html:124-142` e `app/templates/chamados/meu_atendimento.html:304-329`.
- **Regressão nova:** uma confirmação aberta pode sobreviver à substituição do formulário. Ao confirmar, o callback usa o formulário removido e `enviar()` retorna silenciosamente por `!f.isConnected`. A pessoa confirmou, mas nenhum POST acontece. Os produtores reais são os formulários de escape e a confirmação de horário. `app/templates/chamados/partials/_card_atendimento.html:174-179`, `app/templates/core/_dialogo.html:228-243` e `app/templates/chamados/meu_atendimento.html:267-270,499-501,575`.

O mesmo alcance afeta o campo livre, cuja resposta assíncrona pode chegar depois da remoção do cartão que deveria exibir a mensagem. Isso alcança formulários protegidos por T8. `app/templates/chamados/meu_atendimento.html:221-236,567` e `app/chamados/views.py:1143-1166`.

**2. BLOQUEIA — regressão de compatibilidade com JavaScript legado.**

A tela tem contrato explícito de funcionamento em iPhone/WebView antigo. A nova interceptação introduz dependências sem verificar sua disponibilidade. `app/chamados/tests/test_contract_js_colab_legado.py:1-22` e `app/templates/chamados/meu_atendimento.html:513-517,575-594,638-649`.

- Sem `async` ou `Map`, a montagem do transporte falha e permanece o envio nativo, reproduzindo o mecanismo do passo 10.
- Com a interceptação montada, mas sem `AbortController`, até um envio online termina em aviso de falta de confirmação, sem POST. `app/templates/chamados/meu_atendimento.html:589-594,631-635`.
- Sem `isConnected`, o envio retorna silenciosamente antes de qualquer aviso. `app/templates/chamados/meu_atendimento.html:575`.

Essas consequências são determinísticas nas respectivas condições. A versão e as capacidades do Safari utilizado no smoke estão [nao verificado].

## 1. Passo 10

| Situação | Resultado pelo código |
|---|---|
| Sem rede antes do toque | Permanece na tela original, conserva a resposta e libera os botões. Aviso de falta de confirmação. `meu_atendimento.html:511,590-594,631-635` |
| Rede cai durante o POST | Mesmo tratamento. O resultado da gravação permanece desconhecido. `meu_atendimento.html:590-594,631-635` |
| POST gravado, resposta perdida | Valor preenchido, botão livre e pedido de conferência antes de reenviar. `meu_atendimento.html:511,526-535,631-635` |
| POST confirmado, GET falha | Exibe a mensagem de sucesso do servidor, informa que a atualização falhou e oferece **Atualizar atendimento**. `meu_atendimento.html:538-543,623-629` |

Nos quatro casos, o segundo toque no botão de resposta pode iniciar novo POST depois da liberação. O botão **Atualizar atendimento** executa apenas GET. `app/templates/chamados/meu_atendimento.html:573-594,651-665`.

A cura do transporte contempla o caso de origem em navegador compatível. Smoke no iPhone [nao verificado].

## 2. Gravação, trava e Voltar

Os dois caminhos chegam a `enviar(f)`. Os formulários irmãos compartilham a mesma URL e a mesma trava. Durante a requisição, os dois botões ficam desabilitados. `app/templates/chamados/meu_atendimento.html:573-587,638-649`.

**FILA 1 — duplicidade após resultado incerto.** Aos 15 segundos, o navegador aborta sua espera e libera a trava. O código do servidor pode continuar executando. Um segundo toque pode produzir outro ato `RESPOSTA` para a mesma pergunta viva. `app/templates/chamados/meu_atendimento.html:510-524,631-635` e `app/chamados/services/disputa_emissao.py:1654-1691,1700-1740`.

A ausência de idempotência já existe na base. Há inclusive teste de caracterização que exige dois registros de auditoria para duas submissões da mesma resposta. `app/chamados/tests/test_porta_resposta_pergunta.py:196-223`. O timeout introduz uma janela adicional para esse risco, e T3 expressamente determina a liberação após resultado incerto.

No Voltar por bfcache, os controladores são abortados e as travas liberadas. A situação do POST anterior no servidor continua desconhecida. `app/templates/chamados/meu_atendimento.html:668-687`.

Reenvio automático: nenhum no transporte implementado. `app/templates/chamados/meu_atendimento.html:588-635`.

## 3. Contrato do servidor

As saídas explícitas da view autenticada conferem.

| Caminho | Produtor real |
|---|---|
| Sem vínculo | `app/chamados/views.py:1275-1278` |
| Pergunta inexistente ou que deixou de estar viva | `app/chamados/views.py:1281-1288` |
| Hora sem interação | `app/chamados/views.py:1310-1315` |
| Recusa do escritor | `app/chamados/views.py:1320-1323` |
| Sucesso, inclusive correção de resposta anterior | `app/chamados/views.py:1316-1324` |

Todas essas saídas usam `resposta_acao`, que devolve 204 com `HX-Trigger` contendo `showToast.msg` e `showToast.tipo` quando recebe `HX-Request: true`. O navegador exibe o texto original da recusa. `app/core/respostas.py:160-181` e `app/templates/chamados/meu_atendimento.html:609-617`.

**FILA 2 — falha posterior à gravação.** Existe trabalho executado depois do bloco transacional da resposta, incluindo resgate do chamado e materialização de ausência. Uma exceção propagada nessa etapa pode impedir o 204 mesmo depois da gravação. É uma possibilidade existente na base, tratada pelo novo aviso de resultado incerto. `app/chamados/services/disputa_emissao.py:1736-1742,1765-1770` e `app/templates/chamados/meu_atendimento.html:605-606`. Ocorrência efetiva [nao verificado].

Autenticação e CSRF também podem produzir respostas externas ao envelope normal, tratadas pelo transporte. `app/chamados/views.py:1269`, `app/config/settings/base.py:54-60` e `app/templates/chamados/meu_atendimento.html:596-607`.

## 4. GET, cache e ouvintes

O service worker procura pela requisição exata. O parâmetro exclusivo impede o reaproveitamento da entrada antiga da URL comum. Essas consultas ao Meu Atendimento também ficam fora dos dois ramos que gravam no Cache Storage. `app/static/sw.js:29-30,53-85` e `app/templates/chamados/meu_atendimento.html:546-551`.

A checagem de fechamento do HTML corresponde às duas cascas reais, e os elementos exigidos pertencem ao template compartilhado. `app/templates/base.html:427-428`, `app/templates/base_app.html:164-165` e `app/templates/chamados/meu_atendimento.html:34,57,80,116,558-561`.

| Componente | Após a troca |
|---|---|
| Anexo | Conserva o `onchange` no novo elemento. `app/templates/chamados/partials/_card_atendimento.html:72` |
| Campo livre | Ouvinte delegado no documento. `meu_atendimento.html:221-236` |
| Declaração de hora e escape | Delegação preservada e sincronização na atualização. `meu_atendimento.html:360-411` |
| Relógio | Remontado nos elementos novos. `meu_atendimento.html:291-333` |
| Confirmações | Ouvintes delegados e atributos HTML conservados, com a falha de confirmação pendente do bloqueio 1. `meu_atendimento.html:254-271,482-502,638-649` |
| `meuAtendPos` | Continua ativo nos outros formulários. As perguntas passaram a ser excluídas e a troca restaura apenas a aba. `meu_atendimento.html:188-220,563-570` |

A montagem dos relógios e do transporte é executada sobre os nós novos, sem acumular ouvintes nesses elementos. `app/templates/chamados/meu_atendimento.html:333,568,649`.

## 5. Outros formulários e T8

As portas e os tratamentos próprios de anexo, campo livre, declaração e escape foram preservados. Férias e regularizações ficam fora do elemento substituído. `app/templates/chamados/partials/_card_atendimento.html:72`, `app/templates/chamados/meu_atendimento.html:5-34,221-236,412-468`.

O efeito indireto da troca sobre os formulários dentro dos cartões viola T8 pelo bloqueio 1. `app/templates/chamados/meu_atendimento.html:567`.

## 6. Sem script e Safari antigo

**FILA 3 — limitação preexistente do funcionamento sem JavaScript.** O formulário conserva `method="post"`, URL e CSRF. Contudo, a abertura da aba Pendências depende de JavaScript, assim como o preenchimento de `resposta_tocou` exigido para hora. O teste força a exibição da aba. `app/templates/chamados/partials/_card_atendimento.html:80-85`, `app/templates/chamados/meu_atendimento.html:65,116,344-350`, `app/chamados/views.py:1310-1315` e `app/core/tests/test_tela_do_colab_navegador_chromium.py:264,341-342`.

No Safari legado incidem as falhas do bloqueio 2. Caso `fetch` ignore o sinal de abortamento, o prazo também deixa de garantir o desfecho. O comportamento de `redirect:manual` na versão efetivamente utilizada está [nao verificado]. `app/templates/chamados/meu_atendimento.html:517-524,591-599`.

## 7. Proibidos

O diff fornecido delimita mudanças ao template Meu Atendimento e ao teste Chromium. As portas e o escritor observados permanecem com o contrato anterior. `app/chamados/views.py:1270-1324` e `app/chamados/services/disputa_emissao.py:1636-1798`.

A integridade de todos os demais arquivos em comparação independente com a base, inclusive das zonas proibidas, está [nao verificado]. A cópia não oferece histórico Git para essa comparação.

Dinheiro errado, competência exportada alterada ou corrupção de dados em produção [nao verificado].

## 8. Testes [nao verificado]

**FILA 4 — limites da cobertura e da evidência entregue.**

- O teste usa os templates reais do cartão e diálogo, mas monta uma casca artificial e substitui o produtor HTTP por listas em memória. `app/core/tests/test_tela_do_colab_navegador_chromium.py:51-105,191-246`.
- A demora usa espera real de 25 segundos no servidor e tolerância aproximada de 20 segundos na sonda. Não mede precisamente os 15 segundos nem simula gravação posterior ao abortamento. `app/core/tests/test_tela_do_colab_navegador_chromium.py:225-227,257-259,433-437`.
- O Voltar real pode passar por recarga convencional. A asserção verifica botão livre, sem exigir documento restaurado por bfcache. `app/core/tests/test_tela_do_colab_navegador_chromium.py:319-328,491-492`.
- Os casos HTTP exercitam perguntas sucessivas. Faltam a resposta vizinha preenchida, a confirmação pendente durante GET e os outros formulários em curso, precisamente os caminhos do bloqueio 1. `app/core/tests/test_tela_do_colab_navegador_chromium.py:302-328,480-494`.
- Pelo diff apresentado, as asserções existentes conservaram os valores esperados. A observação passou de `formdata` para a entrada de `fetch` em dois testes, e o cenário sem script ganhou prova HTTP. `app/core/tests/test_tela_do_colab_navegador_chromium.py:534-537,602-612,635-662`.

O x_6 declara controle verde, RED e oito mutantes mortos, além de 21.489 testes na suíte. Não contém os detalhes das asserções que mataram cada mutante. Execução independente e certificação caso a caso [nao verificado]. [nao verificado]

**Parecer:** reprovação pelos dois bloqueios acima. O aval determina o encerramento pela opção (b) diante de bloqueio nesta última volta. `x_2_aval.txt:2` e `CLAUDE.md:166-172`.

## 23/12 02:24 · sessao 401ab7071998 · DIA-DA-BATIDA-JUIZ-UNICO · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/chamados/services/materializacao.py:1874

Quantidade atingida em produção [nao verificado].

A associação da marca segue a janela de reuso de 60 segundos e a chave exata do escritor. `app/ponto/registro_batida.py:185-201`. O vínculo histórico individual permanece [nao verificado].

```python
from collections import defaultdict
from datetime import timedelta
from django.utils import timezone
from chamados.models import PerguntaDisputa, MOTIVOS_DATA_EVENTO_NA_RESPOSTA
from chamados.juizes import q_respondida_com_texto  # app/chamados/juizes.py:1777
from chamados.services.materializacao import (
    instante_da_resposta_data_hora,  # app/chamados/services/materializacao.py:1847
    _dia_do_plantio,                 # app/chamados/services/materializacao.py:636
)
from ponto.turnos import (
    batidas_apuraveis,               # app/ponto/turnos.py:2997
    dia_do_turno_da_batida,          # app/ponto/turnos.py:3084
)
from ponto.janelas import (
    periodo_apuracao_atual,         # app/ponto/janelas.py:36
    corte_da_empresa,               # app/ponto/janelas.py:47
)
from ponto.models import FechamentoMensal  # app/ponto/models.py:403

class ErrosParser(list):
    def append(self, mensagem):
        raise  # Propaga a excecao original capturada pelo parser:1859.

def competencia(dia, corte):
    fim = periodo_apuracao_atual(dia, corte)[1]
    return fim.year, fim.month

def status(c, comp):
    return FechamentoMensal.objects.filter(
        colaborador=c, ano=comp[0], mes=comp[1]
    ).values_list("status", flat=True).first() or "sem_fechamento"

def rotulo(comp):
    return f"{comp[1]:02d}/{comp[0]}" if comp != (0, 0) else "anteriores"

ps = list(PerguntaDisputa.objects.filter(
    q_respondida_com_texto(), tipo_resposta="data_hora",
    motivo__in=MOTIVOS_DATA_EVENTO_NA_RESPOSTA,
).select_related("disputa__colaborador").order_by("pk"))

nm = batidas_apuraveis(None).filter(origem="disputa_ancora").count()
print("UNIVERSO respostas", len(ps), "vazio" if not ps else "")
print("UNIVERSO marcas vivas", nm, "vazio" if not nm else "")

grupos = defaultdict(list)
grupos[(0, 0)] = []
divergentes = []
erros = 0
tol = timedelta(seconds=60)

for p in ps:
    col = f"col{p.disputa.colaborador_id:03d}"
    try:
        c = p.disputa.colaborador
        ts = instante_da_resposta_data_hora(p, ErrosParser())
        dp = _dia_do_plantio(p, ts)
        vivas = batidas_apuraveis(c)
        b = vivas.filter(tipo="E", timestamp__range=(ts-tol, ts+tol)).first()
        if b is None:
            b = vivas.filter(timestamp=ts).first()
        dj = (dia_do_turno_da_batida(c, b) if b is not None
              else dia_do_turno_da_batida(c, tentativa=(ts, "E")))
        if dp is None or dj is None:
            raise ValueError("dia indisponivel")

        # Mesma conta da guarda: app/ponto/janelas.py:101-114.
        corte = corte_da_empresa(c.empresa_id)
        cp, cj = competencia(dp, corte), competencia(dj, corte)
        divergiu = dp != dj
        cruzou = cp != cj
        fechado = False
        if divergiu:
            sp, sj = status(c, cp), status(c, cj)
            fechado = cruzou and sj in ("aprovado", "exportado")
            divergentes.append((
                col, dp, dj, timezone.localtime(ts).strftime("%H:%M"),
                "com_marca" if b else "sem_marca",
                rotulo(cp), sp, rotulo(cj), sj,
            ))
        chave = cj if cj >= (2026, 9) else (0, 0)
        grupos[chave].append((col, divergiu, cruzou, fechado))
    except Exception as e:
        erros += 1
        print("ERRO", col, type(e).__name__)

print("COMP respostas pessoas divergentes cruzam juiz_fechado_destas")
for comp, linhas in sorted(grupos.items()):
    print(rotulo(comp), len(linhas), len({r[0] for r in linhas}),
          sum(r[1] for r in linhas), sum(r[2] for r in linhas),
          sum(r[3] for r in linhas))

print("PESSOAS_ATINGIDAS", len({r[0] for r in divergentes}))
print("COL PLANTIO JUIZ HORA MARCA COMP_PLANTIO STATUS COMP_JUIZ STATUS")
for linha in sorted(divergentes):
    print(*linha)

contadas = sum(map(len, grupos.values())) + erros
rc = int(contadas != len(ps) or erros != 0)
print(f"FIM rc={rc} erros={erros}")
raise SystemExit(rc)
```

## 23/12 02:19 · sessao abc258ec1030 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: devolver ao chat a pendencia da ancora data_hora antes do DIFF da sombra | onde: app/chamados/services/materializacao.py:1884

## 1. Prova exigida pelo aval

Resposta escrita pela regra antes da leitura dos testes, considerando corte 21. [nao verificado]

| Caso | Resposta pela regra | Resposta do teste | Laudo | [nao verificado]
|---|---|---|---|
| Saída de 21/11 às 02h, turno iniciado em 20/11 | Competência 11, pela L-085 e L-090. | F1 exige novembro. `app/ponto/tests/test_dia_causa_e_guarda.py:381` | Conforme. |
| Aware de 21/11 às 02h UTC | Instante físico de 20/11 às 23h em UTC−3. Competência 11. | F3 exige novembro. `app/ponto/tests/test_dia_causa_e_guarda.py:413` | Conforme. |
| Naive administrativo de 21/11 às 02h | Data declarada de 21/11. Competência 12. | F4 exige dezembro. `app/ponto/tests/test_dia_causa_e_guarda.py:420` | Conforme. |
| Revisão C13 da saída overnight | União das competências física e julgada, conforme contrato da revisão. | F2 exige novembro e dezembro. `app/ponto/tests/test_dia_causa_e_guarda.py:406` | Conforme. |

Fundamento independente dos testes em `app/docs/LEIS.md:119,125,138`, `CLAUDE.md:127` e `app/ponto/services/fechamento.py:2463`.

**Veredito lugar por lugar na catraca**

| Lugar | Classificação conferida |
|---|---|
| `competencia_fechada`, linha 257 | **J.** A guarda recebe dia civil por uma porta de plantio que deveria entregar o dia julgado. Bloqueio demonstrado abaixo. |
| `_so_a_data`, aware, linha 343 | **P.** F3 confirma novembro pela regra. |
| `_so_a_data`, naive, linha 344 | **P.** F4 confirma dezembro pela regra. |

Os dois testes de normalização exercitam o normalizador seguido da seleção efetiva da competência, com o escritor mensal substituído por dublê. A certificação dos valores monetários permanece [nao verificado]. `app/ponto/tests/test_dia_causa_e_guarda.py:365-425`

A cópia registra os três lugares como P. O primeiro continua sem a prova integral exigida pelo aval. `app/ponto/tests/test_contract_no_batida_date.py:257,343,344`; `x_2_aval.txt:10`.

## 2. Censo das portas

Varredura textual e AST de 4.132 arquivos Python, incluindo resolução de apelidos de importação. Quatro chamadas diretas de F6 identificadas.

| Porta | Dia entregue |
|---|---|
| Escritor único | Dia transportado ou T1 pela tentativa. `app/ponto/registro_batida.py:210-215` |
| Flip | Dia julgado da marca existente. `app/ponto/services/flip_batida.py:65-72` |
| Materialização | Dia da pergunta ou âncora do plantio. `app/chamados/services/materializacao.py:953-963` |
| Composição O121 | Representante da competência previamente selecionada. `app/ponto/services/fechamento.py:2082-2090` |

### B1 — BLOQUEIA: primeira entrada data_hora entrega dia físico como dia do turno

**Produtor real:** confirmação de âncora pelo colaborador, aberta pelo supervisor. `app/chamados/services/acoes_disputa.py:219`

A cadeia é demonstrável pelo código.

- A pergunta `ancora_ausente` nasce como conversa, sem identidade de turno e sem célula. `app/chamados/services/disputa_emissao.py:1547-1554`; `app/chamados/models.py:3445-3451,3506,3552-3555`
- `_dia_de_turno_da_pergunta` devolve `None` para conversa. `_dia_do_plantio` então devolve a data física do instante declarado. A validação seguinte confere apenas se o instante cai dentro dessa data. `app/chamados/juizes.py:346-351`; `app/chamados/services/materializacao.py:636-682`
- A materialização transporta esse resultado explicitamente como `dia_da_guarda`. O escritor dispensa a consulta a T1. `app/chamados/services/materializacao.py:1874-1884`; `app/ponto/registro_batida.py:210-215`

**Contraexemplo pela regra vigente:** escala noturna 19h–07h, primeira entrada atrasada em 21/11 às 02h, sem turno anterior fechado. T1 pode atribuir essa entrada aberta à jornada de 20/11 pelo envelope da véspera. O pareador obtém as bordas inclusive do template quando inexiste mapa de DNA. `app/ponto/turnos.py:308-325,1283-1290,1504,1513-1523`

Com novembro aprovado e dezembro aberto, o plantio entrega 21/11 à guarda. F6 consulta somente dezembro e permite a criação. A competência julgada de novembro fica desprotegida. `app/ponto/janelas.py:102-114`; `app/chamados/services/materializacao.py:1880-1884`

O teste correspondente substitui `_dia_do_plantio` por uma função que devolve `VIRADA` e apenas exige o transporte desse valor. Ele certifica o transporte, deixando a atribuição do dia sem prova. `app/ponto/tests/test_dia_causa_e_guarda.py:290-304`

Ocorrência desse caso em produção e quantidade de pessoas atingidas [nao verificado].

### Demais plantios

- **Justificativa individual, retroativa e lote:** transportam o dia identificado na justificativa. A criação dessa justificativa consulta o turno aberto ou T1 pela tentativa. `app/ponto/services/justificativa.py:79-105,427,767`; `app/ponto/views.py:1817`
- **Resolver:** transporta o dia da célula, cujos marcos foram submetidos à simulação. `app/ponto/services/veredito_celula.py:452-491,591-593`
- **Disputa hora:** transporta o dia da pergunta ou a âncora legada previamente validada. `app/chamados/services/materializacao.py:782-789,1738-1759`
- **Exceção de chamado:** consulta T1 pela tentativa no escritor. `app/chamados/services/acoes_chamado.py:44-52`; `app/ponto/registro_batida.py:210-215`

### F1 — FILA: portas preexistentes fora de F6

A afirmação de que toda alteração de marca passa pela guarda é falsa.

| Produtor real | Caminho |
|---|---|
| Regularização externa confirmada | Criação com dispensa de F6, correção de tipo e timestamp por `anotar`, remoção por `apagar`. `app/chamados/views_regularizacao.py:221`; `app/chamados/services/regularizacao_ext.py:67-98,139-160` |
| Retratação humana e seu desfazimento | POST do espelho chama `retratar_batida` ou `anotar`, sem F6. `app/ponto/views.py:3512-3532`; `app/ponto/services/retratar_humano.py:185,217` |
| Recusa por geofence | Retrata diretamente. `app/chamados/services/acoes_chamado.py:279` |
| Rejeição de batida offline | Exclusão pela porta única. `app/ponto/views.py:491` |

São caminhos herdados. A regularização externa tem dispensa expressamente documentada pela O44; a retratação agenda relavra sob a L-113. A abrangência adicional de F6 nesses atos exige decisão de lei. `app/chamados/services/regularizacao_ext.py:92-98`; `app/ponto/registro_batida.py:399-409`

## 3. Recusa na virada e batida de chão

A guarda efetivamente recusa o ajuste administrativo de madrugada quando a competência do turno ou a física está aprovada/exportada. O teste E2/E3 cobre as duas direções e os dois status. `app/ponto/janelas.py:102-114`; `app/ponto/tests/test_dia_causa_e_guarda.py:63-69`

**A batida de chão permanece fora de F6.** As duas APIs e a triagem passam `autoridade_humana=False`. O escritor deriva `fato_de_chao=True` e salta integralmente a guarda. E7 exige gravação mesmo com ambas as competências aprovadas, sem consulta ao juiz da guarda nem aos mensais. `app/api/views.py:659`; `app/api/views_core.py:648`; `app/ponto/services/triagem_batida.py:715`; `app/ponto/registro_batida.py:205-217`; `app/ponto/tests/test_dia_causa_e_guarda.py:118-127`

A exceção de TXT autorizada pela O121 continua preservando F6 na outra competência sem TXT. `app/ponto/services/fechamento.py:2077-2092`; `app/ponto/tests/test_dia_causa_e_guarda.py:97-116`

## 4. Recusa por marca desconhecida

`None` explícito agora devolve “Batida fora do universo de apuração”. Uma tentativa viva normalmente recebe dia civil pelo próprio mapa de T1 quando nenhum turno a reclama. `app/ponto/janelas.py:98-99`; `app/ponto/turnos.py:3092-3109,3119-3128`

| Porta | Consequência da recusa |
|---|---|
| Aprovação de exceção | DP recebe “Batida recusada” com o motivo. O retorno antecede fechamento e notificação. `app/chamados/services/acoes_chamado.py:52-81` |
| Flip avulso | Mensagem de impedimento no espelho. `app/ponto/views.py:3500-3504` |
| Flip automático | Registra recusa quando alcança o flip; um dia desconhecido na consulta preliminar já provoca `continue`. `app/ponto/management/commands/flip_automatico.py:67-75` |
| Materialização | Registra a recusa vinculada à pergunta. O catálogo encaminha o texto desconhecido como `OUTRO`. `app/chamados/services/materializacao.py:1892-1898`; `app/chamados/catalogo/recusa.py:96-107` |

E10 e o teste de flip sem dia introduzem `None` por dublê. Não encontrei no dado fornecido uma marca viva real que tenha passado a receber essa recusa. [nao verificado] `app/ponto/tests/test_dia_causa_e_guarda.py:163-168,344-357`

## 5. Eventos sem dias julgados

O censo encontrou **13 chamadas diretas** de `recalcular_por_evento`.

| Origem | Contrato observado |
|---|---|
| Criação, anotação e exclusão de batida | Dias julgados fornecidos explicitamente. `app/ponto/registro_batida.py:278-284,451-454` |
| HE | Data declarada. `app/ponto/portas/he.py:250,549` |
| Célula | Dias da célula. `app/ponto/portas/celula.py:1462,1628` |
| Validação e aceite de folga | Datas do fato. `app/chamados/services/validacao.py:638,865` |
| Flip e Resolver | Representantes das competências selecionadas. `app/ponto/services/flip_batida.py:101-108`; `app/ponto/services/veredito_celula.py:298,658-666` |
| Justificativa avulsa | Representante explicitamente normalizado. `app/ponto/services/justificativa.py:354` |
| C13 | Dia declarado na união julgada e física. `app/ponto/services/fechamento.py:2475-2498` |

Nenhum chamador produtivo incompatível identificado nesse censo.

O instante sem dias julgados levanta `ValueError` antes do agendamento. No escritor de batida, a proteção externa captura a exceção e publica warning, conservando a marca. `app/ponto/services/fechamento.py:2320-2325`; `app/ponto/registro_batida.py:252-261,275-284`

## 6. Guarda e relavra

`dia_da_guarda` alimenta exclusivamente F6. O evento conserva `data_turno`, os dias do salvamento e as lavras já realizadas. M5 comprova a distinção. `app/ponto/registro_batida.py:215,228-236,278-284`; `app/ponto/tests/test_dia_causa_e_guarda.py:71-77`

A justificativa avulsa continua recalculando cada competência previamente selecionada. Sua mudança consiste em normalizar o representante antes da chamada. `app/ponto/services/justificativa.py:344-354`

Nenhum recálculo anteriormente previsto foi identificado como suprimido por essa alteração, excetuadas as próprias escritas recusadas pela F6. Impacto efetivo nas competências 10, 11 e 12 [nao verificado].

## 7. Adesão

**Zero chamadores identificados das duas funções retiradas**, por AST, apelidos de importação e pesquisa textual, incluindo templates, URLs, cron, comandos e strings.

As referências remanescentes são as asserções de ausência, um nome de parâmetro de subteste e registros históricos. `app/ponto/tests/test_dia_causa_e_guarda.py:464-466`; `app/chamados/tests/test_o66_classe_c_memoria.py:236`; `bin/esmeril_batida_censo_de_hoje.txt:116`

A retirada atende à L-111. `ids_com_adesao` conserva a consulta coletiva de marcas vivas. `app/docs/LEIS.md:139`; `app/ponto/services/adesao.py:31-47`

## 8. Custo e competência exportada

| Caminho | Diferença identificável |
|---|---|
| Chão | Zero consultas adicionais por F6. `app/ponto/registro_batida.py:205-217` |
| Ajuste com dia transportado | Uma consulta de corte e uma consulta conjunta de mensais, podendo economizar uma consulta mensal na virada. `app/ponto/janelas.py:47-60,101-114` |
| Ajuste que precisa de T1 | A carga adicional identificável inclui histórico, células e uma ou duas consultas de vínculos. `app/ponto/turnos.py:3170-3179,3212-3240`; `app/escala/alimentacao.py:54-80,147-160` |
| Lote | Transporta `j.data_turno` em cada item, evitando nova carga de T1. `app/ponto/views.py:1814-1824` |

O custo completo do julgamento e os tempos efetivos em produção [nao verificado].

Quanto ao gravado exportado, **existe relavra autorizada pela O121/L-113**. O escritor mensal pode atualizar números de competência entregue fora da guarda específica. Esses caminhos permanecem presentes. `app/docs/LEIS.md:160`; `app/ponto/services/fechamento.py:39-55,2330-2355,1417-1443`

O DIFF fornecido não introduz uma nova escrita direta do mensal exportado. A confirmação de zero alteração monetária atribuível à causa E depende da sombra. [nao verificado]

## 9. Asserções, RED e mutantes

- As quatro asserções removidas de adesão sustentavam a função morta cuja retirada foi autorizada pela L-111. `app/docs/LEIS.md:139`; `x_1_diff_causa_E.txt` [nao verificado quanto à base Git].
- C1 exige adicionalmente a chamada ao juiz; C10 exige consulta conjunta conservando a recusa; E3 acrescenta a conferência do dia transportado. `app/ponto/tests/test_dia_batida_c1.py:58-59`; `app/ponto/tests/test_dia_batida_leitores_c10.py:47-49`; `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:262`

### F2 — FILA: cobertura estrutural incompleta

O selo novo identifica chamadas pelo nome literal `competencia_fechada` e pela presença do argumento `data_turno`. Não resolve apelidos nem comprova a origem do valor transportado. `app/ponto/tests/test_contract_no_batida_date.py:438-452`; `app/core/medida_turno_do_par.py:86-93`

Há produtor concreto que evidencia a insuficiência desse selo: a âncora data_hora chega ao escritor pelo caminho já registrado, com o dia físico demonstrado em B1. O selo permanece satisfeito. `app/chamados/services/materializacao.py:1874-1884`

Os mutantes fornecidos cobrem retirada de argumentos, pontas da guarda, marca desconhecida, dispensa do chão, contaminação da relavra, conversão aware e código morto. Falta o mutante que substitui o dia julgado pelo dia físico **mantendo o argumento presente** em uma porta real. `x_5_provas.txt:5-12,16-17,21`; `app/ponto/tests/test_dia_causa_e_guarda.py:290-304`

A prova fornecida registra 237 testes no controle E1, 74 no E2 e 112 no E3. A inteira de `c23f63ea2` registrou três vermelhos, correspondentes aos três dublês posteriormente corrigidos nos recortes. Suíte inteira no hash final [nao verificado]. `x_5_provas.txt:1-26`

## 10. Classes de reprovação anteriores

| Classe | Conferência |
|---|---|
| Segundo juiz | B1. Dia físico da declaração substitui o julgamento T1 na guarda. `app/chamados/services/materializacao.py:653,1884` |
| Segundo escritor | Nenhum escritor novo identificado pela causa E. Criação por `registrar_batida`. `app/ponto/registro_batida.py:230` |
| Relógio | Nenhuma nova decisão pelo relógio identificada nesta causa. A exceção conserva fallback anterior para hora ausente. `app/chamados/services/acoes_chamado.py:37` |
| Derivação paralela | B1. Validação da data do slot insuficiente para estabelecer dia de jornada. `app/chamados/services/materializacao.py:659-686` |
| Selo sem mordida | F2. Presença de argumento sem prova de seu conteúdo. `app/ponto/tests/test_contract_no_batida_date.py:445` |
| Fallback | B1. A âncora civil passa a decidir F6 quando a pergunta não tem dia de turno. `app/chamados/services/materializacao.py:955,1884` |
| Except que engula | Nenhum novo identificado. O evento ordinário conserva warning da falha. `app/ponto/services/fechamento.py:2395-2405` |
| Campo com dois significados | B1. `dia_da_guarda` recebe tanto dia julgado quanto dia físico da primeira entrada. `app/ponto/registro_batida.py:182-183`; `app/chamados/services/materializacao.py:653,1884` |

**Conclusão:** dois lugares da normalização têm prova pela regra. O lugar F6 deve seguir J até a correção do bloqueio B1. `app/ponto/tests/test_contract_no_batida_date.py:257,343-344`

A sonda fornecida informa zero pessoas expostas na F6 nas competências 11 e 12, entre 601 pessoas. Ela não apresenta ocorrências individuais do plantio de âncora nem impacto monetário medido dessa passagem. `x_2_aval.txt:3`

A cópia não disponibiliza metadados Git verificáveis. A identidade do hash e a comparação integral com a main foram consideradas conforme os anexos fornecidos. [nao verificado]

_6631 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
