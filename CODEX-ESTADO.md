# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 14:21** · publicado em **19/12/2026 14:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 14:21 · sessao 202a095ae2a7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: reduzir a f23 aos bloqueios vivos e conferir x_4/x_5 | onde: app/ponto/services/fechamento.py:2073

**BASE:** e3b107e69bf13fb63ffcf5fb36df95c6291a3f70, conforme informado. Hash Git [nao verificado].

O dado recebido termina durante o hunk de `test_cartorio_adiamento.py`. O restante de x_3 e as listas x_4/x_5 estão [nao verificado]. Portanto, a classificação cobre os 52 arquivos visíveis, com briefs condicionados à conferência das interseções.

## 1. Os sete bloqueios

| Bloqueio da f23 | Situação na main atual | Evidência |
|---|---|---|
| 1. Invalidação da 09 guardada | **Respondido.** | `invalidar_fechamento` consulta a guarda antes de executar o UPDATE. `app/ponto/services/fechamento.py:2073` |
| 2. Fixture dos 12 erros de trava | **Aberto.** | A fixture continua criando colaboradores com matrícula automática, que adquire a trava de Colaborador. `app/ponto/tests/test_contract_competencia_lavrada.py:31`, `app/colaboradores/models.py:427` |
| 3. Abertura da lavra por motivo, M01–03 | **Aberto no selo.** | A guarda e a trilha existem, mas o teste ainda inspeciona o fonte. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:444`, `app/ponto/tests/test_contract_competencia_lavrada.py:118` |
| 4. FURO4, foto e aviso, M04 | **Aberto.** | A montagem usa faltas atuais, o leitor fixa 8792 e falta o aviso nas duas portas da ausência. `app/folha/export.py:851`, `app/folha/services/vigia_txt.py:91`, `app/ponto/services/ausencia.py:744`, `app/ponto/services/ausencia.py:1326` |
| 5. Callback robusto, M05 | **Aberto no Cartório.** | O BACKLOG registra encerramento, mas a chamada continua com `robust=True`. `app/docs/BACKLOG.md:2547`, `app/ponto/services/cartorio.py:2444` |
| 6. Precedência depois do veto, M06 | **Respondido em código.** | A publicação depende da ausência de veto da lavra. Há teste comportamental correspondente. `app/ponto/services/cartorio.py:2496`, `app/ponto/tests/test_cartorio_c13_sem_banco.py:76` |
| 7. Certificação integral | **Aberto.** | PostgreSQL, concorrência, migração, RED-CERTO, mutantes, sombra e opus sobre esta base [nao verificado]. |

### Decisões sobre os bloqueios

**DECIDIDO PELA LEI L-113 × DINHEIRO 2 e PREVISTO-DOIS-INVALIDADORES-1812-2316:** a cura da invalidação já pertence à porta central de fechamento e está implementada. A causa dos 14 FAILs relatados na f22 foi removida para a competência previamente guardada. Reexecução dos 14 casos [nao verificado]. `app/docs/LEIS.md:161`, `app/docs/CORTES.md:795`, `app/ponto/services/fechamento.py:2073`

O teste atual da PREVISTO compara a linha completa do mensal e cobre a competência guardada, outra empresa sem TXT e outubro. Esta prova deve servir ao novo teste integrado do FURO4, pois o hash individual exclui os carimbos de frescor. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:122`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:145`, `app/ponto/portas/regen_exportada.py:35`

A corrida da primeira entrega e da transferência de empresa tem destino expresso no saldo da PREVISTO, condicionado a caso real medido. `app/docs/CORTES.md:795`, `app/docs/BACKLOG.md:1537`

**Resultado:** dois bloqueios respondidos em código, três pendências de construção da própria obra, uma pendência do Cartório e uma de certificação. `app/ponto/services/fechamento.py:2073`, `app/ponto/services/cartorio.py:2444`, `app/ponto/services/cartorio.py:2496`, `app/docs/BACKLOG.md:2546` — certificação [nao verificado].

## 2. Rebase dos arquivos de x_3

Legenda:

- **A** — alteração ainda cabe no corpo atual.
- **R** — hunk precisa ser refeito sobre a main.
- **J** — comportamento já presente.
- **N** — arquivo novo no diff.

Classificação por leitura dos corpos. Aplicação literal do patch [nao verificado].

### API, Chamados e Colaboradores

| Arquivo | Situação e fundamento |
|---|---|
| `app/api/views.py` | **A.** Ainda calcula `ja_respondida` antes do escritor e traduz recusas em 400. `app/api/views.py:2577`, `app/api/views.py:2583` |
| `app/chamados/fcm_utils.py` | **A.** Parâmetro de propagação de erros ausente. `app/chamados/fcm_utils.py:49`, `app/chamados/fcm_utils.py:89` |
| `app/chamados/models.py` | **A/R.** Migração da guarda K6 para K10 cabe. Refazer `_nascer`, preservando releitura dos donos e veto por desligamento incorporados. `app/chamados/models.py:405`, `app/chamados/models.py:3497` |
| `app/chamados/services/cobranca.py` | **A/R.** Notas de envio e leitura consistente no atomic ainda cabem. Refazer `_calados`, considerando também o contador sem canal. `app/chamados/services/cobranca.py:83`, `app/chamados/services/cobranca.py:164`, `app/chamados/services/cobranca.py:247` |
| `app/chamados/services/cobranca_folha.py` | **A.** Continua consultando exportação. `app/chamados/services/cobranca_folha.py:46`, `app/chamados/services/cobranca_folha.py:68` |
| `app/chamados/services/declaracao_texto.py` | **R.** A trava do ato mudou e as entradas ganharam guardas de desligamento. `app/chamados/services/declaracao_texto.py:294`, `app/chamados/services/declaracao_texto.py:376`, `app/chamados/services/declaracao_texto.py:696` |
| `app/chamados/services/disputa_emissao.py` | **R.** Incorporar K10 e o veto de destino à ordem e à releitura atuais. `app/chamados/services/disputa_emissao.py:575`, `app/chamados/services/disputa_emissao.py:1098`, `app/chamados/services/disputa_emissao.py:1636` |
| `app/chamados/services/fio.py` | **A/R.** Lista DP e veto de reúso por pagamento ainda cabem. Refazer a costura sobre a nova releitura do dono. `app/chamados/services/fio.py:298`, `app/chamados/services/fio.py:1047`, `app/chamados/services/fio.py:1403`, `app/chamados/services/fio.py:1645` |
| `app/chamados/services/painel.py` | **A.** Continua usando o prefixo amplo de cobrança. `app/chamados/services/painel.py:355` |
| `app/chamados/services/pergunta_no_app.py` | **A.** Partição ainda desconhece o destino das ressuscitadas. `app/chamados/services/pergunta_no_app.py:79`, `app/chamados/services/pergunta_no_app.py:106` |
| `app/chamados/services/relavra_via.py` | **R.** Descarimbo passou a trabalhar com foto, trava dos dois donos e releitura de pertencimento. `app/chamados/services/relavra_via.py:210`, `app/chamados/services/relavra_via.py:259` |
| `app/chamados/services/tarefa_do_dia.py` | **A/R/J.** Destinos e K10 ausentes. Refazer integração com a carga atual. Suporte ao fragmento já existe, com endereço estruturado e URL produzida na leitura. `app/chamados/services/tarefa_do_dia.py:150`, `app/chamados/services/tarefa_do_dia.py:608`, `app/chamados/services/tarefa_do_dia.py:673`, `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1176` |
| `app/chamados/services/verbos.py` | **A.** Filtro amplo de notas permanece. `app/chamados/services/verbos.py:287` |
| `app/chamados/services/vigia_fio.py` | **A.** Classificação dos carimbos ainda usa K6. `app/chamados/services/vigia_fio.py:805`, `app/chamados/services/vigia_fio.py:835` |
| `app/chamados/views.py` | **A.** Resposta HTML ainda calcula o estado anterior antes do escritor. `app/chamados/views.py:1313` |
| `app/colaboradores/views.py` | **A/R.** Permissão para a rota administrativa cabe. Adaptar à autoridade atual do endereço do retrato. `app/colaboradores/views.py:994`, `app/chamados/services/tarefa_do_dia.py:1150` |
| `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py` | **A.** Caso da marca externa e referência ao juiz ainda cabem. `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:84`, `app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157` |
| `app/chamados/tests/test_competencia_paga_cartorio.py` | **N/R.** Reaproveitar casos, adaptando à nova ordem de travas e ao Cartório atual. `app/ponto/services/cartorio.py:2435`, `app/chamados/services/relavra_via.py:210` |
| `app/chamados/tests/test_competencia_paga_f7_fila.py` | **N/R.** Adaptar as provas ao contrato estruturado de endereço e às portas atuais de cobrança. `app/chamados/services/tarefa_do_dia.py:1164`, `app/chamados/views_cobrar.py:24` |
| `app/chamados/tests/test_declaracao_texto.py` | **A/R.** Casos novos válidos, com adaptação à trava atual. `app/chamados/tests/test_declaracao_texto.py:117`, `app/chamados/services/declaracao_texto.py:294` |
| `app/chamados/tests/test_e1_v15d.py` | **A.** Substituir mock de K6 pela entrega real e acrescentar marca e concorrência. `app/chamados/tests/test_e1_v15d.py:122` |
| `app/chamados/tests/test_e3_c8b_sem_banco.py` | **A.** Atualizar carga e prova de custo do lote. `app/chamados/tests/test_e3_c8b_sem_banco.py:478` |
| `app/chamados/tests/test_e4c_f5_voltaB_sitios.py` | **A/R.** Prova comportamental e rollback ainda cabem, adaptando fixtures às novas travas. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:83`, `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:204` |
| `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py` | **A.** Inserir casos de destino DP e silêncio administrativo. `app/chamados/tests/test_e4c_f8_fila_pos_pouso.py:58` |
| `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py` | **R.** Reconciliar a foto esperada com o contrato atual de endereço. `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:154`, `app/chamados/services/tarefa_do_dia.py:908` |
| `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py` | **A/R.** Matrículas e casos de K10 reaproveitáveis. Refazer provas de ordem e custo considerando os dois donos. `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:39`, `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:207`, `app/chamados/services/relavra_via.py:210` |
| `app/chamados/tests/test_o261e_f1_porta_encerramento.py` | **A.** Entrega real e separação dos atos da fixture ainda cabem. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:113`, `app/chamados/tests/test_o261e_f1_porta_encerramento.py:377` |

### Core, Comunicados e Folha

| Arquivo | Situação e fundamento |
|---|---|
| `app/comunicados/services.py` | **A.** Tratamento legado de exceções permanece. `app/comunicados/services.py:85` |
| `app/core/censo_escritas.py` | **A.** Inferência específica de escrita por ModelAdmin ausente. `app/core/censo_escritas.py:501`, `app/core/censo_escritas.py:560`, `app/core/censo_escritas.py:614` |
| `app/core/contratos_estruturais.py` | **A.** Matriz ainda descreve K9 como K6 mais holerite. `app/core/contratos_estruturais.py:365` |
| `app/core/juizes.py` | **A.** K10 autorizado e ainda ausente do registro. `app/core/juizes.py:188`, `app/core/juizes.py:362`, `app/docs/PROMPTS.md:2328` |
| `app/core/portas.py` | **A.** Falta entidade e porta da marca. `app/core/portas.py:74`, `app/core/portas.py:510` |
| `app/folha/admin.py` | **A.** Arquivo ainda vazio de registros de admin. `app/folha/admin.py:1` |
| `app/folha/models.py` | **A.** Cadastro da marca ausente entre RubricaDominio e ExportacaoDominio. `app/folha/models.py:46`, `app/folha/models.py:75` |
| `app/folha/migrations/0014_competenciapagaforadosistema.py` | **N.** Dependência 0013 disponível. Migração executada [nao verificado]. `app/folha/migrations/0013_retrato_lavrado_em_help_text_e3r3.py:6` |
| `app/folha/services/competencia_paga.py` | **N.** K6 e trava de Empresa existentes para a composição autorizada. `app/folha/export.py:599`, `app/folha/export.py:668` |
| `app/folha/management/commands/carregar_competencias_pagas.py` | **N.** Corte histórico vigente. `app/docs/PROMPTS.md:2416` |
| `app/folha/export.py` | **A/R.** Parser, prova da foto e K9 ainda precisam da alteração. Reencaixar montagem e classificação preservando os crivos atuais. `app/folha/export.py:215`, `app/folha/export.py:709`, `app/folha/export.py:743`, `app/folha/export.py:851`, `app/folha/export.py:879`, `app/folha/export.py:1148` |
| `app/folha/services/vigia_txt.py` | **A.** Parser fixa 8792, Q1 relê a exportação e Q2 confere apenas hash. `app/folha/services/vigia_txt.py:53`, `app/folha/services/vigia_txt.py:91`, `app/folha/services/vigia_txt.py:228`, `app/folha/services/vigia_txt.py:312` |
| `app/folha/tests/test_chokepoint_folha_gate.py` | **A.** Inserir entidade e respectivos mutantes do escritor. `app/folha/tests/test_chokepoint_folha_gate.py:28`, `app/folha/tests/test_chokepoint_folha_gate.py:56` |
| `app/folha/tests/test_competencia_ja_paga.py` | **N/R.** Separar provas do cadastro e FURO4 das provas integradas que exigem rebase das portas. `app/ponto/services/ausencia.py:706`, `app/ponto/portas/celula.py:872`, `app/ponto/services/cartorio.py:2435` |
| `app/folha/tests/test_competencia_paga_f22_txt_sem_banco.py` | **N.** Apoio de leitura do fonte disponível. `app/chamados/tests/e4_apoio.py:52` |
| `app/folha/tests/test_k6_competencia_entregue.py` | **A.** Acrescentar controles de K9 e marca isolada. `app/folha/tests/test_k6_competencia_entregue.py:58` |
| `app/folha/tests/test_l113_a0b_vigia_do_txt.py` | **A.** Novos casos de Q1 e Q2 cabem. `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380`, `app/folha/tests/test_l113_a0b_vigia_do_txt.py:413` |

### Ponto

| Arquivo | Situação e fundamento |
|---|---|
| `app/ponto/management/commands/celula_veredito_velho.py` | **A.** Lote ainda ordena colaboradores sem adquirir antes as Empresas. `app/ponto/management/commands/celula_veredito_velho.py:159` |
| `app/ponto/management/commands/gerar_celulas.py` | **A.** Universo e frase da lavra ainda contemplam TXT e holerite. `app/ponto/management/commands/gerar_celulas.py:135`, `app/ponto/management/commands/gerar_celulas.py:192` |
| `app/ponto/portas/celula.py` | **R.** A troca e a permuta já adquirem Colaborador antes das edições. Inserir a trava de Empresa conforme a f23 criaria inversão. Preservar também o outbox atual. `app/ponto/portas/celula.py:410`, `app/ponto/portas/celula.py:872`, `app/ponto/portas/celula.py:1160` |
| `app/ponto/services/ausencia.py` | **R.** Inserir aviso nos atos atuais, preservando o insumo lido dentro do atomic. A invalidação já está protegida na origem. `app/ponto/services/ausencia.py:706`, `app/ponto/services/ausencia.py:1326`, `app/ponto/services/fechamento.py:2073` |
| `app/ponto/services/cartorio.py` | **R/J.** Ordem e adiamento precisam de rebase pelo dono. Precedência após veto já respondida. `app/ponto/services/cartorio.py:1171`, `app/ponto/services/cartorio.py:2444`, `app/ponto/services/cartorio.py:2496` |
| `app/ponto/services/fechamento.py` | **A.** Hunk do marco `paga` cabe. Preservar a guarda atual dos invalidadores. `app/ponto/services/fechamento.py:1914`, `app/ponto/services/fechamento.py:2073` |
| `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py` | **A.** Selo adicional de retorno do veto e preservação do gravado cabe. `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:203`, `app/ponto/services/fechamento.py:1619` |
| `app/ponto/tests/test_cartorio_adiamento.py` | **R.** Apenas início do hunk recebido. O teste atual recebe `robust` e descarta a informação. `app/ponto/tests/test_cartorio_adiamento.py:42`. Restante [nao verificado]. |

### Dois cuidados indispensáveis no rebase

1. **Ordem da lavra.** A aquisição indiscriminada da Empresa para toda regeneração prevista pela f23 conflita com a restrição posterior de escala. A solução deve respeitar a porta e o outbox atuais. `app/docs/PROMPTS.md:3574`, `app/ponto/portas/celula.py:410`

2. **Destino das ressuscitadas.** A lei distingue paga → lista DP, silêncio decidido em aberta → admin e sem ato → colaborador. O hunk de `_calados` ainda permite contar uma pessoa retirada da fila no indicador sem canal. A prova precisa cobrir esse consumidor e o controle com outra pergunta efetivamente pendente. `app/docs/CORTES.md:653`, `app/docs/PROMPTS.md:2472`, `app/chamados/services/cobranca.py:247`, `app/chamados/services/cobranca.py:276`

## 3. Fatias independentes

A ausência de interseção com x_4/x_5 está [nao verificado]. Há três recortes com independência funcional identificável.

| Fatia | Fundamento |
|---|---|
| Fixture e selo da lavra | A porta de produção já implementa o veto e a trilha. A alteração pode concentrar-se no teste existente. `app/ponto/portas/celula.py:248`, `app/ponto/portas/celula.py:444` |
| Cadastro e K10 | A construção lateral de cadastro, juiz e RED está expressamente registrada. A migração completa dos consumidores é condição do pouso. `app/docs/BACKLOG.md:2546`, `app/docs/CORTES.md:636` |
| FURO4 | Foto, emissão, vigia e aviso dependem de K6, da guarda e das portas existentes. Constituem uma entrega funcional independente do cadastro de pagamento externo. `app/docs/PROMPTS.md:3341`, `app/folha/export.py:668`, `app/ponto/services/fechamento.py:1932` |

A **fatia FURO4** é a candidata de produto mais autocontida após a PREVISTO responder à invalidação. `app/ponto/services/fechamento.py:2073`, `app/docs/PROMPTS.md:3341`

### Brief 1 — FURO4

```markdown
OBRA: COMPETENCIA-PAGA-UM-JUIZ — fatia FURO4
BASE: e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
Condição de despacho: interseção com x_4/x_5 [nao verificado].

ARQUIVOS:
- app/folha/export.py
- app/folha/services/vigia_txt.py
- app/ponto/services/ausencia.py
- app/folha/tests/test_competencia_ja_paga.py
- app/folha/tests/test_competencia_paga_f22_txt_sem_banco.py
- app/folha/tests/test_l113_a0b_vigia_do_txt.py

A REGRA
Em competência guardada, o TXT lê as faltas congeladas. Uma ausência
criada ou aprovada em competência entregue persiste e avisa ao DP
com as faltas entregues e as apuradas.
app/docs/PROMPTS.md:3341
app/docs/LEIS.md:161

O QUE MUDA
- Ler registros 10/11 da foto vigente, incluindo rubrica de falta
  configurada diferente de 8792.
- Montagem e homologação consultam a mesma fonte de faltas congeladas.
- Q1 trabalha sobre a mesma foto, Q2 confere conteúdo/hash/contagem.
- Nas portas atuais de criação e aprovação, emitir o aviso pela
  escrita de Pauta existente.
- Quando a foto é inconferível, informar indeterminação no aviso e
  recusar a emissão guardada que dependeria dessa foto.
app/folha/export.py:215
app/folha/export.py:851
app/folha/export.py:1181
app/folha/services/vigia_txt.py:91
app/ponto/services/ausencia.py:706
app/ponto/services/ausencia.py:1326
app/pautas/services.py:176

FORA
K10, cadastro externo, fila de ressuscitadas, Cartório e edição
da guarda. Aviso na tela Decidir o dia pertence à RESOLVER.
app/docs/PROMPTS.md:3341
app/docs/CORTES.md:795

TESTES [nao verificado]
- RED por montar_linhas_export e classificar_export: foto contém
  uma falta, apuração atual contém duas. Em guardada, emitir uma.
- RED por criar_ausencia e decidir: ausência persiste e cada ato
  produz exatamente um aviso com suas duas contagens.
- Repetir com 8792/8793, matrícula não numérica, foto legada,
  data impossível, truncamento, hash e contagem divergentes.
- Provar zero UPDATE/INSERT/DELETE sobre FechamentoMensal e
  ExportacaoDominio nos atos guardados. Comparar a linha completa,
  conteúdo e hash.
- RED de Q1 com troca de exportação durante a varredura.
- RED de Q2 com divergência apenas na contagem.
- Mutantes: fixar 8792, consultar faltas atuais, omitir cada aviso,
  ignorar hash ou total de linhas.
app/ponto/tests/test_previsto_zerado_sem_guarda.py:122
app/folha/tests/test_l113_a0b_vigia_do_txt.py:380
app/folha/tests/test_l113_a0b_vigia_do_txt.py:413

leitores: app/folha/export.py:668 app/folha/export.py:802 app/folha/export.py:879 app/folha/export.py:1164 app/folha/services/vigia_txt.py:53 app/folha/services/vigia_txt.py:207 app/folha/services/vigia_txt.py:287
escritores: app/folha/models.py:174 app/ponto/services/ausencia.py:706 app/ponto/services/ausencia.py:1326 app/pautas/services.py:176 app/ponto/services/fechamento.py:2034

perguntas de lei: 0

DECISOES:
- D1. Preservar a guarda já implementada nos invalidadores.
  app/ponto/services/fechamento.py:2073
- D2. K6 fornece a foto e a guarda existente define sua aplicação.
  app/folha/export.py:668 app/ponto/services/fechamento.py:1932
- D3. Aviso simples pela porta de pauta já existente.
  app/docs/PROMPTS.md:3341 app/pautas/services.py:176

LEI-AKITA: origem=folha/export.py, testemunha=TXT vigente e Pauta DP,
RED=montagem/ausência/Q1/Q2, quem-mais

[truncado em 20000 de 26060 caracteres]

## 19/12 14:19 · sessao 73f48a31143f · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | proximo: construir F1 e resolver uma pergunta de lei sobre origem encerrada | onde: app/ponto/services/justificativa.py:752

**Duas fatias.** A F1 é uma correção de contrato e contagem com lei suficiente. A segunda altera o alcance da aprovação e ainda depende de decisão de lei. `app/ponto/services/justificativa.py:222-229,752-760`, `app/docs/LEIS.md:60,65`, `app/docs/BACKLOG.md:1235`.

## 1. F1 — retorno do encerramento

### Censo dos chamadores de produção

| Chamador | O que conta ou mostra hoje | Contrato correto |
|---|---|---|
| Aprovação individual | Ignora o retorno. Exibe a aprovação da J e eventuais avisos. | Continua ignorando a quantidade. `app/ponto/services/justificativa.py:405,444-447` |
| Aprovação em lote | Ignora o retorno. Incrementa `aprovadas` uma vez por J processada. | Continua contando justificativas. `app/ponto/views.py:1826-1845` |
| Materialização retroativa | Acrescenta um ao contador se o retorno for verdadeiro. | Soma a quantidade efetiva de encerramentos devolvida pela função. `app/ponto/services/justificativa.py:752-753` |

A materialização é o **único consumidor direto do valor retornado**. Seu contador alimenta três testemunhas.

- Descrição da auditoria `mat_saida_retro`. `app/ponto/services/justificativa.py:755-759`.
- Campo `valor_depois.chamados_fechados`. `app/ponto/services/justificativa.py:760`.
- Mensagem apresentada tanto pela materialização retroativa quanto pelo Resolver dia. `app/ponto/services/justificativa.py:762`, `app/ponto/views.py:3320-3325`, `app/ponto/services/veredito_celula.py:345-346`, `app/ponto/views.py:3549-3552`.

### Contrato correto

O retorno deve ser um inteiro correspondente à quantidade de retratações efetivamente realizadas pela função.

| Caso | Retorno correto |
|---|---:|
| J não aprovada, origem inexistente ou ausente | 0 |
| Origem viva encerrada, nenhuma cobrança adicional encerrada | 1 |
| Envelope encerrado anteriormente, uma cobrança relacionada encerrada agora | 1 |
| Envelope vivo e duas cobranças relacionadas encerrados agora | 3 |
| Todos os alvos retidos ou anteriormente encerrados | 0 |

Fundamento dos casos: `app/ponto/services/justificativa.py:207-229`, `app/chamados/reconciliador.py:593-606`.

A autoridade para contabilizar cada sucesso continua sendo o retorno de `retratar`. A materialização soma esse número ao contador da cascata existente. `app/chamados/reconciliador.py:673-677`, `app/ponto/services/justificativa.py:737-753`.

O contraexemplo de x_1 é consistente com o código. O dia canônico pode vir da célula enquanto a cascata consulta `contexto_json.data_turno`. Assim, uma cobrança pode escapar da cascata e ser encerrada pelo laço ampliado junto com o envelope. Hoje dois sucessos produzem um único `True`. `app/chamados/juizes.py:90-103`, `app/ponto/services/justificativa.py:222-244,752-753`.

A incidência integral desse caso em produção está [nao verificado].

## 2. Origem em cobrança já encerrada

### O que nasce e por onde

O reenvio conserva a origem histórica preenchida e vincula o chamado selecionado à mesma J pendente. `app/ponto/services/justificativa.py:139-144,154-183`.

| Situação no reenvio | Resultado |
|---|---|
| Nenhuma cobrança viva do dia | Abre ou reutiliza envelope `justificativa_colab`. `app/ponto/services/justificativa.py:89-124` |
| Cobrança viva do dia | Seleciona a cobrança e estabelece o ponteiro para J. `app/ponto/services/justificativa.py:29-40,178-183` |

As três portas de envio chegam ao serviço comum. `app/api/views.py:1938-1944`, `app/ponto/views.py:1617-1648`.

A nova cobrança pode ter sido produzida pelo alertador de turno aberto ou pela emissão de batida ausente, inclusive pelo cartório. `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/chamados/reconciliador.py:1209-1221`, `app/ponto/services/cartorio.py:2119,2163,2227`.

Os R13 já caracterizam essas alternativas nas três portas e nos quatro estados terminais da origem. A prova termina no reenvio. `app/ponto/tests/test_envio_justificativa_unico.py:350-475`.

### O que acontece na aprovação

A função encontra a origem terminal, pula sua retratação e também pula o laço adicional, pois o módulo da origem histórica é uma cobrança. `app/ponto/services/justificativa.py:222-229`.

- **Envelope novo:** permanece vivo pelos caminhos de encerramento examinados. Está fora dos módulos da cascata e do catálogo de premissas do reconciliador reativo. `app/ponto/services/justificativa.py:237,752`, `app/chamados/catalogo/premissa.py:46-68`.
- **Cobrança nova:** pode permanecer viva após aprovação individual ou em lote sem geração de saída. Na ausência de célula, o julgamento disparado pelo save da J também não atua. `app/ponto/services/justificativa.py:393-406`, `app/ponto/views.py:1781-1826`, `app/ponto/signals.py:197-204`, `app/ponto/services/cartorio.py:2427-2429`.
- Com geração de saída, a cobrança pode ser retratada pelo reconciliador acionado pela batida. Na materialização retroativa, pode também ser encerrada pela cascata conforme seu contexto. `app/ponto/signals.py:245-254`, `app/chamados/reconciliador.py:1900-1918`, `app/ponto/services/justificativa.py:232-244,737-748`.

O dado fornecido em x_2 identifica 171 pendentes expostas em 57 colaboradores. Quantas aprovações efetivamente deixaram envelopes ou cobranças vivos está [nao verificado].

### A lei escrita responde?

Leis e cortes candidatos examinados:

| Candidato | Resposta e limite |
|---|---|
| JUSTIFICATIVA-ENCERRA-ORIGEM | A aprovação encerra o chamado de origem pela porta canônica, dentro do atomic. O caso escrito alcança a origem histórica. `app/docs/BACKLOG.md:1235`, `app/ponto/services/justificativa.py:190-201` |
| L-001, L-002, L-007 e L-061 | Determinam autoridade única, leitores da mesma fonte e escritor canônico. O alcance da aprovação permanece indefinido. `app/docs/LEIS.md:59-60,65,97` |
| L-088 e L-125 | Distinguem furo de falta e exigem lastro para encerramento de cluster. O caso envolve novos vínculos de J. `app/docs/LEIS.md:122,148` |
| L-129 e L-130 | Regem responsabilidade e resposta das perguntas. O alcance da aprovação sobre chamados adicionais permanece indefinido. `app/docs/LEIS.md:151,153` |
| SELO-FECHAR3-QUEM-SOBREVIVE | Elege o sobrevivente na deduplicação da cobertura. A decisão posterior da J é outro ato. `app/docs/CORTES.md:547` |
| JUSTIFICATIVA-PAGA-O-PERIODO-B e JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO | Definem efeitos da J sobre período e pagamento. `app/docs/CORTES.md:542,621` |
| DESLIGAMENTO-ENCERRA-PERGUNTA-RESPONDIDA | Protege a resposta pendente no desligamento. `app/docs/CORTES.md:548` |
| LU-16 | Exige fato na célula para fechamento, independentemente do silêncio. O alcance por vínculo da J permanece indefinido. `app/docs/CORTES.md:613` |
| CORTE-CADERNO-1330-1-CHAMADO-SEM-PERGUNTA | Determina encerramento pelo evento que resolve o caso, com trilha. Falta determinar quais chamados adicionais têm seu caso resolvido pela aprovação dessa J. `app/docs/CORTES.md:676` |
| CORTE-CADERNO-1330-2-MOTIVO-NOVO-REABRE | Determina reabertura da discussão original quando surge motivo novo. Trata de outro ato. `app/docs/CORTES.md:677` |
| LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306 | Define o ato humano de resolver o dia. `app/docs/CORTES.md:694` |
| ORFAS-VOLTOU-REABRE-1812-1410 | Define destino de perguntas órfãs e encerramento das perguntas sem resposta cujo dia foi resolvido. `app/docs/CORTES.md:764-766` |
| APP-AVISOS-E-CHAMADOS-1912-0955 | Exige vinculação de mensagens e cobranças na entrada das fases MSG-2/3. O encerramento após aprovação segue indefinido. `app/docs/CORTES.md:803-807` |

Há uma distinção importante. O coletor existente já responde que a premissa da cobrança apontando para J aprovada está regularizada. Isso estabelece sua elegibilidade para retratação, enquanto o alcance obrigatório do ato de aprovação permanece em aberto. `app/chamados/models.py:1353-1368`, `app/ponto/services/justificativa.py:222-229`.

**LEI FALTA: quando a origem histórica de uma J já é uma cobrança encerrada, a aprovação deve também encerrar o envelope e/ou a nova cobrança viva vinculada à mesma J, preservando as guardas existentes da retratação?** `app/ponto/services/justificativa.py:163-183,207-229`.

## 3. BRIEF — F1 pronta para construtor

```markdown
OBRA: APP-MENSAGENS-MSG-0 — complemento F1 de x_1

BASE: e3b107e69bf13fb63ffcf5fb36df95c6291a3f70
(hash informado; identidade Git da cópia [nao verificado])

ARQUIVOS
- app/ponto/services/justificativa.py
- app/ponto/tests/test_materializar_saida_caracterizacao.py
- app/ponto/tests/test_resolver_f1a.py

A REGRA
Cada encerramento efetivo acrescenta uma unidade ao retorno.
Contador, mensagem e trilha leem o mesmo resultado.
L-002 e L-007 (app/docs/LEIS.md:60,65).

Caso: envelope vivo e cobrança viva ligada à mesma J,
ambos encerrados no fecho ampliado. O retorno é 2.
(app/ponto/services/justificativa.py:222-229).

O QUE MUDA
- encerrar_chamado_de_origem devolve int, de 0 a N.
  Cada retratar bem-sucedido soma 1.
  (app/ponto/services/justificativa.py:207-229).
- Corrigir a docstring, inclusive o caso de envelope
  anteriormente encerrado com cobrança elegível viva.
  (app/ponto/services/justificativa.py:189-206).
- Materialização soma diretamente o inteiro ao contador
  existente da cascata.
  (app/ponto/services/justificativa.py:739-753).
- Adequar o dublê do Resolver ao contrato inteiro.
  (app/ponto/tests/test_resolver_f1a.py:165-169).

FORA
- Alcance da aprovação para origem em cobrança encerrada
  e origem de outro módulo (app/ponto/services/justificativa.py:223).
- Eleição, envio, cascata, travas, retenção, dinheiro e
  escritores existentes (app/ponto/services/justificativa.py:16-40,
  215-244; app/chamados/reconciliador.py:571-606).

TESTES [nao verificado]
RED pela porta de produção materializar_saida_retroativa
(app/ponto/urls.py:44;
 app/ponto/tests/test_materializar_saida_caracterizacao.py:46-58).

R1. Envelope vivo + batida_ausente viva apontando para J.
Célula de D, contexto da cobrança em D+1.
Provar ambos vivos à entrada do fecho ampliado.
Após o POST, exigir ambos encerrados, duas retratações
gravadas, auditoria chamados_fechados=2, descrição e
mensagem com 2. HEAD informa 1 se ambos chegarem ao fecho.
(app/ponto/services/justificativa.py:222-244,737-762).

Montagem candidata: D=hoje, relógio antes do fim da escala,
saída posterior à entrada e anterior ao relógio.
O teto temporal do cartório permite preservar os alvos.
(app/ponto/services/cartorio.py:2460-2465).
Montagem integral [nao verificado]. Confirmar o RED com
os sinais e escritores reais ativos.

R2. Zero encerramentos, um encerramento e envelope já
encerrado com cobrança viva. Exigir quantidade e estado.
(app/ponto/services/justificativa.py:207-229).

R3. Alvo retido por guarda existente. Contabilizar
somente os sucessos e preservar o estado retido.
(app/chamados/reconciliador.py:593-606).

R4. Cobrança encerrada pela cascata e envelope pelo fecho
ampliado. Exigir soma, sem duplicar o encerramento.
Repetir o POST e comprovar a idempotência.
(app/ponto/services/justificativa.py:690,737-753).

R5. POST pelo Resolver dia e conferência da mensagem
da materialização.
(app/ponto/urls.py:58;
 app/ponto/services/veredito_celula.py:345-346;
 app/ponto/views.py:3549-3552).

MUTANTES
- M1. Retorno reduzido a bool.
- M2. Consumidor volta a somar apenas 1 por retorno verdadeiro.
- M3. Soma por tentativa, inclusive retratação recusada.
- M4. Retorno antecipado quando a origem é envelope terminal.
- M5. Contagem duplicada de cobrança já encerrada pela cascata.
- M6. Descarte da contagem acumulada antes do fecho ampliado.
Sítios: app/ponto/services/justificativa.py:207-229,737-753.

leitores: app/ponto/services/justificativa.py:405, app/ponto/views.py:1826, app/ponto/services/justificativa.py:752, app/ponto/views.py:3320, app/ponto/services/veredito_celula.py:345, app/ponto/views.py:3552

escritores: app/ponto/services/justificativa.py:222, app/ponto/services/justificativa.py:227, app/ponto/services/justificativa.py:739, app/ponto/services/justificativa.py:753, app/chamados/reconciliador.py:673, app/chamados/models.py:233, app/core/observ.py:137

perguntas de lei: 0

DECISOES:
- D1. Retorno inteiro conta sucessos de retratar no ato
  (app/chamados/reconciliador.py:593-606).
- D2. A materialização soma esse retorno à cascata existente
  (app/ponto/services/justificativa.py:737-753).
- D3. Aprovação individual e lote conservam seus indicadores
  de aprovação de J (app/ponto/services/justificativa.py:405,447;
  app/ponto/views.py:1826-1845).
- D4. Preservar o universo de encerramento da c22
  (app/ponto/services/justificativa.py:215-229).

LEI-AKITA: origem=app/ponto/services/justificativa.py:222-229; testemunha=app/chamados/reconciliador.py:593-606; RED=R1 por POST; quem-mais-le=leitores acima; juizes novos=0; padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)
```

Suíte, execução dos REDs, mutantes e identidade Git do HEAD [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 19/12 14:19 · sessao 3bc35538c383 · - · - · origem=Ronald (tmux)

## Censo de ponto e escala

A entrada da obra exige medir colaboradores e dias, com limite de 10 colaboradores salvo dinheiro já exportado errado, e verificar correção pela origem. Nenhum sítio abaixo tem incidência atual demonstrada pelo dado fornecido. CLAUDE.md:233-238.

O juiz de vínculo do dia é `vinculo_do_dia`, com carregadores existentes singular e plural. app/escala/alimentacao.py:240-298,301-327,346-370.

| Sítio de produção | Pergunta e consequência | Entrada de obra |
|---|---|---|
| `piso_visual`, app/ponto/services/espelho.py:45-51 | O drawer pede duas competências e corta pela data inicial da escala ativa. Pode esconder dias do vínculo anterior. O cartão e espelho já protegem o período pedido. app/colaboradores/services/drawer.py:108-135, app/ponto/services/espelho.py:1295-1302, app/docs/LEIS.md:87. | Correção na origem do recorte. Impacto [nao verificado]. |
| `resumo_escala`, app/ponto/services/espelho.py:204-244 | Cabeçalho usa hoje, inclusive em competência antiga, imprime tipo, posto e horários. app/ponto/views.py:201-222, app/templates/ponto/espelho.html:134-145. A autoridade do período responde pelo dia final em app/ponto/services/espelho.py:1125. | Possível aviso indicando referência atual. Impacto [nao verificado]. |
| `apurar_colab`, app/escala/services/furos_diarios.py:18-51 | Régua suspeita atual cala todos os dias pedidos até ontem. O escritor pode apagar FuroDiario de vínculo anterior confiável. app/ponto/portas/celula.py:1877-1905. Juiz da régua app/escala/regua_defesa.py:618-631, composição diária existente app/chamados/juizes.py:575-582. | Correção na origem do leitor. Impacto [nao verificado]. |
| `universo_empresa`, app/escala/services/furos_diarios.py:289-321 | Ativos sem linha de apuração são classificados pela escala de hoje. A porta recebe referência histórica em app/relatorios/views.py:1677-1705. `eh_dia_trabalho` já respeita a célula existente, app/escala/models.py:1216-1243. | Medir mudança da classe; já existe decisão pendente sobre `sem_dia` quando o juiz diz trabalho, app/escala/services/furos_diarios.py:319-321. |
| `impacto_da_troca`, app/escala/services/impacto_troca.py:22-48 | Compara furos desde o início solicitado, limitado a 60 dias, até ontem. O vínculo atual pode alterar a previsão sem célula e a âncora reaproveitada. A célula existente já manda em `eh_dia_trabalho`. app/escala/models.py:1216-1243. Aviso da porta em app/colaboradores/services/vinculo.py:167-177. | Correção na origem da previsão, impacto [nao verificado]. |
| `reconciliar_fantasmas`, app/ponto/management/commands/reconciliar_fantasmas.py:168-194 | Usa escala ativa no diagnóstico textual de dia passado. Decisão de fechar já usa o núcleo, :229-240. Cron somente alarme, app/config/crons.py:427. | Decisão já correta quanto a este sítio. Diagnóstico e incidência [nao verificado]. |
| `detectar_intervalo_ausente`, app/ponto/management/commands/detectar_intervalo_ausente.py:116-144 | Gate por existência de escala ativa pode impedir reconciliação do acervo. `furos_intervalo` já lê DNA/ata, :29-87. Emissão aposentada, :154-167. Cron somente alarme, app/config/crons.py:533. | Medir reconciliações realmente omitidas, [nao verificado]. |
| `censo_fase_12x36 --curar`, app/ponto/management/commands/censo_fase_12x36.py:404-428 | Usa template ativo no POST de correção da virada passada, apesar de consultar vínculo da virada com `escala_vigente`. Cron usa `--lavrar`, app/config/crons.py:692-693; ramo manual :268-269. | Correção na origem do POST. Uso manual e impacto [nao verificado]. |

### Seleções por lote

- `montar_resumos`, app/ponto/services/fechamento_lista.py:67-85,97-98,135: coluna escala e indicador sem escala usam ativos atuais; cálculo da prontidão e juiz do TXT já usam histórico. app/ponto/views.py:1174,1199-1201.
- `ranking`, app/escala/services/furos_diarios.py:116-157: contribuição de cada FuroDiario ao template depende dos vínculos ativos atuais. Chamador de produção [nao verificado].
- `contra_o_template`, app/escala/management/commands/celulas_contra_o_template.py:25-40: vigia de células geradas usa template ativo para dias antigos. Interpretar diferença como diagnóstico, não dinheiro.
- `_jornada_que_mente`, app/escala/services/cadastro_realidade.py:270-327: comparação C2 da jornada declarada atual com dias antigos. O cálculo de períodos valida a geradora, mas continua usando template recebido para o intervalo. app/ponto/juiz_batida.py:249-259,375,417,438.
- `observado_meio_periodo`, app/escala/services/meio_periodo.py:120-219: observa fins de semana passados sob template/posto atual, pode atribuir necessidade de corrigir template errado. Porta app/api/views_mensageria.py:1391-1397.
- `fechar_chamados_meio_periodo`, app/ponto/management/commands/fechar_chamados_meio_periodo.py:44-82,95-113: candidatos ao fechamento são escolhidos pelo template atual, mesmo que fato anterior. Aplicação efetiva [nao verificado].
- `bordas_do_realizado`, app/ponto/services/bordas_realizado.py:54-89: modo livre atual para vigiar dias da competência corrente, inclusive passados. Porta app/ponto/management/commands/bordas_realizado.py:23-25.
- `pares_abaixo_do_piso`, app/ponto/services/piso_intervalo.py:18-71: vigia na janela requerida usa modo de intervalo e marcos do ativo atual. Porta app/api/views_mensageria.py:161.

### Sítios já resolvidos ou de outro efeito

- `regen_exportada`: já seleciona cobertura por cadastro, planeja trechos por vínculo e explicita ambiguidades. app/ponto/portas/regen_exportada.py:225-280.
- `faltas_de_hoje`: pergunta hoje, pela definição e pelo instante recebido. app/ponto/services/faltas_de_hoje.py:28-42.
- `abriu_nao_bateu`: helper recebe data, mas produção usa hoje. app/ponto/services/abriu_nao_bateu.py:104-140,182-203.
- `worklist`: o gap já vem da ata. O posto é rótulo atual, explícito no inventário anterior. app/ponto/worklist.py:11-35,54-75, app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:193-194.
- `diff_espelho_alimentacao`: ativo é baseline deliberada de comparação. app/ponto/management/commands/diff_espelho_alimentacao.py:87-111.

O maior efeito efetivo exige a sonda. A fatia de apuração de furos tem consequência persistida demonstrável por leitura, tanto no cron quanto após alteração de vínculo. app/escala/services/furos_diarios.py:89-102, app/colaboradores/services/pos_vinculo.py:86-93, app/ponto/portas/celula.py:1890-1905. A quantidade atual permanece [nao verificado].

## 19/12 14:19 · sessao 7ccab3444a89 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: corrigir a fonte dos marcos e medir a frota | onde: app/ponto/propositor.py:358

## 1. O desvio e a autoridade

O coletor `dia_posicional_completo` já recebe os insumos necessários para ler o DNA sem consulta adicional. [app/ponto/propositor.py:351-358]

| Insumo | Autoridade utilizada |
|---|---|
| Dia de cada batida | `dia_das_batidas` [app/ponto/propositor.py:351-352] |
| Vínculo vigente | `vinculo_do_dia` [app/ponto/propositor.py:355] |
| Marcos previstos | `ec.tipo_escala.marcos_do_dia(dia)`, template vivo **(desvio)** [app/ponto/propositor.py:358] |
| Completude | `primeiro_furo_posicional` [app/ponto/propositor.py:381-382] |

A correção cabe em uma linha, reutilizando a alimentação existente.

```python
hi, hf, hii, hfi = ec.marcos_do_dia(dia, celulas=celulas)
```

Essa autoridade lê `cel.dna['marcos']` e conserva o fallback declarado para ausência de célula ou de marcos congelados. [app/escala/models.py:1245-1280]

**A lei está respondida.**

- L-020 determina a irretroatividade dos marcos congelados, ressalvada a regeneração formal. [app/docs/LEIS.md:71]
- A seção 4 do CLAUDE.md nomeia expressamente `EC.marcos_do_dia` como leitor da célula. [CLAUDE.md:126-132]
- L-085 e L-025 continuam governando o dia atribuído e o universo apurável. [app/docs/LEIS.md:76,119]

### Chamadores e efeitos

A busca pelo símbolo encontrou um único chamador direto em produção, `chamados.reconciliador.turnos_abertos_de`. Ele devolve uma lista vazia se todos os turnos abertos da janela tiverem seus respectivos dias completos. Caso contrário, devolve a lista original. [app/chamados/reconciliador.py:84-116]

Seus consumidores são:

| Chamador | Uso da resposta |
|---|---|
| `turno_do_chamado_aberto` | Recorta o turno pela entrada declarada ou pelo dia do chamado. [app/chamados/reconciliador.py:119-155] |
| `_tem_turno_aberto` | Converte a lista em booleano quando recebe dia. [app/chamados/reconciliador.py:160-176] |
| `_desempatar_pelo_turno` | Usa as entradas abertas para selecionar o chamado de destino. [app/chamados/services/disputa_emissao.py:138-167] |
| `_resolver_chamado_do_turno` | Testa os demais turnos abertos do dia antes de retratar o chamado. [app/ponto/management/commands/processar_alertas_turno.py:203-219] |

O alcance transitivo compreende:

- Reteste e retratação da premissa dos chamados de turno aberto. [app/chamados/reconciliador.py:290-292,1794-1809]
- Reconciliação periódica dos chamados vivos. [app/chamados/management/commands/reconciliar_chamados.py:80-85]
- Lavra de pergunta órfã, condicionada também à resposta de `pergunta_viva`. [app/chamados/reconciliador.py:376-419,1976-1979]
- Reconciliação de fantasmas, inclusive sua modalidade de aplicação. [app/ponto/management/commands/reconciliar_fantasmas.py:229-267]
- Contagem do invariante A4. [app/chamados/management/commands/auditar_invariantes_chamados.py:1404-1406,1452-1455]

## 2. Divergência produzida pelo cadastro real

O caso estrutural demonstrável é **uma célula histórica cujo template compartilhado foi posteriormente editado**.

A sequência existe pelas portas de produção.

1. `gerar_celulas_periodo` cria a célula com o DNA produzido por `montar_dna`. [app/ponto/portas/celula.py:1468-1471; app/ponto/management/commands/gerar_celulas.py:73-114]
2. `encerrar_vinculo` encerra sua vigência e desativa o vínculo. [app/colaboradores/services/vinculo.py:854-881]
3. `salvar_tipo` grava a alteração do template e propaga a regeneração histórica somente aos vínculos ativos, dentro da janela declarada. [app/escala/services/cadastro_tipo.py:312-355]
4. A geradora encerrada continua respondendo pelos dias de sua vigência. Seu template pode ter mudado enquanto o DNA histórico permanece congelado. [app/escala/alimentacao.py:281-298; app/ponto/portas/celula.py:1474-1484]

Existe adicionalmente a preservação de células barradas pela lavra e das células editadas. [app/ponto/portas/celula.py:336-356]

### Casos registrados no código como provenientes de produção

O teste de bypass do DNA documenta duas ocorrências históricas. [nao verificado]

| Colaborador e dia | DNA | Template vivo | Batidas | Completude esperada, vivo → DNA |
|---|---|---|---|---|
| col610, 02/08/2026 | 05h30–17h30, sem pausa fixa | Ganhou pausa 12h–13h | 05h20, 17h21 | False → True |
| col532, 08/08/2026 | 08h–20h, pausa 12h–13h | 07h–11h, sem pausa fixa | 07h13, 11h24 | True → False |

Os casos estão documentados em `app/escala/tests/test_selo_bypass_marcos_dna.py:65-100`. As respostas acima decorrem da régua posicional se essas duas marcas forem atribuídas ao respectivo dia pelo juiz atual. [app/ponto/propositor.py:128-186,277-338,370-382]

O produtor específico dessas duas ocorrências, seus históricos integrais e a incidência nas competências 10–12/2026 estão **[nao verificado]**.

### Qual resposta muda?

| Resposta | Efeito da fatia |
|---|---|
| Dia da batida | Preservado, pois o mapa já chega julgado antes da leitura dos marcos. [app/ponto/propositor.py:351-358] |
| Completude posicional | Pode mudar nos dois sentidos. [app/ponto/propositor.py:358-382] |
| Turno materializado | Sem escrita direta pelo coletor. Seu escritor é `recompute_turnos`. [app/ponto/nucleo.py:40-63] |
| Chamados e perguntas | Podem mudar por consequência do veto posicional. [app/chamados/reconciliador.py:113-116,376-419,648-671] |
| Dinheiro | Efeito monetário indireto [nao verificado]. |

A lavra c1 possui inclusive um teste que exige o carimbo da pergunta em competência entregue. O alcance efetivo dessa mudança sobre entregues precisa ser medido. [app/chamados/tests/test_e4c_b2b_f0_espinha.py:405-424] [nao verificado]

## 3. Cabe a fatia sem tocar x_2?

**Sim.** A implementação cabe em `app/ponto/propositor.py:358`, com RED em `app/ponto/tests/test_propositor_dia_do_juiz.py:94-114`. Ambos estão fora da lista fornecida em x_2.

Há uma pendência independente para certificar a prop4 integralmente verde. [nao verificado]

- `app/core/tests/test_medida_turno_do_par.py:131-132,229,287` conserva a ocorrência B1 cuja baixa foi registrada em x_1. Esse arquivo pertence a x_2.
- A troca da fonte dos marcos não acrescenta derivação de dia ao detector. [app/core/medida_turno_do_par.py:197-229]

Portanto, a construção desta fatia pode avançar. A certificação geral aguarda a baixa da catraca pela obra em voo. O resultado da nova volta [nao verificado].

## 4. Sonda de somente leitura

A sonda usa todas as células gravadas nas janelas das três competências, pelo corte da empresa atual do colaborador. [app/ponto/janelas.py:22-33,48-69; app/colaboradores/models.py:321]

A pré-seleção emprega os carregadores e a autoridade de vínculo existentes. Para cada candidato divergente, executa o coletor real duas vezes, utilizando exatamente a mesma carga do juiz. A substituição temporária do retorno do template ocorre somente em memória, depois do julgamento do dia. [app/escala/alimentacao.py:54-82,107-161,281-298; app/ponto/propositor.py:348-382]

Executar no shell Django do tenant correspondente, com a transação inicialmente livre. O banco configurado utiliza PostgreSQL. [app/config/settings/saas.py:83-85]

```python
from datetime import timedelta
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador, Empresa
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto.propositor import dia_posicional_completo
from ponto.turnos import dia_das_batidas

um_dia = timedelta(days=1)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    for mes in (10, 11, 12):
        total = vivo_1_dna_0 = vivo_0_dna_1 = 0

        for emp in Empresa.objects.only("pk", "dia_inicio_competencia"):
            ini, fim = janela_fechamento(mes, 2026, emp)

            ids = list(
                Colaborador.objects.filter(empresa_id=emp.pk)
                .values_list("pk", flat=True)
            )
            celulas = celulas_do_periodo(ids, ini, fim)
            escalas = escalas_do_periodo_por_colab(
                ids, ini, fim,
                mais=[c.escala_geradora_id for c in celulas.values()],
            )
            total += len(celulas)

            for (cid, dia), cel in sorted(celulas.items()):
                ec = vinculo_do_dia(
                    cid, dia, escalas.get(cid, ()), celulas=celulas,
                )
                if not ec or not ec.tipo_escala:
                    continue
                if ec.tipo_escala.marcos_do_dia(dia) == (
                    ec.marcos_do_dia(dia, celulas=celulas)
                ):
                    continue

                carga = dia_das_batidas(
                    cid, dia - um_dia, dia + um_dia, com_carga=True,
                )
                dias, batidas, cels_juiz, escs_juiz = carga

                if dia not in dias.values():
                    continue

                ec = vinculo_do_dia(
                    cid, dia, escs_juiz, celulas=cels_juiz,
                )
                if not ec or not ec.tipo_escala:
                    continue

                congelado = ec.marcos_do_dia(dia, celulas=cels_juiz)

                with patch("ponto.turnos.dia_das_batidas",
                           return_value=carga):
                    vivo = dia_posicional_completo(cid, dia)

                    with patch.object(ec.tipo_escala, "marcos_do_dia",
                                      return_value=congelado):
                        dna = dia_posicional_completo(cid, dia)

                if vivo == dna:
                    continue

                vivo_1_dna_0 += int(vivo and not dna)
                vivo_0_dna_1 += int(dna and not vivo)

                print(
                    f"2026-{mes:02d} emp{emp.pk} col{cid} "
                    f"cel{cel.pk} {dia} {int(vivo)}->{int(dna)}"
                )

        print(
            f"2026-{mes:02d} celulas={total} "
            f"1->0={vivo_1_dna_0} 0->1={vivo_0_dna_1} "
            f"mudam={vivo_1_dna_0 + vivo_0_dna_1}"
        )

print("FIM")
```

Execução, contagens e custo da sonda [nao verificado].

## 5. BRIEF para o construtor

```markdown
OBRA: DIA-DA-BATIDA-JUIZ-UNICO — FILA 1, MARCOS PELO DNA
BASE: prop4 119edc4afd38ce4e281ae28369be6460c437a2ba
(hash fornecido; conferência git [nao verificado])

ARQUIVOS
- app/ponto/propositor.py
- app/ponto/tests/test_propositor_dia_do_juiz.py

A REGRA
Célula histórica com DNA 09h–18h, pausa 12h–13h.
Após encerramento do vínculo, o template compartilhado
passa a 09h–13h, sem pausa fixa. Duas batidas atribuídas
ao dia, às 09h e 13h, dão True pelo template e False
pelos quatro marcos congelados.
L-020 manda ler o DNA. [app/docs/LEIS.md:71;
app/ponto/propositor.py:277-338]

O QUE MUDA
Trocar a leitura em app/ponto/propositor.py:358 por
ec.marcos_do_dia(dia, celulas=celulas).
O leitor já implementa o contrato de autoridade e fallback.
[app/escala/models.py:1245-1280]

FORA
Geometria dos intervalos, eixo noturno, materialização,
regeneração e escrita de folha. Toda a lista x_2.
Baixa da catraca anterior em
app/core/tests/test_medida_turno_do_par.py:131-132,229,287.

TESTES [nao verificado]
- RED pelos produtores reais: criar template editável,
  gerar célula v2, registrar as batidas pela porta,
  encerrar o vínculo e editar o template por salvar_tipo.
  Conferir DNA preservado, PKs atribuídas ao dia e
  completude False. [app/ponto/portas/celula.py:1468;
  app/ponto/registro_batida.py:171;
  app/colaboradores/services/vinculo.py:854;
  app/escala/services/cadastro_tipo.py:312-355]
- RED simétrico: DNA com dois marcos, template editado
  com quatro. Completude True.
  [app/ponto/propositor.py:277-382]
- Controle de igualdade com template, célula ausente e
  DNA sem marcos, pelo contrato de fallback.
  [app/escala/models.py:1265-1280]
- Mutante M1: voltar ao template vivo. Morre nos REDs.
- Mutante M2: retirar celulas=celulas da chamada.
  Morre no teto de consultas.
  [app/ponto/tests/test_propositor_dia_do_juiz.py:87-114]
- Conservar os selos de seleção por PK, retratação,
  sobra viva e eixo da jornada.
  [app/ponto/tests/test_propositor_dia_do_juiz.py:141-222]
- Medir frota antes da certificação de impacto.
  Execução dos REDs e mortes propostas [nao verificado].

leitores: app/ponto/propositor.py:358, app/escala/models.py:1245, app/chamados/reconciliador.py:113, app/chamados/reconciliador.py:142, app/chamados/reconciliador.py:171, app/chamados/services/disputa_emissao.py:140, app/ponto/management/commands/processar_alertas_turno.py:204

escritores: app/escala/services/cadastro_tipo.py:312, app/ponto/portas/celula.py:1468, app/ponto/portas/celula.py:346, app/ponto/portas/celula.py:749, app/ponto/registro_batida.py:223, app/colaboradores/services/vinculo.py:854

perguntas de lei: 0

DECISOES:
- D1. Ler os marcos congelados pela autoridade existente.
  [app/docs/LEIS.md:71]
- D2. Reaproveitar a carga do juiz do dia.
  [app/ponto/propositor.py:351-355]
- D3. Preservar a régua posicional e seus contratos.
  [app/ponto/propositor.py:277-338]
- D4. A baixa anterior da catraca fica com a obra que
  detém o arquivo. [app/core/tests/test_medida_turno_do_par.py:287]

LEI-AKITA: origem=L-020, testemunha=EscalaColaborador.marcos_do_dia, RED=porta real de cadastro, juizes novos=0, padrao=Single Source of Truth
```

Padrão registrado em `app/docs/GLOSSARIO.md:11`.

## 19/12 14:18 · sessao c0a01f07751c · - · - · origem=Ronald (tmux)

**Classificação dos 25 arquivos visíveis de x_3**. Aplicabilidade examinada por leitura. O encaixe literal do patch e a execução de testes ficam [nao verificado]. [nao verificado]

| Arquivo | Resultado |
|---|---|
| `app/comunicados/services.py` | Aplica. A cobrança ainda usa tratamento legado de exceções. `:85-100` |
| `app/core/censo_escritas.py` | Aplica. A inferência específica de escrita pelo admin está ausente. `:501-507`, `:560-578`, `:584-638` |
| `app/core/contratos_estruturais.py` | Aplica. A matriz ainda descreve K9 composto de K6 e holerite. `:360-367` |
| `app/core/juizes.py` | Aplica. K9 conserva a definição anterior. K10 tem corte em `app/docs/PROMPTS.md:2328`. `app/core/juizes.py:185-188`, `:351-362` |
| `app/core/portas.py` | Aplica. Falta a entidade e a porta da marca. `:74-79`, `:510` |
| `app/folha/admin.py` | Aplica. Arquivo vazio. `:1-2` |
| `app/folha/models.py` | Aplica. Cadastro da marca ausente. `:46`, `:75` |
| `app/folha/migrations/0014_competenciapagaforadosistema.py` | Novo arquivo. Migração antecedente 0013 localizada, compatibilidade de schema [nao verificado]. |
| `app/folha/services/competencia_paga.py` | Novo arquivo. K6, carga e trava necessários existem em `app/folha/export.py:599`, `:630`, `:650`, `:668`. |
| `app/folha/management/commands/carregar_competencias_pagas.py` | Novo arquivo. Corte do passado em `app/docs/PROMPTS.md:2416`. |
| `app/folha/export.py` | Aplica. Parser ainda fixa 8792, K9 continua K6+holerite, montagem consulta faltas atuais. Preservar `abertos_gravados` e tratamento HE incorporado. `:215`, `:280`, `:709`, `:743`, `:826`, `:851`, `:879`, `:945`, `:1148`, `:1164` |
| `app/folha/services/vigia_txt.py` | Aplica. Parser fixa 8792, Q1 relê TXT, Q2 confere só hash. `:50`, `:53`, `:91`, `:228`, `:312` |
| `app/folha/tests/test_chokepoint_folha_gate.py` | Aplica. Expansão do selo da família. `:28-31`, `:56-85` |
| `app/folha/tests/test_competencia_ja_paga.py` | Novo arquivo, exige revisão dos testes integrados de ausência, célula e Cartório após rebase. `app/ponto/services/ausencia.py:706`, `app/ponto/portas/celula.py:872`, `app/ponto/services/cartorio.py:2435` |
| `app/folha/tests/test_competencia_paga_f22_txt_sem_banco.py` | Novo arquivo, apoio já existe em `app/chamados/tests/e4_apoio.py:52`. |
| `app/folha/tests/test_k6_competencia_entregue.py` | Aplica, acrescenta casos de marca e controle K9. `:58-72` |
| `app/folha/tests/test_l113_a0b_vigia_do_txt.py` | Aplica, amplia Q1/Q2. `:380`, `:390`, `:402`, `:413` |
| `app/ponto/management/commands/celula_veredito_velho.py` | Aplica. Lote ordena colaboradores, aquisição de Empresa ainda ausente. `:159-167` |
| `app/ponto/management/commands/gerar_celulas.py` | Aplica. Universo e rótulo ainda trabalham com TXT/holerite. `:135`, `:170-188`, `:192-214` |
| `app/ponto/portas/celula.py` | **Refazer.** Guarda ainda anterior ao atomic, mas permuta e troca já tomam Colaborador antes das edições. Preservar outbox. `:248`, `:410`, `:709`, `:872`, `:902`, `:1160`, `:1238`, `:1344` |
| `app/ponto/services/ausencia.py` | **Refazer.** Inserir aviso sem perder `insumo_depois` dentro do atomic atual. `:706-707`, `:744`, `:1326` |
| `app/ponto/services/cartorio.py` | **Refazer.** Travas de emissão/adiamento ainda necessitam cura pelo dono. A precedência depois de veto já tem guarda. `:1055`, `:1171`, `:2119`, `:2163`, `:2435`, `:2444`, `:2496` |
| `app/ponto/services/fechamento.py` | Aplica no marco `paga`. A proteção dos invalidadores já está presente. `:1892-1918`, `:2019-2031`, `:2073-2078` |
| `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py` | Aplica. Selo adicional de veto e preservação da foto. `:168-211`; retorno atual em `app/ponto/services/fechamento.py:1619-1620`. |
| `app/ponto/tests/test_cartorio_adiamento.py` | Refazer com Cartório. A única parte visível acrescenta a captura de `robustos`. O restante do diff [nao verificado]. `:15-43`, `:54-74` |

**Restrição relevante do rebase.** Travar Empresa em toda regeneração sem motivo, como faz a f23, contraria o aval de escala e outbox. `app/docs/PROMPTS.md:3572`, `:3574`.

**Fatia candidata.** O cadastro, K10 e RED têm autorização expressa de construção lateral. `app/docs/BACKLOG.md:2546`, `app/docs/CORTES.md:636`. O pouso integral exige migrar os consumidores indicados no corte. `app/docs/PROMPTS.md:2328`.

O FURO4 constitui outra fatia funcional independente do cadastro de pagamento externo, usando K6, a foto do TXT, montagem, vigia e aviso pela porta existente de pauta. A lei já decide. `app/docs/PROMPTS.md:3341`, `app/docs/LEIS.md:161`. A interseção efetiva destas duas fatias com x_4/x_5 fica [nao verificado], pois as listas não chegaram na mensagem nem foram encontradas na cópia. Nenhum arquivo foi criado, editado ou apagado.

## 19/12 14:18 · sessao 187af468e811 · - · - · origem=Ronald (tmux)

**Itens 4 e 5.** O código comprova exposição possível entre empresas do mesmo tenant. Ocorrência e quantidade em produção [nao verificado].

- A aba de pendências expõe matrícula, nome, ID, situação da disputa e idade a usuários autenticados. A gaveta vinculada já recusa acessos fora do escopo. `app/colaboradores/views.py:3167-3184`, `app/chamados/relatorios_disputa.py:47-60`, `app/templates/colaboradores/partials/pendencias_disputa.html:4-12`, `app/colaboradores/views.py:3105-3114`.
- Calendário, regularização, veredito de célula, feriado vira trabalho e fila humana do flip possuem caminhos reais de leitura ou escrita sem restringir o colaborador à visibilidade do solicitante. `app/colaboradores/views.py:2081-2117`, `3118-3164`, `app/ponto/views.py:3498-3508`, `3512-3597`, `3612-3660`.
- Flip, retratação, desfazer retratação e detalhe geográfico possuem a mesma deficiência nas portas imediatamente anteriores. A decisão de par relâmpago já verifica o escopo. `app/ponto/views.py:3419-3468`, `app/ponto/services/par_relampago_na_lista.py:407-409`.

A lei existente combina `tem_acao` e `get_colaboradores_visiveis`, com precedente explícito na gaveta. `app/colaboradores/mixins.py:238-265`, `322-331`, `app/docs/RELATO.md:1197`. Quantidade atingida e dinheiro exportado errado [nao verificado]. A correção cabe na origem da consulta das respectivas portas, conforme `CLAUDE.md:233-238`.

Foram enviados ao agente principal os caminhos completos, arquivos do brief, testes existentes e mutantes propostos. [nao verificado]

## 19/12 14:18 · sessao 78f71736df95 · - · - · origem=Ronald (tmux)

### Censo fora de ponto/escala

| Sítio de produção | Dia ou período | Consequência |
|---|---|---|
| `app/chamados/juizes.py:2090-2117` | `perg.data_evento` | Marco do template ativo, inclusive sem respeitar DNA. Pode classificar resposta correta como implausível, impedir validação e materialização. `app/chamados/services/validacao.py:794-820,1328-1342`; `app/chamados/services/materializacao.py:219-223`. |
| `app/colaboradores/views.py:2363-2396` | Semana solicitada via GET | Agenda passada perde previsão se não existe vínculo ativo. Quando existe, os métodos já consultam a célula, mas podem recorrer ao template atual. `app/escala/models.py:1216-1276`; `app/templates/colaboradores/partials/agenda_modal.html:118-133`. |
| `app/chamados/services/desvio_escala.py:45-99` | Marcos de 1–14 dias anteriores, batidas de 84 dias | Pode deixar de medir ou comparar períodos de regimes distintos, afetando recomendação administrativa. `app/chamados/services/desvio_escala.py:110-145`; `app/chamados/services/explicador.py:200-201`. |
| `app/colaboradores/services/calendario.py:382,634-648` | Janela solicitada | Já verifica vigência nas duas pontas. A precedência completa as geradoras faltantes, mas conserva a foto de folgas exclusiva da ativa. Se `CelulaDia.trabalha=None`, uma geradora diferente pode receber foto incompleta. `app/ponto/precedencia.py:380-434`; `app/escala/models.py:1430-1431,1844-1847`. |
| `app/inteligencia/calculadores.py:300-345` | 30 dias até ontem | A grade já lê células; o filtro de intermitente, a ausência de ativo e o rótulo usam cadastro atual. Pode omitir pessoa ou rotular escala diferente. |
| `app/folha/services/ranking_he.py:130-164` | Competência pedida | Filtra por ciclo atual, podendo alterar composição e soma do ranking de HE históricos. As horas individuais vêm do fechamento gravado. |
| `app/folha/views_retrato.py:89-125` | Competência do retrato | Escala/posto atuais influenciam filtros. O desenho explicita que os campos são cadastro consultado ao exibir. `app/folha/views_retrato.py:19-27,195-201`. Erro de produto ao aplicar cadastro atual [nao verificado]. |
| `app/holerite/views.py:279-313` | Competência da lista de entrega | O cadastro atual recorta a lista e as ações de envio. `app/holerite/views.py:414-438,552-584`. Se a finalidade exige escala histórica [nao verificado]. |

Juíza diária existente `app/escala/alimentacao.py:240-299`, carregador `app/escala/servico_jornada.py:15-60`. Referência de período existente `app/ponto/services/fechamento.py:133-152`, decidida em `app/docs/PROMPTS.md:1504`.

`app/relatorios/pendencias.py:68-105` é diagnóstico de cadastro presente, chamado com hoje por `app/relatorios/views_pend.py:75-85`. O juiz explicita que o objetivo é o regime de hoje em `app/escala/regua_defesa.py:118-170`. O comando `app/relatorios/management/commands/diff_extrato_parcial.py:1-16,104-105` conserva a implementação antiga para medição, declarado fora do pipeline.

O caso reproduzível por leitura de maior gravidade dessa parte é a Defesa-1. Uma resposta 17h para o dia cujo marco congelado era 17h, com template ativo atual marcando saída às 23h, recebe distância de 360 minutos e bloqueio implausível. `app/chamados/juizes.py:2062-2117`; `app/chamados/services/validacao.py:794-797`. A classificação correta consulta o vínculo de D e o DNA por `app/escala/models.py:1245-1276`. É caso dedutível do código, ocorrência em produção [nao verificado].

ENTRADA-DE-OBRA exige colabs e dias medidos ou dinheiro errado já exportado. Todos os quantitativos atuais permanecem [nao verificado]. A correção de seleção diária cabe nos leitores existentes, sem juiz novo, conforme `CLAUDE.md:233-239` e padrão Bitemporal data `app/docs/GLOSSARIO.md:27`.

## 19/12 14:18 · sessao c922d924a276 · - · - · origem=Ronald (tmux)

### F1 — retorno e contagem

A busca pelo símbolo encontrou três chamadores de produção.

| Chamador | Uso atual | Contrato correto |
|---|---|---|
| Aprovação individual | Ignora o retorno. O booleano que controla a notificação de desbloqueio vem de outra função. `app/ponto/services/justificativa.py:405-406,429` | Ignorar a quantidade devolvida. |
| Aprovação em lote | Ignora o retorno e soma justificativas aprovadas. `app/ponto/views.py:1826-1827,1838-1845` | Ignorar a quantidade devolvida. |
| Materialização retroativa | Soma um para qualquer retorno verdadeiro. `app/ponto/services/justificativa.py:752-753` | Somar diretamente a quantidade de retratações bem-sucedidas. |

A materialização registra o total na descrição e no JSON da auditoria e o devolve na mensagem. As duas portas de produção apresentam essa mensagem ao DP:

- Materialização retroativa, `app/ponto/services/justificativa.py:755-762`, `app/ponto/views.py:3320-3325`.
- Resolver dia, `app/ponto/services/veredito_celula.py:345-346`, `app/ponto/views.py:3549-3552`.
- O escritor da auditoria recebe descrição e JSON em `app/core/auditoria.py:8-22`, `app/core/observ.py:137-152`. A camada HTTP apresenta a mensagem em `app/core/respostas.py:167-173`.

O contrato deve devolver inteiro zero para os guardas e para nenhuma retratação efetiva, um para um sucesso e N para N sucessos. Origem envelope encerrada ainda permite sucessos no laço de cobranças. `app/ponto/services/justificativa.py:207-229`. A autoridade do sucesso continua sendo `retratar`, em `app/chamados/reconciliador.py:557-559,593-606,673-677`.

Aplicam-se L-001, L-002, L-003 e L-007. A quantidade nasce junto aos atos existentes e alimenta os leitores da mesma fonte. `app/docs/LEIS.md:59-61,65`. Padrão Single Writer Principle, `app/docs/GLOSSARIO.md:12`.

### Testes [nao verificado]

- POST pelas duas portas, inclusive `ponto:materializar_saida_retroativa` e `ponto:veredito_celula`. Afirmar estados persistidos, número na auditoria e mensagem. `app/ponto/urls.py:44,58`.
- Caso RED de envelope vivo mais cobrança sobrevivente, célula de D e contexto D+1. A fixture de divergência já existe em `app/ponto/tests/test_envio_justificativa_unico.py:50-61`. A montagem integral sem fechamento antecipado pelos sinais está [nao verificado].
- Uma montagem candidata utiliza D igual a hoje, relógio anterior ao fim da escala e `batida_ausente`. O cartório não julga antes do fim do turno nesse caso. `app/ponto/services/cartorio.py:2460-2465`. A falta de coleta da premissa conserva esse módulo vivo no reconciliador reativo. `app/chamados/catalogo/premissa.py:59,127-131`, `app/chamados/reconciliador.py:261-304`. A execução da montagem está [nao verificado].
- Mutantes de contagem booleana, contagem por tentativa, retorno zero com envelope terminal e cobrança viva, contagem exclusiva da origem e duplicação de fechamento da cascata. `app/ponto/services/justificativa.py:222-229,737-753`.
- Testes existentes para adaptar em `app/ponto/tests/test_materializar_saida_caracterizacao.py:46-58,132-152` e `app/ponto/tests/test_justificativa_encerra_origem.py:205-231`.
- Atualizar o dublê de `app/ponto/tests/test_resolver_f1a.py:80,165-169` para inteiro zero. O caso chama a porta e verifica a chamada, mas atualmente não verifica a quantidade. `app/ponto/tests/test_resolver_f1a.py:291-308`.
- O selo estrutural reconhece a chamada dentro de uma soma por AST e mantém a exigência de atomicidade após persistência da aprovação. `app/ponto/tests/test_selo_aprovacao_encerra_origem.py:61-68,94-107,145-154`.

Nenhuma execução de testes ou mutantes foi realizada [nao verificado]. [nao verificado]

## 19/12 14:17 · sessao 679e72f0d607 · - · - · origem=Ronald (tmux)

A leitura dos 27 arquivos de API, Chamados e Colaboradores indica que a f23 precisa de rebase seletivo.

- **Hunks ainda aplicáveis:** entradas HTML e API, FCM, cobrança por competência, filtros de notas, partição do app, vigia e respectivos testes. [nao verificado]
- **Hunks que precisam ser refeitos:** ordem de trava e releitura dos donos nas portas de emissão, declaração e relavra. A main acrescentou verificações de desligamento e pertencimento. `app/chamados/models.py:3497`, `app/chamados/services/disputa_emissao.py:575`, `app/chamados/services/declaracao_texto.py:294`, `app/chamados/services/relavra_via.py:210`.
- **Hunk absorvido funcionalmente:** suporte ao fragmento do endereço. A publicação agora preserva o endereço estruturado, e o URL é composto na leitura. `app/chamados/services/tarefa_do_dia.py:908`, `app/chamados/services/tarefa_do_dia.py:1164`.
- **Pendência adicional:** a f23 exclui destinos do contador de vencidos, mas conserva o contador de pessoas caladas sem canal. A Pauta ainda pode encaminhar essas pessoas ao painel. `app/chamados/services/cobranca.py:247`, `app/chamados/services/cobranca.py:276`.

A regra aplicável distingue ressuscitada paga (lista DP), silêncio decidido em aberta (admin) e ressuscitada sem ato (colaborador). `app/docs/CORTES.md:653`, `app/docs/PROMPTS.md:2472`.

Mapa individual com os 27 arquivos e respectivas referências encaminhado ao coordenador. Interseções com x_4 e x_5 [nao verificado].

## 19/12 14:16 · sessao 28a12bb41c84 · - · - · origem=Ronald (tmux)

**Origem em cobrança encerrada.** O reenvio conserva `chamado_origem` histórico, atualiza a mesma justificativa pendente e vincula o chamado escolhido pelo ponteiro `justificativa_relacionada`. Se não há cobrança viva do dia, abre ou reutiliza envelope `justificativa_colab`. Isso ocorre pelo app, web por dia e web por entrada. `app/ponto/services/justificativa.py:89-124,139-144,154-183`, `app/api/views.py:1938-1944`, `app/ponto/views.py:1617-1648`.

- O R13 comprova essas duas alternativas nas três portas e nos quatro estados terminais, com identidade da justificativa, origem preservada, novo ponteiro e chamado vivo. Seus testes terminam antes da aprovação. `app/ponto/tests/test_envio_justificativa_unico.py:350-475`, `app/chamados/catalogo/motor.py:24-32`.
- Na aprovação sem saída, a origem terminal passa pela condição falsa de `ch.status_local in VIVOS`. Sendo cobrança, também fica fora do laço reservado às origens `justificativa_colab`. O novo envelope ou cobrança ligada permanece vivo, na ausência de outro ato de encerramento. Sem célula, o signal da justificativa tampouco produz encerramento pelo cartório. `app/ponto/services/justificativa.py:222-229,393-406`, `app/ponto/signals.py:197-204`, `app/ponto/services/cartorio.py:2427-2429`.
- Com saída, o signal da batida pode retratar a cobrança mediante a premissa e as guardas existentes. A materialização também pode encerrar a cobrança pelo contexto do dia em sua cascata. O envelope está fora do catálogo de premissas do reconciliador e dos módulos da cascata. `app/ponto/signals.py:245-254`, `app/chamados/reconciliador.py:255-258,1900-1918`, `app/chamados/catalogo/premissa.py:46-68`, `app/ponto/services/justificativa.py:232-244,737-753`.
- A cobrança nova pode nascer pelo alertador `turno_aberto`, emissor C2 ou detector de ausências acionado pelo cartório. O reenvio a seleciona e a vincula. `app/ponto/management/commands/processar_alertas_turno.py:324-354`, `app/chamados/reconciliador.py:1038,1209-1221`, `app/ponto/services/cartorio.py:2119,2163,2227`, `app/ponto/management/commands/detectar_ausencias.py:29,705-725`, `app/ponto/services/justificativa.py:29-40,178-183`.
- A nota da aprovação individual vai para a origem histórica. O fechamento legado do bloqueio de entrada limita-se a `entrada_bloqueada_turno_aberto`. `app/ponto/services/justificativa.py:421-422,258-270`, `app/chamados/utils.py:7-21`.

Os 171 casos pendentes em 57 colaboradores correspondem à exposição informada no anexo x_2. A quantidade de aprovações que efetivamente deixaram um chamado vivo está [nao verificado].

## 19/12 14:16 · sessao b5a7e577cded · - · - · origem=Ronald (tmux)

Sete bloqueios conferidos na cópia:

| Bloqueio | Situação atual |
|---|---|
| Invalidação da 09 | Respondido na origem. A guarda precede o `UPDATE`. `app/ponto/services/fechamento.py:2073–2081` |
| Fixture de travas | Aberto. Matrícula continua automática e adquire trava de Colaborador. `app/ponto/tests/test_contract_competencia_lavrada.py:31–37`, `app/colaboradores/models.py:427–439` |
| Mutantes 01–03 | Aberto o selo comportamental. A guarda e a trilha existem, mas o teste usa inspeção de fonte. `app/ponto/portas/celula.py:248–251`, `app/ponto/portas/celula.py:444–457`, `app/ponto/tests/test_contract_competencia_lavrada.py:118–133` |
| FURO4 | Aberto. Montagem e homologação consultam faltas atuais, leitor do TXT fixa 8792, e criação/aprovação carecem do aviso cortado. `app/folha/export.py:851`, `app/folha/export.py:1181`, `app/folha/services/vigia_txt.py:91`, `app/ponto/services/ausencia.py:744`, `app/ponto/services/ausencia.py:1326`, `app/docs/PROMPTS.md:3341` |
| Callback robusto | Aberto tecnicamente, encaminhado ao Cartório. BACKLOG declara fechado, mas código mantém `robust=True`. `app/docs/BACKLOG.md:2547`, `app/ponto/services/cartorio.py:2444` |
| Mutante 06 | Respondido em código e teste existente. `app/ponto/services/cartorio.py:2496–2509`, `app/ponto/tests/test_cartorio_c13_sem_banco.py:76–85` |
| Certificação integral | [nao verificado] |

A lista de arquivos x4/x5 não consta dos anexos recebidos, de modo que a ausência de interseção permanece [nao verificado]. Uma fatia condicional somente de testes pode corrigir a fixture e o selo da lavra em `app/ponto/tests/test_contract_competencia_lavrada.py:26–133`, aproveitando a porta existente. `app/docs/LEIS.md:59–60`, `app/docs/PLANO-PADROES.md:56–58`.

## 19/12 14:16 · sessao 2569aa171b43 · - · - · origem=Ronald (tmux)

**F1 comporta construtor com zero perguntas de lei.** L-002 exige que contador e tela leiam a mesma autoridade e L-007 exige escritor canônico e trilha fiel (`app/docs/LEIS.md:60,65`). L-070 exige casos que mordam (`app/docs/LEIS.md:99`). Padrão existente `padrao=escritor unico` (`app/docs/GLOSSARIO.md:13`), conforme L-123 (`app/docs/LEIS.md:146`).

**Origem encerrada — leis candidatas lidas:**

- `JUSTIFICATIVA-ENCERRA-ORIGEM` define aprovação como fato que regulariza o chamado de origem, pela porta de retratação. O coletor já considera regularizada a cobrança que aponta para J aprovada. O alcance escrito é a origem (`app/docs/BACKLOG.md:1235`, `app/ponto/services/justificativa.py:190-201`, `app/chamados/models.py:1353-1368`, `app/ponto/tests/test_justificativa_encerra_origem.py:1-15`).
- `CORTE-CADERNO-1330-1-CHAMADO-SEM-PERGUNTA` manda encerrar pelo evento que resolve o caso, com trilha. Responde para chamado sem pergunta cujo caso foi resolvido. Não determina quais novos chamados ligados a J de origem encerrada têm seu caso resolvido pela aprovação (`app/docs/CORTES.md:676`).
- L-061 e LU-16 determinam leitura da lâmpada e do fato na célula, sem fechamento por silêncio. Não definem o alcance do ato de aprovação (`app/docs/LEIS.md:97`, `app/docs/CORTES.md:613`).
- L-088 distingue falta e furo. L-125 rege fechamento por lastro de chamado de cluster. L-129 e L-130 regem dono e resposta de pergunta. Nenhuma determina o alcance da aprovação neste caso (`app/docs/LEIS.md:122,148,151,153`).
- `SELO-FECHAR3-QUEM-SOBREVIVE` elege a cobrança mais nova para deduplicação da cobertura. Não determina fechamento pós-aprovação (`app/docs/CORTES.md:547`).
- `JUSTIFICATIVA-PAGA-O-PERIODO-B` trata do efeito parcial de uma J aprovada, sem definir os chamados alcançados (`app/docs/CORTES.md:542`).
- `DESLIGAMENTO-ENCERRA-PERGUNTA-RESPONDIDA` protege respostas pendentes no desligamento (`app/docs/CORTES.md:548`). `LEI-RESOLVER-COM-PERGUNTA-ABERTA-2311-1306` define outro ato, Resolver dia (`app/docs/CORTES.md:694`).
- `ORFAS-VOLTOU-REABRE-1812-1410` determina destino das perguntas órfãs e fechamento das sem resposta quando o dia já se resolveu (`app/docs/CORTES.md:764-766`).
- `APP-AVISOS-E-CHAMADOS-1912-0955` exige vinculação na entrada para MSG-2/3. Não define o encerramento depois da aprovação (`app/docs/CORTES.md:803-807`).
- L-099 define coerência estrutural. L-110 e L-117 mandam explicitar a lacuna onde a regra não responde (`app/docs/LEIS.md:124,138,140`).

A cobrança nova que aponta para J fica elegível pela premissa existente. O envelope é catalogado sem fato próprio do dia (`app/chamados/models.py:1367-1368`, `app/chamados/catalogo/modulos.py:190-191`). A elegibilidade da cobrança e o corte condicional de chamado sem pergunta ainda deixam indefinido o alcance integral do ato de aprovação.

**LEI FALTA: quando J é aprovada com origem histórica em cobrança já encerrada, a aprovação deve alcançar também o envelope ou a nova cobrança viva que passou a apontar para essa mesma J, preservadas as guardas atuais da retratação?** (`app/ponto/services/justificativa.py:163-183,207-229`). Incidência pós-aprovação em produção [nao verificado]. O anexo x_2 informa exposição de 171 pendentes em 57 colaboradores, sem prova dos estados após aprovação [nao verificado].

Duas fatias. F1 imediatamente construtível, segunda dependendo do alcance decidido.

## 19/12 14:15 · sessao cb3acf16e018 · - · - · origem=Ronald (tmux)

**B1 — PREEXISTENTE, BLOQUEIA.** O contraexemplo literal está errado. T560 e pausa190, portanto I0 nos três leitores. O oráculo soma o vão entre pares (app/ponto/calculador/nucleo.py:147-158). O RED ORM inverso prova a divergência: T650, pausa70, motor I60 e oráculo I0 (app/ponto/tests/test_intervalo_regressoes_f17.py:185-196). A main tinha as mesmas contas pelo x_2. Um possível RED no sentido original usa E10:30/S16:00/E16:30/S20:20, com cadastro 07–16, pausa30 entre os dois períodos e janela desligada. O produtor recusa classificar S16 como pausa porque coincide com a borda, portanto o motor conserva I0 e o oráculo calcula I30 (app/ponto/turnos.py:393-442,1497-1508). Execução desse segundo RED [nao verificado].

**B2 — PREEXISTENTE, BLOQUEIA.** P550, T680, I130. O declarado atual é85, limite do oráculo635, HE45. Comercial usa limite720, obtém HE0 por cancelamento. O cadastro ORM original usa base12x36 por default, também permitindo HE45 no motor e fechamento, pois utiliza diretamente P550 (app/escala/models.py:169-174, app/ponto/motor_calculo_v2.py:2195-2210). A guarda da exportação aceita HE45 porque usa o mesmo D85 (app/folha/porta_export.py:344-370,590). A origem é a dupla autoridade do previsto e desconto (app/escala/utils.py:2361-2403,2482-2496) e o limite comercial independente (app/ponto/motor_calculo_v2.py:3852-3880). A main mantinha os mesmos cálculos no x_2. Mutantes propostos: restituir somente a primeira pausa e voltar ao limite comercial construído pela primeira pausa.

**Fila 1 — PREEXISTENTE, FILA.** A releitura recupera a pausa60 mesmo com desconto zero e devolve T300 contra T360 (app/ponto/calculador/periodo.py:771-797). A guarda é anterior à obra conforme x_2. A busca `rg -n '\breler\b|calculador\.periodo' app --glob '*.py' --glob '!**/tests/**'` encontrou a definição e comentários, além dos imports de funções distintas em app/ponto/calculador/alimentacao.py:63,480. Chamador de produção de `reler` [nao verificado].

Uma cura de origem comum a B1 e fila 1 é publicar e transportar integralmente as quantidades da valoração conservada de cada período, já presentes em app/ponto/juiz_batida.py:913-915,1270-1273. O motor as consome em app/ponto/motor_calculo_v2.py:2290-2311. Os leitores precisam preservar as grandezas publicadas. O corte da obra exige a decisão no juiz existente (app/docs/CORTES.md:767). O contrato x_3 e a execução dos mutantes [nao verificado].

## 19/12 14:14 · sessao eca4631fd0c3 · - · - · origem=Ronald (tmux)

### Fila 3 — BLOQUEIA, PREEXISTENTE

- Comercial noturno com P660, T610, I0. Motor conserva limite480 e HE130 (120/10), oráculo aplica P660 e HE0. Mesma divergência pela main, conforme diff fornecido e RED `app/ponto/tests/test_ramo2b_motor_reds.py:82–113`, `app/ponto/motor_calculo_v2.py:3852–3887`, `app/ponto/calculador/regras.py:881–900`.
- A porta real admite comercial diurno com HPD noturno, embora rejeite template comercial escalar noturno. `app/escala/models.py:362–380,676–703,758–792`, `app/escala/services/cadastro_tipo.py:154–180,267–269,309`, `app/ponto/management/commands/gerar_celulas.py:73–103`. Teste ORM confirma comercial com DNA noturno `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:236–280,311–315`.
- A lei mantém 480 para RAMO2-B, reservando a mudança do limite da virada pela grade à E1C. `app/docs/PROMPTS.md:3148,3160`.
- Grava HE divergente no DiaPago oráculo `app/ponto/services/fechamento.py:1509–1544`, `app/ponto/services/dia_pago.py:344–362`.
- Cura na origem da resposta financeira do juiz já existente, compartilhando referência HE do comercial para o dia com B2. RED ORM HPD 19–07, pausa00–01, batidas19:50/S00/E01/S07, exigir 130 nos três leitores. Mutante tira referência 480 no noturno. Execução [nao verificado].

### Fila 4 — BLOQUEIA, ENTREGA

- Dobra F15 comercial com 300 diurnos, crédito90 noturnos, gozo15, déficit45. Esperado pago255 + crédito90, total345, split noturno90. A recomposição entrega N90, mas o comercial reinicializa a HE e dobra seus portadores. O portador aberto recebe noturna0, fazendo o déficit sair de um crédito que foi falsamente considerado diurno. Resultado pago300 + portador45, total345, HE100 noturna0. `app/ponto/tests/test_intervalo_regressoes_f15.py:21–42`, `app/ponto/juiz_batida.py:1213–1229`, `app/ponto/motor_calculo_v2.py:3144–3151,3797–3806,3825,2048–2083,1148–1151,782–820`.
- Main conservava T390 sem transportar noturno creditado ou déficit recomposto, I0, dobra390, split0, conforme x_2. Split preexistente, entrega da recomposição incompleta, inclusive conferência por bloco exigida pela L-131 `app/docs/LEIS.md:154`.
- `registrar_batida` aceita a sequência espaçada E17/S22/E22:15/E23:45 `app/ponto/registro_batida.py:171–230`. Sem testemunha de ata fixa, o pareador pode fechar primeiro par e deixar as duas E abertas, permitindo a borda posicional, que o motor credita. `app/ponto/turnos.py:1363–1377,1424–1427,1474–1504,656–687`, `app/ponto/adaptador_motor.py:36–81`, `app/ponto/motor_calculo_v2.py:3076–3103`. F9 pela porta de fatia tem geometria análoga sem mock do pareador `app/ponto/tests/test_intervalo_reducao_f9.py:35–53`. Geometria exata efetiva em produção [nao verificado].
- Escritores `dia_pago.py:208`, `fechamento.py:1221`. Oráculo reproduz HE dos portadores `alimentacao.py:734–746`, releitura conserva `periodo.py:627–635`.
- Cura em `_escrever_dobra_do_dia` `motor_calculo_v2.py:2048–2083`, usando a resposta das parcelas fechadas antes de publicar a dobra no portador, preservando-a na reapuração comercial. RED ORM feriado comercial, sem mock de pareador, exigindo 255/90, N90, I45. Mutante volta a dobrar portador sem parcelas. Execução [nao verificado].

### Fila 6 — PREEXISTENTE

- D1–D3, três jornadas com P240, T300, HE60, vínculo encerra D3, janela até D5. Juíza devolve None em D5, esmeril pula inteiro a apuração por fatia, perde A6 de três dias. `app/escala/alimentacao.py:213–224,294–298`, `app/ponto/services/esmeril_espelho.py:190–214,233–241`, `app/ponto/tests/test_esmeril_espelho.py:180–190`. Guarda igual na main pelo x_2.
- Porta real `app/escala/views.py:488–514` chama `app/colaboradores/services/vinculo.py:854–880`. O retrato individual alcança a falha `app/api/views_mensageria.py:1825`. A frota requer vínculo hoje `app/colaboradores/queries.py:50–65`, mas a janela encerra ontem `app/ponto/services/esmeril_espelho.py:57–78`. Um vínculo novo hoje após lacuna ontem permite omissão também na lavra. Ocorrência [nao verificado].
- Lavra persistida pelo cron `app/config/crons.py:694` e `app/ponto/services/esmeril_espelho.py:383–417`, silenciosamente sem A6. Folha usa exclusivamente A2/A8 `app/escala/services/escala_certa.py:42`, `app/ponto/services/esmeril_espelho.py:132–136`.
- Cura na autoridade de assinatura, retirando o portão do último dia em `esmeril_espelho.py:190–191` e deixando apuração resolver vigência `fechamento.py:278–316`. Leitores `esmeril_espelho.py:257,292,383–417`, `api/views_mensageria.py:1810,1825`, `escala/services/cadastro_realidade.py:1127–1156`, `chamados/services/validacao.py:1364–1375`. RED ORM encerramento por serviço depois de três dias HE60 e janela estendida, exigir A6 dos três dias. Mutante repõe guarda do último dia.
- Destino BLOQUEIA se considerada a omissão persistida ou obrigatoriedade da apuração por fatia. Mesmo sendo diagnóstico regravável, a ausência de produtor não se sustenta. O contrato literal x_3 [nao verificado]. Pela regra de dúvida, BLOQUEIA.

## 19/12 14:13 · sessao f9a63fd74b7d · - · - · origem=Ronald (tmux)

B3, B4 e B5 **BLOQUEIAM**. Os três defeitos decorrem da introdução dos marcos escalares na obra, ausentes na main conforme o diff fornecido. Comparação independente pelo Git [nao verificado].

- **B3 — REGRESSÃO.** O cartório publica duas faltas escalares, mas os leitores contam zero. O contexto do chamado recriado também perde as faltas. Origem da cura em `app/ponto/services/lastro.py:120-147`, com prova positiva publicada pelo juiz existente. A retenção financeira pela falta exclusiva de pausa já está isentada em `app/folha/export.py:1328-1335`.
- **B4 — REGRESSÃO/ENTREGA.** A impressão atual provoca pulo antes da publicação escalar. A segunda guarda também compara exclusivamente `batida_sem_par`. Cura pelo mecanismo existente de versão da regra e pelas guardas de idempotência, respeitando o horizonte de `app/docs/LEIS.md:147`. Evidências em `app/ponto/services/cartorio.py:162-164,1640-1667,1690-1712,1775-1783`.
- **B5 — REGRESSÃO/ENTREGA.** Retratar as únicas duas batidas pela porta humana alcança o ramo sem adesão, cuja guarda omite o escalar. O escritor substitui a ata anteriormente entregue. Produtor em `app/ponto/views.py:3537-3546`, `app/ponto/services/retratar_humano.py:159-199` e `app/ponto/registro_batida.py:392-401`. Perda em `app/ponto/services/cartorio.py:1490-1556`. Violação expressa de `app/docs/CORTES.md:767`, que exige exportada intocada.

Enviei ao agente principal os chamadores, as propostas de RED e mutantes e o modo de sondar os estados usando as autoridades reais em leitura. O molde `x_4_coleta.py` está ausente da cópia examinada [nao verificado].

## 19/12 14:11 · sessao 22a69df1f5f6 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: verde 0 | proximo: executar as duas sondas na sombra e comparar [nao verificado] | onde: app/ponto/propositor.py:341

## 1. Universo

O universo é composto pelos pares distintos `(colaborador_id, data_turno)` de `TurnoMaterializado` com entrada presente e saída ausente, incluindo colaboradores inativos, sem limite de competência. A consulta do veto alcança o dia solicitado e sua véspera. Cada dia materializado será julgado individualmente, inclusive quando o `all()` do veto interromperia a avaliação. `app/chamados/reconciliador.py:84-116`.

| Leitor | Alcance incluído |
|---|---|
| Reconciliador | Chamados vivos com premissa de turno e perguntas órfãs reatáveis. `app/chamados/reconciliador.py:246-312`, `1842-1981` |
| Disputa emissão | Candidatos que chegam ao desempate pelo turno. `app/chamados/services/disputa_emissao.py:102-167`, `238-248` |
| Alertas de turno | Chamados encontrados pelo resolvedor de turnos encerrados. `app/ponto/management/commands/processar_alertas_turno.py:75-88`, `153-218` |
| Reconciliar fantasmas | Chamados vivos dos módulos-alvo com dia estruturado. `app/ponto/management/commands/reconciliar_fantasmas.py:154-177`, `227-239` |
| Auditor A4 | Chamados encerrados reabríveis, com furo apurado. Seus dias entram no universo e recebem a indicação do leitor A4. `app/chamados/management/commands/auditar_invariantes_chamados.py:1361-1379`, `1404-1455` |

## 2. Assinaturas conferidas

Encontrei ambas as árvores locais. As assinaturas abaixo coincidem, inclusive os números das linhas, na main `5140f952b` e na cópia `119edc4afd38ce4e281ae28369be6460c437a2ba`.

| Função | Assinatura e localização nas duas árvores |
|---|---|
| Completude | `dia_posicional_completo(colab, dia)` — `app/ponto/propositor.py:341` |
| Veto | `turnos_abertos_de(colab, dia)` — `app/chamados/reconciliador.py:84` |
| Turno específico | `turno_do_chamado_aberto(ch, *, dia=None)` — `app/chamados/reconciliador.py:119` |
| Janela aberta | `_tem_turno_aberto(colab, dia=None)` — `app/chamados/reconciliador.py:160` |
| Premissa | `_premissa_viva(ch)` — `app/chamados/reconciliador.py:307` |
| C1 | `lavrar_sem_turno_aberto(p, colab=None, dia=None)` — `app/chamados/reconciliador.py:343` |
| Órfãs | `perguntas_orfas_reatavies(colab)` — `app/chamados/reconciliador.py:1842` |
| Reatamento | `reatar_pergunta_orfa(p, colab)` — `app/chamados/reconciliador.py:1890` |
| Dia do chamado | `dia_do_fato(chamado, fortes=False, *, so_contexto=False, estruturado=False)` — `app/chamados/juizes.py:90` |
| Vitalidade | `pergunta_viva(p, hoje=None, *, carga=None, agora=None)` — `app/chamados/juizes.py:936` |
| Resposta | `pergunta_respondida(p)` — `app/chamados/juizes.py:1745` |
| Leitura composta | `composta(cls, p, *, agora=None)` — `app/chamados/models.py:5150` |
| Fato da classe | `fato_da_classe(modulo_origem, subcategoria=None)` — `app/chamados/catalogo/premissa.py:138` |
| Competência | `competencia_do_fato(colaborador, quando)` — `app/ponto/services/fechamento.py:1991` |
| Exportação | `empresas_exportadas_no_escopo(mes, ano, empresa_id=None, colaborador_ids=None, *, empresa_ids=None)` — `app/ponto/services/fechamento.py:1867` |
| Guarda | `empresas_com_competencia_guardada(mes, ano, empresa_id=None, colaborador_ids=None, *, empresa_ids=None, exportadas=None)` — `app/ponto/services/fechamento.py:1932` |

A assinatura interna de `dia_das_batidas` mudou. A sonda consulta o coletor comum às duas revisões, `dia_posicional_completo`. `app/ponto/turnos.py:3027`, `app/ponto/propositor.py:341`.

**Intercepção do c1.** A sonda executa também as guardas internas de `carimbar`, inclusive o segundo julgamento do C6, e interrompe o ato na entrada de `DecisaoPergunta.registrar`. Nesse ponto, todas as guardas anteriores à persistência já foram ultrapassadas. `app/chamados/reconciliador.py:343-419`, `app/chamados/models.py:3802-3940`, `5296-5308`.

## 3. Sonda

`resposta` representa a completude para `dia`, a premissa para `chamado` e a vitalidade C6 para `pergunta`. `c1_no_reatar=null` identifica o caso em que o fluxo real escolheu outro ramo antes do c1. `c1` contém o resultado da consulta isolada ao c1. `app/ponto/propositor.py:341`, `app/chamados/reconciliador.py:307-312`, `1890-2000`, `app/chamados/juizes.py:936`.

```python
import io
import json
import logging
import sys
import traceback
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import date, datetime, timedelta
from functools import lru_cache
from unittest.mock import patch

AGORA = datetime.fromisoformat("2026-12-19T14:00:00-03:00")
UM_DIA = timedelta(days=1)
TIPOS = ("dia", "chamado", "pergunta", "alerta", "a4")


class C1Escolheu(BaseException):
    pass


class OutroRamo(BaseException):
    pass


class DiaIndeterminado(Exception):
    pass


def erro_seguro(exc):
    quadros = traceback.extract_tb(exc.__traceback__)
    if quadros:
        q = quadros[-1]
        nome = q.filename
        if "/app/" in nome:
            nome = "app/" + nome.rsplit("/app/", 1)[1]
        else:
            nome = nome.rsplit("/", 1)[-1]
        local = f"{nome}:{q.lineno}"
    else:
        local = None

    return {"erro": type(exc).__name__, "linha": local}


def linha_base(tipo, identificador, cid, dia=None):
    return {
        "tipo": tipo,
        "id": identificador,
        "colab_id": cid,
        "dia": dia.isoformat() if dia else None,
        "resposta": None,
        "competencia": None,
        "empresa_id": None,
        "exportada": None,
        "guardada": None,
    }


def totais(linhas):
    resultado = {
        tipo: {"total": 0, "erros": 0}
        for tipo in TIPOS
    }
    for linha in linhas:
        t = resultado[linha["tipo"]]
        t["total"] += 1
        t["erros"] += int("erro" in linha)
    return {"tipo": "totais", "por_tipo": resultado}


def coletar():
    # Infraestrutura do molde x_coleta.py fornecido.
    from django.contrib.auth.models import User
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    from colaboradores.models import Colaborador
    from colaboradores.queries import colaboradores_em_uso
    from core.constants import isento_ponto
    from core import utils as core_utils
    from escala.models import FuroDiario

    from chamados import reconciliador as rec
    from chamados import juizes
    from chamados.catalogo import premissa
    from chamados.catalogo.motor import VIVOS, TERMINAIS, decidir
    from chamados.models import ChamadoColaborador, DecisaoPergunta
    from chamados.services import disputa_emissao, fio

    from ponto.models import TurnoMaterializado
    from ponto.propositor import dia_posicional_completo
    from ponto.services import fechamento
    from ponto.management.commands import processar_alertas_turno

    # Modelos:
    # app/ponto/models.py:1244
    # app/chamados/models.py:41,3005
    # app/colaboradores/models.py:283,321
    # app/escala/models.py:2040

    linhas = []
    bruto = defaultdict(set)
    origens = defaultdict(set)
    extras_chamado = defaultdict(set)
    atual = None

    veto_real = rec.turnos_abertos_de
    c1_real = rec.lavrar_sem_turno_aberto

    codigo_alerta = (
        processar_alertas_turno.Command
        ._resolver_chamado_do_turno.__code__
    )
    codigo_desempate = disputa_emissao._desempatar_pelo_turno.__code__

    @lru_cache(maxsize=None)
    def estado_competencia(empresa_id, mes, ano):
        # app/ponto/services/fechamento.py:1867,1932
        ids = [empresa_id]
        exportadas = set(
            fechamento.empresas_exportadas_no_escopo(
                mes, ano, empresa_ids=ids,
            )
        )
        guardadas = set(
            fechamento.empresas_com_competencia_guardada(
                mes, ano,
                empresa_ids=ids,
                exportadas=exportadas,
            )
        )
        return empresa_id in exportadas, empresa_id in guardadas

    def classificar_competencia(linha, colab):
        linha["empresa_id"] = colab.empresa_id
        if linha["dia"] is None:
            raise DiaIndeterminado()

        # app/ponto/services/fechamento.py:1991
        mes, ano = fechamento.competencia_do_fato(
            colab, date.fromisoformat(linha["dia"]),
        )
        linha["competencia"] = f"{ano:04d}-{mes:02d}"
        (
            linha["exportada"],
            linha["guardada"],
        ) = estado_competencia(colab.empresa_id, mes, ano)

    def janela_bruta(cid, dia):
        return bruto[cid].intersection((dia - UM_DIA, dia))

    def observar_veto(colab, dia):
        # Observa a entrada da funcao REAL.
        # app/chamados/reconciliador.py:84-116
        cid = getattr(colab, "pk", colab)
        dias = janela_bruta(cid, dia)

        if atual is not None and dias:
            fonte = atual["fonte"]
            chamador = sys._getframe(1)

            # As duas funcoes recebem o turno pelo veto, mas nao
            # entregam o chamado ao observador. Capturamos os objetos
            # que o leitor real ja selecionou.
            # app/chamados/services/disputa_emissao.py:138-167
            if chamador.f_code is codigo_desempate:
                fonte = "disputa_emissao"
                for ch, _ in chamador.f_locals["cands"]:
                    extras_chamado[ch.pk].add(
                        (fonte, dia.isoformat())
                    )

            # app/ponto/management/commands/processar_alertas_turno.py:164-207
            elif chamador.f_code is codigo_alerta:
                fonte = "processar_alertas_turno"
                ch = chamador.f_locals["_ch"]
                extras_chamado[ch.pk].add(
                    (fonte, dia.isoformat())
                )
                atual["linha"]["chamado_id"] = ch.pk

            atual["consultas"].add(dia.isoformat())
            atual["leitores"].add(fonte)

            for d in dias:
                origens[(cid, d)].add(fonte)

        return veto_real(colab, dia)

    def observar_log(logger, registro):
        # Captura excecoes registradas pelos leitores sem emitir
        # mensagem, contexto ou texto pessoal.
        # app/core/observ.py:73-85
        if atual is not None and registro.exc_info:
            exc = registro.exc_info[1]
            if exc is not None:
                atual["falhas"].append(erro_seguro(exc))

    def medir(linha, colab, fonte, operacao):
        nonlocal atual
        atual = {
            "linha": linha,
            "fonte": fonte,
            "consultas": set(),
            "leitores": set(),
            "falhas": [],
        }

        manter = False
        try:
            # Savepoint por item. Uma falha SQL nao inutiliza
            # a transacao de leitura da frota inteira.
            try:
                with transaction.atomic():
                    manter = bool(operacao())
            except Exception as exc:
                atual["falhas"].append(erro_seguro(exc))

            if manter or atual["falhas"]:
                try:
                    with transaction.atomic():
                        classificar_competencia(linha, colab)
                except Exception as exc:
                    atual["falhas"].append(erro_seguro(exc))

                linha["dias_consulta_veto"] = sorted(
                    atual["consultas"]
                )
                linha["leitores"] = sorted(atual["leitores"])

                if atual["falhas"]:
                    falhas = atual["falhas"]
                    linha.update(falhas[0])
                    linha["falhas"] = falhas

                linhas.append(linha)
        finally:
            atual = None

    def usuario_sistema_leitura():
        # Intercepta o get_or_create da funcao original.
        # app/core/utils.py:6-17
        return User.objects.get(username="sistema")

    def simular_c1(p, colab=None, dia=None):
        def parar_registro(linhas_ato, *, projecao=None):
            # app/chamados/models.py:3929-3940,5296
            if (
                linhas_ato
                or projecao is None
                or projecao[0] is not p
                or p.via_resolucao != p.VIA_SEM_TURNO_ABERTO
            ):
                raise RuntimeError()

            raise C1Escolheu()

        with (
            patch.object(
                core_utils, "get_user_sistema",
                new=usuario_sistema_leitura,
            ),
            patch.object(
                DecisaoPergunta, "registrar",
                new=parar_registro,
            ),
        ):
            try:
                # app/chamados/reconciliador.py:343
                return c1_real(p, colab=colab, dia=dia)
            except C1Escolheu:
                return True

    def medir_orfa(p, colab, linha):
        # Juiz de resposta composta.
        # app/chamados/models.py:5150
        # app/chamados/juizes.py:1745
        if juizes.pergunta_respondida(DecisaoPergunta.composta(p)):
            return False

        # app/chamados/juizes.py:936
        linha["resposta"] = juizes.pergunta_viva(p)
        linha["c1"] = None
        linha["c1_no_reatar"] = None
        linha["destino_escolhido_id"] = None

        def observar_c1(pergunta, colab=None, dia=None):
            if linha["dia"] is None and dia is not None:
                linha["dia"] = dia.isoformat()

            resultado = simular_c1(
                pergunta, colab=colab, dia=dia,
            )
            linha["c1_no_reatar"] = resultado
            linha["c1"] = resultado
            return resultado

        def parar_costura(pergunta, chamado, *args, **kwargs):
            # app/chamados/services/fio.py:1114
            linha["destino_escolhido_id"] = chamado.pk
            raise OutroRamo()

        def parar_c2(pergunta, colaborador, dia):
            # app/chamados/reconciliador.py:951
            raise OutroRamo()

        # Executa a ordem real derivacao -> historico -> c1 -> c2.
        # app/chamados/reconciliador.py:1890-2033
        with (
            patch.object(
                rec, "lavrar_sem_turno_aberto", new=observar_c1,
            ),
            patch.object(
                fio, "reapontar_resolvedora", new=parar_costura,
            ),
            patch.object(
                rec, "reemitir_chamado_do_dia", new=parar_c2,
            ),
        ):
            try:
                rec.reatar_pergunta_orfa(p, colab)
            except OutroRamo:
                pass

        linha["veto_no_reatar"] = bool(atual["consultas"])

        # A data pode ter chegado pelo contexto da disputa,
        # exatamente pela consulta observada do leitor real.
        if linha["dia"] is None and len(atual["consultas"]) == 1:
            linha["dia"] = next(iter(atual["consultas"]))
            linha["dia_fonte"] = "contexto_do_veto"

        if linha["c1"] is None:
            atual["fonte"] = "c1_isolado"
            dia = (
                date.fromisoformat(linha["dia"])
                if linha["dia"] else None
            )
            linha["c1"] = simular_c1(p, colab=colab, dia=dia)

        return bool(atual["consultas"])

    def medir_chamado(ch, linha):
        # app/chamados/juizes.py:90
        dia = juizes.dia_do_fato(ch)
        linha["dia"] = dia.isoformat() if dia else None

        # Registra os chamados escolhidos por outros leitores,
        # inclusive os candidatos de um desempate.
        for fonte, consulta in extras_chamado.get(ch.pk, ()):
            atual["leitores"].add(fonte)
            atual["consultas"].add(consulta)

        # app/chamados/reconciliador.py:307-312
        linha["resposta"] = rec._premissa_viva(ch)

        # Caminho do reconciliar_fantasmas.
        # app/ponto/management/commands/reconciliar_fantasmas.py:165,227-239
        if ch.modulo_origem in premissa.MODULOS_FANTASMAS:
            estruturado = juizes.dia_do_fato(ch, estruturado=True)
            if estruturado is not None:
                atual["fonte"] = "reconciliar_fantasmas"
                linha["fantasmas_janela_aberta"] = (
                    rec._tem_turno_aberto(
                        ch.colaborador, dia=estruturado,
                    )
                )

        linha["c1"] = None
        return bool(atual["consultas"])

    def medir_alerta(tm):
        # Intercepta a retratacao apos o leitor real decidir.
        # app/chamados/reconciliador.py:673
        # app/ponto/management/commands/processar_alertas_turno.py:153
        def sem_retratar(ch, *args, **kwargs):
            return True

        with patch.object(rec, "retratar", new=sem_retratar):
            processar_alertas_turno.Command()._resolver_chamado_do_turno(tm)

        # Chamado encontrado sera medido no laco de chamados.
        # Esta linha adicional so sai em caso de falha.
        return False

    def medir_a4(ch, linha):
        # Universo anterior ao veto real do A4.
        # app/chamados/management/commands/auditar_invariantes_chamados.py:1361-1455
        dia = juizes.dia_do_fato(ch)
        linha["dia"] = dia.isoformat() if dia else None

        if dia is None or not janela_bruta(ch.colaborador_id, dia):
            return False

        if not FuroDiario.objects.filter(
            colaborador_id=ch.colaborador_id,
            data=dia,
            marcos_furados__gt=0,
        ).exists():
            return False

        linha["resposta"] = rec._premissa_viva(ch)
        if linha["resposta"] is not True:
            if rec.turno_do_chamado_aberto(ch) is None:
                rec._tem_turno_aberto(ch.colaborador, dia=dia)

        # O A4 alimenta as origens dos dias.
        # Uma linha a4 adicional identifica falha de leitura.
        return False

    with (
        schema_context("juliani"),
        transaction.atomic(),
    ):
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cur.execute(
                "SELECT current_database(), "
                "current_schema(), current_user"
            )
            if cur.fetchone() != ("sombra", "juliani", "leitor"):
                raise RuntimeError()

            cur.execute("SHOW transaction_read_only")
            if cur.fetchone() != ("on",):
                raise RuntimeError()

            cur.execute("SHOW transaction_isolation")
            if cur.fetchone() != ("repeatable read",):
                raise RuntimeError()

        # Universo INDEPENDENTE da resposta do veto.
        # app/chamados/reconciliador.py:97-104
        pares = list(
            TurnoMaterializado.objects.filter(
                entrada__isnull=False,
                saida__isnull=True,
            ).order_by(
                "colaborador_id", "data_turno",
            ).values_list(
                "colaborador_id", "data_turno",
            ).distinct()
        )

        for cid, dia in pares:
            bruto[cid].add(dia)

        colabs = {
            c.pk: c for c in Colaborador.objects.filter(
                pk__in=bruto,
            ).select_related("empresa")
        }
        cids = sorted(colabs)

        with (
            patch.object(timezone, "now", return_value=AGORA),
            patch.object(
                logging.Logger, "handle", new=observar_log,
            ),
            patch.object(
                rec, "turnos_abertos_de", new=observar_veto,
            ),
        ):
            # Alertas. Reproduz somente a selecao da leitura.
            # app/colaboradores/queries.py:32
            # app/core/constants.py:13
            # app/ponto/management/commands/processar_alertas_turno.py:49-88
            em_uso = set(
                colaboradores_em_uso().values_list(
                    "pk", flat=True,
                )
            )
            desde = (AGORA - timedelta(hours=36)).date()

            alertas = TurnoMaterializado.objects.filter(
                colaborador_id__in=em_uso.interse

[truncado em 20000 de 30243 caracteres]

## 19/12 14:09 · sessao 89f06ba45b66 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 7 | proximo: corrigir leitores financeiros e lacunas da ata escalar | onde: app/ponto/calculador/regras.py:887, app/ponto/services/cartorio.py:1490, app/ponto/services/lastro.py:120

## Bloqueios

### B1 — BLOQUEIA: o oráculo indeniza intervalo que o motor conservou em zero

O próprio RED comercial da f18 fornece o contraexemplo, com dois períodos de 330 e 230 minutos. Ele cobra trabalhad​o, pontualidade, HE e referência financeira, mas deixa de cobrar a intra dos leitores. `app/ponto/tests/test_intervalo_regressoes_f17.py:134-176,198-209`.

| Grandeza | Motor | Oráculo | Releitura |
|---|---:|---:|---:|
| Trabalhado | 560 | 560 | 560 |
| Referência financeira | 540 | 540 | 540 |
| Intra indenizada | 0 | **60** | 0 |
| HE | 20 | 20 | 20 |

O motor aplica o gatilho de 360 minutos por período. Nenhum dos dois períodos o ultrapassa. O oráculo aplica o gatilho sobre o agregado de 560 minutos e indeniza 60. A releitura calcula o déficit por período. `app/ponto/juiz_batida.py:886-915`, `app/ponto/calculador/regras.py:868-898`, `app/ponto/calculador/periodo.py:331,781-797`.

A divergência chega à lavratura de `DiaPago`, versão `oraculo`, pela porta real do fechamento. `app/ponto/services/fechamento.py:1510-1545`, `app/ponto/services/dia_pago.py:354-362`.

### B2 — BLOQUEIA: o limite financeiro continua divergindo em dia com duas pausas

O previsto desconta todas as pausas. O intervalo declarado para recomposição do limite continua devolvendo apenas a primeira. O comercial mantém ainda sua própria construção do limite mensal. `app/escala/utils.py:2399-2403,2482-2496`, `app/ponto/motor_calculo_v2.py:3852-3880`.

Contraexemplo com o cadastro de duas pausas de 85 minutos já reproduzido em teste ORM. Considere duas pausas reconhecidas de 20 minutos cada, com presença das 07h às 19h. O juiz determinado entrega déficit de 130 minutos. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:44-65`, `app/ponto/juiz_batida.py:372-379,410-425`.

- Previsto = 720 − 170 = 550.
- Trabalhado = 720 − 40 = 680.
- Limite correto pela regra de recomposição = 550 + 130 = 680.
- Limite do oráculo = 550 + min(130, 85) = 635.
- HE afirmada pelo oráculo = **45 minutos**.
- Limite mensal comercial = 720 − 85 + 85 = 720, resultando em HE zero.

`app/ponto/calculador/regras.py:893-898`, `app/ponto/motor_calculo_v2.py:2130-2133,3866-3884`.

A geometria específica registrada em produção permanece [nao verificado]. A divergência aritmética está demonstrada pelo código.

### B3 — BLOQUEIA: leitores da ata ignoram as duas faltas escalares

O cartório publica `marcos_intervalo_faltantes`. A autoridade de leitura `marcos_apagados` continua enumerando apenas lâmpadas nominais e `batida_sem_par`. `app/ponto/services/cartorio.py:1702-1712`, `app/ponto/services/lastro.py:120-147`.

Contraexemplo real de montagem existente na cópia, cadastro 07h–16h, duração 60, E07h/S16h. O cartório produz duas perguntas e `FURO_PARCIAL`, mas os leitores seguintes perdem ambas as faltas. `app/ponto/tests/test_intervalo_regressoes_f17.py:218-243`.

| Leitor | Consequência |
|---|---|
| Contagem de marcos | 2 previstos, 0 furados. `app/relatorios/furos.py:46-59` |
| Preenchimento do espelho | Dia contado como completo. `app/inteligencia/calculadores.py:59-75` |
| Colaboradores sem furo | Dia omitido. `app/folha/services/sem_furo.py:15-32` |
| Prévia da folha | Nenhuma linha para as duas faltas. `app/folha/previa.py:85-95` |
| Reemissão de cobrança C2 | Contexto sem os marcos escalares. `app/chamados/reconciliador.py:895-899` |

Existe também uma lacuna na resposta positiva. Depois de E07/S12/E13/S16, `marcos_acesos` retorna `None` para a cobrança escalar e `fato_do_marco_no_espelho` continua sem horário nominal para provar a concordância. Uma pergunta respondida, ainda sem validação humana, pode continuar viva mesmo com as marcas posteriormente registradas. `app/ponto/services/lastro.py:200-205`, `app/chamados/juizes.py:1062-1075,1545-1546,1624-1634`.

### B4 — BLOQUEIA: estoque de atas completas pode nunca receber o julgamento escalar

A impressão da célula é calculada antes da nova consulta ao juiz. Uma impressão considerada atual provoca `continue` antes da publicação escalar. A segunda guarda compara somente `batida_sem_par`. `app/ponto/services/cartorio.py:1639-1667,1690-1712,1775-1777`.

Contraexemplo. Dia 07h–16h, intervalo por duração de 60 minutos, duas pontas lavradas na base e impressão atual. Depois do pouso, sem batida nova e dentro do horizonte de emissão, o julgamento ordinário conserva a ata anterior sem as duas faltas. O cron chama `processar_cartorio --apply` sem `--forcar`. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:29,70`.

Os testes novos usam rejulgamento forçado. A passagem normal sobre esse estoque permanece [nao verificado]. `app/ponto/tests/test_intervalo_regressoes_f17.py:56-63`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:148`.

### B5 — BLOQUEIA: a proteção da ata escalar de competência entregue tem um ramo descoberto

O ramo principal protege `batida_sem_par` e `marcos_intervalo_faltantes`. O ramo sem nenhuma batida apurável na vida protege exclusivamente `batida_sem_par`. `app/ponto/services/cartorio.py:1426-1434,1490,1659-1664`.

Contraexemplo de código. Colaborador com uma única jornada registrada, E07/S16, ata com as duas faltas escalares, competência posteriormente entregue. Remoção das duas batidas pela regularização externa confirmada. A remoção final permite alcançar o ramo sem adesão e relavrar a célula com `_ata_nb`, perdendo a proteção específica da ata escalar. `app/chamados/services/regularizacao_ext.py:106-145`, `app/ponto/registro_batida.py:434-449`, `app/ponto/services/cartorio.py:1490-1526,1550-1556`.

A ocorrência desse cenário em competência efetivamente exportada permanece [nao verificado].

## Fila

1. **FILA — F7c conserva T360 no motor e a releitura pode devolver T300.** Na geometria E21/S22:31/E23:31/S03, o motor conserva desconto zero. A releitura sem cauda recupera os segmentos históricos e subtrai novamente os 60 minutos da pausa. O teste fortalecido da f18 cobra exclusivamente o resultado do motor nesse caso. `app/ponto/tests/test_intervalo_regressoes_f17.py:119-132`, `app/ponto/calculador/periodo.py:772-795`.

2. **FILA — Plantão.** Presença 1410, previsto 1440, atraso devido de 30 minutos. A f18 retirou essa cobrança do RED F17. O B-I27f continua cobrando os 30 minutos na releitura. É a pendência explicitamente deixada fora da volta pelo construtor. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-117`, `app/ponto/tests/test_o280_bateria_da_lei.py:4327-4344`.

3. **FILA — Comercial que cruza meia-noite.** O RED f19 conserva T610/HE130, com limite histórico 480. A conta diária do oráculo usa P660 e produz HE zero quando não há outra contribuição. A divergência precede a extração O73. `app/ponto/tests/test_ramo2b_motor_reds.py:82-113`, `app/ponto/motor_calculo_v2.py:3852-3880`, `app/ponto/calculador/regras.py:893-898`.

4. **FILA — Dobra comercial com crédito noturno em jornada aberta.** A recomposição publica os minutos noturnos do crédito, mas o comercial recalcula a dobra sobre os portadores, e `_aplicar_he_noturna` retorna imediatamente para o portador sem saída. Na geometria do RED F15, 90 minutos noturnos creditados podem ficar com split de HE100 noturna zero quando transportados para a família comercial. A produção dessa geometria específica pelo pareador permanece [nao verificado]. `app/ponto/motor_calculo_v2.py:1148-1151,2063-2070,3144-3150,3823-3829`, `app/ponto/tests/test_intervalo_regressoes_f15.py:21-42`.

5. **FILA — Falta selo específico para O73 com exatamente um marco de pausa.** A condição `hii and hfi` está preservada. Com somente `hii`, a correção de pontas internas entra. Os testes O73 e relâmpago examinados não prendem essa combinação específica. `app/ponto/motor_calculo_v2.py:1170-1183`, `app/ponto/tests/test_o73_volta_do_intervalo.py:93-122`, `app/ponto/tests/test_par_relampago_nao_se_julga.py:61-119`.

6. **FILA — Esmeril ainda condicionado ao vínculo do último dia.** Três dias anteriormente cobertos, seguidos de término de vigência antes de `fim`, podem ficar sem A1/A6. O portão anterior à apuração por fatia continua exigindo vínculo em `fim`. A regressão específica da f19 por troca de vínculo na borda permanece [nao verificado]. `app/ponto/services/esmeril_espelho.py:190-214`.

7. **FILA — Adiamento do cartório amplia a janela de ata velha.** O mecanismo de adiamento já existia para situações especiais de lavra. A publicação escalar introduz uma nova passagem obrigatória pela trava da empresa. O efeito transitório está demonstrado. Um dano financeiro irreversível produzido nesse intervalo permanece [nao verificado]. `app/ponto/services/cartorio.py:1055-1087,1704,2463-2488,2549-2554`.

## Conferência das dez perguntas

### 1. Escritores e leitores da decisão

| Componente | Sítio |
|---|---|
| Juiz que produz decisão determinada ou conservada | `app/ponto/juiz_batida.py:225-230,393-429,1235-1278` |
| Juiz que produz `base_financeira_main` | `app/ponto/juiz_batida.py:847-883,1251-1253,1270-1273` |
| Motor que carrega a decisão no período | `app/ponto/motor_calculo_v2.py:2267-2311,3135` |
| Motor que lê teto, desconto, limite e noturno | `app/ponto/motor_calculo_v2.py:1134-1163,1354,2130,2195,3874` |
| Oráculo | `app/ponto/calculador/alimentacao.py:620-644,685-718`, `app/ponto/calculador/regras.py:868-898` |
| Releitura | `app/ponto/calculador/periodo.py:627-641,772-810,882-885` |

A referência financeira conservada foi efetivamente transportada na f18. O caso P300/T360/base360/HE0 possui cobrança dos três leitores. O multipar 12x36 P660/T650/base720/teto70/atraso30 também possui essa cobrança. `app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:209-235`, `app/ponto/tests/test_intervalo_regressoes_f17.py:185-196`.

A equivalência universal falha nos contraexemplos B1, B2 e nas pendências F7c e comercial noturno.

### 2. O73 contra a base

A extração preserva a condição do motor, incluindo o caso de exatamente um marco de pausa. A aplicação exige dois ou mais períodos, as duas bordas externas e ausência do par completo de marcos de pausa. `app/ponto/motor_calculo_v2.py:1170-1183,3291-3308`, x_2.

O efeito próprio da extração no motor é neutro. O calculador passa a retirar atraso de entradas internas e antecipada de saídas internas quando os marcos comuns satisfazem a condição. `app/ponto/calculador/regras.py:269-298`.

Exemplo da f19. Saída interna às 13:01:28, última saída depois das 22h, antecipada anterior limitada a 518,68 minutos. Com O73, antecipada zero. `app/ponto/tests/test_par_relampago_nao_se_julga.py:71-94`.

Quantidade de dias efetivamente modificados em produção [nao verificado].

### 3. Decisão conservada em `do_dia`

Os acessos ao déficit, ao abatimento noturno e à base integral noturna estão protegidos pela condição `determinada`. A referência histórica é deliberadamente lida também na classe conservada. `app/ponto/calculador/regras.py:868-894,964,980`.

Na conservada, a régua noturna continua vindo do CCT anteriormente utilizado pelo oráculo e pela releitura. Contudo, o déficit reservado continua sendo recalculado, dando origem ao B1. `app/ponto/calculador/alimentacao.py:503-505,689-690`, `app/ponto/calculador/periodo.py:804-809`, `app/ponto/calculador/regras.py:887-891`.

### 4. Tupla de seis elementos

As duas chamadas identificadas de produção passam pela projeção de sete elementos. A reconstrução da primeira tupla preserva o sétimo elemento em ambas as portas. `app/ponto/calculador/alimentacao.py:351-352,685-688`, `app/ponto/calculador/periodo.py:475-477`, `app/ponto/calculador/regras.py:988`.

Ainda existe `decisao_intervalo=None` legítimo na produção do turno partido, por ausência de escrita nesse ramo. `app/ponto/motor_calculo_v2.py:263,3395-3396,3492-3498`.

Outro chamador de produção que entregue seis elementos diretamente [nao verificado].

### 5. Recortes do esmeril

A cura da f19 separa corretamente a carga ampliada das contagens interiores.

- A2/A8, A4/A5/A7/A9 e medida de órfãs continuam usando `cels` interior. `app/ponto/services/esmeril_espelho.py:122-181`.
- Turnos continuam solicitados no miolo, pelo juiz que trabalha com a geometria necessária. `app/ponto/services/esmeril_espelho.py:129-131`, `app/ponto/turnos.py:1864-1880`.
- Batidas do motor conservam a margem de um dia e ausências continuam solicitadas no intervalo interior. `app/ponto/services/esmeril_espelho.py:193-214`.
- A ordem dos vínculos é a mesma por `data_inicio`. O esmeril carrega candidatos e geradoras do pad previamente, enquanto fechamento e espelho recuperam os donos da borda por `carregar_bordas_da_geometria=True`. `app/ponto/services/esmeril_espelho.py:201-214`, `app/ponto/services/fechamento.py:266-276,894,991-993`, `app/ponto/services/espelho.py:1113-1116,1224-1226`.

A alimentação ampliada corrige a perda da última madrugada demonstrada pelos REDs A6. A troca integrada de vínculo exatamente na borda permanece [nao verificado].

Os consumidores atingidos são o retrato individual, a lavra da frota, Cadastro x Realidade e a classificação da fila de validação. `app/api/views_mensageria.py:1810,1825`, `app/ponto/services/esmeril_espelho.py:253-292,386-435`, `app/escala/services/cadastro_realidade.py:1127-1156`, `app/chamados/services/validacao.py:1364-1378`.

### 6. Ata adiada e ordem das travas

O adiamento é anterior à obra. A utilização dele para a falta escalar nasce com a nova consulta em `cartorio.py:1704`. `app/ponto/services/cartorio.py:2470-2488,2549-2554`, x_2.

Além da rejeição offline mencionada pelo construtor, a regularização externa confirmada fornece um caminho que remove batidas efetivas sob a trava do colaborador. `app/chamados/services/regularizacao_ext.py:106-145`, `app/ponto/registro_batida.py:434-442`, `app/ponto/signals.py:97-114,175-176`.

Até o callback relavrar, a ata anterior pode absolver o destino. A migração lê o veredito e `pergunta_viva` dentro da sua transação de conferência. O teste f19 passa a garantir a ordem das travas e a precondição acusatória. `app/chamados/juizes.py:1513-1572`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:477-501`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:50-55,144-164`.

O callback do cartório é registrado antes do recálculo mensal por evento, que também é agendado para depois do commit. Conclusão efetiva dos callbacks em produção [nao verificado]. `app/ponto/services/cartorio.py:2470-2477`, `app/ponto/services/fechamento.py:2292-2296`.

### 7. Asserções antigas, REDs e mutantes

**F18.** A retirada da cobrança de atraso30 do plantão é um afrouxamento identificável. F7c recebeu geometria mais específica e cobrança do par externo, do gozo e da classe reservada. A montagem temporal passou a exigir ausência inicial das perguntas. Os hunks O280 apresentados alteram a fundamentação textual das contas, preservando as asserções numéricas. `app/ponto/tests/test_intervalo_regressoes_f17.py:108-132,248-271`, `app/ponto/tests/test_o280_bateria_da_lei.py:5217-5222,5258,5286`, x_6.

**F19.** As montagens comercial e de migração preservam as antigas cobranças finais, acrescentando identidade, alimentação e precondições. `app/ponto/tests/test_ramo2b_motor_reds.py:82-113`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:144-164`.

O novo relâmpago testa corretamente a fronteira temporal. Com 361 segundos, teto aritmético de aproximadamente 512,66 minutos permite cobrar os 20 minutos de antecipada externa. Com 360 segundos, a guarda zera a pontualidade. A geometria original acima do teto fica como controle O73. `app/ponto/tests/test_par_relampago_nao_se_julga.py:85-119`, `app/ponto/motor_calculo_v2.py:1284-1295,1354-1378`.

| Mutante | Avaliação do motivo esperado |
|---|---|
| M1 | Perda da testemunha da fatia. `app/ponto/tests/test_esmeril_espelho.py:143-152` |
| M2 | Contagem indevida de duas órfãs do pad. `app/ponto/tests/test_esmeril_espelho.py:231-244` |
| M3 | Omissão detectada direta e transitivamente. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:268-285` |
| M4 | Ata escalar indisponível antes da migração. `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:150-158` |
| M5 | 361 segundos indevidamente absolvidos. `app/ponto/tests/test_par_relampago_nao_se_julga.py:104-110` |
| M6 | Perda da guarda temporal. `app/ponto/tests/test_par_relampago_nao_se_julga.py:61-69,96-102,112-119` |
| M7 | Retorno da cobrança interna O73. `app/ponto/tests/test_par_relampago_nao_se_julga.py:85-94` |
| M8 | Falha da montagem sem identidade. `app/ponto/tests/test_ramo2b_motor_reds.py:91-108`, `app/ponto/juiz_batida.py:864-880` |

O x_5 fornecido registra controle verde, RED vermelho e morte dos oito mutantes. As pilhas e as asserções exatas que falharam permanecem [nao verificado]. M8 demonstra uma falha de montagem, enquanto a produção fornece vínculos ORM. A geometria invertida do relâmpago é uma entrada defensiva sintética. `app/ponto/tests/test_par_relampago_nao_se_julga.py:47-51,112-119`.

O x_9 não está presente no trecho fornecido. Certificação dos mutantes da f18 [nao verificado].

### 8. Censo S3

A classificação do esmeril como vigia fora da lavratura monetária segue fundamentada. Ele usa HE e pontualidade como magnitude das anomalias. A leitura financeira de escala certa consulta somente A2/A8 e retorna antes da chamada ao motor. `app/ponto/services/esmeril_espelho.py:132-136,219-241`, `app/escala/services/escala_certa.py:42`.

O censo agora reconhece `apurar_por_fatia` e seus apelidos. `app/ponto/tests/test_s3_leitor_nao_chama_motor.py:147-184,268-276`.

### 9. Quatro invariantes

- **Juiz único.** A decisão financeira das famílias contínuas passa por `periodos_do_dia`. A derivação paralela do turno partido permanece, assim como a revaloração conservada dos leitores. `app/ponto/motor_calculo_v2.py:2267-2311,3492-3498`, `app/ponto/calculador/regras.py:887-898`.
- **Sem default fora do juiz ou data civil.** A degradação histórica por data civil continua presente. O contexto novo distingue `_dia_intervalo` de `dia_pago`, mas a conservação pode valorizar o dia pago mesmo quando falta dia julgado. `app/ponto/motor_calculo_v2.py:2898,2986-3000`, `app/ponto/juiz_batida.py:847-857,1003-1006,1270-1273`.
- **Indenização pela flag.** Na duração B1 e na pausa fixa B1 determinada, o desconto com déficit zero corresponde ao aval posterior de marca sem trilha. Nas classes conservadas a referência histórica calcula déficit independentemente da flag. A indenização por gozo batido insuficiente tem regra própria no complemento L-031. `app/ponto/juiz_batida.py:258-273,315-338,352-390,886-915`, `app/docs/LEIS.md:79-82`.
- **DIFF e opus final.** Continuam obrigatórios pelo aval de 10/12. A guarda financeira examinada protege empresas exportadas na competência cadastrada, atualmente 09/2026. A lacuna da ata entregue está em B5. Movimento efetivo de competência exportada, DIFF integral e opus final [nao verificado]. `app/docs/PROMPTS.md:3700`, `app/ponto/services/fechamento.py:39-55,1932-1944`.

### 10. Órfãos e derivações paralelas remanescentes

Os principais remanescentes comprovados estão em `marcos_apagados`, no cálculo agregado da intra do oráculo, no limite comercial por marcos, na releitura das classes conservadas e no ramo histórico do turno partido. `app/ponto/services/lastro.py:120-147`, `app/ponto/calculador/regras.py:887-898`, `app/ponto/motor_calculo_v2.py:3866-3880,3492-3498`, `app/ponto/calculador/periodo.py:772-797`.

O placar f19 resolve os vermelhos selecionados, mas os cinco bloqueios acima impedem o aval da obra inteira.

**Parecer entregue somente por leitura.** Execução de testes, consulta ao banco, acesso a logs e certificação independente do resultado fornecido [nao verificado]. [nao verificado]

## 19/12 14:07 · sessao 01dc753f6833 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar pista e conferir mutante | onde: app/ponto/tests/test_abono_a4_portas.py:423

- D1 aplicada, com as asserções preservadas (`app/ponto/tests/test_abono_a4_portas.py:423-433`).
- D2 conferida. A outra leitura já limpa a foto em `_atividade` (`app/ponto/tests/test_abono_a4_portas.py:502,575`).
- D3 aplicada nos três `setUp`. As contagens permanecem intactas. Resultado dinâmico [nao verificado]. [nao verificado]

**Prova:** os quatro arquivos passaram pelo `py_compile` em memória, com a escrita de bytecode desabilitada. `git diff --check` passou. Suíte e mutantes [nao verificado]. [nao verificado]

**Mutante:** remover a chamada da linha 423 restaura a leitura da foto antiga nos quatro testes de `_corrida` (`app/ponto/tests/test_abono_a4_portas.py:454-465`). RED esperado conforme o brief, pendente de certificação.

**Diff** — quatro arquivos, oito inserções.

```diff
--- a/app/ponto/tests/test_abono_a4_portas.py
+++ b/app/ponto/tests/test_abono_a4_portas.py
@@ -421,2 +421,4 @@
                     while freezegun_api.real_monotonic() < limite:
+                        # A transacao conserva a foto de pg_stat_activity ate o fim.
+                        cursor.execute('SELECT pg_stat_clear_snapshot()')
                         cursor.execute(
--- a/app/chamados/tests/test_atomicidade_portas_c3.py
+++ b/app/chamados/tests/test_atomicidade_portas_c3.py
@@ -20,1 +20,2 @@
 from ponto.services.justificativa import pendentes_do_vinculo
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -25,1 +26,2 @@
     def setUp(self):
+        semear_tipos_ausencia()
--- a/app/ferias/tests/test_atomicidade_da_porta.py
+++ b/app/ferias/tests/test_atomicidade_da_porta.py
@@ -18,1 +18,2 @@
 from ferias.test_hj090_um_juiz import D, HOJE, _ag, _periodo, _tem_for_update
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -22,1 +23,2 @@
     def setUp(self):
+        semear_tipos_ausencia()
--- a/app/ferias/tests/test_atomicidade_porta.py
+++ b/app/ferias/tests/test_atomicidade_porta.py
@@ -13,1 +13,2 @@
 from ferias.test_hj090_um_juiz import D, HOJE, _periodo
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -21,1 +22,2 @@
         from django.contrib.auth.models import User
+        semear_tipos_ausencia()
```

## 19/12 14:02 · sessao b7342cee403f · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | bloqueia 0 | fila 4 | proximo: registrar a baixa da catraca e verificar o alcance sobre exportadas | onde: app/core/tests/test_medida_turno_do_par.py:287

A última volta, x_7, elimina consultas redundantes e conserva a regra introduzida pela prop1 nas entradas regulares de cadastro. O controle de 114 testes passou. A volta geral registra seis falhas, todas relacionadas à catraca da medida do turno. [x_4_placar.txt:1; x_5_volta.txt:1; app/ponto/propositor.py:351-382]

## 1. Escritores, leitores e efeitos

| Dado | Escritor ou autoridade | Leitor |
|---|---|---|
| Identidade, colaborador, instante e tipo da batida | `registro_batida.registrar_batida`, app/ponto/registro_batida.py:223 | app/ponto/turnos.py:3163-3193 |
| `retratada_em`, `aprovada` | app/ponto/registro_batida.py:351-374,398 | app/ponto/turnos.py:3017 |
| Papel de intervalo e geometria | app/ponto/services/veredito_celula.py:448,490; app/ponto/turnos.py:1333-1407 | app/ponto/turnos.py:1497-1508 |
| Dia atribuído à PK | app/ponto/turnos.py:3109-3118 | app/ponto/propositor.py:353,371 |
| Vínculo, vigência, tipo de escala | app/colaboradores/services/vinculo.py:304-328 | app/escala/alimentacao.py:150-161,281-298 |
| Célula, geradora, DNA | app/ponto/portas/celula.py:346-355,1468-1471 | app/ponto/turnos.py:3207-3230 |
| Ata | app/ponto/services/cartorio.py:2192; app/ponto/portas/celula.py:1725 | app/ponto/juiz_batida.py:241-284 |
| Marcos do template | app/escala/services/cadastro_tipo.py:312; app/escala/models.py:335-353 | app/ponto/propositor.py:358-364 |
| Turno materializado | app/ponto/nucleo.py:49-63 | app/chamados/reconciliador.py:96-114 |

### Mudanças de resposta contra a main

| Caso | Main → cópia | Fundamento |
|---|---|---|
| Plantão anterior termina às 02h e D tem seu par 09h–13h | False → True | A saída anterior deixa o conjunto de D. app/ponto/tests/test_propositor_dia_do_juiz.py:141-150 |
| D possui entrada 09h e falta a saída | False → False | O controle conserva o furo. app/ponto/tests/test_propositor_dia_do_juiz.py:152-158 |
| Entrada viva e saída retratada | True → False | A saída deixa o universo apurável. app/ponto/tests/test_propositor_dia_do_juiz.py:167-179 |
| Jornada 13h–23h, saída às 00h10 de D+1 reclamada por D | False → True | A saída passa a valer 24h10 no eixo de D. app/ponto/tests/test_propositor_dia_do_juiz.py:191-196 |
| D+1 possui seu par completo, além da saída pertencente a D | False → True | A saída da véspera pertence a D. app/ponto/tests/test_propositor_dia_do_juiz.py:198-205 |

Também existe True → False pela transferência legítima de uma marca viva. Se o dia civil tinha duas marcas suficientes para os slots e uma pertence à jornada anterior, sobra um furo no dia julgado. [app/ponto/propositor.py:313-338,370-382; app/ponto/turnos.py:3109-3118]

### Caminho até o efeito final

O veto é coletivo. `turnos_abertos_de` devolve vazio quando **todos** os turnos consultados têm dia posicionalmente completo. Se um único julgamento retorna False, devolve a lista original inteira. Contraexemplo: dois turnos abertos na janela, um completo e outro incompleto, conservam ambos na resposta. [app/chamados/reconciliador.py:96-116]

- **Premissa do chamado.** O recorte por entrada declarada ou dia passa por `turno_do_chamado_aberto`. False → True pode matar a premissa de `turno_aberto`, `turno_aberto_24h`, `entrada_bloqueada_turno_aberto` e `disputa_supervisao/orfao_14h`. O inverso pode conservar a cobrança. A escrita efetiva passa por `_retratar`, retenção e transição do chamado. [app/chamados/reconciliador.py:142-155,263-305,1794-1809; app/chamados/catalogo/premissa.py:47-50,116-135]
- **Pergunta órfã.** `lavrar_sem_turno_aberto` pode carimbar uma pergunta sem resposta quando desaparece o turno aberto e o C6 também a considera morta. A lavra bem-sucedida evita a tentativa subsequente de reemissão do chamado pelo c2. [app/chamados/reconciliador.py:365-419,1976-1979]
- **Emissão de disputa.** O veto interfere no desempate do destino. Sem entradas abertas, o desempate devolve os candidatos originais. Havendo mais de um, a pergunta pode nascer órfã. [app/chamados/services/disputa_emissao.py:140-167,240-251,454-498]
- **Alertas de turno.** A resposta controla o fechamento do chamado quando existe outro turno materializado no mesmo dia. A emissão do alerta sobre turno aberto segue o ramo próprio do comando. [app/ponto/management/commands/processar_alertas_turno.py:81-143,203-219]

A retratação alcançada por esse caminho grava o chamado, suas perguntas e justificativas pendentes. A porta que retrata uma **Batida** é outra, em `registro_batida.retratar_batida`. Mudança direta da decisão de retratar uma marca por este coletor [nao verificado]. [app/chamados/reconciliador.py:648-671; app/ponto/registro_batida.py:392-400]

## 2. Dia, instante, fuso e marcos

O juiz projeta inicialmente o dia civil local de todas as marcas apuráveis e sobrepõe o dia do turno reclamante. O coletor usa essa resposta por PK e converte o instante para minutos relativos à meia-noite local do dia julgado. Ambos usam o fuso local do Django, configurado como `America/Sao_Paulo`. [app/ponto/turnos.py:52-55,3109-3118,3192; app/ponto/propositor.py:367-377; app/config/settings/base.py:94]

Para marcos diurnos estritamente crescentes, o eixo funciona. No exemplo de x_1, 23h corresponde a 1.380 minutos e 00h10 do dia seguinte a 1.450, diferença de 70 minutos dentro da tolerância de 240. [app/ponto/propositor.py:78,87-91,152]

**FILA 1 — Marcos do template vivo e limitação do intervalo.**

O coletor continua lendo `ec.tipo_escala.marcos_do_dia(dia)`. A autoridade dos marcos congelados é `ec.marcos_do_dia(dia)`, que consulta o DNA da célula. [app/ponto/propositor.py:358; app/escala/models.py:1245-1280]

Contraexemplo: célula histórica com jornada 09h–18h e pausa fixa 12h–13h, seguida de edição do template para 09h–13h. Duas marcas às 09h e 13h podem satisfazer integralmente os slots do coletor, embora os marcos congelados exijam quatro marcas. A produção possui a porta que edita templates e preserva células barradas pela regeneração. [app/escala/services/cadastro_tipo.py:312-355; app/ponto/portas/celula.py:336-355]

Outro limite permanece nos marcos 18h, 23h, 00h, 02h. O coletor constrói quatro horas civis e o juiz posicional recusa a sequência decrescente. A regra canônica de `marcos_turno` encadeia esses marcos no instante correto. [app/ponto/propositor.py:288-292,360-364; app/escala/servico_jornada.py:74-93]

São diferenças preexistentes, preservadas deliberadamente pelo D5 da última volta. Efeito concreto adicional em produção [nao verificado].

## 3. Janela e universo

Para julgar D, o coletor solicita D−1 até D+1. O pad do carregador amplia isso para D−3 até D+2. [app/ponto/propositor.py:350-352; app/ponto/turnos.py:1848-1860]

O julgamento usa o histórico apurável inteiro. Depois inclui no mapa todas as PKs dos turnos apresentados, inclusive as que ultrapassam o pad civil. O coletor percorre a mesma lista histórica, selecionando pelo valor atribuído à PK. Portanto, uma marca reclamada por D que esteja além do dia civil seguinte chega ao coletor. [app/ponto/turnos.py:3163-3168,3192-3195,3233-3242; app/ponto/propositor.py:370-378]

Há inclusive teste preexistente do par de 24h10 que começa às 23h55 e termina dois dias civis depois às 00h05. [app/ponto/tests/test_dia_das_batidas_estavel_na_janela.py:62-65] [nao verificado]

As exclusões da main identificáveis são:

- Marcas retratadas, pela autoridade do universo apurável. [app/ponto/turnos.py:2992-3024]
- Marcas cujo dia reclamante é outro, pela autoridade do dia da batida. [app/ponto/turnos.py:3109-3118]

Marca viva sem turno reclamante conserva o dia civil e continua participando da régua, inclusive pendente de DP. Os controles de marca interna e sobra viva prendem esses dois casos. [app/ponto/tests/test_propositor_dia_do_juiz.py:181-189,207-216]

Desaparecimento adicional de marca que a lei mandaria conservar [nao verificado].

## 4. RED e mutantes

**FILA 2 — Fidelidade das fixtures e alcance das provas.**

O RED usa ORM real e a porta real de leitura. Entretanto, a preparação usa `bulk_create` de batidas, criação direta de vínculos e escrita manual de células. [app/ponto/tests/test_propositor_dia_do_juiz.py:47-74]

Há três diferenças concretas perante os produtores:

- O DNA sintético é v1 e contém somente os marcos. O produtor atual grava DNA v2, incluindo lâmpadas e identificação do vínculo. [app/ponto/tests/test_propositor_dia_do_juiz.py:63-66; app/ponto/management/commands/gerar_celulas.py:16,73-114]
- A saída retratada do RED mantém `aprovada=True` por default. A porta real grava conjuntamente `aprovada=False` e `retratada_em`. O filtro testado continua correto. [app/ponto/tests/test_propositor_dia_do_juiz.py:170; app/ponto/models.py:68-72; app/ponto/registro_batida.py:398]
- O vínculo sobreposto do teste M3 representa um estado histórico admitido pelo leitor. A porta atual fecha vigências anteriores sobrepostas ao salvar a nova. [app/ponto/tests/test_propositor_dia_do_juiz.py:117-124; app/colaboradores/services/vinculo.py:272-307]

### Placar de mutações

| Mutante | Mordida conferida por leitura |
|---|---|
| M1 | Reintroduz consulta de batidas. Falha a contagem por tabela. app/ponto/tests/test_propositor_dia_do_juiz.py:87-92,175-176 |
| M2 | Reintroduz leitura independente de célula e eventualmente vínculo. app/escala/servico_jornada.py:46-66; app/ponto/tests/test_propositor_dia_do_juiz.py:87-92 |
| M3 | Ignora a geradora antiga e seleciona o vínculo de 18h–22h. As marcas 09h–13h ficam incompatíveis com a régua. app/ponto/tests/test_propositor_dia_do_juiz.py:117-127 |
| M4 | Usa célula de amanhã ou deixa de usar a célula correta. A geradora futura é recusada por vigência. app/escala/alimentacao.py:281-298; app/ponto/tests/test_propositor_dia_do_juiz.py:129-138 |
| M5 | A leitura crua viola o filtro SQL de retratação. app/ponto/tests/test_propositor_dia_do_juiz.py:175-179 |

O placar x_4 confirma a reprovação dos cinco mutantes. A identificação da asserção exata que falhou em cada execução permanece [nao verificado], pois o anexo fornece os nomes dos testes, sem traceback. [nao verificado]

D1, D3 e D4 também morreram, conforme x_4. A implementação exata desses três mutantes [nao verificado]. Os testes de seleção por PK, marca sem reclamante e eixo de 24h10 oferecem testemunhas comportamentais correspondentes. [app/ponto/tests/test_propositor_dia_do_juiz.py:141-150,181-216] [nao verificado]

A contagem de consultas mede SQL efetivamente executado. A cláusula `retratada_em IS NULL` prende a forma do carregamento SQL e as asserções de mapa e completude prendem seu resultado. O `assert_called_once_with` prende adicionalmente a forma da chamada pública. [app/ponto/tests/test_propositor_dia_do_juiz.py:84-92,147-150,175-179]

A morte isolada do mutante que apenas acrescenta uma segunda chamada pública, descrito em x_2, [nao verificado].

## 5. Contratos e os seis vermelhos

As duas baixas de `test_contract_no_batida_date.py` correspondem precisamente às expressões removidas em x_1:

- `timestamp__date__in=viz`.
- `_tzp.localdate(b.timestamp)`.

O cálculo restante converte o instante em posição, após receber o dia do juiz. [app/ponto/propositor.py:370-378; app/ponto/tests/test_contract_no_batida_date.py:52-89,427-433]

A catraca conta chamadas `.date()`, `localdate` e `data_local` que derivam datas. A chamada removida configurava B1. O cálculo atual por diferença de datetimes não incrementa esse detector. [app/core/medida_turno_do_par.py:197-229]

A baixa pertence à prop1, já incorporada na base da última volta. O x_7 conserva essa baixa pendente. [app/ponto/propositor.py:348-382; app/core/tests/test_medida_turno_do_par.py:287]

Registro esperado:

| Local | Alteração |
|---|---|
| app/core/tests/test_medida_turno_do_par.py:131 | `derivacoes_de_dia` 47 → 46 |
| app/core/tests/test_medida_turno_do_par.py:132 | B1 44 → 43 |
| app/core/tests/test_medida_turno_do_par.py:229 | Remover o par do propositor de `REGISTRO` |
| app/core/tests/test_medida_turno_do_par.py:287 | Remover a ocorrência B1 do propositor de `CONTAGENS_REGISTRADAS` |

As falhas dos testes MORDE são compatíveis com a mesma baixa pendente, porque eles reutilizam `_catraca`. O selo vizinho também executa `_catraca` com o registro congelado. [app/core/tests/test_medida_turno_do_par.py:480-486,625-633,768-775,899-905; app/chamados/tests/test_e3_c8c_sem_banco.py:153-165]

A remedição integral dos contadores depois dessas baixas [nao verificado]. O x_5 registra zero vermelho fora da catraca e Ruff zero. [x_5_volta.txt:1]

## 6. Custo e equivalência dos vínculos

A conta de x_2 usa como base a **prop1**, já modificada. Contra a main de x_1, a conta é diferente.

| Cadastro, com marca e marcos no dia | Main | Prop1 | Cópia |
|---|---:|---:|---:|
| Célula com geradora candidata | 2 | 5 | 3 |
| Célula sem geradora | 3 | 6 | 3 |
| Sem célula | 3 | 6 | 3 |
| Geradora em D+1 fora dos candidatos | 2 | 6 | 4 |

Conta estática a partir das leituras de `escala_vigente`, do coletor antigo indicado em x_1 e da carga histórica atual. [app/escala/servico_jornada.py:46-66; app/ponto/turnos.py:3163-3168,3207,3222-3224; app/escala/alimentacao.py:150-161]

A segunda consulta de vínculos ocorre pelo `mais`, quando uma célula nomeia uma geradora ausente dos candidatos iniciais. A exceção está preservada. [app/escala/alimentacao.py:157-161; app/ponto/tests/test_propositor_dia_do_juiz.py:129-138]

A equivalência do vínculo segue da janela histórica:

- Dia civil sem reclamante está entre a primeira e a última marca.
- Dia de turno reclamante nasce da referência civil ou sua véspera.
- Logo, existindo marca atribuída a D, a carga abrange D, sua célula e os vínculos que o cobrem. [app/ponto/turnos.py:292-325,3109-3118,3192-3224]

Célula com geradora própria, geradora fora da vigência, célula sem geradora e ausência de célula têm a mesma resposta pelas duas alimentações. O caso de geradora alheia diverge conforme já aceito no D5. [app/escala/servico_jornada.py:46-66; app/escala/alimentacao.py:130-161,281-298]

O possível empate exato em `data_inicio` mencionado pelo construtor é impedido pela unicidade declarada para `(colaborador, data_inicio)`. [app/escala/models.py:1151]

### FILA 3 — Custo fora do cenário favorável

Contraexemplo: chamado de D sem escala vigente, mas com histórico extenso de batidas. A main podia retornar após consultar célula e vínculo. A cópia inicia a leitura e julgamento histórico antes de descobrir a ausência de vínculo. [app/ponto/propositor.py:351-357; app/ponto/turnos.py:3163-3242; app/escala/servico_jornada.py:46-66]

O custo em linhas carregadas e CPU permanece relevante nos laços sobre a frota:

- Reconciliador de chamados e reate de perguntas por colaborador. [app/chamados/reconciliador.py:1794-1809,1878-1886]
- Vigia de chamados vivos. [app/chamados/management/commands/reconciliar_chamados.py:80-85]
- Alertas de turno. [app/ponto/management/commands/processar_alertas_turno.py:81-89,204]
- Reconciliação de fantasmas. [app/ponto/management/commands/reconciliar_fantasmas.py:167,229-267]
- Auditor de invariantes A4. [app/chamados/management/commands/auditar_invariantes_chamados.py:1422-1455]

O controle de 114 testes comprova que os dois tetos registrados passaram. Os números exatos obtidos após a cura e o custo sobre a frota [nao verificado]. [x_4_placar.txt:1; app/ponto/tests/test_selo_chokepoint_escrita.py:277,291,526-534]

### Demais consumidores

Sem `com_carga`, continua saindo o mapa, e o carregador interno continua devolvendo o par `(turnos, dias)`. Permanecem compatíveis o julgamento de evento, reapresentação, carga em lote, espelho cru e os consumidores de exportação. [app/ponto/turnos.py:3055-3058,3132-3135,3239-3242,3264-3268,3355-3393; app/folha/export.py:527]

## 7. Classes de reprovação e exportadas

| Classe | Veredito |
|---|---|
| Segundo juiz do dia da batida | A nova leitura delega à autoridade existente. app/ponto/propositor.py:348-355 |
| Segundo escritor | O diff opera por leitura e projeção em memória. app/ponto/turnos.py:3225-3242 |
| Relógio fora da borda | O coletor usa o dia recebido e os instantes gravados. app/ponto/propositor.py:341-382 |
| Derivação paralela | A seleção civil anterior saiu. Permanece a divergência preexistente entre template e DNA, registrada na fila 1. |
| Selo sem mordida | Há mortes registradas para M1–M5, com as limitações da fila 2. |
| Ordem de trava | Nenhuma aquisição nova no trecho alterado. A retratação conserva sua unidade atômica. app/chamados/reconciliador.py:562-599 |
| Campo com dois significados | O mapa continua usando PK e dia atribuído pelo juiz. app/ponto/turnos.py:3109-3118 |

**FILA 4 — Alcance indireto sobre competências entregues.**

A retratação S128 possui cerca de competência entregue, com rollback da unidade quando alcança pergunta vetada. [app/chamados/reconciliador.py:568-599; app/chamados/services/fio.py:1711-1768]

Entretanto, o c1 (`lavrar_sem_turno_aberto`) possui um caminho conhecido de escrita fora dessa cerca. Existe teste específico que exige a gravação de `materializada_em` numa pergunta de competência entregue pelo c1. [app/chamados/tests/test_e4c_b2b_f0_espinha.py:405-424] [nao verificado]

Contraexemplo a conferir integralmente: dia entregue com saída de plantão anterior às 02h, par próprio às 09h e 13h, turno materializado indevidamente aberto e pergunta órfã morta pelo C6. A mudança False → True pode liberar a lavra que o turno aberto anteriormente impedia. [app/ponto/tests/test_propositor_dia_do_juiz.py:141-150; app/chamados/reconciliador.py:376-419]

A combinação efetivamente produzida desses estados, o alcance na competência entregue e eventual alteração monetária [nao verificado]. O risco pertence à mudança contra a main, pois x_7 conserva o veredito da prop1.

## Conclusão

A carga única está coerente com o contrato D5 nos casos demonstráveis. O vermelho registrado exige a baixa da catraca fora da fatia, e as quatro filas acima têm contraexemplos identificados. Certificação de ausência de alterações em competências exportadas [nao verificado].

Relatório entregue em resposta, em obediência à restrição de somente leitura.

## 19/12 13:59 · sessao 9531752bd851 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar os 25 REDs e M13 | onde: app/ponto/tests/semente_tipos_ausencia.py:8.

## Entrega

Cura construída sobre a base `8d69cac61edc3b53260017361591c33188a91268`, em 14 arquivos autorizados.

- Semente única baseada nos dados das migrations 0052, 0062 e 0063, com restauração idempotente e invalidação do cache. `app/ponto/tests/semente_tipos_ausencia.py:8`.
- Admissão preservada pela leitura da linha viva sob `FOR SHARE`. `app/ponto/services/ausencia.py:91`.
- Corrigidas as fixtures de concorrência e retirada de folga. `app/ponto/tests/test_abono_a4_portas.py:267` e `:375`.
- Removido o parâmetro morto `checar_parcial` e seus quatro argumentos. `app/ponto/services/ausencia.py:388`.
- Um teste novo de recomposição após esvaziamento, invalidação do cache e idempotência. `app/ponto/tests/test_abono_a4_portas.py:360`.

**Certificação da suíte, RED e mutante pelo Code e opus [nao verificado].** Executei análise sintática por AST, comparação das asserções anteriores e `git diff --check`, com sucesso. [nao verificado]

## Os 25 vermelhos de x_1

As referências abaixo correspondem à cópia editada. As causas são conclusões por leitura do x_1 e do código. O resultado após a cura está [nao verificado] para todos os casos.

| Nº | Teste | Causa e cura | [nao verificado]
|---:|---|---|
| 1 | `test_plano_aplicar_retirada_de_folga` | O lançamento encontrava a folga previamente gravada e era vetado pela precedência. Invertida a preparação dos fatos. `app/ponto/tests/test_abono_a4_portas.py:267`, `app/ponto/precedencia.py:599`. |
| 2 | `test_plano_toggle_retirada_de_folga` | Mesmo cenário do apply, corrigido pela fixture comum. `app/ponto/tests/test_abono_a4_portas.py:300`. |
| 3 | `test_espelho_de_ferias_desfaz_insert_ao_falhar_no_select_do_insumo` | Férias ausente do cadastro vivo impedia o INSERT. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_c10.py:29`. |
| 4 | `test_falha_no_teto_preserva_anexo_homonimo_de_outra_ausencia` | Atestado ausente impedia alcançar a falha no teto. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_c10.py:96`. |
| 5 | `test_porta_generica_desfaz_insert_e_upload_ao_falhar_no_teto` | Atestado ausente impedia o INSERT e upload. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_c10.py:74`. |
| 6 | `test_abandono_trava_colaboradores_em_pk_com_todos_os_dias_vivos` | O abandono exigia `falta` viva no cadastro. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_c7.py:29`, `app/ponto/management/commands/marcar_abandono_provisorio.py:104`. |
| 7 | `test_commit_recusado_na_reabertura_preserva_so_anexo_antigo` | Atestado ausente impedia a reabertura. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:99`. |
| 8 | `test_commit_recusado_no_reenvio_preserva_anexo_da_viva` | Atestado ausente impedia a admissão do reenvio. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:128`. |
| 9 | `test_erro_no_select_do_insumo_desfaz_insert_e_arquivo` | Atestado ausente impedia chegar ao SELECT injetado. Semente c7. `app/ponto/tests/test_lost_update_ausencia_c7.py:148`. |
| 10 | `test_app_responde_falta_livre_invalida_derivado_no_ato` | `FALTA_DIA` materializa `falta`, recusada sem cadastro. Semente no `setUp`. `app/chamados/services/materializacao.py:1265`, `app/ponto/tests/test_previsto_zerado_sem_guarda.py:35`. |
| 11 | `test_abandono_dry_e_falha_no_segundo_colaborador_desfazem_o_comando` | Dry passa pela mesma porta de criação de falta. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:383`. |
| 12 | `test_abandono_reabre_d1_enquanto_lancamento_disputa_d2` | Os dois produtores dependem de `falta` cadastrada. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:140`. |
| 13 | `test_nascimento_trava_donos_antes_do_conflito_e_da_escrita` — ERROR | A admissão recusava `falta` antes da consulta de conflito. Semente c5. `app/ponto/services/ausencia.py:563`, `app/ponto/tests/test_lost_update_ausencia_c5.py:120`. |
| 14 | `test_vulture_zero` | Variável `checar_parcial` sem leitor. Removida da assinatura, docstring e chamadores. `app/ponto/services/ausencia.py:392`. |
| 15 | `test_edicao_ganha` | Segundo login do mesmo staff derrubava a primeira sessão. Segundo DP independente. `app/ponto/tests/test_abono_a4_portas.py:380`, `app/core/signals.py:46`. |
| 16 | `test_inativacao_ganha_da_edicao` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:461`. |
| 17 | `test_inativacao_ganha_do_lancamento` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:455`. |
| 18 | `test_lancamento_ganha` | Mesma invalidação de sessão, corrigida em `_corrida`. `app/ponto/tests/test_abono_a4_portas.py:452`. |
| 19 | `test_apply_falta_pela_grade_e_atestado_sem_numero` | Escritor recusava os dois tipos ausentes. Semente antes de `_cadastro`. `app/ponto/tests/test_atomicidade_rederivar_minutos.py:20`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`. |
| 20 | `test_apply_trava_agendamento_e_ausencias_antes_de_vincular` | Espelho recusava os cinco dias de férias e registrava as recusas. Semente antes da fixture. `app/ponto/services/ausencia.py:1636`, `app/ponto/tests/test_hj091_ferias_derivadas.py:87`. |
| 21 | `test_view_inss_desfaz_insert_e_upload_ao_falhar_no_teto` | `afastamento_inss` ausente provocava recusa anterior ao SQL injetado. Semente c10. `app/ponto/tests/test_lost_update_ausencia_c10.py:80`. |
| 22 | `test_decisao_segura_edicao_espera_e_preserva_decisao` | A edição exigia `falta` cadastrada. Semente no `setUp`. `app/ponto/tests/test_lost_update_ausencia_trava.py:22`. |
| 23 | `test_edicao_segura_decisao_espera_e_aprova_range_editado` | Mesma recusa na admissão da edição. Mesma semente. `app/ponto/tests/test_lost_update_ausencia_trava.py:102`. |
| 24 | `test_nascimento_trava_donos_antes_do_conflito_e_da_escrita` — FAIL | A recusa interrompia o SQL após as travas dos donos. Semente c5 restaura a premissa. `app/ponto/tests/test_lost_update_ausencia_c5.py:135`. |
| 25 | `test_primeiro_envio_concorrente_responde_com_o_mesmo_id_e_so_um_upload` | Atestado ausente impedia o primeiro INSERT de sinalizar o evento da corrida. Semente c5. `app/ponto/tests/test_lost_update_ausencia_c5.py:206`, `app/api/views.py:1800`. |

O x_1 contém 25 ocorrências referentes a 24 métodos, pois o teste de nascimento c5 aparece como ERROR e FAIL. [nao verificado]

## Provas por leitura — D3 e D4

- **302:** `_corrida` autenticava duas vezes o mesmo superusuário. O receiver `sessao_unica_staff` chama `invalidar_sessoes_anteriores`, que apaga a sessão anterior. `app/core/signals.py:46`, `app/core/views.py:26`. O destino efetivo dos redirects do x_1 está [nao verificado].
- **DoesNotExist:** o tipo personalizado pertence à faixa de atestado. A precedência recusa lançamento sobre uma `FolgaDia` preexistente e a view traduz a recusa. A fixture então buscava uma ausência que não havia nascido. `app/ponto/precedencia.py:64`, `:581`, `:599`, `app/ponto/views.py:2667`, `app/ponto/tests/test_abono_le_catalogo.py:97`.
- **HJ091:** `espelhar_ferias` captura `AusenciaInvalida` por dia. Assim se explica o `0 != 5` na contagem das ausências vinculadas. `app/ponto/services/ausencia.py:1636`, `:1643`.
- **Atomicidade:** o comando converte `AusenciaInvalida` do escritor em `recusada`. A divergência fornecida mostra exatamente duas recusadas. `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:171`.
- **C10:** o SQL injetado observa a consulta posterior ao INSERT. A recusa do tipo vinha antes desse INSERT, deixando a lista de erros SQL vazia. `app/ponto/tests/test_lost_update_ausencia_c10.py:39`, `:59`, `app/ponto/services/ausencia.py:563`.
- **C5:** o nascimento consulta o cadastro antes do conflito e da escrita. A concorrência do primeiro envio depende de um evento emitido ao alcançar o INSERT. As duas falhas decorrem da interrupção por tipo ausente. `app/ponto/services/ausencia.py:563`, `app/ponto/tests/test_lost_update_ausencia_c5.py:120`, `:206`.

Nenhuma contagem de consultas precisou ser alterada. A nova leitura é `FOR SHARE`, enquanto a observação c5 de travas dos donos seleciona `FOR UPDATE` e `FOR NO KEY UPDATE`. `app/ponto/services/ausencia.py:97`, `app/ponto/tests/test_lost_update_ausencia_c5.py:36`.

## Origem da semente e M13

A função lê `TIPOS` diretamente da migration 0052, complementa o campo `fim` com `FIM` da 0062 e incorpora o ajuste de parcialidade do atestado da 0063. `app/ponto/migrations/0052_seed_tipoausencia.py:9`, `app/ponto/migrations/0062_fim_dos_17_tipos.py:25`, `app/ponto/migrations/0063_atestado_aceita_horas.py:19`.

O selo do catálogo congelado exclui o diretório `tests` de sua varredura. A origem escolhida satisfaz o READ da semente histórica. `app/ponto/tests/test_contract_catalogo_congelado.py:72`, `:140`.

**M13 — remover a invalidação do cache após semear**

```diff
--- a/app/ponto/tests/semente_tipos_ausencia.py
+++ b/app/ponto/tests/semente_tipos_ausencia.py
@@
-from ponto.catalogo.ausencias import invalidar_cache
 from ponto.models import TipoAusencia
@@
     ], ignore_conflicts=True)
-    # bulk_create não emite post_save.
-    invalidar_cache()
```

Teste que deve matar M13: [nao verificado]

`AbonoAdmissaoConcorrenteTest.test_semente_recompoe_catalogo_apos_esvaziamento` — `app/ponto/tests/test_abono_a4_portas.py:360`.

O teste esvazia o cadastro, aquece o cache com a tabela vazia, recompõe os tipos e compara a leitura cacheada com a fotografia viva. Sem a invalidação, permanece a fotografia anterior. O catálogo congelado tem `atestado.parcial=False`, enquanto a semente atual tem `True`. `app/ponto/catalogo/ausencias.py:95`, `:263`, `:269`, `app/ponto/migrations/0063_atestado_aceita_horas.py:20`.

Resultado do RED e morte do mutante [nao verificado].

## Censo adicional de TransactionTestCase

A busca estática localizou 58 classes transacionais, considerando também herança de classes de teste. Entre as que alcançam as portas e ficaram fora dos vermelhos de x_1, identifiquei: [nao verificado]

| Classe ou caso | Motivo pelo qual ficou fora dos vermelhos |
|---|---|
| `LostUpdateAusenciaC4PostgresTest` — `app/ponto/tests/test_lost_update_ausencia_c4.py:17` | A edição de férias é recusada antes da admissão, pela guarda da origem. `app/ponto/services/ausencia.py:170`. |
| `test_lotes_admitem_tipos_em_ordem_oposta` — `app/ponto/tests/test_abono_a4_portas.py:511` | Já possuía semente local de falta e atestado, agora centralizada no `setUp`. |
| `test_abandono_nao_retem_admissao_do_outro_colaborador` — `app/ponto/tests/test_abono_a4_portas.py:537` | Utilizava a mesma semente local. |
| `test_segunda_admissao_passa_com_cadastro_esperando` — `app/ponto/tests/test_abono_a4_portas.py:558` | Cadastra explicitamente seu tipo personalizado. |
| `AtomicidadePortasC3Test` — `app/chamados/tests/test_atomicidade_portas_c3.py:102` | Cria agendamento com espelho, mas a asserção verifica a trava e recusa do agendamento. |
| `FeriasForaDeTransacaoTest` — `app/ferias/tests/test_atomicidade_da_porta.py:21` | Os testes conferem agendamento, saldo, snapshot e reversão. |
| `PortasForaDeTransacao` — `app/ferias/tests/test_atomicidade_porta.py:16` | Os testes conferem aprovação, agendamento e saldo de dias concedidos. |

**Três achados fora de ARQUIVOS:** os últimos três cenários alcançam `espelhar_ferias`, que captura a recusa dos dias de ausência. Podem satisfazer suas asserções mesmo com o espelho incompleto. `app/ferias/models.py:444`, `app/ponto/services/ausencia.py:1643`.

Falta incluir a semente nesses três arquivos para que seus cenários também sejam independentes da ordem transacional. Permanecem fora desta entrega por D7. Execução desses casos [nao verificado].

## Diff integral

```diff
--- a/app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py
+++ b/app/chamados/tests/test_o261_e1_ausencia_rejeitada_devolve.py
@@ -123 +123 @@
-                       registrado_por=self.dp, se_existir='retornar_mesmo_tipo', checar_parcial=False)
+                       registrado_por=self.dp, se_existir='retornar_mesmo_tipo')
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -392 +392 @@
-                   ip=None, se_existir='veto', checar_parcial=True, agendamento_ferias=None):
+                   ip=None, se_existir='veto', agendamento_ferias=None):
@@ -446,2 +445,0 @@
-    \`checar_parcial\` permanece na assinatura para os chamadores legados
-    (todos enviam zero minutos). A admissao valida sempre o cadastro e os minutos.
@@ -1643 +1641 @@
-                checar_parcial=False, agendamento_ferias=agendamento)
+                agendamento_ferias=agendamento)
--- /dev/null
+++ b/app/ponto/tests/semente_tipos_ausencia.py
@@ -0,0 +1,22 @@
+"""Restaura o cadastro semeado depois do flush dos TransactionTestCase."""
+from importlib import import_module
+
+from ponto.catalogo.ausencias import invalidar_cache
+from ponto.models import TipoAusencia
+
+
+def semear_tipos_ausencia():
+    tipos = import_module('ponto.migrations.0052_seed_tipoausencia').TIPOS
+    fins = import_module('ponto.migrations.0062_fim_dos_17_tipos').FIM
+    # A migration 0063 tornou atestado parcial.
+    TipoAusencia.objects.bulk_create([
+        TipoAusencia(
+            codigo=codigo, nome=nome, efeito=efeito, exige_documento=doc,
+            bloqueia_ponto=bloqueia, parcial=parcial or codigo == 'atestado',
+            medico=medico, gerado_por_modulo=modulo, ordem=ordem,
+            fim=fins[codigo], ativo=True,
+        )
+        for codigo, nome, efeito, doc, bloqueia, parcial, medico, modulo, ordem in tipos
+    ], ignore_conflicts=True)
+    # bulk_create não emite post_save.
+    invalidar_cache()
--- a/app/ponto/tests/test_abono_a4_portas.py
+++ b/app/ponto/tests/test_abono_a4_portas.py
@@ -11,0 +12 @@
+from django.contrib.auth import get_user_model
@@ -33,0 +35 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -267 +268,0 @@
-        FolgaDia.objects.create(escala_colaborador=self.ec, data=DIA, tipo='FD')
@@ -270,0 +272,2 @@
+        # A ausencia ja existia quando a folga foi gravada. A porta veta o inverso.
+        FolgaDia.objects.create(escala_colaborador=self.ec, data=DIA, tipo='FD')
@@ -350,0 +354,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(CAT.invalidar_cache)
@@ -354,3 +359,15 @@
-        CAT.invalidar_cache()
-        self.addCleanup(CAT.invalidar_cache)
-        TipoAusencia.objects.get_or_create(codigo='abono', defaults={'nome': 'Abono', 'efeito': 'abona'})
+
+    def test_semente_recompoe_catalogo_apos_esvaziamento(self):
+        # O setUp de cada caso repõe a semente que o flush anterior removeu.
+        antes = CAT.vigente(fresco=True)
+        self.assertTrue(TipoAusencia.objects.get(codigo='atestado').parcial)
+        TipoAusencia.objects.all().delete()
+        self.assertEqual(CAT.vigente(fresco=True), {})
+        # Aquecer o cache com a tabela vazia reproduz a leitura entre o flush e o proximo setUp.
+        self.assertNotEqual(CAT.vigente(), antes)
+        semear_tipos_ausencia()
+        self.assertEqual(CAT.vigente(fresco=True), antes)
+        self.assertEqual(CAT.vigente(), antes)
+        pks = set(TipoAusencia.objects.values_list('pk', flat=True))
+        semear_tipos_ausencia()
+        self.assertEqual(set(TipoAusencia.objects.values_list('pk', flat=True)), pks)
@@ -362 +379,3 @@
-        client2.force_login(self.dp)
+        # Um segundo login do mesmo staff encerra a primeira sessão.
+        outro_dp = get_user_model().objects.create_superuser('abono_catalogo_2', 'teste2@example.com', 'x')
+        client2.force_login(outro_dp)
@@ -452,7 +470,0 @@
-    def _tipos_do_lote(self):
-        # TransactionTestCase pode ter esvaziado o cadastro no flush anterior.
-        TipoAusencia.objects.get_or_create(codigo='falta', defaults={'nome': 'Falta', 'efeito': 'desconta'})
-        TipoAusencia.objects.get_or_create(codigo='atestado', defaults={
-            'nome': 'Atestado', 'efeito': 'abona', 'exige_documento': True, 'parcial': True})
-        CAT.invalidar_cache()
-
@@ -500 +511,0 @@
-        self._tipos_do_lote()
@@ -527 +537,0 @@
-        self._tipos_do_lote()
--- a/app/ponto/tests/test_atomicidade_rederivar_minutos.py
+++ b/app/ponto/tests/test_atomicidade_rederivar_minutos.py
@@ -10,0 +11 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -12,0 +14 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -17,0 +20,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_hj091_ferias_derivadas.py
+++ b/app/ponto/tests/test_hj091_ferias_derivadas.py
@@ -23,0 +24 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -24,0 +26 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -83,0 +86,5 @@
+    def setUp(self):
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
+        super().setUp()
+
--- a/app/ponto/tests/test_lost_update_ausencia_c10.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c10.py
@@ -14,0 +15 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -16,0 +18 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -26,0 +29,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
@@ -137 +141 @@
-                                 status='aprovada', registrado_por=self.dp, checar_parcial=False,
+                                 status='aprovada', registrado_por=self.dp,
--- a/app/ponto/tests/test_lost_update_ausencia_c16.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c16.py
@@ -14,0 +15 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -15,0 +17 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -20,0 +23,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c4.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c4.py
@@ -9,0 +10 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -11,0 +13 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -16,0 +19,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c5.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c5.py
@@ -22,0 +23 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -24,0 +26 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -62,0 +65,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_c7.py
+++ b/app/ponto/tests/test_lost_update_ausencia_c7.py
@@ -13,0 +14 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -15,0 +17 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -26,0 +29,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_lost_update_ausencia_trava.py
+++ b/app/ponto/tests/test_lost_update_ausencia_trava.py
@@ -10,0 +11 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -12,0 +14 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -19,0 +22,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_previsto_zerado_sem_guarda.py
+++ b/app/ponto/tests/test_previsto_zerado_sem_guarda.py
@@ -16,0 +17 @@
+from ponto.catalogo.ausencias import invalidar_cache
@@ -19,0 +21 @@
+from ponto.tests.semente_tipos_ausencia import semear_tipos_ausencia
@@ -32,0 +35,2 @@
+        semear_tipos_ausencia()
+        self.addCleanup(invalidar_cache)
--- a/app/ponto/tests/test_varredura_classe_b_ausencia.py
+++ b/app/ponto/tests/test_varredura_classe_b_ausencia.py
@@ -104,2 +104 @@
-            criar_ausencia(colaborador=c, tipo='atestado', data=dia, status='aprovada', registrado_por=self.sis,
-                           che

[truncado em 20000 de 20615 caracteres]

_5046 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
