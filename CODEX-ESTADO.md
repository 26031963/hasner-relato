# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 23:43** · publicado em **29/12/2026 23:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 23:43 · sessao ad3732d155b7 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: achado | divergencias 0 | observacoes 4 | proximo: conferir a capacidade do histórico | onde: app/colaboradores/services/desligamento.py:279

**1. Regras vivas**

- O rito proposto respeita construção em cópia, RED primeiro, mutantes, volta intermediária, suíte inteira e opus final. `CLAUDE.md:151-177` [nao verificado]
- O escopo reduzido, o destino do ponto (2) e a ordem do comboio têm autorização literal. `x_1_aval.txt:1`
- Merge e deploy no mesmo ato respeitam L-107. `app/docs/LEIS.md:135`

**2. Conferência técnica**

- Observação 1. A recusa acima de 200 caracteres no juiz alcança o cadastro e qualquer chamador do executor. `app/colaboradores/services/desligamento.py:91-93,171-173`
- Observação 2. A cópia ainda mostra a gaveta sem formulário de desligamento. O fechamento nas duas telas e as cinco linhas exatas estão [nao verificado]. `app/templates/folha/_rescisao_posicao.html:101`
- Observação 3. **Outro campo pode estourar:** `HistoricoVinculo.obs` comporta 400 caracteres. Com motivo de 200, uma única conta de gestão com username de 150 caracteres e autor de cinco caracteres, a observação chega a 439. O corte para 400 só ocorre quando há mais de uma conta. `app/colaboradores/models.py:580`, `app/core/views_usuarios.py:291`, `app/colaboradores/services/desligamento.py:270-279`, `app/core/credenciais.py:435`
- O agendamento comporta o motivo de 200. A decisão de pergunta comporta 240 e a auditoria usa JSON e texto. `app/colaboradores/services/desligamento.py:211-217`, `app/chamados/models.py:4868`, `app/core/models.py:363-365`
- Observação 4. Os avais de 29/12 no registro, a incidência do estouro em produção e o diff da última volta estão [nao verificado].

A sessão precisa considerar o histórico no aceite das 200 letras, pois pertence ao mesmo caminho do motivo. `app/colaboradores/services/desligamento.py:274-279`

## 29/12 23:42 · sessao 0385f1bd9d0d · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, catracas e prova inteira | onde: app/colaboradores/services/uniformes.py:44

**Diff entregue na cópia, dentro do teto.**

| Linhas acrescentadas | Total | Teto | Saldo |
|---|---:|---:|---:|
| Produto | 656 | 700 | 44 |
| Testes | 600 | 600 | 0 | [nao verificado]

Medição pelo `git diff --numstat` contra a base indicada, excluindo `app/docs`. `git diff --check` sem apontamentos.

### Cura

- F1–F3. Porta única de trava do colaborador, modelo explícito na trava do pedido e devolução do pedido aberto antes das validações de nova abertura. `app/colaboradores/services/uniformes.py:44,51,72`
- F4. Busca pelo posto efetivo do vínculo do dia, carregado em lote. `app/colaboradores/views_uniformes.py:155`
- F5. Bloco de estilo removido e indicador HTMX reaproveitado, inclusive em Peças. `app/templates/colaboradores/uniformes/lista.html:27`, `app/templates/colaboradores/uniformes/_pecas.html:13`
- F6. Observador acompanha `FOR NO KEY UPDATE`. `app/colaboradores/tests/test_uniformes.py:360`

### Vermelhos de x_5

- **Painel operacional:** corrigida a consulta adicional da navbar. O backend da sessão já exclui contas de campo. `app/core/context_processors.py:48`, `app/core/signals.py:91`
- **Conta de campo:** o 302 decorre da autenticação existente da casa. O teste agora comprova o 302 HTTP e a recusa das portas com usuário autenticado no contexto construído. `app/colaboradores/tests/test_uniformes.py:167`
- **Chromium:** corrigida a espera pelo assentamento do HTMX, o seletor herdado ao escolher peça e acrescentada a medição de corte da gaveta. `app/colaboradores/tests/test_smoke_uniformes.py:64,95`, `app/templates/colaboradores/uniformes/_pedir.html:15`

Resultado dos testes, catracas, mutantes e navegador: [nao verificado]. A sessão executa essas provas. [nao verificado]

### 16 defeitos revisados

Conferida uma única ocorrência de cada trecho literal. A queda dos testes pelos mutantes permanece [nao verificado]. [nao verificado]

`TU` = `app/colaboradores/tests/test_uniformes.py`  
`TF` = `app/core/tests/test_contract_filtro_universal.py`

```text
01 | app/colaboradores/services/uniformes.py:97 | return _passar(user, pk, 'entregue', ('separado',)) | return _passar(user, pk, 'entregue', ABERTOS) | TU:55 test_passos_repetidos_e_encerrado
02 | app/colaboradores/services/uniformes.py:79 | motivo = (motivo or '').strip() | motivo = motivo or '' | TU:76 test_recusar_nos_dois_estados_e_motivo
03 | app/colaboradores/services/uniformes.py:58 | if colab.situacao != 'ativo' or not peca.ativa: | if not peca.ativa: | TU:87 test_atividade_e_tamanho_so_na_entrada
04 | app/colaboradores/services/uniformes.py:60 | if tamanho not in (peca.tamanhos or ['']): | if False: | TU:87 test_atividade_e_tamanho_so_na_entrada
05 | app/colaboradores/services/uniformes.py:44 | PerguntaDisputa.trava_na_ordem(colaborador_id) | pass | TU:376 test_dois_pedidos
06 | app/colaboradores/services/uniformes.py:72 | PedidoUniforme.objects.select_for_update(of=('self',)) | PedidoUniforme.objects.all() | TU:383 test_dois_separar
07 | app/colaboradores/services/uniformes.py:83 | pedido.save(update_fields=['estado']) | pedido.save(update_fields=['tamanho']) | TU:55 test_passos_repetidos_e_encerrado
08 | app/colaboradores/services/uniformes.py:127 | range(1, (hoje - pedido_em).days + 1) | range(0, (hoje - pedido_em).days + 1) | TU:117 test_prazo_posto_congelado
09 | app/colaboradores/services/uniformes.py:143 | p.posto.municipio if p.posto else None | None | TU:117 test_prazo_posto_congelado
10 | app/colaboradores/services/uniformes.py:144 | p.dias_uteis > p.peca.prazo_dias_uteis | p.dias_uteis >= p.peca.prazo_dias_uteis | TU:117 test_prazo_posto_congelado
11 | app/colaboradores/services/uniformes.py:151 | not (p.posto and p.posto.exigente), p.criado_em, p.pk | p.criado_em, p.pk | TU:224 test_leitura_queries_e_ordem
12 | app/colaboradores/services/uniformes.py:133 | PassoPedidoUniforme.objects.select_related('autor') | PassoPedidoUniforme.objects.all() | TU:224 test_leitura_queries_e_ordem
13 | app/core/filtro.py:304 | return vals_limpando(_campos(leitor)) | return vals_limpando(CAMPOS) | TF:369 test_peca_chips_limpar_e_cpf
14 | app/colaboradores/views.py:1074 | if 'exigente_presente' in request.POST: | if True: | TU:248 test_exigente_trilha
15 | app/templates/base.html:246 | {% if navbar_uniformes_url %} | {% if 1 %} | TU:314 test_menu_guardado_e_cascas
16 | app/colaboradores/services/uniformes.py:33 | Q(posto__ativo=True, posto__in=get_postos_visiveis(user)) | Q(posto__ativo=True) | TU:184 test_recorte_gaveta_pdf_e_ato
```

### REDs complementares

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1b | Condicionar a devolução do existente à peça ativa, serviço:53 | TU:87 |
| Corrida F3 | Retirar `select_for_update()` da consulta do pedido existente, serviço:51 | TU:392 |
| R3b | Gravar o passo inicial como `separado`, serviço:66, e aplicar mutante 07 | TU:55,76 |
| R5b | Retirar o recorte da releitura do colaborador, serviço:45, ou da trava do pedido, serviço:73 | TU:184 |
| R5b | Trocar `{% if recusa %}` por `{% if 1 %}`, gaveta:19 | TU:138 |
| R5c | Trocar a condição de visibilidade do posto efetivo por `if True`, views_uniformes.py:161 | TU:184 |
| R6b | Contar todos os pedidos abertos na pílula, serviço:156 | TU:280 |
| R9b | Mutante 15, com usuário autenticado no contexto | TU:314 |
| R10b | Acrescentar `min-width:2000px` à tabela da gaveta, `_gaveta.html:6` | `app/colaboradores/tests/test_smoke_uniformes.py:106` |

LEI-AKITA: origem=app/colaboradores/services/uniformes.py, testemunha=PedidoUniforme e último PassoPedidoUniforme, RED=app/colaboradores/tests/test_uniformes.py, quem-mais-le=lista, gaveta, PDF e painel, juizes novos=0, padrao=Single Source of Truth.

## 29/12 23:40 · sessao 76bfb3ff539d · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: escritor entregue na cópia | próximo: certificação dos RED, mutantes e suíte pela sessão | onde: `app/colaboradores/services/contas_setores.py:357`

## Entrega e teto

Diff gravado sobre a base `9b978bf04b415a39c54bf06e135027b340f50450`, sem commit.

| Arquivo | Entram | Saem |
|---|---:|---:|
| `colaboradores/services/contas_setores.py` | 121 | 25 |
| `core/credenciais.py` | 2 | 1 |
| `core/atos_de_gestao.py` | 6 | 0 |
| **Produto** | **129/130** | |
| `colaboradores/tests/test_contas_setores_escritor.py` | 175 | 1 |
| `core/tests/test_contas_setores_atividades.py` | 15 | 0 |
| **Testes** | **190/190** | | [nao verificado]

Conferidos pelo `git diff --numstat`, `git diff --check` e análise sintática dos cinco arquivos. Suíte, RED executados e mutantes [nao verificado]. [nao verificado]

## RED e mutantes

Cada referência aponta para o teste que deve detectar o defeito plantado. [nao verificado]

| RED | Mutante a plantar | Teste | [nao verificado]
|---|---|---|
| R1 | Converter criando outro `User`. | [test_b_r1_origem_converter_vincular_e_alias](colaboradores/tests/test_contas_setores_escritor.py:304) |
| R2 | Conservar as conversões bem-sucedidas quando a segunda colidir. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R3 | Converter a interseção entre a lista recebida e a atual. | [test_b_r2_r3_lote_atomico_e_lista_atual](colaboradores/tests/test_contas_setores_escritor.py:326) |
| R4 | Admitir a própria conta do ator. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R5 | Executar `_alvo_t1` em laço, adquirindo novas travas de pessoa após travar a primeira conta. | [test_b_r5_ordem_travas_e_trilha_do_lote](colaboradores/tests/test_contas_setores_escritor.py:366) |
| R6 | Tratar `None` como conjunto vazio em `definir_pracas`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R7 | Fazer `codigo_previsto` consumir `proximo_numero`. | [test_b_r6_r7_pracas_e_previsao_sem_consumo](colaboradores/tests/test_contas_setores_escritor.py:382) |
| R8 | Retirar a comparação de revisão na reversibilidade. | [test_b_r8_inversos_e_revisao](colaboradores/tests/test_contas_setores_escritor.py:407) |
| R8 | Admitir o Desfazer de ato que encerrou cobertura ou cuja fotografia omite esse fato. | [test_b_r8_recusas_cobertura_desligada_e_outros_atos](colaboradores/tests/test_contas_setores_escritor.py:427) |
| R9 | Consultar pessoal e gestão individualmente para cada usuário. | [test_b_r4_r9_lista_e_motivos_em_lote](colaboradores/tests/test_contas_setores_escritor.py:343) |
| R10 | Retirar, individualmente, cada uma das três regras de frase. | [test_b_r10_frases_preservam_nome_do_ato](core/tests/test_contas_setores_atividades.py:155) |
| R11 | Restaurar reservas de qualquer dona, dispensando a conferência de ocupação na restauração. | [test_b_r11_alias_legado_retorna_so_a_dona](colaboradores/tests/test_contas_setores_escritor.py:454) |

O teste antigo `test_r7_troca_conjunto_e_recusa_cada_praca_invalida` perdeu somente `[]` dos casos recusados, conforme D-1. As demais recusas foram conservadas (`colaboradores/tests/test_contas_setores_escritor.py:272`).

## Contrato para a passada 2

Assinaturas públicas efetivas, incluindo a revisão exigida pelo decorador.

| Função | Retorno |
|---|---|
| `codigo_previsto(setor_codigo, usuario=None)` | Código previsto. `contas_setores.py:134` |
| `motivos_para_classificar(ator, usuarios)` | Dicionário por PK com motivo ou `None`. `contas_setores.py:220` |
| `contas_a_converter(ator)` | Lista ordenada de pares `(User, código)`. `contas_setores.py:348` |
| `converter_contas(usuarios_ids, *, ator, revisao)` | Última `ContaEquipe` e revisão única. `contas_setores.py:357` |
| `ato_reversivel(ato, revisao)` | Booleano. `contas_setores.py:510` |
| `desfazer_conta(ato_id, *, ator, revisao, agora)` | Retorno do escritor contrário. `contas_setores.py:517` |

Funções internas novas:

- `_erro_reserva(nome, usuario_id)` — `contas_setores.py:63`.
- `_consumir_codigo(setor, usuario=None, esperado=None)` — `contas_setores.py:138`.

As portas `classificar_conta` e `criar_conta` ganharam o argumento opcional `esperado=None` (`contas_setores.py:341`, `:388`).

### Pontos de integração

- Conversão atômica com travas agrupadas e trilha individual na mesma revisão. O caminho individual conserva `_alvo_t1` e o lote reutiliza as portas de trava de pessoas e contas (`contas_setores.py:303`, `:357`).
- Praça vazia aceita. `None` continua recusado em `definir_pracas` (`contas_setores.py:148`, `:444`).
- Fotografia da pessoa registra `encerrou_cobertura` sob a trava (`contas_setores.py:481`).
- As três frases usam os nomes fotografados no instante do ato (`core/atos_de_gestao.py:400`).

## Fora desta passada

A montagem dos quadros, a integração HTTP das novas ações, as confirmações, a apresentação do Desfazer e a busca por alias pertencem à passada 2 (`core/views_contas_setores.py:379`, `:466`, `:585`).

A preservação dos 33 direitos, das sessões e dos tokens em execução permanece [nao verificado], aguardando a certificação da sessão.

## 29/12 23:40 · sessao 177ab66df95a · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 4 | fila 3 | proximo: primeira volta do construtor | onde: app/ponto/turnos.py:1348

**Bloqueios por leitura, com casos para reproduzir**

1. **Troca de vínculo ignorada.** Alterar o caso 10 para `22:00 E — 02:00 S — 04:00 E — 08:00 S`. A lei dá 240 minutos em cada dia. O pareador absorve o vão de 2 h como intervalo antes de consultar o juiz do vínculo, atribuindo 480 minutos ao dia 20. `app/docs/LEIS.md:155`, `app/ponto/turnos.py:1348`, `app/ponto/calculador/dia_e_pares.py:64`.
2. **Teto de 26 h aplicado tarde.** Sem marcos, `20/01:00 E — 20/23:00 S — 21/01:00 E — 21/04:00 S`. A regra dá 1.320 minutos no dia 20 e 180 no dia 21. A absorção do intervalo reúne os blocos, o teto rejeita a última saída e o segundo par fica aberto. `app/ponto/turnos.py:1348-1356,1480-1489`.
3. **Dependência do v2.** No caso 14, alterar hipoteticamente `CADASTRO_NAO_DESCREVE_MIN` de 180 para zero faz a ata perder seus papéis. A porta nova depende diretamente de uma decisão residente no motor atual, contrariando a independência pedida. `app/ponto/turnos.py:1749-1754`, `app/ponto/motor_calculo_v2.py:2356`.
4. **Resposta dependente da competência consultada.** No caso 27, deslocar as duas últimas batidas para o dia 24. Consultar até dia 20 esconde o fato posterior e deixa aberto o primeiro turno. Consultar até dia 24 confirma seus 540 minutos. `app/ponto/calculador/dia_e_pares.py:106-110`, `app/ponto/turnos.py:1155-1188`.

**1. Compatibilidade dos leitores atuais**

- `absoluto=False` preserva os tetos, a geometria da véspera e a montagem dos turnos. `app/ponto/turnos.py:65,237,305,309,325`.
- As duas recuperações de abertos conservam o teto anterior. `app/ponto/turnos.py:1085,1176`.
- Com `jornada_v3=False`, permanecem iguais o separador, a absorção, o eco, a volta deslocada, o teto de fechamento e as recusas. `app/ponto/turnos.py:1219,1316,1352,1359,1382,1385,1431,1442,1464,1486-1537`.
- Com `separadores_v3=None`, permanecem iguais as recusas, os papéis e a publicação da ata. A antecipação da criação de `out` é inócua. `app/ponto/turnos.py:1583,1670-1895`.
- `janela_com_pad` mantém a janela anterior quando chamada sem batidas. `app/ponto/turnos.py:1911-1914`.

**2. Independência**

- Além do bloqueio 3, `_match_marcos` chama `_celula_do_marco`, que consulta duas tolerâncias do v2 por `status_do_delta`. Nesse caminho elas classificam a lâmpada, enquanto a prova de entrada usa os ocupantes. `app/escala/utils.py:307,328,697-699`, `app/ponto/calculador/dia_e_pares.py:63`.

**3. Dia civil**

- O dia civil alimenta o juiz como candidato. O caso 30 exige 60 minutos na véspera, preservando a geometria. O caso 23 exige marca sem par no dia civil, sem trabalho fechado. `app/ponto/calculador/dia_e_pares.py:52-65,96-100`, `app/ponto/tests/test_o280_bateria_da_lei.py:6518,6525`.

**4. Contas refeitas pela regra**

- 01. 18:57–01:01 = 364, 02:01–06:51 = 290. Total 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`.
- 06. 240 + 300 = 540 minutos no dia 20, vão de exatamente 6 h. `app/ponto/tests/test_o280_bateria_da_lei.py:6493`.
- 07. 240 minutos no dia 20 e 299min59s no dia 21, vão de 6h01s. `app/ponto/tests/test_o280_bateria_da_lei.py:6494`.
- 10. 240 minutos no dia 20 e 300 no dia 21, pela troca de vínculo. `app/ponto/tests/test_o280_bateria_da_lei.py:6498`.
- Os resultados são literais na tabela. A anterioridade da escrita em relação ao código está [nao verificado].

**5–7. Entrada, carga e comparação**

- Há cópia, deduplicação por PK, ordenação e recorte posterior. O caso 20 prova repetição e embaralhamento de marcas idênticas. A invariância do recorte falha no bloqueio 4. `app/ponto/calculador/dia_e_pares.py:18-25,73`, `app/ponto/tests/test_o280_bateria_da_lei.py:6545-6546`.
- A carga usa as autoridades em lote e exclui retratadas. `app/ponto/calculador/dia_e_pares.py:103-116`, `app/ponto/turnos.py:3072-3081`.
- O novo modo retorna antes do motor atual e só consulta e imprime. Expõe PKs, horários e pendências individuais, sem nome ou CPF. `app/ponto/management/commands/diff_calculador.py:63-79`.

**8. Fila e provas pendentes**

- F1 — O280. O selo da independência examina apenas o arquivo da porta. Deixa passar as dependências indiretas do bloqueio 3. `app/ponto/tests/test_s5b_porta_unica.py:49-56`.
- F2 — O280. A carga tem número limitado de consultas, com uma adicional condicional para geradoras ausentes. O teste de 1 e 30 pessoas não cobre essa variação. `app/escala/alimentacao.py:164-168`, `app/ponto/tests/test_o280_bateria_da_lei.py:6572-6575`.
- F3 — Verificação. O anexo x_5 registra quedas dos mutantes, mas a asserção exata e o subcaso de cada queda estão [nao verificado]. Os quatro bloqueios acima escapam da tabela atual. A suíte inteira, sombras das quatro competências e medidas de desempenho estão [nao verificado]. [nao verificado]

A cópia veio sem metadados Git. Hash, teto acumulado e comparação efetiva dos commits estão [nao verificado]. [nao verificado]

## 29/12 23:39 · sessao 346ced183661 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: rodar a suite inteira do topo novo | onde: app/templates/folha/gestao.html:191

**Primeiro bloqueio fechado.**

- Gaveta aberta: se a releitura falhar, as versões anteriores desaparecem e entra o aviso para fechar e reabrir. O download bem-sucedido continua reconhecido. `app/templates/folha/gestao.html:188`
- Gaveta fechada: a verificação do backdrop impede a atualização. `app/templates/folha/gestao.html:191`
- Outro formulário na gaveta: a verificação de identidade do formulário original impede alterar seu conteúdo. `app/templates/folha/gestao.html:194`
- A prova nova cobre falha HTTP e falha de transporte, preservando o aviso e o arquivo gerado. `app/folha/tests/test_smoke_gestao_folha.py:1236`

**Segundo bloqueio fechado.** Pelo dado fornecido de produção, as 26 contas que editam Folha acessam Configurações. Nenhuma perde o caminho para Rubricas. Medição independente [nao verificado].

### 1. Aval

- (1) Cumprido. Hora cinza, data quando necessária e aviso no title. `app/templates/folha/_gestao_barra.html:6`
- (2) Cumprido. Saíram Raio-X, Mais, legenda e os quadros Motivo, Situação e Dias. Permanecem informações individuais e a etiqueta removível do saldo antigo. `app/folha/views_gestao.py:337`
- (3) Cumprido. Seis blocos, zeros inertes e pessoas abaixo. `app/templates/folha/_gestao_lista.html:7`
- (4) Cumprido. Ver em colunas à direita e Situação nas colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/templates/core/_filtro_campos.html:117`
- (5) Cumprido. PDF acompanha o recorte e o bloco aberto. `app/folha/views_gestao.py:309`
- (6) Cumprido. Classe única nas três formas do PDF. `app/templates/core/_btn_pdf.html:35`
- (7) Cumprido após o conserto. `app/templates/folha/gestao.html:191`
- (8) Cumprido com a medição fornecida de produção. `app/templates/core/config/hub.html:58`

### 2 a 10. Releitura

- **2. Seis blocos.** Mantida a conclusão anterior. Somam Falta resolver, ou a pílula do Responsável escolhido, conforme D-3. Endereços antigos são normalizados e o saldo pode ser retirado. Busca e Entram mostram lista direta. `app/folha/retrato_folha.py:1078`, `app/folha/views_gestao.py:79`, `app/templates/folha/_gestao_barra.html:7`
- **3. PDF.** Aberto leva todas as páginas do bloco. Recolhido leva o recorte integral. O papel identifica o motivo pelos mesmos filtros. `app/folha/views_gestao.py:309`, `app/folha/views_retrato.py:443`
- **4. Histórico.** O acervo completo continua alimentando o juiz de vigência. As quatro situações estão corretas. **Fila 1:** falta desempate por PK na primeira consulta do histórico geral. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:305`
- **5. Permissão.** Empresa fora das visíveis recebe 404. Os downloads continuam exigindo `ver_folha`. `app/folha/views_gestao.py:375`, `app/folha/views.py:668`, `app/folha/views.py:961`
- **6. Troca parcial.** Pedidos cruzados têm proteção. **Fila 2:** a substituição integral dos campos ainda pode perder foco e digitação pendente quando muda o modo. `app/templates/folha/gestao.html:85`, `app/templates/folha/gestao.html:100`
- **7. PDF global.** A regra vence a azul e preserva o estado desligado. Medição em todas as telas, impressão e celular [nao verificado]. `app/static/css/hasner-ponto.css:389`
- **8. Rubricas.** Voltar para Configurações ou Folha conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- **9. Merge e recarga.** As chaves são opcionais e as rotas existentes. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:11`
- **10. Conta.** O conserto altera somente a apresentação do histórico e seus testes. O nome canônico continua vindo da mesma função. `app/templates/folha/gestao.html:191`, `app/folha/views.py:341`

### 11. Testes e prova [nao verificado]

- Os testes novos preservam a prova do arquivo baixado, verificam duas gerações e exigem a retirada do histórico antigo quando a releitura falha. `app/folha/tests/test_smoke_gestao_folha.py:1243`, `app/folha/tests/test_smoke_gestao_folha.py:1471`
- **Fila 3:** permanece a redução pontual da cobertura da interface nos testes de Situação e na sonda de clique. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- **Fila 4:** a releitura aceita qualquer resposta HTTP bem-sucedida, inclusive um redirecionamento para login. Essa condição já existia antes do conserto. Efeito no navegador [nao verificado]. `app/templates/folha/gestao.html:192`
- O x_4 registra a queda dos 14 defeitos, com m9 e m13 repetidos após os acertos. A causa exata de cada falha [nao verificado].
- Pelo reconto do diff fornecido, 200 linhas de produto e 349 de teste. A emenda em LEIS-UI consta na cópia. Conferência independente dos tetos por Git [nao verificado]. `app/docs/LEIS-UI.md:117`

**Conclusão:** os dois bloqueios anteriores estão fechados. Nenhum defeito novo identificado no conserto. O x_9 registra as provas parciais verdes. Falta a suíte inteira do novo topo antes do pouso [nao verificado]. [nao verificado]

## 29/12 23:35 · sessao 4649271c1131 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: verde | bloqueia 0 | fila 10 | proximo: leitura final e pouso | onde: eval/noturno.py:66

**1. Junção e horário**
- `git hash-object` confirmou os oito arquivos de x_1, byte por byte. Comparação independente com a main indisponível, pois a cópia veio sem `.git`. [nao verificado]
- As três portas continuam compatíveis. `eval/harness.py:21,41`, `mensageria/nucleo/views.py:145-158`.
- Horário calculado na cópia: 05:02, piso 04:43, vizinho 05:35. Prazo de 32 minutos. `app/config/crons.py:665`, `eval/noturno.py:19`.
- O envelope e o medidor aceitam os exits 0 e 2. `bin/cron_run.sh:22`, `bin/crons_duracao.py:36`.

**2. Merge durante a rodada**
- Os subprocessos seguintes podem carregar código novo enquanto o noturno ainda executa código antigo. `eval/noturno.py:36,76-82,144-149`. Efeito real [nao verificado].

**3. Bloqueios**
- Nenhum reproduzido. `ls -ad eval/runs` confirmou ausência da pasta nesta cópia. Gravação, carga e nota em produção [nao verificado].
- O prazo anteriormente bloqueado está aceito no aval. `x_2_aval.txt:15`.

**4. Provas**
- São 54 testes, com 54 verdes e 74 mutantes mortos registrados. `x_4_provas.txt:16-17`. [nao verificado]
- Reexecutei três provas sem gravação, todas verdes. `eval/test_juiz.py:56,76,88`.
- As provas cobrem ausência de julgamento, corte, isolamento e publicação. O prazo usa relógio simulado. Madrugada real [nao verificado]. `eval/test_noturno.py:137,183,237,251,319`.

**5. Gerador**
- `python3 -B eval/gerador.py` retornou 1 por medidores sem descrição. Restam 68 perguntas fixas. A rodada segue e registra a ausência das novas. `eval/gerador.py:35-38`, `eval/golden.py:5`, `eval/noturno.py:76-77,104-106`.

**Fila desta leitura — dono: sessão de eval/mensageria**
1. Mistura de versões durante merge. `eval/noturno.py:36`.
2. Contexto e resposta obtidos em consultas independentes. `eval/harness.py:89-93`.
3. Absolvição por coincidência numérica. `eval/juiz.py:367-375`.
4. Aceitação de JSON incompleto. `eval/juiz.py:319-335`.
5. ID do modelo pode sobrescrever o original. `eval/juiz.py:405`.
6. Corte externo do juiz pode perder julgamentos. `eval/juiz.py:383-405`.
7. Processos internos podem sobreviver ao corte externo. `eval/harness.py:47-59`.
8. Gerador sem descrição de medidores. `eval/gerador.py:35-38`.
9. Falha do oráculo pode chegar ao julgamento. `eval/oraculo.py:122-124`.
10. Estatística histórica omite quantidade sem julgamento. `eval/estatisticas.py:17-31`.

As 12 pendências anteriores permanecem registradas. A deduplicação integral com esta fila está [nao verificado].

## 29/12 23:35 · sessao c02a0eecc0a5 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | fila 6 | proximo: corrigir a janela de subida e provar pelas portas reais | onde: app/colaboradores/migrations/0065_alias_da_conta.py:27

**Bloqueio 1 — classificação durante a subida.**

- O deploy migra antes de recarregar os processos antigos. A migration deixa `alias_ativo=False` como padrão no banco. bin/deploy.sh:295, bin/deploy.sh:301, app/colaboradores/migrations/0065_alias_da_conta.py:27
- Reprodução em teste: entrar com JSP04, aplicar a 0065, classificar pelo formulário `/configuracoes/contas-setores/acao/` ainda servido pelo código antigo e recarregar. JSP04 passa a ser recusado em `/login/`, embora ninguém tenha retirado seu alias. app/core/views_contas_setores.py:615, app/core/signals.py:110
- O caso decorre do código. Sua ocorrência em produção permanece [nao verificado].

**Conferência das portas e da identidade**

- Site, admin e ambas as APIs chegam ao backend centralizado. app/core/views.py:60, app/core/admin.py:145, app/api/views.py:227, app/api/views_core.py:206, app/core/signals.py:127
- Troca de senha usa o usuário autenticado. Renovação usa o ID do token. O diagnóstico de linha de comando usa `authenticate`. app/core/views.py:300, app/api/views.py:2904, app/api/views_core.py:1209, app/api/views.py:91, app/api/views_core.py:133, app/colaboradores/management/commands/diagnostico_login.py:57
- Segundo fator [nao verificado].
- Maiúsculas, minúsculas, acentos e pontos passam pela comparação `casefold`. Site e APIs conservam o tratamento anterior de espaços e CPF. Contas sem código seguem pelo backend original. app/core/signals.py:102, app/api/login_helpers.py:145, app/core/identifiers.py:81
- Nomes reservados continuam protegidos entre contas, inclusive após retirada. A trava de revisão serializa os escritores. app/colaboradores/services/contas_setores.py:46, app/colaboradores/services/contas_setores.py:68, app/colaboradores/services/contas_setores.py:373
- Contas bloqueadas, em preparação e de campo têm testes de recusa nas portas reais. app/api/tests/test_login_campos.py:48, app/api/tests/test_login_campos.py:157
- Sessões, tokens e os 33 direitos são conservados nos casos testados. app/core/tests/test_senha_da_conta_de_gestao.py:258, app/colaboradores/tests/test_contas_setores_escritor.py:65

**Fila — seis itens**

1. Alias legado com onze algarismos continua aceito após retirada. Alias legado fora do formato também pode ficar impossível de restaurar. Ambos ficam fora do teto de bloqueio. app/core/signals.py:102, app/colaboradores/services/contas_setores.py:347
2. A edição de CPF ainda pode alterar o username de conta classificada com associação pessoal direta. A classificação regular recusa essa associação. Existência desse caso em produção [nao verificado]. app/colaboradores/views.py:1633, app/core/credenciais.py:324
3. A migration é atômica e limita a espera por trava a quatro segundos. A duração efetiva da trava, o estado das reservas das 32 contas e a reversão após uso de aliases novos permanecem [nao verificado]. app/colaboradores/migrations/0065_alias_da_conta.py:19, app/colaboradores/tests/test_contas_setores_escritor.py:796
4. Faltam provas pelas portas reais para migração seguida de login, coexistência dos processos antigos e novos, acentos e aliases legados fora do formato. app/api/tests/test_login_campos.py:136, app/colaboradores/tests/test_contas_setores_escritor.py:796
5. O anexo relata 217 testes verdes e 16 mutantes vermelhos. Os mutantes 1–14 têm falhas compatíveis com os testes esperados. Motivos exatos dos 16 e alterações dos mutantes 15–16 [nao verificado]. O `git show` falhou por ausência do repositório Git na cópia. Hash [nao verificado]. [nao verificado]
6. A recusa de alias retirado calcula um hash de senha, mas percorre menos consultas. Igualdade do tempo de recusa [nao verificado]. app/core/signals.py:104, app/core/signals.py:122, app/api/tests/test_login_campos.py:145

## 29/12 23:32 · sessao e4b8b708e31d · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 18 | proximo: medida e exame em marco proprio | onde: CLAUDE.md:255-283 [nao verificado]

**DIVERGENCIA**

Nenhuma comprovada contra regra viva que o aval não tenha expressamente emendado. CLAUDE.md:31-34, app/docs/CORTES.md:2486,2941-2951.

**OBSERVACAO**

1. ENTRADA (a): as oito ações existem. Sete dependem do reconhecimento por palavras; o lote tem roteador próprio. app/core/intake.py:31-132,191; mensageria/nucleo/ferramentas.py:1498.
2. ENTRADA (b): a fatia altera a interpretação do pedido. As ações confirmadas continuam podendo alterar fatos que repercutem na folha; impacto efetivo zero [nao verificado]. app/core/views_ia.py:775-808,1003-1055.
3. ENTRADA (c): as ações já têm portas, mas acrescentar palavras não resolve a compreensão pretendida. app/core/intake.py:144-209.
4. ENTRADA (d): nenhum juiz novo previsto. O plano deve conferir dependências indiretas da DIA, especialmente correção de escala. app/core/views_ia.py:579-599; app/docs/BACKLOG.md:1950.
5. ENTRADA (e): teto expresso no aval fornecido, suficiente para entrada. CLAUDE.md:277-281.
6. Item (1): confirmação hoje usa prazo de dez minutos e aviso da página. Botão precisa identificar a proposta específica, inclusive quando outra já estiver aberta. app/core/views_ia.py:94-126,894-899.
7. Item (2): aplicar `tem_acao` e `get_colaboradores_visiveis` antes de procurar, contar ou oferecer candidatos. A busca atual não recebe usuário. app/core/busca.py:116-153; app/colaboradores/mixins.py:243-268,348.
8. Item (3): conferir proveniência, associação dos campos à pessoa, permissão específica e visibilidade novamente na confirmação. O histórico recebido do navegador é texto do cliente. app/core/views_ia.py:69-85,438-499,541-555.
9. Itens (4)-(5): escolha do único ativo expressamente emendada. A busca já aceita nome parcial; horário ainda precisa entrar nas candidatas. A tela hoje ignora o botão retornado. app/core/busca.py:116-153; app/colaboradores/services/troca_pelo_chat.py:18-34; app/templates/core/_copiloto.html:179.
10. Item (6): prazo integral exige orçamento compartilhado entre chamadas. Hoje cada chamada externa tem 20 segundos e admite reescrita. A exceção do diário está autorizada. mensageria/nucleo/ia.py:20,79-98; mensageria/nucleo/copiloto.py:661-676; app/docs/CORTES.md:3022.
11. Item (7): medida permitida em cópia de testes isolada, com dados fictícios ou anonimizados antes do envio externo. A regra de dado pessoal continua vigente. CLAUDE.md:158-159; .claude/skills/infra-operacional/SKILL.md:16.
12. Item (8): prova separada do exame, duas rodadas e discordâncias excluídas da nota, conforme aval. O harness atual pergunta diretamente à mensageria. eval/harness.py:18-24.
13. Item (9): as seis guardas respeitam escritor único, autorização e confirmação humana. A exceção sobre o chat antigo corresponde à dívida registrada. CLAUDE.md:22-28; app/docs/BACKLOG.md:833.
14. Item (10): escada exatamente como registrada em 11/09. Gerador ainda escreve pendência. D5 permanece fechado. app/docs/TICKETS.md:361; bin/gerar_haiku_dentes.py:156-157.
15. Item (11): encerramento anterior confirmado. Reabertura e aceite dos dois pontos são expressos. Preservar os demais limites do exame, inclusive o corredor da madrugada. app/docs/BACKLOG.md:1423; app/docs/CORTES.md:2486; app/config/crons.py:665-666.
16. EMENDA, VEZ, QUEM E COMO: compatíveis com os cortes fornecidos e o rito de mão única. Conferir arquivos em comum antes de construir. CLAUDE.md:175-178; .claude/skills/raias-e-pouso/SKILL.md:36-38.
17. Dados e trilha: o intake guarda identificação da ação, pessoa, fase e complemento; o diário guarda pergunta com CPF mascarado, ferramentas e resposta. Nome, posto e escala já chegam ao chat; passam a chegar também pedidos de ação antes interceptados e resultados adicionais da busca. CPF completo no prompt já é possível. Preservar máscara e excluir documentos e texto médico. app/core/intake_conversa.py:79-87; mensageria/nucleo/diario.py:136-144; mensageria/nucleo/copiloto.py:367-381; app/docs/CORTES.md:2199.
18. O prazo de dez minutos é da proposta; os 30 minutos do intake são usados pelo contador de abandono. Definir validade efetiva dos achados. app/core/views_ia.py:94,231-233; app/core/intake_conversa.py:20,90-93.

**PLANO DA SESSAO (1–9)**

1. Entrada e teto conferidos. CLAUDE.md:255-283.
2. Medida conforme aval, respeitada a observação 11.
3. Exame autorizado. Acrescentar explicitamente suite inteira certificada antes do pouso e prova de uma madrugada com nota. CLAUDE.md:175-178; .claude/skills/suite-e-pistas/SKILL.md:18.
4. Plano compatível com o dossiê obrigatório. .claude/skills/fila-e-dossie/SKILL.md:32-34.
5. Construção compatível; preservar confirmação e escritores existentes. app/core/views_ia.py:159-193,892-906.
6. Prova conforme aval; registrar notas, lista própria e limite de duas voltas. eval/harness.py:18-24.
7. Segurança conforme aval; RED e defeitos plantados obrigatórios. CLAUDE.md:22-28.
8. Rito correto, incluindo certificação da suite e recibo final. .claude/skills/suite-e-pistas/SKILL.md:18; .claude/skills/codex-e-agentes/SKILL.md:30.
9. Acrescentar ao plano o caso de origem no navegador e os dois registros futuros pedidos no aval. CLAUDE.md:46-49; outros registros [nao verificado].

**NAO VERIFICADO**

Mediana, dados reais, notas, conteúdo da ref guardada, ausência de cruzamento com obras em voo e disponibilidade das vagas. A cópia não contém metadados Git utilizáveis. [nao verificado]

**4. PROIBIDO E ARQUIVOS FECHADOS**

Nenhum arquivo fechado necessário ao desenho apresentado. Gerador permitido; `models/`, `crons.py`, `.git*` e os resíduos da lista continuam fechados. Usar `deploy.sh` é autorizado. bin/codex_pergunta.sh:328-359.
Precisar a frase sobre número, código e nome: o item (3) permite também dados escritos pelo admin e defaults determinísticos. A implementação deve preservar essa autorização. app/core/views_ia.py:502-530.

**5. ACOES E CAMPOS AUTOMATICOS**

Entrada comum hoje: `_abrir_intake` → texto e palavras → `_avancar_intake`. Falta entrada estruturada validada e complemento por campos, antes do mesmo despachante. app/core/views_ia.py:292-310,347-384,438-499.

- Férias — `_preview_ferias`; período mais antigo, 30 dias ou saldo, venda zero ou resto calculado. Atenção: `dias_vendidos` explícito hoje não é consumido pela prévia. app/core/views_ia.py:506-521,533-555.
- Ausência — `_preview_ausencia`; duração de um dia quando omitida. app/core/views_ia.py:955-973.
- Folga e falta — `_preview_declaracao`; `tipo` deriva da intenção; dias precisam ser fornecidos. app/core/intake.py:76-103,229-235.
- Cobrar — `_preview_cobranca`; pendências, dias e prazo vêm do juiz. app/core/views_ia.py:811-853.
- Trocar escala — `_preview_troca`; candidato único fornece template; início precisa ser informado e âncora é condicional. app/core/views_ia.py:448-458,525-529,976-1000.
- Corrigir escala — `_preview_escala`; detector fornece proposta, assinatura e vínculo. app/core/views_ia.py:603-654.
- Lote — `pergunta_de_lote` → `lote_da_pergunta` → `_guardar_proposta`; referências saem da fila real. Falta receber a escolha direta do modelo. mensageria/nucleo/ferramentas.py:1498-1510,1548-1555; app/core/views_ia.py:129-156.

**6. PORTOES DO POUSO** [nao verificado]

- Seis bloqueios do aval, cada qual com RED, teste determinístico e defeito plantado; autorização conferida no clique. CLAUDE.md:22-28; app/core/views_ia.py:892-906.
- Medida até 8 s, duas notas de pelo menos 95%, teto e caso de origem cumpridos. Aval fornecido; resultados [nao verificado].
- Exame em marco próprio, relatório de madrugada com nota, ou parada conforme aval. app/docs/BACKLOG.md:1423.
- Suite certificada, bateria, verificador, leitura final, APROVA-DIFF, compatibilidade entre versões e deploy canônico. CLAUDE.md:175-178; .claude/skills/raias-e-pouso/SKILL.md:18.
- Escada gerada, RELATO e aviso com três pedidos. bin/pre-push.sh:25-26; entregas [nao verificado].

## 29/12 23:26 · sessao 65138ee59aff · ESCOPO-POR-BASE · construtor · origem=Code

Não construí o diff nesta passada. Nenhuma alteração ou execução de testes foi realizada. [nao verificado]

**Entrega pendente:** D-1 a D-7 e RED R1 a R11. Numstat e certificação [nao verificado].

## 29/12 23:22 · sessao 0b46b64eb162 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | rotas 13 | casos 26 | proximo: fechar os RED e o teto da peça B | onde: app/core/views_contas_setores.py:264

O escritor do miolo e os três atos de alias já existem. Os maiores trabalhos da peça B são a conversão coletiva, a leitura dos quadros, a reorganização da gaveta e o Desfazer. (`app/colaboradores/services/contas_setores.py:304`, `:343`, `:368`, `app/core/views_contas_setores.py:332`, `:466`)

O dado fornecido informa 32 contas da equipe. A distribuição real por setor, estado e pessoa está [nao verificado]. O hash da cópia também está [nao verificado], pois a pasta não contém o repositório Git.

## mapa

| Item | Existe | Muda, sai ou falta |
|---|---|---|
| (4) Alto | Barra, atalhos, filtro universal | Cinco pílulas, busca com alias, praça e destino Campo. Saem os filtros visíveis de setor e estado e as três pílulas antigas. `app/core/views_contas_setores.py:33`, `:163`, `:406` |
| (5) Faixa | Conversão individual e sugestão de código | Faixa sem código, conversão coletiva atômica, confirmação, classificação por clique ou arraste e motivo das recusas. `app/colaboradores/services/contas_setores.py:95`, `:316` |
| (6) Quadros | Setores, códigos, ligações e criação | Cinco quadros de contas, criação por setor, busca de oito pessoas na linha, alias e etiquetas. `app/core/views_contas_setores.py:459`, `:466`, `app/colaboradores/services/contas_setores.py:324` |
| (7) Gaveta | Gaveta genérica, atos, histórico e comparação | Blocos Pessoa, Entra com, Praça, Acesso, Cobertura, Senha e Histórico. Alias ainda sem formulário. `app/core/views_contas_setores.py:466`, `app/templates/core/config/_contas_setores_conta.html:24` |
| (8) Praça | Seleção de praças elegíveis | Aceitar conjunto vazio na criação, classificação e edição. `app/colaboradores/services/contas_setores.py:132` |
| (9) Desfazer | Revisão, trilha e Desfazer do quadro de módulos | Falta Desfazer de pessoa, alias e praça. Faltam confirmações de classificação e criação. `app/colaboradores/services/contas_setores.py:183`, `:579`, `app/core/respostas.py:195` |
| (10) Setores e Atividades | Arraste, restauração, empréstimos, leitor de atos | Retirar duas notas, corrigir cor, acrescentar as frases dos novos atos e busca por alias. `app/core/views_contas_setores.py:305`, `:379`, `app/core/atos_de_gestao.py:399` |
| (11) UI | Classes da casa, confirmação, filtro e gaveta | Reduzir botões azuis, prosa e listas extensas. Atualizar etiqueta do alto e testar as três larguras. `app/static/css/hasner-ponto.css:342`, `:368`, `app/templates/core/config/contas_setores.html:39` |

O desenho x_5 serve para a disposição dos elementos. O aval x_1 prevalece nos contadores, conversão coletiva, limite de oito resultados, Desfazer e restrições de Campo. [nao verificado quanto à execução do desenho]

## rotas — itens (4), (6), (7), (10)

São seis rotas declaradas, com 13 formas de entrada e uso abaixo. `app/core/urls.py:52–57`

Nos endereços abaixo, `P` significa `/configuracoes/contas-setores/`.

| Endereço atual | Abre depois |
|---|---|
| 1. `P`, inclusive pelo hub, ou `?aba=contas` | Contas, com faixa e cinco quadros. `app/templates/core/config/hub.html:14` |
| 2. `P?grupo=integrais`, `provisorias`, `paradas`, `bloqueadas` | Pílula correspondente, com a definição nova. `app/core/views_contas_setores.py:33` |
| 3. `P?grupo=indefinidas`, `alteradas`, `sem_registro` | Indefinidas leva à faixa. As outras duas abrem Contas sem a pílula retirada. Recomendação de compatibilidade. `app/core/views_contas_setores.py:410` |
| 4. `P?q=...&praca=...&estado=...` | Busca e praça cumulativas. Estado antigo pode continuar aceito pelo endereço, sem seletor visível. `app/core/views_contas_setores.py:415` |
| 5. `P?setor=DP`, `SUP`, `GER`, `TI` ou `A decidir` | Quadro correspondente ou faixa sem código. Recomendação para os endereços antigos. `app/core/views_contas_setores.py:437` |
| 6. `P?setor=CAMPO` | Quadro Campo, inclusive vindo de + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:28` |
| 7. `P?conta=<uid>&ver_como=SUP` | Contas com a gaveta aberta e comparação dentro de Acesso. `app/core/views_contas_setores.py:451` |
| 8. `Pconta/<uid>/?ver_como=...` | Parcial da nova gaveta, preservando o identificador User. `app/core/views_contas_setores.py:564` |
| 9. `Pconta/nova/` | Confirmação de criação. O + informa o setor correspondente. `app/core/views_contas_setores.py:572` |
| 10. `P?aba=setores` | Aba Setores existente. `app/core/views_contas_setores.py:422` |
| 11. `Pmodulo/<codigo>/` | Gaveta do módulo existente. `app/core/views_contas_setores.py:526` |
| 12. `P?aba=atividades&dia=...&conta=...&q=...&estado=...` | Atividades com filtros atuais e busca adicional por alias. `app/core/views_contas_setores.py:379` |
| 13. `Ppessoas/?q=...&especie=campo` e `Pacao/` | Busca inline e porta de gravação, respectivamente. `app/core/views_contas_setores.py:577`, `:585` |

Todas as formas conservam `app=1` quando presente. A guarda atual serve às novas telas. `app/core/views_contas_setores.py:104`, `:408`, `app/templates/core/config/contas_setores.html:194`

## leitores — itens (4), (5), (6), (7)

### Definição dos conjuntos

| Número ou etiqueta | Definição pelo aval x_1 | Fonte na cópia |
|---|---|---|
| Sem pessoa | Conta com código e sem ligação viva | `app/colaboradores/services/estrutura.py:413` |
| Integrais | Conta com acesso integral, observadas as exclusões de bloqueio | `app/core/views_contas_setores.py:273` |
| Provisórias | Marca de troca obrigatória, fora Campo e bloqueadas | `app/core/views_contas_setores.py:270–281` |
| Paradas | Conta ativa cujo último acesso tem pelo menos 60 dias ou nunca entrou, fora Campo e preparação | `app/core/views_contas_setores.py:127`, `:278`, `app/core/credenciais.py:313` |
| Bloqueadas | Conta inativa por bloqueio, fora Campo e preparação | `app/core/views_contas_setores.py:280`, `app/core/credenciais.py:313` |
| Sem código | Conta ativa sem `ContaEquipe`. A bloqueada sem código aparece apenas na seleção Bloqueadas | `app/core/views_contas_setores.py:134`, `:273` |
| Cinco quadros | Uma conta com código pertence ao quadro de seu setor gravado | `app/colaboradores/models.py:755` |
| Pessoa desligada | Titular vivo cuja situação é desligado | `app/colaboradores/services/desligamento.py:29` |
| Cobrindo | Cobertura vigente sobre a ligação viva | `app/colaboradores/queries.py:107` |
| Na virada | Conta interna criada em preparação | `app/core/credenciais.py:313` |
| Alias | Reserva ativa daquela conta | `app/colaboradores/services/contas_setores.py:155` |

**Achado.** Hoje toda conta inativa vira Bloqueada na lista, inclusive a criada para a virada. Nunca ter entrado também ainda não caracteriza Parada. Ambas as condições precisam mudar. Campo bloqueada conserva sua etiqueta no quadro, embora fique fora do contador Bloqueadas. `app/core/views_contas_setores.py:273–281`, aval x_1 (4).

### Uma leitura para a tela

- Aproveitar `_fotografia`: contas, setores, ligações, coberturas, praças e revisão já são carregados juntos. Acrescentar reservas de nomes em lote, inclusive a existência de reserva anterior, e o posto da pessoa. `app/core/views_contas_setores.py:124`, `:332`
- Formar um universo único em memória, aplicar `q` e praça com o filtro universal e depois selecionar a pílula, a faixa e os cinco quadros. `app/core/filtro.py:19–30`, `app/docs/LEIS-UI.md:12`
- A admissibilidade da classificação deve sair da regra do escritor, com os fatos carregados em lote. Chamar `atos_da_conta` para cada linha produz consultas por conta. `app/colaboradores/services/contas_setores.py:202`
- Usar `alias_da_conta` como está na gaveta e nos atos. Na lista, carregar de uma vez o mesmo fato, `NomeReservadoConta.alias_ativo`. `app/colaboradores/services/contas_setores.py:155`, `app/colaboradores/models.py:770`
- A lista de Contas pode deixar de chamar `acesso_hoje` 33 vezes por conta. A comparação fica em Acesso na gaveta, como manda o item (7). Conservar `acesso_hoje` para a gaveta, a sonda e seus testes. `app/core/views_contas_setores.py:192`, `:264`, `:482`
- Busca inline pela porta `qs_colaborador`, com pessoas ativas e livres da espécie correspondente, cargo, posto e limite de oito. Hoje retorna até 50 nomes. `app/core/busca.py:116`, `app/colaboradores/services/estrutura.py:516`, `app/core/views_contas_setores.py:459`, `app/colaboradores/models.py:323`

### Fechamentos obrigatórios

- O tamanho da faixa mais os cinco totais dos quadros fecha com o total visível. Cada conta aparece uma vez. `app/docs/LEIS-UI.md:12`
- O número da pílula fecha com a soma das linhas que ela mostra, considerando busca e praça. As pílulas podem se cruzar entre si. `app/core/views_contas_setores.py:159`, `app/core/filtro.py:19`
- Uma conta com várias praças continua contando uma vez. `app/colaboradores/models.py:785`
- Cada módulo aparece uma vez nos blocos de comparação, totalizando 14. As 33 respostas continuam saindo de `tem_acao`. `app/core/views_contas_setores.py:192`, `:228`, `:251`
- O número de consultas precisa permanecer fixo com mais contas e mais pessoas ligadas. O teste atual isola o custo das consultas internas ao juiz por um mock. A constância real precisa ser provada. `app/core/tests/test_contas_setores_sombra.py:185`

## escritores — itens (5) a (9)

A porta HTTP existente é `Pacao/`. A regra de admissibilidade está em `atos_da_conta`, e a gravação passa pelo escritor de contas. `app/core/views_contas_setores.py:585`, `app/colaboradores/services/contas_setores.py:202`

| Ato | Escritor existente ou necessário |
|---|---|
| Dar código | `classificar_conta`, existente. `app/colaboradores/services/contas_setores.py:316` |
| Converter coletivamente | Falta entrada coletiva no mesmo escritor, reutilizando `_classificar` e `_conversao`. `app/colaboradores/services/contas_setores.py:95`, `:304` |
| Criar | `criar_conta`, existente. `app/colaboradores/services/contas_setores.py:324` |
| Vincular | `definir_pessoa`, ação interna `atribuir`. `app/colaboradores/services/contas_setores.py:415` |
| Trocar | `definir_pessoa`, ação `trocar`. Mesmo período histórico e mesmas travas. `app/colaboradores/services/contas_setores.py:396` |
| Liberar | `definir_pessoa`, ação `liberar`. `app/colaboradores/services/contas_setores.py:415` |
| Praça | `definir_pracas`, existente. `app/colaboradores/services/contas_setores.py:378` |
| Dar alias | `dar_alias`, existente. Falta ligá-lo à tela. `app/colaboradores/services/contas_setores.py:343` |
| Tirar alias | `tirar_alias`, existente. Falta ligá-lo à tela. `app/colaboradores/services/contas_setores.py:368` |
| Redefinir e Exigir | `agir_credencial`, existente. `app/colaboradores/services/contas_setores.py:442` |
| Bloquear e Reativar | `agir_credencial`, inclusive troca obrigatória de titular desligado. `app/colaboradores/services/contas_setores.py:451` |
| Promover e Rebaixar | `agir_credencial`, existente. `app/colaboradores/services/contas_setores.py:467` |
| Cobrir e Encerrar | Portas existentes. `app/colaboradores/services/contas_setores.py:611`, `:635` |

### Revisão, conversão e trilha

O decorador `_ato` abre transação, trava a revisão e grava antes e depois com trilha estrita. Uma falha reverte a gravação. `app/colaboradores/services/contas_setores.py:176–199`

A conversão coletiva deve mostrar a lista de códigos previstos, reler as contas sob a trava, aplicar `_classificar` para todos os alvos admissíveis e registrar o conjunto convertido na mesma transação. A revisão avança uma vez. Nenhuma classificação parcial permanece se houver recusa. `app/colaboradores/services/contas_setores.py:95`, `:183`, `:304`, `app/docs/LEIS.md:65`

### Desfazer

O modelo da casa é buscar a fotografia na trilha, conferir a revisão e executar o inverso. `app/colaboradores/services/contas_setores.py:579`

| Ato original | Ato contrário |
|---|---|
| Vincular | `definir_pessoa`, Liberar |
| Trocar | `definir_pessoa`, Trocar para o titular anterior |
| Liberar | `definir_pessoa`, Vincular o titular anterior |
| Dar alias | `tirar_alias` |
| Tirar alias | `dar_alias`, com a grafia registrada antes |
| Alterar praça | `definir_pracas`, com o conjunto anterior |

Fontes dos atos inversos: `app/colaboradores/services/contas_setores.py:343`, `:368`, `:378`, `:415`.

O servidor recebe a referência ao ato da trilha e a revisão. O inverso passa pela porta original, inclusive suas travas. A confirmação não pode substituir a fotografia registrada. `app/colaboradores/services/contas_setores.py:159`, `:183`, `:579`

**Dois achados.**

- A fotografia atual de `definir_pessoa` não registra se uma cobertura foi encerrada. É necessário obter esse fato na transação original para suprimir Desfazer, inclusive quando a cobertura aberta já chegou à data final. `app/colaboradores/services/contas_setores.py:159`, `app/colaboradores/services/estrutura.py:628`, `app/colaboradores/services/cobertura_setor.py:46`
- Um nome legado convertido pode ter formato que `dar_alias` hoje recusaria ao restaurá-lo. O aval x_1 (2) permite restaurar a reserva própria. A eventual existência desses nomes nas 32 contas está [nao verificado]. O conflito pertence à peça A, pois B recebeu a determinação de reutilizar seus atos como estão. `app/colaboradores/services/contas_setores.py:308`, `:343–364`

Código, criação, senha, bloqueio, reativação e mudança de acesso integral ficam sem Desfazer. A confirmação de Trocar e Liberar deve conservar as condições existentes e as travas de estrutura. `app/colaboradores/services/contas_setores.py:242`, `:396`, `app/colaboradores/services/estrutura.py:583`

### Praça opcional

Alterar `_pracas` para aceitar o conjunto vazio e conservar a validação de cada identificador informado. `_gravar_pracas` já consegue gravar zero praças. O modelo também admite conta sem linha em `ContaPraca`. `app/colaboradores/services/contas_setores.py:132–146`, `app/colaboradores/models.py:785`

A ausência de `pracas` no formulário precisa ter significado explícito em `acao`, pois hoje `None` também representa operação que não informou praça. `app/core/views_contas_setores.py:600`, `app/colaboradores/services/contas_setores.py:427`

## para a obra de trás — itens (6), (8)

A porta compartilhada deve continuar sendo `criar_conta`, recebendo opcionalmente a pessoa do cadastro. O + atual pode criar uma conta vaga. A F3 chama a mesma função com a pessoa escolhida.

Na criação composta, a reserva do nome, a conta, as praças, a credencial e a ligação são gravadas na mesma transação e revisão, reutilizando o escritor de ligação. `app/colaboradores/services/contas_setores.py:183`, `:324`, `:396`, `app/colaboradores/services/estrutura.py:521`

A previsão deve compartilhar o cálculo de `_codigo`. Hoje essa função também adianta `proximo_numero`. Separar o cálculo do próximo código da gravação do avanço permite apresentar a previsão sem consumir o número. Na confirmação, a revisão e a disponibilidade são conferidas novamente sob a trava. `app/colaboradores/services/contas_setores.py:105–129`

Essa extensão deve conservar o único ponto de criação de usuário da equipe declarado no censo de privilégios. `app/core/portas.py:568`

## transições — 26 casos RED

| Caso | Resposta certa pelo aval |
|---|---|
| R01 — JSP04 ativa | Converter em SUP04, com alias JSP04, mesma conta. `app/colaboradores/services/contas_setores.py:95`, `:304` |
| R02 — conversão DP e Gerência | Preservar número obrigatório e gerar GER01 no caso previsto. `app/colaboradores/services/contas_setores.py:95` |
| R03 — conta do próprio dono | Fica fora da conversão, com motivo visível. `app/core/credenciais.py:287` |
| R04 — conta protegida ou login pessoal | Aparece ao fim da faixa com motivo, sem ação de dar código. `app/colaboradores/services/contas_setores.py:202` |
| R05 — recusa no meio da conversão | Zero contas convertidas, reservas e revisão conservadas. `app/colaboradores/services/contas_setores.py:183` |
| R06 — código obrigatório ocupado | Recusa integral. `app/colaboradores/services/contas_setores.py:105` |
| R07 — classificação por clique | Confirmação antes de gravar o código definitivo. `app/colaboradores/services/contas_setores.py:316` |
| R08 — classificação por arraste | Mesmo ato e confirmação de R07. Campo recusa classificação de conta existente. `app/colaboradores/services/contas_setores.py:86` |
| R09 — + interno | Cria próximo código, provisória exibida uma vez e etiqueta Na virada. `app/colaboradores/services/contas_setores.py:324`, `app/core/credenciais.py:313` |
| R10 — + Campo | Conta de Campo, sem senha e sem alias. O vínculo com pessoa do cadastro habilita Campo. `app/colaboradores/services/estrutura.py:521`, `app/core/credenciais.py:345` |
| R11 — criar ou classificar sem praça | Sucesso. Aval x_1 (8), alteração em `app/colaboradores/services/contas_setores.py:132` |
| R12 — retirar última praça | Sucesso e possibilidade de Desfazer. Aval x_1 (8), `app/colaboradores/services/contas_setores.py:378` |
| R13 — procurar e vincular | Até oito resultados elegíveis, com cargo e posto. Aval x_1 (6), `app/core/views_contas_setores.py:459` |
| R14 — De fora em conta interna | Usa o nome digitado. `app/colaboradores/services/estrutura.py:545` |
| R15 — De fora em Campo | Ação ausente e recusa do escritor. `app/colaboradores/services/estrutura.py:552` |
| R16 — pessoa já ligada à mesma espécie | Recusa. `app/colaboradores/services/estrutura.py:568` |
| R17 — pessoa com interna e Campo | As duas ligações convivem. `app/colaboradores/services/estrutura.py:568` |
| R18 — trocar ou liberar Campo com posto | Recusa com motivo. `app/colaboradores/services/estrutura.py:583` |
| R19 — revisão velha | Recusa para atualizar a tela, sem perda de alteração. `app/colaboradores/services/contas_setores.py:189` |
| R20 — pessoa saiu depois do ato | Desfazer recusa. `app/colaboradores/services/estrutura.py:521`, aval x_1 (9) |
| R21 — ato encerrou cobertura | Aviso sem Desfazer. `app/colaboradores/services/estrutura.py:628`, aval x_1 (9) |
| R22 — alias dado, retirado e restaurado | Usa os mesmos escritores, conserva revisão e reserva própria. `app/colaboradores/services/contas_setores.py:343`, `:368` |
| R23 — clique duplo | Uma gravação e uma revisão. Segundo pedido obsoleto recusado. `app/colaboradores/services/contas_setores.py:183`, `app/docs/LEIS-UI.md:56` |
| R24 — pílulas | Conta nunca usada é Parada, preparação e Campo saem das duas pílulas determinadas pelo aval. `app/core/views_contas_setores.py:264`, aval x_1 (4) |
| R25 — 375 px | Quadros, busca, confirmação e gaveta sem rolagem lateral. `app/core/tests/test_smoke_contas_setores.py:141`, aval x_1 (11) |
| R26 — duas cascas | Percurso completo em `base.html` e `base_app.html`, também em 1920 e 1366 px. `app/core/tests/test_smoke_contas_setores.py:141`, aval x_1 Pronto |

## restos — itens (4), (7), (10), (11)

- Tabela antiga, cabeçalhos, barra de quadrinhos, legenda, coluna de acesso pelo nome antigo e textos repetidos de praça. `app/templates/core/config/_contas_setores_contas.html:1–44`
- Busca de 50 opções, campo separado para nome externo e todos os formulários empilhados. `app/core/views_contas_setores.py:459`, `app/templates/core/config/_contas_setores_conta.html:24–53`
- `GRUPOS` antigos, seletor de setor, estados visíveis, `linha.antigo` e lógica de comparação da lista. Verificar os consumidores antes de retirar `_resumo`, `ganha`, `perde` e `_codigo_novo`. `_codigo_novo` também é usado em Atividades. `app/core/views_contas_setores.py:33`, `:149`, `:251`, `:379`
- CSS de tabela que só atende Contas, lembrando que Atividades ainda usa tabela. `app/templates/core/config/contas_setores.html:8–34`
- Frases “Só deste setor” e “Configuração para a virada” nos cartões e gaveta de módulo. `app/core/views_contas_setores.py:321`, `app/templates/core/config/_contas_setores_setores.html:2`, `app/templates/core/config/_contas_setores_modulo.html:8`
- Ajustar a etiqueta do alto para informar que os setores ainda não mudam o acesso. `app/templates/core/confi

[truncado em 20000 de 27922 caracteres]

## 29/12 23:18 · sessao 7215b8454002 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes e suíte | onde: app/templates/folha/gestao.html:194

**Cura entregue na cópia.** A falha da releitura substitui a lista antiga pela frase aprovada e preserva a guarda da gaveta aberta. `app/templates/folha/gestao.html:191`

O teste cobre a segunda geração, HTTP 503, falha de transporte, ausência da lista antiga e os dois downloads. `app/folha/tests/test_smoke_gestao_folha.py:1233,1474`

**Teto medido pelo `git diff --numstat` da fatia**

| Categoria | Antes | Depois | Teto |
|---|---:|---:|---:|
| Produto | 198 | 201 | 220 |
| Testes | 350 | 350 | 350 | [nao verificado]

Compactei linhas já introduzidas pela fatia para acomodar as novas conferências.

**Defeitos a plantar**

1. `app/templates/folha/gestao.html:194`
   - Literal: `if (corpo.contains(form) &&`
   - Troca: `if (html && corpo.contains(form) &&`
   - Queda esperada na conferência da ausência do histórico antigo. `app/folha/tests/test_smoke_gestao_folha.py:1244`

2. `app/templates/folha/gestao.html:193`
   - Literal: `.then(r => r.ok ? r.text() : '').catch(() => '');`
   - Troca: `.then(r => r.ok ? r.text() : '');`
   - Queda esperada na conferência de geração sem erro de download, no caso de falha de transporte. `app/folha/tests/test_smoke_gestao_folha.py:1243`

`git diff --check` passou. RED, mutantes e suíte [nao verificado], reservados à sessão conforme solicitado. [nao verificado]

## 29/12 23:14 · sessao 772ab2205d4b · O280 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/tests/test_medida_turno_do_par.py:316

## Entrega

Diff na cópia, restrito aos quatro arquivos autorizados.

- Censo estático medido em **45 derivações de dia, 9 pareadores e 55 funções na composição do juiz**. Composição, registros, contagens e classificação conferem integralmente. `app/core/tests/test_medida_turno_do_par.py:140`
- As cinco derivações foram retiradas da porta, que passou a ler o mapa do juiz. `app/ponto/calculador/dia_e_pares.py:26`
- Os casos anteriores foram preservados e dez casos foram acrescentados à tabela da lei. `app/ponto/tests/test_o280_bateria_da_lei.py:6516`
- O caso de origem continua exigindo 654 minutos no dia 20. `app/ponto/tests/test_o280_bateria_da_lei.py:6488`

## Teto acumulado

Medido por `git diff --numstat 67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 219 | 220 |
| Teste | 160 | 160 | [nao verificado]

`git diff --check` passou. Suíte, execução dos casos, lint, tipos e plantio dos mutantes ficam **[não verificado]**, conforme o rito da sessão. [nao verificado]

## Ramos de x_3 e defeitos finais a plantar

Todas as quedas abaixo são esperadas por leitura do código **[não verificado]**. Os casos pertencem a `V3DiaEParesTest.test_casos_da_lei`.

| Ramo de x_3 | Caso que deve derrubá-lo | Trecho literal e troca |
|---|---|---|
| a | saiu | Guarda redundante retirada de `_ivm_de`. `app/ponto/turnos.py:1233` |
| b | 22 partido eco | `borda_ata = borda_ata or (intra_max_s == 0 and _pa_b in ('E', 'S'))` → `pass`. `app/ponto/turnos.py:1322` |
| c | 21 borda sem ata | `_sem_marcos = not _ivm_de(b) and not _bm_de(b) and intra_max_s > 0` → `pass`. `app/ponto/turnos.py:1321` |
| c2 | 11 partido | `intra_max_s = getattr(papel_por_minuto, 'separadores', {}).get(dia_ref, intra_max_s)` → `pass`. `app/ponto/turnos.py:1320` |
| d | 08 vao zero | Retirar `and (not jornada_v3 or volta.timestamp > b.timestamp)`. `app/ponto/turnos.py:1352` |
| e | 11 partido | `if jornada_v3 and (borda_ata or intra_max_s == 0):` → `if False:`. `app/ponto/turnos.py:1359` |
| f | 23 pausa fora | `((not _iv and _ivm_b) or (jornada_v3 and _iv))` → `(not _iv and _ivm_b)`. `app/ponto/turnos.py:1382` |
| g | 23 pausa fora | Retirar `(jornada_v3 and _iv) or` da condição de fechamento. `app/ponto/turnos.py:1385` |
| h | 22 partido eco | Retirar `and not (jornada_v3 and borda_ata)` da guarda do eco. `app/ponto/turnos.py:1431` |
| i | 24 volta ou entrada | Retirar `and not (jornada_v3 and borda_ata)` da guarda S163. `app/ponto/turnos.py:1442` |
| j | 25 teto previsto | Retirar `None if jornada_v3 else` da atribuição de `_m_fecho`. `app/ponto/turnos.py:1464` |
| k | saiu | A guarda L-084 voltou à condição original, recebendo os marcos somente quando aplicáveis. `app/ponto/turnos.py:1464` |
| l | saiu | Guarda retirada do caminho de pausa deslocada com `_ivm` global. `app/ponto/turnos.py:1501` |
| m | 11 partido recusa | `if intra_max_s or jornada_v3 else ()` → `if intra_max_s else ()`. `app/ponto/turnos.py:1537` |
| n | 12 plantao | `cont_max_s = ENVELOPE_FECHO_SEGUNDOS` → `pass`. `app/ponto/turnos.py:1220` |
| o | 26 fecho seguinte | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1534` |
| p | 27 fecho na pausa | Retirar `, absoluto=jornada_v3`. `app/ponto/turnos.py:1535` |
| q | 13 duvida | Substituir a condição iniciada por `if separadores_v3 is not None and (r.get('nao_sei')` por `if False:`. `app/ponto/turnos.py:1680` |
| r | 28 luz sem marca | `if separadores_v3 is not None and _reiv and not r.get('desalinhado'):` → `if False:`. `app/ponto/turnos.py:1706` |
| s | 29 entrada aberta | `if separadores_v3 is not None and r.get('entrada'):` → `if False:`. `app/ponto/turnos.py:1734` |
| t | 11 partido | `intra_max_s = separadores_v3.get(_d, TETO_PAUSA_SEGUNDOS)` → `pass`. `app/ponto/turnos.py:1786` |
| w | 11 partido | `if intra_max_s == 0: continue` → eliminar essa guarda. `app/ponto/turnos.py:1865` |
| x | 14 ata invertida | Retirar `('X' if _pa_b == 'Xi' else _pa_b) or` da atribuição de `t`. `app/ponto/turnos.py:1415` |
| y | 09 marco sem ata | `prova = orfas.ocupantes.get(0, (None,))[0] == e` → `prova = False`. `app/ponto/calculador/dia_e_pares.py:63` |
| z | 16 sem vinculo | `r.pendencias.append((dia, 'sem vinculo'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:78` |
| z2 | 19 aviso | `r.pendencias.append((dia, 'previsto mais 4h excedido'))` → `pass`. `app/ponto/calculador/dia_e_pares.py:84` |
| z3 | 23 pausa fora | `r.pendencias.append((dia, 'marca sem par', b.pk))` → `pass`. `app/ponto/calculador/dia_e_pares.py:100` |
| z4 | 01 origem | `copy(b) for b in` → `b for b in`. `app/ponto/calculador/dia_e_pares.py:18` |

## Mutantes adicionais da catraca

- **Composição:** restaurar `montar = partial(_mk, absoluto=True) if jornada_v3 else _mk` e substituir todas as chamadas diretas de `_mk` dentro de `parear_turnos` pelas indiretas. Deve cair a composição registrada. `app/ponto/turnos.py:1386`
- **Dia da ata:** `out.dias.update((_m, _d) for _m in _luzes | set(_orfas))` → `pass`. Caso 11 partido recusa. `app/ponto/turnos.py:1864`
- **Geometria sem ata:** `dia = novo if minuto in papel.dias_da_ata else dia` → `dia = novo`. Caso 30 vespera sem ata. `app/ponto/calculador/dia_e_pares.py:53`
- **Meia-noite:** substituir a chamada de `_mk` por `r.blocos.append(t._replace(data_turno=dia))`. Caso 20 competencia. `app/ponto/calculador/dia_e_pares.py:75`
- **Classificação:** apagar a entrada `ponto/calculador/dia_e_pares.py::dia_e_pares_dos_juizes`. Deve cair `test_a_classificar_publicado_sem_entrar_como_criterio_amplo`. `app/core/tests/test_medida_turno_do_par.py:316`

Plantio e confirmação das cinco quedas adicionais **[não verificado]**.

## 29/12 23:14 · sessao 9e43e60dffe0 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · leitura · origem=Code

RESUMO: achado | rotas 15 | casos 24 | proximo: RED sobre a peca B das contas | onde: app/templates/core/partials/_supervisores_script.html:160

A cópia já contém os dois escritores necessários. Os pontos principais são a montagem dos três quadros, a fila de cliques, a criação atômica da conta com a pessoa e a atualização do Dia a dia. `app/core/views_supervisao_campo.py:180`, `app/colaboradores/services/contas_setores.py:178`, `app/docs/BACKLOG.md:3086`.

O dado fornecido informa 216 postos ativos, cinco com dono e, por diferença, 211 sem supervisor. Quantidade de supervisores, pessoas por posto, contas bloqueadas e latência em produção [nao verificado].

A leitura foi somente leitura. A identificação do hash pelo Git não foi possível porque a cópia não contém o repositório Git [nao verificado].

## mapa

| Item do aval | Já existe | Muda ou falta | Onde |
|---|---|---|---|
| 1. Supervisores | Nome, código, carga, motivo, última atividade e Soltar. | Seleção inicial, barra proporcional, seta para gaveta. Retirar atividade e Soltar da linha. | `app/templates/core/partials/_supervisores_linha.html:2` |
| 2. Postos dele | Agrupamento e carga dentro da gaveta. | Restaurar quadro central com x, totais e motivo. | `app/templates/core/partials/_supervisor_gaveta.html:14` |
| 3. Postos | Praça, pesquisa, três lados, Com gente e marcação. | Dois lados, + individual, Vincular N, busca nos dois quadros, empresa pesquisável e vazios no fim. | `app/templates/core/partials/_supervisores_quadros.html:38`, `app/core/views_supervisao_campo.py:33` |
| 4. Arrastar | Posto ou praça para supervisor. | Acrescentar quadro central e direito como destinos. Botões equivalentes. | `app/templates/core/partials/_supervisores_script.html:395` |
| 5. Posto | Gaveta compartilhada com Cadastro de postos. | Manter abertura e permissões. Retirar turno das linhas da página. | `app/templates/core/partials/_supervisores_moldes_postos.html:4` |
| 6. Rapidez | POST seguido de releitura integral bloqueante. | Fila ordenada e movimento local após confirmação. | `app/templates/core/partials/_supervisores_script.html:160` |
| 7. Confirmação | Diálogo de Soltar, aviso, ato e Desfazer. | Aplicar confirmação da casa aos lotes acima de 20. | `app/templates/core/partials/_supervisores_script.html:332` |
| 8. Habilitar | + abre Contas e setores. Escritores de criação, atribuição e reativação existem. | Busca local, previsão do código, revisão e criação com pessoa na mesma transação. | `app/templates/core/partials/_supervisores_quadros.html:28`, `app/colaboradores/services/contas_setores.py:315` |
| 9. Só vê | Portas já perguntam permissões de leitura e edição. | Condicionar controles e arraste à edição. | `app/core/views_painel_campo.py:90`, `app/core/views_supervisao_campo.py:184` |
| 10. Gaveta | Identificação, postos, Dar postos, atividade, PDF e Soltar. | Retirar os dois blocos de postos, renomear Passar e curar a atualização da atividade. | `app/templates/core/partials/_supervisor_gaveta.html:1`, `app/docs/BACKLOG.md:3086` |
| 11. Barra | Supervisores, Postos sem supervisor e Histórico. | Sem acesso e atalho Contas exclusivo do superusuário. | `app/core/views_painel_campo.py:49` |
| 12. Aparência | Barra, botões, cartões, gaveta e grade de dois quadros. | Três colunas no computador, uma em 375 px e barra proporcional. | `app/templates/core/partials/_supervisores_quadros.html:9` |

## rotas

Contagem de 15 entradas, incluindo os parâmetros antigos e os caminhos que abrem gavetas.

| Nº | Entrada atual | Destino pela F3 | Onde |
|---:|---|---|---|
| 1 | `/gestao-de-campo/` | Três quadros, Sem supervisor e seleção inicial. | `app/core/urls.py:58` |
| 2 | Atalho do painel, `?next=/` | Mesma página, conservando Voltar. | `app/colaboradores/views.py:2892` |
| 3 | Configurações → Supervisão de campo | Quadro Supervisores. | `app/templates/core/config/hub.html:16` |
| 4 | `/configuracoes/supervisao-campo/` | Redirecionamento para Supervisores, com a casca original. | `app/core/views_supervisao_campo.py:78` |
| 5 | `?aba=postos` | Quadro direito. | `app/templates/core/partials/_supervisores_script.html:721` |
| 6 | `?estado=sem` | Sem supervisor. | `app/core/views_painel_campo.py:124` |
| 7 | `?estado=com` | De outro. | `app/core/views_painel_campo.py:124` |
| 8 | `?posto=...` ou `?q=...` | Busca de postos nos quadros central e direito. | `app/core/views_painel_campo.py:95` |
| 9 | `?praca=...` | Praça nos dois quadros de postos. | `app/core/views_painel_campo.py:113` |
| 10 | `?aba=historico&dia=...&q=...` | Página com Histórico já aberto. | `app/core/views_painel_campo.py:103` |
| 11 | `?aba=historico&parcial=1` | Conteúdo da gaveta Histórico. | `app/core/views_painel_campo.py:99` |
| 12 | `/gestao-de-campo/supervisor/<pk>/` | Gaveta resumida, com Dia a dia e Passar. | `app/core/urls.py:59` |
| 13 | `/gestao-de-campo/<tipo>/<pk>/` | Dia a dia, preservando `dia_lista`, `q_lista` e volta ao Histórico. | `app/core/views_painel_campo.py:177` |
| 14 | `/gestao-de-campo/<tipo>/<pk>/pdf/` | PDF do Dia a dia. | `app/core/urls.py:61` |
| 15 | `/colaboradores/postos/<pk>/painel/` | Gaveta atual do posto, aberta pelo nome em qualquer quadro. | `app/colaboradores/urls.py:40` |

Conservar `app=1`, inclusive nos atalhos. A barra Supervisores leva à esquerda, Sem acesso leva aos supervisores impedidos e Postos sem supervisor limpa os filtros e abre o lado correspondente. `app/core/views_painel_campo.py:34`, `app/templates/core/partials/_supervisores_script.html:700`.

O novo atalho Contas aproveita `/configuracoes/contas-setores/?setor=CAMPO`, cujo destino será o quadro Campo da peça B. O endereço já é usado pelo + Supervisor. `app/templates/core/partials/_supervisores_quadros.html:28`.

## leitores

| Número | Fonte atual | Onde |
|---|---|---|
| Postos | `Posto.objects.filter(ativo=True)`, com empresa, praça e município. | `app/core/views_supervisao_campo.py:19` |
| Donos | `donos_dos_postos`, lendo os vínculos ativos em lote. | `app/colaboradores/services/estrutura.py:227` |
| Pessoas | `gaveta_posto.equipes`, colaboradores ativos pelo posto do cadastro. | `app/colaboradores/services/gaveta_posto.py:28` |
| Carga do supervisor | Soma dos postos e das respectivas equipes. | `app/core/views_supervisao_campo.py:51` |
| Sem supervisor | Postos cuja leitura de dono devolve vazio. | `app/core/views_painel_campo.py:127` |
| De outro | Hoje abrange todos os postos com dono. Na F3 exclui os do escolhido. | `app/templates/core/partials/_supervisores_script.html:31` |
| Sem acesso | Ligação de campo inexistente ou conta ligada bloqueada, dentro do universo de supervisores. | `app/colaboradores/services/estrutura.py:437` |
| Última atividade | `ultima_atividade`, maior instante das trilhas durante os períodos de ligação da pessoa. | `app/core/atos_de_gestao.py:725` |

**Leitura proposta pelo item (3)**

Uma chamada de `postos_com_equipe()` e uma de `supervisores()` alimentam a página. O navegador já recebe todos os postos num molde único. Acrescentar os três destinos de apresentação sobre esse mesmo conjunto. `app/core/views_painel_campo.py:108`, `app/templates/core/partials/_supervisores_moldes_postos.html:1`.

A propriedade a provar é:

`Sem supervisor + Postos dele + De outro = universo de postos ativos`

Com busca ou praça, a mesma igualdade vale para o universo encontrado. Os totais gerais da barra e as cargas da esquerda continuam usando o universo completo. A barra proporcional usa pessoas do supervisor divididas pela maior carga, com tratamento do total zero. `app/docs/LEIS-UI.md:12`, `app/core/views_supervisao_campo.py:51`.

A leitura de última atividade pode sair da página inicial e permanecer na gaveta, onde já existe. `app/core/views_painel_campo.py:110`, `app/core/views_painel_campo.py:168`.

Há teste de consultas constantes por posto e supervisor, com teto de 16 consultas para a leitura medida nele. Quantidade após a F3 [nao verificado]. `app/core/tests/test_supervisao_campo.py:409`, `app/core/tests/test_supervisao_campo.py:437`.

## escritores

### Postos

O escritor único efetivo é `_gravar_supervisao`, chamado por `_executar_supervisao`. Ele concentra atualização e criação de `PostoSupervisor`, dentro da transação. `app/colaboradores/services/estrutura.py:269`, `app/colaboradores/services/estrutura.py:347`.

| Ato | Porta atual | Função |
|---|---|---|
| Dar ou transferir | `supervisao_campo_por` | `por_postos_supervisor` |
| Tirar | `supervisao_campo_tirar` | `tirar_posto_supervisor` |
| Passar todos | `supervisao_campo_desligar` | `_soltar`, que chama dar ou tirar |
| Desfazer | `supervisao_campo_desfazer` | `desfazer_supervisao` |

As quatro portas passam por `gravar`, que recebe os donos vistos e devolve aviso, identificador do ato ou recusa 409. `app/core/views_supervisao_campo.py:115`, `app/core/views_supervisao_campo.py:138`, `app/core/views_supervisao_campo.py:175`.

A trava dos postos vem antes da trava das ligações. O escritor confere o destinatário e os donos vistos, grava o lote inteiro e deixa uma linha de trilha por posto. `app/colaboradores/services/estrutura.py:291`, `app/colaboradores/services/estrutura.py:390`.

### Contas

| Ato | Escritor existente | Onde |
|---|---|---|
| Criar | `criar_conta` | `app/colaboradores/services/contas_setores.py:315` |
| Atribuir, trocar, liberar | `definir_pessoa` → `_definir_pessoa` | `app/colaboradores/services/contas_setores.py:352` |
| Bloquear e reativar | `agir_credencial` | `app/colaboradores/services/contas_setores.py:398` |
| Revisão e trilha | `_ato` → `_trilhar_ato` | `app/colaboradores/services/contas_setores.py:171` |

O ponto de entrada recomendado para o ato novo é ampliar `criar_conta`, aproveitando `_definir_pessoa` antes da fotografia final e dentro do mesmo `_ato`. A falha na vinculação deve reverter a conta, o código, a reserva e a sequência. `app/colaboradores/services/contas_setores.py:178`, `app/colaboradores/services/contas_setores.py:315`.

A previsão do próximo código precisa compartilhar a escolha feita por `_codigo`, sem avançar `proximo_numero`. Na confirmação, reler sob a trava, comparar revisão, código esperado e pessoa. Hoje `_codigo` já avança a sequência. `app/colaboradores/services/contas_setores.py:105`, `app/colaboradores/services/contas_setores.py:128`.

Reativação usa o código da conta bloqueada, conferindo a mesma ligação. A reativação de conta Campo já é sem senha. `app/colaboradores/services/contas_setores.py:252`, `app/colaboradores/services/contas_setores.py:269`.

## quem pode

| Porta | Permissão atual | Recusa atual |
|---|---|---|
| Página | `ver_gestao_de_campo` | Redirecionamento ao Painel. `app/core/views_painel_campo.py:90` |
| Gaveta supervisor | `ver_gestao_de_campo` | 403. `app/core/views_painel_campo.py:158` |
| Histórico, Dia a dia, PDF | `ver_gestao_de_campo` | Redirecionamento ao Painel. `app/core/views_painel_campo.py:177` |
| Lista de destinatários | `editar_gestao_de_campo` | 403. `app/core/views_supervisao_campo.py:97` |
| Dar, tirar, passar, desfazer | `editar_gestao_de_campo` | 403 por permissão, 409 por recusa do ato. `app/core/views_supervisao_campo.py:184` |
| Contas, busca de pessoas, configuração | Superusuário ativo | 404 na porta HTTP. `app/core/views_contas_setores.py:104` |
| Escritor das contas | Superusuário ativo | “Somente superusuário ativo pode configurar contas.” `app/colaboradores/services/contas_setores.py:182` |
| Gaveta do posto | `ver_postos` e `ver_cadastro` | Redirecionamento ou 404, respectivamente. `app/colaboradores/views.py:733` |

Hoje as permissões de ver e editar Gestão de campo são ambas equivalentes a `gerir_usuarios`. A F3 deve perguntar cada ação separadamente, preparando a distinção do item (9) sem mudar o juiz. `app/colaboradores/mixins.py:330`.

A frase existente para quem pode gerir postos mas não configurar contas é “O acesso de campo se dá em Contas e setores.” `app/templates/core/partials/_supervisores_quadros.html:28`.

## contrato de entrada

| Entrada | Regra |
|---|---|
| Supervisor listado | Tem conta Campo ativa ligada ou é dono de posto. `app/core/views_supervisao_campo.py:51` |
| Conta interna | Sozinha, não produz supervisor Campo. `app/core/views_supervisao_campo.py:61` |
| Bloqueado sem posto | Fora do quadro geral atual, disponível pela nova busca de habilitação. `app/core/views_supervisao_campo.py:63` |
| Busca de supervisor | Reusar `qs_colaborador` por nome sem acento ou CPF. Resultado com identificador e nome, sem expor CPF. `app/core/busca.py:116` |
| Elegíveis à criação | Pessoas ativas sem ligação Campo viva. A ligação interna pode coexistir. `app/colaboradores/services/estrutura.py:516` |
| Elegíveis à reativação | Pessoas ativas com ligação Campo bloqueada. A busca atual de pessoas livres não as inclui. `app/core/views_contas_setores.py:459` |
| Pessoa de fora | Recusada para Campo. `app/colaboradores/services/estrutura.py:548` |
| Busca de posto | Nome, praça, supervisor e nome de integrante da equipe. Acrescentar empresa para o caso de origem. `app/core/views_supervisao_campo.py:33` |
| Praça | Identificador existente no conjunto de postos ativos. Filtro cumulativo com busca. `app/core/views_painel_campo.py:113` |
| Posto inativo | Fora da página. Se inativado depois da leitura, o ato recusa. `app/colaboradores/services/estrutura.py:294` |
| Posto sem pessoa | Entra na contagem, com zero pessoas, no fim da praça e apagado. `app/core/tests/test_supervisao_campo.py:142` |
| Férias e afastamento | Exibir a situação e impedir Habilitar pelo item (8), consultando a autoridade de situação em lote. `app/colaboradores/services/situacao_exibida.py:53` |
| Desligado | Não aparece como dono efetivo. Se aparecer pela ligação, motivo de desligamento, sem Habilitar. `app/colaboradores/services/estrutura.py:227` |
| Supervisor sem conta | Conserva os postos visíveis, pode perdê-los e recebe a indicação Sem acesso de campo. `app/colaboradores/services/estrutura.py:449` |
| Supervisor bloqueado | Conserva os postos, com Acesso bloqueado. `app/colaboradores/services/estrutura.py:451` |

**Atenção ao item (8)**. O motivo atual verifica primeiro a conta e depois a situação bruta. Para Habilitar, aplicar a precedência expressa no aval e reler a situação pela autoridade existente, também no ato de confirmação. A porta de atribuição de postos conserva seu contrato atual. `app/colaboradores/services/estrutura.py:437`, `app/colaboradores/services/situacao_exibida.py:66`.

## transicoes

24 casos RED propostos pelo aval.

| Nº | Caso a provocar | Resposta certa | Onde |
|---:|---|---|---|
| 1 | Origem com três supervisores. Selecionar o terceiro, dono sem acesso. | Mostrar motivo, + apagados e Habilitar para superusuário. | `app/core/views_supervisao_campo.py:51` |
| 2 | Habilitar sem conta, confirmar código e pessoa. | Conta Campo seguinte e ligação nascem juntas. | `app/colaboradores/services/contas_setores.py:315` |
| 3 | Apertar + de um posto solto. | Passa ao meio após sucesso do servidor, com totais certos. | `app/core/views_supervisao_campo.py:138` |
| 4 | Buscar cliente com quatro postos. | Quatro achados distribuídos pelos quadros e Vincular 4 no lado correspondente. | `app/core/views_supervisao_campo.py:33` |
| 5 | Vincular N. | Move exatamente os N postos apresentados naquele lado. | `app/colaboradores/services/estrutura.py:245` |
| 6 | Apertar x no meio. | Posto fica sem supervisor, com números atualizados. | `app/core/views_supervisao_campo.py:145` |
| 7 | Arrastar posto para linha de supervisor. | Mesmo ato do +, com dono esperado. | `app/templates/core/partials/_supervisores_script.html:406` |
| 8 | Arrastar praça para outro supervisor. | Todos os postos do recorte da praça mudam num ato só. | `app/colaboradores/services/estrutura.py:245` |
| 9 | Arrastar posto para quadro central. | Atribui ao escolhido. | `app/core/views_supervisao_campo.py:138` |
| 10 | Arrastar posto próprio para a direita. | Tira o supervisor. | `app/core/views_supervisao_campo.py:145` |
| 11 | Desfazer. | Restaura os donos anteriores se o ato ainda for o último e os donos puderem receber conforme a regra de hoje. | `app/colaboradores/services/estrutura.py:326` |
| 12 | Lote de 21 postos. | Confirmação da casa, com quantidade e destinatário. Cancelar conserva tudo. | `app/templates/core/_dialogo.html:172` |
| 13 | Três + seguidos com a rede lenta. | Três POST ordenados e três postos movidos. | `app/templates/core/partials/_supervisores_script.html:160` |
| 14 | Dois usuários disputam o mesmo posto. | O primeiro ato vence. O segundo recusa pelo dono visto. | `app/colaboradores/services/estrutura.py:320` |
| 15 | Configuração de contas muda após a pergunta. | Recusa de revisão, nova pergunta com código atualizado. | `app/colaboradores/services/contas_setores.py:184` |
| 16 | Habilitar bloqueado. | Reativa a mesma conta e mantém a pessoa. | `app/colaboradores/services/contas_setores.py:398` |
| 17 | Gestor editor sem ser superusuário. | Pode mover postos conforme sua permissão. Não configura conta. | `app/core/views_supervisao_campo.py:184`, `app/core/views_contas_setores.py:113` |
| 18 | Usuário exclusivamente leitor. | Nenhum controle de gravação ou arraste, POST recusado. | `app/core/views_supervisao_campo.py:184` |
| 19 | Busca zera o lado aberto, outro tem achados. | Abre automaticamente o outro lado. | `app/templates/core/partials/_supervisores_script.html:27` |
| 20 | Posto ativo sem ninguém. | Continua contado e disponível, com zero pessoas no fim da praça. | `app/core/tests/test_supervisao_campo.py:142` |
| 21 | Pessoa de férias, afastada ou desligada. | Situação explícita e ausência de Habilitar, independentemente da conta. | `app/colaboradores/services/situacao_exibida.py:66` |
| 22 | Passar todos, simultaneamente alguém ganha outro posto. | Recusa integral, preservando a situação do servidor. | `app/core/views_supervisao_campo.py:157` |
| 23 | Transferir, abrir gaveta, trocar dia duas vezes e gravar novamente. | Dia a dia escolhido atualizado, com todos os atos daquele dia. | `app/docs/RELATO.md:138` |
| 24 | POST confirmado, releitura falha ou chega atrasada. | Aviso distingue gravação de falha de leitura. Resposta antiga não desfaz movimento confirmado. | `app/templates/core/partials/_supervisores_script.html:185` |

Recusas existentes que os RED devem conservar:

- “Um posto mudou de supervisor depois que a tela abriu; nada mudou. Confira os postos novamente.” `app/colaboradores/services/estrutura.py:223`.
- “Este posto ja mudou de novo; nada foi desfeito”. `app/colaboradores/services/estrutura.py:222`.
- “A configuração mudou. Por favor, atualize a tela e tente novamente.” `app/colaboradores/services/contas_setores.py:185`.
- “Um posto não está mais ativo.” `app/colaboradores/services/estrutura.py:296`.

## rapido

**Achado confirmado pela leitura.** Atualmente `gravar()` retorna imediatamente quando outra gravação está em curso e torna toda a unidade `inert`. O posto somente muda visualmente depois da releitura integral. `app/templates/core/partials/_supervisores_script.html:160`.

| Caminho atual | Idas ao servidor |
|---|---:|
| Dar, tirar ou desfazer na página | 2, POST e GET da página. |
| Alteração na gaveta do supervisor | Até 3, incluindo GET da gaveta. |
| Escolher outro lado ou buscar postos | 0, operação local. |

`app/templates/core/partials/_supervisores_script.html:173`, `app/templates/core/partials/_supervisores_script.html:205`, `app/templates/core/partials/_supervisores_script.html:236`, `app/templates/core/partials/_supervisores_script.html:27`.

Proposta para o item (6):

1. Registrar cada clique com os postos, donos vistos e destinatário daquele instante.
2. Enviar os POST em sequência.
3. No sucesso, alterar o molde local dos postos atingidos e redesenhar os três quadros e a barra.
4. Reutilizar `reler()` em segundo plano, aplicando apenas a leitura que continua válida diante dos atos confirmados.
5. Desfazer usa o identificador devolvido pelo servidor. Uma recusa ou falha de comunicação exige recon

[truncado em 20000 de 33167 caracteres]

## 29/12 23:11 · sessao 0dc414cd49f1 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: conferir RED-CERTO e tratar testes históricos de migration | onde: app/colaboradores/tests/test_contas_setores_migration.py:25

## Entrega da peça A

Implementada na cópia indicada.

- Entrada por código ou alias centralizada em `ModelBackend.authenticate`. `app/core/signals.py:101`
- Atos `dar_alias` e `tirar_alias`, com revisão, reserva e trilha. `app/colaboradores/services/contas_setores.py:343`
- Migration 0065 com semeadura, restrições e recusa de divergência identificada pelo número da conta. `app/colaboradores/migrations/0065_alias_da_conta.py:4`
- Admin recusa alteração do username de conta classificada. `app/core/admin.py:119`

### Teto

| Classe | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 128 | 150 |
| Teste | 299 | 300 | [nao verificado]

Contagem pelo `git diff --numstat` da base, acrescida das 38 linhas da migration nova, ainda não rastreada.

## Achados para a sessão

- A limpeza de um teste existente restaura somente até a migration 0064. Precisa acompanhar a nova migration. `app/colaboradores/tests/test_contas_setores_migration.py:25`
- Outro teste autentica enquanto o schema está na versão 0063, quando ainda inexiste `alias_ativo`. Precisa exercitar o backend histórico naquele passo. `app/colaboradores/tests/test_contas_setores_catalogo.py:460`
- A exceção de entrada sem consulta para onze algarismos impede revogar um alias legado cujo username tenha essa forma. Existe cadastro de teste dessa espécie. A ocorrência em produção permanece [nao verificado]. `app/core/signals.py:102`, `app/colaboradores/tests/test_contas_setores_escritor.py:136`

Os dois testes históricos estão fora da lista autorizada. [nao verificado]

### D-7 — outras portas

| Porta | Alcance |
|---|---|
| `app/core/views_usuarios.py:311` | Cria usuário novo. |
| `app/colaboradores/views.py:1441` | Cria usuário pessoal novo. |
| `app/colaboradores/views.py:1633` | Pode alterar uma conta classificada se ela estiver também associada diretamente a `Colaborador.usuario`. A classificação regular recusa essa associação. `app/core/credenciais.py:324` |

O booleano novo dispensa alteração no inventário de máscara, cujo padrão não abrange `alias_ativo`. `bin/sombra_regras_pessoais.py:184`, `bin/sombra_regras_pessoais.py:192`

## 14 defeitos a plantar

| Nº | Trecho literal e mutação | RED esperado |
|---:|---|---|
| 1 | `if username is not None and password is not None:` → acrescentar `request is None and`. `app/core/signals.py:119` | `test_admin`, `app/api/tests/test_login_campos.py:168` |
| 2 | `nome_normalizado=nome.casefold()` → `grafia=nome`. `app/core/signals.py:104` | `test_site` e `test_alias_recusas_e_nomes_de_outra_conta`, `app/api/tests/test_login_campos.py:165`, `app/colaboradores/tests/test_contas_setores_escritor.py:189` |
| 3 | Último `return None` do resolvedor → `return nome`. `app/core/signals.py:110` | As quatro portas passam a aceitar o alias retirado. `app/api/tests/test_login_campos.py:136` |
| 4 | Apagar `UserModel().set_password(password)`. `app/core/signals.py:122` | A contagem do hash de recusa falha. `app/api/tests/test_login_campos.py:145` |
| 5 | Apagar `or sum(c.isdecimal() for c in nome) == 11`. `app/core/signals.py:102` | `test_MORDE_cpf_senha_em_json_entra`, `app/api/tests/test_login_campos.py:70` |
| 6 | `if conta is None or conta.setor_id == 'CAMPO':` → `if conta is None:`. `app/core/signals.py:106` | `test_campo_nao_autentica`, `app/api/tests/test_login_campos.py:48` |
| 7 | Apagar o bloco `if re.fullmatch(r'(DP\|SUP\|GER\|TI\|CAMPO)[0-9]+', nome, re.IGNORECASE):`. `app/colaboradores/services/contas_setores.py:350` | `test_alias_recusas_e_nomes_de_outra_conta`, `app/colaboradores/tests/test_contas_setores_escritor.py:189` |
| 8 | `select_for_update().get_or_create(pk=1)` → `get_or_create(pk=1)`. `app/colaboradores/services/contas_setores.py:53` | `test_alias_mesmo_nome_serializado`, `app/colaboradores/tests/test_contas_setores_escritor.py:846` |
| 9 | Remover a operação `AddConstraint` de nome `conta_um_alias_ativo`. `app/colaboradores/migrations/0065_alias_da_conta.py:32` | `test_alias_restricoes_do_banco`, `app/colaboradores/tests/test_contas_setores_escritor.py:252` |
| 10 | `update(alias_ativo=False)` → `update(alias_ativo=False, tipo='alias')`. `app/colaboradores/services/contas_setores.py:373` | `test_alias_preparacao_trilha_e_rollback`, `app/colaboradores/tests/test_contas_setores_escritor.py:218` |
| 11 | Antes do retorno de `tirar_alias`, acrescentar `User.objects.filter(pk=usuario.pk).update(username=conta.codigo)`. `app/colaboradores/services/contas_setores.py:374` | `test_alias_e_codigo_conservam_sessao_e_tokens`, `app/core/tests/test_senha_da_conta_de_gestao.py:258` |
| 12 | Apagar `@transaction.atomic` dentro de `_ato`. `app/colaboradores/services/contas_setores.py:185` | `test_alias_preparacao_trilha_e_rollback`, `app/colaboradores/tests/test_contas_setores_escritor.py:218` |
| 13 | `self.instance.pk and nome != self.instance.username` → `not self.instance.pk and nome != self.instance.username`. `app/core/admin.py:123` | `test_r5_admin_permite_dona_salvar_o_proprio_nome`, `app/colaboradores/tests/test_contas_setores_escritor.py:181` |
| 14 | Apagar `.exclude(dona__contaequipe__setor_id='CAMPO')`. `app/colaboradores/migrations/0065_alias_da_conta.py:6` | `test_migration_alias_semeia_legada_e_recusa_divergencia`, `app/colaboradores/tests/test_contas_setores_escritor.py:796` |

### Testes antigos ajustados [nao verificado]

- O teste dos 33 direitos agora percorre os atos de alias e termina entrando pelo código oficial. `app/colaboradores/tests/test_contas_setores_escritor.py:65`
- O caso da tela passa a usar o código com caixa trocada depois da redefinição de senha. `app/core/tests/test_contas_setores_tela.py:58`
- O teste de edição administrativa conserva a aceitação do mesmo nome e acrescenta as recusas de alteração. `app/colaboradores/tests/test_contas_setores_escritor.py:181`

**Certificação:** RED, mutantes, suíte e migration permanecem [nao verificado]. Cabe à sessão executá-los e ao verificador conferir o diff. [nao verificado]

LEI-AKITA: origem=app/core/signals.py:101 e app/colaboradores/services/contas_setores.py:343, testemunha=NomeReservadoConta, RED=R1 a R11, quem-mais-le=_em_preparacao, /admin/ e Contas e setores, juizes novos=0, padrao=Single Writer Principle.

PERGUNTAS DE LEI: 0.

## 29/12 23:07 · sessao fd929de00a4b · UNIFORMES · leitura · origem=Code

RESUMO: achado | falta 5 | proximo: corrigir as travas e reforçar os REDs | onde: app/colaboradores/services/uniformes.py:39

A cópia não contém o repositório Git. Hash, contagem do diff, execução dos testes e fotos do navegador [nao verificado]. [nao verificado]

## A. Decisões

- **D-1 — feito.** Os três modelos, as restrições e o padrão de Exigente estão presentes. `app/colaboradores/models.py:269,1162-1204`
- **D-2 — feito.** Migration aditiva, oito peças, modelo histórico, `bulk_create` e espera de trava de 4 segundos na ida e na volta. `app/colaboradores/migrations/0065_uniformes.py:6-54`
- **D-3 — diferente.** As transações existem, mas `Colaborador.objects.select_for_update()` viola a porta única de trava da casa. Usar `trava_na_ordem` e reler. A trava do pedido também precisa ter o modelo explícito para passar na catraca existente. `app/colaboradores/services/uniformes.py:39,65`; `app/chamados/tests/test_e1_v7_catracas.py:116-132`
- **D-3b — feito.** Repetição, encerramento, salto de etapa e motivo em branco tratados. `app/colaboradores/services/uniformes.py:63-95`
- **D-3c — diferente.** A validação de atividade e tamanho antecede a devolução do pedido existente. Um pedido aberto pode deixar de ser mostrado após desativação da peça. Conferir o existente sob trava antes de validar uma nova abertura. `app/colaboradores/services/uniformes.py:46-56`
- **D-3d — feito.** Peça usada protegida, cadastro sem rota de exclusão e trilhas de peça e Exigente. `app/colaboradores/models.py:1181`; `app/colaboradores/urls.py:8-15`; `app/colaboradores/services/uniformes.py:111-114`; `app/colaboradores/services/estrutura.py:129-175`
- **D-4 — feito.** Vínculo do dia, cadastro como reserva, posto nulo e gravação definitiva no pedido. `app/colaboradores/services/uniformes.py:42-59`
- **D-5 — feito.** Recorte central aplicado à leitura, aos atos, ao pedido repetido e à última entrega da gaveta. `app/colaboradores/services/uniformes.py:30-65`; `app/colaboradores/views_uniformes.py:106-108`
- **D-6 — feito.** Direitos existentes, recusa por conta de campo, proteção no servidor e botões condicionais. `app/colaboradores/services/uniformes.py:21-27,80-100`; `app/templates/colaboradores/uniformes/_gaveta.html:11-24`
- **D-7 — diferente.** O juiz e o registro estão prontos. A frase de autorização não foi localizada no CORTES.md desta cópia. Falta o registro pela sessão, conforme exige o selo. `app/core/juizes.py:771`; `app/colaboradores/services/uniformes.py:117-120`; `bin/tests/test_juiz_novo_tem_corte.sh:41-44`
- **D-8 — feito.** Leitura compartilhada, relacionamentos e feriados em lote, ordenação correta. Quantidade efetiva de consultas [nao verificado]. `app/colaboradores/services/uniformes.py:123-152`
- **D-9 — diferente.** Tela funcionalmente montada, mas introduz bloco `<style>` próprio contra a decisão de reutilizar o estilo da casa. Reaproveitar o padrão existente de botão em envio. `app/templates/colaboradores/uniformes/lista.html:4-8,11-49`
- **D-9b — feito.** Histórico, autoria, horário, última entrega, próximo passo e recusa na gaveta. `app/templates/colaboradores/uniformes/_gaveta.html:5-24`
- **D-9c — feito.** Histórico ordenado pelo encerramento e paginado de 50 em 50. `app/colaboradores/services/uniformes.py:129,141-142`; `app/colaboradores/views_uniformes.py:89`
- **D-9d — diferente.** A busca exibe o posto cadastral, embora o pedido use o vínculo do dia. Pode oferecer uma pessoa cujo posto efetivo está fora do recorte. Filtrar e exibir pelo posto efetivo, com carregamento em lote. `app/colaboradores/views_uniformes.py:143-145`; `app/templates/colaboradores/uniformes/_pedir.html:13`; `app/colaboradores/services/uniformes.py:42-45`
- **D-10 — feito.** Peça opcional, normalização da busca por CPF, chip e limpar. `app/core/filtro.py:37,51,189,215-219,248-304`
- **D-11 — feito.** Caixa, campo oculto, preservação da marca e declaração de consumo. `app/templates/colaboradores/posto_form.html:118-126`; `app/colaboradores/views.py:1074-1081`; `app/core/configuracao_efeito.py:111`
- **D-12 — feito.** Parâmetro opcional, pílula de Pedidos, cor por atraso e guarda anterior à consulta. `app/colaboradores/views.py:2872,2903,3075-3080`; `app/colaboradores/services/uniformes.py:21-33,146-152`
- **D-13 — feito.** Menu após Benefícios VA/VT, com variável protegida e endereço resolvido no processador. `app/templates/base.html:245-246`; `app/core/context_processors.py:48-53`
- **D-14 — feito.** Os três templates existentes alterados têm guardas que permitem a ausência das variáveis novas. Renderização com código antigo [nao verificado]. `app/templates/base.html:246`; `app/templates/colaboradores/posto_form.html:118-126`; `app/templates/core/_filtro_campos.html:117-124`
- **D-15 — feito.** Máscara, isenções e registro dos três modelos na porta de cadastro. `bin/sombra_regras_pessoais.py:92,221-227`; `app/core/portas.py:94,486-488`
- **D-16 — feito.** Nenhuma palavra proibida localizada nos textos fixos da tela de Uniformes. `app/templates/colaboradores/uniformes/lista.html:9-50`; `app/templates/colaboradores/uniformes/_pedir.html:1-21`; `app/templates/colaboradores/uniformes/_pecas.html:1-19`; `app/templates/colaboradores/uniformes/_gaveta.html:1-24`

## B. RED

| RED | Estado | Constatação |
|---|---|---|
| R1 | Existe | Transições, repetição, salto, motivo, atividade e tamanho. `app/colaboradores/tests/test_uniformes.py:56-111` |
| R2 | Existe | Duas conexões PostgreSQL, PIDs distintos, concorrência em Pedir e Separar. `app/colaboradores/tests/test_uniformes.py:320-385` |
| R3 | Fraco | Testa rollback somente em Separar. Falta conferir a propriedade estado/último passo nas demais operações. `app/colaboradores/tests/test_uniformes.py:113-120` |
| R4 | Existe | Calendário, feriados, ausência de município, transferência e limite do prazo. `app/colaboradores/tests/test_uniformes.py:122-149` |
| R5 | Fraco | Falta POST HTTP fora do recorte e teste de pedido sem posto ou inativo com pessoa invisível. A verificação do botão Recusar usa pedido já encerrado. `app/colaboradores/tests/test_uniformes.py:167-175,189-213` |
| R6 | Fraco | Compara 1 e 500 na leitura, mas falta confrontar PDF, painel real e lista no mesmo cenário com estados misturados. `app/colaboradores/tests/test_uniformes.py:215-243,280-300` |
| R7 | Existe | CPF, peça, chip, limpar e filtro sem declaração de peça. `app/core/tests/test_contract_filtro_universal.py:369-380` |
| R8 | Existe | Preservação sem oculto, liga, desliga, autoria e trilha. `app/colaboradores/tests/test_uniformes.py:245-262` |
| R9 | Fraco | O teste da base antiga renderiza sem `user` autenticado no contexto. A retirada da guarda pode passar porque o menu inteiro fica oculto. `app/colaboradores/tests/test_uniformes.py:312-317`; `app/templates/base.html:112,246` |
| R10 | Fraco | Exercita quatro combinações de casca/largura, mas intercepta o redirecionamento. A verificação de corte mede a tabela principal, sem medir a gaveta. `app/colaboradores/tests/test_smoke_uniformes.py:58-68,91-94,104-154` |

Resultado da execução de R1 a R10 [nao verificado].

## C. Defeitos reais, por gravidade

1. **Bloqueador de suíte.** A trava direta de `Colaborador` e a trava cuja raiz é `recorte(user)` são alcançadas pela catraca que exige zero travas indevidas ou de modelo não resolvido. Corrigir ambas no serviço. `app/colaboradores/services/uniformes.py:39,65`; `app/chamados/tests/test_e1_v7_catracas.py:116-132,387-390`
2. **Bloqueador de registro.** A autorização textual do juiz novo precisa entrar no CORTES.md pela sessão. `app/core/juizes.py:771`; `bin/tests/test_juiz_novo_tem_corte.sh:41-44`
3. **Corrida entre Pedir e encerramento.** O pedido existente é consultado como aberto e relido depois somente pelo PK. Se for encerrado nesse intervalo, a resposta pode trazer um pedido fechado como repetição de abertura. `app/colaboradores/services/uniformes.py:46-56,65-76`
4. **Recorte na seleção de pessoa.** A busca em Pedir pode oferecer uma pessoa que o ato posteriormente rejeita por causa do posto do vínculo vigente. `app/colaboradores/views_uniformes.py:143-145`; `app/colaboradores/services/uniformes.py:42-45`
5. **Teste de concorrência precisa acompanhar a correção da trava.** A porta oficial usa `FOR NO KEY UPDATE`, mas o observador do teste procura `FOR UPDATE`. `app/chamados/models.py:3315`; `app/colaboradores/tests/test_uniformes.py:348-352`
6. **Estilo próprio na tela.** Há CSS novo específico de Uniformes para os estados dos botões. `app/templates/colaboradores/uniformes/lista.html:4-8`

Conferências adicionais:

- Trava fora de transação: não localizada nas portas de Uniformes. `app/colaboradores/services/uniformes.py:36,63,80,86,92,98`
- Vazamento de pedidos por posto: não localizado na leitura ou nos atos. `app/colaboradores/services/uniformes.py:30-33,55,65,124`
- Consulta em laço: não localizada na leitura principal. `app/colaboradores/services/uniformes.py:124-140`
- Queda de template existente com código velho: não localizada por inspeção. `app/templates/base.html:246`; `app/templates/colaboradores/posto_form.html:123`; `app/templates/core/_filtro_campos.html:117`
- Palavra proibida fixa na tela: não localizada. `app/templates/colaboradores/uniformes/lista.html:10-45`

## D. Defeitos a plantar

Os 16 trechos originais foram conferidos e aparecem uma única vez nos respectivos arquivos. A queda dos testes é prevista por leitura [nao verificado]. [nao verificado]

```text
01 | app/colaboradores/services/uniformes.py:89 | return _passar(user, pk, 'entregue', ('separado',)) | return _passar(user, pk, 'entregue', ABERTOS) | test_passos_repetidos_e_encerrado:60
02 | app/colaboradores/services/uniformes.py:71 | motivo = (motivo or '').strip() | motivo = motivo or '' | test_recusar_nos_dois_estados_e_motivo:85
03 | app/colaboradores/services/uniformes.py:48 | if colab.situacao != 'ativo' or not peca.ativa: | if not peca.ativa: | test_atividade_e_tamanho_so_na_entrada:110
04 | app/colaboradores/services/uniformes.py:50 | if tamanho not in (peca.tamanhos or ['']): | if False: | test_atividade_e_tamanho_so_na_entrada:93
05 | app/colaboradores/services/uniformes.py:39 | Colaborador.objects.select_for_update() | Colaborador.objects.all() | test_dois_pedidos:365
06 | app/colaboradores/services/uniformes.py:65 | recorte(user).select_for_update(of=('self',)) | recorte(user).all() | test_dois_separar:375
07 | app/colaboradores/services/uniformes.py:75 | pedido.save(update_fields=['estado']) | pedido.save(update_fields=['tamanho']) | test_passos_repetidos_e_encerrado:72
08 | app/colaboradores/services/uniformes.py:119 | range(1, (hoje - pedido_em).days + 1) | range(0, (hoje - pedido_em).days + 1) | test_prazo_posto_congelado:130
09 | app/colaboradores/services/uniformes.py:135 | p.posto.municipio if p.posto else None | None | test_prazo_posto_congelado:139
10 | app/colaboradores/services/uniformes.py:136 | p.dias_uteis > p.peca.prazo_dias_uteis | p.dias_uteis >= p.peca.prazo_dias_uteis | test_prazo_posto_congelado:141
11 | app/colaboradores/services/uniformes.py:143 | not (p.posto and p.posto.exigente), p.criado_em, p.pk | p.criado_em, p.pk | test_leitura_queries_e_ordem:231
12 | app/colaboradores/services/uniformes.py:125 | PassoPedidoUniforme.objects.select_related('autor') | PassoPedidoUniforme.objects.all() | test_leitura_queries_e_ordem:229
13 | app/core/filtro.py:304 | return vals_limpando(_campos(leitor)) | return vals_limpando(CAMPOS) | test_peca_chips_limpar_e_cpf:380
14 | app/colaboradores/views.py:1074 | if 'exigente_presente' in request.POST: | if True: | test_exigente_trilha:255
15 | app/templates/base.html:246 | {% if navbar_uniformes_url %} | {% if 1 %} | test_menu_guardado_e_cascas:314 (após reforço do R9)
16 | app/colaboradores/services/uniformes.py:32 | Q(posto__ativo=True, posto__in=get_postos_visiveis(user)) | Q(posto__ativo=True) | test_recorte_gaveta_pdf_e_ato:204
```

Os testes citados estão em `app/colaboradores/tests/test_uniformes.py`, exceto o 13, que está em `app/core/tests/test_contract_filtro_universal.py:369-380`.

## E. Teto

Estimativa pela leitura, com as contagens iniciais fornecidas no pedido.

| | Informado hoje | Saldo | Acréscimo estimado | Total estimado |
|---|---:|---:|---:|---:|
| Produto | 640 | 60 | 30–55 | 670–695 |
| Testes | 588 | 12 | 45–75 | 633–663 | [nao verificado]

Estimativa [nao verificado].

**Produto provavelmente cabe. Testes precisam recuperar de 33 a 63 linhas das já escritas**, sobretudo aproveitando os cenários de concorrência, recorte e navegador existentes. `app/colaboradores/tests/test_uniformes.py:151-385`; `app/colaboradores/tests/test_smoke_uniformes.py:104-178`

A próxima volta deve começar pelas duas travas, pela correção de R2 e pelo teste da base antiga. `app/colaboradores/services/uniformes.py:39,65`; `app/colaboradores/tests/test_uniformes.py:314,349`

## 29/12 23:06 · sessao 819ab3b1c43e · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · leitura · origem=Code

RESUMO: achado | rotas [nao verificado] | casos [nao verificado] | proximo: conferir a cópia em leitura | onde: [nao verificado]

Não executei os comandos exigidos. Portanto, a conferência da cópia, o censo de rotas e o dimensionamento permanecem pendentes. [nao verificado] [nao verificado]

PERGUNTAS DE LEI: [nao verificado]

## 29/12 23:06 · sessao 6d0360fbf889 · UI-RESCISAO-V2 · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura 2 | proximo: encerrar sem pouso e registrar | onde: CLAUDE.md:277 [nao verificado]

### 1. Mesma classe? Sim.

- **x_1, bloqueio 2:** “O dia mostrado fica congelado na abertura do formulário.”
- **x_2, bloqueio 2:** “Pode apresentar ontem no aviso e gravar hoje.”

A classe é a divergência entre o ato anunciado e o ato executado, agora restrita à janela de versões misturadas. Dispara o laço por classe. `CLAUDE.md:222-226`

### 2. Motivo com 201 letras

- **Aceita:** o formulário não limita o tamanho e o juiz verifica apenas se o motivo está vazio. `app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/services/desligamento.py:91`
- **Gravação:** o PostgreSQL recusa o campo de 200 caracteres. A exceção desfaz a transação inteira. Nada do desligamento fica gravado. `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:161,240,268`
- **No ar:** x_2 identifica o defeito como herdado do cadastro. Confirmação independente da base [nao verificado].
- **Segura o pouso:** sim, porque o defeito alcança a porta nova da fatia. `CLAUDE.md:167-171` [nao verificado]
- **Conserto mínimo:** duas linhas após a validação do motivo vazio, recusando `len(motivo) > 200` com mensagem simples. `app/colaboradores/services/desligamento.py:93`
- **Teste:** ampliar R3 para enviar 201 letras pelas duas telas, exigir recusa e conferir o registro intacto. Conferir também a aceitação de 200 letras. `app/folha/tests/test_rescisao_ato_unico.py:154`

### 3. Janela entre merge e recarga

Pelo x_3, o servidor anterior já usa o dia do clique. O aviso antigo de bloqueio imediato era verdadeiro nesse caso. A comparação com `main` está [nao verificado], pois a cópia não contém metadados Git.

A gravação continua igual, mas o aviso novo pode anunciar uma data ou um agendamento incorreto enquanto o servidor antigo ainda atende. A divergência constitui regressão no aviso. `app/templates/core/_dialogo.html:229-235`, `bin/deploy.sh:4-8`

**Segura o pouso:** sim. O item obrigatório de confirmação fica comprometido. `CLAUDE.md:167-171` [nao verificado]

Conserto integral dentro do teto [nao verificado]. O destino é registrar a pendência.

### 4. Teto

| Medida | Aval x_4 | Consumido |
|---|---:|---:|
| Voltas após a primeira leitura | 1 | 1, pela sequência x_1 → x_2 |
| Linhas de produto | 140 | 134 no x_3 |
| Linhas de teste | 320 | 318 no x_3 | [nao verificado]

Contagem atual de linhas [nao verificado]. A validação custa duas linhas de produto, mas outra volta excede o aval. `CLAUDE.md:277-281`

O aval declara impacto de pouso de zero colaboradores e zero minutos. A quantidade realmente atingida pelos defeitos, por competência, está [nao verificado]. `CLAUDE.md:263-269` [nao verificado]

### 5. Decisão

**DECIDIDO PELA LEI — encerrar a fatia sem pouso, registrar a trava de 200 caracteres na origem e a pendência da janela de publicação | contestável.** `CLAUDE.md:270-272,277-281` [nao verificado]

## 29/12 23:06 · sessao 317f55510b38 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 16 | proximo: plano em vaga de leitura | onde: app/colaboradores/services/contas_setores.py:315

**DIVERGENCIA**

Nenhuma regra viva contrariada sem emenda identificada. O escritor único permanece preservado (app/core/portas.py:472-481).

**ENTRADA-DE-OBRA — CLAUDE.md:255-284**

- (a) Parcialmente. Já dá, tira, passa e desfaz postos. Falta criar conta com pessoa num ato único (app/core/views_supervisao_campo.py:138-175).
- (b) Nenhuma mudança de cálculo prevista. Os atos atingem cadastro e acesso. O impacto declarado é zero (app/core/portas.py:88-90, x_1_aval.txt:3).
- (c) Não cabe em aviso, lista ou cadastro existente. A criação e a vinculação são atos separados hoje (app/core/views_contas_setores.py:612-621).
- (d) Nenhuma dependência de juiz em unificação encontrada. Existe dependência de escritor compartilhado com a peça B (app/core/portas.py:475).
- (e) Sim. 450 linhas de produto, 500 de teste e duas voltas (x_1_aval.txt:21). [nao verificado]

**OBSERVACAO — conferência item por item**

1. Supervisores. Reusar cargas e motivos existentes. O selecionado inicial é estado da tela (app/core/views_supervisao_campo.py:51-74).
2. Postos dele. Reusar a leitura coletiva de equipes e donos (app/core/views_supervisao_campo.py:19-48).
3. Postos. Preservar a partição completa e distinguir contadores gerais dos filtrados. Incluir empresa na busca, exigida pelo caso de origem e ausente hoje (app/core/views_supervisao_campo.py:33-36, app/docs/LEIS-UI.md:12).
4. Arrastar. Manter os mesmos donos esperados por posto e os botões equivalentes (app/core/views_supervisao_campo.py:115-123).
5. Gaveta do posto. Preservar as permissões existentes (app/core/views_painel_campo.py:124).
6. Rapidez. Hoje a gravação bloqueia toda a tela e descarta novo clique. É necessária uma fila ordenada, preservando a recusa do servidor (app/templates/core/partials/_supervisores_script.html:160-162).
7. Confirmação. Usar `hxConfirmar` para lotes acima de 20. Desfazer continua condicionado à elegibilidade e à última alteração (app/templates/core/_dialogo.html:172, app/core/views_supervisao_campo.py:170-172).
8. Habilitar. A situação de afastamento deve vir da autoridade existente, inclusive na busca e na conferência do ato. A situação bruta do cadastro é insuficiente (app/colaboradores/services/situacao_exibida.py:53-80).
9. Quem só vê. Preservar o universo atual do computador e a distinção entre ver e editar. O recorte móvel permanece próprio (app/core/views_painel_campo.py:90-120, app/colaboradores/services/estrutura.py:426-434).
10. Gaveta. A retirada da volta e a cura do Dia a dia estão autorizadas expressamente (app/docs/LEIS.md:139, app/docs/BACKLOG.md:3086).
11. Barra. Contar bloqueados dentro do universo dos supervisores. Bloqueados sem posto continuam disponíveis pela busca de habilitação (app/core/views_supervisao_campo.py:61-74, x_1_aval.txt:12).
12. Aparência. Reusar componentes da casa. O sinal apagado com motivo explícito foi pedido no aval (app/docs/LEIS-UI.md:39, x_1_aval.txt:4).
13. EMENDA. A criação nesta tela e eventual rota necessária ao item 8 estão liberadas. Permanece o escritor único e a recusa de destinatário inválido (app/docs/CORTES.md:3572-3574, x_1_aval.txt:17).
14. VEZ. A construção depende da peça B construída. O pouso depende dela no ar. Ordem expressamente autorizada (x_1_aval.txt:19). [nao verificado]
15. QUEM E COMO. Mão única correta. Incluir censo fechado, conferência da amostra e ambas as cascas nos selos de front (.claude/skills/fila-e-dossie/SKILL.md:34, .claude/skills/front-ui/SKILL.md:16).
16. A linha própria F3 no BACKLOG precisa entrar junto dos documentos previstos pelo aval (x_1_aval.txt:1).

**3 — Plano da sessão**

- (1) Entrada e teto conformes. (2) Plano conforme, incluindo contrato, censo e padrão no dossiê (.claude/skills/fila-e-dossie/SKILL.md:34).
- (3) Ordem conforme. (4) Transação única e portas existentes conformes (x_1_aval.txt:19, app/core/portas.py:472-481).
- (5) Rito conforme. Explicitar provas de endereços antigos, consultas constantes, conflito entre donos e ambas as cascas (app/docs/CORTES.md:2692, app/core/tests/test_supervisao_campo.py:409-500).
- (6) Medida sem bloqueio conforme. (7) Sonda somente leitura conforme. (8) Documentos conformes, acrescidos do BACKLOG (x_1_aval.txt:10,22-23).

**4 — Proibido.** Compatível. Nenhum arquivo fechado ao construtor parece necessário. Nem migration nem alteração de `crons.py`, `models/`, `.git*` ou instrumentos protegidos (.claude/skills/codex-e-agentes/SKILL.md:37-40).

**5 — Escritor das contas**

- Reusar `criar_conta`, `_definir_pessoa`, `estrutura.ligar_conta` e `_ato`. Falta integrar criação e vínculo sob uma revisão, transação e trilha (app/colaboradores/services/contas_setores.py:178-193,315-368).
- Reativar por `agir_credencial`, conservando a pessoa conferida e recusando mudança de situação. A busca precisa incluir bloqueados elegíveis (app/colaboradores/services/contas_setores.py:398-430, app/core/views_contas_setores.py:459-465).
- `_codigo` hoje consome a sequência. Falta previsão sem consumo e conferência do código confirmado. A peça B retira a praça obrigatória, conforme anexo x_2, item 8. Implementação da peça B [nao verificado] (app/colaboradores/services/contas_setores.py:105-145).

**6 — Seguram o pouso (x_1_aval.txt:21-23)** [nao verificado]

- Posto mudando de dono sem ordem.
- Posto dado a destinatário recusado pela porta.
- Conta criada sem a pessoa correspondente.
- Criação ou habilitação indevida por quem não tem permissão.
- Número errado em qualquer quadro.
- Clique perdido.
- Regressão de comportamento existente, caso de origem ou demais provas obrigatórias.
- Portões do rito, inclusive certificação, leitura final e peça B no ar (CLAUDE.md:175-177, x_1_aval.txt:19-20).

**NAO VERIFICADO:** situação atual da produção, medida de latência, desenho externo, código futuro da peça B e registro local dos dois cortes mais recentes. Os 216 postos ativos e cinco com dono são os números informados no anexo.

## 29/12 23:00 · sessao 5bf6147511cb · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir os dois bloqueios e rodar a suite inteira | onde: app/templates/folha/gestao.html:191

### 1. Aval, item por item

- **(1) Cumprido.** Hora cinza, data e ano quando necessários, avisos no title e uso da foto mais antiga. `app/folha/views_gestao.py:319`
- **(2) Cumprido.** Saíram os dois Raio-X, Mais, legenda e os três quadros. Motivo, Situação e Dias permanecem como informações da pessoa. O endereço com saldo conserva uma etiqueta removível. `app/folha/views_gestao.py:337`, `app/templates/folha/_gestao_barra.html:7`
- **(3) Cumprido.** Seis blocos ordenados, grade de larguras iguais, zeros inertes e tabela abaixo. `app/templates/folha/_gestao_lista.html:7`
- **(4) Cumprido.** Ver em colunas à direita e Situação somente em colunas. `app/templates/folha/_gestao_empresa.html:9`, `app/folha/views_gestao.py:304`
- **(5) Cumprido.** PDF de 128 × 30 px acompanha o bloco e desaparece em colunas. `app/templates/core/_filtro_campos.html:138`
- **(6) Cumprido pelo código.** As três formas recebem a classe e a L9 foi emendada. `app/templates/core/_btn_pdf.html:34`, `app/docs/LEIS-UI.md:118`
- **(7) Parcial — bloqueio 1.** Se a geração termina e a releitura do histórico falha, o erro é silenciado. A versão anterior pode continuar aparecendo como vigente na gaveta após a geração da nova. `app/templates/folha/gestao.html:191`
- **(8) Parcial — bloqueio 2.** Quem edita e vê Folha, mas não acessa Configurações, perde o caminho direto que tinha para Rubricas. As portas antigas existem, mas perderam a entrada pela Folha habitual. `app/folha/views_gestao.py:239`, `app/core/views_config.py:35`, `app/templates/core/config/hub.html:58`

### 2. Os seis blocos

- Somam Falta resolver em cada empresa e em Todas, sem Responsável escolhido. Com Responsável escolhido, somam a pílula dele, conforme D-3. A conta é a mesma de `recortar`. `app/folha/retrato_folha.py:1078`, `app/folha/tests/test_gestao_folha.py:149`
- Os números informados no caso de origem somam 336. A conferência com a foto real permanece [nao verificado].
- `tipo` antigo abre o primeiro bloco correspondente e desaparece dos filtros. `aberto` explícito prevalece. Bloco vazio fica recolhido. Busca, Entram e Rescisão mostram a lista direta. `app/folha/views_gestao.py:79`, `app/folha/views_gestao.py:266`
- `saldo` continua restringindo pessoas e pode ser retirado pela etiqueta Dias. `app/folha/retrato_folha.py:552`, `app/templates/folha/_gestao_barra.html:7`

### 3. PDF

- Bloco aberto leva todos os tipos dele e todas as páginas. Recolhido leva o recorte integral. O endereço antigo é normalizado pela tela antes de construir o PDF. `app/folha/views_gestao.py:309`, `app/folha/tests/test_gestao_folha.py:839`
- O papel lê os mesmos filtros e identifica o motivo correto. `app/folha/views_retrato.py:418`, `app/folha/views_retrato.py:443`

### 4. Histórico

- O juiz continua sendo `anotar_vigencia` e `so_vigentes`. O segundo SELECT busca todas as tentativas das competências representadas, inclusive fora das 200 primeiras. Nenhuma versão antiga é eleita por causa do corte. `app/folha/services/exportacoes.py:17`, `app/folha/models.py:305`
- As palavras vale, substituída e invalidada seguem D-7b. Sem cópia aparece sem link. `app/folha/services/exportacoes.py:29`, `app/templates/folha/_gestao_txts.html:25`
- **Fila 1.** No histórico geral falta desempate por PK antes do limite. Num empate na fronteira das 200, a competência pode desaparecer da lista se a vigente ficar fora da primeira consulta. `app/folha/services/exportacoes.py:14`, `app/folha/models.py:322`

### 5. Permissão

- Histórico exige `ver_folha`. Empresa inexistente, inativa ou de diagnóstico recebe 404 na consulta individual. O seletor de empresas é geral. `app/folha/views_gestao.py:375`, `app/colaboradores/queries.py:83`
- As duas rotas de download continuam exigindo `ver_folha`. A exposição das tentativas anteriores é a autorizada no item 7. `app/folha/views.py:668`, `app/folha/views.py:961`

### 6. Trocas parciais

- A troca comum preserva o campo de busca. Pedidos cruzados são protegidos por `hx-sync` e pela comparação do XHR. `app/templates/folha/gestao.html:7`, `app/templates/folha/gestao.html:85`
- **Fila 2.** Quando PDF ou Situação entra ou sai por troca parcial, `replaceWith` destrói os campos, podendo perder foco, digitação pendente e clique. A troca de modo pelo link normal faz navegação inteira. `app/templates/folha/gestao.html:100`, `app/templates/folha/_gestao_empresa.html:9`

### 7. Botão PDF

- A regra vence a azul, inclusive no hover, preserva o estado desligado e não altera padding, altura ou tamanho de fonte. Afeta somente a classe PDF. `app/static/css/hasner-ponto.css:368`, `app/static/css/hasner-ponto.css:389`, `app/static/css/hasner-ponto.css:554`
- Medição em todas as telas, barra escura, impressão e celular [nao verificado].

### 8. Rubricas

- O Voltar funciona para Configurações ou Folha, conforme o direito existente. `app/templates/folha/rubricas_quadro.html:4`
- A combinação de direitos que causa o bloqueio 2 é possível e consta do teste. Quantas contas reais a possuem [nao verificado]. `app/folha/tests/test_gestao_atalhos.py:149`

### 9. Entre merge e recarga

- As chaves novas dos templates são opcionais e as rotas já existem. Não identifiquei quebra por variável ou rota ausente nessa combinação. Execução dessa transição [nao verificado]. `app/templates/core/_filtro_campos.html:117`, `app/folha/urls.py:24`

### 10. Conta e teto

- Pela alteração fornecida, o cálculo, a classificação, a gravação e o nome canônico do TXT foram preservados. `app/folha/views.py:269`, `app/folha/views.py:341`, `app/folha/export.py:590`
- Histórico sem consulta por linha. O teste exige duas consultas tanto para uma quanto para cinco competências. `app/folha/tests/test_gestao_folha.py:422`
- Teto informado de 198/220 linhas de produto e 349/350 de teste. A cópia não contém metadados Git para conferência independente [nao verificado]. [nao verificado]

### 11. Testes e prova [nao verificado]

- Os três testes acertados acompanham a mudança de interface e conservam as verificações centrais de aprovação, reabertura e PDF. `app/folha/tests/test_gestao_atos.py:148`, `app/folha/tests/test_smoke_gestao_atos.py:49`, `app/folha/tests/test_retrato_pdf.py:363`
- **Fila 3.** O teste auxiliar de Situação passou a recalcular as contagens diretamente, e a sonda de clique passou a ler o href. Houve redução pontual de cobertura da interface. `app/folha/tests/test_gestao_situacao.py:74`, `app/folha/tests/test_smoke_gestao_folha.py:206`
- O x_4 informa a queda dos 14 defeitos, incluindo m9 e m13 na segunda rodada. O motivo exato de cada falha, sem os erros completos, permanece [nao verificado].
- O x_9 informa 178 testes da Folha e 121 de fonte verdes. Suite inteira do novo topo ainda pendente [nao verificado]. [nao verificado]

## 29/12 22:59 · sessao 50719966a313 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: voltar ao dono, suíte inteira no topo novo, bateria de selos e leitura final | onde: app/colaboradores/services/desligamento.py:213,268

### 1. Data envelhecida

- O conserto fecha o ponto 1 de x_6 com o servidor atualizado. Qualquer data preenchida em página de ontem provoca recusa, mesmo quando ainda seria futura. Vale nas duas telas. `app/colaboradores/services/desligamento.py:213-215`
- Data vazia no cadastro também provoca recusa após a virada. Na gaveta, continua obrigatória. `app/folha/views_rescisao.py:211`

### 2. Confirmação ausente

- Página nova com JavaScript funciona. Sem JavaScript, envia `confirmado` vazio e recebe recusa. Com o script antigo em memória, a função ausente impede o envio. `app/templates/colaboradores/_desligar_form.html:6-8`
- **Fila 1.** Pedido sem o campo permanece aceito. Conserva a compatibilidade com o cadastro antigo, inclusive sua falha anterior de confirmação, e alcança a porta nova. Nenhuma página nova normal omite esse campo. `app/colaboradores/services/desligamento.py:212-217`, `x_6_laudo_final.md`, item 3.

### 3. Correspondência entre aviso e ato

- Espaços comuns nas extremidades, barra vertical e acentos conferem. A comparação é do texto inteiro. Data vazia no cadastro representa hoje. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/services/desligamento.py:65,91,214`
- **Fila 2.** JavaScript `trim()` e Python `strip()` diferem para alguns caracteres Unicode. A divergência provoca recusa. `app/templates/core/_dialogo.html:230`, `app/colaboradores/services/desligamento.py:214`
- **Bloqueio 1.** Motivo com 201 letras passa pelo formulário, pela confirmação e pelo juiz, mas ultrapassa o campo de 200 caracteres do PostgreSQL. A gravação falha sem tratamento dessa exceção. Defeito herdado do cadastro que agora alcança a gaveta. `app/templates/colaboradores/_desligar_form.html:10`, `app/colaboradores/models.py:351`, `app/colaboradores/services/desligamento.py:91,217-219,240,268`, `app/config/settings/saas.py:85`

### 4. Recuperação após recusa

- A gaveta devolve a posição atualizada com a mensagem de recusa e formulário vazio. O cadastro retorna à edição com mensagem de erro. Basta preencher novamente e confirmar. `app/folha/views_rescisao.py:218-222`, `app/templates/folha/_rescisao_previa.html:10`, `app/colaboradores/views.py:1750`, `app/core/respostas.py:173-195`
- **Fila 3.** Alterar campos por Tab continua possível. Mudança da data ou do motivo conferido provoca recusa. `app/templates/core/_dialogo.html:159,231,276`, `app/colaboradores/services/desligamento.py:213`

### 5. Clique duplo

- **Fila 4.** A sonda nas duas larguras é inconclusiva na gaveta. Todos os retângulos do botão começam fora da área visível. A gaveta nasce deslocada horizontalmente e tem transição de abertura. As medidas não comprovam a posição final. `x_4_prova.txt:13-18`, `app/templates/core/_drawer_generico.html:4,22`
- No servidor, repetição de desligamento efetivado é recusada e agendamento idêntico não grava novamente. `app/colaboradores/services/desligamento.py:64,164-181,237-239`
- **Fila 5.** Enter segurado continua podendo responder à confirmação, cujo foco nasce no Sim. `app/templates/core/_dialogo.html:195`

### 6. Confirmação da casa

- A caixa desconectada do documento passa a cancelar em todas as telas. Bater ponto conserva sua exceção. As demais mudanças específicas dependem de `data-desligamento`. `app/templates/core/_dialogo.html:184,249-252,272-276`, `app/templates/ponto/bater_ponto_v2.html:359`

### 7. Comboio e permissões

- O encaixe está coerente. A Folha abre a rota existente de rescisão, e o novo POST devolve a posição ao mesmo conteúdo da gaveta. `app/templates/base.html:141`, `app/folha/views_gestao.py:243`, `app/folha/urls.py:13-24`, `app/templates/colaboradores/_desligar_form.html:5`
- Visibilidade e permissões são conferidas novamente sob trava. TXT continua exigindo `editar_folha`. O executor permanece único. `app/folha/views_rescisao.py:184-215,289-298`, `app/colaboradores/services/desligamento.py:161-181`
- A regra de TXT e HE permanece conforme o diff fornecido. Sem TXT usa a saída vigente e a consulta em lote. `app/folha/services/rescisao.py:49-82`, `app/folha/services/rescisao_veredito.py:112,151-154`
- A comparação independente com a base pelo Git ficou [nao verificado]. A cópia não contém metadados Git.

### 8. Testes [nao verificado]

- Os seis defeitos foram capturados por R3 e R6 segundo o placar. A alteração individual plantada e sua mensagem de falha estão [nao verificado]. `x_4_prova.txt:3-9`
- Navegador e banco usam o mesmo formato de confirmação. R3 também confere que a recusa preserva o registro. `app/folha/tests/test_rescisao_ato_unico.py:72,164-166,244,257`
- **Fila 6.** R6 intercepta o envio. Continua faltando prova integral de navegador até banco. `app/folha/tests/test_rescisao_ato_unico.py:228-231`
- **Fila 7.** Linha de aviso ao DP pendente. `x_6_laudo_final.md`, item 6.

### 9. Merge, recarga e volta atrás

- A rota ausente esconde o formulário da gaveta antes da recarga. `app/templates/folha/_rescisao_posicao.html:102-105`
- **Bloqueio 2.** Cadastro com template novo e servidor antigo, inclusive após reversão, pode apresentar ontem no aviso e gravar hoje. O servidor anterior ignora `confirmado`. O conserto depende do código Python atualizado. `app/templates/core/_dialogo.html:229-235`, `app/colaboradores/views.py:1750-1752` (base, x_1).
- **Fila 8.** Página antiga recebendo a gaveta nova impede o envio silenciosamente. `app/templates/colaboradores/_desligar_form.html:6`

Suíte inteira do topo novo, bateria de selos e leitura final ainda pendentes. `x_9_suite.txt:5` e [nao verificado]. [nao verificado]

_8591 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
