# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 18:05** · publicado em **20/12/2026 18:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 18:05 · sessao 46ddc4cbbf60 · MAPA-TRAVAS · sonda · origem=Code

RESUMO: saida simples | proximo: registrar aviso no RELATO e BACKLOG | onde: CLAUDE.md:233-238

### Saída da sonda f5

- Execução completa: **1/1**, conforme dado raspado. Execução independente [nao verificado].
- Arquivamentos em lote: **0/0** registros identificados. `app/chamados/services/arquivo.py:130-139`.
- Revalidações: **0/1** sem carimbo temporal utilizável no acervo integral. Existe uma revalidação com carimbo utilizável fora da janela medida. Sua data exata [nao verificado].
- Coortes com dois ou mais colaboradores: **0/0** nas duas portas. `app/chamados/views_arquivar.py:146-159`, `app/colaboradores/signals.py:71-82`.

### ENTRADA-DE-OBRA

**1. JÁ FAZ?** Parcialmente. A ordem de travamento já existe e é adquirida por item. A aquisição coletiva antecipada ainda falta nessas duas portas. `app/chamados/services/arquivo.py:170-175`, `app/chamados/models.py:2516-2524,3277-3282`.

**2. QUANTO AFETA?** Dado raspado, na janela iniciada em 21/09/2026.

| Recorte | Colabs distintos | Dia-colab | Colabs em competência entregue | Dia-colab entregue |
|---|---:|---:|---:|---:|
| Arquivamento | 0 | 0 | 0 | 0 |
| Revalidação | 0 | 0 | 0 | 0 |
| Desligamento | 0 | 0 | 0 | 0 |
| União das duas portas | 0 | 0 | 0 | 0 |
| Interseções com desligamento | 0 | 0 | 0 | 0 |

Todos os recortes retornaram `0/0`, tanto pelo dia do ato quanto pelo dia do fato. Juízes utilizados em `app/chamados/juizes.py:177-236,346-350` e `app/folha/export.py:668-707`.

Dinheiro errado efetivamente exportado [nao verificado]. A população observada está abaixo do corte de dez colaboradores. Cabe aviso simples pelo resultado medido. `CLAUDE.md:235-238`.

**3. CABE NA ORIGEM?** Sim. A aquisição coletiva pode ocorrer antes do primeiro item de cada lote, pela porta existente `trava_na_ordem`, que aceita conjuntos de colaboradores. `app/chamados/views_arquivar.py:146-159`, `app/colaboradores/signals.py:71-82`, `app/chamados/models.py:3277-3282`.

### Limites da sonda

- **Subestima:** operações abortadas, falhas de auditoria e fatos que deixaram de ser recuperáveis. `app/core/observ.py:94-139`, `app/chamados/juizes.py:177-236`.
- **Superestima potencialmente:** coortes reconstruídas podem reunir invocações independentes. Coincidência de colaborador e dia civil pode incluir operações sem concorrência efetiva. `app/chamados/views_arquivar.py:141-159`, `app/colaboradores/signals.py:71-82`.
- **Pode distorcer a exposição exportada:** utiliza empresa e corte atuais. A situação histórica em caso de transferência [nao verificado].

Deadlocks efetivos e prejuízo financeiro [nao verificado].

**Parecer:** saída simples, sem abertura de obra pelos números observados. `CLAUDE.md:233-238`.

## 20/12 18:03 · sessao 6ef462c2e300 · REABRIR-QUESTIONARIO-DESTRUTIVO · construtor · origem=Code

RESUMO: achado | proximo: Code confirmar o hash do ar e executar RED-CERTO | onde: app/chamados/templatetags/chamados_tags.py:12

### D1 — Cura na origem

Extraí os dois seletores para `chamados.services.reabrir_questionario`, módulo inexistente na base. A comparação por AST confirmou que ambos conservaram integralmente seus corpos.

O anúncio, a recobrança e a releitura sob a trava consultam esse mesmo módulo.

- `app/chamados/services/reabrir_questionario.py:8,24`
- `app/chamados/templatetags/chamados_tags.py:259,268`
- `app/chamados/services/acoes_disputa.py:118`
- `app/chamados/services/disputa_emissao.py:2008`

### D2 — Censo

O hash literal `52c5cb23938` não está disponível na cópia. Usei a referência local `main`, `52c5cb239f`, e o ancestral comum `90bcd7bdb`. Ambas as comparações encontraram os mesmos três imports problemáticos. A correspondência com o hash efetivamente publicado permanece [nao verificado].

| Import na base ed8173d1d | Símbolo ausente | Cura |
|---|---|---|
| `chamados_tags.py:258` | `respostas_que_o_reabrir_retira` | `chamados_tags.py:259` |
| `chamados_tags.py:265` | `pendentes_a_cobrar` | `chamados_tags.py:268` |
| `disputa_emissao.py:2007` | `pendentes_a_cobrar` | `disputa_emissao.py:2008` |

Os três sítios foram tratados.

### D3 — RED e mutante

Novo teste `test_RED_tags_novas_com_acoes_disputa_do_worker_antigo`, em `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:131`.

O teste simula a superfície de símbolos do serviço antigo em `sys.modules`, carrega as tags novas e verifica HTTP 200 e os campos `disputa_anunciada` e `corrigiveis_anunciadas` no modal e no detalhe, com contagens 1 e 0. O relógio está congelado pela classe (`:97,134-167`). [nao verificado]

**Mutante:** substituir a linha `app/chamados/templatetags/chamados_tags.py:12`

```python
from chamados.services import reabrir_questionario
```

por

```python
from chamados.services import acoes_disputa as reabrir_questionario
```

Mordida esperada no HTTP por `AttributeError` no acesso a `pendentes_a_cobrar` (`chamados_tags.py:268`).

### D4 — Preservação do contrato

As asserções existentes foram preservadas. Três testes tiveram seus pontos de instrumentação atualizados para acompanhar a extração dos seletores (`test_e4c_f5_voltaC3_reabrir.py:117`, `test_reabrir_cobra_so_a_pendente.py:439,460`, `test_saida_noturna_c45_sem_banco.py:345-373`). [nao verificado]

### Provas locais

| Prova | Resultado |
|---|---|
| RED isolado sobre ed8173d1d | `ImportError` em `pendentes_a_cobrar` |
| Controle isolado após cura | Passou nos estados respondida, mista e pendente, com contagem anunciada igual à releitura | [nao verificado]
| Mutante isolado | `AttributeError` no símbolo ausente |
| `py_compile` | 8 arquivos compilados, sem gravação de bytecode |
| `git diff --check` | Passou | [nao verificado]

Os ensaios isolados exercitaram os corpos reais em memória (`chamados_tags.py:252-278`, `acoes_disputa.py:106-118`, `reabrir_questionario.py:8-36`).

**except/fallback novos no diff: 0, esperado 0**

### Pendências de certificação

- RED-CERTO via HTTP e suíte completa [nao verificado]. [nao verificado]
- O teste sem banco parou na importação de `django.template` (`test_saida_noturna_c45_sem_banco.py:10`). [nao verificado]
- Mordida do congelamento da recobrança da rq7 [nao verificado] (`test_recobrar_questionario.py:42,96`).

LEI-AKITA: origem=app/chamados/templatetags/chamados_tags.py:265 (base), testemunha=app/chamados/services/reabrir_questionario.py:8,24, RED=chamados.tests.test_e4d_contrato_rota_b_deploy:131, quem-mais-le=censo D2, juizes novos=0, padrao=juiz unico.

## 20/12 18:03 · sessao 1f0434e8319c · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 2 | proximo: corrigir a entrega ao DP, a revalidacao da C14 e o custo dos leitores | onde: app/chamados/services/fabrica_da_celula.py:386

## 1. Achados bloqueantes

### B1 — BLOQUEIA — Pauta com informação falsa

Contraexemplo: desligado em 06/10, vínculo vigente em 07/10 e batida apurável em 07/10.

- A lavra inclui corretamente o dia e o juiz responde CADASTRO. `app/escala/services/previsto_cego.py:152-160`
- A C14 apresenta corretamente o motivo posterior ao desligamento. `app/escala/services/cadastro_realidade.py:757-760`
- A pauta afirma que nenhum vínculo cobre esse dia, embora exista vínculo. `app/chamados/services/fabrica_da_celula.py:308-311,392`

O próprio cenário de T4 admite essa falsidade, porque verifica a existência da pauta e seu prazo, sem conferir seu texto. `app/escala/tests/test_o143_batida_sem_vinculo.py:240-250,283-318`

Há uma segunda manifestação na tela. O agrupador da C14 conserva o rótulo “Batida sem vínculo”, apresentado no tooltip, mesmo quando todas as ocorrências têm vínculo. `app/escala/services/cadastro_realidade.py:136,1263`; `app/templates/escala/cadastro_x_realidade.html:20`

**É bloqueio desta fatia.** A ampliação introduz um quadro produtivo em que a entrega obrigatória comunica ao DP um diagnóstico falso. A D6 exclui a fábrica da construção autorizada, portanto a correção exige ajustar esse recorte. `app/escala/management/commands/lavrar_previsto_cego.py:75-83`; `CLAUDE.md:162-169`

O dado fornecido registra 25 dias posteriores com vínculo nas competências 10 e 11. Quantos receberiam a pauta falsa, considerando pautas preexistentes, [nao verificado].

### B2 — BLOQUEIA — Pauta preexistente pode impedir a entrega com prazo

Contraexemplo:

1. Enquanto ativo, o colaborador tem um dia passado sem turno e recebe uma pauta cadastral sem prazo pela fábrica. `app/chamados/services/fabrica_da_celula.py:203-207,370`
2. O desligamento é efetivado e existe batida posterior. `app/colaboradores/services/desligamento.py:230-232`; `app/escala/services/previsto_cego.py:139-160`
3. A O143 tenta entregar a nova ocorrência com prazo. `app/escala/management/commands/lavrar_previsto_cego.py:80-83`
4. A pauta antiga viva impede a entrega. Nenhum prazo é acrescentado à pauta existente. `app/chamados/services/fabrica_da_celula.py:333-349,382-397`

O produtor da pauta sem prazo existe em produção, e o campo `prazo` admite nulo. `app/chamados/services/fabrica_da_celula.py:206`; `app/pautas/models.py:90`

A guarda antiga está selada para ocorrências ordinárias pelo teste que exige conservar as pautas dos dois textos. A nova obrigação precisa contemplar o fato posterior, preservando a idempotência da porta. `app/escala/tests/test_o143_batida_sem_vinculo.py:178-192`

T8 cobre duas lavras começando sem pauta preexistente. O quadro acima continua descoberto. `app/escala/tests/test_o143_batida_sem_vinculo.py:386-397`

### B3 — BLOQUEIA — C14 promovida a posterior pode sobreviver à retração

Contraexemplo concreto:

1. Pessoa ativa, sem vínculo, com batida em 07/10. A lavra grava C14 ordinária, sem `data_desligamento`. `app/escala/services/previsto_cego.py:162-168`
2. O DP efetiva desligamento retroativo em 06/10. `app/colaboradores/services/desligamento.py:57-103,230-232`
3. Antes da próxima lavra, a lista transforma a assinatura em posterior ao desligamento, acrescentando a data e o detalhe somente ao dicionário da resposta. `app/escala/services/cadastro_realidade.py:1357-1360`
4. O DP retrata a única batida pela porta existente. `app/ponto/views.py:3450-3460`; `app/ponto/services/retratar_humano.py:159-195`
5. Na próxima leitura, a assinatura volta a nascer da lavra ordinária, sem `data_desligamento`. O carregador deixa de fornecer o fato posterior. Como ainda inexiste vínculo, a condição de retirada é falsa e a C14 permanece. `app/escala/services/cadastro_realidade.py:800-807,1355-1366`

A lista volta a apresentar uma ocorrência sem batida apurável. T6 cobre a retração de uma C14 originalmente lavrada como posterior, deixando descoberta a transição acima. `app/escala/tests/test_o143_batida_sem_vinculo.py:353-366`

### B4 — BLOQUEIA — O fato posterior usa horizontes temporais diferentes

A lavra nominal consulta batidas com `ate=agora`. O carregador unitário consulta `dia_das_batidas` sem esse limite. O `agora` recebido por `InsumosDoDono` não chega à nova leitura. `app/escala/services/previsto_cego.py:149`; `app/ponto/supra_juiz.py:233-239`; `app/ponto/management/commands/e6_oraculo.py:186-199`

Contraexemplo:

- Enquanto ativo, o colaborador registra uma batida às 08h e tem regularização externa confirmada para outra batida às 16h do mesmo dia.
- Às 09h, efetiva-se desligamento retroativo ao dia anterior. A lavra inclui a batida das 08h.
- Às 10h, retrata-se essa batida. A medida nominal exclui a das 16h pelo horizonte temporal. O carregador da lista encontra a das 16h e conserva a C14.

Existe produtor para o cenário. A regularização externa aceita data e hora, materializa o timestamp informado e utiliza `registrar_batida`, cujo caminho de gravação admite esse instante. `app/chamados/views_regularizacao.py:91-134,220-221`; `app/chamados/services/regularizacao_ext.py:61-73`; `app/ponto/registro_batida.py:171-230`

A diferença entre os horizontes está explícita na autoridade de carga. `app/ponto/turnos.py:3027-3053,3158-3160,3380-3383`

A ocorrência desse quadro na frota está [nao verificado]. O defeito de composição temporal é demonstrável pelo código.

### B5 — BLOQUEIA — D5 cumprida na medida nominal, violada nas novas leituras por dia

O carregador unitário acrescenta consulta ao colaborador em todo dia com vínculo. Para o desligado posterior, acrescenta ainda a consulta de existência de batida e a carga histórica usada para atribuir seu dia. `app/ponto/supra_juiz.py:203-211,226-239`; `app/escala/services/leitor_celula.py:44-54`

A lista utiliza esse carregador em cada chave `(colaborador, dia)`. Seu cache evita repetir a pergunta do mesmo dia, mas dias distintos repetem as consultas. `app/escala/services/cadastro_realidade.py:1319-1325,1351-1357`

O selo de D5 mede `medir()`. A construção da lista por `lista()` ficou fora da comparação de consultas. O acréscimo de consultas individuais viola a cláusula literal da D5. `app/escala/tests/test_o143_batida_sem_vinculo.py:523-563`

## 2. Decisões D1–D7

| Decisão | Parecer |
|---|---|
| D1 | Cumprida na lavra nominal. Inclui desligados efetivados, inclusive isentos e de empresa inativa, pela batida atribuída a dia estritamente posterior. `app/escala/services/previsto_cego.py:139-160,179-185` |
| D2 | Cumprida quanto à seleção da competência e à preservação direta do acervo. O ramo posterior utiliza as três competências, independentemente de entrega ou tranca. `app/escala/services/previsto_cego.py:130-167`; `app/escala/tests/test_o143_batida_sem_vinculo.py:320-351` |
| D3 | Cumprida na autoridade do dono. Há divergência na alimentação temporal, B4. `app/ponto/management/commands/e6_oraculo.py:101-115`; `app/ponto/supra_juiz.py:226-244` |
| D4 | Parcial. Funciona para a C14 posterior originalmente lavrada, inclusive com vínculo. Falha nas transições de B3 e B4. `app/escala/services/cadastro_realidade.py:1355-1366` |
| D5 | Cumprida no ramo nominal selado. Falha nas novas consultas individuais, B5. `app/ponto/supra_juiz.py:203-244`; `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563` |
| D6 | O diff fornecido respeita os arquivos de produção autorizados e adapta os dois dublês. A fábrica excluída apresenta os impedimentos B1 e B2. `app/chamados/services/fabrica_da_celula.py:386-397` |
| D7 | Cumprida. O desligado do teste antigo carece de data de demissão, portanto continua excluído. As asserções existentes foram preservadas. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-235` |

Para quem segue ativo, em férias ou com desligamento apenas agendado, a seleção ordinária conserva as guardas e o juiz recebe os insumos anteriores. Muda o custo da leitura unitária quando existe vínculo. `app/escala/services/previsto_cego.py:137-138,162-168`; `app/colaboradores/services/desligamento.py:27-41,94-101`; `app/ponto/supra_juiz.py:203-211`

## 3. Contrato dos campos

| Campo | Escritor e leitor | Significado |
|---|---|---|
| `data_desligamento_com_batida` | `_insumos_do_vinculo` escreve. `dono_da_divergencia` e `um_dono_por_dia` leem. `app/ponto/supra_juiz.py:239`; `app/ponto/management/commands/e6_oraculo.py:101`; `app/escala/services/cadastro_realidade.py:1357` | Data de demissão, tipo `date`, presente quando existe fato atribuído a dia posterior. |
| `data_desligamento` | Medida nominal escreve no item. O comando grava o snapshot. A lista lê e atualiza a assinatura em memória. `app/escala/services/previsto_cego.py:159-160`; `app/escala/management/commands/lavrar_previsto_cego.py:49-53`; `app/escala/services/cadastro_realidade.py:800-807,1359` | A mesma data, serializada em ISO. |
| `dono` | Juiz responde, lavra grava, lista converte em `dono_do_dia` e reconsulta o juiz. `app/ponto/management/commands/e6_oraculo.py:101-115`; `app/escala/services/previsto_cego.py:158-160`; `app/escala/services/cadastro_realidade.py:803,1353-1366,1211-1219` | Responsabilidade pela divergência daquele dia. |
| `detalhe` | `_detalhe_c14` produz, lista atualiza, HTML e PDF leem. `app/escala/services/cadastro_realidade.py:757-760,1360,1461-1465`; `app/templates/escala/cadastro_x_realidade.html:31` | Descrição da ocorrência, com as duas datas quando posterior. |
| `o_que_se_repete` | A composição da lista escreve. HTML e PDF leem. `app/escala/services/cadastro_realidade.py:1212-1219,1461`; `app/templates/escala/cadastro_x_realidade.html:31` | Rótulo da assinatura. O agrupador conserva o rótulo antigo, B1. |

O dia relevante é o atribuído pelo turno, com dia civil local para a marca sem turno reclamante. A demissão é uma data civil e a comparação é exclusiva (`dia > data_demissao`). O último turno iniciado no dia da demissão fica fora. `app/ponto/turnos.py:3027-3053,3105-3114`; `app/escala/services/previsto_cego.py:156`

O significado dos campos é compatível. A inconsistência comprovada está no horizonte temporal do fato e na revalidação de assinaturas antigas, B3 e B4. `app/ponto/supra_juiz.py:226-244`; `app/escala/services/cadastro_realidade.py:1355-1366`

## 4. Os dois caminhos de pós-demissão

Com fotografia idêntica do colaborador e das batidas, os predicados têm a seguinte equivalência:

| Quadro | `_fora(...).apos_demissao` | Ramo nominal |
|---|---|---|
| Desligado, dia posterior, com ata | Verdadeiro | Verdadeiro |
| Desligado, dia posterior, sem veredito ou sem célula | Verdadeiro | Verdadeiro |
| Dia igual à demissão | Falso | Falso |
| Demissão agendada, pessoa ativa | Falso | Falso |
| Readmitido/reativado | Falso | Falso |
| Desligado sem data | Falso | Falso |

Fontes: `app/escala/services/leitor_celula.py:29-32,38-67`; `app/ponto/supra_juiz.py:226-232`; `app/colaboradores/services/desligamento.py:315-326`.

Embora `_fora` diferencie CURA e DP pela existência de batida após a meia-noite civil, ambas as classes respondem verdadeiro a `apos_demissao`. A ata interfere na borda da demissão e da admissão. O fato específico exigido pela O50 depende depois do mapa de dias atribuídos. `app/escala/services/leitor_celula.py:29-32,51-65`; `app/ponto/supra_juiz.py:233-239`

**A classe 8 foi curada quanto à autoridade do dono.** Os dois consumidores chamam `dono_da_divergencia`, que recebe o novo insumo e responde CADASTRO. A duplicação do predicado de pós-demissão permanece, mas a divergência concreta encontrada decorre do horizonte da batida, B4. `app/escala/services/previsto_cego.py:158`; `app/ponto/management/commands/e6_oraculo.py:101-115,186-199`; `app/escala/services/cadastro_realidade.py:1353`

## 5. Censo dos chamadores

| Chamador produtivo | Efeito |
|---|---|
| Cartório, dois ramos | Usa `cadastro_do_dia` com default `para_dono=False`; classificação e protestos conservados. `app/ponto/services/cartorio.py:1336,1392-1394` |
| `emitir_furo_retroativo` | Mesma classificação. `app/ponto/management/commands/emitir_furo_retroativo.py:79,106-115` |
| Comando `supra_juiz` | Mesma classificação. `app/ponto/management/commands/supra_juiz.py:155,193-204` |
| C5 e C11 | Recebem carregador ampliado. Seus universos excluem desligados. `app/escala/services/cadastro_realidade.py:172,202,240,539,592` |
| `InsumosDoDono` | Aceita `**kw` com o campo novo. Posterior com fato tem prioridade sobre paridade, batida fora de turno e estrutura. `app/ponto/management/commands/e6_oraculo.py:101-115,186-199` |
| E6 | Pode mudar dono, contadores e coluna do CSV diagnóstico. `app/ponto/management/commands/e6_oraculo.py:382-385,405,448-455` |
| `pautas_discordantes` | A consulta preliminar conserva os argumentos antigos. A final usa o juiz ampliado; universo produtivo seleciona ativos. `app/ponto/management/commands/pautas_discordantes.py:102-118`; `app/ponto/services/pautas_dos_discordantes.py:79-84` |
| Retenção | Pergunta somente pelo defeito de folga. Resposta preservada. `app/folha/portas_retencao.py:378-389` |
| Teto / C9 | Pode publicar CADASTRO para ocorrência posterior alcançada. `app/ponto/services/teto_na_lista.py:72-86,113` |
| CXR / C12 | Pode mudar o dono do item já publicado pelo motor. `app/ponto/services/cxr_na_lista.py:99-103,145` |
| Censo de fase 12x36 | Pode mudar o dono dos dias alcançados. `app/ponto/management/commands/censo_fase_12x36.py:288-290` |
| Férias com batida | Pode mudar o dono exibido no relatório. `app/ferias/management/commands/listar_ferias_com_batida.py:53-64` |
| O143 | O novo universo lê o juiz; guarda ordinária preservada. `app/escala/services/previsto_cego.py:152-168` |
| `um_dono_por_dia` | Atualiza C14 e demais assinaturas do mesmo dia quando exige nova resposta. Pode conservar A11 quando o juiz passa a responder CADASTRO. `app/escala/services/cadastro_realidade.py:1328-1366` |

O argumento novo de `classificar_dia` permite receber o dicionário ampliado, sem alterar seus protestos. `app/ponto/supra_juiz.py:255-261,298-305`

**Dinheiro e exportação:** os caminhos examinados alteram diagnósticos, a lista e seus relatórios. O PDF da lista e o CSV do E6 podem mudar de conteúdo. O selo T5 compara integralmente fechamento, exportação TXT e células antes e depois da lavra. Alteração monetária ou do TXT entregue na frota [nao verificado]. `app/escala/views.py:756-765`; `app/ponto/management/commands/e6_oraculo.py:405,454-455`; `app/escala/tests/test_o143_batida_sem_vinculo.py:320-339`

Os fechadores que consomem a lista selecionam C7 e C8, respectivamente. O vigia do fio também lê seus dias e donos. `app/escala/management/commands/fechar_avisos_regua_na_lista.py:27-35`; `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-40`; `app/chamados/services/vigia_fio.py:192-207`

## 6. Consultas e alcance na frota

### Medida nominal

A carga histórica, as células e os vínculos são carregados por empresa. O ramo posterior reaproveita os mapas em memória e evita consultar folga por vínculo/mês. `app/ponto/turnos.py:3304-3355`; `app/ponto/supra_juiz.py:240-244`

O selo novo compara um e sete colaboradores desligados com vínculo 6x1. M8 demonstra sensibilidade à consulta individual de folga. `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563`; `x_4_placar.txt:10`

### Carregador unitário e lista

| Acréscimo | Consultas por dia |
|---|---:|
| Colaborador, quando havia vínculo | 1 |
| Existência de batida posterior pelo T4.2 | 1, quando ainda não consultada |
| Histórico apurável, células históricas e vínculos do mapa atribuído | 3, com possível consulta adicional de geradoras |

Fontes: `app/ponto/supra_juiz.py:203-239`; `app/escala/services/leitor_celula.py:44-54`; `app/ponto/turnos.py:3158,3202,3215`; `app/escala/alimentacao.py:149-161`.

O dado de x_7 informa:

| Competência | Pessoas por competência | Dias posteriores | Dias com vínculo |
|---|---:|---:|---:|
| 10 | 4 | 21 | 18 |
| 11 | 2 | 8 | 7 |
| 12 | 1 | 1 | 0 |
| Soma | 7 | 30 | 25 |

A soma representa exposições por competência. A sonda está incompleta, conforme x_7, seção 1. Confirmação independente [nao verificado].

Se os mesmos 30 dias forem reconsultados individualmente, a comparação com os mesmos dias perguntados pela BASE acrescenta aproximadamente **140 a 175 consultas somente nas operações enumeradas acima**. O custo da construção das novas linhas, dos demais leitores e das consultas na frota inteira está [nao verificado]. `app/escala/services/cadastro_realidade.py:1319-1357`; `app/ponto/supra_juiz.py:203-244`

## 7. C14 e pauta — demais quadros

- **Continua desligado e possui fato atual no mesmo dia:** a C14 posterior lavrada permanece, inclusive com vínculo e célula sem veredito. `app/escala/services/cadastro_realidade.py:1355-1366`
- **Continua desligado, mas o fato foi retratado ou deixou de pertencer àquele dia:** a retirada é adequada para assinatura originalmente posterior. B3 e B4 demonstram exceções na transição e no horizonte temporal. `app/ponto/supra_juiz.py:233-239`; `app/escala/services/cadastro_realidade.py:1361-1363`
- **Demissão desfeita:** a C14 originalmente posterior some. Uma assinatura originalmente ordinária pode continuar como ordinária se inexiste vínculo; poderá ser novamente elegível pela regra antiga. `app/colaboradores/services/desligamento.py:315-326`; `app/escala/services/cadastro_realidade.py:1361-1363`; `app/escala/services/previsto_cego.py:137-138,162-168`

Desaparecimento indevido, em fotografia estável, de C14 posterior originalmente lavrada e com batida atual válida [nao verificado].

**F1 — FILA — Pauta residual após desfazer demissão ou retratar batida.** A C14 pode sair e a pauta continuar viva. A próxima lavra com lista vazia retorna sem atuar sobre pautas anteriores. A D4 exige a retirada imediata da C14 e a D6 conserva a fábrica existente. `app/escala/management/commands/lavrar_previsto_cego.py:60-65`; `app/escala/services/cadastro_realidade.py:1361-1363`

## 8. Selos, RED e mutantes

O placar fornecido informa controle de 306 testes verdes, RED com 11 falhas e oito mutantes com `FAIL`. A volta informa 21.089 testes verdes e Ruff zero. `x_4_placar.txt:1-10`; `x_5_volta.txt:1` [nao verificado]

### RED e testes [nao verificado]

| Teste | Asserção que deve falhar na BASE | [nao verificado]
|---|---|
| T1 | Lista posterior vazia pela exclusão do desligado. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-259` |
| T2 | Isento excluído. `app/escala/tests/test_o143_batida_sem_vinculo.py:261-269` |
| T3 | Empresa inativa excluída. `app/escala/tests/test_o143_batida_sem_vinculo.py:271-281` |
| T4/T4b | Ausência da chamada esperada ao juiz para o fato posterior com vínculo. Controle ativo conserva BATIDA. `app/escala/tests/test_o143_batida_sem_vinculo.py:283-318` |
| T5/T5b | Fato posterior ausente da medida em entregue. `app/escala/tests/test_o143_batida_sem_vinculo.py:320-339` |
| Complementar T5 | Tranca elimina as competências. `app/escala/tests/test_o143_batida_sem_vinculo.py:341-351` |
| T6 | Ocorrência positiva inicial ausente. `app/escala/tests/test_o143_batida_sem_vinculo.py:353-366` |
| T7 | Controle positivo ausente. O teste também protege saída noturna e limite das três competências. `app/escala/tests/test_o143_batida_sem_vinculo.py:368-384` |
| T8 | Ocorrências posteriores ausentes. `app/escala/tests/test_o143_batida_sem_vinculo.py:386-397` |
| T9 | C14 inicial ausente, antes mesmo de desfazer a demissão. `app/escala/tests/test_o143_batida_sem_vinculo.py:399-406` |
| D5 | Primeira ocorrência nominal posterior ausente. `app/escala/tests/test_o143_batida_sem_vinculo.py:544-563` |

### Mutantes

| Mutante | Falha informada e correspondência com o selo |
|---|---|
| M1 | 11 falhas. Exclusão do desligado, coerente com T1 e demais ocorrências positivas. `app/escala/tests/test_o143_batida_sem_vinculo.py:252-259` |
| M2 | 2 falhas. T2 e T3 atingem as duas barreiras restauradas. `app/escala/tests/test_o14

[truncado em 20000 de 24171 caracteres]

## 20/12 18:02 · sessao 5c74e892cb7e · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar as sondas f4 a f6 e aplicar o criterio de ENTRADA-DE-OBRA | onde: CLAUDE.md:233-238

# MAPA-TRAVAS — Sondas de entrada de obra

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade Git independente [nao verificado].

**Condições das três sondas**

- Janela histórica de 21/09/2026 até o instante da execução. A seleção de candidatos atuais e a fotografia dos contadores abrangem o cadastro integral pertinente.
- O envelope inicia o Django no tenant configurado. Cada sonda percorre todas as empresas desse tenant. `bin/sonda_leitura.sh:234-241`.
- As competências são identificadas pelo corte efetivo da empresa, usando `janela_atual(data, empresa=None)` e `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)`. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-707`.
- Configuração proposta de custo de execução de 235 segundos, com timeout SQL de 30 segundos e rollback obrigatório. Tempo efetivo na frota [nao verificado]. O indicador `sonda completa = 1/1` certifica que a execução chegou ao fim da medição.
- Todos os resultados de produção permanecem [nao verificado].

## Fatia 4 — Normalização e credenciais

SONDA f4:
```python
from collections import defaultdict, Counter
from datetime import date, datetime, time
from functools import lru_cache
import logging
import signal
import sys

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from colaboradores.management.commands.normalizar_identificadores import (
    Command as Normalizar,
)
from colaboradores.management.commands.regerar_senhas_iniciais import (
    Command as Senhas,
)
from colaboradores.services.desligamento import esta_desligado
from core.models import LogAuditoria
from core.observ import ator_do_processo
from escala.models import CelulaDia
from ponto.models import FechamentoMensal
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


class SaidaNula:
    def write(self, s):
        return len(s)

    def flush(self):
        pass

    def isatty(self):
        return False


def ler_dry_run(cls, opcoes, extrair):
    comando = cls(
        stdout=SaidaNula(),
        stderr=SaidaNula(),
        no_color=True,
    )
    codigo = comando.handle.__func__.__code__
    achado = []

    def perfil(frame, evento, arg):
        if evento == 'return' and frame.f_code is codigo:
            achado.append(extrair(frame.f_locals))

    anterior = sys.getprofile()
    sys.setprofile(perfil)
    try:
        comando.handle(**opcoes)
    finally:
        sys.setprofile(anterior)

    return achado[0]


def medir():
    linhas = []

    def conta(rotulo, n, universo):
        linhas.append(f'f4 {rotulo} = {n}/{universo}')

    inicio = date(2026, 9, 21)
    agora = timezone.now()
    hoje = timezone.localdate(agora)
    desde = timezone.make_aware(datetime.combine(inicio, time.min))

    empresas = Empresa.objects.in_bulk()
    donos = dict(
        Colaborador.objects.order_by().values_list('pk', 'empresa_id')
    )
    todos = set(donos)

    # Selecao REAL, ramo dry-run.
    # app/colaboradores/management/commands/normalizar_identificadores.py:26-97
    cpfs, cnpjs, err_c, err_e = ler_dry_run(
        Normalizar,
        {'dry_run': True},
        lambda l: (
            {r[0] for r in l['plano_colab']},
            {r[0] for r in l['plano_emp']},
            len(l['erros_colab']),
            len(l['erros_emp']),
        ),
    )

    # Selecao REAL, apply=False.
    # app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62
    def senhas(force):
        return ler_dry_run(
            Senhas,
            {'force': force, 'matricula': None, 'apply': False},
            lambda l: (
                {r[0].pk for r in l.get('ok', ())},
                l['total'],
            ),
        )

    padrao, alvo_padrao = senhas(False)
    forca, alvo_forca = senhas(True)

    dono_cnpj = {c for c, e in donos.items() if e in cnpjs}
    inversao = cpfs & dono_cnpj

    conta('CPF planejado, colaboradores atuais', len(cpfs), len(todos))
    conta('CPF invalido, colaboradores atuais', err_c, len(todos))
    conta('CNPJ planejado, empresas atuais', len(cnpjs), len(empresas))
    conta('CNPJ invalido, empresas atuais', err_e, len(empresas))

    conta(
        'senhas modo padrao aptos, alvos do comando',
        len(padrao), alvo_padrao,
    )
    conta(
        'senhas modo force aptos, alvos do comando',
        len(forca), alvo_forca,
    )

    # Juiz de desligamento.
    # app/colaboradores/services/desligamento.py:27-54
    grupos = {
        'CPF candidato': cpfs,
        'empresa CNPJ candidata': dono_cnpj,
        'mesmo par C-E candidato': inversao,
        'senha padrao apta': padrao,
        'senha force apta': forca,
        'senha padrao apta e ja desligado': esta_desligado(lote=padrao),
        'senha force apta e ja desligado': esta_desligado(lote=forca),
        'CPF ou senha padrao candidata': cpfs | padrao,
        'CPF ou senha force candidata': cpfs | forca,
    }

    @lru_cache(None)
    def entregue(e, mes, ano):
        # app/folha/export.py:668-707
        return competencia_entregue(e, mes, ano)

    @lru_cache(None)
    def exportada_dia(e, d):
        # app/ponto/janelas.py:72-75
        _, fim = janela_atual(d, empresas[e])
        return entregue(e, fim.month, fim.year)

    rotulos_por_c = defaultdict(list)
    for nome, grupo in grupos.items():
        for c in grupo:
            rotulos_por_c[c].append(nome)

    dias = Counter()
    exp = Counter()
    colabs_exp = defaultdict(set)
    total_dias = 0

    # CelulaDia: app/escala/models.py:1841-1846,1994.
    celulas = CelulaDia.objects.filter(
        data__range=(inicio, hoje)
    ).order_by().values_list('colaborador_id', 'data')

    for c, d in celulas.iterator(chunk_size=5000):
        total_dias += 1
        rotulos = rotulos_por_c.get(c, ())
        if not rotulos:
            continue

        exportada = exportada_dia(donos[c], d)
        for nome in rotulos:
            dias[nome] += 1
            if exportada:
                exp[nome] += 1
                colabs_exp[nome].add(c)

    for nome, grupo in grupos.items():
        conta(nome + ' colab distintos atuais', len(grupo), len(todos))
        conta(
            nome + ' dia-colab de celulas existentes na janela',
            dias[nome], total_dias,
        )
        conta(
            nome + ' dia-colab em competencia entregue',
            exp[nome], dias[nome],
        )
        conta(
            nome + ' colabs com celulas em competencia entregue',
            len(colabs_exp[nome]), len(grupo),
        )

    # Trilha: app/core/models.py:285-314.
    trilha = LogAuditoria.objects.filter(
        criado_em__gte=desde,
        criado_em__lte=agora,
    )

    # Ator: app/core/observ.py:22-32.
    # Reset: app/core/credenciais.py:47-64.
    rst = list(trilha.filter(
        modelo='User',
        acao='reset_senha_adm',
        ator=ator_do_processo(
            ['manage.py', 'regerar_senhas_iniciais']
        ),
        valor_depois__mecanismo='cpf',
    ).order_by().values_list(
        'valor_depois__colaborador_id', 'criado_em',
    ))

    # Desligamento consumado.
    # app/colaboradores/services/desligamento.py:260-267
    off = list(trilha.filter(
        modelo='Colaborador',
        acao='editar',
        valor_depois__situacao='desligado',
        valor_depois__has_key='efetivado_em',
    ).order_by().values_list('objeto_id', 'criado_em'))

    def dia_pares(registros):
        return {
            (c, timezone.localdate(t))
            for c, t in registros if isinstance(c, int)
        }

    r, o = dia_pares(rst), dia_pares(off)
    uniao = r | o

    cr = {c for c, _ in r}
    co = {c for c, _ in o}
    coinc = cr & co

    conta(
        'registros reset do comando com dono identificado',
        sum(isinstance(c, int) for c, _ in rst), len(rst),
    )
    conta(
        'registros desligamento com dono identificado',
        sum(isinstance(c, int) for c, _ in off), len(off),
    )

    def historia(nome, pares, base):
        cs = {c for c, _ in pares}
        conhecidos = {(c, d) for c, d in pares if c in donos}
        e = {
            (c, d) for c, d in conhecidos
            if exportada_dia(donos[c], d)
        }

        conta(
            nome + ' colabs distintos',
            len(cs), len({c for c, _ in base}),
        )
        conta(nome + ' dia-colab de acao', len(pares), len(base))
        conta(
            nome + ' dia-colab com empresa atual conhecida',
            len(conhecidos), len(pares),
        )
        conta(
            nome + ' dia-colab em competencia entregue',
            len(e), len(conhecidos),
        )
        conta(
            nome + ' colabs com acao em competencia entregue',
            len({c for c, _ in e}), len(cs),
        )

    historia('reset comando', r, uniao)
    historia('desligamento consumado', o, uniao)

    historia(
        'mesmo dono nas duas portas durante o intervalo integral',
        {(c, d) for c, d in uniao if c in coinc},
        uniao,
    )
    historia(
        'mesmo dono e mesmo dia de registro nas duas portas',
        r & o, uniao,
    )

    conta(
        'candidatos atuais padrao com desligamento na janela',
        len(padrao & co), len(padrao),
    )
    conta(
        'candidatos atuais force com desligamento na janela',
        len(forca & co), len(forca),
    )

    # Ultimo carimbo mensal preservado.
    # app/ponto/models.py:469
    # app/ponto/services/fechamento.py:1384,1434,2069
    f = list(FechamentoMensal.objects.filter(
        colaborador_id__in=inversao,
        derivado_em__range=(desde, agora),
    ).order_by().values_list(
        'colaborador_id', 'derivado_em', 'mes', 'ano',
    ))

    fp = {(c, timezone.localdate(t)) for c, t, _, _ in f}
    fe = {
        (c, timezone.localdate(t))
        for c, t, m, a in f if entregue(donos[c], m, a)
    }

    conta(
        'pares C-E candidatos atuais com ultima derivacao mensal, colabs',
        len({c for c, _ in fp}), len(inversao),
    )
    conta(
        'carimbos mensais, dia-colab distintos',
        len(fp), len(f),
    )
    conta(
        'dia-colab de carimbo mensal com competencia entregue',
        len(fe), len(fp),
    )
    conta(
        'colabs de carimbo mensal com competencia entregue',
        len({c for c, _ in fe}), len({c for c, _ in fp}),
    )

    return linhas


def limite(*args):
    raise TimeoutError()


antigo = signal.signal(signal.SIGALRM, limite)
nivel = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.alarm(235)

try:
    with transaction.atomic():
        try:
            with connection.cursor() as cursor:
                cursor.execute(
                    'SET TRANSACTION ISOLATION LEVEL '
                    'REPEATABLE READ, READ ONLY'
                )
                cursor.execute("SET LOCAL statement_timeout = '30s'")

            linhas = medir()
        finally:
            transaction.set_rollback(True)

    for linha in linhas:
        print(linha)

    print('f4 sonda completa = 1/1')
except Exception:
    print('f4 sonda completa = 0/1')
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, antigo)
    logging.disable(nivel)
```

### Autoridades conferidas

| Função e assinatura | Autoridade |
|---|---|
| `Normalizar.handle(self, *args, **opts)` | `app/colaboradores/management/commands/normalizar_identificadores.py:26-97` |
| `Senhas.handle(self, *args, **opts)` | `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-62` |
| `esta_desligado(colaborador=None, *, lote=None, filtro=False, relacao='')` | `app/colaboradores/services/desligamento.py:27-54` |
| `ator_do_processo(argv=None)` | `app/core/observ.py:22-32` |
| `janela_atual(data, empresa=None)` | `app/ponto/janelas.py:72-75` |
| `competencia_entregue(empresa_id, mes, ano, registro=False, *, exportacoes=None)` | `app/folha/export.py:668-707` |

A instrumentação do retorno dos dois dry-runs recolhe os conjuntos produzidos pelos próprios comandos. É necessária porque as seleções estão dentro de `handle` e a apresentação dos comandos inclui dados pessoais. Toda essa apresentação é descartada. `app/colaboradores/management/commands/normalizar_identificadores.py:31-97`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:38-62`.

### Respostas da ENTRADA-DE-OBRA

| Pergunta | O que os números respondem |
|---|---|
| **Já faz?** | Os candidatos, erros de identificador e aptos dos dois modos de senha medem o universo que as validações atuais dos comandos alcançam. A normalização veta sua execução quando encontra identificadores inválidos. `app/colaboradores/management/commands/normalizar_identificadores.py:89-112`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:21-70`. |
| **Quanto afeta?** | O par C-E candidato delimita a população atual da primeira inversão. A interseção histórica reset/desligamento mede donos comuns registrados, por intervalo integral e dia civil. Os dia-colab das células e sua parcela entregue medem exposição. Dano efetivo e dinheiro errado [nao verificado]. |
| **Cabe na origem?** | A ordenação do ato pode ser tratada na entrada dos próprios comandos, antes das escritas dos identificadores e das credenciais. `app/colaboradores/management/commands/normalizar_identificadores.py:106-112`, `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`, `app/core/credenciais.py:55-57`. |

**Limite da corrida:** colaboradores com reset e desligamento registrados no mesmo intervalo são o universo observável de coincidência entre as duas portas. A trilha de reset é best effort. A população real de transações abortadas permanece [nao verificado]. `app/core/credenciais.py:58-64`, `app/core/auditoria.py:8-25`, `app/colaboradores/services/desligamento.py:260-267`.

A normalização escreve sem trilha individual específica do comando. O cruzamento entre candidatos atuais e `derivado_em` do mensal é uma medida de exposição, pois o carimbo guarda a última derivação e pode ser zerado. `app/colaboradores/services/colaborador.py:164-173`, `app/colaboradores/services/estrutura.py:25-28`, `app/ponto/services/fechamento.py:1384,1434,2069`.

Custo previsto de uma passagem integral pelo cadastro para normalização, duas seleções de senha, uma leitura projetada das células do intervalo e consultas de entrega cacheadas por competência. Tempo efetivo [nao verificado].

## Fatia 5 — Lotes de atendimento

SONDA f5:
```python
from collections import defaultdict
from datetime import date, datetime, time
from functools import lru_cache
import logging
import signal

from django.db import connection, transaction
from django.utils import timezone
from django.utils.dateparse import parse_datetime

from core.models import LogAuditoria
from chamados.models import (
    ChamadoColaborador,
    DisputaSupervisao,
    PerguntaDisputa,
    DecisaoPergunta,
)
from chamados.catalogo.motor import EVENTO_VIA
from chamados.juizes import dias_do_fato, _dia_de_turno_da_pergunta
from colaboradores.models import Colaborador
from ponto.janelas import janela_atual
from folha.export import competencia_entregue


def medir():
    linhas = []

    def emitir(rotulo, n, universo):
        linhas.append(f'f5 {rotulo} = {n}/{universo}')

    inicio = timezone.make_aware(
        datetime.combine(date(2026, 9, 21), time.min)
    )
    fim = timezone.now()

    logs = LogAuditoria.objects.filter(
        criado_em__gte=inicio,
        criado_em__lt=fim,
    ).order_by()

    grupos_a = defaultdict(set)
    grupos_r = defaultdict(set)

    arquivo, reval, deslig = set(), set(), set()

    # Registro do arquivo em lote.
    # app/chamados/views_arquivar.py:121-159
    # app/chamados/services/arquivo.py:121-139,164-175
    ar = logs.filter(
        modelo='ChamadoColaborador',
        acao='arquivar_chamado',
        valor_depois__lote='arquivar_lote',
    ).values_list(
        'objeto_id', 'criado_em', 'usuario_id', 'valor_depois'
    )

    total_ar = 0
    atribuiveis = 0

    for chid, ts, ator, foto in ar.iterator(chunk_size=2000):
        total_ar += 1
        cid = foto.get('colaborador_id')

        if not isinstance(cid, int):
            continue

        atribuiveis += 1
        dia = timezone.localdate(ts)
        arquivo.add((cid, dia, chid, ts))

        grupos_a[(
            ator,
            foto.get('silenciado_ate'),
            foto.get('corte_dias'),
        )].add(cid)

    emitir(
        'registros de arquivo com colaborador identificado',
        atribuiveis, total_ar,
    )

    # Registro da revalidacao de posto.
    # app/colaboradores/signals.py:71-82
    # app/chamados/models.py:2516-2550,2565-2571
    ds = DisputaSupervisao.objects.filter(
        contexto__revalidacoes__contains=[
            {'evento': 'posto_reativado'}
        ],
    ).order_by().values_list(
        'pk', 'colaborador_id', 'contexto'
    )

    registros_r, sem_data_r = 0, 0

    for did, cid, contexto in ds.iterator(chunk_size=1000):
        for item in contexto.get('revalidacoes', []):
            if item.get('evento') != 'posto_reativado':
                continue

            registros_r += 1
            bruto = item.get('em')

            try:
                ts = parse_datetime(bruto) if isinstance(bruto, str) else None
            except ValueError:
                ts = None

            if ts is None or timezone.is_naive(ts):
                sem_data_r += 1
                continue

            if inicio <= ts < fim:
                dia = timezone.localdate(ts)
                reval.add((cid, dia, did, ts))

                if item.get('posto_id') is not None:
                    grupos_r[(item['posto_id'], dia)].add(cid)

    emitir(
        'revalidacoes sem carimbo temporal utilizavel, acervo integral',
        sem_data_r, registros_r,
    )

    # Desligamento consumado.
    # app/colaboradores/services/desligamento.py:260-267
    dl = logs.filter(
        modelo='Colaborador',
        acao='editar',
        valor_depois__situacao='desligado',
        valor_depois__has_key='efetivado_em',
    ).values_list('objeto_id', 'criado_em')

    for cid, ts in dl.iterator(chunk_size=2000):
        if cid is not None:
            deslig.add((cid, timezone.localdate(ts), cid, ts))

    # Dia do fato pelo juiz real em lote.
    # app/chamados/juizes.py:177-236
    ids_a = {x[2] for x in arquivo}

    chs = list(
        ChamadoColaborador.objects.filter(
            pk__in=ids_a
        ).select_related('celula')
    )

    dias_ch = dias_do_fato(chs)
    donos_ch = {ch.pk: ch.colaborador_id for ch in chs}

    def fatos_a(rows):
        return {
            (cid, dias_ch[chid])
            for cid, _, chid, _ in rows
            if donos_ch.get(chid) == cid
            and dias_ch.get(chid) is not None
        }

    # Retratacoes persistidas pela revalidacao.
    # app/chamados/models.py:2554-2563,4816-4857
    # Dia real da pergunta: app/chamados/juizes.py:346-350
    dias_r = defaultdict(set)

    decisoes = DecisaoPergunta.objects.filter(
        ato=DecisaoPergunta.RETRATACAO,
        ato_em__gte=inicio,
        ato_em__lt=fim,
        ato_motivo__startswith=(
            'posto_reativado: motivo posto_desativado removido'
        ),
    ).select_related('pergunta').order_by()

    for dec in decisoes.iterator(chunk_size=1000):
        p = dec.pergunta
        dia = _dia_de_turno_da_pergunta(p)

        if dia is not None:
            dias_r[(p.disputa_id, dec.ato_em)].add(
                (p.colaborador_id, dia)
            )

    def fatos_r(rows):
        return {
            f for _, _, did, ts in rows
            for f in dias_r[(did, ts)]
        }

    # Perguntas encerradas especificamente pelo desligamento.
    # app/colaboradores/services/desligamento.py:235-246
    ids_pd = set(logs.filter(
        model

[truncado em 20000 de 51474 caracteres]

## 20/12 18:02 · sessao bab5ba938e6c · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: reduzir | proximo: medir o impacto e fechar as tres guardas de origem antes de abrir a f21g | onde: app/docs/CORTES.md:717

## 1. Julgamento dos três bloqueios da f21f

Os três bloqueios se sustentam pela leitura do código. Dois são regressões introduzidas entre f21c e f21f. O terceiro já aparecia como suspeita na f21c e ganhou demonstração pela porta real na f21f.

### A. Proteção legada da ata entregue — CONFIRMADO

**Contraexemplo, passo a passo**

1. Uma célula ordinária recebe uma ata versão 6 com impressão legada. Essa impressão contém `dna_versao` e marcos, mas omite a identidade integral do DNA. `app/ponto/services/cartorio.py:518-523`.
2. Uma regeneração autorizada modifica o DNA, conservando as pontas horárias. O gerador inclui dimensões como vínculo, tipo de escala e ciclo. `app/ponto/management/commands/gerar_celulas.py:104-112`.
3. A porta `reverter_regeneracao_dia` restaura o DNA anterior e a geradora, conserva a impressão e registra a regeneração. Existe chamador de produção com autorização expressa para a reversão. `app/ponto/portas/celula.py:1341-1373` e `app/ponto/management/commands/aplicar_col900.py:173-189`.
4. A reversão chama a relavratura com `forcar=True`. `app/ponto/portas/celula.py:547,1393-1396`.
5. O carimbo composto distingue os dois DNAs. Entretanto, a guarda reproduz o carimbo legado, que coincide justamente porque omite os campos alterados. `app/ponto/services/cartorio.py:596-608,1480-1486`.
6. Confirmada a entrega, o cartório pula a relavratura autorizada. `app/ponto/services/cartorio.py:1489-1494,1742-1746`.

**Origem:** regressão da f21f. Na f21c, a igualdade da impressão fazia a proteção ordinária devolver `False`, permitindo a lavra forçada. O delta fornecido modifica essa condição e acrescenta a reprodução legada. `x_4_delta_f21c_f21f.patch`, hunk de `cartorio.py:1437` na versão anterior.

**Enquadramento no PRINCÍPIO:** regressão criada pela volta e bug no caminho da fatia demonstrado por porta de produção. `CLAUDE.md:162-167`.

Alteração financeira efetiva, violação do TXT exportado e equivalência com a main [nao verificado]. O efeito demonstrado é impedir uma relavratura expressamente autorizada.

### B. Reconciliador subordinado à ata escalar antiga — CONFIRMADO

**Contraexemplo, passo a passo**

1. Cadastro comercial 07:00–12:00, batidas E07:00/S11:50 e duração60. A presença290 permite desconto60 e publicação das duas faltas escalares. O T1 atravessa a lavra ordinária. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-101`.
2. O administrador altera a duração para295 pela porta `salvar_tipo`. A alteração é persistida. O T1 demonstra que modificar a duração pode conservar DNA e impressão anteriores até nova lavra. `app/escala/services/cadastro_tipo.py:309-355` e `app/ponto/tests/test_intervalo_identidade_f21d.py:88-93`.
3. Para os fatos atuais, duração295 diante de presença290 produz desconto zero. A ata antiga ainda contém as duas faltas. `app/ponto/juiz_batida.py:262-273,844-854`.
4. O reconciliador lê a ata antiga, substitui `furo[dt]` pelas identidades escalares anteriores e retira o dia de `avaliado_limpo`. `app/ponto/management/commands/reconciliar_grade.py:193-201`.
5. Se houver cobrança órfã, pode relavrá-la contra essas identidades. Se houver cobrança viva, pode conservá-la. A presença dos escalares impede consultar a lei que autorizaria sua retratação. `app/ponto/management/commands/reconciliar_grade.py:228-247,308-337`.

Há outras duas manifestações da mesma origem.

- Uma falta nominal externa pode desaparecer quando `furo[dt]` é substituído integralmente. `app/ponto/management/commands/reconciliar_grade.py:200,468-502`.
- Uma mudança de isenção pela porta administrativa pode deixar a ata escalar anterior diante de um colaborador agora isento. O ramo escalar conta CREATE antes da guarda de isenção. `app/colaboradores/views.py:154-184` e `app/ponto/management/commands/reconciliar_grade.py:242-250`.

O CREATE desse ramo é contagem, sem criação efetiva de chamado nessa passagem. `app/ponto/management/commands/reconciliar_grade.py:242-247`.

**Origem:** a sobreposição da ata antiga e a inibição da retratação são introduzidas pelo delta f21c → f21f. A janela efetiva entre a alteração cadastral e a relavratura na frota permanece [nao verificado].

**Enquadramento no PRINCÍPIO:** regressão da volta, com possibilidade de conservação ou mistura silenciosa de identidades de cobrança. `CLAUDE.md:162-167`.

Existe uma dificuldade importante para a cura. `classificar_falta` também pode considerar completo um dia com falta escalar legítima, pois sua leitura nominal trabalha com os marcos externos. Retirar isoladamente o ramo novo pode voltar a retratar cobranças corretas. `app/escala/servico_jornada.py:420-487`.

### C. Publicação financeira mista — CONFIRMADO

Este é o contraexemplo mais diretamente demonstrado por um teste existente. [nao verificado]

1. O cadastro contém duas vigências sobrepostas, comercial e partido, sem célula geradora. As quatro batidas são E07:00/S12:00/E15:00/S19:00. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-459`.
2. A apuração real utiliza os dois motores. Sem geradora, ambas as fatias recebem as batidas. `app/ponto/services/fechamento.py:297-334` e `app/ponto/tests/test_intervalo_identidade_f21d.py:460-468`.
3. O resultado possui períodos normais com decisão e períodos normais sem decisão. Estes últimos contribuem HE50 positiva. `app/ponto/tests/test_intervalo_identidade_f21d.py:469-478`.
4. `tem_decisao_do_dia` verifica a existência de alguma decisão relevante. Ativada a publicação, `rubricas_por_dia` soma as cinco rubricas de todos os períodos normais sobreviventes. `app/ponto/calculador/alimentacao.py:59-64,612-619,720-731`.
5. `do_dia` substitui as rubricas e retira suas indicações de ausência de autoridade. O fechamento pode lavrar essa resposta na versão oráculo. `app/ponto/calculador/regras.py:905-919` e `app/ponto/services/fechamento.py:1504-1542`.

**Origem:** a duplicação das fatias sem geradora é histórica, registrada na O69. A publicação financeira mista já existia na f21c. O delta da f21f acrescenta a demonstração pelo teste, sem alterar os consumidores financeiros. `app/docs/BACKLOG.md:1552` e `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`.

**Enquadramento no PRINCÍPIO:** mistura silenciosa de procedências financeiras e bug provado no caminho da fatia pela porta de produção. `CLAUDE.md:162-167`.

O fechamento possui versões motor e oráculo, e a exportação utiliza a versão motor. Dinheiro efetivamente exportado errado por esse contraexemplo [nao verificado]. `app/ponto/services/fechamento.py:1504-1542`.

O texto integral de D8 está ausente dos anexos recebidos. A incompatibilidade com a condição descrita no x_1 é demonstrável pelo código. A conferência literal independente de D8 permanece [nao verificado].

## 2. Comparação com os bloqueios da f21c

| Bloqueio atual | Mesma classe causal de bloqueio anterior? | Fundamentação |
|---|---|---|
| Proteção legada | **SIM** | O x_3 descrevia «duração alterada sem invalidar a impressão». O x_1 descreve «compatibilidade legada aceita alteração de outros insumos como se fosse somente duração». Nos dois casos, a impressão usada como prova omite insumo relevante. `app/ponto/services/cartorio.py:518-523,596-608,1486`. |
| Reconciliador | **NÃO** | O x_3 descrevia «leitor residual na materialização da pergunta», que perdia o tipo da identidade escalar. O x_1 descreve a prevalência da ata antiga sobre fatos atuais. A identidade agora sobrevive, mas ganha autoridade indevida sobre a cobrança vigente. `app/chamados/services/materializacao.py:556-562` e `app/ponto/management/commands/reconciliar_grade.py:193-201,308-309`. |
| Publicação mista | **NÃO** | O bloqueio financeiro do x_2 era «HE noturna no portador aberto comercial», situado no escritor do motor. A mistura era sua **FILA 1**, descrita como «HE publicada soma todos os períodos normais sobreviventes». A f21f comprova essa segunda classe pela composição real. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` e `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`. |

Portanto, há reincidência causal na impressão, regressão na migração do reconciliador e promoção de uma fila financeira a bloqueio demonstrado.

A comparação integral com a main permanece [nao verificado]. O delta fornecido compara f21c com f21f.

## 3. Quanto afeta — LACO-MEDE-IMPACTO

| Classe | Colaboradores | Dias |
|---|---:|---:|
| Proteção legada | [nao verificado] | [nao verificado] |
| Reconciliação de cobranças escalares antigas | [nao verificado] | [nao verificado] |
| Publicação financeira mista | [nao verificado] | [nao verificado] |

A O69 registra **zero casos de duplicação sem célula e 303 sobreposições com célula**, medidos em 17/12. Esse número tem universo e data próprios. `app/docs/BACKLOG.md:1552`.

### Contagem somente leitura que responderia

Executar nas competências 10, 11 e 12, pela função real, conforme L-003 e o corte LACO-MEDE-IMPACTO. `app/docs/LEIS.md:61` e `app/docs/CORTES.md:717,767`.

| Classe | Universo e função |
|---|---|
| Legada | Células ordinárias com impressão legada, competência entregue, DNA livre e reescrita posterior à lavra. Conferir o DNA anterior pela trilha da reversão. Chamar `julgar_celula(..., apply_=False, forcar=True)` e identificar a reprodução que indevidamente autoriza o pulo. Contar colaboradores e pares colaborador/data distintos. `app/ponto/services/cartorio.py:2533-2624` e `app/ponto/portas/celula.py:1381-1386`. |
| Reconciliador | Mesmo universo e janela do comando. Confrontar atas com faltas escalares contra `periodos_do_dia`, `classificar_falta`, cobertura e isenção atuais. Contar cobranças vivas conservadas indevidamente, órfãs e CREATE falso. `app/ponto/management/commands/reconciliar_grade.py:73-115,186-208,410-429`, `app/escala/servico_jornada.py:420` e `app/ponto/services/cartorio.py:1773-1800`. |
| Financeira | Usar a captura existente do fechamento em modo leitura e agrupar o resultado de `apurar_por_fatia` pelo dia da jornada. Excluir os bloqueados pela função real. Contar dias com períodos normais simultaneamente dotados e desprovidos de decisão relevante. Confrontar as rubricas e somar o delta em minutos. `app/ponto/management/commands/diff_calculador.py:50-57,137-158` e `app/ponto/calculador/alimentacao.py:45-64,720-731`. |

Para a competência entregue, utilizar a leitura existente do espelho e confrontar o gravado, sem regravação. `app/ponto/services/espelho.py:1031,1224` e `app/docs/LEIS.md:127`.

**Abaixo de 10 colaboradores e sem dinheiro errado exportado**, a lei manda reduzir a obra a correção de cadastro, lista ao DP ou aviso simples. A partir de 10, segue o rito do laço. `CLAUDE.md:233-238` e `app/docs/CORTES.md:717`.

Isso exige medir também o problema original da obra, incluindo col1023 de 06/11 e os sete casos citados pelo corte da refatoração. O resultado atual desses casos está [nao verificado]. `app/docs/CORTES.md:728,767`.

## 4. Decisão pela lei viva

**DECIDIDO PELA LEI — REDUZIR O ESCOPO | contestável.** `CLAUDE.md:162-180,212-238` e `app/docs/CORTES.md:717,767`.

É a direção técnica sustentada pelos contraexemplos, condicionada à medida de impacto exigida antes da abertura de novo construtor.

| Caminho | A favor | Contra |
|---|---|---|
| Continuar integralmente | D e M da f21c tiveram curas substantivas. | A correção da impressão abriu outra exceção incompleta, e a migração de leitores escalares criou uma regra concorrente de cobrança. `app/ponto/services/cartorio.py:1486` e `app/ponto/management/commands/reconciliar_grade.py:193-201`. |
| **Reduzir** | Preserva o julgamento da pausa, sua identidade e os consumidores homogêneos, fechando as três fronteiras demonstradas. | Exige conservar os REDs financeiros e as cobranças escalares legítimas. Retirar simplesmente as alterações dos leitores voltaria a quebrar esses contratos. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,256-285,370-400`. |
| Redesenhar | Teria fundamento se a autoridade declarada fosse incapaz de responder à família. | O corte vigente já definiu o redesenho para `periodos_do_dia`. Os três achados concentram-se em compatibilidade e consumo de respostas existentes. `app/docs/CORTES.md:767` e `app/ponto/juiz_batida.py:342-361,844-854`. |

### O que fica

- A decisão da pausa no juiz declarado e o motor consumindo sua resposta. `app/docs/CORTES.md:767`.
- A invalidação da impressão por duração, com proteção entregue corrigida. `app/ponto/services/cartorio.py:596-608,1476-1494`.
- A identidade escalar até a materialização e a conservação das rubricas quando a cobertura da decisão é integral. `app/chamados/services/materializacao.py:556-562` e `app/ponto/calculador/alimentacao.py:720-731`.

### O que sai

- A publicação de HE como se houvesse decisão integral em dia misto. A eventual composição financeira parcial fica sujeita a fatia própria, com impacto medido. `app/ponto/calculador/alimentacao.py:720-731` e `CLAUDE.md:168-180,233-238`.
- A ampliação do reconciliador como autoridade autônoma sobre faltas escalares. Fica a compatibilidade mínima com o julgamento vigente. Qualquer ampliação estrutural adicional passa pela ENTRADA-DE-OBRA. `app/docs/JUIZES.md:137` e `CLAUDE.md:233-238`.
- A cura histórica da duplicação sem célula permanece na O69, que exige caso medido para reabrir. `app/docs/BACKLOG.md:1552`.

**MENOS-E-MAIS:** as três curas cabem em guardas e autoridades existentes. A sobreposição cadastral deve ter seu dono identificado antes de justificar mecanismo financeiro adicional. `CLAUDE.md:175-180` e `app/docs/LEIS.md:124`.

## 5. Menor conjunto de mudanças e REDs

As falhas abaixo são previstas pela leitura, com execução dos novos REDs [nao verificado].

### A. Proteção legada

**Cura na origem**

Subordinar as reproduções legadas, inclusive de versões anteriores, à evidência existente de reescrita posterior à lavra. O cartório já utiliza os carimbos `regenerada_em` e `editada_em` confrontados com `julgada_em`. `app/ponto/services/cartorio.py:1478-1486,2574-2584`.

Preservar a proteção da fotografia quando os insumos comuns estão comprovadamente iguais, além das guardas especiais existentes. `app/ponto/services/cartorio.py:1467-1494`.

**RED**

Combinar R1 e R4. Produzir carimbo legado na ida da regeneração, conservar os mesmos marcos com DNA distinto, entregar a competência, executar reversão autorizada e exigir avanço de `julgada_em` e impressão correspondente ao DNA restaurado. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-151,173-194`.

**Outros leitores da classe**

- Lavra sem adesão. `app/ponto/services/cartorio.py:1562-1571`.
- Lavra ordinária e idempotência. `app/ponto/services/cartorio.py:1728-1751`.
- Proteção especial posterior. `app/ponto/services/cartorio.py:1789-1793`.
- Escritor do carimbo. `app/ponto/portas/celula.py:1827-1831`.

### B. Reconciliador

**Cura na origem**

1. Subordinar a identidade escalar ao julgamento vigente da cobrança.
2. Conservar as faltas nominais externas que continuem devidas.
3. Aplicar as guardas de cobertura e isenção antes da relavratura e da contagem CREATE.
4. Fazer a retratação consumir a mesma autoridade de cobrança.

`app/ponto/management/commands/reconciliar_grade.py:193-201,227-267,308-337,468-502` e `app/docs/JUIZES.md:137`.

A retirada isolada do bypass quebraria a cobrança escalar legítima. `app/escala/servico_jornada.py:420-487`.

**RED**

Executar a alteração inversa do T1, duração60 para295, e chamar `reconciliar_grade --apply` antes da relavratura explícita. Exigir extinção da cobrança indevida e zero CREATE falso. O controle mantém as duas identidades do T3 enquanto legítimas. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,305-354`.

Acrescentar o adversarial com falta nominal externa e o de isenção, ambos passando pelo comando real. `app/ponto/management/commands/reconciliar_grade.py:200,242-250,468-502`.

**Censo dos leitores encontrados da identidade escalar**

| Leitor | Onde |
|---|---|
| Juízes do chamado | `app/chamados/juizes.py:570,618,1029,1071,1562,2114` |
| Materialização | `app/chamados/services/materializacao.py:556-562` |
| Lastro | `app/ponto/services/lastro.py:95,157,201` |
| Emissão | `app/chamados/services/disputa_emissao.py:990` |
| Cartório | `app/ponto/services/cartorio.py:1469,1748,1787,1800,1867,2259,2270,2441,2582` |
| Regeneração e órfãs | `app/ponto/management/commands/gerar_celulas.py:260` e `app/escala/services/regeneracao.py:198` |
| Badge e espelho | `app/escala/utils.py:1172,1194-1204` |
| Texto de retratação | `app/ponto/supra_juiz.py:148` |
| Exportação | `app/folha/export.py:1335` |

O badge merece o adversarial de coexistência de falta nominal externa com cobrança escalar antiga, pois pode recorrer ao primeiro chamado disponível. `app/escala/utils.py:1194-1204`.

A exaustividade dos leitores transitivos permanece [nao verificado].

### C. Publicação financeira mista

**Cura na origem**

- Exigir cobertura integral dos períodos normais sobreviventes antes de afirmar `he_publicada`. Preservar o zero do bloqueio total e a régua diária existente quando a publicação integral estiver ausente. `app/ponto/calculador/alimentacao.py:612-619,720-731`.
- Subordinar à mesma cobertura as substituições de valoração e déficit que podem perder a parcela sem decisão. `app/ponto/calculador/alimentacao.py:646-674,756-759` e `app/ponto/calculador/regras.py:815-834`.
- Corrigir o outro consumidor da mesma classe, `reler`, que também usa a condição existencial e conserva a HE de todos os normais. `app/ponto/calculador/periodo.py:622-637,821-844,891-896`.

**RED**

Inverter o teste `test_T4_ACHADO_sobreposicao_sem_celula_publica_he_mista`, exigindo `he_publicada is None` no dia misto. Conferir trabalhado, déficit e rubricas reais, preservando os controles de cobertura integral, ausência integral de decisão e bloqueio total. `app/ponto/tests/test_intervalo_identidade_f21d.py:370-400,437-478` e `app/ponto/tests/test_intervalo_regressoes_f21.py:133-145`.

**Outros leitores da classe**

- `reler`, com a mesma condição existencial. `app/ponto/calculador/periodo.py:637`.
- `do_dia`, consumidor das cinco rubricas. `app/ponto/calculador/regras.py:905-919`.
- Fechamento e medidor. `app/ponto/services/fechamento.py:1517` e `app/ponto/management/commands/diff_calculador.py:466,482,578`.

## 6. As cinco filas do x_1

| Fila | Obrigatoriedade antes do pouso | [nao verificado]
|---|---|
| 1. HE noturna do crédito aberto | Cura no motor condicionada ao recorte autorizado e à comprovação do caso pela porta real. Se o caminho financeiro mantido pela obra agravar o erro, bloqueia. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` e `CLAUDE.md:162-167`. |
| 2. Duplicação sem geradora | **Fila O69.** O defeito histórico tem condição expressa de reabertura mediante caso medido. `app/docs/BACKLOG.md:1552`. |
| 3. Partido reduzido a um período | Antes de pousar, demonstrar conservação da geometria com ata concorde. O T4 atual usa o cenário sem célula. Há antecedente na O281, mas equivalência com a main [nao verificado]. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435` e `app/docs/BACKLOG.md:1764`. |
| 4. Identidade do bloqueio | Exige esclarecer a dúvida sobre os dois produtores possíveis, colisão no mesmo minuto e divergência de fuso. Caso produtivo [nao verificado]. `app/ponto/calculador/alimentacao.py:45-56` e `app/ponto/motor_calculo_v2.py:1693-1712`. |
| 5. Significado de `extra_min` | A mudança semântica existe. O diagnóstico ainda descreve a conta diária anterior. Deve ser coerente com a publicação mantida pela fatia. `app/ponto/calculador/regras.py:903-921` e `app/ponto/management/commands/diff_calculador.py:556-575`. |

Uma correção adicional ao x_2 é necessária quanto à fila 5. O exemplo B2 com HE igual a zero não entra no relatório `--abrir-he50`, pois esse leitor exige HE50 positiva. A ocorrência de uma explicação incorreta efetivamente exibida em caso positi

[truncado em 20000 de 21059 caracteres]

## 20/12 18:01 · sessao d5dd3e4509c6 · O38 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir os desfechos e avisos pelo estado final do clique e completar o leitor do Copiloto | onde: app/chamados/services/validacao.py:1242

## 1. Bloqueios

### B1 — BLOQUEIA — A validação é relida, mas o desfecho pode continuar desatualizado

**Mesma classe do B1 de x_7.** O recibo diverge do estado vigente da pergunta.

`recolher_validacoes_do_clique` percorre exclusivamente o mapa `validacoes`. Se uma chamada posterior materializar uma irmã anteriormente validada, o novo desfecho dessa irmã estará em `desfechos`, mas será descartado pelo agregador. `app/chamados/services/validacao.py:1242–1245`.

A leitura final confere a identidade e a permanência da validação, porém devolve o desfecho anteriormente armazenado. `app/chamados/services/validacao.py:1268–1273`.

Contraexemplo pelo inline:

1. A pergunta A, de escolha, tem divergência de data. A validação fica, mas a materialização é recusada. A devolução automática está restrita às respostas de hora. `app/chamados/services/materializacao.py:2170–2189`, `app/chamados/services/validacao.py:202–212,297–302`.
2. Entre dois itens do clique, outro administrador confirma a data de A pela porta real. Essa porta grava a conferência e libera a materialização. `app/chamados/views.py:1324–1350`, `app/chamados/services/validacao.py:1189–1214`.
3. A validação de B percorre novamente as perguntas validadas ainda não materializadas, aceita A e devolve seu desfecho `resolvida_sem_batida`. `app/chamados/services/materializacao.py:1871–1890,2401–2409,2493–2521`.
4. A permanece no recibo com `desfecho='recusada'` e o motivo anterior. A conferência da PK da validação passa, pois o ato de validar A permanece vigente. `app/chamados/services/validacao.py:1242–1245,1270–1273`.
5. O toast apresenta uma recusa que já foi superada e continua amarelo. `app/chamados/views_cobrar.py:244–252`, `app/templates/chamados/partials/_lista_chamados.html:171–177`.

No lote, existe a mesma lacuna de agregação. Uma âncora `data_hora` em competência aprovada oferece o caso de validação que fica sem batida, inclusive na classe A. `app/chamados/tests/test_validar_diz_o_desfecho.py:219–235`.

Se a competência for reaberta e uma chamada posterior materializar a âncora mantendo sua validação, a entrada antiga permanecerá em `nao_gravados`. A porta de reabertura existe. A conservação do ato pela cascata completa dessa sequência e sua execução pelo POST permanecem [nao verificado]. `app/ponto/services/fechamento.py:1803–1822`, `app/chamados/services/validacao.py:1360–1365`.

### B2 — BLOQUEIA — O aviso pode conservar uma recusa que já deixou de existir

**Mesma classe do B2 de x_7.**

O inline e o lote acumulam erros das irmãs de todas as iterações. Nenhum dos dois confronta esses erros com os desfechos posteriores antes de emitir o aviso. `app/chamados/views_cobrar.py:233–252`, `app/chamados/services/validacao.py:1349–1374`.

Contraexemplo:

- A validação de A encontra a irmã C anteriormente validada, mas bloqueada por divergência de data.
- A supervisão confirma a data de C entre os itens.
- A validação de B consegue materializar C.
- O erro de C recolhido na primeira iteração continua produzindo a frase `seguem sem gravar`.

O bloqueio, seu desbloqueio pela porta administrativa e a nova tentativa estão implementados. `app/chamados/services/materializacao.py:2170–2189,2506–2521`, `app/chamados/services/validacao.py:1189–1214`. Reprodução independente da sequência [nao verificado].

Há também perda da causa vigente. Se C estiver simultaneamente com datas divergentes e competência aprovada, a primeira tentativa devolve `DATA_EM_DISPUTA`. Depois da conferência, a tentativa seguinte pode devolver `COMPETENCIA_APROVADA`. A segunda causa é descartada porque o dono já está em `donos`. O administrador continua recebendo a instrução de conferir uma data já conferida. `app/chamados/services/materializacao.py:2170–2189,1810–1832`, `app/chamados/services/validacao.py:1002–1008`.

O RED de duas irmãs com causas distintas cobre donos diferentes. Ele não reproduz a mudança de causa do mesmo dono entre iterações. `app/chamados/tests/test_validar_diz_o_desfecho.py:474–537`.

### B3 — BLOQUEIA — O botão de lote do Copiloto omite os avisos

**Mesma classe do B2 de x_7.**

O lote JSON entrega `avisos`, mas existe um consumidor de produção adicional. `app/chamados/views_cobrar.py:303–308`.

O botão do Copiloto executa esse POST e constrói sua mensagem exclusivamente com `validadas` e `recusados`. `app/templates/core/_copiloto.html:248–256`.

Contraexemplo concreto com o cenário do teste `test_RED_lote_conta_gravada_com_irma_recusada`: [nao verificado]

| Campo retornado | Valor |
|---|---|
| `validadas` | 1 |
| `recusados` | [] |
| `nao_gravados` | [] |
| `avisos` | Recusa da irmã por competência aprovada |

`app/chamados/tests/test_validar_diz_o_desfecho.py:193–218`.

O Copiloto apresenta `1 caso(s) validados no seu nome. Todos entraram.` e omite a recusa da irmã. `app/templates/core/_copiloto.html:254–256`.

A porta do chat por confirmação textual está corrigida. O botão que chama diretamente o JSON permanece incompleto. `app/core/views_ia.py:191–207`, `app/templates/core/_copiloto.html:269`.

Esse leitor já estava identificado em x_8, seção 6. A entrega obrigatória da apresentação do motivo continua incompleta.

## 2. Os dois bloqueios originais de x_7

| Contraexemplo original | Veredito |
|---|---|
| Par pelo inline | **Curado.** O ato da irmã entra em `validacoes`, e ambas as PKs selecionadas podem integrar a contagem final. `app/chamados/services/validacao.py:690–715`, `app/chamados/views_cobrar.py:209,239–246`. |
| Par pelo lote | **Curado.** A segunda iteração pode encontrar a validação existente sem apagar o recibo produzido pela primeira. `app/chamados/services/validacao.py:1338–1343,1354–1370`. |
| Reabertura entre itens | **Curado no caso original.** Uma validação desfeita sai da contagem. Outra validação, inclusive no mesmo instante, exige a PK correspondente ao ato do clique. `app/chamados/services/validacao.py:1270–1273`. |
| Mesma irmã recusada duas vezes pela mesma causa | **Curado no caso original.** A deduplicação ocorre por dono antes da apresentação. `app/chamados/services/validacao.py:1000–1024`. |

O placar anexado é coerente com a cura desses exemplos, incluindo as duas portas reais do par. `x_4_placar.txt:1–6`, `app/chamados/tests/test_bug_par_projetado.py:164–184`.

Os bloqueios B1–B3 deste laudo são contraexemplos adicionais das mesmas classes.

## 3. Identidade do ato e consistência do recibo

### Conferência do escritor

- `_carimbar_validacao` acrescenta a validação nova depois das eventuais linhas da projeção antiga. `app/chamados/services/validacao.py:172–180`.
- `_no_ultimo_ato` preserva a ordem do lote. `app/chamados/models.py:5250–5266`.
- `registrar` devolve as instâncias resultantes do `bulk_create`. `app/chamados/models.py:5342–5359`.
- `_recibo_do_carimbo` toma a última instância. Portanto, pelo lote construído nesse chamador, mesmo havendo várias linhas, identifica a validação nova. `app/chamados/services/validacao.py:184–186`.

A fonte SQL elimina validações compensadas e desempata pela PK. A composta confirma a permanência da validação. `app/chamados/models.py:4182–4204`, `app/chamados/models.py:5059–5077`, `app/chamados/services/validacao.py:1256–1273`.

A confirmação da PK efetivamente devolvida pelo banco em cada execução [nao verificado].

### Caminhos examinados

| Caminho | Resultado |
|---|---|
| Par com duas validações novas | As duas identidades são recolhidas depois do sucesso do savepoint. `app/chamados/services/validacao.py:690–715`. |
| Par com irmã previamente validada | A irmã não ganha identidade nova atribuída ao clique. `app/chamados/services/validacao.py:692–693,713–715`. |
| Par desfeito | A validação indireta não entra no mapa. `app/chamados/services/validacao.py:695–715`. |
| Pergunta validada por outra pessoa | A validação de outra PK fica fora das atribuídas ao clique. `app/chamados/services/validacao.py:1271`. |
| Folga já declarada | Produz o ato próprio e `resolvida_sem_batida`. `app/chamados/services/validacao.py:569–585`. |
| Folga nova | Produz o ato próprio. A recusa posterior desfaz a transação e retorna mapa vazio. `app/chamados/services/validacao.py:601–634,648–651`. |
| Pergunta sem cartório | A validação continua passando pelo mesmo escritor. O dia do plantio possui os fallbacks existentes, e a ausência de dia exigido pode impedir o plantio. `app/chamados/services/validacao.py:834`, `app/chamados/services/materializacao.py:623–650,887–889`. |
| Posto | A validação pode permanecer sem batida e sem pendência. No lote, posto pertence à classe C. `app/chamados/services/materializacao.py:2204–2226`, `app/chamados/juizes.py:1603–1606`, `app/chamados/services/validacao.py:1465–1466`. |

**Escritor sem linhas.** `registrar([])` efetivamente pode devolver lista vazia, mas o `_carimbar_validacao` em produção sempre fornece pelo menos a linha de validação nova. `app/chamados/models.py:5305–5310`, `app/chamados/services/validacao.py:177–180`.

Existe um fallback que aceita `ato is None` e atribui ao clique qualquer validação vigente. Ele também é acionado por um retorno antigo sem `validacoes`. `app/chamados/services/validacao.py:1238–1241,1271`. Chamador de produção que alcance esse fallback após uma validação sem identidade [nao verificado].

## 4. Ordem das travas

A aquisição final do lote usa a autoridade existente. `trava_na_ordem` normaliza os colaboradores e trava por PK crescente, antes de Disputa, Chamado e Pergunta. `app/chamados/models.py:3272–3337`.

| Porta | Fronteira observada |
|---|---|
| Inline | Atomic por item, seguido de atomic próprio da leitura final. `app/chamados/views_cobrar.py:218–241`. |
| Lote JSON | Chama o lote diretamente, que encerra cada atomic antes da leitura final. `app/chamados/views_cobrar.py:299`, `app/chamados/services/validacao.py:1329–1359`. |
| Prévia | Chamada direta ao lote. `app/chamados/views_cobrar.py:427`. |
| IA | Chamada direta ao lote pelo despachante da confirmação. `app/core/views_ia.py:154–181,887–897`. |

As configurações examinadas não estabelecem `ATOMIC_REQUESTS` para os bancos apresentados. `app/config/settings/saas.py:83–92`, `app/config/settings/prod.py:9–18`.

Não encontrei inversão nova nas portas examinadas. Um chamador externo que envolva todo o lote em uma transação poderia conservar travas adquiridas na ordem das referências antes da aquisição final ordenada. Existência de tal chamador em produção [nao verificado].

### D8 — Reconferência da decisão

- Validação individual, detalhe e fio passam pela reconferência da principal, da irmã e da resposta. `app/chamados/services/materializacao.py:2372–2393`, `app/chamados/services/validacao.py:775–800`.
- Folga entra após essa reconferência e possui a segunda chamada de admissão da declaração. `app/chamados/services/validacao.py:821–823,598–604`.
- Inline reelege a disputa e reconfere C6 e L-130 antes da ação. `app/chamados/views_cobrar.py:222–230`.
- Lote reconfere validação e classe A sob a trava. `app/chamados/services/validacao.py:1332–1346`.

## 5. Compatibilidade e leitores

### Página velha e página nova

- Página dz4 com recibo dz7 apresenta a contagem e os avisos. A deduplicação pelas frases completas permanece compatível. `x_1_diff_dz7.patch`, `app/templates/chamados/partials/_lista_chamados.html:168–177`.
- Página dz7 com recibo antigo sem `desfecho` apresenta o motivo e usa amarelo para a entrada de `nao_gravados`. `app/templates/chamados/partials/_lista_chamados.html:171–177`.
- Página anterior à dz4 que conserva o handler antigo pode omitir avisos no sucesso, conforme x_7, seção 6. Coexistência efetiva durante publicação [nao verificado].

### Censo dos consumidores

A busca encontrou os leitores diretos de `validar_pergunta` enumerados no brief. `app/chamados/services/acoes_disputa.py:21,458`, `app/chamados/services/declaracao_texto.py:747`, `app/ponto/services/veredito_celula.py:310`, `app/api/foto_recebida.py:96`, `app/chamados/management/commands/validar_classe_a.py:132`.

Os quatro consumidores de `acao_validar_pergunta` também correspondem ao censo. `app/chamados/views.py:534`, `app/chamados/services/fio.py:891`, `app/chamados/views_cobrar.py:230`, `app/chamados/services/validacao.py:1346`.

A chave opcional `avisos` é preservada no JSON, apresentada na prévia e incorporada à resposta textual da IA. Sem aviso, o lote conserva as chaves anteriores. `app/chamados/services/validacao.py:1371–1375`, `app/chamados/views_cobrar.py:303–308`, `app/templates/chamados/partials/_lote_preview.html:9–10`, `app/core/views_ia.py:206`.

O consumidor adicional do JSON é o bloqueio B3.

## 6. D7 — Frase antiga e frase nova

**Curada.** A nova frase descreve o rollback do ato de materialização, inclusive para reaproveitamento. `app/chamados/services/materializacao.py:609–610`.

A busca encontrou as asserções pelo prefixo conservado. `app/chamados/tests/test_validar_diz_o_desfecho.py:621,695,705`.

O catálogo não depende da expressão removida. As duas frases seguem pelo ramo `OUTRO`, que conserva o texto original. `app/chamados/catalogo/recusa.py:95–105`.

O teste verifica os casos criada e reaproveitada, o rollback, o motivo persistido e a tradução da frase antiga. `app/chamados/tests/test_validar_diz_o_desfecho.py:580–607`.

Ocorrências reais da frase antiga persistidas no banco [nao verificado].

## 7. RED, mutantes e selos

O placar declara o controle verde, o RED vermelho e os 14 mutantes mortos. As falhas nomeadas correspondem aos sítios e testes apresentados. [nao verificado]

| Mutante | Asserção atingida |
|---|---|
| M1 | Contagem das duas metades nos POSTs. `app/chamados/tests/test_bug_par_projetado.py:164–184`. |
| M1b | Igualdade do mapa de desfechos do par. `app/chamados/tests/test_bug_par_projetado.py:149`. |
| M2 | Duas validadas e nenhuma recusa no lote. `app/chamados/tests/test_bug_par_projetado.py:173–184`. |
| M3 | Ocorrência única da irmã no recibo e no toast. `app/chamados/tests/test_validar_diz_o_desfecho.py:387–404`. |
| M4 | Exclusão da validação desfeita. `app/chamados/tests/test_validar_diz_o_desfecho.py:449–454`. |
| M4b | Exclusão do ato posterior no mesmo instante. `app/chamados/tests/test_validar_diz_o_desfecho.py:434–454`. |
| M5 | Associação correta entre irmã e causa. `app/chamados/tests/test_validar_diz_o_desfecho.py:507–516,525–537`. |
| M5b | Aviso quando a principal é recusada no detalhe e no fio. `app/chamados/tests/test_validar_diz_o_desfecho.py:497–516`. |
| M5c | Presença da chave opcional e de seu conteúdo. `app/chamados/tests/test_validar_diz_o_desfecho.py:211–213,485–516`. |
| M5d | Aviso no JSON. `app/chamados/tests/test_validar_diz_o_desfecho.py:485–487,509–516`. |
| M5e | Aviso na resposta HTML. `app/chamados/tests/test_validar_diz_o_desfecho.py:213,512–514`. |
| M5f | Aviso no texto do chat. `app/chamados/tests/test_validar_diz_o_desfecho.py:493–516`. |
| M6 | Acesso e igualdade do mapa obrigatório. `app/chamados/tests/test_validar_diz_o_desfecho.py:545–550`. |
| M7 | Nova frase na criação e no reaproveitamento. `app/chamados/tests/test_validar_diz_o_desfecho.py:580–607`. |

`x_4_placar.txt:2–16`.

Em M6, o placar declara `ERROR`, compatível com a tentativa de acessar uma chave removida. M5c também apresenta um `ERROR` compatível com a ausência da chave obrigatória naquele cenário. A linha exata das exceções e as asserções efetivamente atingidas em cada execução permanecem [nao verificado].

O RED apresenta os testes esperados de T1–T7, mas o placar agregado não fornece tracebacks nem o conteúdo dos mutantes efetivamente aplicados. `x_4_placar.txt:2`. [nao verificado]

### F1 — FILA — Mutantes históricos sem âncora válida

**Classe selo sem mordida. Diferente dos bloqueios de x_7.**

- `lote_entrada` procura a condição seguida de `recusados.append`. O sítio atual utiliza `motivos_recusa`. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:33–35`, `app/chamados/services/validacao.py:1314–1318`.
- `lote_releitura` procura a condição seguida de `validadas += 1`. A releitura foi transferida para `validacoes_que_ficaram`. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:36–38`, `app/chamados/services/validacao.py:1262–1273`.
- `lote_entrada_sem_prefetch` procura uma ocorrência única de `.select_related('disputa').prefetch_related('decisoes')`. Existem duas ocorrências no corpo atual. Seu acionamento encontra a asserção de âncora antes de aplicar a mutação. `app/chamados/tests/e4c_f5_voltaD_mutantes.py:44–57`, `app/chamados/services/validacao.py:1305–1306,1333–1334`.

Os testes funcionais históricos conservam suas asserções sobre validação, recusa e releitura do ato. `app/chamados/tests/test_e4c_f5_voltaD_portas.py:325–380`.

A certificação efetiva desses mutantes históricos não está demonstrada pelo novo placar. `x_4_placar.txt:3–16`.

### F2 — FILA — A catraca nominal ficou no sítio anterior

**Classe órfão e selo sem mordida. Diferente dos bloqueios de x_7.**

A ALLOWLIST ainda nomeia `_validacao_ficou`, função removida pela volta. `app/chamados/tests/test_contract_leitores_vitalidade.py:300–301`, `x_1_diff_dz7.patch`.

A catraca nominal de leituras compostas inclui `validar_lote_classe_a`, mas não inclui o novo sítio compartilhado `validacoes_que_ficaram`. `app/chamados/tests/test_e4c_f5_selo_catraca.py:17–29`.

A troca localizada da composta por leitura crua nessa função exige conferência de mordida dos demais selos. Resultado desse mutante adicional [nao verificado].

### F3 — FILA — Limitação dos dublês já registrada em x_7

**Classe selo sem mordida. Diferente dos bloqueios de x_7.**

A limitação do dublê sem `criada_neste_toque` e do backfill que despacha diretamente ao ramo permanece registrada em x_7, seção 9. Os arquivos não recebem alterações no diff fornecido. Novas consequências ou regressões desses dublês [nao verificado].

## 8. Classes de reprovação e decisão

| Classe | Veredito |
|---|---|
| Segundo juiz | O recibo consulta a composta e a fonte SQL existente. `app/chamados/services/validacao.py:1256–1271`. |
| Derivação paralela | A origem do desfecho continua sendo o materializador. Seu consumo incompleto produz B1. `app/chamados/services/validacao.py:891,1242–1245`. |
| Campo com dois significados | A contagem deixa de depender de `ok`, mas validação vigente e materialização final continuam podendo divergir no recibo. B1. `app/chamados/services/validacao.py:1270–1273`. |
| Ordem de trava | Aquisição final ordenada pela autoridade existente. `app/chamados/models.py:3272–3337`. |
| Órfão | Referência nominal à função removida. F2. `app/chamados/tests/test_contract_leitores_vitalidade.py:300`. |
| Selo sem mordida | F1 e F2. |
| Texto que diz mais que o código | D7 corrigida. Permanecem B1, B2 e B3 na apresentação do resultado. `app/chamados/services/materializacao.py:609`, `app/chamados/services/validacao.py:1373`, `app/templates/core/_copiloto.html:254–256`. |

A volta anexada declara 21.011 testes verdes e Ruff verde no hash solicitado. `x_5_volta.txt:1`. [nao verificado]

A execução independente, o impacto por colaborador e competência e a reconferência do caso 25092 permanecem [nao verificado]. O dado fornecido contém o diff, os relatos e os placares, sem a sonda nominal desse caso.

**Decisão de pouso: bloqueia.** A nova identidade resolve os contraexemplos originais de atribuição da validação, mas falta acompanhar os desfechos posteriores e conservar somente os avisos pertinentes até o fim do clique. `app/chamados/services/validacao.py:1242–1245,1270–1273,1373`.

Laudo entregue na resposta, sem escrita na cópia, sem subagentes e dentro do limite de 60 comandos. Houve uma janela de leitura de 139 linhas em `app/chamados/juizes.py:1580–1718`, acima da dieta solicitada. A suíte não foi reexecutada.

## 20/12 18:01 · sessao 9a08a42bd530 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: executar f1, f2 e f3 pelo envelope de leitura | onde: app/ponto/portas/celula.py:341; app/ponto/services/regularizacao.py:87; app/colaboradores/models.py:427

## Condições das três sondas

- Janela de atos desde 21/09/2026 até a execução. A f1 inclui também células futuras existentes.
- Competência determinada pela janela efetiva da empresa e entrega verificada pelo juiz vigente. `app/ponto/janelas.py:72-75`, `app/folha/export.py:668-706`.
- Cada sonda tem prazo defensivo de 240 segundos e timeout de 15 segundos por consulta SQL. O tempo necessário para completar a frota permanece [nao verificado].
- A associação histórica entre colaborador e empresa usa o cadastro atual. Transferências anteriores podem limitar essa associação. [nao verificado]

Nenhuma sonda executada.

## Fatia 1 — Vínculo, folga e célula

SONDA f1:
```python
from collections import defaultdict, Counter
from copy import copy
from datetime import date
from functools import lru_cache
import signal

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from core.feriados import carregar, feriados_de, lugar_do_vinculo
from escala.models import EscalaColaborador, CelulaDia, FolgaDia
from escala.alimentacao import vinculo_do_dia, vinculo_cobre_a_data
from escala.utils import minutos_previstos_do_dia
from ponto.management.commands.gerar_celulas import montar_dna
from ponto.precedencia import fatos_do_periodo
from ponto.janelas import janela_atual
from ponto.models import FechamentoMensal
from folha.export import (
    competencia_entregue, classificar_export, montar_linhas_export,
)
from folha.services.vigia_txt import diff_de_linhas, _desmontar


def prazo(*args):
    raise TimeoutError()


def medir():
    inicio = date(2026, 9, 21)
    agora = timezone.now()
    hoje = timezone.localdate(agora)

    cs = Colaborador.objects.select_related('empresa').in_bulk()
    vinculos = defaultdict(list)
    donos_v = {}
    donos_p = defaultdict(set)

    for v in EscalaColaborador.objects.select_related(
        'tipo_escala', 'posto__municipio'
    ).iterator(chunk_size=1000):
        vinculos[v.colaborador_id].append(v)
        donos_v[v.pk] = v.colaborador_id
        donos_p[v.posto_id].add(v.colaborador_id)

    folgas = defaultdict(set)
    for vid, dia in FolgaDia.objects.order_by().values_list(
        'escala_colaborador_id', 'data'
    ).iterator(chunk_size=2000):
        folgas[vid].add(dia)

    mapas = defaultdict(dict)
    por_celula = {}
    universo = set()

    # CelulaDia — escala/models.py:1843-1889.
    for cel in CelulaDia.objects.filter(
        data__gte=inicio
    ).iterator(chunk_size=1000):
        k = (cel.colaborador_id, cel.data)
        mapas[k[0]][k] = cel
        por_celula[cel.pk] = k
        if cel.origem == 'gerada':
            universo.add(k)

    fim = max((d for _, d in por_celula.values()), default=hoje)

    # Autoridades do alcance do feriado — core/feriados.py:70,96,124.
    feriados = carregar(inicio, fim)
    por_lugar = {}

    @lru_cache(None)
    def competencia(cid, dia):
        c = cs[cid]
        fim_janela = janela_atual(dia, c.empresa)[1]
        return c.empresa_id, fim_janela.month, fim_janela.year

    @lru_cache(None)
    def entrega(tripla):
        # folha/export.py:668-706.
        return competencia_entregue(*tripla, registro=True)

    def mostrar(rotulo, grupo, base):
        def colabs(pares):
            return {c for c, _ in pares}

        exportados = {
            k for k in grupo if entrega(competencia(*k)) is not None
        }
        print(
            rotulo,
            'C', len(colabs(grupo)), '/', len(colabs(base)),
            'dia-colab', len(grupo), '/', len(base),
            'C em entregue', len(colabs(exportados)), '/', len(colabs(grupo)),
            'dia-colab em entregue', len(exportados), '/', len(grupo),
        )

    examinadas = set()
    sem_dono = set()
    geradora_invalida = set()
    dono_diferente = set()
    dna_diferente = set()
    comparadas = set()
    delta_minutos = {}
    propostas = defaultdict(dict)

    for cid, mapa in mapas.items():
        c = cs[cid]
        ecs = vinculos[cid]

        for k, cel in mapa.items():
            if k not in universo:
                continue

            d = k[1]

            # Juiz real e contrafactual sem célula.
            # escala/alimentacao.py:240-299.
            real = vinculo_do_dia(cid, d, ecs, celulas=mapa)
            cadastro = vinculo_do_dia(cid, d, ecs, celulas={})
            examinadas.add(k)

            if getattr(real, 'pk', None) != getattr(cadastro, 'pk', None):
                dono_diferente.add(k)

            # Juiz da cobertura — escala/alimentacao.py:213.
            if cel.escala_geradora_id and (
                real is None or not vinculo_cobre_a_data(real, d)
            ):
                geradora_invalida.add(k)

            if real is None:
                sem_dono.add(k)

            if real is not None and vinculo_cobre_a_data(real, d):
                ec = real
            else:
                ec = cadastro

            # Contrafactual de cadastro para comparação do DNA.
            if ec is None:
                if d <= hoje:
                    continue
                trabalha = False
            else:
                lugar = lugar_do_vinculo(ec)
                lid = getattr(lugar, 'pk', None)
                if lid not in por_lugar:
                    por_lugar[lid] = feriados_de(
                        lugar, inicio, fim, carregados=feriados
                    )

                # escala/models.py:1399-1521.
                trabalha = ec.eh_dia_trabalho_calculado(
                    d, folgas=folgas, feriados=por_lugar[lid]
                )

            # Produtor real — ponto/management/commands/gerar_celulas.py:73.
            dna = montar_dna(ec, d, trabalha)
            vid = getattr(ec, 'pk', None)
            comparadas.add(k)

            if (cel.escala_geradora_id, cel.trabalha, cel.dna) == (
                vid, trabalha, dna
            ):
                continue

            dna_diferente.add(k)

            # Alimentação contrafactual exclusivamente em memória.
            nova = copy(cel)
            nova.escala_geradora_id = vid
            nova.trabalha = trabalha
            nova.dna = dna
            propostas[cid][k] = nova

            # escala/utils.py:2395 — leitor dos minutos previstos.
            anterior = minutos_previstos_do_dia(
                c, d, celulas=mapa, folgas=folgas, escalas=ecs
            )
            atual = minutos_previstos_do_dia(
                c, d, celulas={k: nova}, folgas=folgas, escalas=ecs
            )
            delta_minutos[k] = atual - anterior

    a2_comparadas = set()
    a2_diferentes = set()

    for cid, alteradas in propostas.items():
        c = cs[cid]
        mapa = mapas[cid]
        dias = [d for _, d in alteradas]
        a, b = min(dias), max(dias)

        # Mesmo juiz A2 — ponto/precedencia.py:333-502.
        reais = fatos_do_periodo(
            c, a, b, vinculos=vinculos[cid],
            folgas_foto=folgas, celulas_geradoras=mapa,
            diagnosticar=True,
        )
        simulados = fatos_do_periodo(
            c, a, b, vinculos=vinculos[cid],
            folgas_foto=folgas,
            celulas_geradoras={**mapa, **alteradas},
            diagnosticar=True,
        )

        for k in alteradas:
            x, y = reais[k[1]], simulados[k[1]]
            if x.get('recusa') or y.get('recusa'):
                continue
            a2_comparadas.add(k)
            campos = ('tipo_do_dia', 'faixa', 'era_dia_previsto')
            if tuple(x[f] for f in campos) != tuple(y[f] for f in campos):
                a2_diferentes.add(k)

    passado = {k for k in comparadas if k[1] <= hoje}
    futuro = comparadas - passado

    mostrar('geradas examinadas', examinadas, universo)
    mostrar('geradora sem cobertura atual', geradora_invalida, universo)
    mostrar('juiz sem dono atual', sem_dono, universo)
    mostrar('dono difere do contrafactual sem celula', dono_diferente, universo)
    mostrar('DNA comparavel', comparadas, universo)
    mostrar('DNA diverge do cadastro atual ate hoje',
            dna_diferente & passado, passado)
    mostrar('DNA futuro diverge do cadastro atual',
            dna_diferente & futuro, futuro)
    mostrar('previsto mudaria',
            {k for k, v in delta_minutos.items() if v},
            set(delta_minutos))
    mostrar('A2 comparavel', a2_comparadas, dna_diferente)
    mostrar('A2 mudaria decisao', a2_diferentes, a2_comparadas)

    print(
        'delta absoluto de minutos previstos',
        sum(abs(v) for v in delta_minutos.values()),
        'universo dia-colab', len(delta_minutos)
    )
    minutos_entregues = {
        k: v for k, v in delta_minutos.items()
        if entrega(competencia(*k)) is not None
    }
    print(
        'delta absoluto de minutos previstos em entregue',
        sum(abs(v) for v in minutos_entregues.values()),
        'universo dia-colab entregue', len(minutos_entregues)
    )

    # Trilhas — core/models.py:285-316;
    # colaboradores/services/vinculo.py:402-409;
    # ponto/portas/celula.py:443-464,761-770;
    # colaboradores/services/feriado_do_posto.py:340-343.
    cadastro_c = set()
    cadastro_v = set()
    cadastro_p = set()
    edicao = set()
    regen = set()

    logs = LogAuditoria.objects.filter(
        criado_em__date__gte=inicio,
        criado_em__lte=agora,
        modelo__in=('Colaborador', 'EscalaColaborador', 'Posto', 'CelulaDia'),
    ).order_by().values_list(
        'modelo', 'objeto_id', 'acao', 'criado_em'
    )

    for modelo, oid, acao, t in logs.iterator(chunk_size=2000):
        dia = timezone.localdate(t)
        if modelo == 'Colaborador' and oid in cs and acao == 'editar':
            cadastro_c.add((oid, dia))
        elif modelo == 'EscalaColaborador' and oid in donos_v:
            if acao in ('criar', 'editar'):
                cadastro_v.add((donos_v[oid], dia))
            elif acao == 'regenerar_celulas_vinculo':
                regen.add((donos_v[oid], dia))
        elif modelo == 'Posto' and acao in (
            'marcar_feriado_do_posto', 'editar'
        ):
            cadastro_p.update((cid, dia) for cid in donos_p[oid])
        elif modelo == 'CelulaDia' and oid in por_celula:
            if acao == 'editar_dia':
                edicao.add((por_celula[oid][0], dia))

    reescritas = {}
    for cid, mapa in mapas.items():
        for k, cel in mapa.items():
            if cel.regenerada_em:
                dia = timezone.localdate(cel.regenerada_em)
                if inicio <= dia <= hoje:
                    regen.add((cid, dia))
                    reescritas[k] = dia
            if cel.editada_em:
                dia = timezone.localdate(cel.editada_em)
                if inicio <= dia <= hoje:
                    edicao.add((cid, dia))

    cadastro = cadastro_c | cadastro_v | cadastro_p
    for rotulo, atos in (
        ('cadastro C', cadastro_c),
        ('cadastro V', cadastro_v),
        ('cadastro Posto por vinculos atuais', cadastro_p),
    ):
        mostrar(rotulo + ' x regeneracao no mesmo dia do ato',
                atos & regen, atos | regen)
        mostrar(rotulo + ' x edicao no mesmo dia do ato',
                atos & edicao, atos | edicao)

    mostrar('edicao x regeneracao no mesmo dia do ato',
            edicao & regen, edicao | regen)

    cruzadas = {
        k for k, d in reescritas.items()
        if (k[0], d) in cadastro
    }
    mostrar('celulas reescritas com alteracao cadastral no dia do ato',
            cruzadas, set(reescritas))
    mostrar('DNA divergente entre essas reescritas',
            cruzadas & dna_diferente, cruzadas)

    # Comparação do TXT entregue com o gravado atual.
    # folha/export.py:802-856,879-911;
    # folha/services/vigia_txt.py:53-98,120-197.
    alvos = {
        k for k in dna_diferente | geradora_invalida | dono_diferente
        if entrega(competencia(*k)) is not None
    }
    grupos = defaultdict(set)
    for k in alvos:
        grupos[competencia(*k)].add(k[0])

    comparavel = set()
    valor_movido = set()
    porta_movida = set()
    rubricas_movidas = 0

    for tripla, ids in grupos.items():
        eid, mes, ano = tripla
        reg = entrega(tripla)
        if not reg.conteudo:
            continue

        empresa = cs[next(iter(ids))].empresa
        fechs = list(FechamentoMensal.objects.filter(
            colaborador_id__in=ids, mes=mes, ano=ano
        ).select_related('colaborador'))

        itens = classificar_export(empresa, mes, ano, fechamentos=fechs)
        try:
            linhas, _ = montar_linhas_export(
                empresa, mes, ano, itens=itens, fechamentos=fechs
            )
        except ValueError:
            continue

        resultado = diff_de_linhas(reg.conteudo, linhas, itens=itens)
        vv, _, _, _ = _desmontar(
            [l for l in reg.conteudo.split('\r\n') if l]
        )
        vh, _, _, _ = _desmontar(linhas)
        ambos = {m for m, r in vv} & {m for m, r in vh}

        codigos = Counter(
            (c.codigo_dominio or '').strip().zfill(10)
            for c in cs.values() if c.empresa_id == eid
        )
        por_codigo = {
            cs[c].codigo_dominio.strip().zfill(10): c
            for c in ids
            if (cs[c].codigo_dominio or '').strip()
            and codigos[cs[c].codigo_dominio.strip().zfill(10)] == 1
        }

        comparavel.update((tripla, por_codigo[m]) for m in ambos & por_codigo.keys())

        for x in resultado['valor_moveu']:
            if x['matricula'] in por_codigo:
                valor_movido.add((tripla, por_codigo[x['matricula']]))
                rubricas_movidas += 1

        for x in resultado['porta_moveu']:
            if x['matricula'] in por_codigo:
                porta_movida.add((tripla, por_codigo[x['matricula']]))

    universo_comp = {(t, c) for t, ids in grupos.items() for c in ids}
    print('colab-competencia alvo', len(universo_comp), '/', len(universo_comp))
    print('colab-competencia com codigo comparavel nos dois TXT',
          len(comparavel), '/', len(universo_comp))
    print('colab-competencia com valor de rubrica movido',
          len(valor_movido), '/', len(comparavel))
    print('colab-competencia com porta movida',
          len(porta_movida), '/', len(universo_comp))
    print('rubricas com valor movido', rubricas_movidas,
          'universo colab-competencia comparavel', len(comparavel))

    mostrar(
        'dias alvo em colab-competencia com valor de rubrica movido',
        {k for k in alvos if (competencia(*k), k[0]) in valor_movido},
        alvos,
    )


anterior = signal.signal(signal.SIGALRM, prazo)
signal.alarm(240)
try:
    with transaction.atomic():
        try:
            with connection.cursor() as cur:
                cur.execute(
                    'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
                )
                cur.execute("SET LOCAL statement_timeout = '15s'")
            medir()
        finally:
            transaction.set_rollback(True)
    print('f1 sonda completa / pedida 1/1')
except Exception:
    print('f1 sonda completa / pedida 0/1')
finally:
    signal.alarm(0)
    signal.signal(signal.SIGALRM, anterior)
```

### O que responde à ENTRADA-DE-OBRA

| Pergunta | Resposta da sonda |
|---|---|
| Já faz? | Divergências entre geradora, vínculo vigente, DNA produzido hoje, minutos previstos e decisão A2. `app/escala/alimentacao.py:240`, `app/ponto/management/commands/gerar_celulas.py:73`, `app/ponto/precedencia.py:333`. |
| Quanto afeta? | Colaboradores distintos, dia-colab, delta absoluto de minutos previstos, interseções das portas e divergências nas rubricas entregues. `app/escala/utils.py:2395`, `app/folha/services/vigia_txt.py:120`. |
| Cabe na origem? | A regeneração já dispõe das funções de vigência e produção de DNA. A aquisição antecipada e a releitura podem ser examinadas nessa própria porta. `app/ponto/portas/celula.py:267-357`. |

**Limitação decisiva.** A divergência do DNA passado perante o cadastro de hoje pode decorrer da irretroatividade prevista pelo sistema. A comparação futura tem interpretação diferente. `app/ponto/management/commands/tripwire_celulas.py:1-8`, `app/ponto/portas/celula.py:294-329`.

A diferença de rubrica entre TXT entregue e gravado atual indica movimento financeiro a investigar. Dinheiro incorreto em reais atribuível à concorrência [nao verificado]. `app/folha/services/vigia_txt.py:120-197`.

## Fatia 2 — Regularização e justificativa

SONDA f2:
```python
from collections import defaultdict, Counter
from datetime import date, datetime, time
from functools import lru_cache
import signal

from django.db import connection, transaction
from django.db.models import Subquery
from django.utils import timezone

from colaboradores.models import Colaborador
from core.models import LogAuditoria
from ponto.models import Justificativa, Batida, FechamentoMensal
from ponto.turnos import dia_do_turno_da_batida
from ponto.services.fechamento import competencia_do_fato
from folha.export import (
    competencia_entregue, classificar_export, montar_linhas_export,
)
from folha.services.vigia_txt import diff_de_linhas, _desmontar


def prazo(*args):
    raise TimeoutError()


def medir():
    inicio = timezone.make_aware(datetime.combine(date(2026, 9, 21), time.min))
    fim = timezone.now()

    # Auditoria da porta real — regularizacao.py:143-151.
    atos = defaultdict(list)
    logs = LogAuditoria.objects.filter(
        modelo='Justificativa', acao='regul_retorno',
        criado_em__range=(inicio, fim),
    ).order_by().values_list('objeto_id', 'criado_em')

    for jid, t in logs.iterator(chunk_size=1000):
        atos[jid].append(t)

    n_atos = sum(map(len, atos.values()))
    print('atos de regularizacao auditados', n_atos, '/', n_atos)

    js = list(Justificativa.objects.filter(pk__in=atos).select_related(
        'colaborador__empresa', 'batida_entrada'
    ).order_by('pk'))

    ids = {j.pk for j in js}
    pares = {j.pk: (j.colaborador_id, j.data_turno) for j in js}
    tripla = {}
    entregues = set()

    @lru_cache(None)
    def entrega(eid, mes, ano):
        # folha/export.py:668-706.
        return competencia_entregue(eid, mes, ano, registro=True)

    for j in js:
        # ponto/services/fechamento.py:1979.
        mes, ano = competencia_do_fato(j.colaborador, j.data_turno)
        tripla[j.pk] = j.colaborador.empresa_id, mes, ano
        if entrega(*tripla[j.pk]) is not None:
            entregues.add(j.pk)

    def conta(rotulo, grupo, universo):
        dias = {pares[p] for p in grupo}
        base = {pares[p] for p in universo}
        de = {pares[p] for p in grupo & entregues}

        print(
            rotulo,
            'J', len(grupo), '/', len(universo),
            'C', len({c for c, d in dias}), '/', len({c for c, d in base}),
            'dia-colab', len(dias), '/', len(base),
            'C em entregue', len({c for c, d in de}), '/', len({c for c, d in dias}),
            'dia-colab em entregue', len(de), '/', len(dias),
        )

    print('J existentes referidas nos atos', len(ids), '/', len(atos))
    conta('J dos atos auditados', ids, ids)

    # Estado primário da J — ponto/models.py:143-185.
    conta(
        'J auditada com saida informada hoje',
        {j.pk for j in js if j.saida_informada is not None},
        ids,
    )

    for estado in ('pendente', 'aprovada', 'rejeitada'):
        conta('estado atual ' + estado,
              {j.pk for j in js if j.status == estado}, ids)

    donos = Justificativa.objects.filter(
        colaborador_id__in={j.colaborador_id for j in js}
    ).order_by()
    donos_dp = dict(donos.values_list('pk', 'colaborador_id'))

    # justificativa.py:396-423,491-504,757-760.
    dp = defau

[truncado em 20000 de 37727 caracteres]

## 20/12 17:59 · sessao a1f7404fc89a · - · - · origem=Ronald (tmux)

**Publicação financeira mista confirmada.** O teste atual passa por `apurar_por_fatia`, com quatro batidas e dois vínculos sobrepostos, sem célula. Demonstra contribuição positiva de HE50 de períodos sem decisão escalar. A expectativa presente consagra o defeito. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-478`.

A publicação ativada por qualquer decisão relevante soma indistintamente todos os períodos normais sobreviventes. O consumidor substitui as rubricas e remove a declaração de ausência de autoridade. `app/ponto/calculador/alimentacao.py:59-64,612-619,720-731`; `app/ponto/calculador/regras.py:905-919`.

**Classe bloqueante:** mistura silenciosa de procedência e bug provado pela porta de produção no caminho da fatia. A gravação de dinheiro exportado errado permanece [nao verificado]. O fechamento grava o oráculo separadamente, enquanto a exportação lê a versão motor. `app/ponto/services/fechamento.py:1504-1542`; `app/ponto/services/dia_pago.py:354-366,394-395`.

A classe já aparecia como FILA 1 em x_2, seção 3. A f21f acrescentou a prova pela composição real. A duplicação histórica em fatias sobrepostas é anterior e a O69 registrava zero casos produtivos em 17/12, com 303 sobreposições todas com célula. O alcance atual permanece [nao verificado]. `app/docs/BACKLOG.md:1552`.

**Cura mínima:** exigir autoridade integral dos períodos normais sobreviventes antes da publicação das cinco rubricas. Preservar o zero do dia integralmente bloqueado e o caminho anterior em dia misto. Subordinar à mesma condição os caminhos de substituição da valoração diária, inclusive a decisão isolada que elimina a contribuição de outro período. `app/ponto/calculador/alimentacao.py:646-674,720-759`.

O leitor residual `reler` emprega o mesmo predicado existencial e conserva a HE de todos os períodos normais, inclusive diante de decisão proveniente de FT. Precisa consumir a mesma condição de cobertura. `app/ponto/calculador/periodo.py:622-637,821-844,891-906`.

O RED deve inverter a expectativa do teste existente, exigir ausência da publicação parcial e aferir rubricas, trabalhado e déficit pela porta real. Deve preservar os controles de publicação homogênea, ausência integral de decisão e bloqueio total. `app/ponto/tests/test_intervalo_identidade_f21d.py:370-400,437-478`.

**Medida:** aproveitar a captura já existente do fechamento em modo leitura em `diff_calculador.py:50-57,137-158`. Contar colaboradores e dias distintos cujo resultado composto, excluídos os bloqueados identificados por `periodos_bloqueados_do_motor`, tenha simultaneamente períodos normais com e sem autoridade relevante. Somar minutos das cinco rubricas e confrontar o consumidor real. O comando pula competências guardadas (`diff_calculador.py:119-125`), cujo estoque pode ser examinado pela autoridade de leitura do espelho (`espelho.py:1031,1224`) e confrontação com o gravado. Resultado atual [nao verificado].

Abaixo de dez colaboradores e sem dinheiro errado exportado, reduzir a lista ao DP ou aviso. `app/docs/CORTES.md:717`. A O69 determina aguardar caso medido antes de reabrir o defeito histórico de sobreposição. `app/docs/BACKLOG.md:1552`.

## 20/12 17:59 · sessao fa28898f2340 · - · - · origem=Ronald (tmux)

**Reconciliador — bloqueio confirmado por regressão da f21f.** O delta x_4 introduz a substituição de faltas vigentes pela identidade escalar antiga e impede a consulta à autoridade da retratação. `app/ponto/management/commands/reconciliar_grade.py:193-201,308-309`.

O contraexemplo aproveita o T1 existente:

1. Cadastro 07:00–12:00, batidas E07:00/S11:50, duração60. A lavra publica duas faltas escalares. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-101`.
2. `salvar_tipo` altera a duração para295, acima da presença290. A duração muda sem alterar o DNA, como demonstrado no sentido inverso pelo T1. `app/escala/services/cadastro_tipo.py:309-355`; `app/ponto/tests/test_intervalo_identidade_f21d.py:88-93`.
3. Antes da nova lavra, o reconciliador pode consumir as duas faltas antigas, apesar de o juiz atual determinar desconto zero. `app/ponto/juiz_batida.py:262-273,844-854`; `app/ponto/management/commands/reconciliar_grade.py:193-201`.
4. Com chamado vivo, mantém ou relavra a cobrança antiga. Sem chamado vivo, conta CREATE antes da isenção e da autoridade de cobrança. `app/ponto/management/commands/reconciliar_grade.py:228-267,308-337`.

A ocorrência e a duração dessa janela em produção permanecem [nao verificado].

**Cuidado na cura:** `classificar_falta` também absolve dias nominalmente completos com uma falta escalar legítima. Retirar isoladamente o bypass voltaria a retratar cobranças legítimas. A identidade escalar precisa acompanhar o julgamento vigente, subordinada às guardas existentes. `app/escala/servico_jornada.py:420-487`.

O RED deve executar a edição inversa do T1 e chamar o reconciliador real antes da relavra explícita, exigindo a extinção da cobrança agora indevida. O T3 deve continuar comprovando a conservação das duas identidades enquanto legítimas. `app/ponto/tests/test_intervalo_identidade_f21d.py:77-108,305-354`.

Contagem somente leitura pelo mesmo universo de `reconciliar_grade` e sua carga de grade e células, confrontando as faltas antigas com `periodos_do_dia`, `classificar_falta`, isenção e cobertura atuais. Contar colaboradores distintos e pares colaborador/data divergentes, discriminando chamados vivos, órfãs e CREATE falso. A incidência permanece [nao verificado]. `app/ponto/management/commands/reconciliar_grade.py:73-115,186-208,410-429`; `app/ponto/services/cartorio.py:1773-1800`.

## 20/12 17:59 · sessao 1dab97cde339 · - · - · origem=Ronald (tmux)

**Bloqueio legado confirmado por leitura. É regressão da f21c para f21f.**

A reversão autorizada conserva o carimbo antigo enquanto restaura DNA e geradora, grava o horário de regeneração e chama o cartório com `forcar=True`. O comando de produção chega efetivamente a essa porta. `app/ponto/portas/celula.py:1365-1373,1393-1396,547`; `app/ponto/management/commands/aplicar_col900.py:173-189`.

Com DNA diferente e marcos iguais, o hash legado coincide. Na f21c, a guarda devolvia `False` diante dessa igualdade e a lavra forçada prosseguia. Na f21f, o hash composto diverge, mas a reprodução legada autoriza o pulo antes da lavra. `x_4_delta_f21c_f21f.patch`, hunk `@@ -1437`; `app/ponto/services/cartorio.py:518-522,595-608,1475-1493,1742-1751`.

- **Classe:** mesma lacuna de testemunho da impressão observada na f21c, que omitia a duração. O efeito atual ocorre na proteção da ata entregue.
- **Bloqueio:** regressão da volta por porta de produção, conforme `CLAUDE.md:162-167`. Dinheiro errado efetivamente gravado ou exportado [nao verificado].
- **Cura:** subordinar a reprodução legada, inclusive a de versões anteriores, à evidência já disponível de reescrita posterior à lavra. Preservar as guardas de identidade especial. `app/ponto/services/cartorio.py:1478-1486,2574-2584`.
- **RED:** combinar R1 e R4, produzindo carimbo legado pela lavra da ida, DNA anterior diferente com mesmas pontas, entrega e reversão autorizada. Exigir avanço de `julgada_em` e carimbo correspondente ao DNA restaurado. Usar caso ordinário sem novas faltas escalares, pois existe proteção posterior independente. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-151,173-194`; `app/ponto/services/cartorio.py:1789-1793`.
- **Impacto:** quantitativo real [nao verificado]. Consultar células ordinárias entregues com carimbo legado v6, reescrita efetiva posterior à lavra e reprodução legada coincidente. Usar `julgar_celula(...apply_=False, forcar=True)` e `impressao_insumos` nos argumentos reais da lavra. Contar colaboradores distintos e dias por competência. A trilha da reversão conserva os dois DNAs mesmo após limpar `dna_anterior`. `app/ponto/services/cartorio.py:2533,2621-2624,1721-1728`; `app/ponto/portas/celula.py:1366,1381-1386`.
- **Leitores:** os dois ramos da lavra, proteção ordinária, idempotência e escritor do carimbo. `app/ponto/services/cartorio.py:1562-1571,1728-1751,1467-1493`; `app/ponto/portas/celula.py:1827-1831`.

O limite de incidência precisa ser medido antes da decisão de laço. `CLAUDE.md:233-238`; `app/docs/CORTES.md:717`. A comparação exata com a main permanece [nao verificado].

## 20/12 17:58 · sessao eba28a4069c6 · DIA-FILA-ABANDONO-COMPETENCIA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: APROVA-DIFF | onde: app/ponto/management/commands/marcar_abandono_provisorio.py:44

**1. Bloqueio de x_8 — curado na origem.** A recusa antecede qualquer escrita. Para falta finita, a guarda cobre também o intervalo das rejeitadas. A porta cria, reabre ou devolve registro existente sem gravá-lo. Nenhum escape demonstrado. `app/ponto/management/commands/marcar_abandono_provisorio.py:18-26,44-49,130-149`; `app/ponto/services/ausencia.py:576-599,754-763`.

**2. Travas e cache.** Nenhum caminho inverso encontrado. A edição cadastral salva diretamente o tipo e seu signal invalida o cache. A releitura ocorre sob a trava e os consumidores posteriores consultam o catálogo vivo. `app/ponto/services/ausencia.py:1989-2002`; `app/ponto/models.py:1281-1284`; `app/ponto/catalogo/ausencias.py:257-281,430-435`.

A nova trava serializa os lotes de abandono e retém a edição de `falta` até o término da transação. Leituras comuns continuam disponíveis. Espera efetiva [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:37-45`.

**3. Outros atributos.** `efeito` altera precedência, `parcial` condiciona a cobertura intradiária e `exige_documento` altera o estado inicial. A extensão temporal continua governada por `data_fim` e `TIPOS_EM_ABERTO`. `app/ponto/precedencia.py:136-177`; `app/ponto/turnos.py:2685-2690,2922-2938`; `app/ponto/services/ausencia.py:1087-1105`.

**4. Recusa operacional.** O comando está em `FORA_DE_PIPELINE`, como ação de RH sob ordem. O operador recebe `CommandError` explícito. A recusa integral é deliberada e antecede inclusive a criação do bot. Nenhuma escrita parcial. Visibilidade em produção [nao verificado]. `app/config/crons.py:825,1520`; `app/manage.py:18`; `app/ponto/management/commands/marcar_abandono_provisorio.py:37-60`.

**5. Escritores, leitores e selos.**

| Valor | Quem escreve | Quem lê |
|---|---|---|
| `codigo`, `fim`, `ativo` | `app/ponto/views_tipos_ausencia.py:67-94`; `app/ponto/services/ausencia.py:1989-2002` | `app/ponto/catalogo/ausencias.py:184-205,249-251`; comando:44-47 |
| Cache | `app/ponto/catalogo/ausencias.py:261-281` | `app/ponto/services/ausencia.py:245-257`; `app/ponto/turnos.py:2922-2938` |
| Recusa | `app/ponto/management/commands/marcar_abandono_provisorio.py:48-49` | `app/ponto/tests/test_abandono_nucleo.py:367,396,409,420` |

T1–T5 têm asserções pertinentes. O placar fornecido registra a morte de N1–N5. Confirmação independente [nao verificado].

**Fila desta volta (3)**

1. **Lacuna de selo.** Mover a aquisição da trava para depois da consulta de `em_aberto_permitido` provavelmente sobreviveria aos testes atuais. T5 observa somente a ordem das travas SQL. Execução do mutante [nao verificado]. `app/ponto/tests/test_abandono_nucleo.py:413-449`.
2. **Contenção.** Medir a espera da edição cadastral durante o lote inteiro. `app/ponto/management/commands/marcar_abandono_provisorio.py:37-45,72-149`.
3. **Cadastro retroativo.** Uma edição posterior ao commit para `indeterminado` pode ampliar a cobertura das faltas já gravadas com fim nulo. Risco preexistente da porta cadastral. Impacto efetivo [nao verificado]. `app/ponto/views_tipos_ausencia.py:76-86`; `app/ponto/turnos.py:2927-2932`.

**Portão MAO UNICA.** Zero bloqueios demonstrados pelos critérios do PRINCIPIO. `CLAUDE.md:158-174`.

Hash independente, execução dos testes e confirmação em produção [nao verificado]. [nao verificado]

## 20/12 17:57 · sessao a7af4933351f · - · - · origem=Ronald (tmux)

Entreguei ao agente principal a sonda f6 completa, com os cruzamentos de auditoria, a fotografia transacional coerente e os respectivos fundamentos no código.

Limitação decisiva: `vivas()` é o seletor real, mas as contagens específicas de não lidas e atrasadas estão dentro de `lavrar`, que escreve. A sonda calcula a divergência mínima comprovável quando o valor gravado excede o total de pautas vivas. A divergência exata permanece indeterminada nas demais situações. `app/pautas/models.py:57-58`, `app/pautas/services.py:382-398`.

As sobreposições são mensuráveis por destinatário, titular e intervalo de auditoria. Espera, deadlock, simultaneidade efetiva e dinheiro errado exportado permanecem [nao verificado].

## 20/12 17:57 · sessao e0ae632576d4 · - · - · origem=Ronald (tmux)

F1 encaminhada ao consolidador com bloco Python completo, incluindo:

- Comparação do cadastro vigente com o DNA produzido pelas autoridades reais. `app/escala/alimentacao.py:240`, `app/escala/models.py:1399`, `app/ponto/management/commands/gerar_celulas.py:73`.
- Comparação de minutos previstos e decisão A2 mediante alimentação contrafactual em memória. `app/escala/utils.py:2395`, `app/ponto/precedencia.py:333`.
- Interseção temporal de portas pelas trilhas de cadastro, regeneração e edição. `app/core/models.py:285`, `app/ponto/portas/celula.py:443,761`.
- Divergência financeira entre TXT vigente e gravado atual, com competências entregues identificadas pelo juiz oficial. `app/folha/export.py:668,802,879`, `app/folha/services/vigia_txt.py:120`.

Espera, deadlock, causalidade da divergência histórica, valor monetário efetivamente pago incorretamente e duração integral na frota permanecem [nao verificado].

Nenhum arquivo alterado e nenhuma sonda executada.

## 20/12 17:56 · sessao db24cab1dc2a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a proteção legada, a reconciliação escalar e a publicação financeira mista | onde: app/ponto/services/cartorio.py:1486, app/ponto/management/commands/reconciliar_grade.py:193, app/ponto/calculador/alimentacao.py:722

O placar fornecido registra 21.069 testes, zero vermelhos e Ruff zero para o hash solicitado. `x_5_volta.txt:1`. [nao verificado]

A cópia não contém metadados Git. Os anexos y_1, y_2 e y_3 estão ausentes do dado recebido, e x_9 termina truncado. A conferência independente dos hashes anteriores e do brief integral da f21e permanece [nao verificado].

## 1. Bloqueios da f21c

| Bloqueio | Veredito |
|---|---|
| D — duração fora da impressão | **CURADO.** A mudança de 295 para 60 altera o componente da duração, invalida o carimbo e chega ao julgamento escalar. `app/ponto/services/cartorio.py:596,1448,1726,1776`; `app/ponto/tests/test_intervalo_identidade_f21d.py:77` |
| M — identidade perdida na materialização | **CURADO.** O motivo recupera a entrada inteira e o materializador utiliza diretamente seu tipo. `app/chamados/juizes.py:618`; `app/chamados/services/materializacao.py:556-562` |
| H — HE noturna do crédito aberto | **FILA 1.** A causa permanece no motor, conforme o recorte autorizado. `app/ponto/motor_calculo_v2.py:1148-1153,3899-3908` |

Refazendo D, E07:00/S11:50 produz presença290. Com duração295, `_desconto_da_duracao` devolve zero. Com duração60, devolve60 e `_marcos_da_duracao` produz as duas identidades. O hash agora distingue essas entradas. `app/ponto/juiz_batida.py:262-273,848-854`; `app/ponto/services/cartorio.py:596-609`.

Refazendo M, a volta às 13:00 recupera `intervalo_volta/E/hora=None`. O retorno antecipado de `_tipo_pelo_marco` impede que S16:00 substitua esse E. O T2 exige as quatro batidas nas horas e tipos esperados, materialização e testemunhas na ata. `app/chamados/services/materializacao.py:560`; `app/ponto/tests/test_intervalo_identidade_f21d.py:256-285`.

Os consumidores subsidiários foram corrigidos quanto à representação, com uma regressão no reconciliador descrita no item 6. `app/ponto/supra_juiz.py:148`; `app/ponto/management/commands/gerar_celulas.py:259`; `app/ponto/management/commands/reconciliar_grade.py:468`.

## 2. Impressão e consultas

**O hash fora do recorte é preservado.** A composição adicional exige simultaneamente duração fornecida, `intervalo_livre is True` e regra ≥ 6. Fora disso, a função retorna pelo SHA-256 integral anterior. Os controles incluem versões None, 4, 5 e versão 6 sem intervalo livre. `app/ponto/services/cartorio.py:596-609`; `app/ponto/tests/test_intervalo_identidade_f21d.py:231-254`.

Com insumos estáveis, o carimbo converge. A ata ordinária sem faltas escalares volta a ser pulada quando a impressão coincide. A ata com faltas escalares continua sendo examinada, e a porta `carimbar` evita nova escrita quando todos os campos permanecem iguais. A emissão de perguntas pode alterar os insumos dentro do próprio ato e exigir a passada subsequente. `app/ponto/services/cartorio.py:1142,1177,1234,1747-1753`; `app/ponto/portas/celula.py:1817-1836`.

Portanto, existe estabilidade do hash para os mesmos insumos. A afirmação universal de exatamente uma lavra, inclusive quando nascem perguntas, seria incorreta. Oscilação comprovada [nao verificado].

**Custo adicional por colaborador**

- Fora do recorte, zero consultas adicionais introduzidas pelo leitor de intervalo. `app/ponto/services/cartorio.py:1448-1456`.
- Dentro do recorte, uma chamada ao carregador por data distinta examinada no ato. Com geradora, uma consulta SQL. Sem geradora, duas. `app/ponto/services/cartorio.py:1123-1125`; `app/escala/servico_jornada.py:44-64`.
- Uma parte dessas consultas substitui chamadas anteriormente feitas na emissão. O T1 exige uma única chamada ao leitor durante a correção. O controle de outubro exige nenhuma. `app/ponto/tests/test_intervalo_identidade_f21d.py:93-101,237-240`.

O custo líquido de todas as consultas para uma janela completa de produção permanece [nao verificado].

## 3. Proteção da ata entregue e travas

A proteção anterior das atas com `batida_sem_par`, faltas ou testemunhas escalares continua prevalecendo, inclusive diante de `forcar`. A proteção ordinária continua reproduzindo versões anteriores. `app/ponto/services/cartorio.py:1467-1494`.

O R1 comprova o caminho autorizado de reversão de 480 para 240 minutos com alteração das pontas. O R2 exige relavratura diante de batida nova. Os dois cenários têm insumos comuns diferentes no carimbo composto. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-171`.

A exceção residual é o carimbo legado, descrito no item 10.

A trava Empresa → Colaborador é obtida nas entradas ordinárias com `reler_lote=True`, antes da releitura. Em ordem inversa, a proteção ordinária utiliza `obrigatoria=False`. As identidades especiais continuam exigindo a trava obrigatória. `app/ponto/services/cartorio.py:1077-1117,1489,2624`; `app/ponto/management/commands/processar_cartorio.py:71`.

A consulta de entrega pede a trava antes de saber se a competência está aberta. Portanto, **sim**, pode pedi-la também em dia aberto. A chamada ordinária nova permite a ordem inversa, conforme a distinção acima. `app/ponto/services/cartorio.py:1460-1465,1489,1789`.

## 4. Cache do vínculo

O cache pertence à chamada de `julgar_colab` e é reutilizado pelas passadas de conciliação e emissão. O carregamento ocorre depois da releitura protegida. `app/ponto/services/cartorio.py:1103-1130,1177,1234`.

Os escritores examinados nesse percurso alteram ata, impressão e contexto de chamados. A emissão reutiliza o vínculo carregado. `app/ponto/services/cartorio.py:2210,2303-2357`.

Não encontrei escrita do vínculo pelas passadas examinadas. Uma alteração concorrente por outra porta de cadastro, durante o mesmo ato, permanece [nao verificado].

## 5. `duracao_descontada_do_dia` e `_periodos_da_ata`

O julgamento escalar compartilha agora a função `insumos_intervalo_duracao`. Ela entrega elegibilidade da família e duração cadastrada. O previsto usa essa resposta com `_desconto_da_duracao`, e a ata usa a mesma resposta para publicar as faltas. `app/ponto/juiz_batida.py:342-361,844-854`.

| Caso | Resposta atual |
|---|---|
| Bruto240, duração60 | Desconto0, sem pergunta escalar. |
| Bruto290, duração295 | Desconto0, sem pergunta escalar. |
| Bruto290, duração60 | Desconto60, duas faltas diante das testemunhas exigidas. |
| Família inelegível | Desconto0, sem publicação de falta escalar. |

`app/ponto/juiz_batida.py:262-273,325-361,844-860`.

O leitor histórico de `intervalo` da ata ainda conserva minutos, fonte, pausas e pontas. `app/ponto/juiz_batida.py:800-879`.

A equivalência exaustiva com os corpos da f21c permanece [nao verificado], pois o diff completo entre essas duas versões não consta do dado recebido.

## 6. Reconciliador

**BLOQUEIA 1 — a ata escalar antiga prevalece sobre fatos atuais que calam ou alteram a cobrança.**

Contraexemplo por leitura:

1. Um dia com E07:00/S16:00 gera legitimamente duas faltas escalares. `app/ponto/tests/test_intervalo_identidade_f21d.py:256`.
2. Posteriormente, a grade passa a considerar aquele dia completo ou dispensado, enquanto a ata anterior ainda contém as faltas.
3. O reconciliador substitui integralmente `furo[dt]` pelas identidades antigas e retira a data de `avaliado_limpo`. `app/ponto/management/commands/reconciliar_grade.py:193-201`.
4. A presença de qualquer escalar impede a consulta à lei que autorizaria a retratação. `app/ponto/management/commands/reconciliar_grade.py:310-312`.

Há uma segunda consequência da mesma origem. Caso a nova grade tenha uma falta nominal externa, a atribuição `furo[dt] = escalares` descarta essa falta. Uma cobrança órfã pode ser relavrada com a lista antiga, em vez da identidade atualmente devida. `app/ponto/management/commands/reconciliar_grade.py:200,240,468-502`.

| Guarda | Resultado |
|---|---|
| Ausência coberta com vínculo e tipo diferente de falta | A supressão continua atuando antes do tratamento escalar. `reconciliar_grade.py:227,413-423` |
| Falta integral | `_coberto` exclui explicitamente `falta`, enquanto o novo ramo pode impedir a consulta à lei. `reconciliar_grade.py:420-422,310` |
| Isento | A contagem de CREATE escalar antecede `isento_art62`. `reconciliar_grade.py:242-250` |
| Desligado | O universo do comando continua filtrado por situação ativa. `reconciliar_grade.py:98` |
| Dia já lavrado | A seleção escalar consulta o conteúdo antigo da ata sem conferir a validade atual dessa publicação. `reconciliar_grade.py:193-201` |

O ramo escalar de CREATE apenas conta e continua. Não cria chamado por essa passagem. Entretanto, pode produzir divergência falsa no tripwire, e a retratação pode conservar uma cobrança indevida. `app/ponto/management/commands/reconciliar_grade.py:242-247,356-364`.

A incidência dessas sequências na frota e o intervalo efetivo entre cada alteração e a relavratura estão [nao verificado].

A cura precisa conservar a identidade escalar subordinada às guardas vigentes da cobrança. A autoridade registrada para furo do dia continua sendo `classificar_falta`. `app/docs/JUIZES.md:137`.

## 7. Projeções e leitores

| Projeção | Verificação |
|---|---|
| `chamados_por_celula` | Mantém `id`, `tipo` e `hora`, acrescentando motivo e marco. `app/escala/utils.py:1170-1175` |
| Espelho | O leitor continua acessando os três campos existentes. Nenhuma incompatibilidade de tipo encontrada. `app/ponto/services/espelho.py:626,712`; `app/escala/utils.py:1194-1204` |
| `fila_de_orfas` | Passa a devolver dicionários escalares e horas nominais. Consumidor de produção específico que faça operação incompatível sobre essa lista [nao verificado]. `app/escala/services/regeneracao.py:198-199` |
| `marcos_na_emissao` | Conserva a identidade no contexto da órfã. `app/ponto/management/commands/gerar_celulas.py:259-265` |
| `marcos_antes` | Conserva a identidade no registro da relavratura. `app/ponto/management/commands/reconciliar_grade.py:496-509` |

O espelho ainda procura o chamado por tipo e hora nominal e, se não encontrar, utiliza o primeiro chamado da lista. Logo, uma falta externa pode receber o badge de uma cobrança escalar antiga. Isso integra o contraexemplo do item 6. A exibição efetiva desse caso em tela permanece [nao verificado]. `app/escala/utils.py:1194-1204`.

O T3 confere as estruturas retornadas, a remoção da marca de órfã, a recuperação das duas identidades e o texto da retratação. `app/ponto/tests/test_intervalo_identidade_f21d.py:305-354`.

## 8. D8 — publicação mista

**BLOQUEIA 2 — a publicação parcial introduzida pela obra viola D8.**

O teste atravessa os carregadores e a composição reais, com duas vigências sobrepostas e nenhuma célula geradora. Exige que os dois motores sejam utilizados e que haja períodos normais com e sem decisão. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-471`.

O consumidor ativa `he_publicada` quando existe decisão relevante em qualquer período e soma as rubricas de todos os períodos normais sobreviventes. O teste exige expressamente HE50 positiva proveniente dos períodos sem decisão. `app/ponto/calculador/alimentacao.py:612-619,722-731`; `app/ponto/tests/test_intervalo_identidade_f21d.py:473-482`.

Há duas origens distintas:

- **FILA 2 — duplicação histórica da fatia sem célula geradora.** A O69 já documentava o crédito duplicado em duas vigências sobrepostas, com zero casos observados e 303 sobreposições com célula na medida de 17/12. `app/docs/BACKLOG.md:1552`. O caminho permanece em `app/ponto/services/fechamento.py:297-334`.
- A publicação mista de HE nasce nesta obra. O diff integral fornecido introduz `he_publicada` e a decisão por `tem_decisao_do_dia`, enquanto o consumidor anterior calculava o excedente pela régua diária. `x_9_obra.patch`, `app/ponto/calculador/alimentacao.py:722-731`; `app/ponto/calculador/regras.py:905-919`.

O defeito histórico de sobreposição não justifica incorporar a contribuição sem decisão à nova afirmação financeira da f21. O caso misto está demonstrado pela porta de alimentação e viola a condição expressa da D8. `app/ponto/tests/test_intervalo_identidade_f21d.py:437-482`.

O valor efetivamente gravado, a repercussão em TXT e a reprodução byte a byte na base 5140f952b permanecem [nao verificado].

O teste de caracterização documenta o defeito, mas manter sua expectativa como condição de aprovação perpetua a publicação mista. A eventual cura precisa inverter essa expectativa. `app/ponto/tests/test_intervalo_identidade_f21d.py:479-482`.

## 9. Classes de regressão e mutantes

| Classe | Conferência |
|---|---|
| Segundo juiz | A leitura de família e duração é compartilhada. O bypass da lei no reconciliador permanece um conflito com a autoridade registrada. `app/ponto/juiz_batida.py:342,848`; `app/docs/JUIZES.md:137` |
| Segundo escritor | A lavra continua pelas portas existentes. O reconciliador continua escrevendo contexto pelas portas anteriores. `app/ponto/services/cartorio.py:2309-2342`; `app/ponto/management/commands/reconciliar_grade.py:501-502` |
| Relógio fora da borda | Os testes passam instantes por nome. A carga usada pelo encerramento recebe `ate=agora`. `app/ponto/tests/test_intervalo_identidade_f21d.py:33-56`; `app/ponto/services/cartorio.py:1378-1380` |
| Derivação paralela | O previsto e a pergunta compartilham os insumos do juiz. `app/ponto/juiz_batida.py:342-361,848` |
| Selo sem mordida | T1, T2, T3 e T4 possuem asserções sobre resultados materiais. `app/ponto/tests/test_intervalo_identidade_f21d.py:95-101,277-285,325-337,370-400` |
| Campo com dois significados | O componente legado da impressão não comprova os campos adicionais da fotografia. Ver item 10. `app/ponto/services/cartorio.py:518,1486` |
| Órfão | A comparação por identidade elimina a ordenação de horas None. Resta o uso de identidades antigas descrito no item 6. `app/ponto/management/commands/reconciliar_grade.py:468-480` |

### Placar fornecido da f21e

| Mutante | Mordida observável |
|---|---|
| M1 | R1, R2, R4 e os dois testes de reversão exportada falham. São consequências relevantes para a proteção. `x_4_placar.txt:3`; `app/ponto/tests/test_reverter_regen_recalcula_dinheiro.py:133,153` |
| M2 | Falha o controle de conservação da fotografia entregue. `x_4_placar.txt:4`; `app/ponto/tests/test_intervalo_identidade_f21d.py:111` |
| M3 | Falha o controle do carimbo legado. `x_4_placar.txt:5`; `app/ponto/tests/test_intervalo_identidade_f21d.py:182` |
| M4 | Três erros nos testes de impressão e memória. A exceção específica permanece [nao verificado]. `x_4_placar.txt:6` | [nao verificado]
| M5 | Falha a catraca da composição registrada. `x_4_placar.txt:7`; `app/core/tests/test_medida_turno_do_par.py:539` |
| M6 | Falham T1, T2, R5 e T4 de dois vínculos. `x_4_placar.txt:8` |

O T4 original falhava também no controle e, portanto, sua falha isolada não demonstra morte de mutante. `x_4_placar.txt:1-8`.

Os patches individuais e os rastros de falha dos mutantes da f21e estão ausentes. A confirmação de que cada um morreu exatamente pela alteração pretendida permanece [nao verificado]. Os mutantes M1–M6 propostos em x_2 são os da f21d, cuja execução também permanece [nao verificado].

## 10. F21e — proteção residual

**BLOQUEIA 3 — a compatibilidade legada aceita alteração de outros insumos como se fosse somente duração.**

O carimbo composto novo inclui a família elegível e o DNA inteiro no componente comum. Uma alteração nas pontas, nas batidas ou no DNA muda esse componente. `app/ponto/services/cartorio.py:518-523,596-608`.

Porém, a alternativa legada compara a impressão anterior com `imprimir(regra=regra, intervalo_duracao=None)`. Essa reconstrução exclui justamente a família e o DNA integral que a f21e acrescentou. `app/ponto/services/cartorio.py:1480-1486`.

Contraexemplo:

1. Uma ata ordinária entregue possui impressão da versão 6 anterior à f21d, com intervalo livre.
2. A regeneração autorizada restaura outro DNA com as mesmas pontas horárias, mas outro `vinculo_id`, `tipo_escala_id` ou `tipo_ciclo`. Essas dimensões existem no DNA. `app/ponto/management/commands/gerar_celulas.py:104-112`.
3. A porta de reversão efetivamente restaura DNA e geradora, inclusive sob autorização expressa para competência entregue. `app/ponto/portas/celula.py:1340-1373`.
4. Mantidas as outras parcelas antigas da impressão, a reprodução legada coincide, pois o hash histórico lia somente `dna_versao` e `marcos` do DNA. A proteção retorna antes da relavratura. `app/ponto/services/cartorio.py:518-523,1486-1494,1742-1746`.

A comparação pode, portanto, conservar a ata antiga diante de uma alteração cadastral autorizada cuja identidade foi efetivamente modificada. O delta financeiro desse contraexemplo permanece [nao verificado].

O R4 controla duração seguida de batida nova. O R1 controla DNA cujas pontas mudam, usando carimbo novo. Nenhum dos dois exige a rejeição da reprodução legada quando outros campos do DNA mudam com os mesmos marcos. `app/ponto/tests/test_intervalo_identidade_f21d.py:124-151,182-194`.

Quanto às causas identificáveis nos arquivos entregues da f21e:

- Reversão autorizada com mudança das pontas — curada no R1.
- Batida nova sem reescrita do DNA — curada no R2.
- Compatibilidade com carimbo legado — cura parcial, conforme o contraexemplo acima.
- Extração AST das constantes e registro da composição — corrigidos nos próprios testes. `app/ponto/tests/test_e3_nb_impressao_memoria.py:65,182`; `app/core/tests/test_medida_turno_do_par.py:189`.

A correspondência literal com as quatro causas do brief y_1 permanece [nao verificado].

## 11. F21f — T4 do turno partido

**O teste conserva as três exigências.** [nao verificado]

- Exatamente dois períodos normais.
- Nenhum período com decisão de intervalo.
- `he_publicada is None`.

`app/ponto/tests/test_intervalo_identidade_f21d.py:370-400`.

O ramo sem célula é montado pelo próprio teste, com quatro batidas, motor partido e chamada de `apurar_por_fatia`. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435`; `app/ponto/tests/test_intervalo_regressoes_f17.py:70-78`.

Uma publicação parcial de HE, ainda que contenha somente zeros, viola a asserção `assertIsNone`. Uma decisão indevidamente publicada viola `assertFalse(decididos)`. `app/ponto/tests/test_intervalo_identidade_f21d.py:399-400`.

**FILA 3 — turno partido com geometria reduzida a um período.**

O caminho do partido exclui `_periodos_pelo_marco`, justamente porque a representação da ata interpreta as pontas como um envelope com intervalo. Contudo, o papel da ata continua alimentando o pareador antes dessa exclusão. `app/ponto/motor_calculo_v2.py:528-553,614-625`.

A mudança da fixture remove essa alimentação. O teste atual prova a publicação financeira sem célula. A geometria com ata concorde fica sem esse controle. `app/ponto/tests/test_intervalo_identidade_f21d.py:423-435`.

O BACKLOG já registra problema de intrajornada no partido de bloco único. `app/docs/BACKLOG.md:1764`. A prova específica de igualdade da geometria com ata concorde na base 5140f952b e a inexistência de agravamento pela obra permanecem [nao verificado]. O trecho disponível de x_9 conserva a exclusão histórica do partido.

## Saldo das filas

Além das três filas já numeradas:

- **FILA 4 — identidade do período bloqueado.** Duas entradas no mesmo minuto podem compartilhar a chave de bloqueio, se ambas tiverem pontas efetivas colapsadas. A produção dessa geometria permanece [nao verificado]. `app/ponto/calculador/alimentacao.py:45-56`.
- **FILA 5 — detalhe financeiro `extra_min`.** A soma das faixas publicadas passa a ocupar o campo que antes explicava o excedente diário. O diagnóstico continua exibindo essa grandeza juntamente com o limite. `app/ponto/calculador/regras.py:905-919`; `app/ponto/management/commands/diff_calculador.py:555-575`.

A fila do literal de versão foi curada pelo uso de `VERSAO_INTERVALO_ESCALAR` na impressão, proteção e publicação. `app/po

[truncado em 20000 de 20547 caracteres]

## 20/12 17:56 · sessao 32ba82f4680f · - · - · origem=Ronald (tmux)

Fatia 2 conferida, com proposta de código e referências encaminhadas ao consolidador.

- Juiz real do turno `dia_do_turno_da_batida`, empregado pela própria regularização. `app/ponto/services/regularizacao.py:60-66`, `app/ponto/turnos.py:3070-3096`.
- Trilhas de regularização, aprovação e materialização retroativa e carimbo de decisão humana permitem medir interseções observáveis. `app/ponto/services/regularizacao.py:143-151`, `app/ponto/services/justificativa.py:396-423,491-504,757-760`.
- Competências entregues pelo juiz real, respeitando o corte da empresa. `app/ponto/services/fechamento.py:1979`, `app/folha/export.py:668-706`.
- Esperas, deadlocks, atos abortados e dinheiro incorreto atribuível à corrida permanecem [nao verificado].

O código utiliza transação de leitura, rollback final e limite defensivo de execução de 240 segundos. Custo integral na frota [nao verificado].

## 20/12 17:56 · sessao 63e0e2995458 · - · - · origem=Ronald (tmux)

F4 entregue ao agente principal, com as duas seleções reais em dry-run, contagem de candidatos, exposição a competências entregues e coincidências registradas de reset e desligamento.

A trilha disponível permite medir coincidências de donos e datas registradas. Duração das execuções, deadlocks e dinheiro errado exportado permanecem [nao verificado]. `app/core/models.py:285-314`, `app/colaboradores/management/commands/normalizar_identificadores.py:106-112`, `app/core/credenciais.py:47-64`.

## 20/12 17:55 · sessao 294798aac6c1 · - · - · origem=Ronald (tmux)

Sonda f5 e fundamentação encaminhadas ao agente principal. A medição recupera coortes de arquivamento e de revalidação, colaboradores distintos, dias de ação, dias do fato, exposição a competências entregues e interseções com desligamentos.

A simultaneidade efetiva, ações abortadas e dinheiro incorreto causado pelas inversões permanecem [nao verificado]. As trilhas registram atos observáveis, conforme `app/chamados/services/arquivo.py:130-175`, `app/chamados/models.py:2538-2571` e `app/colaboradores/services/desligamento.py:260-266`.

## 20/12 17:54 · sessao 9ead71d84fe8 · - · - · origem=Ronald (tmux)

Fatia 3 conferida. O seletor da maior matrícula está dentro de `Colaborador.save`, junto à aquisição da trava. Não existe porta de leitura própria identificada para essa decisão. A sonda entregue ao agente principal mede a ausência factual de matrícula, os colaboradores e dias presentes nas trilhas, as coincidências de operações por proprietário e as competências entregues pelo juiz real. `app/colaboradores/models.py:427-439`, `app/folha/export.py:668-706`.

A edição integral de cadastro não registra trilha específica no trecho conferido. O histórico de vínculo registra as alterações de posto e transferência. Portanto, a interseção dessas trilhas constitui limite superior dos episódios observáveis, enquanto a ocorrência real de deadlock permanece [nao verificado]. `app/colaboradores/views.py:708-718,1457-1479,1514-1529`.

O TXT utiliza `codigo_dominio`. Atribuir dinheiro errado à ausência da matrícula Hasner exige evidência adicional [nao verificado]. `app/folha/export.py:838-850`.

## 20/12 17:52 · sessao 7fc4f8526930 · REABRIR-QUESTIONARIO-DESTRUTIVO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: fechar a compatibilidade de imports e comprovar o RED do relogio | onde: app/chamados/templatetags/chamados_tags.py:265

### 1. Bloqueios do laço anterior

- **B1 fechado na origem.** No cenário T2/T1, A tem texto residual, mas a composta está pendente. Com A morta e B respondida, somente B entra nas corrigíveis. Se estiver apenas A, a contagem residual produz a recusa correta. `app/chamados/juizes.py:1967-1971`, `app/chamados/views.py:1492-1499`.
- **B2 fechado no código.** O congelamento abrange a classe inteira. O teste exige prazo inicial e prazo renovado por igualdade. `app/chamados/tests/test_recobrar_questionario.py:39-43,96-105`.

### 2. Bloqueios restantes

**BLOQUEIA 1 — Regressão de deploy, classe incompatibilidade entre módulos.** Um worker antigo pode carregar `acoes_disputa` por POST nativo, devolver redirect e carregar posteriormente o módulo novo de tags. O import tardio de `pendentes_a_cobrar` encontra o módulo antigo sem esse símbolo e falha. A inversão do contrato da tag para retorno inteiro resolve a compatibilidade dos templates, mas o teste substitui somente a tag. Incidência efetiva em produção [nao verificado]. Lei do deploy e PRINCÍPIO. `bin/deploy.sh:2-14`, `app/chamados/views.py:1438-1440,1467`, `app/chamados/templatetags/chamados_tags.py:258,265`, `app/chamados/tests/test_e4d_contrato_rota_b_deploy.py:100-126`, `CLAUDE.md:162-167`.

**BLOQUEIA 2 — Entrega obrigatória de prova, classe RED sem mordida evidenciada.** O placar não apresenta a falha de `test_MORDE_a_recobranca_renova_o_prazo` ao retirar o congelamento. A inteira verde demonstra o controle positivo. O vermelho específico exigido pelo laço permanece [nao verificado]. LEI-AKITA 5. `CLAUDE.md:22-23`, `app/chamados/tests/test_recobrar_questionario.py:42,99-105`, `x_4_placar.txt:1-18`.

### 3. Leitores e legitimidade

| Estado | Resultado do seletor novo |
|---|---|
| Resposta retirada pelo ato, coluna respondida | Excluída. |
| Trilha vazia, coluna com par íntegro | Conservada pela síntese do passivo. |
| Resposta sem ato correspondente | Conservada se vigente na redução. |
| Ato vigente, texto presente, coluna sem instante | Passa pela composta. Produtor desse meio-par em produção [nao verificado]. |

`app/chamados/models.py:4980-4998,5038-5075,5150-5163`, `app/chamados/juizes.py:1967-1971`.

Modal, detalhe e POST da supervisão recebem o seletor corrigido. HTML e API do colaborador herdam a exclusão pela porta do domínio. A API devolve 400 quando falta resposta corrigível. `app/chamados/templatetags/chamados_tags.py:258-278`, `app/chamados/models.py:2781-2813`, `app/chamados/views.py:1375,1473-1479`, `app/api/views.py:2649-2661`.

A inversão da rq7 preserva a recusa do C1 e exige contador zero, foto idêntica e atos intactos. O controle existente produz resposta posterior à reabertura e uma segunda reabertura legítima. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:241-264`, `app/chamados/tests/test_saida_noturna_c56_ancora.py:169-187`.

### 4. Travas e escritores

- Supervisão relê eleição, dono, pendentes e corrigíveis sob C→D→Ch. Colaborador relê fechamento, contador, disponibilidade e interseção das corrigíveis. `app/chamados/services/acoes_disputa.py:136-148`, `app/chamados/models.py:2788-2819`.
- Resposta e atos são gravados pelo serviço de resposta. A retirada fotografa e limpa pelo escritor único. Materialização e via passam pelas portas do modelo. `app/chamados/services/disputa_emissao.py:1700-1740,1834-1892`, `app/chamados/models.py:3802,4067-4103`.
- Situação cadastral é gravada pelo desligamento e consultada novamente pelo escritor de reabertura. A tranca é publicada pelo fechamento, com memo do juiz condicionado à aquisição da trava. `app/colaboradores/services/desligamento.py:230-250`, `app/chamados/services/disputa_emissao.py:1850-1855`, `app/ponto/services/fechamento.py:1771-1823`, `app/chamados/juizes.py:1234-1290`.
- A recobrança de produção tem um chamador, dentro do `atomic`. O token é lido pelo envio e o prazo gravado pela sua porta. Censo exaustivo dos demais escritores cadastrais [nao verificado]. `app/chamados/views.py:1472-1499`, `app/chamados/fcm_utils.py:101-106`, `app/chamados/models.py:627-643`.

### 5. Mordida e produção

RED7, N1 e N2 apresentam falhas compatíveis com os contraexemplos de seleção e contagem residual. M1–M4 atingem precedência, vitalidade, cobrança e escritor zero. M5–M6 atingem carga e cache. M7–M9 atingem leitura composta e disputa preterida. M10–M12 atingem FCM e contrato de render. M13 atinge a preservação das corrigíveis. A causa exata de cada morte, especialmente os erros de M8, M11 e do RED integral, fica [nao verificado] sem as mutações literais e os tracebacks. `x_4_placar.txt:2-18`.

Inteira fornecida: 20.970 testes, zero vermelhos, Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O controle da validada sem materialização reproduz o predicado das 45 perguntas em 18 colaboradores e prova a preservação seguida de reabertura legítima. A sonda encontrou zero divergências booleanas ato × coluna e 311 disputas mistas. Dano financeiro efetivo [nao verificado]. `app/chamados/tests/test_reabrir_cobra_so_a_pendente.py:387-411`, `mede.py:14-28` (anexo).

### 6. Fila preservada do laço

- **F1:** mensagem de disputa sem perguntas quando todas estão respondidas e protegidas. `app/chamados/views.py:1499`.
- **F2:** residual de desligado com pergunta pendente viva. Produtor normal [nao verificado]. `app/chamados/services/acoes_disputa.py:114-118`.
- **F3:** troca de uma corrigível por outra mantendo a quantidade anunciada. `app/chamados/views.py:1473-1478`.
- **F4:** push enviado antes de eventual falha na gravação do prazo. Ocorrência [nao verificado]. `app/chamados/services/disputa_emissao.py:2015-2028`.
- **F5:** reabertura integral anuncia notificação mesmo sem token. `app/chamados/views.py:1508-1521`, `app/chamados/fcm_utils.py:104-106`.

Verificação somente por leitura. Excedi o teto solicitado de comandos durante o censo. Execução independente dos testes [nao verificado]. [nao verificado]

## 20/12 17:37 · sessao 9959d32c3a57 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: fechar os terminais transitivos e conferir as fronteiras dos atomics herdados | onde: app/escala/services/cadastro_tipo.py:309,342-372; app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222

# MAPA-TRAVAS — Cobertura dos escritores

Hash informado: `72b4c4691afdf64a6b251ba2bb031d450b4493fe`. Identidade independente pelo Git [nao verificado].

**Resultado:** foram examinadas as 24 famílias pendentes da seção 1. Foram encontrados escritores adicionais que repetem inversões já registradas na síntese, especialmente na propagação de TipoEscala e na composição de pautas. `app/escala/services/cadastro_tipo.py:342-372`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`.

A certificação até a última trava de todos os ramos permanece incompleta. [nao verificado]

Leitura realizada em 16 comandos, distribuídos entre quatro leitores. Nenhum arquivo criado, editado ou apagado.

## 1. Tabela única dos escritores

Convenções:

- **N** = `select_for_update(no_key=True)`.
- **F** = `select_for_update()` em modo `FOR UPDATE`.
- **U**, **I**, **X** = UPDATE, INSERT e DELETE, respectivamente.
- **FK** = referência ao pai na escrita. Modalidade e instante efetivo da aquisição no banco implantado [nao verificado].
- **EV** = EventoCelula. Seus identificadores de célula e colaborador são campos inteiros. `app/escala/models.py:2018-2020`.
- Para atendimento, uso a precedência C → D → Ch → Q escrita na síntese. D/Ch/Q → C caracteriza sua inversão. `app/chamados/models.py:3277-3339`.

A coluna de concorrência descreve caminhos estruturalmente possíveis. A simultaneidade efetiva em produção é [nao verificado] para todas as linhas.

| Escritor | Sequência encontrada | Inverte? Qual par? | Relê sob trava? | Concorre com quem? | Arquivo:linha e pendência |
|---|---|---|---|---|---|
| **1. `chamados/models.py`** | Q SAVE → EV I. Registro de decisão exige C previamente adquiridos → Q U → DecisaoPergunta I, FK Q → EV I. Fechamento de beco por `on_commit`. | Inversão adicional nas projeções examinadas [nao verificado]. | A exigência de C existe. Releitura integral do cadastro [nao verificado]. | Pessoa e consumidor cron. | `app/chamados/models.py:4338-4376,5291,5328-5354`, `app/chamados/signals.py:252-291`. D.save aciona materialização em `:160-181`. Deleções e última trava dessa materialização abertas. |
| **2. `chamados/services/declaracao_texto.py`** | Atomic → universo transitivo de C N → D F → Ch F → Q F → emissão ou costura → Q I/U → decisão I → EV I. | Segue a ordem de atendimento no ramo examinado. | Sim, reconfirma crescimento do universo, dono, contexto e juízo. | Pessoa × pessoa, consumidor de atendimento. | `app/chamados/services/declaracao_texto.py:353-403,685-709`, `app/chamados/services/disputa_emissao.py:1050-1129,1654-1740`. Ressuscitação, nota terminal e atomic externo da validação administrativa `:745-748` abertos. |
| **3. `chamados/services/regularizacao_ext.py`** | Regularização U → entrada do materializador. Dentro do atomic próprio: C N → D/Ch/Q F → Batida F e X/U, ou Batida I com FK C → itens U → regularização U → nota/transição. | C × RegularizaçãoExterna continua candidato. Retenção do primeiro UPDATE [nao verificado]. | Relê disputa, itens e universo. Cadastro e estado da regularização recebida [nao verificado]. | DP × DP, API × DP e alterações de batida. | `app/chamados/services/regularizacao_ext.py:104-125,139-209,367-368`, `app/ponto/registro_batida.py:222-225,348,380,435,442`. Entradas `app/chamados/views_regularizacao.py:201-221`, `app/api/views.py:2941-2963`, `app/api/views_core.py:1276-1298`. Atomic herdado aberto. |
| **4. `chamados/services/fio.py`** | Costura: C N → D/Ch/Q F no ramo colisão → Q U com FK Ch/CD → EV I. Rechaveamento: C → D → Q → Q U. Migração reúne todos C antes de D/Ch/Q. | Aquisição de C novo depois de Q na migração examinada [nao verificado]. | Sim, nas reconferências de dono, destino e crescimento do universo. | Pessoa × pessoa, processamento de atendimento. | `app/chamados/services/fio.py:1045-1051,1185-1222,1258-1268,1343-1378,2624-2638`. Reuso e terminais de todos os chamadores abertos. |
| **5. `chamados/services/materializacao.py`** | Resposta-escape cria A antes do atomic individual das irmãs. Depois C N → releitura → Q U. Plantio validado: C N → D/Ch/Q F → materialização. | A síntese já registra C → E no passivo que chega à REGEN. Última trava do plantio examinado [nao verificado]. | Relê pergunta, dono e grupo no plantio. Releitura antes da primeira criação de A [nao verificado]. | Pessoa × processamento de ausência e grade. | `app/chamados/services/materializacao.py:1126-1134,1163-1205,2353-2368,2478-2493`, `app/chamados/services/passivo_validado.py:431-449,542-551`. `_materializar_uma` e atomic externo abertos. |
| **6. `chamados/reconciliador.py`** | Financeiro: EV F → recálculo mensal → FM F quando alcançado → baixa EV U. Ramo guardado do recálculo pode adquirir E N → C N antes de FM. | EV × C continua candidato. Sentido contrário sobre o mesmo EV [nao verificado]. | Cadastro integral [nao verificado]. Há releitura de empresa no ramo guardado. | Cron consumidor × alteração de competência. | `app/chamados/reconciliador.py:1753-1765`, `app/ponto/services/fechamento.py:1106-1138,1192`, `app/ponto/portas/celula.py:1522`. Cron em `app/config/crons.py:429`. |
| **7. `chamados/services/vinculos.py`** | C N → Ch F → Ch U com referência FK CD. | Segue a precedência de atendimento nesse ramo. | A condição de apontamento é testada antes do atomic. Reconfirmação sob trava [nao verificado]. | Pessoa × consumidor de atendimento. | `app/chamados/services/vinculos.py:93-101`, `app/chamados/models.py:529-540`. Chamadores em `app/chamados/services/rejuncao.py:107`, `app/chamados/services/celula_carimbada.py:109`. Cascatas abertas. |
| **8. `reatar_beco_folga_ao_limbo`** | C N → Ch F → costura → Q U, FK Ch → possível EV I. | A aquisição nova de D depois de Ch depende do ramo com `data_evento`, ausente nessa chamada. | Relê a fila e o destino. | Comando × atendimento. | `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-118`, `app/chamados/services/limbo_folgas.py:218-239`, `app/chamados/services/fio.py:1045-1051,1190,1210-1222,1261`. Estados legados e reversão abertos. |
| **9. `relavrar_via_i6`** | Q SAVE → possível EV I condicionado aos campos alterados → fechamento de beco por `on_commit`. | Ordem anterior ao SAVE e retenção de C no lote [nao verificado]. | [nao verificado]. | Comando × julgamento de atendimento. | `app/chamados/management/commands/relavrar_via_i6.py:101-102`, `app/chamados/signals.py:252-291`. Campos efetivamente alterados e último escritor abertos. |
| **10. `colaboradores/admin.py`** | Empresa SAVE/U. Posto e Colaborador estão em admin somente leitura. Device SAVE, FK C → signal de onboarding → C U, podendo passar pela geração de matrícula. | C × C da matrícula é mecanismo conhecido. Inversão adicional no admin [nao verificado]. | Empresa e cadastro de Device sob trava [nao verificado]. | Pessoa × cadastro e onboarding. | `app/colaboradores/admin.py:8-19,33,48,75,92-97`, `app/core/admin.py:59-75`, `app/colaboradores/models.py:172-175,875-877,946-948`, `app/colaboradores/signals.py:105-119`. DELETE herdado de Empresa aberto. |
| **11. `colaboradores/services/vinculo.py`** | V U/I, FK C/P/TipoEscala → V U da cópia → V F → FolgaDia X/I, FK V/calendário → REGEN → E N/C N condicionais → CD U ou CD F futura. | **V → C**, além de V → E. Confirma caminhos já conhecidos. | Relê V na foto. C do aceite somente depois das escritas anteriores. | Pessoa × desligamento, foto cron e efeito de batida. | `app/colaboradores/services/vinculo.py:180-199,244-329,425,669`, `app/escala/folgas.py:173-176,209-213,231-234,308-314`, `app/ponto/portas/celula.py:278-279,356`, `app/ponto/services/cadastro_futuro.py:32`. `_nasce_pela_marca` e cascatas de `app/escala/signals.py:72-204` abertas. |
| **12. `colaboradores/services/pos_vinculo.py`** | Quando chamado no atomic do executor: V U/I herdado → julgamento que adquire C → CD → fechamento de adesão/transição. | **V → C**, no caminho que conserva V até a reconciliação. | CD relida. C recebido anteriormente. | Pessoa × cadastro, julgamento e cron. | `app/colaboradores/services/vinculo.py:198,313,373`, `app/colaboradores/services/pos_vinculo.py:48-51,80,96`, `app/ponto/services/cartorio.py:1093-1102`. Fronteiras da view e do signal de batida abertas. |
| **13. `colaboradores/services/colaborador.py`** | Escritas guardadas: C N → C U. Edição integral sem matrícula pode conservar C(A) → C(B) N da maior matrícula → C(A) SAVE. Sem atomic externo, a aquisição de B pode terminar antes do SAVE de A. | C × C já conhecido na síntese. | Relê situação e maior matrícula nos respectivos ramos. Releitura integral dos demais campos [nao verificado]. | Pessoa × pessoa, onboarding de batida e cron de desligamento. | `app/colaboradores/services/colaborador.py:72-91,126-181`, `app/colaboradores/models.py:423-439`, `app/colaboradores/signals.py:87-119`, `app/chamados/signals.py:302-313`. Inventário de todos os chamadores aberto. |
| **14. `escala/services/cadastro_tipo.py`** | Atomic do wizard → TipoEscala U/I, FK de cadastro → loop V₁ → E₁ N/C₁ N condicionais → CD₁ U → próximo V₂ → possível E₂ N/C₂ N → CD₂. Futuras também adquirem CD F. | **C₁ → E₂ e CD₁ → C₂**, condicionais à propagação de múltiplos donos. | Tipo e vínculos usados de objetos previamente carregados. Releitura integral do universo [nao verificado]. | Wizard/admin × alteração de cadastro e geração de grade. | `app/escala/services/cadastro_tipo.py:142-143,309,342-382`, `app/ponto/portas/celula.py:278-279,356`, `app/ponto/services/cadastro_futuro.py:32`. Última cascata e identidade de linhas concorrentes abertas. |
| **15. `escala/regua_defesa.py`** | V U no atomic de `gravar_regua` → retorno → rejulgamento posterior. Comando de desfazer chama nessa ordem. | V → C na mesma transação do comando [nao verificado]. O atomic próprio de V termina antes da chamada posterior observada. | Decisão usa vínculo carregado anteriormente. | Comando × pessoa, cron de régua × cadastro. | `app/escala/regua_defesa.py:655-691,713-745`, `app/colaboradores/services/vinculo.py:1106-1108`, `app/escala/management/commands/desfazer_corroboracao_regua.py:41-54`, `app/config/crons.py:469`. Atomics externos das outras entradas abertos. |
| **16. `ponto/portas/celula.py`** | REGEN com cobrança: E N → C N → CD I/U, FK C/V. Sem cobrança inicial: CD U → marcador posterior → C N. `salvar_e_emitir`: CD U → EV I → efeito mensal em `on_commit`. | **CD → C**, no ramo de cobrança surgida depois da seleção inicial. Já consta da síntese. | Relê CD em partes da REGEN. Utiliza V recebido. | Pessoa × cron de células × julgamento derivado da batida. | `app/ponto/portas/celula.py:267-285,341-373,1354-1397,1514-1577,1700-1732`, `app/ponto/management/commands/gerar_celulas.py:264`, `app/chamados/services/contexto.py:103`, `app/chamados/models.py:540`. Inventário completo de chamadores aberto. |
| **17. `ponto/services/cartorio.py`** | Cron com `reler_lote`: E N → C N → CD relida → CD U → EV I. Chamadores diretos podem escrever CD sem esse contexto e conservar CD até processamento posterior. | Indício de CD → E/C em lote direto. Alcançabilidade integral [nao verificado]. | Relê CD e V no ramo de lote. Conserva instância de C anteriormente recebida. | Cron × comando de relavra × batida. | `app/ponto/services/cartorio.py:1054-1102,1333-1338,1418-1422,1761,2220-2262`, `app/ponto/management/commands/processar_cartorio.py:61-71`, `app/ponto/management/commands/celula_veredito_velho.py:155-175`. Fechos de fábrica e cluster abertos. |
| **18. `ponto/services/cobertura.py`** | Com substituto: Ordem I com FK C/P/Ch → Pta U → CP U → C/D/Ch. Sem substituto: C/D/Ch → Pta I → CP U. | CP → C e Pta → Ch já conhecidos. Inversão adicional dos cinco pares pedidos [nao verificado]. | Temporalidade e duplicidade são conferidas. Cadastro dos dois colaboradores e posto sob trava [nao verificado]. | Pessoa × atendimento, consumidor e contador cron. | `app/ponto/services/cobertura.py:102-138,280-347`, `app/ponto/models.py:1096,1102,1108,1125,1143`, `app/pautas/services.py:203-211,295-299,390-395`. Identidade final de CP e conjunto completo dos donos abertos. |
| **19. `ponto/services/fechamento.py`** | Ramo guardado E N → C N → FM F → FM SAVE/U → DiaPago X/I, FK C → publicação de pauta da competência. Restauração: FM F → FM U → publicação. | FM × CP continua candidato. Sentido CP → FM [nao verificado]. | Relê empresa. Callback serializado relê C e repete a aquisição quando a empresa mudou. Insumos integrais [nao verificado]. | Pessoa × exportação e efeito mensal da batida. | `app/ponto/services/fechamento.py:613-625,1106-1138,1192,1385,1405,1500,1548,1741-1751,2324-2330`, `app/ponto/services/dia_pago.py:393-395`. Terminal da pauta aberto. |
| **20. `ponto/management/commands/`** | Gerador conserva atomic de REGEN/CD → possível C posterior. Flip atual: C N → Batida F → U. Apagar batida: C N → Batida F → X. Alertas: C N antes de criação de atendimento. | **CD → C** no caminho de regeneração conhecido. C × Batida sobre a mesma linha [nao verificado]. | Flip relê Batida. Gerador utiliza V/C selecionados anteriormente. | Cron de geração, flip e alertas × pessoa e batida. | `app/ponto/management/commands/gerar_celulas.py:264,345-354`, `app/ponto/management/commands/flip_automatico.py:66-83`, `app/ponto/registro_batida.py:347-380,434-442`, `app/ponto/management/commands/processar_alertas_avancados.py:100-130`. Lista integral de x_b5 ausente do dado. |
| **21. `ferias/services.py`** | Remarcação: AG F → PA F → retirada de espelho A → AG U → espelhamento A → PA U. Agendamento novo: PA F → AG I, FK PA → espelho. O espelho pode alcançar E/C e escritas de A. | AG/PA × C permanece candidato. PA × AG já consta da síntese. | Relê AG e PA, saldo e estado. Releitura integral de C e sua empresa [nao verificado]. | Pessoa DP/admin × cadastro e cron de férias. | `app/ferias/services.py:499,575-594,646-657,696-706,724-748`, `app/ferias/models.py:388-394,444-454`, `app/ponto/services/ausencia.py:135-142,1609-1626,1722`. Cascatas terminais de ausência abertas. |
| **22. `folha/porta_export.py`** | Advisory de sessão por schema/competência/empresa. Registro do pedido: MetricaSnapshot I ou F → U. Conclusão: pedido F → carimbo `update_or_create` → pedido U. | Nos escritores diretos examinados, inversão dos cinco pares [nao verificado]. | Relê estado, tentativa e identidade do pedido sob trava. Releitura integral do cadastro durante a medição [nao verificado]. | Clique DP × cron de medição × vigia. | `app/folha/porta_export.py:795-820,949-1002,1055-1068,1108-1121,1131-1133,1206-1234,1269-1281,1456-1462`. Leitores transitivos de `medir` e terminal da recusa abertos. |
| **23. `holerite/motor.py` e `servicos.py`** | Publicação em atomic: Lote SAVE/U → H U dos anexos → H I por ordem das páginas, FK C/E/User/Lote → Lote U. Envio: push → possível limpeza de token → H U, repetido na transação de `validar_e_enviar`. | H × C permanece candidato. Ordem efetiva das FKs e escrita terminal do push [nao verificado]. | Seleção, documentos e destinatários preparados anteriormente. Releitura travada de C [nao verificado]. | Pessoa DP × job de publicação/envio e atualização de aparelho. | `app/holerite/motor.py:409,433,469-485,491-511`, `app/holerite/models.py:104-125,173-175`, `app/holerite/servicos.py:109-131,144-156`, `app/config/crons.py:1490-1495`. Limpeza de token e caminhos dos jobs abertos. |
| **24. `pautas/management/commands/`** | Pago × devido: C N → FM F → Pta cabeça I → CP U → Pta filha I, FK cabeça → CP U. Folga exportada usa o mesmo atomic cabeça/filhas. Dia em aberto chama escritas individualmente. `lavrar_pautas`: CP U. | **CP → Pta**, na segunda escrita do atomic composto. Pta → CP também permanece no primeiro passo. | Pago × devido reconfirma hash de FM e existência de Pta. Folga exportada consulta duplicidade antes do atomic. COUNTs antecedem UPDATE CP. | Comando × DP e cron do contador. | `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222,283-294`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-142`, `app/pautas/management/commands/pauta_dia_em_aberto.py:107-143`, `app/pautas/management/commands/lavrar_pautas.py:42-52`, `app/pautas/services.py:203-211,390-395`. Terminais de suporte e trilha abertos. |

## 2. Inversões novas

### 2.1. Novos escritores de pares já conhecidos

Foram encontrados novos caminhos de aquisição invertida. Os pares correspondentes já estão na seção 2 da síntese.

**A. Propagação de TipoEscala pelo wizard**

Sequência 1, plano de folgas:

- E N → C N → V F. `app/escala/views_plano_folgas.py:121-124`.

Sequência 2, propagação de template:

- Atomic exterior do wizard. `app/escala/services/cadastro_tipo.py:142-143`.
- UPDATE de TipoEscala. `app/escala/services/cadastro_tipo.py:309`.
- Primeira regeneração adquire E₁/C₁ condicionalmente e escreve CD₁. `app/escala/services/cadastro_tipo.py:342-356`, `app/ponto/portas/celula.py:278-279,356`.
- A iteração seguinte pode adquirir E₂/C₂ conservando CD₁. `app/escala/services/cadastro_tipo.py:342-356`.

Isso amplia a cobertura dos pares **E × C e C × CD** para a propagação em lote. Interseção concreta de duas transações sobre as mesmas linhas [nao verificado].

**B. Pautas compostas com cabeça e filhas**

Sequência 1:

- Pta I/U → CP U. `app/pautas/services.py:203-211,238-241,390-395`.

Sequência 2:

- Atomic do comando → Pta cabeça I → CP U.
- Conservando CP, inserir Pta filha, com FK para a cabeça → CP U. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:198-222`, `app/pautas/services.py:203-211,390-395`.
- A mesma composição ocorre em `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:133-142`.

O par Pta × CP já está na síntese pelo E4B. A nova evidência mostra outro escritor que adquire CP antes das pautas seguintes. Deadlock sobre uma mesma Pta existente [nao verificado].

**C. Reconciliação pós-vínculo**

Sequência 1:

- Desligamento: C N → V U. `app/colaboradores/services/desligamento.py:158,232`, `app/colaboradores/services/vinculo.py:669`.

Sequência 2:

- Executor mantém atomic → V U/I → reconciliação → julgamento que adquire C. `app/colaboradores/services/vinculo.py:198,313-329,373`, `app/colaboradores/services/pos_vinculo.py:80`, `app/ponto/services/cartorio.py:1093-1102`.

Amplia a cobertura de **C × V** além do aceite tardio registrado na síntese. A última aquisição de atendimento dessa reconciliação [nao verificado].

### 2.2. Candidatos da seção 2.2 que puderam ser delimitados

**D × Ch no reatar beco**

- Ordem central: D F → Ch F. `app/chamados/models.py:3315-3331`.
- Reatar: C N → Ch F → `reapontar_resolvedora` sem `data_evento`. O ramo que adquire D por colisão depende desse parâmetro. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-118`, `app/chamados/services/limbo_folgas.py:237`, `app/chamados/services/fio.py:1190,1210-1222`.

**Resultado:** a aquisição invertida de D no ramo normal do reatar ficou descartada pela condição examinada. Outros chamadores e estados legados [nao verificado].

**C × RegularizaçãoExterna**

- Materializador: C N → regularização U. `app/chamados/services/regularizacao_ext.py:104-115,204`.
- Confirmação: regularização U → chamada do materializador. `app/chamados/services/regularizacao_ext.py:367-368`.

A primeira escrita fica antes do atomic próprio do materializador. Atomic externo conservando essa escrita nas três entradas [nao verificado].

**EventoCelula × C**

- Consumidor financeiro: EV F → recálculo. O recálculo pode chegar a E N → C N quando satisfeita a guarda da competência. `app/chamados/reconciliador.py:1753-1765`, `app/ponto/services/fechamento.py:1106-1138`.
- Escritores sob C podem inserir EV novo. `app/chamados/models.py:5328-5354`, `app/ponto/portas/celula.py:1514`.

O ramo de atendimento do co

[truncado em 20000 de 29626 caracteres]

_5838 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
