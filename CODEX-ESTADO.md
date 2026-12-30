# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 07:40** · publicado em **30/12/2026 07:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 07:40 · sessao 23804281f8b1 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 12 | proximo: separar 3f | onde: app/chamados/views.py:240

## 1. B1 — CURADO na abertura bem-sucedida

A rota web grava uma nota com o usuário autenticado, autoria `colaborador`, origem `pessoa` e `lido_dp_em` nulo. Entra em Mensagens quando o chamado pertence à fila padrão. `app/chamados/views.py:223-241`, `app/chamados/models.py:1895-1903`, `app/chamados/services/painel.py:238-242,348-349,504-520`.

A conversa do titular não carimba a leitura pelo DP. `app/chamados/views.py:269-275`.

**Bloqueio 1 — FALTA atomicidade.** O nascimento confirma sua transação antes da gravação da nota. Se esta falhar, permanece o chamado com descrição, possivelmente com push enviado e ticket GLPI criado. O POST termina em erro sem confirmação de sucesso. A apresentação exata do erro está [nao verificado]. `app/chamados/models.py:1156-1196`, `app/chamados/services/abertura.py:47-118`, `app/chamados/services/nota.py:107-108`, `app/chamados/views.py:240-241`.

Conserto literal em `app/chamados/services/abertura.py:19-66`, recebendo `autor_user=request.user` da view e colocando a criação existente dentro de `with transaction.atomic():`. Ainda dentro da transação, antes dos avisos:

```python
        if local is not None and autor_user is not None:
            _nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=autor_user, origem_mensagem_dp='pessoa')
```

Retirar a chamada de `app/chamados/views.py:240`.

## 2. Quem reage à nota

- **CURADO — celular.** Mensagem nova ao titular exige autoria DP/RH. `app/chamados/services/pergunta_no_app.py:134-150`.
- **CURADO — balão do topo.** O administrativo continua dependente dos verbos. `app/chamados/services/verbos.py:20-52`.
- **CURADO — prazo.** A referência continua sendo a última resposta do DP ou o nascimento. `app/chamados/services/sla.py:17-45`.
- **DIFERE — IA.** O histórico passa a receber a fala. Resposta automática decorrente disso [nao verificado]. `app/chamados/services/historico.py:64-85`.
- **CURADO — reabertura automática.** A porta da nota apenas insere o registro. A cura antiga de ausências exige execução explícita com `--apply`. `app/chamados/services/nota.py:107-117`, `app/config/crons.py:1601-1602`.

**Bloqueio 2 — FALTA distinguir texto humano de cobrança.** A descrição livre agora alcança quatro consultas que reconhecem cobrança exclusivamente pelo prefixo do conteúdo. Pode produzir falsa cobrança realizada, impedir cobrança legítima e alterar o placar de aceite, inclusive sua camada de respondidos. Antes, o texto dessa abertura web ficava na descrição. `app/chamados/views.py:240`, `app/chamados/views_cobrar.py:48-50,95-99`, `app/chamados/services/verbos.py:300-362`, `app/chamados/services/painel.py:372-376`.

Conserto literal nas quatro consultas, acompanhando a autoria da nota verdadeira em `app/chamados/views_cobrar.py:123-126`:

```python
autor_tipo='dp_rh', origem_mensagem_dp='sistema',
```

Compatibilidade com todas as cobranças históricas [nao verificado].

## 3. Outras portas

**CURADO.** A busca na cópia encontrou uma única chamada de produção a `abrir_chamado_local`, a própria abertura web. O aplicativo usa `ChamadoColaborador.criar` e grava sua própria nota. `app/chamados/views.py:223-240`, `app/chamados/services/abertura.py:19`, `app/api/views.py:2134-2149`.

## 4. Verbo

**CURADO.** A expressão com `:=` equivale às duas linhas substituídas em x_4, inclusive para chave ausente e valores que provocariam `TypeError`. A diferença relativa a valores vazios não hasháveis da base anterior continua na LISTA. `app/chamados/services/painel.py:475-479`, `app/chamados/catalogo/natureza.py:57-75`.

## 5. B2 — FALTA comprovação integral

O dado x_6 informa 1.068 testes verdes e cinco mutantes reprovados. Execução independente [nao verificado]. [nao verificado]

- **CURADO** — volume, ordem inicial, última fala, hora, negrito, ponto e leitura. Asserções apresentadas em `x_7_ensaio_descartavel.py::test_600_pessoas_seis_itens` [nao verificado].
- **CURADO** — limites de tempo passaram a ser asserções e as três telas passaram a ser solicitadas. `x_7_ensaio_descartavel.py::test_tempo_de_servidor`, `test_ensaio_fotos` [nao verificado].
- **FALTA** — recortes ainda aceitam subconjuntos incorretos com 25 pessoas elegíveis e a mesma quantidade arredondada de páginas. A segunda página aceita IDs diferentes dos esperados desde que não se repitam. `app/chamados/services/painel.py:330-358`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.
- **FALTA** — fotos efetivas, conteúdo delas e tempos anteriores na mesma cena. x_6 apresenta somente o resultado dos testes [nao verificado]. [nao verificado]

**Bloqueio 3 — Pronto incompleto.** `CLAUDE.md:167-171`. Conserto literal no ensaio, preparando os conjuntos e a ordem esperados independentemente a partir da cena:

```python
self.assertEqual(lido['ids'][v], esperados[v][:25])
self.assertEqual(ids_de_todas_as_paginas[v], esperados[v])
self.assertEqual(dois['chamados'], esperados_detalhada[25:50])
```

Anexar as seis fotografias efetivas e as medidas comparáveis de antes e depois [nao verificado].

## 6. Mesma classe

- **Bloqueio 1 — mesma classe sim.** A fala continua podendo ficar sem nota pelo caminho excepcional. `app/chamados/views.py:240`.
- **Bloqueio 2 — mesma classe não.** A nova escrita alcança um leitor de cobrança por conteúdo. `app/chamados/views_cobrar.py:48-50`.
- **Bloqueio 3 — mesma classe sim.** Asserções ainda permitem tela incorreta. `CLAUDE.md:167-171`.

## 7. Tetos e LISTA

Produto projetado 350/350, testes 450/450 conforme x_3 e x_4. Numstat independente [nao verificado]. [nao verificado]

1. Contagens antigas. `app/chamados/services/painel.py:212-229`.
2. Raio-X em Mensagens. `app/templates/chamados/painel_gestao.html:606-610`.
3. Foco e rolagem. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidências históricas sem origem. `app/chamados/services/painel.py:509-513`.
5. Devolver após recusa concorrente. `app/chamados/views_arquivar.py:90-91`.
6. L-111 — portas antigas `arquivar_chamado` e `arquivar_lote` sem chamador de interface encontrado. Uso externo [nao verificado]. `app/chamados/urls.py:41-43`.
7. Verbo vazio não hashável em memória. `app/chamados/services/painel.py:478`.
8. L-111 — referências residuais `g.chamados` e `g.tem_proposta`. `app/templates/chamados/partials/_lista_resumo.html:49,53`.
9. Descrição duplicada na nota. `app/chamados/views.py:240`.
10. Comentários exclusivamente no GLPI. `app/chamados/views.py:330-364`.
11. Os 789 chamados antigos sem nota, conforme dado fornecido [nao verificado].
12. Avisos automáticos do colaborador contam como não lidos, mesmo com última fala vazia. Comportamento expressamente esperado pelo teste existente. `app/chamados/tests/test_central_rapida.py:165`, `app/chamados/services/painel.py:238-242`.

## 8. Menor pedaço independente

**3f.** Retirar a abertura automática da primeira conversa, preservando os destinos explícitos e a guarda `so_filtro=1`. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`. Certificação isolada [nao verificado]. O teto encerrado determina a redução. `CLAUDE.md:277-281`.

PERGUNTAS DE LEI: 0

## 30/12 07:40 · sessao 489818836cf7 · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: achado | bloqueia 4 | lista 5 | defeitos 14 | proximo: corrigir e provar os bloqueios | onde: app/core/intake_operador.py:141

Conferência estática. Resultado da suíte, medições com Haiku e hash Git da cópia [nao verificado]. [nao verificado]

## 1. Ponto a ponto

- **W-1 — cumprido.** Regras do protótipo preservadas e busca exata pelo código implementada. `app/core/intake_operador.py:29`, `app/colaboradores/services/troca_pelo_chat.py:29`.
- **W-2 — parcial.** A guarda existe, mas só atua quando `_quem` devolve `None`. Joana pode ser reconhecida como Ana antes de chegar à guarda. `app/core/intake_operador.py:141`, `app/core/intake_operador.py:228`.
- **W-3 — cumprido nos pontos prescritos.** Visibilidade na prévia e no sim, propriedade do período, recorte e juiz do lote. Há regressão no lembrete de outra consulta. `app/core/views_ia.py:166`, `app/core/views_ia.py:190`, `app/core/views_ia.py:475`, `app/core/views_ia.py:564`, `app/core/views_ia.py:719`.
- **W-4 — cumprido.** Remove `ambig` antes de consultar o modelo. `app/core/intake_operador.py:322`.
- **W-5 — cumprido.** Máscara recursiva aplicada ao corpo e conversa opaca preservada. `app/core/intake_operador.py:163`, `app/core/intake_operador.py:329`.
- **W-6 — parcial.** Identidade, trava, consumo estrito e auditoria implementados. A identidade corrente da sessão deixou de ser conferida sob a trava. `app/core/views_ia.py:155`, `app/core/views_ia.py:512`, `app/core/views_ia.py:917`, `app/core/views_ia.py:927`.
- **W-7 — cumprido.** Três linhas para homônimos visíveis. `app/core/views_ia.py:516`.
- **W-8 — cumprido no arquivo novo.** 384 linhas. Numstat contra a base e teto global [nao verificado].

### Diferenças perante x_3

| Linha na cópia | Alteração | Resultado |
|---|---|---|
| `app/core/intake_operador.py:29` | Docstrings e espaços retirados nas funções | Igual |
| `app/core/intake_operador.py:24` | COMUNS | Muda continuidade, W-2 |
| `app/core/intake_operador.py:115` | Horas incorporadas ao retorno | Igual para entradas válidas |
| `app/core/intake_operador.py:203` | Atribuição encadeada dos períodos | Igual |
| `app/core/intake_operador.py:207` | Extração de `_trechos` | Igual |
| `app/core/intake_operador.py:220` | Uso de `_trechos` | Igual |
| `app/core/intake_operador.py:222` | Incorporação condicional do intervalo | Igual |
| `app/core/intake_operador.py:228` | Reconhecimento da pessoa pela sobra | Muda continuidade, W-2 |
| `app/core/intake_operador.py:252` | Atribuição condicional de certeza ou ambiguidade | Igual pela porta, após W-4 |
| `app/core/intake_operador.py:284` | Separação dos campos e trechos | Igual |
| `app/core/intake_operador.py:301` | Tabela de formatos e tipo do nome | Igual para ferramentas válidas |
| `app/core/intake_operador.py:314` | Atribuição conjunta dos relógios | Igual |
| `app/core/intake_operador.py:322` | Retirada de ambiguidade anterior | Muda lembrete, W-4 |
| `app/core/intake_operador.py:361` | Junção das correções | Igual |
| `app/core/intake_operador.py:378` | Junção das frases de períodos | Igual |

Nenhuma alteração de resposta fora de W-2 a W-6 identificada nesse confronto estático. Repetição dos 100 pedidos [nao verificado].

## 2. RED a RED

| RED | Teste em `app/core/tests/test_ia_operador.py` | Cobertura faltante |
|---|---|---|
| 1 | `test_completa_ou_substitui_acao_aberta`:258 | Terceira linha da tabela falha pela semelhança Joana/Ana. |
| 2 | Mesmo teste:265 | Confirmação posterior da nova ação. | [nao verificado]
| 3 | Mesmo teste:266 | Continuidade com quantidade e hora por extenso. | [nao verificado]
| 4 | `test_nomes_e_situacoes`:224 | Identidade explícita concorrendo com outro nome escrito. |
| 5 | `test_visibilidade_perdida_na_previa_e_no_sim`:406 | Consulta de outro assunto após perder visibilidade. |
| 6 | `test_periodo_de_outra_pessoa`:421 | Período alheio com quantidade preenchida pelo sistema. |
| 7 | `test_lote_usa_a_fila_de_hoje_com_o_escopo`:192 | Executor real e lote inteiramente fora da visão. |
| 8 | `test_cpf_mascarado_e_resolvido`:377 | Documento em ação aberta. |
| 9 | `test_confirmacao_retirada_antes_do_escritor`:388 | Escritor falhando depois do consumo e concorrência com substituição da prévia. |
| 10 | `test_botoes_da_previa_velha_e_viva`:349 | Botão antigo durante requisições concorrentes. |
| 11 | `test_dias_declarados_e_tipo_ausencia`:114 | Confirmação posterior do tipo faltante. |
| 12 | `test_datas_soltas_e_ancora`:305 | Escrita posterior das duas datas. |
| 13 | `test_regras_de_data_e_escala`:468 | Ambiguidade além dos primeiros vinte achados. |
| 14 | `test_escala_horarios_e_linha`:331 | Hora inventada coincidente com número de outra natureza. |

## 3. O que se perdeu — LISTA

- **L1.** Recuperação de formato inválido e preservação dos resultados anteriores. O antigo teste foi substituído pela correção semântica, conforme comportamento do protótipo. `app/core/tests/test_ia_operador.py:159`, `app/core/intake_operador.py:337`.
- **L2.** Asserção de ausência da proposta na sessão persistida durante o escritor. Agora se verifica a auditoria durante o escritor e a ausência após a requisição. `app/core/tests/test_ia_operador.py:392`, `app/core/tests/test_ia_operador.py:402`.
- **L3.** As expressões completas de folga passada/futura e os dias intermediários dos intervalos de férias e ausência deixaram de ser diretamente testados. `app/core/tests/test_ia_operador.py:474`.
- **L4.** A confirmação da prévia nova na cena do botão velho passou a usar escritor dublado. `app/core/tests/test_ia_operador.py:358`.
- **L5.** Numstat da peça inteira [nao verificado].

A retirada da asserção que exigia manter o nome visível na lista de ambiguidade corresponde a W-4. `app/core/tests/test_ia_operador.py:247`.

## 4. Defeitos a plantar

Cada troca é independente. Quedas indicadas por inspeção das asserções, execução [nao verificado].

### Pessoa trocada na ação aberta
arquivo: app/core/intake_operador.py:228
antes:
```python
    if candidatos is None and de_quem:
```
depois:
```python
    if candidatos is None and de_quem and campos.get('colaborador') is None:
```
teste: OperadorTests.test_completa_ou_substitui_acao_aberta [nao verificado]

### Visibilidade na prévia
arquivo: app/core/views_ia.py:474
antes:
```python
    colab = visiveis.filter(pk=estado.get('colab')).first()
```
depois:
```python
    colab = visiveis.model.objects.filter(pk=estado.get('colab')).first()
```
teste: OperadorTests.test_visibilidade_perdida_na_previa_e_no_sim [nao verificado]

### Visibilidade no sim
arquivo: app/core/views_ia.py:166
antes:
```python
    if proposta.get('colab') and not get_colaboradores_visiveis(request.user).filter(pk=proposta['colab']).exists():
```
depois:
```python
    if proposta.get('colab') and not get_colaboradores_visiveis(request.user).model.objects.filter(pk=proposta['colab']).exists():
```
teste: OperadorTests.test_visibilidade_perdida_na_previa_e_no_sim [nao verificado]

### Período alheio na prévia
arquivo: app/core/views_ia.py:564
antes:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=lidos['periodo'], colaborador_id=estado['colab']).first()
```
depois:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=lidos['periodo']).first()
```
teste: OperadorTests.test_periodo_de_outra_pessoa [nao verificado]

### Período alheio no sim
arquivo: app/core/views_ia.py:719
antes:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=proposta['periodo'], colaborador_id=proposta['colab']).first()
```
depois:
```python
    periodo = PeriodoAquisitivo.objects.filter(pk=proposta['periodo']).first()
```
teste: OperadorTests.test_periodo_de_outra_pessoa [nao verificado]

### Lote fora da visão
arquivo: app/core/views_ia.py:194
antes:
```python
    refs = [ref for ref in proposta['refs'] if ref in visiveis]
```
depois:
```python
    refs = proposta['refs']
```
teste: OperadorTests.test_lote_usa_a_fila_de_hoje_com_o_escopo [nao verificado]

### Juiz errado do lote
arquivo: app/core/views_ia.py:190
antes:
```python
    if _pode_validar_lote(request):
```
depois:
```python
    if not request.user.is_staff:
```
teste: OperadorTests.test_lote_usa_a_fila_de_hoje_com_o_escopo [nao verificado]

### Documento nos resultados
arquivo: app/core/intake_operador.py:165
antes:
```python
        return {k: _sem_documento(v, cpfs) for k, v in x.items()}
```
depois:
```python
        return {k: v if k == 'resultados' else _sem_documento(v, cpfs) for k, v in x.items()}
```
teste: OperadorTests.test_cpf_mascarado_e_resolvido [nao verificado]

### Consumo repetido
arquivo: app/core/views_ia.py:928
antes:
```python
            if not sessao or not identidade or LogAuditoria.objects.filter(acao='ia_sim', usuario=request.user, descricao=identidade).exists():
```
depois:
```python
            if not sessao or not identidade:
```
teste: OperadorTests.test_confirmacao_retirada_antes_do_escritor [nao verificado]

### Falha na gravação do consumo
arquivo: app/core/views_ia.py:930
antes:
```python
            evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=True)
```
depois:
```python
            evento('ia_sim', 'IntakeIA', 0, descricao=identidade, ator=request.user, estrito=False)
```
teste: OperadorTests.test_confirmacao_retirada_antes_do_escritor [nao verificado]

### Botão velho
arquivo: app/core/views_ia.py:512
antes:
```python
            request.session[PROPOSTA_NA_SESSAO] = dict(p, intake_id=estado['id'], id=uuid4().hex)
```
depois:
```python
            request.session[PROPOSTA_NA_SESSAO] = dict(p, intake_id=estado['id'], id=estado['id'])
```
teste: OperadorTests.test_botoes_da_previa_velha_e_viva [nao verificado]

### Tipo sem testemunha
arquivo: app/core/intake_operador.py:268
antes:
```python
            certo = _lido(k, v, t, dias[t], a, lidos.get('data') or lidos.get('data_inicio')) if dias.get(t) else None
```
depois:
```python
            certo = _lido(k, v, t, dias[t], a, lidos.get('data') or lidos.get('data_inicio')) if dias.get(t) else v if k == 'tipo' else None
```
teste: OperadorTests.test_dias_declarados_e_tipo_ausencia [nao verificado]

### Nome em dúvida guardado
arquivo: app/core/intake_operador.py:322
antes:
```python
    (anterior or {}).pop('ambig', None)
```
depois:
```python
    pass
```
teste: OperadorTests.test_ambiguidade_perde_nome_invisivel [nao verificado]

### Hora que ninguém disse
arquivo: app/core/intake_operador.py:185
antes:
```python
        entrada = {k: v for k, v in entrada.items() if k == 'termo' or (h := re.match(r'\d+', v)) and {int(h[0]), int(h[0]) % 12} & ditos}
```
depois:
```python
        entrada = dict(entrada)
```
teste: OperadorTests.test_escala_horarios_e_linha [nao verificado]

## 5. BLOQUEIO

Critério aplicado conforme `CLAUDE.md:166`. [nao verificado]

**B1 — mistura de pessoa e RED obrigatório não atendido.** Na terceira linha do RED 1, `SequenceMatcher("joana", "ana").ratio()` vale 0,75. `_quem` aceita Ana, `candidatos` deixa de ser `None`, W-2 é pulado e a ação anterior conserva sua pessoa e escala. O teste exige substituição e ausência de prévia. `app/core/tests/test_ia_operador.py:264`.

Caminho: `/ia/perguntar/` (`app/core/urls.py:19`) → `app/core/views_ia.py:962` → `app/core/intake_operador.py:227` → `app/core/intake_operador.py:141` → `app/core/intake_operador.py:244` → `app/core/views_ia.py:505` → prévia de troca. Havendo confirmação, `app/core/views_ia.py:934` → `app/core/views_ia.py:1102`. Escrita efetiva [nao verificado].

**B2 — regressão de visibilidade.** Uma ação com pessoa definida perde visibilidade. A consulta seguinte de outro assunto pode enviar o nome anterior à mensageria e devolvê-lo no lembrete.

Caminho: `/ia/perguntar/` → `app/core/views_ia.py:962` → `app/core/intake_operador.py:318` → `app/core/intake_operador.py:331` → `app/core/intake_operador.py:365` → `app/core/intake_operador.py:383` → `app/core/intake_conversa.py:70`.

**B3 — regressão na confirmação concorrente.** Requisição com proposta antiga já carregada pode atravessar a trava depois de outra requisição substituir a prévia. A linha persistida existe, a identidade antiga continua inédita na auditoria e seu conteúdo corrente deixou de ser conferido.

Caminho: `/ia/perguntar/` → `app/core/views_ia.py:916` → `app/core/views_ia.py:927` → `app/core/views_ia.py:930` → `app/core/views_ia.py:934`. Interleaving em execução [nao verificado].

**B4 — regressão na unicidade da escala.** A busca conserva somente vinte escalas, mas a autorização da escolha deixou de conferir `total`. Uma candidata compatível além da vigésima pode ficar fora do julgamento.

Caminho: `/ia/perguntar/` → `app/core/intake_operador.py:187` → `app/core/intake_operador.py:188` → `app/core/intake_operador.py:258` → `app/core/views_ia.py:505` → `app/core/views_ia.py:1102`. Existência desse conjunto de escalas em produção [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 07:30 · sessao 785c3eaf5626 · O280 · verificador · origem=Code

RESUMO: sobra 1072 | duvida 750 | cabe não em 60/40 | proximo: completar o corte da sonda | onde: app/ponto/turnos.py:1331

Os números acima são os da classificação original de x_4. A separação definitiva ainda exige informação que x_5 não preserva. [x_4_medida.txt:139; x_5_sonda.py:24-49]

## 1. A REGRA

| Classe | Veredito | Fundamento |
|---|---|---|
| SOBRA | **SOBRA**, quando o par e seu dia estão comprovados | L-085, L-088, L-133 — LEIS.md:119,122,156 |
| V2 | **DÚVIDA DE VERDADE**, quando efetivamente falta a saída | L-088 — LEIS.md:122 |
| V8 | **MISTURADA**. Depende da autoridade que resolveu ou deixou disputado o papel | L-087, L-088 — LEIS.md:121-122 |
| V4 | **MISTURADA**. Depende de haver prova independente do dia | L-085, L-088 — LEIS.md:119,122 |
| V1 | **MISTURADA**. Depende de quais marcas motivaram a recusa | L-087, L-088 — LEIS.md:121-122 |
| V6 | **DÚVIDA DE VERDADE** enquanto a atribuição do par atravessar vínculo | L-132 — LEIS.md:155 |

**a) V8.** Existe autoridade anterior para o caso da ata incompleta. O pareador tradicional recebe a geometria quando a ata não descreve o turno inteiro. Essa cobertura está expressamente registrada na L-087 e implementada em `papel_por_minuto_da_ata`. A fatia 2 passou a publicar a entrada isolada dessa ata. [app/docs/LEIS.md:184; app/ponto/turnos.py:1754-1759]

- O juiz da batida informa o período incompleto e os marcos faltantes. [app/ponto/juiz_batida.py:351-360]
- A L-114 exige certificação pela regra. A L-115 resolve especificamente a saída posterior à pausa fechada, com condições próprias. [app/docs/LEIS.md:158-159; app/ponto/turnos.py:631-698,938-1022]
- No exemplo proposto, se a geometria existente comprova ambos os pares e a ata apenas descrevia parcialmente outro horário, fecham **365 + 305 = 670 min**. No exemplo efetivamente raspado, a volta é 13:57, portanto **669 min**. [x_4_medida.txt:94; app/ponto/turnos.py:1515-1541]
- Se existe disputa efetiva pela saída, permanece com o DP. O corte já existe. [app/docs/CORTES.md:3439; L-088]
- **Frase de separação:** ata incompleta cuja abstenção permite pareamento inequívoco pela autoridade existente é sobra. Papel efetivamente disputado é dúvida.

**b) V4.** A ausência anterior pertence inicialmente ao bloco anterior. Se também impede determinar o dia do segundo, a dúvida alcança ambos. O caso `15 aberto sem prova` exige expressamente essa resposta. [app/ponto/tests/test_o280_bateria_da_lei.py:6501-6502; L-085/L-088]

**c) V1.** A recusa deve alcançar as marcas cuja decisão comprometeu. Uma reivindicação concorrente, uma luz sem batida e uma lâmpada incerta são causas distintas. Havendo par independente comprovado, ele fecha. [app/ponto/turnos.py:1713,1735-1738,1884-1888; L-087/L-133]

**d) V2.** Sim. Entrada realmente nova deixa aberta a primeira. A segunda fecha quando possui saída própria e dia resolvido. [app/ponto/turnos.py:1466-1468; app/docs/LEIS.md:156; L-133]

**e) Ei/S.** Sim. No exemplo 07:00 E, 15:10 Ei, 19:02 S, a manhã fica aberta e a tarde fecha **232 minutos**, confirmados vínculo e dia. [x_4_medida.txt:57; app/docs/LEIS.md:122,156; L-088/L-133]

## 2. OS NÚMEROS

A contagem disponível, antes dos cortes adicionais, é esta. [x_4_medida.txt:4-139]

| Competência | Sobra na sonda | Dúvida na sonda | Total |
|---|---:|---:|---:|
| 10/2026 | 276 | 220 | 496 |
| 11/2026 | 283 | 173 | 456 |
| 12/2026 | 313 | 195 | 508 |
| 01/2027 | 200 | 162 | 362 |
| **Total** | **1.072** | **750** | **1.822** |

Dentro dos 750 estão 396 V2, 191 V8, 102 V4, 60 V1 e 1 V6. Dos V8, 151 são `E, dia alternado completo, recusada False`. São candidatos à sobra, cujo veredito individual está [nao verificado]. [x_4_medida.txt:19-24,42-45,92-105,129-139]

**Cortes que faltam em x_5:**

- `fis = [b for b in t.batidas if b.pk != e.pk]; s = fis[-1] if fis else None` — capturar a saída efetivamente julgada antes de 1561. A última marca pode ser interna. [x_5_sonda.py:25; app/ponto/turnos.py:1548-1561]
- `if (prox.tipo or '').upper()[:1] != 'S':` — distinguir entrada efetiva, eco e marca carimbada pela ata. [x_5_sonda.py:31; app/ponto/turnos.py:1445-1468]
- `do_dia = [b for b in cru if papel.dias.get(minuto(b)) == de]` — registrar todos os papéis, reivindicantes, condição de ata incompleta, resultado geométrico e piso do par. Alternância gravada isoladamente é insuficiente. [x_5_sonda.py:32; L-087]
- `if de in recus: return 'V1 ata recusada no dia', '', s` — registrar motivo da recusa e PKs atingidas. [x_5_sonda.py:34]
- `if da != de and not prova and not longe and papel.vinculos.get(da) == papel.vinculos.get(de):` — distinguir dia civil de dia efetivamente julgado e registrar a saída anterior antes da supressão. [x_5_sonda.py:46]

A tabela definitiva de dúvida verdadeira e sobra está [nao verificado].

## 3. A CAUSA

- Anterior sem saída, mesmo dia (616): retorno antecipado `aberto` em 397, seguido da supressão em 1561. [app/ponto/turnos.py:396-397,1561]
- Anterior sem saída, acima de 26h (96): o retorno em 397 antecede o teto de 399. [app/ponto/turnos.py:396-400]
- Anterior sem saída, outro vínculo (2): o mesmo retorno antecede o corte de vínculo. [app/ponto/turnos.py:396-400]
- Anterior fechado, Ei/S (82): `Ei` perde a distinção de papel interno, `X` pode esconder a ida e `aberto` força borda. [app/ponto/turnos.py:902-904,1321-1337,1422]
- Anterior fechado, None/None (265): `fim_ant` desaparece quando o motivo anterior é `aberto`, mesmo existindo saída. [app/ponto/turnos.py:1331]
- Anterior fechado, dia anterior recusado (11): a interseção em 1331 invalida o fim anterior por inteiro. [app/ponto/turnos.py:1331]
- V8 recuperável: publicação parcial de entrada em ata aberta, que o consumo trata como borda externa. [app/ponto/turnos.py:1754-1759,1315-1319]
- V1 recuperável: a data recusada inteira transforma cada bloco em dúvida. [app/ponto/turnos.py:1558-1561]
- A recuperação posterior de saídas não corrige o motivo já gravado. [app/ponto/turnos.py:1548-1561]

## 4. O DESENHO

Primeiro degrau, restrito à propagação de dúvidas, com estimativa de **44 linhas de produto e 28 de teste** [nao verificado]. [nao verificado]

| Trecho | Alteração | P estimado |
|---|---|---:|
| `vao_da_jornada`, 393-400 | Examinar cortes comprovados de vínculo, entrada nova e envelope mesmo sem fim anterior. Preservar sobreposição e dia indeterminado. | 8 |
| `parear_turnos`, 1321-1337 | Preservar a saída efetiva e distinguir dúvida provisória. Permitir que a autoridade existente reconheça a pausa comprovada durante o consumo. | 12 |
| `parear_turnos`, 1548-1561 | Após os dois fechos existentes, consolidar as ligações com as saídas efetivas, usando `vao_da_jornada`. Preservar a dúvida localizada. | 24 |

O restante envolve autoria e recusa da ata, em `papel_por_minuto_da_ata:1713-1888`. Sua correção dentro das 16 linhas restantes está [nao verificado].

A proteção dos leitores tradicionais cabe nas guardas `jornada_v3` e `separadores_v3`. O único chamador produtivo encontrado de `vao_da_jornada` está dentro do ramo V3. [app/ponto/turnos.py:1316-1334,1553,1755; app/ponto/calculador/dia_e_pares.py:35]

**Casos da bateria em risco:**

- 01–03, 11, 12, 14, 21, 22, 24 — pausas, papéis e virada. [app/ponto/tests/test_o280_bateria_da_lei.py:6485-6516]
- 05–10, 15, 18, 20, 30–32, 34–36 — herança, prova de entrada, vínculo e envelope. [app/ponto/tests/test_o280_bateria_da_lei.py:6489-6528]
- 13, 15 sem prova, 17, 23, 26–29, 33 — dúvidas legítimas, piso e fechos recuperados. [app/ponto/tests/test_o280_bateria_da_lei.py:6499-6525]

## 5. OS CASOS

Minutos dos pares pelas horas raspadas, supondo confirmação do vínculo. Segundos e cadastro integral estão [nao verificado]. Aplicam-se L-085, L-087, L-088 e L-133.

| Cadastro: entrada/saída/pausa | Batidas | Resposta esperada |
|---|---|---|
| 07–19 / 14–15 | 07:00 E, 15:10 Ei, 19:02 S | 232; manhã aberta |
| 07–19 / 12–13 | 06:57 E, 13:35 S(Ei), 18:56 S | 321; manhã aberta |
| 11–23 / 16–17 | 06:58 E, 13:01 S, 13:58 E, 19:00 S | 363 + 302 |
| 10–22 / 16–17 | 09:53 E, 12:51 S(X), 13:52 Ei, 22:07 S | 178 + 495, pausa confirmada |
| 10–22 / 16–17 | 15/12 22:08 S; 16/12 09:56 E, 12:05 S | 129 no dia 16 |
| 10:20–19:29 / 14:40–15:40 | 14/12 07:00 E; 18/12 06:55 E, 13:01 S | 366 no dia 18; anterior aberto |

Fontes dos seis casos e de sua dúvida atual: x_4_medida.txt:54-73. Aprovação após alteração [nao verificado].

**Dois que continuam em dúvida:**

- Sem marcos nem ata: D 23:00 E, D+1 04:00 E, 08:00 S → dois abertos, nenhum minuto fechado até resolver o dia. [app/ponto/tests/test_o280_bateria_da_lei.py:6502]
- Cadastro 18–06, ata com saída incerta: 18:00 E, 06:00 S → zero minutos fechados, uma pendência. [app/ponto/tests/test_o280_bateria_da_lei.py:6499]

## 6. CABE NO TETO?

**Não é possível certificar sobra zero em 60/40 com o dado disponível.** O primeiro degrau ataca a propagação que fundamenta os 1.072 candidatos já classificados como sobra. Seu alcance efetivo permanece [nao verificado]. [app/ponto/turnos.py:1331-1337,1553-1561]

**Recomendação única:** completar a sonda com os cortes acima antes de autorizar a construção. As leis existentes permitem decidir os casos quando os fatos necessários estão disponíveis. [app/docs/LEIS.md:119-122,155-159; app/docs/CORTES.md:3439]

PERGUNTAS DE LEI: 0

## 30/12 07:30 · sessao 7444add69259 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 12 | proximo: leitura final APROVA-DIFF | onde: app/templates/core/partials/_supervisores_script.html:611

**Referências:** S = `app/templates/core/partials/_supervisores_script.html`, T = `app/core/tests/test_smoke_supervisao_campo.py`, Q = `app/templates/core/partials/_supervisores_quadros.html`, D = `app/templates/core/_drawer_generico.html`, V = `app/core/views_supervisao_campo.py`.

### 1. B2 — CURADO

A linha S:611 coincide literalmente com a decisão de x_3 e a aplicação de x_4. A devolução agora exige que o foco esteja no corpo da página ou dentro da gaveta fechada.

### 2. Os três estados do foco

| Foco ao terminar a fila | Resultado |
|---|---|
| Corpo da página | Devolve à seta do supervisor. S:312-318,611. |
| Dentro da gaveta fechada | Devolve à seta, com alternativa no quadro Supervisores. S:312-318,611. |
| Controle externo | Conserva o foco, inclusive durante a releitura. S:269-289,611. |

Escape fecha a gaveta e incrementa sua identidade. A primeira tentativa de devolver o foco encontra a raiz inerte. Ao terminar a fila, S:611 libera a raiz e devolve o foco. D:87-99, S:164,712-718.

Nenhum caminho impeditivo novo identificado na troca. Outra abertura continua protegida pela identidade da gaveta. S:611.

### 3. O teste — PROVA OS DOIS LADOS [nao verificado]

- Casca comum: exige foco na seta depois de Escape. T:1023-1024.
- Casca aplicativo: cria um campo externo, focaliza, escreve e exige a conservação do foco e do texto. T:1023-1024,455-465.
- `y7_rouba` retira precisamente a guarda acrescentada. O dado x_6 registra uma falha no teste correspondente. T:1018-1035. [nao verificado]
- Os dois estados restantes, corpo e interior da gaveta, são cobertos pela condição do código. Sua execução isolada está [nao verificado].

### 4. D4 — PROVADO pelo ensaio fornecido

O `cura_mouse` de x_6 passou nas duas cascas. O ensaio inicia o arrasto pelo mouse do Chromium, comprova a retirada da origem do DOM, verifica o destaque, os pedidos exatos, os números, o cancelamento sem POST e um novo arrasto bem-sucedido. S:491-535, T:400-465. [nao verificado]

A execução manual em produção está [nao verificado].

### 5. Tetos e L-111

- **Produto: 449/450.** Recontagem das entradas de x_5, incluindo S:611. A redução acrescentou zero linhas.
- **Teste: 500/500 informado.** As duas substituições conferem com x_4 em T:1023-1024. Contagem integral contra a base [nao verificado]. [nao verificado]
- A volta direta foi eliminada, inclusive `mostrarVolta` e o terceiro parâmetro. Restam os chamadores válidos em S:460 e `app/templates/colaboradores/partials/_postos_tabela.html`:14.
- Lápide 84 acertada. `app/docs/LAPIDES.md`:1071-1075.
- Permanece na lista o marcador `data-equipe-numero`, com leitores somente de teste localizados. `app/templates/core/partials/_supervisores_moldes_postos.html`:5, `app/core/tests/test_smoke_gaveta_do_posto.py`:107-122.

### 6. Subida

- **Página antiga + servidor novo:** as portas de gravação conservam o contrato. A releitura procura a raiz antiga e a gaveta perdeu elementos esperados pelo script antigo. Pode exigir F5. V:148-201, `app/templates/core/painel_campo.html`:15.
- **Página nova + servidor antigo:** a renderização mista omite controles sem `pode_editar` e sem URL de Habilitar. Uma página nova já aberta pode receber 404 ou falhar na releitura. Q:25-33, S:250,415-416.
- Execução das combinações em produção [nao verificado]. Permanece na lista decidida em x_3.

**Lista:** os dez itens de x_2 mais B1 (aviso concorrente, S:380-382,726) e B2 segundo caminho (Passar com zero postos, S:428,548-551). Sem novo bloqueio demonstrado.

Suíte integral e conferência dos donos em produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:26 · sessao f8504adfe4ae · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | divergencias 1 | observacoes 4 | proximo: conferir a retomada de regularizacoes antes do apply | onde: app/chamados/signals.py:158

**1. Divergência**
- O fechamento da disputa pode disparar regularizações confirmadas, criando, corrigindo ou apagando batidas e acionando o recálculo mensal. Isso impede garantir antecipadamente que o gravado ficará intacto. `app/chamados/signals.py:158`, `app/chamados/services/regularizacao_ext.py:67`, `:139`, `:157`, `app/ponto/registro_batida.py:283`.
- A existência dessas regularizações na disputa indicada pelo dado está [nao verificado]. Conferir antes do apply, conforme `CLAUDE.md:193`.

**2. Comando dos 166**
- Sem `--apply`, somente mede. Exige tranca vigente. `app/chamados/services/competencia_trancada.py:95`, `:192`.
- O fechamento direto do chamado roda com o cartório calado. `app/chamados/services/competencia_trancada.py:202`.
- Fecha também disputa quando o juiz permite. `app/chamados/services/competencia_trancada.py:232`.
- A retirada da aprovação mensal pertence à reabertura financeira, que o comando não chama. `app/ponto/services/fechamento.py:1837`.

**3. Reversão**
- A lista proposta é insuficiente para reversão integral. Faltam `via_encerramento`, `resolvido_em`, urgência anterior e identificação da disputa atingida. `app/chamados/models.py:262`, `:524`, `:2401`.
- Reabrir devolve para `em_analise`, independentemente da situação original. `app/chamados/catalogo/motor.py:113`.

**4. Observações**
- O dado fornecido prevê 166 chamados, uma disputa e quatro respostas destinadas ao DP. Medida atual [nao verificado].
- Arquivo mensal: contrato reduzido e rito compatíveis. Preservar o horizonte de emissão existente. `app/chamados/reconciliador.py:1056`, `.claude/skills/raias-e-pouso/SKILL.md:45`.
- Limpeza: manter também as condições individuais de retirada e a dependência do Chegou e Viu. `app/docs/CORTES.md:2114`.
- Haiku: comparação em cópia autorizada pelo aval fornecido. A proibição anterior de trocar o modelo em produção permanece respeitada. `app/docs/CORTES.md:2953`. Papel atualizado dos dias 29 e 30 [nao verificado].

## 30/12 07:25 · sessao 087e0f936d2f · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir a ultima volta do construtor | onde: CLAUDE.md:162 [nao verificado]

**1. Aval e rito**

- O ponto 1, o novo teto e os dois pousos estão expressamente autorizados. `x_1_aval.txt:1`
- O rito proposto respeita a mão única, a certificação e a publicação. `CLAUDE.md:163-178`, `.claude/skills/raias-e-pouso/SKILL.md:20-21`

**2. Tela sem menu**

- Há precedentes expressos para publicar telas fora do menu antes da validação. `app/docs/CORTES.md:2031-2035,3360-3365`
- Uma rota acessível tem chamador de produção. A L-111 trata de funções sem chamador. `app/docs/LEIS.md:139`
- A autorização é conferida pelo servidor, independentemente do menu. `app/colaboradores/mixins.py:348-388`

**Observações**

1. O recorte deve abranger também a supervisão por empresa. `recortado_por_posto` sozinho cobre apenas `supervisor_posto`. `app/colaboradores/mixins.py:197-199,218-233`
2. O MAPA.md deve ser regenerado quando entram novas portas de escrita. Seu selo independe do menu. `app/core/management/commands/gerar_diagrama.py:861-865`
3. O clique antes do segundo pouso deve contemplar as duas cascas, pela L-072. `app/docs/LEIS.md:101`
4. Permanecem obrigatórios o censo da mão única e os bloqueios por regressão, entrega obrigatória e dúvida. A lista recebe o saldo fora do marco. `CLAUDE.md:166-178`
5. Aval de origem, código de Uniformes, permissões efetivas e selos da árvore candidata [nao verificado].

Nenhuma pergunta de lei nova identificada. `CLAUDE.md:197-207`

## 30/12 07:25 · sessao a623a4016a3c · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: sonda de separacao antes de construir | onde: app/docs/LEIS.md:122

**1. Conferência do aval**

- Ronald autorizou expressamente mais uma volta, com teto de 60 linhas de produto e 40 de teste. A emenda resolve o limite anterior. `x_1_aval.txt:1` [nao verificado]
- A condição de sobra zero é expressa no aval. A certificação pela bateria e pelas propriedades fixas continua obrigatória. `app/docs/LEIS.md:138,159`
- O rito proposto respeita a mão única, a volta intermediária, a verificação independente e o pouso da árvore certificada. `CLAUDE.md:150-177` [nao verificado]

**2. Convivência com a L-088**

- Sim. A L-088 protege o furo verdadeiro. A L-133 confirma que uma entrada pode permanecer aberta enquanto outro par comprovado fecha normalmente. `app/docs/LEIS.md:122,156`
- Saída realmente ausente, papel disputado ou ata efetivamente recusada com dúvida ainda sem solução ficam em aberto. `app/docs/LEIS.md:121-122`
- No exemplo de 04/12, a entrada das 19:01 sem saída demonstrada deve permanecer pendente. O dia 07/12 merece julgamento próprio. `x_4_medida.txt:61` e `app/docs/LEIS.md:119-122`

**3. Observações**

1. A medida soma 1.852 blocos em dúvida, sendo 679 B4, 1.068 sem ida próxima e 105 com ata recusada. A separação definitiva entre sobra e dúvida legítima está [nao verificado]. `x_4_medida.txt:6,18,31,74`
2. A recontagem deve respeitar a autoridade da ata, os cortes de vínculo e as propriedades fixas. Uma saída posterior, sozinha, é insuficiente. `app/docs/LEIS.md:121,138,155`
3. O registro posterior do nascimento do juiz e o código efetivo da fatia 2 estão [nao verificado]. A obrigação de registro permanece. `.claude/skills/paradas-e-avais/SKILL.md:63-65`

## 30/12 07:18 · sessao 263543171c2c · CENTRAL-DE-ACAO-LISTA-F5 · sonda · origem=Code

RESUMO: mesma classe sim | seguram 2 | reduzir | conta final 350/350 e 450/450 | proximo: aplicar a redução e conferir as provas | onde: app/chamados/views.py:240

## 1. A abertura pelo site

**(a) Alcance medido pela sonda fornecida.**

| Período | Chamados | Sem fala gravada | Pessoas |
|---|---:|---:|---:|
| Total | 961 | 789 | 341 |
| Vivos hoje | 286 | 242 | 137 |
| Últimos 30 dias | 56 | 50 | 36 |
| Últimos 60 dias | 102 | 90 | 58 |
| Últimos 90 dias | 225 | 206 | 123 |

Fonte: dado raspado `sonda.py`, hash `a48ecfa0085d0197`. Conferência independente [nao verificado].

Das 137 pessoas, 99 têm fala em outro chamado vivo. Restam 38 sem essa compensação. Se essas falas estão por ler e pertencem à fila padrão [nao verificado]. Pessoas distintas por mês civil [nao verificado]. Minutos e impacto por competência [nao verificado].

**(b) Antes e depois.**

- O resumo antigo mostrava nome, contagens por verbo, data mais antiga e assuntos na expansão. Nenhuma última mensagem ou contagem de mensagens. `app/templates/chamados/partials/_lista_resumo.html:24-90` (base de x_5).
- A detalhada já mostrava a última nota, quando existente, e contava followups. A descrição da abertura ficava fora dessa contagem. `app/templates/chamados/partials/_lista_chamados.html:58-60,89-93`, `app/chamados/services/painel.py:381-390`.
- O DP continua tendo acesso à descrição pelo fio. O chamado elegível continua na lista, agrupado por pessoa, com nome, etapa e dias. `app/templates/chamados/partials/modal_fio.html:500-504`, `app/templates/chamados/partials/_lista_resumo.html:47-65`.
- A peça introduz **Sem conversa** e omite a abertura de Mensagens quando inexiste followup pertinente. Outros chamados da pessoa podem fornecer uma fala. `app/chamados/services/painel.py:238-242,505-521`.

**(c) SEGURA.** A perda de fala na funcionalidade nova viola a entrega obrigatória dos itens 3c e 3d do aval x_1. O PRINCIPIO também bloqueia defeito provado no caminho da fatia. `CLAUDE.md:166-171`. O alcance fornecido supera dez pessoas.

## 2. Menor troca de produto

Inserir imediatamente antes do retorno de sucesso em `app/chamados/views.py:240`.

```python
        _nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

Uma entrada. O import existe na linha 29. A view possui o autor autenticado. O serviço `abrir_chamado_local` não recebe esse autor. `app/chamados/views.py:29,223-240`, `app/chamados/services/abertura.py:19-21`. A chamada segue o molde de `app/api/views.py:2149`.

**Efeitos comprovados pelo código:**

- Fio DP, fio individual e cartão do colaborador exibem o conteúdo duas vezes, na descrição e na nota. `app/templates/chamados/partials/modal_fio.html:500-525`, `app/templates/chamados/fio_colaborador.html:234-255`, `app/templates/chamados/partials/_card_atendimento.html:38-56`.
- Detalhe local e detalhe GLPI do titular também duplicam a apresentação. `app/templates/chamados/detalhe_local.html:75-116`, `app/templates/chamados/detalhe.html:67-108`, `app/chamados/views.py:311-319`.
- Ficha exibe assunto e notas. A descrição não é repetida nesse componente. `app/templates/colaboradores/partials/msgs_lista.html:1-13`.
- Aplicativo recebe descrição e nota no JSON, como já acontece na abertura pelo aplicativo. Renderização nativa [nao verificado]. `app/api/views.py:1124-1155,2137,2149`.
- Relatórios HTML e PDF repetem o texto. `app/templates/relatorios/historico_chamados.html:134-145`, `app/relatorios/pdf_chamados.py:130-149`.
- Não há push adicional na porta da nota. O push da abertura já existe. A nota nasce por ler pelo DP, sem constituir aviso de mensagem nova ao próprio titular. `app/chamados/services/nota.py:85-117`, `app/chamados/services/abertura.py:68-87`, `app/chamados/models.py:1900-1902`, `app/chamados/services/pergunta_no_app.py:134-141`.

Nenhuma asserção de quantidade de notas conflitante encontrada nos testes de abertura web pesquisados. `app/chamados/tests/test_views.py:101-121`, `app/chamados/tests/test_abrir_chamado_caracterizacao.py:51-146`, `app/chamados/tests/test_form_catalogo.py:62-98`. Execução [nao verificado].

A troca cura novas aberturas elegíveis. Os 789 registros anteriores permanecem sem nota de abertura, pois a escrita ocorre somente no POST novo. `app/chamados/views.py:193-240`.

## 3. A linha que sai

Em `app/chamados/services/painel.py:478-479`, substituir as duas atribuições por:

```python
        v = v if (v := _part['mapa'].get(c_id)) in ORD else 'registro'
```

Equivalência para Validar, Cobrar, Decidir, registro, arquivado, histórico, `None` e chave ausente. `app/chamados/catalogo/natureza.py:57-75`, `app/chamados/services/verbos.py:46-52`.

As sobras `g.chamados` e `g.tem_proposta` podem ser simplificadas, mas ambas ocupam linhas com conteúdo necessário. A substituição delas não recupera linha de entrada. `app/templates/chamados/partials/_lista_resumo.html:49,53`.

**Produto: 350 − 1 + 1 = 350/350.** Numstat final [nao verificado].

## 4. Teste [nao verificado]

Em `app/chamados/tests/test_origem_mensagem_dp.py:138`, acrescentar ao final da tupla do laço, antes do fechamento:

```python
, ('abrir', 'chamados', {'assunto': 'Dúvida web', 'descricao': 'Abertura web do titular'})
```

Na linha 140, substituir pela asserção:

```python
            self.assertIsNone(self._origem(ChamadoColaborador.objects.get(followups__conteudo=dados['descricao']), dados['descricao'], 'pessoa', 'colaborador', titular).lido_dp_em)
```

O teste passa pela porta real e exige uma nota com autor, origem e leitura corretos. `app/chamados/tests/test_origem_mensagem_dp.py:61-69`. As provas da Central já exercitam esses campos. `app/chamados/tests/test_central_rapida.py:126-179`.

**Teste: 450 − 1 + 1 − 1 + 1 = 450/450.** Numstat final [nao verificado]. [nao verificado]

## 5. GLPI

**LISTA.** A integração remota preexistente grava comentários diretamente no GLPI, enquanto a Central consulta notas locais. A cura envolve também a composição do detalhe para evitar duplicidade. Ocorrência efetiva de comentário perdido em produção [nao verificado]. `app/chamados/views.py:315-319,330-364`, `app/chamados/services/painel.py:505-514`, `CLAUDE.md:169-174`.

## 6. Decisão

**REDUZIR**, conforme `CLAUDE.md:232-235,277-281`.

Lista fechada de alterações:

- Produto: `views.py:240` e `painel.py:478-479`.
- Teste: `test_origem_mensagem_dp.py:138,140`. [nao verificado]

Refazer RED da abertura web, conferência de autoria, leitura, inclusão em Mensagens e última fala, exclusão da nota automática, ensaio externo integral, numstat e suíte do comboio. A duplicação visual demonstrada deve constar expressamente da conferência de regressão antes do pouso. `CLAUDE.md:166-175`. Resultados [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:13 · sessao ec95f9a38698 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 8 | proximo: separar 3f e devolver o restante ao Ronald | onde: app/chamados/views.py:240

## 1. Os dois pontos de x_2

**CURADO — desaparecimento da fala nova por coincidência com a nota antiga.**

As três portas corrigidas gravam `pessoa` e preservam `autor_tipo='colaborador'`.

| Porta de produção | Escrita conferida |
|---|---|
| Abertura pelo aplicativo | `app/api/urls.py:87` → `app/api/views.py:2149` |
| Resposta pelo detalhe | `app/chamados/views.py:612` → `app/chamados/services/acoes_chamado.py:354-355` |
| Solicitação de benefício | `app/colaboradores/urls.py:74` → `app/colaboradores/views.py:2350` |

A porta comum conserva a origem recebida. A exclusão pelo conteúdo antigo exige origem vazia. Portanto, mesmo a frase integral da nota antiga passa a aparecer como fala humana. `app/chamados/services/nota.py:89-108`, `app/chamados/services/painel.py:505-514`.

**FALTA — Pronto integral.** O ensaio de volume no navegador foi apresentado. Permanecem lacunas nas asserções e nas provas visuais, discriminadas no item 4. `CLAUDE.md:168-171`.

## 2. Quem lê `origem_mensagem_dp`

**CURADO.** Nenhum leitor de comportamento encontrado interpreta isoladamente `pessoa` como autoria do DP.

| Leitor | Resultado |
|---|---|
| Central | Distingue colaborador e DP pela autoria. Usa a origem para excluir notas automáticas. `app/chamados/services/painel.py:505-514` |
| Ficha | Exibe os followups e utiliza a projeção do aplicativo. `app/colaboradores/views.py:1192-1194` |
| Aplicativo e aviso de mensagem nova | Exigem simultaneamente `autor_tipo='dp_rh'`, `origem_mensagem_dp='pessoa'` e leitura nula. `app/chamados/services/pergunta_no_app.py:134-150`, `app/api/views.py:1126-1140` |
| Fio do colaborador | Utiliza o mesmo predicado de mensagem nova. `app/chamados/services/fio.py:651-653` |
| IA | O histórico atribui autoria por `autor_tipo`. `app/chamados/services/historico.py:64-85`, `app/api/views_mensageria.py:2176` |
| Relatório | Lê conteúdo, horário e usuário autor. `app/relatorios/pdf_chamados.py:138-149` |
| Aviso de questionário pendente | Consulta perguntas pendentes. `app/chamados/services/aviso_pendencia.py:7-19` |
| Arquivo legado | A consulta de origem nula exige autoria DP/RH. `app/chamados/views_arquivar.py:220-221` |
| Regra de limpeza de dados | Classifica o campo como código fechado. `bin/sombra_regras_pessoais.py:216` |

## 3. Escritores

**CURADO — escritores locais de FollowupChamado.** Além das três portas corrigidas, a resposta pelo aplicativo e pelo fio já declaram `pessoa`. `app/api/views.py:994`, `app/chamados/views.py:1268`.

Os demais escritores com origem vazia acrescentam texto obrigatório próprio.

- Disputa — `app/chamados/services/disputa_emissao.py:1822-1829`.
- Declaração — `app/chamados/services/declaracao_texto.py:224,464-466`.
- Resposta tardia — `app/chamados/services/resposta_tardia.py:53-54`.
- Regularização e anuência — `app/ponto/services/regularizacao.py:137-139`, `app/ponto/services/triagem_batida.py:371`.

A mensageria e o WhatsApp examinados possuem portas de envio. Não encontrei recepção de texto do colaborador que grave FollowupChamado. `mensageria/config/urls.py:10-17`, `mensageria/nucleo/whatsapp.py:28-61`, `app/api/views_mensageria.py:491-508`.

### Bloqueio 1 — FALTA: texto livre pela abertura web

Há outra porta de produção cuja fala fica completamente fora da consulta da última mensagem.

`app/chamados/urls.py:12` → `app/chamados/views.py:194-240` → `app/chamados/services/abertura.py:47-66`.

A abertura web grava o texto em `ChamadoColaborador.descricao`. O aplicativo grava também uma nota humana. A consulta de Mensagens e a última fala consultam exclusivamente FollowupChamado. Uma solicitação web nova, sem resposta posterior, pode aparecer como **Sem conversa**, sem integrar Mensagens. `app/api/views.py:2149`, `app/chamados/services/painel.py:238-242,505-521`, `app/templates/chamados/partials/_lista_resumo.html:62`.

**Conserto literal proposto**, depois da guarda de `local is None`, antes do retorno em `app/chamados/views.py:240`:

```python
from chamados.services import nota as _nota
_nota.anexar_ocorrencia(local, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

**DIFERE — GLPI.** A rota de comentário também aceita texto livre do titular, porém envia diretamente ao GLPI. A leitura local da Central não alcança esses comentários. `app/chamados/urls.py:14`, `app/chamados/views.py:330-364`, `app/chamados/services/painel.py:505-514`.

Para essa porta, a cura precisa registrar a fala local após o sucesso do envio, pela mesma chamada acima, usando `conteudo` e o chamado vinculado ao ticket. Também precisa evitar duplicidade na composição `followups + followups_locais`. `app/chamados/views.py:315-319,340-356`. A integração efetiva com GLPI e a cura completa permanecem [nao verificado].

## 4. Ensaio de x_7

| Exigência de x_3 | Veredito |
|---|---|
| 1. Volume e primeiras 25 pessoas | **CURADO** pelo resultado apresentado de 600 pessoas e 6.030 chamados, com comparação da ordem completa da primeira página. Execução independente [nao verificado]. |
| 2. Pílulas e recortes | **FALTA** na comprovação dos recortes exatos. `app/chamados/services/painel.py:330-350` |
| 3. Última fala, hora, negrito e ponto | **CURADO** pelo resultado apresentado. `app/templates/chamados/partials/_lista_resumo.html:60-63` |
| 4. Abrir, marcar como lida e atualizar | **CURADO** pelo resultado apresentado, inclusive a passagem de 274 para 273 pessoas. `app/chamados/views.py:1040` |
| 5. Setas em página nova | **FALTA** na comprovação das linhas exatas da página de destino. `app/templates/chamados/partials/_paginacao_chamados.html:6-11` |
| 6. Tempo, lote e fotos | **CURADO** quanto aos tempos posteriores e à ausência da chamada do lote, conforme o dado. **FALTA** quanto à prova visual integral e à medida anterior na mesma cópia de volume. [nao verificado] |

Os tempos fornecidos atendem ao aval. A abertura ficou em 0,186 s no comum e 0,260 s no pior. O maior tempo das trocas foi 0,164 s. Medição independente [nao verificado].

### Bloqueio 2 — FALTA: asserções que aceitam tela errada

Na fonte fornecida em x_7:

- `test_600_pessoas_seis_itens` aceita recortes incorretos de Validar, Cobrar e Decidir se a lista continuar exibindo as três etiquetas. A cena tem os três verbos nas 600 pessoas. A procura por texto e a quantidade de páginas podem continuar corretas. [nao verificado]
- `test_seta_em_pagina_nova` compara IDs de `.hx-grp`. No modo detalhado, os dois conjuntos ficam vazios. Uma tabela que repetisse a primeira página passaria nessa comparação. O ensaio também não confere `data-pagina` da resposta. [nao verificado]
- `test_tempo_de_servidor` imprime os tempos sem impor os limites por asserção. Os números apresentados, apesar disso, estão dentro do aval. [nao verificado]
- `test_ensaio_fotos` percorre somente lista e conversa. A opção `foto=arquivados` existe na sonda, mas não é utilizada. A fotografia da terceira tela distinta permanece [nao verificado].
- Os três mutantes comprovam a gravação da origem, conforme x_7. O teste usa textos genéricos nas três portas corrigidas. A execução com a frase integral antiga, pedida em x_3, permanece [nao verificado]. `app/chamados/tests/test_origem_mensagem_dp.py:137-140`.

**Conserto literal mínimo das provas**, nas fontes do ensaio externo:

```javascript
lido.pagina = um('#filtros-efetivos').dataset.pagina;
lido.chamados = [...document.querySelectorAll('.linha-chamado')]
    .map(r => r.dataset.chamadoId);
```

```python
self.assertEqual(dois['pagina'], '2')
self.assertFalse(set(um['chamados']) & set(dois['chamados']))
self.assertEqual((len(dois['ids']), dois['linhas']),
                 (25, 0) if nome == 'resumo' else (0, 14))
self.assertLessEqual(statistics.median(tempos[1:]), 0.5)
self.assertLessEqual(max(tempos[1:]), 1.0)
```

```python
for nome, consulta in (
    ('lista', ''), ('conversa', '?foto=conversa'),
    ('arquivados', '?foto=arquivados'),
):
```

Ainda é necessário comparar IDs e contagens por verbo contra a cena preparada, incluindo pessoas sem o verbo selecionado, e repetir as três portas com a frase antiga integral. `app/chamados/tests/test_central_rapida.py:136-175`, `CLAUDE.md:168-171`.

## 5. Verbo desconhecido

**CURADO para todo valor produzido em produção.** O juiz devolve `validar`, `cobrar`, `decidir`, `None`, `arquivado` ou `historico`. Todos mantêm a resposta anterior após a redução. `app/chamados/catalogo/natureza.py:57-75`, `app/chamados/services/verbos.py:46-52`, `app/chamados/services/painel.py:478-479`.

**DIFERE para valores arbitrários em memória.** Uma lista vazia antes caía em `registro` pelo `or`. Agora causaria `TypeError` na consulta ao dicionário. Não há produtor pertinente desse valor. LISTA. `app/chamados/services/painel.py:475-479`.

## 6. Mesma classe

- **Bloqueio 1 — mesma classe sim.** A fala humana omitida reaparece por outra porta, agora pela ausência de nota local. As três portas de x_2 estão curadas. `app/chamados/views.py:223-240`, `app/chamados/services/painel.py:505-514`.
- **Bloqueio 2 — mesma classe sim.** Continua incompleta a comprovação do Pronto obrigatório. `CLAUDE.md:168-171`.

## 7. L-111 e teto

**DIFERE.** Permanecem duas portas antigas de arquivamento sem chamador de interface encontrado. As rotas continuam registradas. Uso externo efetivo [nao verificado]. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

Também restaram duas referências sem produtor no resumo, `g.chamados` e `g.tem_proposta`. O primeiro saiu do contexto e a proposta passou à consulta assíncrona. `app/chamados/services/painel.py:482-521`, `app/templates/chamados/partials/_lista_resumo.html:49,53,76-83`.

| Teto | Conta projetada pelos anexos |
|---|---:|
| Produto | 350/350 |
| Testes | 450/450 | [nao verificado]

A compensação adicional dos testes em x_5 recupera quatro linhas para as quatro entradas. O numstat independente contra a base permanece [nao verificado]. [nao verificado]

## 8. Menor pedaço que sobe sozinho

**Item 3f**, retirando a abertura automática da primeira conversa e conservando a abertura explícita pelo usuário. A guarda `so_filtro=1` pertence ao mesmo recorte. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_paginacao_chamados.html:6-11`.

A certificação desse recorte separado permanece [nao verificado]. O teto encerrado impede outra volta desta fatia. `CLAUDE.md:277-281`.

## LISTA — 8 itens

1. Contagens antigas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X com verbo Mensagens. `app/templates/chamados/painel_gestao.html:606-610`.
3. Saldo de foco e rolagem de x_2. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidência integral de falas históricas sem origem. `app/chamados/services/painel.py:509-513`.
5. Botão Devolver após recusa concorrente. `app/chamados/views_arquivar.py:90-91`.
6. Portas antigas de arquivamento. `app/chamados/urls.py:41-43`.
7. Verbo vazio não hashável, somente em memória. `app/chamados/services/painel.py:478-479`.
8. Referências residuais do antigo resumo. `app/templates/chamados/partials/_lista_resumo.html:49,53`.

PERGUNTAS DE LEI: 0

## 30/12 07:11 · sessao 4f2801d2fc85 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 6 | encerrar | entram 0 de produto e 0 de teste | proximo: separar as curas independentes e encaminhar o saldo ao DP | onde: CLAUDE.md:280 [nao verificado]

## 1. Mesma classe

| Achado | x_4 | x_3 | Classe |
|---|---|---|---|
| P1 | «Deduplicação ainda permite fabricar batida» | «A mesma tentativa ainda pode fabricar outra batida» | Sim. `app/ponto/registro_batida.py:202–246` |
| P2 | «Pode gravar com deslocamento indevido» | «A marca também pode absorver um toque verdadeiro» | Sim, integridade da batida, com caminho novo. `app/ponto/registro_batida.py:203–209` |
| P3 | «Aba antiga ainda pode atribuir autoria indevida» | «A identidade local ainda pode estar vencida» | Sim. `app/static/pwa.js:93–128` |
| P4 | «Pode deixar a guarda presa» | «A leitura do banco pode prender até a batida com rede» | Sim. `app/templates/ponto/bater_ponto_v2.html:383–414` |
| P5 | «Publicação incompatível» | «Convivência de versões» | Sim. `bin/deploy.sh:252–255,335–351` |
| P6 | «Prova obrigatória integral permanece» | «Prova obrigatória» | Sim. `CLAUDE.md:175–177` |

## 2. Julgamento individual

**P1 — Repetição simultânea.**

- (a) Quatro condições: duas abas, mesmo item elegível, relógio ainda adiantado e ambas as consultas concluídas antes da primeira escrita. Cada aba pode receber um `agora` diferente. A janela crítica termina na primeira gravação, sem duração medida. `app/static/pwa.js:176–206`; `app/api/hora_do_aparelho.py:148–153`; `app/ponto/registro_batida.py:202–246`.
- (b) O ar também pode duplicar nesse encontro. A hora crua segue no formulário e inexiste guarda entre abas. A peça melhora a repetição sequencial. Anexo x_7, lado menos de `app/static/pwa.js:107–179`.
- (c) Concorrência anterior à peça. A tentativa imediata, a periódica e a recuperação do 500 acrescentam oportunidades de repetição. `app/static/pwa.js:142,406`; `app/templates/ponto/bater_ponto_v2.html:401–409`.
- (d) **Segura.** Pode fabricar duas batidas gravadas para um toque. O teste concorrente congela a mesma hora efetiva. Reprodução com horas diferentes e ocorrência real [nao verificado]. `app/core/tests/test_batida_sem_rede.py:119–123`; `CLAUDE.md:166–171`.

**P2 — Absorção de toque verdadeiro.**

- (a) Três condições: dois toques distintos do mesmo colaborador, igualdade exata da marca e segundo toque alcançando o escritor fora das janelas anteriores. Um acerto do relógio ou do gap pode repetir o valor. A igualdade alcança todo o histórico. `app/static/pwa.js:108–127`; `app/ponto/registro_batida.py:189–209`.
- (b) Para dois toques online com horas efetivas distintas, o ar é melhor nesse encontro. Sua chave usa colaborador e hora efetiva. Anexo x_7, lado menos de `app/ponto/registro_batida.py:198`.
- (c) Regressão da última volta. A hora errada na fila já existia, mas a igualdade durável da marca introduziu a absorção adicional. `app/ponto/registro_batida.py:203–209`.
- (d) **Segura pela dúvida de integridade.** O produtor existe. Coincidência real de milissegundos [nao verificado]. A prova também aceita uma batida às 11h40 para toque às 11h30 quando a primeira escrita falha. `app/core/tests/test_batida_sem_rede_desfecho.py:101–114`; `CLAUDE.md:166–171`.

**P3 — Autoria durante o logout.**

- (a) Quatro condições: aba antiga de A, logout, toque de outra pessoa antes da limpeza local e retorno posterior de A. A janela vai do encerramento da sessão à conclusão da gravação local da identidade. Seu limite [nao verificado]. `app/core/views.py:86–91`; `app/templates/login.html:8`; `app/static/pwa.js:93–128,193`.
- (b) O ar é pior. Pode entregar a pendência a qualquer sessão seguinte. A peça restringe o destinatário à identidade guardada, embora esta possa estar errada. Anexo x_7, lado menos de `app/static/pwa.js:107–155`; `app/api/identidade_da_batida.py:8–14`.
- (c) Mistura preexistente, parcialmente curada. A dependência da identidade local foi introduzida pela peça. `app/static/pwa.js:93–128`.
- (d) **Segura.** A batida pode chegar ao espelho de outra pessoa silenciosamente. Compartilhamento físico na produção [nao verificado]. `CLAUDE.md:166–171`.

**P4 — Espera do IndexedDB.**

- (a) Duas condições: tocar na página identificada e a leitura do gap permanecer pendente após abrir o banco. A abertura tem cinco segundos de prazo. A leitura subsequente carece de prazo próprio. `app/static/pwa.js:52–90`; `app/templates/ponto/bater_ponto_v2.html:383`.
- (b) O ar é melhor nessa situação específica, pois inicia o envio online sem essa leitura. Anexo x_7, lado menos de `app/templates/ponto/bater_ponto_v2.html:375–395`.
- (c) Regressão da última volta, introduzida pela marca corrigida. `app/templates/ponto/bater_ponto_v2.html:383–393`.
- (d) **Segura.** A promessa pendente impede alcançar o POST e o `finally`. Ocorrência física [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:383–414`; `CLAUDE.md:167–171`.

## 3. Hipótese da marca crua

Fecha P4 no caminho direto com rede. A guarda offline continua dependente do IndexedDB. `app/static/pwa.js:115–135`.

| Arquivo e linha | Antes | Depois |
|---|---|---|
| `app/templates/ponto/bater_ponto_v2.html:383` | `var gap=...` | Retirar |
| `app/templates/ponto/bater_ponto_v2.html:393` | `fd.set('marca_toque', new Date(instante+gap).toISOString());` | `fd.set('marca_toque', new Date(instante).toISOString());` |
| `app/templates/ponto/bater_ponto_v2.html:409` | `..., instante, r?.status===409, gap);` | `..., instante, r?.status===409);` |
| `app/static/pwa.js:115` | `autoriaIncerta = false, gapDoToque)` | `autoriaIncerta = false)` |
| `app/static/pwa.js:118` | `abrirDB(), gapDoToque ?? lerConfig('ntp_gap').catch(() => 0),` | `abrirDB(), lerConfig('ntp_gap').catch(() => 0),` |
| `app/static/pwa.js:127` | — | `marca: new Date(instanteDoToque).toISOString(),` |
| `app/static/pwa.js:206` | `form.append('marca_toque', b.timestamp);` | `form.append('marca_toque', b.marca || b.timestamp);` |

**Conta da hipótese:** seis linhas entram, seis saem. `gapDoToque` sai junto. O saldo estimado permanece 61/80 de produto, considerando as linhas modificadas na última volta. Numstat contra `d41d81a2c` [nao verificado].

- **1 minuto:** pode encontrar pela janela temporal ou pela marca.
- **6 minutos:** encontra pela marca quando alcança o escritor.
- **40 minutos:** igualmente, mesmo com a hora efetiva retroativa.

Os três resultados pressupõem primeira gravação concluída com a mesma marca crua. `app/api/views_core.py:539–554`; `app/ponto/registro_batida.py:202–209`.

`hora_do_aparelho` continua recebendo a hora corrigida da fila e campo vazio no envio direto. O escritor passa a conservar a hora crua em `timestamp_dispositivo`. `app/static/pwa.js:205–206`; `app/api/views_core.py:517–519,680–681`; `app/ponto/models.py:80`.

A revisão offline mostra a hora crua. `descartadas()` pode contar divergências já compensadas pelo gap e batidas online sem trilha correspondente. `app/templates/ponto/batidas_offline_pendentes.html:71–75`; `app/api/hora_do_aparelho.py:135–186`.

O teste existente da pergunta perde o último `0` de `na_fila`. A cena online pode substituir a leitura do banco por promessa pendente antes do toque, conservando seu tamanho. Execução dessas alterações [nao verificado]. `app/ponto/tests/test_pergunta_da_batida_repetida.py:178`; `app/core/tests/test_batida_sem_rede_desfecho.py:152–160`.

## 4. P1 — Exclusão entre abas e primeira resposta perdida

A transação IndexedDB existente protege a confirmação de autoria. O envio HTTP ocorre depois de encerrada a leitura da fila. `app/static/pwa.js:148–174,184–215`.

Retirar o temporizador diminui encontros, mas duas abas ainda recebem `online`. Retirar os demais gatilhos elimina a sincronização da entrega. `app/static/pwa.js:142,404–420`. Exclusão entre abas por simples retirada [nao verificado].

A primeira API pode devolver `ja_registrada` antes de chegar ao escritor. Perdida essa resposta, a fila reapresenta a marca ausente do banco. Com relógio dez minutos adiantado, um reenvio depois de seis minutos pode ultrapassar a janela original e gravar outra batida. `app/api/views_core.py:539–554`; `app/api/hora_do_aparelho.py:148–153`; `app/ponto/registro_batida.py:237–239`.

O ar também apresenta esse risco quando o `fetch` rejeita. A peça amplia o caso aos desfechos HTTP inconclusivos. Anexo x_7, lado menos de `app/templates/ponto/bater_ponto_v2.html:386–405`.

## 5. P3 — Custo das retiradas

- Tirar apenas o **Sim** impede a recuperação pessoal das pendências sem dono, incluindo as da casca neutra. A atribuição automática vencida continua possível. `app/static/pwa.js:116–128,246–258`.
- Tirar apenas a autoria automática obriga também o usuário correto a confirmar cada pendência. O Sim pela aba vencida continua possível. `app/static/pwa.js:122,156,253`.
- Tirar ambos encaminha todas as pendências novas ao DP, sacrificando a função central aprovada. `app/static/pwa.js:193,246–263`.

A medida fornecida registra 55 pessoas expostas, 43 exclusivamente pelo site, zero chegadas identificadas pela fila e um 500. Quantidade de pessoas que precisariam confirmar, compartilharam aparelho ou perderam batida [nao verificado]. Não há medida suficiente para quantificar o custo de nenhum dos dois lados.

## 6. Publicação e prova

**P5:** os dois elos bastam para impedir fila nova chegando à API antiga, desde que a saída dos workers anteriores seja demonstrada e a reversão preserve as portas compatíveis. `bin/deploy.sh:330–351`. Abas antigas ainda usam o protocolo anterior aceito pelo servidor. `app/api/identidade_da_batida.py:8–10`.

**P6:** o portão continua pendente. Suíte integral e leitura final obrigatórias. A casca começa desligada até o ensaio físico. `CLAUDE.md:175–177`; `app/config/settings/base.py:168`. Execução final [nao verificado].

## 7. DECISÃO — ENCERRAR

**DECIDIDO PELA LEI, CLAUDE.md:270–281: encerrar pela saída do item (3) | contestável.**

A redução suficiente retiraria a marca durável, o reenvio automático e a atribuição das pendências. Um colaborador correto perderia a recuperação automática que hoje pode funcionar. `app/static/pwa.js:115–229`; `app/ponto/registro_batida.py:202–209`.

A hipótese crua cabe no orçamento informado, mas mantém P1, P2 e P3. Portanto, sobra caminho conhecido de bloqueio. A peça assim reduzida também permanece pior que o ar no encontro de P2. `app/ponto/registro_batida.py:203–209`; `CLAUDE.md:166–171`.

**Candidatos a pouso independente:** liberação do botão no `finally`, tratamento limitado de câmera e GPS na batida direta e proteção contra recarga destrutiva. `app/templates/ponto/bater_ponto_v2.html:333–342,369–414`; `app/static/pwa.js:46,519`. Prova desses recortes isolados [nao verificado].

O saldo informado é 19 linhas de produto e zero de teste. Nenhuma publicação está liberada pelo portão atual. `CLAUDE.md:175–177`. [nao verificado]

## 8. Lista para registro

- P1 — Repetição concorrente e resposta de recusa perdida. `app/ponto/registro_batida.py:202–246`.
- P2 — Marca temporal pode absorver toque distinto. `app/ponto/registro_batida.py:203–209`.
- P3 — Autoria atribuída durante logout em outra aba. `app/static/pwa.js:93–128`.
- P4 — Leitura local pode prender o toque. `app/templates/ponto/bater_ponto_v2.html:383`.
- Reconexão coletiva e recusas persistentes. `app/static/pwa.js:192–226,406`.
- Idade calculada com gap sobre hora crua. `app/static/pwa.js:146,246`.
- Triagem online sem recuperação da queda. `app/templates/ponto/triagem/apto.html:247`.
- Contador de horas descartadas perde correspondência com a trilha. `app/api/hora_do_aparelho.py:156–186`.
- Gestão pode abrir IndexedDB legado. `app/static/pwa.js:95–96`.
- Produtor do evento `sync-batidas` e renderizador da tela antiga [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 07:10 · sessao b85f0c107b66 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 1 | reduzir | acrescentam 0 de produto e 0 de teste | proximo: redução do alcance da devolução de foco | onde: app/templates/core/partials/_supervisores_script.html:611

Referências: S = `app/templates/core/partials/_supervisores_script.html`, V = `app/core/views_supervisao_campo.py`, T = `app/core/tests/test_smoke_supervisao_campo.py`.

### 1. Mesma classe?

| Comparação | Decisão | Trechos dos laudos fornecidos |
|---|---|---|
| B1 × D1 | Sim | D1: «Desfazer pode devolver o posto errado». B1: «O aviso confirmado pode desaparecer». Mesma concorrência entre tratadores, consequência menor. S:378-383,726. |
| B2 × D3 | Sim | D3: «Regressão do foco do teclado». B2: «Devolução do foco ainda incompleta». S:428,611. |

### 2. B1 — Lista

O caminho existe pelo código.

1. Uma primeira vinculação termina e publica sua confirmação. S:355-378.
2. Outra gaveta de posto registra uma mudança e seu fechamento dispara `postos:mudaram`. `app/templates/colaboradores/partials/_gaveta_posto_script.html`:156-174,251-277.
3. Durante essa releitura, outra vinculação termina com exatamente a mesma frase da primeira. S:238-259,344-380.
4. A última releitura falha e o primeiro tratador substitui a confirmação pelo aviso genérico. S:726. O segundo tratador encontra texto diferente e nada publica. S:381-382.

São quatro condições encadeadas. A janela é a releitura pendente, prolongada pelos pedidos sucessivos. Cada pedido tem prazo configurado de 60 segundos. Frequência real [nao verificado]. S:155-159,238-259.

**Perda:** a frase de confirmação e o Desfazer, cuja retirada na falha da releitura já foi decidida na redução anterior. A segunda gravação já foi confirmada pelo servidor e aplicada aos quadros. Um F5 bem-sucedido recupera os dados atuais. S:355-382,726, `app/core/views_painel_campo.py`:113-135.

O tratador anterior à obra já substituía o aviso pelo erro genérico quando a releitura da gaveta falhava, conforme x_6, trecho removido correspondente a S:726.

### 3. B2 — Primeiro caminho — Segura

1. Uma fila está em trânsito. A pessoa abre a gaveta do supervisor e toca Passar. S:342-355,579-581,607-611.
2. Fecha a gaveta durante a espera. A tentativa imediata de devolver o foco encontra a raiz inerte. S:164,315,712-718.
3. Abre o Copiloto e começa a digitar. `app/templates/core/_copiloto.html`:122,183-193.
4. A fila termina enquanto esse campo tem foco. S:378,611 devolve o foco à seta do supervisor, retirando-o da digitação.

São quatro condições encadeadas, além da disponibilidade do Copiloto. Todas precisam ocorrer antes do encerramento da fila. S:611, `app/templates/base.html`:291-302.

**Perda:** o lugar do cursor. O texto já digitado permanece no campo, mas a digitação seguinte pode deixar de chegar a ele. A fila grava normalmente, Passar é abandonado e um F5 bem-sucedido confirma os dados. S:355-378,611-613.

### 4. B2 — Segundo caminho — Lista

1. Retirar o último posto de um supervisor que conserva conta ativa. S:331-355,367-369.
2. Antes da resposta, abrir sua gaveta ainda com carga positiva e tocar Passar. S:579-581,607-611.
3. A resposta reduz a carga a zero e esconde Passar. S:52-53,369,548-551.
4. A espera termina e `passar` formula uma pergunta com zero postos. Cancelar tenta focalizar o botão escondido. S:419-428.

A janela exige a abertura da gaveta e o pedido de Passar antes da confirmação da última retirada. S:607-618.

**Perda:** um diálogo desnecessário e um destino inadequado de foco ao cancelar. Zero é a carga correta naquele momento. A retirada permanece gravada e o F5 bem-sucedido mostra essa carga. S:355-369,419-428.

**Se confirmar:** S:430 envia `visto` vazio. V:125-134 produz `{}`. V:167-181 trava as ligações do supervisor e verifica se ele ganhou algum posto. Se ganhou, recusa. Caso contrário, responde «Os postos já estavam assim.», sem ato. Nenhum posto é movimentado.

### 5. Aplicação literal do aval

| Palavra do aval (x_1) | B1 | B2 primeiro | B2 segundo |
|---|---|---|---|
| Posto muda de dono sem pedido | Não | Não | Não |
| Destinatário recusado pela porta | Não | Não | Não |
| Conta nasce sem pessoa | Não | Não | Não |
| Não superusuário cria conta | Não | Não | Não |
| Número errado | Não | Não | Não |
| Clique perdido | Não | Não demonstrado | Não |
| O que funciona no ar e a obra quebrou | Não demonstrado | Regressão da volta, abaixo | Não demonstrado |

Fundamento das classificações: S:355-383,419-430,611-618,726, V:148-201. Os três caminhos examinados sequer acionam a criação de conta de S:388-416.

### 6. A regressão de S:611

**Sim.** Antes da redução x_5, a liberação da espera apenas executava `ocupar(false)`. O campo externo que já tivesse recebido foco o conservava. A nova devolução incondicional quanto ao foco atual introduziu B2 no primeiro caminho. S:611.

O x_6 mostra que o antigo Soltar perguntava antes de gravar, sem essa espera anterior à pergunta. Mostra também uma devolução semelhante após a gravação antiga, correspondente a S:228. A ausência de qualquer roubo de foco no ar está [nao verificado].

A regressão criada especificamente pela volta está demonstrada pela troca de S:611 e segura pelo PRINCIPIO (`CLAUDE.md`:168-173).

Entre os dois estados anteriores, prefiro o atual. Ele resolve a perda ordinária do foco ao fechar a gaveta durante a espera. Retirar toda a troca ressuscita D3. S:312-318,611,712-718. Preservar o foco externo resolve a colisão.

### 7. DECISÃO — REDUZIR

| Local | Antes | Depois | Linhas adicionais |
|---|---|---|---:|
| S:611 | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1) devolverFoco(contexto.origem); }` | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1 && (document.activeElement === document.body \|\| drawer.contains(document.activeElement))) devolverFoco(contexto.origem); }` | 0 |

A condição adicional restringe a devolução aos casos em que o foco permanece no corpo ou na gaveta. Novo caso possível: um controle externo que recebeu foco incidentalmente conserva esse foco. A ocorrência efetiva está [nao verificado]. S:312-318,611.

**Teste sem aumentar o arquivo:** [nao verificado]

- T:1023-1024: aproveitar as duas cascas já exercitadas pelo teste. Em uma, conservar a prova original de devolução à seta. Na outra, após Escape, focalizar um campo externo à raiz, liberar `fila` e verificar que o campo conserva foco e texto. T:455-465,1018-1035. [nao verificado]
- Saldo de zero linhas contra a base, pois S:611 e T:1023-1024 já pertencem às trocas de x_5. A contagem integral independente permanece [nao verificado].

### 8. BACKLOG — próxima mudança da tela

- Preservar a confirmação da última gravação quando falhar uma releitura concorrente iniciada pela gaveta do posto. S:380-382,726.
- Dispensar Passar quando a fila esvaziar a carga durante a espera e devolver o foco a um controle visível. S:428,548-551,611-618.

A lista anterior de x_2 permanece. A linha própria F3 ainda falta entre os registros localizados. `app/docs/BACKLOG.md`:3085-3086.

**Saldo:** 449 linhas de produto e 500 de teste, conforme o dado informado. A redução preserva esse teto e atende ao LACO e à ENTRADA-DE-OBRA, item 5. `CLAUDE.md`:231-235,277-281. [nao verificado]

Após a troca, nenhum caminho impeditivo adicional foi demonstrado entre B1 e B2. Suíte, ensaio físico e leitura final [nao verificado], excluídos da contagem. S:378-383,428,611,726. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 07:06 · sessao 27c039d5ba84 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 6 | lista 8 | proximo: reduzir mediante aval ou encerrar a obra | onde: app/ponto/registro_batida.py:202

A marca resolve a repetição sequencial de uma batida que efetivamente chegou a ser gravada. O código ainda permite fabricar outra batida ou absorver um toque novo em determinadas situações. `app/ponto/registro_batida.py:189-209,235-246`.

A casca desligada reduz a exposição, mas a fila da v2 continua habilitada. `app/config/settings/base.py:168`; `app/static/pwa.js:406`.

## 1. Conferência das decisões

| Decisão | Veredito | Caminho de produção |
|---|---|---|
| E-1 | **DIFERE** | Marca transmitida, conservada na fila e consultada na escrita. A garantia de unicidade permanece incompleta. `app/templates/ponto/bater_ponto_v2.html:383-409`; `app/static/pwa.js:205-206`; `app/ponto/registro_batida.py:202-246` |
| E-2 | **CURADO** | O instante nasce depois do Sim. `app/templates/ponto/bater_ponto_v2.html:382-383` |
| E-3 | **DIFERE** | Igualdade implementada no toque e no Sim. A identidade local pode permanecer desatualizada durante o logout. `app/static/pwa.js:93-97,122,253` |
| E-4 | **CURADO** | Indicadores presentes na v2 e na triagem. A pergunta pode aparecer na própria tela de bater. `app/templates/ponto/bater_ponto_v2.html:131-132`; `app/templates/ponto/triagem/apto.html:3-4`; `app/static/pwa.js:246-280` |
| E-5 | **DIFERE** | Exceções tratadas liberam o toque. Uma promessa pendente de leitura do banco ainda pode impedir o POST. `app/templates/ponto/bater_ponto_v2.html:384,413-414` |
| E-6 | **DIFERE** | Colaborador staff recupera a identidade. Gestão sem cadastro ainda pode abrir o banco quando o navegador não oferece `indexedDB.databases`. `app/core/context_processors.py:47-50`; `app/templates/base.html:16-17`; `app/templates/base_app.html:16-17`; `app/static/pwa.js:6,95-96` |
| E-7 | **CURADO** | Padrão desligado e chave incorporada à versão do SW. `app/config/settings/base.py:168`; `app/core/views.py:564,576,592` |
| E-8 | **CURADO** | Saiu o escritor de `ntp_calculado_em`. A sonda observa `ntp_gap`. `app/static/pwa.js:99-112`; `app/core/tests/navegador_sem_rede.py:61` |

### Os oito bloqueios de x_3

| Bloqueio | Veredito |
|---|---|
| B4 — Autoria | **DIFERE.** A comparação com identidade vazia foi curada. Resta a dependência da atualização local da identidade. `app/static/pwa.js:93-97,122,253` |
| B5 — Repetição | **DIFERE.** A marca resolve o reenvio sequencial após escrita. Ainda existem caminhos de repetição indevida. `app/ponto/registro_batida.py:202-246` |
| B6 — Toque preso | **DIFERE.** O `finally` resolve rejeições. Espera indefinida permanece possível. `app/templates/ponto/bater_ponto_v2.html:384,414` |
| B9 — Publicação | **FALTA.** Ordem operacional definida, execução e ensaio entre versões [nao verificado]. `bin/deploy.sh:252-255,335-351` |
| B10 — Colaborador staff | **CURADO.** A identidade precede a ramificação staff. `app/core/context_processors.py:47-50` |
| B11 — Órfão | **CURADO.** Retirada de `ntp_calculado_em`. `app/static/pwa.js:108-112` |
| B12 — Prova | **FALTA.** Dependência do teste de folha restaurada. Suíte integral no hash final [nao verificado]. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`; `CLAUDE.md:175-177` |
| B13 — Teto | **CURADO.** A volta entra com 60 linhas de produto e 45 de teste, pela contagem do anexo x_6. Correspondência com Git [nao verificado]. | [nao verificado]

B7 e B8 permanecem curados. Há tentativa após guardar, tentativa por minuto e encaminhamento de 409 ou resposta 200 inconclusiva para a fila. `app/static/pwa.js:141-142,406`; `app/templates/ponto/bater_ponto_v2.html:184,401-409`.

## 2. A marca do toque até a escrita

Caminho comum:

`app/templates/ponto/bater_ponto_v2.html:383-409` → `app/static/pwa.js:115-128,205-206` → `app/api/views_core.py:517-519,668-682` ou `app/api/views.py:538-540,684-698` → `app/ponto/registro_batida.py:202-209,237-239`.

### Caso de origem

Primeira gravação às 11h30. Aparelho dez minutos adiantado, sem gap medido. A marca fica em 11h40.

| Reenvio | Resultado, supondo que a primeira escrita terminou |
|---|---|
| 11h31 | Pode encontrar a batida pela janela de cinco minutos. Se passar dessa consulta, encontra pela marca. |
| 11h36 | A janela pode deixar de encontrar a primeira. A igualdade da marca recupera a existente. |
| 12h10 | A hora efetiva passa a ser 11h40. A igualdade da marca ainda recupera a batida das 11h30. |

Fundamento dos três casos em `app/api/hora_do_aparelho.py:135-153`; `app/api/views_core.py:539-546`; `app/ponto/registro_batida.py:202-209`.

A prova fornecida contém o caso depois da escrita e o caso antes da escrita. Neste último, a expectativa registrada é uma batida às 11h40, embora o toque tenha ocorrido às 11h30. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`.

### Outros casos

- **Entrada seguida de Saída.** Cada execução captura outro instante. A marca não confunde os dois tipos quando os instantes diferem. As regras anteriores de colisão continuam podendo impedir a segunda gravação. `app/templates/ponto/bater_ponto_v2.html:379-383`; `app/ponto/registro_batida.py:225-233`.
- **Dois toques verdadeiros no mesmo minuto.** A marca possui precisão de milissegundos. O dedup anterior, entretanto, absorve batidas do mesmo tipo dentro de cinco minutos. `app/templates/ponto/bater_ponto_v2.html:393`; `app/api/views_core.py:539-546`.
- **Duas pessoas no mesmo aparelho.** Com identidades corretamente determinadas, a busca é isolada por colaborador. Marcas iguais de colaboradores diferentes podem coexistir. `app/api/views_core.py:398-402`; `app/ponto/registro_batida.py:202-206`.
- **Relógio errado.** Com rede, a hora efetiva continua sendo a do servidor. Se a primeira escrita falha e a fila chega depois, a hora incorreta do aparelho pode prevalecer dentro da janela de 48 horas. `app/api/hora_do_aparelho.py:135-153`.
- **Batida retratada pelo DP.** A marca continua presente. A busca exata pode devolver a batida retratada e o reenvio não a recria. A resposta continua sendo `ja_registrada`. `app/ponto/registro_batida.py:202-209,413-419`; `app/ponto/services/resposta_batida.py:14-29`.

Há ainda precedência da deduplicação temporal sobre a consulta pela marca. Portanto, outra batida viva do mesmo tipo pode ser devolvida antes que a porta sequer examine a marca original. `app/api/views_core.py:541-546`; `app/ponto/registro_batida.py:189-206`.

## 3. Quem lê `timestamp_dispositivo`

| Leitor | Resultado |
|---|---|
| Tela de revisão offline | Mostra a hora do dispositivo quando preenchida. `app/templates/ponto/batidas_offline_pendentes.html:71-75` |
| Seleção da fila de revisão | Filtra `origem='offline_pendente'` e `aprovada=False`. Uma batida online com marca não entra nessa fila. `app/ponto/views.py:453-455` |
| Relatório | Consome o universo de batidas apuráveis. `app/relatorios/views.py:566-568` |
| Disputa | O detector consulta a hora efetiva e as batidas apuráveis. `app/chamados/detector_anomalias.py:126-149` |
| Exportação | Consome as batidas apuráveis. `app/folha/export.py:555-571` |
| Motor | O universo de apuração seleciona por colaborador, `timestamp` e ausência de retratação. `app/ponto/turnos.py:2997-3029` |
| Contador `descartadas()` | Compara o instante gravado com o instante do dispositivo. **Muda de resposta.** `app/api/hora_do_aparelho.py:156-186` |

Não encontrei leitor de produção que classifique a batida como offline exclusivamente pela presença desse campo. O consumidor com mudança semântica demonstrável é `descartadas()`. `app/api/hora_do_aparelho.py:179-186`.

No caso de origem, a gravação online às 11h30 com marca às 11h40 entra no contador de descartadas, pois ultrapassa a tolerância de três minutos. Essa entrada não corresponde a uma trilha emitida pelo tratamento da hora do aparelho, que recebeu o campo vazio. `app/api/hora_do_aparelho.py:67,135-139,174-186`.

Não encontrei chamador de produção desse contador. Seu impacto operacional permanece [nao verificado].

## 4. A escrita e o custo

Nenhum outro chamador encontrado fornece `marca_toque`.

- Triagem web. `app/ponto/services/triagem_batida.py:721-734`.
- Justificativas e aprovação em lote. `app/ponto/services/justificativa.py:424,764`; `app/ponto/views.py:1834`.
- Materialização e autorização de disputa. `app/chamados/services/materializacao.py:1753,1880`; `app/chamados/services/acoes_chamado.py:79`.
- Regularização externa e veredito da célula. `app/chamados/services/regularizacao_ext.py:67`; `app/ponto/services/veredito_celula.py:618`.

Nesses caminhos, a busca permanece pela pessoa e hora efetiva porque `marca_toque` assume `None`. `app/ponto/registro_batida.py:172,202-209`.

A consulta acrescentada equivale a:

```sql
WHERE colaborador_id = ?
  AND (timestamp = ?
       OR (canal = 'pwa' AND timestamp_dispositivo = ?))
```

`app/ponto/registro_batida.py:202-207`.

O índice único existente cobre colaborador e `timestamp`. Não há índice específico de `timestamp_dispositivo` no modelo. A busca nova pode examinar o histórico daquele colaborador. A quantidade de consultas permanece uma nesse trecho, mas o custo em linhas examinadas pode crescer com o histórico. O plano SQL e o tempo em produção permanecem [nao verificado]. `app/ponto/models.py:80,110-114`.

A busca por marca inclui retratadas. A consulta temporal anterior as exclui. `app/ponto/registro_batida.py:189-209`.

## 5. Bloqueios de pouso [nao verificado]

### P1 — A mesma tentativa ainda pode fabricar outra batida

**SEGURA. Mesma classe de B5 de x_3.**

Os dois limites colocados na lista possuem produtores de produção identificáveis.

**Envios simultâneos.** Duas abas possuem guardas `syncEmCurso` independentes. Ambas podem ler o mesmo item e enviar a mesma marca. Quando o relógio está adiantado, cada servidor pode atribuir um `agora` diferente. `app/static/pwa.js:176-206`; `app/api/hora_do_aparelho.py:148-153`.

Se ambas passam pela consulta antes da primeira escrita, as duas chegam ao `create`. A restrição existente não impede duas linhas com horas efetivas diferentes. `app/ponto/registro_batida.py:202-209,226-246`; `app/ponto/models.py:111`.

O ensaio concorrente existente cobre a mesma hora efetiva. A ocorrência em produção de concorrência com horas diferentes permanece [nao verificado]. `app/core/tests/test_batida_sem_rede.py:119-123`.

**Primeira resposta `ja_registrada` ou `ignorada_intervalo` perdida.** A API pode responder antes de gravar qualquer linha com a nova marca. Perdida a resposta, a v2 guarda o toque. Em tentativa posterior, a hora efetiva pode sair da janela que produziu a primeira resposta e alcançar o `create`. `app/api/views_core.py:541-554,683-698`; `app/templates/ponto/bater_ponto_v2.html:401-409`; `app/ponto/registro_batida.py:237-239`.

Exemplo pelo caminho normal: uma aba antiga ainda sugere Entrada, a Entrada anterior já existe, a resposta `ja_registrada` se perde e o relógio adiantado coloca o reenvio mais de cinco minutos depois da existente. A consulta anterior deixa de encontrá-la e nenhuma linha contém a marca nova. `app/templates/ponto/bater_ponto_v2.html:104,379-409`; `app/api/views_core.py:539-546,579-587,668-682`.

**Redução para retirar o bloqueio:** retirar o reenvio automático de tentativas inconclusivas. A redução segura, abrangendo também a dúvida de uma tentativa da própria fila, é retirar o envio automático da entrega. A função de sincronização passaria a somente atualizar o aviso:

```javascript
function sincronizarBatidas() {
  return atualizarIndicadorOffline();
}
```

Retirar junto o laço de envio e suas chamadas redundantes, conservando o item para conferência. `app/static/pwa.js:176-229,254-255,404-420`.

Esse corte reduz o contrato aprovado e exige aval. `CLAUDE.md:167-179`.

### P2 — A marca também pode absorver um toque verdadeiro

**SEGURA.**

A marca é um instante corrigido, sem outro identificador do toque. Um relógio desacertado e posteriormente corrigido pode produzir de novo o mesmo valor. Se os dois toques correspondem a horas efetivas distintas e ultrapassam as janelas anteriores, a busca por marca devolve a primeira batida. `app/templates/ponto/bater_ponto_v2.html:383-393`; `app/ponto/registro_batida.py:189-209`.

A coincidência exata de milissegundos em produção permanece [nao verificado]. O produtor da marca existe na tela de produção.

Além disso, a própria prova aceita a gravação às 11h40 de um toque ocorrido às 11h30 quando a primeira escrita falha e a diferença do relógio era desconhecida. `app/core/tests/test_batida_sem_rede_desfecho.py:101-114`.

**Redução:** juntamente com P1, retirar o uso dessa hora como identificador durável. Saem literalmente:

```javascript
fd.set('marca_toque', new Date(instante+gap).toISOString());
form.append('marca_toque', b.timestamp);
```

`app/templates/ponto/bater_ponto_v2.html:393`; `app/static/pwa.js:206`.

E das duas APIs sai o argumento `marca_toque=hora_lida(...)`, com retirada do ramo correspondente do escritor. `app/api/views_core.py:681`; `app/api/views.py:697`; `app/ponto/registro_batida.py:203-206`.

### P3 — A identidade local ainda pode estar vencida

**SEGURA. Mesma classe de B4 de x_3.**

O servidor encerra a sessão e redireciona para o login. A limpeza da identidade sucede posteriormente pela execução do JS e gravação no IndexedDB. `app/core/views.py:86-91`; `app/templates/login.html:8`; `app/static/pwa.js:93-97`.

Existe uma janela em que outra pessoa toca numa aba antiga, depois de encerrada a sessão, enquanto o banco local ainda contém A. A comparação aceita A. Se A retorna posteriormente, o envio passa pela conferência da API. `app/static/pwa.js:115-128,192-206`; `app/api/identidade_da_batida.py:8-14`.

A ocorrência desse compartilhamento físico nos dados fornecidos permanece [nao verificado].

**Redução:** retirar a atribuição automática de autoria a toques guardados.

```javascript
const identidadeDoToque = null;
```

`app/static/pwa.js:122`.

Para encerrar também a possibilidade de confirmação pela mesma identidade local vencida, retirar nesta entrega o Sim que compromete a autoria e encaminhar a pendência ao DP. `app/static/pwa.js:249-258`.

### P4 — A leitura do banco pode prender até a batida com rede

**SEGURA. Mesma classe de B6 de x_3.**

A v2 agora aguarda o gap antes de iniciar os requisitos e antes do POST. `app/templates/ponto/bater_ponto_v2.html:384-396`.

`abrirDB()` tem prazo de cinco segundos. Depois de aberto, `lerConfig()` espera o resultado da operação, sem prazo próprio e sem tratamento explícito de aborto da transação. `app/static/pwa.js:52-70,83-90`.

Se essa promessa não termina, o `finally` da v2 não é alcançado. O botão e as recargas permanecem presos. `app/templates/ponto/bater_ponto_v2.html:369-384,414`; `app/static/pwa.js:46,519`.

**Redução:** retirar da batida online a dependência da leitura do IndexedDB introduzida pela marca. Sai a linha:

```javascript
var gap=typeof identidadeDaPagina!=='undefined' && identidadeDaPagina ? (await lerConfig('ntp_gap').catch(()=>0) || 0) : 0;
```

`app/templates/ponto/bater_ponto_v2.html:384`.

O corte depende da retirada da marca online indicada em P2 e de manter a batida direta pela API.

### P5 — Convivência de versões

**SEGURA enquanto o pouso compatível permanecer sem prova. Mesma classe de B9 de x_3.** [nao verificado]

Os estáticos são publicados antes da recarga dos processos. A API e a UI são servidas por processos distintos. `bin/deploy.sh:252-255,335-351`; `Caddyfile:8-10`.

A página nova pode, portanto, alcançar uma API antiga que desconhece a conferência de autoria. O lado anterior está demonstrado no anexo x_7, hunk de `app/api/views_core.py:393`.

**Redução operacional, sem linha nova de produto:**

1. Publicar primeiro as duas portas da API e o escritor compatível.
2. Confirmar a saída dos workers antigos.
3. Somente depois publicar as telas, `pwa.js` e o SW.

`bin/deploy.sh:335-351`.

Se essa passagem não ficar demonstrada, retirar telas e JS novos do pouso. [nao verificado]

### P6 — Prova obrigatória

**SEGURA o portão. Mesma classe de B12 de x_3.**

O anexo x_8 registra baterias parciais verdes e mutantes atingidos. O primeiro vermelho de `cura_obra3` foi corrigido no teste e a bateria correspondente posteriormente passou. `x_8_prova.txt:2-25`. [nao verificado]

Continuam [nao verificado]:

- Suíte integral no hash fornecido. [nao verificado]
- RED cronológico integral.
- Ensaio operacional da publicação em dois elos.
- Ensaio físico no iPhone.

A suíte verde antes do pouso é obrigatória. `CLAUDE.md:175-177`. [nao verificado]

A casca neutra pode permanecer fora da entrega até a homologação física. A exigência de suíte verde permanece mesmo com produto reduzido. `app/config/settings/base.py:168`; `CLAUDE.md:175-177`.

## 6. O toque nunca prende

| Situação | Resultado |
|---|---|
| Câmera negada | Prossegue sem foto. Espera limitada a três segundos e captura limitada a 1,5 segundo. `app/templates/ponto/bater_ponto_v2.html:333-338` |
| GPS mudo | Esperas de dez e doze segundos. Depois prossegue. `app/templates/ponto/bater_ponto_v2.html:323-342` |
| GPS rejeita | Exceção tratada antes do envio. `app/templates/ponto/bater_ponto_v2.html:385` |
| IndexedDB não abre | A abertura expira em cinco segundos. Sem rede, não consegue guardar e recebe aviso de erro. `app/static/pwa.js:52-70,117-119`; `app/templates/ponto/bater_ponto_v2.html:409-414` |
| `lerConfig()` não responde após abrir | **Prende inclusive com rede.** P4. `app/static/pwa.js:83-90`; `app/templates/ponto/bater_ponto_v2.html:384` |
| iPhone congela a página | As recargas voluntárias estão protegidas. Continuidade da execução após congelamento ou encerramento pelo sistema [nao verificado]. `app/static/pwa.js:46,519`; `app/templates/ponto/bater_ponto_v2.html:369-372` |
| Casca neutra, guarda rejeitada | Libera botão e `toquePendente`. `app/static/sem-rede.html:113-118` |

## 7. A subida e o desligamento

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Continua aceitando o protocolo antigo sem identidade e sem `da_fila`. `app/api/identidade_da_batida.py:8-10` |
| Página nova, servidor antigo | O servidor anterior pode ignorar a nova autoria e marca. P5. Anexo x_7, lado anterior de `app/api/views_core.py:393` e `app/api/views.py:414` |
| SW novo, página antiga | POST passa fora do interceptor. O JS anterior ainda pode recarregar uma página durante o toque diante de `controllerchange`. `app/static/sw.js:39`; anexo x_7, lado anterior de `app/static/pwa.js:45-48` |
| JS novo, página antiga sem meta | O item pode ficar guardado sem autoria. A sincronização nessa página permanece desabilitada. `app/static/pwa.js:5-6,115-128,178` |

O desligamento previsto é `PWA_TELA_SEM_REDE=False`, aplicado à configuração do processo. O estado compõe a versão e o ETag do SW. A nova versão deixa de oferecer a casca quando a navegação falha. `app/config/settings/base.py:168`; `app/core/views.py:564,576,582-596`; `app/static/sw.js:50-53`.

A chave não governa a fila da v2. Desligar também o reenvio da fila sem nova publicação de código não tem mecanismo identificado. `app/static/pwa.js:177-182,406`.

## 8. Android e o defeito sem teste [nao verificado]

O servidor identifica APK por `device_id` e desconsidera `marca_toque` na porta de escrita quando o canal é APK. `app/ponto/registro_batida.py:83-91,203`.

Não encontrei na cópia o código-fonte do cliente Android que permita conferir seu formulário. O envio efetivo de `marca_toque` pelo Android permanece [nao verificado].

O teste existente envia `device_id` e `timestamp_dispositivo`, sem marca. Portanto, não detectaria a retirada da condição do canal. `app/core/tests/test_batida_sem_rede.py:152-158`.

Falta a cobertura específica dessa condição. Não considero um bloqueio independente, pois não foi demonstrado um produtor Android dessa combinação na cópia. E-1 já tem mutantes atingidos para a marca, sua ausência e o envio pela fila. `x_8_prova.txt:9-11`.

## 9. L-111 e tetos

### Contagem da volta

Contagem de adições no an

[truncado em 20000 de 23105 caracteres]

## 30/12 07:06 · sessao db04668eff6b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 3 | proximo: cumprir o portão de prova B2 | onde: app/chamados/views_resolver.py:538

## 1. B1 — CURADO

O dia indicado no endereço passa pela autorização antes de qualquer leitura do dia solicitado.

| Leitura | Conferência |
|---|---|
| Dia solicitado | Pertence ao caso selecionado ou exige `ver_cadastro`. `app/chamados/views_resolver.py:537-541` |
| Previsto e batidas | Usam o dia resultante dessa guarda. `app/chamados/services/resolver.py:369-392` |
| Horários exibidos | Vêm do relógio e das batidas desse mesmo dia. `app/templates/chamados/partials/_resolver_pessoa.html:139-150` |
| Escala | Usa o dia resultante da guarda. `app/chamados/views_resolver.py:543,588` |
| Espelho | Exige a mesma permissão do calendário. `app/chamados/views_resolver.py:561`, `app/colaboradores/views.py:2263` |

**Demais parâmetros examinados:**

- `caso` e `proximo` selecionam casos da própria pessoa no recorte vigente. `app/chamados/views_resolver.py:523-536`
- `olhar` admite o dia decidido de HE mediante o retrato da própria pessoa, a autorização de leitura de HE e os filtros vigentes. `app/chamados/views.py:895`, `app/chamados/services/resolver_he.py:21-55`, `app/chamados/views_resolver.py:528-535`
- `pergunta` seleciona uma pergunta pertencente ao chamado aberto. `app/chamados/services/resolver_caso.py:57-78,414-431`
- Os filtros de datas delimitam os casos disponíveis. `app/chamados/views_resolver.py:121-146`, `app/chamados/services/resolver.py:105-109`

Não encontrei outro caminho equivalente ao B1 nas rotas examinadas. `app/chamados/views_resolver.py:410-414,507-592,598-700`

## 2. O contrário — P-1 conserva os dias necessários

| Situação | Resultado |
|---|---|
| Caso com vários dias | Todos os dias produzidos pelo serviço continuam acessíveis pelos respectivos botões. `app/chamados/services/resolver.py:327-334`, `app/templates/chamados/partials/_resolver_pessoa.html:72-76` |
| HE já decidida | O produtor real fornece inclusive `dias: [dia]`. `app/chamados/services/resolver_he.py:45-55` |
| Caso sem `dias` | A guarda utiliza o próprio `dia` como alternativa. `app/chamados/views_resolver.py:538` |
| Caso sem dia | `dia` é `None`, a leitura de batidas é dispensada e o template apresenta a mensagem correspondente. `app/chamados/views_resolver.py:541-543`, `app/templates/chamados/partials/_resolver_pessoa.html:152-153` |
| Pessoa sem caso | A guarda suporta `caso=None`. `app/chamados/views_resolver.py:536-543` |

Os produtores de casos examinados sempre fornecem a chave `dia` antes de chegar à gaveta. Não identifiquei caminho de produção que provoque erro pela alternativa usada em P-1. `app/chamados/services/resolver.py:85-102,310-335`, `app/chamados/services/resolver_he.py:52-55`

## 3. P-2 — aviso da área

| Situação | Aviso e botões |
|---|---|
| Dentro da área, aberto | Conserva os atos e avisos próprios do caso. |
| Fora da área, ausência autorizada | Conserva aprovação/rejeição e aviso da ausência. |
| Fora da área, proposta autorizada | Conserva Aplicar/Recusar conforme o tipo da proposta. |
| Fora da área, somente troca autorizada | Conserva Trocar e retira o aviso indevido da área. |
| Fora da área, sem exceção autorizada | Apresenta a recusa da área e retira os atos principais. |
| Encerrado, dentro ou fora da área | Retira atos principais, troca, resolver dia e espera de resposta. |

Fonte da tabela: `app/chamados/services/resolver_caso.py:218-305,467-474`.

**P-2 cumprido.** A ressalva de aviso em encerrados fica na Lista 3 abaixo. `app/chamados/services/resolver_caso.py:470-474`

## 4. Ato por ato — mudanças da peça

| Ato | Oferta e servidor | Veredito |
|---|---|---|
| Aprovar ausência | Oferta exige leitura e edição. Servidor exige edição, pela porta compartilhada. `app/chamados/services/resolver_caso.py:218,252-259`, `app/ponto/views.py:2099,2806` | Igual à Central |
| Rejeitar ausência | Mesmas autoridades da aprovação. `app/chamados/services/resolver_caso.py:261`, `app/ponto/views.py:2911` | Igual |
| Aplicar proposta | Mesmo gate de `INTENCOES`, com exclusão da grade por dia já recusada pelo servidor. `app/chamados/services/resolver_caso.py:297-300`, `app/chamados/services/proposta_no_fio.py:136-151` | Igual |
| Recusar proposta | Mesmo gate, assinatura recalculada e motivo obrigatório. `app/chamados/services/resolver_caso.py:301-302`, `app/chamados/services/proposta_no_fio.py:168-175` | Igual |
| Trocar plantão | Duas permissões e alcance da pessoa, conferidos novamente na porta. `app/chamados/services/resolver_caso.py:303-304`, `app/ponto/views_troca_de_plantao.py:38-49,92-118` | Igual |
| Telefone | A Central já entrega o contato à conta que abre o fio. `app/chamados/views.py:1013,1074`, `app/colaboradores/services/ficha.py:267-272`, `app/chamados/views_resolver.py:581` | Igual |

`atos_sem_area` preserva apenas os atos próprios de ausência e proposta. Cobrar, validar respostas e demais decisões contextuais continuam sujeitos à área. `app/chamados/services/resolver_caso.py:428,455-472`, `app/chamados/services/fio.py:1008-1018,1108`

## 5. TI e ADMIN

A TI com as permissões semeadas conserva calendário, HE, ausências, escala e ADMIN. As permissões efetivas das contas de produção estão [nao verificado]. `app/colaboradores/mixins.py:411-429`

| Lugar do ADMIN | Conta sem `ver_saude_sistema` |
|---|---|
| Botão no calendário | Ausente. `app/colaboradores/views.py:2298` |
| Rota do fragmento | 404. `app/chamados/views_resolver.py:53-63,77-80` |
| Pessoa no endereço da lista | 404. `app/chamados/views_resolver.py:412` |
| Quadro ADMIN na gaveta | 404. `app/chamados/views_resolver.py:514-518` |

Os quatro lugares conservam a autoridade anterior, Central mais `ver_saude_sistema`. `app/colaboradores/mixins.py:368-375`

## 6. L-111 e teto

Nenhuma função perdeu todos os chamadores. A porta geral continua consumida pela Central e Resolver, e a porta ADMIN pelo calendário e carregador específico. `app/chamados/views.py:60,874`, `app/chamados/views_resolver.py:49,54`, `app/colaboradores/views.py:2298`

**Recontagem das linhas acrescentadas em x_5:**

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `resolver_caso.py:29` | 16 | |
| `views_resolver.py:32` | 8 | |
| `mixins.py:368` | 6 | |
| `colaboradores/views.py:7` | 2 | |
| `test_escala_botao_admin.py:46` | | 9 |
| `test_resolver.py:4` | | 40 |
| `test_resolver_conversa.py:97` | | 3 |
| `test_resolver_decide.py:664` | | 95 |
| `test_resolver_mais_portas.py:357` | | 1 |
| `test_resolver_validacao_lote.py:148` | | 2 |
| **Total** | **32/40** | **150/150** |

Sobram oito linhas de produto e zero de teste, pela recontagem do diff fornecido. Comparação independente com a base [nao verificado]. [nao verificado]

## 7. Classe

**Mesma classe de B1 de x_3, curada.** O trecho que antes entregava diretamente o dia solicitado agora o submete à guarda de alcance. `app/chamados/views_resolver.py:537-543`

Nenhum bloqueio de código remanescente identificado nos caminhos examinados.

## LISTA

1. O calendário oferece Ver ausência a quem pode regularizar batidas, mesmo quando o destino exige `ver_ausencias`. `app/templates/colaboradores/partials/_calendario_grade.html:155-156`, `app/ponto/views.py:2217`
2. O calendário pode oferecer Trocar para pessoa fora do alcance da conta. O servidor confere o alcance antes da troca. `app/templates/colaboradores/partials/_calendario_grade.html:92`, `app/ponto/views_troca_de_plantao.py:48-49`
3. Em encerrado fora da área, a escolha do aviso ainda considera `atos_sem_area` antes de esses atos serem apagados. Pode ficar sem indicação da restrição de área. Os botões principais são corretamente retirados. Ocorrência concreta [nao verificado]. `app/chamados/services/resolver_caso.py:470-474`

## B2 — portão de prova antes do pouso [nao verificado]

O ensaio da sessão precisa mostrar:

- DP restrito decide ausência, sem acesso à HE e sem decisão de batidas da Supervisão. `app/chamados/tests/test_resolver_decide.py:1071-1128`
- Supervisão decide suas batidas e recebe recusa nas ausências sem permissão. `app/chamados/tests/test_resolver_decide.py:1103-1125`
- TI conserva os atos autorizados e os quatro lugares do ADMIN. `app/chamados/tests/test_escala_botao_admin.py:58-67`
- Conta sem Central recebe 404 nas portas próprias. `app/chamados/tests/test_resolver.py:157-176`
- A leitura do dia indevido recua ao dia do caso, inclusive nos horários e na escala exibidos. Com `ver_cadastro`, a leitura autorizada continua funcionando. O segundo dia legítimo permanece acessível. `app/chamados/views_resolver.py:537-543`, `app/chamados/tests/test_resolver.py:592-597`
- Tabela completa ato por ato, quatro contas no navegador real e suíte integral no hash final [nao verificado]. [nao verificado]

O quantitativo de contas fora da TI que satisfazem a regra legada de encerramento e reabertura permanece [nao verificado]. `app/chamados/views_disputa_admin.py:36-38`, `app/chamados/services/acoes_disputa.py:272`

PERGUNTAS DE LEI: 0

## 30/12 07:06 · sessao 291ff091d4df · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 10 | proximo: reter o pouso e levar os dois achados ao Ronald, com as voltas esgotadas | onde: app/templates/core/partials/_supervisores_script.html:611

Referências abreviadas:

- S = `app/templates/core/partials/_supervisores_script.html`
- Q = `app/templates/core/partials/_supervisores_quadros.html`
- G = `app/templates/core/partials/_supervisor_gaveta.html`
- T = `app/core/tests/test_smoke_supervisao_campo.py`
- V = `app/core/views_supervisao_campo.py`
- E = `app/colaboradores/services/estrutura.py`
- C = `app/colaboradores/services/contas_setores.py`

## 1. D1 a D3

| Achado | Veredito | Caminho conferido |
|---|---|---|
| D1 | **DIFERE** | Curada a republicação do identificador errado. Uma releitura solicitada pela gaveta do posto ainda pode apagar o resultado de uma fila posterior. S:378-383,721-728. |
| D2 | **CURADO** | Fila → Passar → `ocupar(true)` → gaveta inerte e apagada. S:164,607-611, Q:10. |
| D3 | **DIFERE** | Curados os casos ordinários do +, Vincular e fechamento durante a espera. Há caminhos em que o destino do foco está escondido ou o foco é retirado de outro campo. S:68,97,428,611. |

### Bloqueio B1 — O aviso confirmado pode desaparecer

Caminho de produção:

1. Vincular um posto e receber «1 posto agora com Ana Campo.».
2. Abrir a gaveta de outro posto, alterar sua equipe e fechar. A gaveta dispara `postos:mudaram`, que guarda aquela mensagem e solicita uma releitura.
3. Enquanto a releitura está em trânsito, vincular outro posto a Ana. A nova gravação produz a mesma mensagem.
4. A última releitura falha. O tratador de `postos:mudaram`, registrado primeiro, encontra a mensagem idêntica e a substitui pelo aviso genérico de falha.
5. O tratador da fila encontra a mensagem alterada e deixa de publicar seu resultado.

O segundo posto ficou gravado, mas a confirmação correspondente desapareceu. S:238-259,342-383,721-728, `app/templates/colaboradores/partials/_gaveta_posto_script.html`:152-174,251-255,274-277.

A guarda por texto continua insuficiente nesse encontro de tratadores.

**Conserto literal em S:726:**

```javascript
if (!duranteGravacao && !gravando && mensagem === aviso.querySelector('[data-texto]').textContent) dizer([mensagem, `A tela não atualizou: ${causa(falha)}. Recarregue a página (F5).`].filter(Boolean).join('\n'), null, true);
```

### Bloqueio B2 — Devolução do foco ainda incompleta

**Primeiro caminho:** iniciar uma fila, abrir a gaveta, tocar Passar e fechar a gaveta durante a espera. Abrir o Copiloto e começar a digitar. Ao terminar a fila, S:611 devolve o foco à seta do supervisor, retirando-o do campo em uso. O Copiloto fica fora da raiz inerte e não altera `numeroAberturaDrawer`. S:164,312-318,611, `app/templates/base.html`:291-302,408, `app/templates/core/_copiloto.html`:122,183-193.

**Segundo caminho:** tirar o último posto de um supervisor que conserva conta ativa. Enquanto o POST está pendente, abrir sua gaveta e solicitar Passar. Quando a fila confirma a retirada, `cargaGaveta` esconde Passar. O tratador prossegue e pergunta sobre zero postos. Cancelar tenta focalizar o botão escondido. S:52-53,369,419-428,548-551,607-618.

**Conserto literal em S:611:**

```javascript
try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1 && (document.activeElement === document.body || drawer.contains(document.activeElement))) devolverFoco(contexto.origem); }
```

**Conserto literal em S:428:**

```javascript
try { if (!await hxConfirmar({texto: frases.join('\n'), verbo: 'Passar'})) return; } finally { ocupar(false); if (emCena(contexto)) { const botao = linha.querySelector('[data-excluir]'); botao?.focus({preventScroll: true}); if (document.activeElement !== botao) titulo.focus({preventScroll: true}); } }
```

O segundo conserto deve também preservar um campo externo que já esteja com foco, pela mesma guarda aplicada em S:611. A execução dos dois caminhos no navegador permanece [nao verificado]. [nao verificado]

## 2. As seis trocas

Todas coincidem literalmente com a redução de x_3 e x_4.

| Troca | Cópia | Resultado |
|---|---|---|
| Retirar o ato do aviso de falha | S:382 | Igual |
| Apagar a gaveta inerte | Q:10 | Igual |
| Devolver foco após fechar durante a espera | S:611 | Igual |
| Foco alternativo ao desaparecer o posto | S:97 | Igual |
| Foco alternativo ao desaparecer Vincular | S:68 | Igual |
| Foco após cancelar Passar | S:428 | Igual |

O dado x_6 registra 450 testes aprovados nos grupos de cura e falha dos seis defeitos plantados. A correspondência dos testes com aqueles resultados está indicada em T:200,226,298-304,1018-1028,1466. A suíte integral permanece [nao verificado]. [nao verificado]

## 3. O foco

| Troca | Alvo existe e aceita foco? | Pode roubar foco? |
|---|---|---|
| S:68 | Sim, o quadro Postos tem `tabindex="-1"`. Q:46. | Somente atua quando Vincular tem foco. S:68. |
| S:97 | Sim, os quadros Dele e Postos são focalizáveis. Q:40,46. | A procura começa pelo foco pertencente à própria lista. Busca, data e outra gaveta ficam fora dela. S:83,100-106. |
| S:428 | Normalmente sim. Pode estar escondido pelo desaparecimento da carga. S:548-551, G:18-24. | A identidade da abertura protege outra gaveta. Falta proteger um foco externo já adquirido. S:428,543. |
| S:611 | Sim. A origem é a seta registrada, com alternativa no quadro Supervisores. S:312-318,579-581, Q:31. | **Sim**, conforme B2. |

Nos atos com mais de 20 postos, a confirmação também pode deixar o controle original sem foco, porque a raiz fica inerte antes de `hxConfirmar`. A ocorrência efetiva com teclado físico está [nao verificado]. S:336-339, `app/templates/core/_dialogo.html`:149-154,189-195.

## 4. O aviso sem Desfazer

- Na falha ordinária da releitura, permanecem a confirmação, as recusas acumuladas, a indicação de que gravou e a instrução de F5. O identificador de Desfazer é esvaziado. S:142-151,376-382.
- Depois de F5, a pessoa pode tirar ou passar o posto manualmente ao antigo dono, respeitando as permissões da porta. Recuperar automaticamente o Desfazer anterior pelo F5 está [nao verificado]. S:446-451,419-430, E:300-319.
- Na concorrência descrita em B1, a própria confirmação pode desaparecer. S:380-382,726.
- Uma recusa anterior também pode ser substituída quando a pessoa confirma Passar, conforme a decisão de lista de x_3. S:172,377,428-430.

## 5. A tela apagada

A gaveta recebe opacidade de 50%, conservando seu conteúdo montado. Nome, conta, cargas e atividade continuam presentes. Q:10, G:1-16.

A legibilidade visual efetiva está [nao verificado]. O teste indicado verifica opacidade inferior a um, em T:1466. [nao verificado]

A busca na cópia localizou uma única declaração desse marcador, em G:1, servido por `app/core/views_painel_campo.py`:171. Outra gaveta de produção com `data-supervisor-gaveta` está [nao verificado].

## 6. As portas de gravação

### Gravar posto

O +, ×, Vincular e arrasto chegam a `mover`, que guarda destinatário e fotografia dos donos. A fila envia os pedidos em ordem. Passar e Desfazer usam `gravar`. S:331-377,419-463,499-535,607-618.

A porta exige permissão, valida os identificadores e executa a operação em transação. V:116-132,148-201.

O escritor trava os postos e as ligações, confere elegibilidade e donos vistos, grava e relê os donos antes de concluir. Desfazer ainda exige o último ato sobre cada posto. E:245-339,344-397.

**Novo caminho que altere dono sem pedido ou aceite destinatário recusado pela porta antiga:** nenhum localizado. V:148-201, E:267-323.

Os números são recompostos a partir dos postos do molde, atualizado após confirmação, com releitura posterior. A barra global usa o universo inteiro. S:31-61,356-369. Número incorreto persistente por esse caminho está [nao verificado].

### Habilitar

- O clique consulta pessoa, código e revisão, pede confirmação e só então envia o POST. S:388-416.
- GET e POST exigem superusuário ativo. V:219-243, `app/colaboradores/mixins.py`:348-359.
- O escritor confere revisão e código antes de consumir número. C:137-148,214-235,437-455.
- Usuário, conta, ligação da pessoa, situação final e trilha ficam dentro das transações do escritor. C:223-235,406-455,515-529, E:522-542.
- A reativação conserva o titular existente e exige o código daquela conta. C:448-455.

Conta criada sem pessoa, não superusuário criando conta ou consumo do código diferente do confirmado estão [nao verificado] como ocorrências. As guardas desses três casos estão nos trechos acima.

A atividade do Dia a dia recebe nova leitura depois da fila e descarta respostas ultrapassadas. S:355,383,653-681,693-710. O caso pendente de F2 tem tratamento no código. A validação no ar está [nao verificado].

## 7. A subida

| Combinação | Resultado da leitura |
|---|---|
| Página antiga e servidor novo | As portas de postos conservam o contrato. A releitura antiga procura a raiz que foi substituída. A gaveta nova também perde elementos esperados pelo script antigo. Pode haver controles indisponíveis até F5. V:148-201, `app/templates/core/painel_campo.html`:15, G:14-26, anexo x_5 [nao verificado]. |
| Página nova e servidor antigo | A ausência de `pode_editar` e da URL de Habilitar retira os controles correspondentes na renderização mista. Uma página nova já aberta pode receber 404 ao habilitar e falhar na releitura da raiz. Q:25-33, S:155-159,250,415-416. |

Gravação indevida nessa combinação está [nao verificado]. A degradação permanece na lista, conforme x_3.

## 8. Mesma classe

| Bloqueio atual | Mesma classe? | Trechos |
|---|---|---|
| B1 | **Mesma classe sim** | x_2: «Desfazer pode devolver o posto errado». Agora um tratador de falha pode apagar o resultado mais novo. S:380-382,726. |
| B2 | **Mesma classe sim** | x_2: «Regressão do foco do teclado». Agora a devolução pode alcançar um botão escondido ou retirar o foco de uma digitação posterior. S:428,611. |

## 9. L-111 e tetos

A volta direta da gaveta do posto foi removida, incluindo `mostrarVolta` e o terceiro parâmetro de `abrirPainelPosto`. Restaram os dois chamadores válidos. `app/templates/colaboradores/partials/_gaveta_posto_script.html`:26, `app/templates/colaboradores/partials/_postos_tabela.html`:14, S:460.

A lápide 84 foi atualizada. `app/docs/LAPIDES.md`:1071-1075.

A lista de supervisores e `em_turno` continuam com leitores de produção. `app/templates/colaboradores/partials/painel_posto.html`:10, `app/templates/core/gestao_campo.html`:41.

O marcador `data-equipe-numero` conserva leitores de teste, sem leitor de produção localizado. `app/templates/core/partials/_supervisores_moldes_postos.html`:5, `app/core/tests/test_smoke_gaveta_do_posto.py`:107-122.

| Teto | Resultado |
|---|---|
| Produto | **450 linhas**. As 449 da leitura anterior mais uma entrada em S:97, conforme x_3 e x_5. |
| Produto incluindo lápide | 456 linhas, incluindo as seis entradas documentais. `app/docs/LAPIDES.md`:1070-1075. |
| Teste | Limite informado de 500. O diff integral contra a base permanece [nao verificado]. | [nao verificado]

## D4 — Ensaio físico

Prender a resposta de um +, iniciar com o mouse o arrasto de outro posto, liberar a resposta sem soltar o botão e comprovar:

- A origem foi substituída no DOM.
- O destino elegível acende.
- Soltar produz exatamente um POST com o segundo posto e destinatário correto.
- Os números finais correspondem aos dois atos.
- Cancelar o gesto não produz POST e retira o destaque.

S:84-89,369,491-535, E:316-319, T:667-675. Ensaio físico [nao verificado], excluído da contagem de bloqueios conforme solicitado.

## Lista da obra — 10 itens

1. Troca automática de lado sem busca. S:40-42.
2. Passar e Desfazer aguardam releitura integral. S:190-213.
3. Alcance parcial do `finally` de `gravar`, sem caminho ordinário de trava permanente demonstrado. S:167-229.
4. Critério prematuro de espera no teste de número. T:54,98,296-305. [nao verificado]
5. Combinação de versões durante a subida. S:250.
6. Linha própria F3 ausente no BACKLOG. `app/docs/BACKLOG.md`:3085-3086.
7. Marcador `data-equipe-numero` sem leitor de produção localizado. `app/templates/core/partials/_supervisores_moldes_postos.html`:5.
8. Busca de pessoas apagada pela releitura. S:271-280,469-486.
9. Contagem integral independente dos testes [nao verificado]. [nao verificado]
10. Recusa substituída pelo ato posterior de Passar confirmado, conforme x_3. S:172,377,428.

PERGUNTAS DE LEI: 0

## 30/12 07:05 · sessao 123b57b1249b · - · - · origem=Ronald (tmux)

RESUMO: achado | bloqueia 6 | lista 9 | proximo: reduzir a entrega ou encerrar a obra | onde: app/ponto/registro_batida.py:207

## 1. E-1 a E-8

| Decisão | Veredito | Caminho conferido |
|---|---|---|
| E-1 — Marca do toque | **DIFERE** | A marca chega à escrita, mas não identifica de maneira durável todos os desfechos nem impede gravações concorrentes. `app/ponto/registro_batida.py:203-246` |
| E-2 — Hora depois da pergunta | **CURADO** | `app/templates/ponto/bater_ponto_v2.html:381-383` |
| E-3 — Autoria | **CURADO** | Igualdade da identidade local e conferência antes do Sim. `app/static/pwa.js:122,253` |
| E-4 — Pergunta na tela | **CURADO** | Elementos presentes nas duas telas, sem duplicação nas bases. `app/templates/ponto/bater_ponto_v2.html:131-132`, `app/templates/ponto/triagem/apto.html:3-4` |
| E-5 — Toque nunca preso | **DIFERE** | Tratamento das exceções restaurado. Nasceu uma espera sem prazo antes do POST. `app/templates/ponto/bater_ponto_v2.html:383,413-414` |
| E-6 — Colaborador staff | **CURADO** | Identidade pelo vínculo, independente do perfil. `app/core/context_processors.py:48`, `app/templates/base.html:17`, `app/templates/base_app.html:17`, `app/static/pwa.js:6` |
| E-7 — Casca desligada | **CURADO** | `app/config/settings/base.py:168` |
| E-8 — Órfão | **CURADO** | Escrita removida e sondas lendo `ntp_gap`. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`, `app/core/tests/test_batida_sem_rede.py:28` |

### Os oito bloqueios anteriores

| Bloqueio de x_3 | Veredito |
|---|---|
| B4 — Autoria | **CURADO** no caminho de logout e confirmação descrito em x_3. `app/static/pwa.js:122,253` |
| B5 — Repetição | **DIFERE**. A marca resolve o reenvio sequencial de uma gravação existente, com limites examinados abaixo. `app/ponto/registro_batida.py:203-208` |
| B6 — Toque preso | **DIFERE**. Novo ponto de espera sem prazo. `app/templates/ponto/bater_ponto_v2.html:383` |
| B9 — Subida | **DIFERE**. A publicação precisa dos dois elos estipulados. Execução e ensaio [nao verificado]. `bin/deploy.sh:252-255,338-351` |
| B10 — Staff | **CURADO**. `app/core/context_processors.py:48` |
| B11 — Órfão | **CURADO**. `app/static/pwa.js:108` |
| B12 — Prova | **FALTA** comprovação integral no material recebido. O anexo x_8 não chegou no texto fornecido [nao verificado]. |
| B13 — Teto | **CURADO**. Contagem pelo x_6, detalhada na seção 9 [nao verificado quanto ao Git]. |

## 2. A marca do toque

O caminho completo pela API core é:

`bater_ponto_v2.html:382-409` → `app/static/pwa.js:115-129,205-206` → `app/api/views_core.py:517-519,668-681` → `app/ponto/registro_batida.py:203-208,237-239`.

A outra porta repete a mesma regra em `app/api/views.py:538-540,684-697`.

### Resposta perdida depois da escrita

Considerando o caso de origem, Entrada gravada às 11h30, marca de 11h40 e nenhuma outra batida interferindo nas consultas anteriores:

| Retorno da fila | Resultado |
|---|---|
| 1 minuto | A janela de cinco minutos encontra a Entrada das 11h30. `app/api/views_core.py:539-546` |
| 6 minutos | A hora efetiva passa a 11h36, mas a consulta pela marca encontra a Entrada das 11h30. `app/api/hora_do_aparelho.py:147-153`, `app/ponto/registro_batida.py:203-208` |
| 40 minutos | A hora efetiva seria 11h40. A mesma marca encontra a Entrada original. `app/api/hora_do_aparelho.py:141-145`, `app/ponto/registro_batida.py:203-208` |

Nos três casos, o caminho sequencial termina com uma batida às 11h30 e a fila é esvaziada mediante `ja_registrada`. `app/ponto/services/resposta_batida.py:7-25`, `app/static/pwa.js:218-222`.

### Demais casos

| Caso | Resultado |
|---|---|
| Muda Entrada para Saída e toca novamente | Calcula outra marca. A regra anterior de colisão pode recusar a Saída. `app/templates/ponto/bater_ponto_v2.html:379-393`, `app/ponto/registro_batida.py:222-233` |
| Dois toques reais no mesmo minuto | A marca contém milissegundos. Ainda existe deduplicação por tipo e colisão de tipos opostos, anteriores à obra. Uma segunda batida verdadeira pode ser descartada. **Lista 1.** `app/api/views_core.py:539-546`, `app/ponto/registro_batida.py:188-197,222-233` |
| Duas pessoas no mesmo aparelho | As consultas da marca são separadas pelo colaborador e a API confere a autoria. `app/api/views_core.py:398-402`, `app/ponto/registro_batida.py:202-206` |
| Relógio errado, envio direto | A hora efetiva continua sendo a do servidor. `app/api/hora_do_aparelho.py:135-139` |
| Relógio errado, primeiro envio sem gravação | Pode gravar hora incorreta quando a marca entra na janela de 48 horas. **Bloqueio 3.** `app/api/hora_do_aparelho.py:141-145` |
| Marca de batida retratada pelo DP | A busca pela marca inclui a retratada. Pode devolver seu ID, reconhecer o toque histórico e esvaziar a fila sem ressuscitá-la. `app/ponto/registro_batida.py:202-208`, `app/static/pwa.js:218-222` |

Coincidência exata de marcas entre dois toques distintos da mesma pessoa, após acerto do relógio ou em dois aparelhos, permanece possível pelo desenho da chave. Frequência real [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:393`, `app/ponto/registro_batida.py:206`.

## 3. Quem lê `timestamp_dispositivo`

| Leitor | Efeito da volta |
|---|---|
| Tela de revisão offline | Exibe o campo quando preenchido, mas seleciona a fila por `origem='offline_pendente'` e `aprovada=False`. `app/templates/ponto/batidas_offline_pendentes.html:71-72`, `app/ponto/views.py:453-456` |
| Contador `descartadas()` | **Muda de resposta.** Uma batida online com marca dez minutos adiantada entra no contador de divergências. `app/api/hora_do_aparelho.py:156-187` |
| Relatório | Usa as batidas apuráveis e sua hora efetiva. `app/relatorios/views.py:568`, `app/ponto/turnos.py:2997-3030` |
| Disputa | Localiza a batida pela hora efetiva. `app/chamados/detector_anomalias.py:141` |
| Exportação | Usa `timestamp` das batidas apuráveis. `app/folha/export.py:571-573` |
| Motor | Consome `timestamp`. `app/ponto/motor_calculo_v2.py:639-670` |

O contador `descartadas()` já estava catalogado como sem leitor de produção. O efeito hoje é **Lista 2**, incluindo a divergência entre o contador e a trilha, pois o envio online sem `timestamp_dispositivo` não emite essa trilha. `bin/esmeril_batida_censo_de_hoje.txt:15`, `app/api/hora_do_aparelho.py:135-139`.

## 4. A escrita

Fora das duas APIs, há uma terceira porta PWA, a triagem. Ela chama `registrar_batida` sem `marca_toque`, portanto conserva a busca anterior. `app/ponto/services/triagem_batida.py:719-737`.

Os chamadores administrativos e materializadores também não fornecem `marca_toque`. A consulta nova é condicionada ao argumento e ao canal PWA. `app/chamados/services/regularizacao_ext.py:67`, `app/chamados/services/materializacao.py:1753,1880`, `app/ponto/services/veredito_celula.py:618`, `app/ponto/registro_batida.py:203-206`.

**Custo por batida:** nenhuma consulta adicional de chave, porém a consulta existente passa a conter um OR. Há unicidade em `(colaborador, timestamp)` e índice de `timestamp`. Não há índice da marca. O banco pode precisar percorrer o histórico daquele colaborador até localizar a marca. Plano efetivo e custo em milissegundos [nao verificado]. `app/ponto/models.py:80,111-114`, `app/ponto/registro_batida.py:202-207`.

Um `retratada_em` preenchido exclui a batida da primeira procura temporal, mas não da busca pela chave. `app/ponto/registro_batida.py:188-208`.

## 5. Os dois limites conhecidos

### Bloqueio 1 — Dois envios concorrentes fabricam batida

Há produtor no navegador real:

1. Duas abas leem a mesma pendência. Cada aba possui seu próprio `syncEmCurso`.
2. A marca está no futuro por erro do relógio.
3. Cada pedido recebe um `agora` diferente.
4. As duas consultas podem terminar antes da primeira inserção.
5. A unicidade existente protege horas iguais, enquanto ambas as horas efetivas são diferentes.

`app/static/pwa.js:176-206`, `app/api/hora_do_aparelho.py:147-153`, `app/ponto/registro_batida.py:207-246`, `app/ponto/models.py:111`.

O teste concorrente existente provoca a passagem das duas requisições pela consulta anterior à escrita. Ele não demonstra a proteção de horas efetivas diferentes. `app/core/tests/test_batida_sem_rede.py:119-123`.

**Segura.** A frequência em produção é [nao verificado]. Existe, contudo, caminho pelas portas de produção, como exige `CLAUDE.md:167-171`.

### Bloqueio 2 — Primeiro desfecho sem gravação da marca

Exemplo pela porta real:

- Às 11h30 existe uma Entrada.
- Às 11h31 ocorre outro toque de Entrada, com relógio dez minutos adiantado.
- A API responde `ja_registrada` pela janela temporal, sem gravar a marca das 11h41.
- A resposta se perde. Depois das 11h41, a fila retorna.
- A janela original deixou de encontrar a Entrada das 11h30. A busca pela marca também não encontra registro. Pode nascer outra batida.

`app/api/views_core.py:539-546`, `app/templates/ponto/bater_ponto_v2.html:397-409`, `app/static/pwa.js:205-206`, `app/ponto/registro_batida.py:203-239`.

O mesmo problema existe quando o primeiro desfecho é `ignorada_intervalo`. A porta retorna sem criar uma linha associada à nova marca. `app/ponto/registro_batida.py:226-233`, `app/api/views_core.py:684-697`.

**Segura.** Repetição de toque e resposta inconclusiva têm caminhos normais na tela. Ocorrência efetiva no dado de produção [nao verificado].

### Bloqueio 3 — Hora incorreta após falha anterior à escrita

A própria expectativa do teste de origem registra a diferença. Para A, cujo primeiro pedido falhou antes da escrita, o teste espera `HORA.replace(minute=40)`. Para B, cuja escrita precedeu o 500, espera `HORA`. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`.

O toque ocorreu às 11h30 e, no primeiro caso, a batida nasce às 11h40. A fila transforma a marca errada em hora efetiva. `app/static/pwa.js:121,205`, `app/api/hora_do_aparelho.py:141-145`.

O problema do relógio antecede a volta. O novo reenvio automático de 500 antes da escrita acrescenta esse caminho à v2. `app/templates/ponto/bater_ponto_v2.html:401-409`.

### Redução literal dos bloqueios 1, 2 e 3

Sai da entrega o reenvio automático. A guarda local e a identificação podem permanecer para conferência humana. É a redução anteriormente discutida em x_4 e altera o contrato de E-1 [nao verificado quanto ao aval dessa redução].

Para isso, saem os disparos:

```javascript
if (navigator.onLine) Promise.resolve(syncEmCurso).then(sincronizarBatidas);
if (paginaColaborador) setInterval(sincronizarBatidas, 60000);
if (navigator.onLine) sincronizarBatidas();
```

Também saem os disparos de sincronização por mensagem, reconexão e Sim, e o corpo de envio automático. `app/static/pwa.js:20,142,176-228,255,404-417`.

O aviso correspondente passa a informar:

```javascript
const motivo = 'Batida guardada. Confira o espelho e procure o DP.';
```

`app/static/pwa.js:269`. A retirada deve alcançar os símbolos que ficarem sem chamador, conforme `CLAUDE.md:172`.

## 6. O toque nunca prende

| Condição | Resultado |
|---|---|
| Câmera negada ou pendente | Segue sem foto, com prazo de espera. `app/templates/ponto/bater_ponto_v2.html:334-338` |
| GPS mudo | Duas esperas limitadas, de 10 e 12 segundos. `app/templates/ponto/bater_ponto_v2.html:323-342` |
| GPS rejeita a promessa | A exceção é tratada e o envio prossegue sem requisitos. `app/templates/ponto/bater_ponto_v2.html:384` |
| IndexedDB recusa abertura | A abertura possui prazo de cinco segundos. Com rede, a rejeição do gap permite prosseguir. Sem rede, pode falhar a guarda, com aviso e liberação do botão. `app/static/pwa.js:52-70`, `app/templates/ponto/bater_ponto_v2.html:383,413-414` |
| `lerConfig` fica pendente | **Bloqueio 4.** Não há prazo para a leitura após a abertura do banco. |
| iPhone congela a página | As quatro guardas evitam recargas enquanto o toque está em curso. Retomada física das promessas [nao verificado]. `app/static/pwa.js:46,519`, `app/templates/ponto/bater_ponto_v2.html:369-372` |

### Bloqueio 4 — IndexedDB entrou no caminho da batida online

O botão é desabilitado e depois espera `lerConfig('ntp_gap')` antes de qualquer POST. Essa promessa responde apenas por `onsuccess` ou `onerror`, sem prazo próprio. Enquanto ela estiver pendente, o `finally` permanece inalcançável. `app/templates/ponto/bater_ponto_v2.html:377-383,414`, `app/static/pwa.js:83-90`.

Ocorrência física no iPhone [nao verificado]. A dúvida segura pelo `CLAUDE.md:171`.

**Redução literal:** sai da entrega a leitura obrigatória do gap antes do POST, removendo:

```javascript
var gap=typeof identidadeDaPagina!=='undefined' && identidadeDaPagina ? (await lerConfig('ntp_gap').catch(()=>0) || 0) : 0;
fd.set('marca_toque', new Date(instante+gap).toISOString());
```

A chamada de guarda volta à assinatura sem `gap` antecipado. `app/templates/ponto/bater_ponto_v2.html:383,393,409`. Essa redução acompanha a retirada de E-1 e do reenvio automático descrita acima.

## 7. A subida

| Combinação | Resultado |
|---|---|
| Página antiga, servidor novo | Pedidos sem identidade e sem `da_fila` continuam aceitos. A proteção de autoria depende do protocolo novo. `app/api/identidade_da_batida.py:8-14` |
| Página nova, servidor antigo | Pode ignorar a marca e a identidade, permitindo repetição ou mistura de autoria. Caminho histórico descrito em x_3, B9 [nao verificado na versão anterior executável]. |
| SW novo, página antiga | O SW não intercepta POST. A casca fica desligada pelo padrão novo. `app/static/sw.js:2,38,50-53`, `app/config/settings/base.py:168` |

### Bloqueio 5 — Ordem de publicação

O deploy existente coleta os estáticos antes de recarregar os processos, e o Caddy encaminha a API para o core e as páginas para a UI. `bin/deploy.sh:252-255,338-351`, `Caddyfile:8-10`.

A retirada desse bloqueio exige excluir a publicação conjunta e cumprir literalmente:

1. Publicar as duas portas da API e aguardar a saída dos workers anteriores.
2. Publicar as telas e o JS.

Ensaio dessa passagem [nao verificado].

Para desligar a casca, aplicar `PWA_TELA_SEM_REDE=False` ao ambiente dos processos. A alteração participa da versão do SW. A chave governa a casca, enquanto a fila continua ativa. `app/config/settings/base.py:168`, `app/core/views.py:564,576,592`, `app/static/sw.js:50-53`.

Desligamento operacional ensaiado [nao verificado].

## 8. Android e prova

O código do Android não está demonstrado na cópia examinada [nao verificado]. O servidor documenta o envio de `device_id` pelo aplicativo e com isso determina o canal APK. `app/ponto/registro_batida.py:83-91`.

As duas portas recebem `marca_toque`, mas a escrita descarta esse argumento quando o canal é diferente de PWA. `app/api/views.py:697`, `app/api/views_core.py:681`, `app/ponto/registro_batida.py:203`.

O teste usa `device_id='android-teste'` sem enviar simultaneamente a marca. Portanto, não detectaria o mutante que elimina a restrição de canal. **Falta essa cobertura de isolamento**, Lista 3. A existência de um produtor Android que envie a marca permanece [nao verificado]. `app/core/tests/test_batida_sem_rede.py:152-158`.

### Bloqueio 6 — Prova obrigatória

Há código de teste para o caso de origem, autoria, staff, concorrência, confirmação e chave desligada. `app/core/tests/test_batida_sem_rede_desfecho.py:101-115`, `app/core/tests/test_batida_sem_rede.py:75-85,119-123`, `app/core/tests/test_batida_sem_rede_casca.py:38-55`, `app/core/tests/test_sw_offline_fallback.py:121-124`.

O material recebido termina dentro do x_7. Resultados de RED, mutantes, suíte inteira, ensaio da subida e iPhone físico do x_8 permanecem [nao verificado]. [nao verificado]

A dependência da folha está restaurada. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`, `app/chamados/services/fio.py:662`.

A suíte verde e a prova exigida pelo rito permanecem portões de pouso. A redução funcional diminui o que precisa ser provado. A prova da entrega restante continua obrigatória. `CLAUDE.md:175-177`. [nao verificado]

## 9. L-111 e tetos

### Linhas que entram na última volta

Contagem manual das linhas acrescentadas no anexo x_6, incluindo substituições.

| Produto | Entram |
|---|---:|
| Duas APIs | 4 |
| Settings | 1 |
| Context processor | 2 |
| Registro da batida | 5 |
| PWA JS | 6 |
| Casca neutra | 1 |
| Duas bases | 4 |
| V2 | 36 |
| Triagem | 2 |
| **Total** | **61/80** |

| Testes | Entram | [nao verificado]
|---|---:|
| `navegador_sem_rede.py` | 1 |
| `test_batida_sem_rede.py` | 13 |
| `test_batida_sem_rede_casca.py` | 5 |
| `test_batida_sem_rede_desfecho.py` | 11 |
| `test_sw_offline_fallback.py` | 5 |
| `test_l030_forma_js.py` | 5 |
| `test_pergunta_da_batida_repetida.py` | 5 |
| **Total** | **45/45** |

Fonte das contagens, anexo x_6. Correspondência com Git [nao verificado]. O teto agregado da peça não é recontável integralmente porque o x_7 fornecido está interrompido [nao verificado].

A escrita órfã de `ntp_calculado_em` saiu. `app/static/pwa.js:108`, `app/core/tests/navegador_sem_rede.py:61`.

### Lista consolidada — 9 achados

1. Dois toques verdadeiros próximos podem ser absorvidos pelo dedup anterior. `app/api/views_core.py:541`, `app/ponto/registro_batida.py:231-233`.
2. Contador de horas descartadas ganha divergências de batidas online. `app/api/hora_do_aparelho.py:156-187`.
3. Falta teste específico de isolamento da marca no APK. `app/core/tests/test_batida_sem_rede.py:152-158`.
4. Evento `sync-batidas` permanece sem produtor de registro encontrado. `app/static/sw.js:102-121`.
5. Template antigo `bater_ponto.html` permanece sem renderizador encontrado. `app/ponto/views.py:248-256,377`.
6. Triagem online mantém envio direto por formulário, sujeito à falha de rede durante o POST. `app/templates/ponto/triagem/apto.html:247`.
7. Idade da pendência e hora mostrada podem divergir da hora corrigida enviada. `app/static/pwa.js:146,205,244`.
8. Conta de gestão sem colaborador ainda pode abrir o banco de configuração para limpar a identidade. `app/static/pwa.js:93-97`.
9. Recusas persistentes voltam a cada minuto. `app/static/pwa.js:192,218-227,406`.

## 10. Mesma classe

- **Bloqueios 1, 2 e 3 — mesma classe de B5.** A repetição pode fabricar batida e a hora de uma tentativa pode divergir da hora real. `app/api/hora_do_aparelho.py:141-153`, `app/ponto/registro_batida.py:203-246`.
- **Bloqueio 4 — mesma classe de B6.** O toque pode ficar impedido de terminar. `app/templates/ponto/bater_ponto_v2.html:383`.
- **Bloqueio 5 — mesma classe de B9.** Convivência de versões incompatíveis. `bin/deploy.sh:252-255,338-351`.
- **Bloqueio 6 — mesma classe de B12.** Prova obrigatória integral [nao verificado].

**Veredito:** a marca melhora o caso sequencial de resposta perdida após gravação. A promessa de que o mesmo toque nunca fabrica outra batida continua aberta nos bloqueios 1 e 2. A última volta terminou. Pela lei da casa, cabe ao Ronald decidir se aceita reduzir a entrega à guarda local com conferência humana ou encerrar a obra. `CLAUDE.md:124-125,167-179`.

PERGUNTAS DE LEI: 1

## 30/12 07:00 · sessao e546427eb7e3 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: revisão e implementação das guardas | onde: app/core/intake_operador.py:198

Nenhuma alteração realizada. Numstat, implementação e RED [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 06:48 · sessao 5a3de6c35b13 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/chamados/views_resolver.py:538

### Entrega

- **P-1.** O dia solicitado passa a obedecer aos dias do caso ou à permissão de calendário. Previsto, batidas e escala seguem o dia autorizado. `app/chamados/views_resolver.py:538-543`
- **P-2.** A troca autorizada fora da área preserva o aviso próprio do caso. `app/chamados/services/resolver_caso.py:469-474`

### Numstat contra `4df30c86a6eb46d42fae1bcb2a6882bc4ecddba4`

| Produto | Entram | Saem |
|---|---:|---:|
| `views_resolver.py:538` | 3 | 0 |
| `resolver_caso.py:470` | 2 | 1 |
| **Total** | **5** | **1** |

| Teste | Entram | Saem | [nao verificado]
|---|---:|---:|
| `test_resolver.py:592` | 5 | 5 |
| `test_resolver_decide.py:1067` | 17 | 17 |
| **Total** | **22** | **22** |

Dentro do teto de oito linhas de produto e crescimento zero dos testes. [nao verificado]

### Três defeitos a plantar

**1. Permitir qualquer dia no endereço.** `app/chamados/views_resolver.py:538`

Remover integralmente:

```python
if dia_pedido and not (caso and dia_pedido in caso.get('dias', (caso['dia'],))) and not tem_acao(
        request.user, ACAO_ABRIR_CALENDARIO):
    dia_pedido = None
```

Cai `test_dp_supervisao_ti_abrem_e_decidem_so_seus_atos`, pela leitura de 10/12 sem `ver_cadastro`. `app/chamados/tests/test_resolver_decide.py:1100`

**2. Restringir todos ao dia principal.** `app/chamados/views_resolver.py:538`

Substituir a condição anterior por:

```python
if dia_pedido and not (caso and dia_pedido == caso['dia']):
```

Caem:

- `test_o_caso_de_varios_dias_lista_os_outros`, pelo segundo dia do caso. `app/chamados/tests/test_resolver.py:597`
- `test_dp_supervisao_ti_abrem_e_decidem_so_seus_atos`, pela leitura autorizada de 10/12. `app/chamados/tests/test_resolver_decide.py:1124`

**3. Restaurar o aviso indevido.** `app/chamados/services/resolver_caso.py:471`

Trocar:

```python
aviso=saida['aviso'] if atos_sem_area or troca else fora_da_area
```

Por:

```python
aviso=saida['aviso'] if atos_sem_area else fora_da_area
```

Cai `test_troca_no_mesmo_lugar_e_botao_legado_identico`. `app/chamados/tests/test_resolver_decide.py:1392`

**Conferência:** `git diff --check` sem erros. RED executado, mutantes executados, suíte e navegador [nao verificado]. A certificação fica com a sessão. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:48 · sessao 90ef42005149 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 2 | conta final 350/350 e 450/450 | proximo: reduzir e conferir as provas | onde: app/chamados/services/painel.py:513

Conta projetada sobre a medição fornecida em x_6. Numstat final independente [nao verificado].

## 1. Ponto 1

**(a) Lista fechada dos escritores de texto integralmente livre com origem nula.**

- Abertura pelo aplicativo. `app/api/views.py:2101-2149`.
- Resposta pelo detalhe do chamado. `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2332-2350`.

Os demais escritores com origem nula e autor colaborador acrescentam texto obrigatório próprio, impedindo a coincidência integral:

- Resposta de disputa. `app/chamados/services/disputa_emissao.py:1822-1829`.
- Declaração de ausência e horário. `app/chamados/services/declaracao_texto.py:224,464-466`.
- Resposta tardia. `app/chamados/services/resposta_tardia.py:53-54`.
- Regularização e anuência. `app/ponto/services/regularizacao.py:137-139`, `app/ponto/services/triagem_batida.py:371`.

As duas criações diretas encontradas em código de produção pertencem à própria porta. `app/chamados/services/nota.py:108,112`. Existe selo de exclusividade dessa escrita. `app/chamados/tests/test_porta_nota_do_fio.py:61-65`.

**(b) SEGURA.** As três portas aceitam a frase integral e o filtro omite a fala nova da última mensagem. A regra bloqueia regressão criada pela volta e defeito no caminho da fatia, independentemente da raridade. `CLAUDE.md:166-171`, `app/chamados/services/painel.py:506-515`. Reprodução executada e ocorrência real [nao verificado].

## 2. Alterações literais de produto

`app/api/views.py:2149`

```diff
-    _nota.anexar_ocorrencia(chamado, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user)
+    _nota.anexar_ocorrencia(chamado, descricao, tipo='abertura_pelo_colaborador', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

`app/chamados/services/acoes_chamado.py:355`

```diff
-            origem_mensagem_dp='pessoa' if gestor else None)
+            origem_mensagem_dp='pessoa')
```

`app/colaboradores/views.py:2350`

```diff
-            _nota.anexar_ocorrencia(chamado, descricao, tipo='solicitacao_beneficio', autor_tipo='colaborador', autor_user=request.user)
+            _nota.anexar_ocorrencia(chamado, descricao, tipo='solicitacao_beneficio', autor_tipo='colaborador', autor_user=request.user, origem_mensagem_dp='pessoa')
```

**Redução de uma linha da própria peça**, em `app/chamados/services/painel.py:478-480`.

```diff
-        v = _part['mapa'].get(c_id) or 'registro'
-        if v not in ORD:
-            v = 'registro'
+        v = _part['mapa'].get(c_id)
+        v = v if v in ORD else 'registro'
```

As três linhas entram em x_5. A redução conserva o resultado para todos os verbos, valor ausente e `None`. `app/chamados/services/verbos.py:30-55`, `app/chamados/services/painel.py:475-482`.

**Produto: 348 + 3 − 1 = 350/350.** Numstat final [nao verificado].

## 3. Exclusão da frase antiga

**Conservar.** Se retirar somente a exclusão pela frase integral, a nota automática histórica sem origem volta a poder ocupar a última mensagem, com autor e horário apresentados como fala do colaborador. O teste exige sua exclusão. `app/chamados/services/painel.py:509-515`, `app/templates/chamados/partials/_lista_resumo.html:62-63`, `app/chamados/tests/test_central_rapida.py:164-170`.

A coincidência integral nas falas históricas fica na LISTA. A existência de casos reais permanece [nao verificado].

## 4. Ponto 2

**Fecha mediante aprovação da prova descrita.** A execução ainda está [nao verificado]. Conferir:

1. Navegador real com 600 pessoas, 6.000 chamados e as 25 primeiras pessoas corretas. `app/chamados/services/painel.py:500-503`.
2. Números das pílulas e recortes correspondentes. `app/chamados/services/painel.py:238-242,349-350`.
3. Última fala humana, horário, negrito e ponto de mensagem não lida. `app/templates/chamados/partials/_lista_resumo.html:60-63`.
4. Clique na linha abre a conversa, carimba a leitura e atualiza a lista. `app/chamados/views.py:1040`, `app/chamados/tests/test_central_rapida.py:131-138`.
5. Endereço das setas em página nova, preservando filtros, modo, página e mensagens por ler, sem abertura do fio. `app/templates/chamados/painel_gestao.html:447`, `app/templates/chamados/partials/_paginacao_chamados.html:6,11`, `app/templates/chamados/partials/_lista_resumo.html:12,17`.
6. Tempos dentro do aval, ausência da contagem do lote e provas visuais exigidas em x_1. Resultado [nao verificado].

## 5. Decisão

**REDUZIR.** Há um teste existente que cairá com a mudança. Ele exige expressamente origem nula na resposta do titular. `app/chamados/tests/test_origem_mensagem_dp.py:137`.

```diff
-        self._origem(ch, 'Mensagem titular', None, 'colaborador', titular)
+        self._origem(ch, 'Mensagem titular', 'pessoa', 'colaborador', titular)
```

Recuperar uma linha de teste preservando a mesma chamada, em `app/chamados/tests/test_central_rapida.py:65-66`.

```diff
-        nota.anexar_ocorrencia(cb, 'Comprovante anexado pelo colaborador.',
-                              tipo='comprovante_anexado', autor_tipo='colaborador')
+        nota.anexar_ocorrencia(cb, 'Comprovante anexado pelo colaborador.', tipo='comprovante_anexado', autor_tipo='colaborador')
```

Nenhuma outra asserção conflitante encontrada nas três pastas de testes pesquisadas. Execução [nao verificado]. [nao verificado]

**Lista fechada:** quatro alterações de produto do item 2 e duas alterações de teste acima. Conta projetada de **350/350 e 450/450**. O diff de teste contra a base permanece [nao verificado]. [nao verificado]

Refazer a prova das três portas com a frase integral, a exclusão da nota legada, os testes de origem e da Central, a prova do item 4, os defeitos plantados pertinentes, o numstat e a suíte do comboio. `CLAUDE.md:168-175,277-281`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 06:42 · sessao 3bac601dbd89 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 6 | proximo: separar 3f e devolver o restante ao Ronald | onde: app/chamados/services/painel.py:513

## 1. Os quatro bloqueios de x_2

| Bloqueio | Veredito | Resultado |
|---|---|---|
| Fala humana omitida | **FALTA** | O prefixo livre foi preservado, mas a coincidência integral ainda pode ocultar uma fala nova. `app/chamados/services/painel.py:513` |
| Abertura pela paginação | **CURADO** | As quatro setas receberam `so_filtro=1`. A guarda impede a abertura involuntária. `app/templates/chamados/painel_gestao.html:447` |
| Pronto integral | **FALTA** | X_7 completa as medidas, relata as fotos e apresenta o primeiro RED. O caso de origem no navegador com 6.000 chamados permanece [nao verificado]. |
| Teto | **CURADO pelo dado fornecido** | X_7 informa 348/350 linhas de produto e 450/450 de teste. Numstat independente [nao verificado]. | [nao verificado]

## 2. A nota antiga

**CURADO quanto à nota automática.** A frase do escritor e a do filtro coincidem literalmente:

```text
[Solicitacao de correcao - 1/2 usadas]
Colab solicitou reabrir o questionario para corrigir respostas.
```

A segunda ocorrência usa `2/2 usadas`. O contador é incrementado antes da escrita e a guarda impede a terceira ocorrência. A quebra de linha, a pontuação e a grafia coincidem. `app/chamados/models.py:2822-2839`, `app/chamados/services/painel.py:513`.

As antigas portas web e aplicativo foram reunidas em um escritor. O comentário da mudança registra expressamente que ambas produziam a mesma frase. `app/core/portas.py:430-435`, `app/chamados/views.py:1514`, `app/api/views.py:2693`.

Outra forma histórica da nota [nao verificado]. Se existir, poderá aparecer como fala do colaborador e substituir a última mensagem humana e sua hora na linha. `app/chamados/services/painel.py:506-521`, `app/templates/chamados/partials/_lista_resumo.html:62-63`.

### Bloqueio 1 — Uma fala nova ainda pode ser ocultada

**FALTA.** A redução resolveu o prefixo amplo. Restaram três escritores de produção que aceitam texto livre e gravam origem nula.

- Abertura pelo aplicativo. `app/api/views.py:2099-2149`.
- Resposta pelo detalhe do chamado. `app/chamados/views.py:612`, `app/chamados/services/acoes_chamado.py:348-355`.
- Solicitação de benefício. `app/colaboradores/views.py:2332-2350`.

Se a pessoa enviar literalmente uma das duas frases acima, a porta grava a fala com origem nula e o resumo a exclui. O texto continua no fio, porém perde sua posição de última mensagem. Há caminho de produção para essa entrada. Ocorrência efetiva [nao verificado]. `app/chamados/services/nota.py:91-94`, `app/chamados/services/painel.py:506-515`.

**Conserto proposto em três linhas:** declarar origem `pessoa` nesses três escritores. A autorização para alterar os escritores precisa ser revista, pois x_4 os preservou. A ambiguidade dos registros anteriores permanece na LISTA.

## 3. Paginação e endereços

**CURADO.**

- Os quatro `href` preservam página, modo, pessoa, busca, situação, urgência, empresa, praça e verbo. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.
- A entrada completa recebe esses parâmetros e pagina o resultado. `app/chamados/views.py:859-875`, `app/chamados/services/painel.py:361-362,502-503`.
- `so_filtro=1` impede o pedido do modal que carimba a leitura. `app/templates/chamados/painel_gestao.html:437-449`, `app/chamados/views.py:1037-1040`.
- O clique normal conserva o `hx-get` da paginação e substitui somente a lista. `app/templates/chamados/partials/_paginacao_chamados.html:6-11`, `app/templates/chamados/partials/_lista_resumo.html:12-17`.

**DIFERE quanto aos outros endereços.** Permanecem endereços destinados à abertura explícita da conversa.

- Cadastro de realidade. `app/escala/services/cadastro_realidade.py:15`.
- Retorno de reabertura do questionário. `app/templates/chamados/partials/modal_fio.html:418`.
- Destinos com chamado ou pergunta definidos. `app/chamados/services/tarefa_do_dia.py:916-919`.

Também permanecem os parâmetros de retorno nos dois `data-volta-filtros-pagina`. O consumidor os mescla e acrescenta `_abrir_volta` quando captura um formulário de conversa aberta. `app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/core/_posicao_volta.html:56-77`.

Execução real das setas em outra aba e por favorito [nao verificado].

## 4. Asserções e prova

**CURADO quanto à redução dos testes.** [nao verificado]

| Teste | Conferência preservada | [nao verificado]
|---|---|
| Última fala | Origem, conteúdo, avisos não lidos e exclusão das notas antigas. Acrescentou a fala com prefixo coincidente. `app/chamados/tests/test_central_rapida.py:158-179` |
| Resumo | Nome, botão da linha, ausência da lista interna e identificação do fio. Acrescentou a guarda da seta. `app/chamados/tests/test_resumo_so_a_pagina.py:41-46` |
| Navegador | Página 2, conversa fechada e verificação de `so_filtro`. `app/chamados/tests/test_smoke_central_limpa.py:114-119` |

Nenhuma asserção das trocas apresentadas em x_5 foi perdida. O `cat` do anexo falhou por ausência do arquivo local. A comparação utilizou o patch fornecido no pedido.

### Bloqueio 2 — Pronto integral

**FALTA.** A medida fornecida em x_7 atende ao item 3g:

| Operação | Comum | Pior |
|---|---:|---:|
| Abrir | 0,423 s | 0,620 s |
| Mensagens | 0,224 s | 0,411 s |
| Validar | 0,202 s | 0,413 s |
| Cobrar | 0,164 s | 0,360 s |
| Decidir | 0,221 s | 0,422 s |
| Arquivados, rodada anterior | 0,065 s | 0,080 s |

Execuções e fotos conferidas independentemente [nao verificado].

O ensaio de volume usa o cliente Django. O ensaio do navegador cria uma cena pequena. X_7 ainda não demonstra o caso de origem reunindo o navegador real e as 600 pessoas com 6.000 chamados. `app/chamados/tests/test_central_rapida.py:86-106`, `app/chamados/tests/test_smoke_central_limpa.py:95-108`.

Os testes novos das setas conferem o endereço no HTML, enquanto a navegação efetiva pelo endereço permanece [nao verificado]. `app/chamados/tests/test_resumo_so_a_pagina.py:44`, `app/chamados/tests/test_smoke_central_limpa.py:114`.

**Conserto:** completar a prova exigida. Zero linhas de produto. `CLAUDE.md:168-171`.

## 5. Mesma classe

- **Bloqueio 1 — mesma classe sim.** X_2 dizia “Fala humana omitida da última mensagem”. A exclusão permanece para a coincidência integral. `app/chamados/services/painel.py:509-515`.
- **Bloqueio 2 — mesma classe sim.** X_2 dizia “Pronto integral”. Ainda falta demonstrar uma condição do caso de origem. `CLAUDE.md:168-171`.

## 6. Menor pedaço independente

**Item 3f**, supressão da abertura automática da primeira conversa, pode constituir um recorte próprio. A guarda dos destinos explícitos permanece, e a abertura por clique continua disponível. Esse recorte independe da classificação da última fala. `app/templates/chamados/painel_gestao.html:437-451`, `app/templates/chamados/partials/_lista_chamados.html:44`.

A prova e o teto desse recorte separado ficam [nao verificado]. O teto da obra impede outra volta de construção. `CLAUDE.md:277-281`.

## LISTA — 6 itens

1. Contagens antigas na abertura completa. `app/chamados/services/painel.py:212-229`.
2. Raio-X com verbo `mensagens`. `app/templates/chamados/painel_gestao.html:607-611`.
3. Saldo de foco e rolagem. `app/templates/chamados/painel_gestao.html:304-312,647-654`.
4. Coincidência integral de falas humanas **legadas** sem origem. `app/chamados/services/painel.py:509-515`.
5. Botão Devolver após recusa por devolução concorrente. `app/chamados/views_arquivar.py:90-91`.
6. Portas antigas de arquivamento, destinadas à fatia própria da L-111. `app/chamados/urls.py:41-43`, `app/core/juizes.py:1086-1087`.

PERGUNTAS DE LEI: 0

## 30/12 06:41 · sessao c9a74d87e19f · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · verificador · origem=Code

RESUMO: mesma classe sim | seguram 4 | reduzir | acrescentam 1 de produto e 0 de teste | proximo: redução e ensaio físico | onde: app/templates/core/partials/_supervisores_script.html:382

Referências abreviadas:

- S = `app/templates/core/partials/_supervisores_script.html`.
- Q = `app/templates/core/partials/_supervisores_quadros.html`.
- T = `app/core/tests/test_smoke_supervisao_campo.py`.
- E = `app/colaboradores/services/estrutura.py`.

## 1. Mesma classe?

| Achado | Mesma classe? | Trecho da segunda leitura |
|---|---|---|
| D1 | Sim | C3, «apaga a recusa ou o Desfazer de um ato de posto». S:376-382. |
| D2 | Sim | C2, «Segundo toque oferecido fica perdido». S:164,610-613. |
| D3 | Não | C2, «O controle indisponível precisa ficar explicitamente indisponível». Agora há perda de foco na saída da indisponibilidade. S:312-318,611-613. |
| D4 | Sim | C4, «Arrasto real entre navegadores ainda sem prova». S:499-535. |

## 2. D1 — Desfazer errado

- A fila A grava, publica seu ato e solicita releitura. A fila B grava outro posto para o mesmo destinatário, publica seu ato e solicita outra releitura. Ambas podem compartilhar a promessa pendente. S:342-383,238-259.
- A última releitura falha. O aviso tem texto idêntico nas duas filas. O primeiro tratador republica A e altera o texto, impedindo o segundo tratador de republicar B. O caminho existe. S:380-382.
- O servidor pode aceitar A, pois confere o último ato **sobre cada posto**. Postos distintos permitem desfazer A depois de B. E:327-339.
- **Segura.** A pessoa pede Desfazer a última mudança e pode devolver outro posto. S:463, E:327-339.
- A hipótese de passar `null` fecha a republicação do ato errado em qualquer ordem dos dois tratadores. Um deles poderá retirar o botão, nenhum poderá republicar seu identificador anterior. S:142-151,380-382.
- O Desfazer publicado antes da falha continua correto enquanto representa o último ato confirmado. Cada fila inicia limpando o aviso e publica o identificador recebido do servidor. S:344-376. [nao verificado]
- `postos:mudaram` tem a mesma comparação por texto e já passa `null`. S:721-728. `gravar()` também oferece Desfazer quando a releitura falha, mas trabalha sob trava exclusiva e publica seu próprio ato. S:165-210.

## 3. D2 — Disponibilidade enganosa

- Fila andando → abrir gaveta → Passar → `ocupar(true)` → espera por `fimFila`. A gaveta fica inerte e seu botão conserva a aparência ordinária. S:164,607-619.
- **Segura pelo clique perdido.** A extensão do seletor elimina a diferença visual entre os quadros ocupados e a gaveta ocupada. Q:10.
- Os dois elementos são separados, portanto suas opacidades não se multiplicam. Um botão já desabilitado dentro da gaveta terá também as cores apagadas da casa. A legibilidade efetiva precisa de inspeção visual. Q:10, `app/static/css/hasner-ponto.css`:554-564. [nao verificado]

## 4. D3 — Foco

- **Fechar durante a espera:** `fecharDrawer()` incrementa a abertura, dispara o evento e tenta devolver o foco. A raiz inerte impede a devolução. Depois da fila, a trava libera e o tratador retorna. S:312-318,611-613,712-718, `app/templates/core/_drawer_generico.html`:87-92.
- Na base fornecida, Soltar perguntava antes de ocupar a tela. Durante a gravação, o `finally` devolvia o foco após liberar a raiz. A espera anterior à pergunta introduziu a regressão. S:427-430,225-229, anexo x_5.
- **Botão desaparecido:** o POST modifica o molde, `desenhar()` troca os filhos da lista e `preencher()` procura o controle antigo. Quando ele saiu do quadro, perde-se o foco. S:84-98,361-369.
- Na base, Dar e Tirar eram controles externos à lista, e a conclusão da gravação focalizava o aviso. O equivalente funcional conservava um destino de foco. S:230-236, anexo x_5. A execução no ar permanece [nao verificado].
- **Segura por regressão.** O quadro de origem é um destino focalizável existente. Q:40,46.
- Há ainda duas manifestações da mesma perda de foco que devem entrar na redução. O botão Vincular desaparece quando acaba a lista, e o cancelamento de Passar tenta restaurar o foco antes de retirar o `inert`. S:67-71,427-428, `app/templates/core/_dialogo.html`:149-154. O comportamento efetivo do navegador nesses dois casos está [nao verificado].

## 5. D4 — Prova

- `dragstart` guarda os elementos arrastados e gera um tipo exclusivo. O redesenho remove os elementos da página, mas conserva a variável `arrastado`. S:84-89,369,491-518.
- Se o navegador continuar entregando `dragover` e `drop` com aquele tipo, ambos serão reconhecidos. O destino usa os donos vistos no começo do gesto, e a porta recusa fotografia vencida. S:499-533,332-336, E:316-319.
- O `dragend` é ouvido na raiz. Se for entregue somente à origem já desconectada, poderá deixar de alcançar esse tratador. Um arrasto posterior recebe outro tipo, evitando aproveitar o estado residual. S:516,535. O comportamento especificado e implementado pelo Chrome está [nao verificado].
- **Segura pela prova pendente do gesto aprovado.** O teste existente fabrica `DragEvent` e `DataTransfer`. T:108-119,161-166. [nao verificado]
- Ensaio fora da suíte, em ambiente de teste: prender a resposta do primeiro +, iniciar com o mouse o arrasto de outro posto, liberar a resposta mantendo o botão pressionado, conferir que a origem saiu do DOM, mover até o destino e soltar. Conferir destaque, exatamente um POST do segundo posto, destinatário correto e números finais. Repetir cancelando o gesto. T:50-64,667,1464-1468. [nao verificado]
- **Se verde, D4 fecha com zero linhas de produto.** A execução permanece [nao verificado]. [nao verificado]

## 6. Lista da leitura

| Item | Decisão |
|---|---|
| 3. Trava permanente | Lista. Caminho ordinário que a produza [nao verificado]. S:167-229. |
| 4. Espera prematura do teste | Lista de prova. Número errado persistente [nao verificado]. T:54,98. | [nao verificado]
| 5. Combinação de versões | Lista, conforme a decisão anterior. Execução efetiva [nao verificado]. S:250. |
| 6. BACKLOG F3 | Falta registro localizado. `app/docs/BACKLOG.md`:3085-3086. |
| 7. Marcador da equipe | Lista. L-111, sem regressão demonstrada. `_supervisores_moldes_postos.html`:5. |
| 8. Busca de pessoas apagada | Lista. A releitura pode apagar a busca em andamento. S:271-279,469-486. |
| 9. Contagem independente | [nao verificado]. O total de 500 vem do dado fornecido. |
| Recusa substituída ao confirmar Passar | Lista. O ato seguinte confirmado assume o aviso. S:172,376,428-430. |

## 7. DECISÃO — REDUZIR

| Arquivo e linha | Antes | Depois | Produto |
|---|---|---|---:|
| S:382 | `ato, !!recusas.length);` | `null, !!recusas.length);` | 0 |
| Q:10 | `#painel-campo-quadros[inert] #quadros-supervisores { opacity:.5; }` | `#painel-campo-quadros[inert] #quadros-supervisores, [data-supervisor-gaveta][inert] { opacity:.5; }` | 0 |
| S:611 | `try { if (fila.length) await fimFila; } finally { ocupar(false); }` | `try { if (fila.length) await fimFila; } finally { ocupar(false); if (!drawerVisivel() && numeroAberturaDrawer === contexto.abertura + 1) devolverFoco(contexto.origem); }` | 0 |
| S:97 | `if (volta) volta.focus({preventScroll: true});` | `if (foco) { volta?.focus({preventScroll: true}); if (document.activeElement !== volta) lugar.closest('[data-quadro]').focus({preventScroll: true}); }` | 1 |
| S:68 | `lote.hidden = !buscando \|\| !visiveis.length;` | `if (document.activeElement === lote && (!buscando \|\| !visiveis.length)) um('[data-quadro="postos"]').focus({preventScroll: true}); lote.hidden = !buscando \|\| !visiveis.length;` | 0 |
| S:428 | `finally { ocupar(false); }` | `finally { ocupar(false); if (emCena(contexto)) linha.querySelector('[data-excluir]').focus({preventScroll: true}); }` | 0 |

A linha 97 conta uma porque era linha de contexto na base x_5. As demais já pertencem à fatia. Total de produto proposto: **450**.

**Testes, sem aumentar o arquivo:** [nao verificado]

- T:303-304, trocar o clique em Desfazer e sua espera pela conferência de botão escondido e identificador vazio, seguida de `await relerDaGaveta();`. T:1433, desfazer diretamente no preparo do cenário com `estrutura.desfazer_supervisao(ato, ator=self.admin)`. T:1449, primeiro `True` passa a `False`.
- T:1466, acrescentar à condição de gaveta inerte a conferência de `Number(getComputedStyle(local).opacity) < 1`.
- T:298-300, focalizar o + antes do clique e conferir o foco no quadro de origem após seu desaparecimento. T:1018-1036, adaptar o cenário de Escape para fechar durante a espera anterior a Passar.
- Provar também as duas filas separadas com avisos idênticos. T:380-382 do roteiro correspondente [nao verificado].

O saldo proposto é zero linhas adicionais no arquivo de teste. A contagem dessas substituições contra a base integral dos testes continua [nao verificado]. [nao verificado]

**Pouso:** a redução fecha os caminhos de D1 a D3 identificados acima por leitura. D4 permanece como portão de prova, juntamente com a confirmação do foco e da legibilidade no navegador. Nenhum outro caminho impeditivo foi demonstrado nesta leitura. [nao verificado] [nao verificado]

A decisão cabe no LACO e na ENTRADA-DE-OBRA, item 5. `CLAUDE.md`:231-235,277-281.

PERGUNTAS DE LEI: 0

_8711 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
