# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 07:52** · publicado em **31/12/2026 07:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 07:52 · sessao 9c1bd399bbab · O280 · leitura · origem=Code

RESUMO: achado | proximo: curar F1/F2 e fechar a permissao nominal de F3 | onde: app/ponto/calculador/cadastro.py:57

## F1 e F2 — Fatia 4

**Basta `sem vinculo no dia`.** O único consumidor de produção encontrado para `CadastroDia.causas` é o comando de diagnóstico `diff_calculador`, que imprime a tupla. Nenhuma decisão depende dessas distinções. (app/ponto/management/commands/diff_calculador.py:77-79)

A bateria distingue geradora vencida no caso 13 e buraco entre vínculos no caso 19. Ambos já exigem vínculo ausente, previsto zero e uma causa de cadastro. Geradora ausente sequer tem expectativa própria. (app/ponto/tests/test_v3_cadastro_por_dia.py:36,41,69-70)

A juíza devolve `None` para geradora ausente, vencida ou inexistência de vínculo válido. Essa resposta basta ao leitor. (app/escala/alimentacao.py:299-306)

**Diff conjunto mínimo — app/ponto/calculador/cadastro.py, linhas originais 57-62:**

```diff
-57                ger = getattr(cel, 'escala_geradora_id', None)
-58                if ger:
-59                    causas.append('geradora fora da vigencia' if any(v.pk == ger for v in vs) else 'geradora ausente')
-60                else:
-61                    buraco = any(v.data_fim and v.data_fim < dia for v in vs) and any(v.data_inicio and v.data_inicio > dia for v in vs)
-62                    causas.append('buraco entre vinculos' if buraco else 'sem vinculo no dia')
+57                causas.append('sem vinculo no dia')
```

- F1, segunda opção — acrescentar motivo à resposta da juíza existente. Perde porque ampliaria seu contrato sem necessidade demonstrada. (app/escala/alimentacao.py:248-249,299-306)
- F2, segunda opção — centralizar o diagnóstico de buraco na autoridade de vigência. Perde porque cobertura e geometria do buraco são perguntas distintas. (app/escala/alimentacao.py:230-232)
- `TOMADORES`, `COPIAS` e `PENDENTES` continuam vazios. (app/escala/tests/test_contract_juiz_escala.py:70-84; app/core/censo_pergunta2.py:37; app/core/juizes.py:1391)

## F3 — Fatia 3

A porta existente não oferece a leitura necessária. `_vigente` consulta uma linha vigente e `dias_sem_decisao_vigente` devolve datas de decisões envelhecidas, sem distinguir sua origem. (app/ponto/portas/he.py:132-157)

Usar somente `vigentes()` perderia o bloqueio financeiro da recusa envelhecida do sistema, inclusive na projeção. (app/ponto/models.py:1320-1324; app/ponto/motor_calculo_v2.py:1669-1675; app/ponto/calculador/pausa_janela.py:70-72)

**A exceção material da L-097 é a mesma.** O carregador V3 já tem o predicado correto. A cura mínima é admitir nominalmente os dois carregadores, exigindo exatamente uma ocorrência do predicado original em cada um. Isso acrescenta uma permissão estrutural que o selo atual limita expressamente a um sítio. (app/ponto/calculador/dia_e_pares.py:88; app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:511,549-557)

**Diff proposto, condicionado ao aval dessa segunda entrada — app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:**

```diff
-509 ... o carregador lê a recusa envelhecida do sistema.
+509 ... os carregadores leem a recusa envelhecida do sistema.
-511 A lista tem uma entrada pelo efeito financeiro da L-097. Fora dela, do modelo e da porta,
+511 A lista tem duas entradas pelo mesmo efeito financeiro da L-097. Fora delas, do modelo e da porta,
-518        _permitido = ast.dump(ast.parse(
-519            '_DHE.objects.filter(origem=_DHE.ORIGEM_SISTEMA, estado=_DHE.NAO)', mode='eval').body)
+518        _permitidos = {
+519            ('ponto/motor_calculo_v2.py', 'MotorBase', '_carregar_decisoes_he'):
+520                '_DHE.objects.filter(origem=_DHE.ORIGEM_SISTEMA, estado=_DHE.NAO)',
+521            ('ponto/calculador/dia_e_pares.py', None, 'carga_dia_e_pares'):
+522                'DecisaoHE.objects.filter(origem=DecisaoHE.ORIGEM_SISTEMA, estado=DecisaoHE.NAO)',
+523        }
-549                if (_rel == 'ponto/motor_calculo_v2.py' and isinstance(_dono, ast.FunctionDef)
-550                        and _dono.name == '_carregar_decisoes_he' and isinstance(_classe, ast.ClassDef)
-551                        and _classe.name == 'MotorBase' and isinstance(_chamada, ast.Call)
-552                        and ast.dump(_chamada) == _permitido):
-553                    _excecoes.append(_no.lineno)
+                    _sitio = (_rel, getattr(_classe, 'name', None), getattr(_dono, 'name', None))
+                    if (_sitio in _permitidos and isinstance(_dono, ast.FunctionDef)
+                            and isinstance(_classe, (ast.ClassDef, ast.Module)) and isinstance(_chamada, ast.Call)
+                            and ast.dump(_chamada) == ast.dump(ast.parse(_permitidos[_sitio], mode='eval').body)):
+                        _excecoes.append(_sitio)
-557        self.assertEqual(1, len(_excecoes), 'a lista admite um leitor da recusa envelhecida no carregador')
+           self.assertCountEqual(_excecoes, list(_permitidos), 'uma leitura exata por carregador da L-097')
```

Segunda opção — criar uma leitura na porta `he.py`. Perde porque conservaria o predicado duplicado com o V2 congelado e esconderia o segundo sítio do censo, que exclui a porta inteira. (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:526; app/docs/CORTES.md:3902)

## Testes que mudam de afirmação [nao verificado]

- `test_v3_cadastro_por_dia.py:36`, caso 13 — `'geradora fora da vigencia'` → `'sem vinculo no dia'`.
- `test_v3_cadastro_por_dia.py:41`, caso 19 — `'buraco entre vinculos'` → `'sem vinculo no dia'`.
- A asserção que exige exatamente uma causa permanece integral. (app/ponto/tests/test_v3_cadastro_por_dia.py:70)
- F3 — uma ocorrência admitida → uma ocorrência exata em cada carregador nominal, preservando `_crus == []`. (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:556-557)

## Conta do diff proposto

| Fatia | Produto entra/sai | Teste entra/sai | [nao verificado]
|---|---:|---:|
| 4 — F1/F2 | +1 / −6 | +2 / −2 |
| 3 — F3 | +0 / −0 | +14 / −10 |

Contagem pelos trechos acima. Tetos complementares de 25/40 para a fatia 4 e 15/30 para a fatia 3 constam do corte posterior. (app/docs/CORTES.md:4527,4530)

## Outros contratos e defeitos plantados

O selo `test_MORDE_porta_de_dia_e_pares_exclusiva_da_v3` acende se a solução recorrer ao carregador V2, inclusive por referência textual ao módulo. (app/ponto/tests/test_s5b_porta_unica.py:49-54)

| Plantio | Troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| F1 | Restaurar linhas 57-59 originais | `test_o_censo_que_IMPEDE_a_declaracao_e_MEDIDO_a_cada_run` (app/escala/tests/test_contract_juiz_escala.py:223-245) |
| F2 | Restaurar `buraco = any(...) and any(...)` original | `test_o_censo_e_a_lista_congelada_nos_dois_sentidos` (app/escala/tests/test_contract_juiz_escala.py:373-384) |
| F3 | `estado=DecisaoHE.NAO` → `estado=DecisaoHE.AUTORIZADO` | Selo de leitores (app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:549-557) |
| F3 | Retirar `\| DecisaoHE.objects.filter(...)` | Mesmo selo, por ausência do sítio obrigatório. |
| F3 | Retirar `DecisaoHE.objects.vigentes() \|` | `test_carga_lote_um_e_trinta` (app/ponto/tests/test_o280_bateria_da_lei.py:6604-6613) |

## Palavra do Ronald

**1 pergunta de autorização estrutural.** Recomendo autorizar exclusivamente a segunda entrada nominal da exceção financeira existente. O aval autoriza a fatia 3, mas não explicita ampliar aquele selo de um para dois leitores. (app/docs/CORTES.md:3899,3906,3908)

Nenhuma lei de cálculo nova é necessária. F1/F2 podem seguir independentemente. (app/docs/CORTES.md:3903)

Zero arquivos alterados nesta leitura. Suite após cura, plantios e igualdade efetiva dos valores pagos nas quatro competências **[nao verificado]**. [nao verificado]

## 31/12 07:52 · sessao d6a6d99bcdf1 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar o teste | onde: app/colaboradores/tests/test_fase_12x36_tela.py:589

- Dublê de `PushSubscription.objects.filter` acrescentado. Diff de +1 linha, produto intacto e afirmações preservadas (`app/colaboradores/tests/test_fase_12x36_tela.py:589`).
- Mutante descrito: remover o dublê acrescentado, expondo a consulta responsável pelo RED fornecido (`app/colaboradores/views.py:495`).

Resultado da execução: [nao verificado].

## 31/12 07:51 · sessao 5302035c7a0d · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os RED e mutantes | onde: app/ponto/calculador/pontualidade.py:78

**O280, fatia 5 construída na cópia.** A porta nova publica atraso, saída antecipada, tolerância, créditos utilizados, trabalho real, teto e causas de pendência. `app/ponto/calculador/pontualidade.py:78–143`

## Teto

| Arquivo | Linhas que entram |
|---|---:|
| `pontualidade.py` | 143 |
| `pausa_janela.py` | 15 |
| `cadastro.py` | 5 |
| `dia_e_pares.py` | 8 |
| `diff_calculador.py` | 9 |
| **Produto** | **180/180** |
| `test_o280_bateria_da_lei.py` | 175 |
| `test_s5b_porta_unica.py` | 21 |
| `test_v3_cadastro_por_dia.py` | 4 |
| **Teste** | **200/200** | [nao verificado]

Contagem por `git diff --numstat HEAD`, acrescida das 143 linhas do arquivo novo, ainda não rastreado. Os oito arquivos passaram pela leitura sintática AST.

## Decisões

| Decisão | Entrega |
|---|---|
| P-1 | Porta exclusiva chamada pelo DIFF. `app/ponto/management/commands/diff_calculador.py:79–90` |
| P-2 | Tolerância vigente por marcação e dia, com valores vazios ou zero remetidos à `REGUA_LEGAL`. `app/ponto/calculador/pontualidade.py:123–128` |
| P-3 | Marcos encadeados pelo dia julgado, pontas externas e turno partido. `app/ponto/calculador/pontualidade.py:46–71,110` |
| P-4 | Ausência integral, deduplicação, tolerância, união das coberturas, teto e crédito próprio. `app/ponto/calculador/pontualidade.py:80–142` |
| P-5 | Entrada diurna bloqueada retirada do trabalho publicado, com o real preservado para o teto. `app/ponto/calculador/pausa_janela.py:115–126,143–147` |
| P-6 | Classificação encaminhada e certeza consultada pela autoridade existente. `app/ponto/calculador/dia_e_pares.py:100–105` |
| P-7 | Descontos indeterminados acompanhados da causa. `app/ponto/calculador/pontualidade.py:94–120` |
| P-8 | Crédito limitado ao próprio dia. `app/ponto/calculador/pontualidade.py:141` |
| P-9 | Reuso das autoridades existentes de vínculo, ausência, marcos e formação dos pares. `app/ponto/calculador/pontualidade.py:5–14` |
| P-10 | Pendência quando falta atribuição normal/folga por bloco. `app/ponto/calculador/pontualidade.py:114–117` |
| P-11 | B07, B14 e B15 com as correções da conferência. `app/ponto/tests/test_o280_bateria_da_lei.py:6861,6894,6900` |
| P-12 | Selo da exclusividade, inclusive chamadas internas e apelidos de importação. `app/ponto/tests/test_s5b_porta_unica.py:76–95` |

## RED-CERTO

Os B01–B20 encontram a porta ausente na BASE em `app/ponto/tests/test_o280_bateria_da_lei.py:94,6797`. Os resultados abaixo são os gabaritos escritos nos testes. Execução [nao verificado].

| Caso | Resultado esperado (atraso / antecipada) | Teste em `app/ponto/tests/test_o280_bateria_da_lei.py` |
|---|---|---|
| B01 | 0 / 0 | :6839 |
| B02 | 6 / 0 | :6839 |
| B03 | 0 / 0 | :6839 |
| B04 | 6 / 5 | :6839 |
| B05 | 6 / 0 em 31/12 | :6839 |
| B06 | 6 / 0 e 0 / 0 após troca | :6854 |
| B07 | 9 / 0, real 441, teto 39 | :6861 |
| B08 | 1 e 6 minutos indeterminados; 7 minutos dão 0 / 233 | :6865 |
| B09 | 2 / 10 | :6873 |
| B10 | 0 / 0, autorizado ou sem autorização | :6879 |
| B11 | 0 / 15, real 465, trabalho 445 | :6879 |
| B12 | Indeterminado por aberto | :6888 |
| B13 | Indeterminado pela L-084, conforme P-7 | :6888 |
| B14 | 0 / 0, teto zero | :6894 |
| B15 | 0 / 0, trabalho 450, parcela descoberta 30 | :6900 |
| B16 | 30 / 0 | :6900 |
| B17 | 240 / 0 | :6906 |
| B18 | 0 / 0 | :6906 |
| B19 | 0 / 240 | :6912 |
| B20 | 12 / 7 | :6894 |

**RED adicionais**

- Caso 08. Na BASE, trabalho 540 contra os 520 exigidos. `app/ponto/tests/test_o280_bateria_da_lei.py:6664,6762`
- Classificação. Na BASE, falta a consulta da escala certa e permanece a causa de classificação indisponível. `app/ponto/tests/test_o280_bateria_da_lei.py:6623–6628`
- Exclusividade e repasse da classificação. `app/ponto/tests/test_s5b_porta_unica.py:76–95`
- Carga dos créditos com uma e 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6630`
- Transporte da tolerância e elegibilidade da pausa por duração. `app/ponto/tests/test_v3_cadastro_por_dia.py:43,73`
- Idempotência, conservação do total e independência do previsto de outro dia. `app/ponto/tests/test_o280_bateria_da_lei.py:6830–6838`

## Dez defeitos para plantar

Todos os mutantes abaixo estão descritos para execução pelo Code. Captura efetiva [nao verificado].

| Nº | Arquivo e trecho literal | Troca do mutante | Caso que deve cair |
|---:|---|---|---|
| 1 | `app/ponto/calculador/pontualidade.py:123` — `REGUA_LEGAL[k]` | Substituir pelos padrões 10/20. | B02 |
| 2 | `app/ponto/calculador/pontualidade.py:125` — `and sum(magnitudes) <= td` | Remover a condição diária. | B04 |
| 3 | `app/ponto/calculador/pontualidade.py:128` — `_minutos(a, z)` | Usar `max(0, _minutos(a, z)-tm)` na soma das pontas. | B02 |
| 4 | `app/ponto/calculador/pontualidade.py:110` — `cadeia_do_dia(dia, c.marcos, c.pausas)` | Ancorar pelo dia civil da entrada do último par. | B05 |
| 5 | `app/ponto/calculador/pontualidade.py:89` — `cadastros_por_dia.get(dia)` | Ler sempre o primeiro cadastro do recorte. | B06 |
| 6 | `app/ponto/calculador/pausa_janela.py:100` — `_unir(fechados + list(menores))` | Usar diretamente `fechados + list(menores)`, duplicando o trabalho. | B07, teto zero |
| 7 | `app/ponto/calculador/pontualidade.py:100` — `TETO_RETRATACAO_SEG` | Substituir pelo piso de formação `DURACAO_ECO_SEG`. | B08 |
| 8 | `app/ponto/calculador/pontualidade.py:80` — `_unir(...)` | Somar os períodos sem união. Alternativamente, inverter `tem_ponta(a)` na carga. | B09 e carga de créditos |
| 9 | `app/ponto/calculador/pontualidade.py:136` — `previsto-real` | Usar `previsto-trabalho` ou descontar novamente `fora_entrada` do déficit. | B11 |
| 10 | `app/ponto/calculador/pontualidade.py:135` — `previsto -= duracao` | Remover a dedução. | B14 |

## Pendências para certificação

1. **Certeza da escala em lote.** A carga de créditos tem teste de quantidade fixa de consultas. A autoridade `escala_certa_no_dia` ainda consulta vínculo por dia e assinaturas por pessoa e competência. Falta cumprir a mesma propriedade de lote para a classificação. `app/escala/services/escala_certa.py:31–51`

2. **Dia misto.** A atribuição normal/folga individual por bloco continua indisponível. Foi aplicada a pendência conservadora prevista em P-10. `app/ponto/calculador/pontualidade.py:114–117`

3. **Certificação.** Suíte, execução dos RED, mutantes e verificação do dinheiro ficam com o Code e o opus. [nao verificado] [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

**LEI-AKITA:** origem=app/ponto/calculador/pontualidade.py:78, testemunha=dia e pares julgados, pausa, janela e cadastro, RED=test_o280_bateria_da_lei.py:6794, quem-mais-le=diff_calculador.py:88, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 31/12 07:51 · sessao 4183be6950c3 · VINCULAR-UI · leitura · origem=Code

RESUMO: a gaveta da casa já oferece a abertura, a aposentadoria de respostas antigas e o evento de fechamento | proximo: brief do construtor | onde: app/templates/core/_drawer_generico.html:13-53,87-101

**Veredito da leitura:** a peça 3 tem desenho viável dentro dos componentes existentes. A confirmação positiva do posto precisa de um cabeçalho próprio. As demais portas já oferecem confirmação positiva identificável. `app/colaboradores/views.py:463,518,540,303-309,2646-2652,2677,2737-2742`

A dependência POSTO-LEVA-A-ESCALA está presente na cópia. As peças 1 e 2 ainda devem ser consideradas dependências conforme o aval fornecido. O pouso efetivo em produção, o hash Git e a execução das provas estão [nao verificado]. `app/colaboradores/views.py:429-438`, `app/templates/colaboradores/vincular.html:5-15`, `app/colaboradores/views.py:96`

## A. MAPA

### A.1. Da linha ao painel

| Passo | Caminho atual |
|---|---|
| Entrada | `vincular_colaboradores` exige `editar_cadastro`, monta ativos, escala, posto, APP, filtros, contadores e paginação. `app/colaboradores/views.py:91-156` |
| Linha | `vinculo_row.html` chama `abrirPainelVinculo(cid, this)`. `app/templates/colaboradores/partials/vinculo_row.html:2-5` |
| Seleção | Retira a classe `ativo` da linha anterior, marca a escolhida e guarda `_painelAtualCid`. `app/templates/colaboradores/vincular.html:103-110` |
| Leitura | `carregarPainel` pede `/colaboradores/vincular/<cid>/painel/`, injeta HTML, executa scripts e chama `htmx.process`. `app/templates/colaboradores/vincular.html:112-132` |
| Conteúdo | A porta exige `ver_cadastro`, lê posto, escala ativa, histórico, estado do aplicativo, calendários e agenda. `app/colaboradores/views.py:314-394` |
| Releitura | Após troca HTMX da linha selecionada, agenda outro GET do painel para 200 ms depois. `app/templates/colaboradores/vincular.html:134-139` |

O laço atual é particularmente importante. O formulário grava mirando a linha da lista e a troca da linha provoca a releitura do painel. A peça 3 deve retirar essa ligação. `app/templates/colaboradores/partials/painel_vinculo.html:127-130,151-154`, `app/templates/colaboradores/vincular.html:134-139`

### A.2. Portas e respostas atuais

Na tabela abaixo, **toast** significa o objeto `showToast` dentro de `HX-Trigger`. O código da casa também interpreta esse cabeçalho em `htmx:afterRequest`. `app/templates/core/_dialogo.html:78-88`

| Porta | Gravou | Recusou | Perguntou |
|---|---|---|---|
| POST `vincular_posto` | HTTP 200, HTML da linha. Toast `info` quando existe aviso. Quando o aviso é vazio, nenhum `HX-Trigger`. | HTTP 200, HTML da linha relida do banco e toast `erro`, com `Erro: ...`. Exceções técnicas específicas da transferência propagam. | Nenhuma confirmação intermediária encontrada. `app/colaboradores/views.py:396-468`, `app/core/respostas.py:204-207` |
| POST `vincular_escala` | HTTP 200, HTML da linha e toast `sucesso`. | HTTP 200, HTML da linha e toast `erro`. Defeito técnico propaga. | `modo=aceite` grava a escala e cria a confirmação para o colaborador, retornando `sucesso`. A própria pergunta integra a gravação. `app/colaboradores/views.py:499-543`, `app/colaboradores/services/vinculo.py:428-484` |
| Escala sem alteração | HTTP 200, HTML da linha e toast `info`, com “Escala ja estava configurada (sem alteracoes).” | — | — `app/colaboradores/views.py:506-511` |
| POST `vincular_folga` | HTTP 200, corpo vazio, toast `sucesso` ou `aviso` quando há dias preservados. | HTTP 204, corpo vazio, toast `erro` para recusa de negócio. HTTP 400 com texto para ausência de vínculo ou calendário inexistente. | Nenhuma confirmação intermediária encontrada. `app/colaboradores/views.py:245-311`, `app/core/respostas.py:176-181` |
| POST `agenda_enviar_aceite` | HTTP 200, JSON `ok: true`, `chamado_id`, IDs dos dias e período. | HTTP 400, JSON `erro` se não há rascunhos. HTTP 409, JSON `ok: false` e `erro` quando a confirmação não pode ser criada. | `hxConfirm` antes do POST. Cancelar não envia pedido. `app/templates/colaboradores/partials/agenda_modal.html:195-218`, `app/colaboradores/views.py:2680-2742` |
| POST `agenda_bloco_criar` | HTTP 200, JSON `ok: true`, ID do dia, ID do bloco e horários. | HTTP 400 para data, hora ou intervalo inválidos. HTTP 409 se o dia está em situação não editável. JSON `erro`. | Nenhum diálogo intermediário encontrado. `app/colaboradores/views.py:2601-2652` |
| DELETE `agenda_bloco_deletar` | HTTP 200, JSON `ok: true`. | HTTP 400 para bloco de outra pessoa, 409 para agenda não editável, 404 para objeto inexistente. | Nenhum diálogo intermediário encontrado. `app/colaboradores/views.py:2655-2677` |

A escala usa ainda uma confirmação textual destinada à trilha, montada no botão Salvar. A declaração de data e a projeção de fase precedem o POST e devem continuar funcionando. `app/templates/colaboradores/partials/_salvar_vinculo.html:4-8`, `app/templates/colaboradores/partials/_fase_12x36.html:58-99`

### A.3. Sem direito e sessão vencida

| Porta | Sem direito | Sessão vencida |
|---|---|---|
| Posto | HTTP 302, `Location` para dashboard. | Decorador de autenticação encaminha ao login. `app/colaboradores/views.py:396-402`, `app/config/settings/base.py:108` |
| Escala | HTTP 302 para Vincular, com mensagem Django de permissão. | Encaminhamento ao login. `app/colaboradores/views.py:471-484`, `app/config/settings/base.py:108` |
| Folga | HTTP 403, corpo textual `Sem permissão para editar escalas.` | A mesma guarda recusa usuário anônimo com 403, ressalvada recusa anterior de CSRF. `app/colaboradores/views.py:226-244`, `app/colaboradores/mixins.py:348-354`, `app/config/settings/base.py:59` |
| Agenda e dia, gravações | HTTP 403, JSON `erro: Acesso restrito.` | Encaminhamento ao login pelas três portas autenticadas. `app/colaboradores/views.py:2601-2614,2655-2662,2680-2692` |
| GET do painel | HTTP 404 se não tem `ver_cadastro`. | A mesma guarda devolve 404 ao usuário anônimo. `app/colaboradores/views.py:314-319`, `app/colaboradores/mixins.py:348-354` |
| GET agenda completa | HTTP 403, texto de acesso restrito. | Encaminhamento ao login. `app/colaboradores/views.py:2526-2539` |
| GET editor do dia | HTTP 403, texto de acesso restrito. | Encaminhamento ao login. `app/colaboradores/views.py:2746-2763` |

Um redirecionamento seguido pelo navegador pode terminar em HTTP 200 com HTML de login ou de outra tela. O 200 final, portanto, é insuficiente. O código também admite respostas de troca obrigatória de senha e acrescenta `mensagem` às recusas JSON. `app/core/views.py:50-83`, `app/core/middleware.py:7-26,52-74`

Posto e escala também oferecem respostas não HTMX por `resposta_acao`, normalmente HTTP 302 com mensagem Django. A folga não HTMX devolve JSON positivo ou HTTP 400 com JSON/texto negativo. Esses contratos podem continuar intactos. `app/colaboradores/views.py:456-468,535-543,275-311`, `app/core/respostas.py:183-192`

### A.4. O que muda na tela hoje

| Ato | Atualização atual |
|---|---|
| Posto | Substitui a linha com `outerHTML` e provoca releitura do painel. `app/templates/colaboradores/partials/painel_vinculo.html:127-130`, `app/templates/colaboradores/vincular.html:134-139` |
| Escala | Mesmo mecanismo do posto. `app/templates/colaboradores/partials/painel_vinculo.html:151-154` |
| Folga | `hx-swap="none"`. A caixa alterna localmente a projeção escolhida e o resultado aparece em toast. Histórico e agenda compacta permanecem como estavam. `app/templates/colaboradores/partials/painel_vinculo.html:200-230` |
| Enviar agenda | Mostra toast e fecha a agenda completa. `app/templates/colaboradores/partials/agenda_modal.html:201-218` |
| Adicionar/remover bloco | Pede novamente o editor do dia. Ao fechar o editor, pede novamente a semana da agenda. `app/templates/colaboradores/partials/agenda_edit_dia.html:154-160,163-235` |
| Colar intervalo | Executa uma sequência de DELETEs e POSTs e relê o editor. Hoje cada resposta intermediária é descartada pelo chamador. `app/templates/colaboradores/partials/agenda_edit_dia.html:257-287` |

**Acréscimo mínimo:** em `vincular_posto`, atribuir `X-Vinculo-Gravado: 1` exclusivamente à resposta HTMX do ramo positivo, depois do `atomic`. Conservar o corpo da linha e o `HX-Trigger` existente. O teste de mesmo posto exige expressamente ausência de `HX-Trigger`, razão para usar cabeçalho separado. `app/colaboradores/views.py:429-463`, `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:138-147`

## B. CENSO

### B.1. Quem abre especificamente o painel do vínculo

| Leitor | Abertura |
|---|---|
| Vincular Colaboradores | Painel fixo pela função `carregarPainel`. `app/templates/colaboradores/vincular.html:105-132` |
| Retrato da Folha, inclusive na ficha de colaborador aberta pela Gestão | Gaveta genérica pelo botão do motivo de retenção. `app/folha/portas_retencao.py:41,53-55,69`, `app/templates/folha/_retrato_o_que_fazer.html:77-85` |
| Destinos históricos do Retrato | Tipos `escala`, `folga`, `sem_escala` apontam para a mesma porta. `app/folha/retrato_folha.py:1192-1195` |
| Tarefa publicada por dia | Publica a rota `painel_vinculo` quando a ação é `vinculo`. `app/chamados/services/tarefa_do_dia.py:974-978` |
| Desligamento | Publica o endereço em notificação. É um leitor do endereço. A abertura efetiva em produção está [nao verificado]. `app/colaboradores/services/desligamento.py:294` |

Existe prova que enumera os seis arquivos produtores da rota, incluindo `urls.py`, e outra que exige a abertura pelo drawer da Folha. Convém conservar esse censo. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:466-498`

### B.2. Quem usa a gaveta genérica

| Chamadores | Contrato de fechamento existente |
|---|---|
| Resolver, inclusive abertura administrativa e troca de caso | Descarta abertura antecipada e limpa o dono local. `app/templates/chamados/partials/_js_resolver.html:311-330`, `app/templates/chamados/partials/_resolver_pessoa.html:41,51,68,121`, `app/templates/chamados/partials/_js_resolver_gaveta.html:330`, `app/templates/chamados/resolver.html:148` |
| Central, Arquivados, Raio-X, lote de validação e HE | Arquivados devolve foco e retira `aria-pressed` da pílula. `app/templates/chamados/painel_gestao.html:15,122,416-424,622`, `app/templates/chamados/partials/_busca_arquivados.html:75`, `app/templates/chamados/partials/_raiox_lente.html:5` |
| Meu atendimento, Arquivados | Fechamento da casa. Efeito adicional específico [nao verificado]. `app/templates/chamados/meu_atendimento.html:45` |
| Plano de Escalas, Quem usa | Devolve foco ao acionador, conferindo o número da abertura. `app/templates/escala/tipos_lista.html:102-125` |
| Supervisores, Gestão de Campo | Limpa histórico pendente, devolve foco e descarta supervisor aberto. `app/templates/core/partials/_supervisores_script.html:575,691,713-719` |
| Histórico e dia a dia de campo | Abertura e navegação na gaveta existente. Efeito adicional específico no fechamento [nao verificado]. `app/templates/core/painel_campo.html:27`, `app/templates/core/partials/_painel_campo_abrir.html:1`, `app/templates/core/partials/_painel_campo_dia.html:6`, `app/templates/core/partials/_painel_campo_historico.html:3` |
| Contas e Setores | Limpa conteúdo, restaura largura, endereço e foco. `app/templates/core/config/contas_setores.html:220,245-257` |
| Gaveta do posto | Cancela espera e refaz tabela quando houve mudança. `app/templates/colaboradores/partials/_gaveta_posto_script.html:31,277-280` |
| Ficha de colaborador, lista, postos e benefícios | Usa a abertura da casa, inclusive retorno ao calendário. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/core/_drawer_generico.html:109-136` |
| Folha, Gestão, Retrato, Raio-X e Rescisão | A Gestão devolve foco ao link da Resolver; os demais usam o fechamento da casa. `app/templates/folha/gestao.html:50-63`, `app/templates/folha/_gestao_lista.html:36`, `app/templates/folha/_gestao_colunas.html:18`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_barra.html:75`, `app/templates/folha/_retrato_raiox.html:70`, `app/templates/folha/index.html:16,37` |
| Holerites, férias, ausências, troca de plantão, uniformes e diagnóstico | Fechamento da casa. Efeitos particulares adicionais [nao verificado]. `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/lista_dp.html:12`, `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/ferias/lista.html:81`, `app/templates/ponto/ausencias.html:205`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/templates/colaboradores/uniformes/lista.html:20,44`, `app/colaboradores/views_uniformes.py:84`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10` |

Há também consumidor transversal do fechamento que recolhe popovers de ação pertencentes à gaveta. `app/static/js/popover-acao.js:174-176`

O contrato comum é aposentar a abertura, esconder o backdrop, recolher a gaveta e emitir `drawer:fechou`. A promessa da abertura aposentada fica pendente de propósito. Qualquer proteção local precisa conservar esse contrato. `app/templates/core/_drawer_generico.html:13-17,41-52,87-92`

### B.3. Agenda e editor do dia

| Leitor | Contrato |
|---|---|
| Vincular | Botão “Ver agenda completa”, com `abrirModalAgenda` definido na tela Vincular. `app/templates/colaboradores/partials/painel_vinculo.html:263-267`, `app/templates/colaboradores/vincular.html:142-170` |
| Agenda completa | Navega por semana, abre editor por dia e oferece envio dos rascunhos. `app/templates/colaboradores/partials/agenda_modal.html:60-68,138-143,165-177,247-277` |
| Folha e Retrato | Abrem diretamente o editor dentro da gaveta genérica e ativam seu script irmão pelo callback. `app/folha/portas_retencao.py:55`, `app/templates/folha/_retrato_o_que_fazer.html:78-85` |
| Tarefa por dia | Publica o destino `agenda_edit_dia`, com `abrir='editor'`. `app/chamados/services/tarefa_do_dia.py:976-978` |

O botão de agenda completa também está no painel compartilhado com a Folha. A definição de `abrirModalAgenda` encontrada pertence a Vincular. O funcionamento desse botão no hospedeiro da Folha está [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:264`, `app/templates/colaboradores/vincular.html:142`

## C. DESENHO PARA O CONSTRUTOR

As contagens abaixo são orçamento de implementação, incluindo linhas substituídas como adições. O diff efetivo e o cabimento definitivo estão [nao verificado].

### (3.1) Abrir pela gaveta e parar a lista

**Estimativa: +32 / −53 linhas.**

Em `app/templates/colaboradores/vincular.html`:

1. Retirar CSS do painel lateral, seus dois hospedeiros e o HTML de seleção vazia. Deixar a tabela ocupar a área disponível. Linhas de origem 5-11,48-73.
2. Conservar `abrirPainelVinculo` como entrada da linha. Substituir o carregador fixo e o ouvinte de `afterSwap` por `abrirDrawer(nome, urlPainel, 1100, callback)`. Linhas de origem 103-139.
3. Usar o callback para ativar scripts inline do painel. A casa já chama `htmx.process(corpo)`. `app/templates/core/_drawer_generico.html:32-44`
4. Guardar a pessoa, o acionador e `numeroAberturaDrawer`. A casa já aposenta GETs de aberturas anteriores. `app/templates/core/_drawer_generico.html:14-17,27-52`
5. Enquanto a gaveta estiver aberta, tornar a região da lista e do filtro `inert`, preservando a linha marcada. Restaurar o foco no acionador quando fechar sem navegação. A região está delimitada em `app/templates/colaboradores/vincular.html:18-74`.

**Cancelamento da busca.** Registrar o XHR originado de `#vinculo-form` em `htmx:beforeRequest`. Ao abrir, marcar esse pedido como aposentado e chamar `xhr.abort()`. Bloquear também pedidos do filtro disparados pelo debounce enquanto a gaveta estiver aberta, registrando que existe busca a refazer. `app/templates/colaboradores/vincular.html:28-34`, `app/templates/core/_filtro_campos.html:141-144`

A proteção principal deve ocorrer em `htmx:beforeOnLoad`, cancelando integralmente o processamento de resposta aposentada. Esse evento precede o processamento de cabeçalhos e swaps pelo HTMX. Proteger apenas `tbody` deixa a barra OOB e o endereço expostos. `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/colaboradores/partials/vinculos_tabela.html:24`, `app/templates/colaboradores/partials/_vinculo_barra.html:1`, `app/colaboradores/views.py:151-155`

Quando fechar sem gravação, disparar `htmx.trigger('#fu-q', 'search')` uma vez se houve cancelamento ou edição pendente do filtro. A mesma entrada já existe no submit atual. `app/templates/colaboradores/vincular.html:84-87`

A abertura por teclado depende da linha da peça 1. Nesta cópia, o acionador ainda é `onclick` no `<tr>`. Não refazer a peça 1 dentro da peça 3. `app/templates/colaboradores/partials/vinculo_row.html:2-5`

### (3.2) Trava de gravação e 60 segundos

**Estimativa: +27 / −0 linhas.**

Manter um único pedido de gravação em curso por gaveta. A trava começa antes de enviar a mutação e inclui os três formulários, as operações da agenda e a sequência completa de colar intervalo. `app/templates/colaboradores/partials/painel_vinculo.html:127-230`, `app/templates/colaboradores/partials/agenda_modal.html:201-218`, `app/templates/colaboradores/partials/agenda_edit_dia.html:163-215,268-287`

| Fechamento | Proteção local |
|---|---|
| X da gaveta | Interceptação de `fecharDrawer` instalada localmente quando abrir Vincular. `app/templates/core/_drawer_generico.html:7,87` |
| Clique fora | A mesma função interceptada. `app/templates/core/_drawer_generico.html:3,87` |
| Esc | A mesma função, chamada pelo ouvinte comum. Modal superior exige precedência própria, descrita em 3.5. `app/templates/core/_drawer_generico.html:94-101` |

Guardar a função original e restaurá-la quando terminar o ciclo daquela gaveta. Instalar a proteção depois de a casa ter definido a função, pois o partial é incluído após o bloco da página. `app/templates/base.html:330,406`

Durante a gravação, inibir novos envios no evento anterior ao POST, bloquear os controles pertinentes e escrever “Gravando…” em região visível com `role="status"`. O bloqueio de interação complementa a proteção contra envio repetido por teclado ou script. `app/docs/LEIS-UI.md:56-66`

O relógio de 60 segundos pertence ao ato corrente:

- Resposta válida recebida dentro do prazo: cancelar o temporizador.
- Sem resposta após 60 segundos: escrever “Não foi possível saber se gravou. Feche para recarregar a página.” Aposentar o pedido, liberar o fechamento e marcar recarga obrigatória.
- Impedir novas mutações nessa gaveta até recarregar. O usuário pode fechar imediatamente.
- Se o servidor responder depois, o identificador aposentado impede alteração de mensagem, DOM ou dívida de recarga.

Esse é o desenho proposto para eliminar a espera ilimitada registrada em x_4, usando os pontos de entrada atuais. `app/templates/colaboradores/vincular.html:105-139`, `app/static/js/htmx-1.9.10.min.js:1`, `app/templates/core/_drawer_generico.html:87-92`

A interrupção de transporte não fornece prova de rollback. O resultado efetivo de pedido abandonado está [nao verificado].

### (3.3) Resposta escrita e painel relido

**Estimativa: +61 / −4 linhas.**

Criar uma região de resultado dentro de `#drawer-geral-corpo`, exterior ao fragmento substituível do painel. Escrever com `textContent`, mantendo o conteúdo durante as releituras. A casa hoje oferece toasts transitórios de dez segundos. `app/templates/core/_drawer_generico.html:9,23-24`, `app/templates/core/_dialogo.html:26-43`

Para os três formulários, configurar localmente o alvo HTMX dentro da gaveta e `hx-swap="none"`. Consumir a resposta em `htmx:beforeOnLoad` e impedir seu processamento automático, inclusive eventuais `HX-Redirect` e swaps. Usar o contrato original da porta para interpretar o resultado. `app/templates/

[truncado em 20000 de 48086 caracteres]

## 31/12 07:50 · sessao 7b30c333a679 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: brief do construtor | onde: app/templates/chamados/painel_gestao.html:146

A peça 2 cabe por reaproveitamento do filtro existente, mantendo a Central como dona de sua consulta. A cópia já contém a retenção de pessoas da peça 1 e parte do acerto do botão Situacional. O trabalho restante deve partir desse estado. (`app/templates/chamados/painel_gestao.html:297`, `app/templates/colaboradores/partials/botao_painel_situacional.html:3`)

As referências aos três anexos abaixo seguem as linhas do texto fornecido. Sua existência como arquivos na cópia está [nao verificado]. As medidas propostas e as estimativas de linhas ainda precisam ser confirmadas pelo construtor.

## A. MAPA

### Da segunda linha até o servidor

| Campo | ID | Nome enviado | Disparo atual |
|---|---|---|---|
| Busca | `busca` | `q` | `input changed delay:400ms, search` — `app/templates/chamados/painel_gestao.html:148` |
| Urgência | `f-urgencia` | `urgencia` | `change` — `app/templates/chamados/painel_gestao.html:177` |
| Empresa | `f-empresa` | `empresa_id` | `change` — `app/templates/chamados/painel_gestao.html:190` |
| Praça | `f-praca` | `praca_id` | `change` — `app/templates/chamados/painel_gestao.html:200` |

Todos disparam GET para `chamados:painel_gestao`, trocando apenas o interior de `#lista-chamados`. Os quatro usam o mesmo `hx-include`, que entrega estes oito campos:

```text
q, status, urgencia, colab_id, empresa_id, praca_id, verbo, modo
```

(`app/templates/chamados/painel_gestao.html:149`, :181, :194, :204)

Os campos invisíveis continuam expressando a pessoa selecionada, a pílula ativa, o estado de encerramento e a modalidade. `filtrosDaTela()` lê o `hx-include` da Busca para montar os pedidos programáticos, acrescentando a página. (`app/templates/chamados/painel_gestao.html:155`, :168, :459`)

### Do servidor até a lista e as pílulas

1. `painel_gestao()` confere o direito, lê o GET e chama `montar_contexto_painel()`. Pedido HTMX recebe o partial Resumo ou Detalhada. (`app/chamados/views.py:846`)
2. `montar_qs_filtrado()` aplica urgência, busca por nome/assunto/título, colaborador, empresa e praça cumulativamente. (`app/chamados/services/painel.py:113`)
3. `montar_contexto_painel()` calcula a partição por verbo e as pessoas com mensagens não lidas antes de aplicar o corte da lista pela pílula. (`app/chamados/services/painel.py:198`, :232, :338`)
4. O servidor publica filtros, página, modalidade, números e instante da leitura em `#filtros-efetivos`, dentro do alvo da troca. Tanto Resumo quanto Detalhada fazem isso. (`app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2`)
5. `aplicarFiltros()` atualiza as pílulas após a troca. `atualizarPlacar()` consulta o recorte efetivo publicado pelo servidor. O polling leva somente `q`, `urgencia`, `empresa_id`, `praca_id` e `colab_id`. (`app/templates/chamados/painel_gestao.html:348`, :403, :423`)
6. A memória da peça 1 acrescenta `abertos` separadamente em Mensagens no Resumo. O servidor valida esses IDs e limita a 100. (`app/templates/chamados/painel_gestao.html:297`, :395, `app/chamados/views.py:863`)

### Endereço e Voltar

- Digitar ou selecionar um campo pede a lista sem `hx-push-url` ou `hx-replace-url`. O endereço da página pode continuar com o recorte anterior. (`app/templates/chamados/painel_gestao.html:148`, :177, :190, :200)
- Alternar Resumo/Detalhada monta um endereço com os campos atuais, acrescenta `so_filtro=1` e navega. (`app/templates/chamados/painel_gestao.html:441`)
- Resolver grava os filtros atuais no endereço da Central com `history.replaceState()` antes de navegar. (`app/templates/chamados/painel_gestao.html:679`)
- A volta de contexto usa `data-volta-filtros-pagina`, guarda a posição da lista e restaura filtros e posição pelo mecanismo da casa. (`app/templates/core/_posicao_volta.html:55`, :90, :124)
- O Voltar ordinário do navegador percorre as navegações existentes. A Central não cria uma entrada de histórico por tecla ou seleção. A restauração precisa ser provada no navegador, inclusive contra o filtro fantasma descrito em `app/chamados/tests/test_contract_filtros_painel.py:3`. (`app/templates/chamados/painel_gestao.html:148`, :441, :687)

## B. CENSO

### Escritores e consumidores da peça dos campos

O include intermediário `_filtro_universal.html` recebe `fu` e o repassa aos campos, estados e filtros ativos. A Central deve incluir diretamente os campos. (`app/templates/core/_filtro_universal.html:21`, `x_1_aval.txt:15`)

| Tela consumidora | Include | Quem escreve `fu` e principais variáveis |
|---|---|---|
| Vincular | `app/templates/colaboradores/vincular.html:32` | `app/colaboradores/views.py:147` — `url`, `form=vinculo-form`, `campos`, `empresas`, `mostrar_empresa`, ocultação de faixa/local/escala, rótulo e placeholder da busca |
| Plano de Escalas | `app/templates/escala/tipos_lista.html:54` | `app/escala/views.py:499` — `form=tipos-filtro`, `alvo`, `campos`, praças, postos, ocultação de faixa/escala, chips e busca |
| Drawer do holerite | `app/templates/holerite/_drawer_celula.html:49` | `app/holerite/views.py:460` — `form=form-celula`, campos, faixa, praça, posto, escala, período, PDF, estados, `extra` |
| Contas e Setores | `app/templates/core/config/contas_setores.html:61` | `app/core/views_contas_setores.py:446` — `form`, `alvo`, `campos`, praça, busca e flags de ocultação |
| Uniformes e Histórico | `app/templates/colaboradores/uniformes/lista.html:10` | `app/colaboradores/views_uniformes.py:86` — `form`, `alvo`, `extra`, campos, postos, peças, chips e ocultações |
| Retrato da Folha | `app/templates/folha/retrato_folha.html:50` | `app/folha/views_retrato.py:266`, :346 — período, faixa, praça, posto, escala, campos, chips, `form=retrato-form` |
| Gestão da Folha | `app/templates/folha/gestao.html:28` | `app/folha/views_gestao.py:304` — mesmo produtor do Retrato, `form=gestao-form`, PDF ou situação no modo Colunas |
| Gestão da Folha, resposta parcial | `app/templates/folha/_gestao_parcial.html:4` | Mesmo contexto da Gestão, com reconstrução OOB dos campos — `app/folha/views_gestao.py:304` |

### Escritores da Central

- O template escreve os quatro campos visíveis e os quatro invisíveis. (`app/templates/chamados/painel_gestao.html:148`, :155, :168, :177`)
- O servidor escreve seus valores iniciais e as opções dos seletores. (`app/chamados/services/painel.py:451`, :536)
- JavaScript escreve `f-verbo`, `f-status` e `f-colab` ao trocar pílula, sair dos encerrados, filtrar e limpar a pessoa. (`app/templates/chamados/painel_gestao.html:173`, :469, :709`)
- Os dois partials escrevem o recorte efetivo e os links de paginação. (`app/templates/chamados/partials/_lista_resumo.html:2`, :12, :17, `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/chamados/partials/_paginacao_chamados.html:6`)

### Leitores

| Leitor | Dependência a preservar |
|---|---|
| HTMX dos quatro campos | Oito IDs do `hx-include`, destino e sincronização — `app/templates/chamados/painel_gestao.html:146`, :152 |
| `filtrosDaTela`, `pedirLista`, mudança de modo | ID `busca`, atributo `hx-include`, `name` e `value` dos oito campos — `app/templates/chamados/painel_gestao.html:441`, :459 |
| Cobrar TODOS | IDs de busca, urgência, empresa, praça e pessoa. Traduz os nomes para `q`, `urgencia`, `empresa`, `praca`, `colab` — `app/templates/chamados/painel_gestao.html:61`, `app/chamados/views_cobrar.py:163` |
| Resolver | IDs atuais e respectivos nomes. Leva empresa, praça e busca ao destino — `app/templates/chamados/painel_gestao.html:679` |
| Raio-X | `f-verbo` e `f-empresa` — `app/templates/chamados/painel_gestao.html:672` |
| Etiqueta e Limpar | `f-colab`, `filtro-colab-badge`, `filtro-colab-nome`, posição e página — `app/templates/chamados/painel_gestao.html:709` |
| Placar, retenção e volta | `filtros-efetivos` e seus atributos — `app/templates/chamados/painel_gestao.html:298`, :354, :423, `app/templates/core/_posicao_volta.html:65` |
| Testes diretamente dependentes dos campos | `app/chamados/tests/test_contract_filtros_painel.py:25`, `app/chamados/tests/test_central_rapida.py:264`, `app/chamados/tests/test_e5b_cobrar_massa.py:124`, `app/chamados/tests/test_smoke_central_abre_resolver.py:19`, `app/core/tests/test_modelo_da_casa.py:87` |

**Links externos.** As duas portas antigas `/chamados/` e `/chamados/painel/` recebem `empresa_id` e `praca_id`. O retorno da Resolver e a paginação dependem desses nomes. Um produtor externo adicional de link literal com ambos os parâmetros está [nao verificado]. (`app/chamados/urls.py:11`, :27, `app/chamados/views.py:859`, `app/templates/chamados/painel_gestao.html:687`)

### Direito e opções

Empresa vem de `empresas_visiveis()`, que seleciona empresas ativas, exclui CNPJ de diagnóstico e ordena pela razão social. Praça vem de `pracas_visiveis()`, com praças ativas ordenadas pelo nome. (`app/colaboradores/queries.py:83`, :95)

A Central entrega essas opções depois da autorização de gestor. `_is_gestor()` aceita staff ou integrante de `dp_rh`, `gestor` ou `admin_ti`. As funções de opções não recebem o usuário como argumento. (`app/chamados/views.py:40`, :51, :846, `app/chamados/services/painel.py:456`)

## C. DESENHO

### (2.1) O filtro da casa — 43 linhas de produto estimadas

> “Campos, nesta ordem na vista e no Tab: Busca, Empresa, Praca, Urgencia.” (`x_1_aval.txt:15`)

Criar em `_filtro_campos.html` uma opção `fu.uma_linha`, desligada por ausência. O ramo que já existe continua emitindo os campos na ordem anterior. O ramo novo invoca os mesmos campos na sequência Busca, Empresa, Praça e Urgência ou Posto. (`app/templates/core/_filtro_campos.html:25`, :73, :82, :135, :156`)

**Reuso sem duplicação.** Extrair os blocos existentes de Busca, Empresa, Praça e Posto para pequenos partials de campo, conservando seu texto e seus espaços no ramo antigo. Em ambos os arranjos, cada campo tem uma única definição. Acrescentar a Urgência como campo opcional. (`app/templates/core/_filtro_campos.html:73`, :82, :135, :156`)

O quadro usa as medidas existentes da peça:

- Fundo branco, borda, canto 12 px, sombra, padding 10 px e gap 8 px. (`app/templates/core/_filtro_campos.html:25`)
- Título de campo em 10 px, margem inferior de 3 px. (`app/templates/core/_filtro_campos.html:74`)
- Campo de 30 px, letra 12 px, padding 4 por 8 px, canto 6 px e borda `#cbd5e1`. (`app/templates/core/_filtro_campos.html:76`, :145, :160`)

Proponho uma grade interna de quatro campos, com largura mínima preferencial de 220 px, e o conjunto opcional de ações na ponta direita. O quadro aceita quebra conforme o espaço disponível. A ordem é produzida pelo HTML, garantindo a ordem de Tab. (`app/templates/core/_filtro_campos.html:26`, `x_1_aval.txt:15`)

Montar `fu` exclusivamente no ramo de página cheia, depois do retorno antecipado da lista. Reusar `ctx['empresas']` e converter `ctx['pracas']` para os pares `(pk, nome)` esperados pela peça. (`app/chamados/views.py:866`, `app/templates/core/_filtro_campos.html:78`, :162`)

### (2.2) Contrato da Central — 16 linhas estimadas

> “Os nomes no endereco seguem os de hoje, q, empresa_id, praca_id e urgencia.” (`x_1_aval.txt:16`)

A peça recebe opções de apresentação para ID, nome da praça, seletor de inclusão e gatilho da busca. Valores propostos para a Central:

| Opção | Valor |
|---|---|
| `id_q` | `busca` |
| `id_empresa` | `f-empresa` |
| `id_praca` | `f-praca` |
| `nome_praca` | `praca_id` |
| `id_urgencia` | `f-urgencia` |
| `hx_include` | Os oito IDs atuais |
| `trigger_q` | `input changed delay:400ms, search` |
| `autocomplete_off` | Verdadeiro |

A origem desse contrato está em `app/templates/chamados/painel_gestao.html:148`, :152, :177, :190, :200. Os valores padrão da peça permanecem os de `app/templates/core/_filtro_campos.html:75`, :141, :159.

Manter `hx-target="#lista-chamados"`, `hx-swap="innerHTML"` e `hx-sync="#lista-chamados:replace"` no wrapper da Central. O `hx-include` completo permanece escrito no próprio campo Busca, pois JavaScript o lê diretamente. Não introduzir um formulário de submissão na Central. (`app/templates/chamados/painel_gestao.html:146`, :459`)

Urgência continua com as cinco opções na ordem atual: Todas urgências, Emergência, Urgente, Normal, Consulta. Tirar os dois emojis. Usar a lupa SVG no título da Busca e `icon-user` na etiqueta da pessoa. (`app/templates/chamados/painel_gestao.html:148`, :160, :184, `app/templates/includes/icons.html:24`, :72`)

### (2.3) Botões no quadro — 8 linhas estimadas

> “Os BOTOES Detalhada ou Resumo, Colunas, Resolver e Raio-X ficam a direita, dentro do quadro.” (`x_1_aval.txt:17`)

Mover o bloco existente para um partial de ações da Central, recebendo o contexto atual. A peça o inclui por opção `fu.acoes_template`, ausente nos demais consumidores. Primeiro etiqueta da pessoa e aba de encerrados, depois os botões existentes. (`app/templates/chamados/painel_gestao.html:158`, :171, :211`)

Preservar o menu Colunas, contador da Detalhada, IDs, `onclick`, condição `pode_abrir_resolver` e fechamento das etiquetas. Alinhar as ações à base dos campos, com o menu Colunas mantendo sua posição relativa. (`app/templates/chamados/painel_gestao.html:211`, :218, :244`)

### (2.4) Espaço e rolagem — 13 linhas estimadas

> “O quadro continua preso no alto como hoje, e a altura da lista desconta o que ele crescer.” (`x_1_aval.txt:18`)

Conservar o `position:sticky` do toolbar. Substituir, no arranjo de computador, o desconto fixo de 190 px por altura calculada a partir do topo da lista e da área disponível no viewport. Observar mudanças de altura dos quadros e do filtro, incluindo abertura e fechamento da gaveta. (`app/templates/chamados/painel_gestao.html:146`, :261`, :520`)

O recálculo deve ocorrer antes da compensação da posição do chamado clicado, preservando a tolerância de 2 px da peça 1. (`app/templates/chamados/painel_gestao.html:520`, `app/chamados/tests/test_smoke_central_limpa.py:49`)

#### Conta horizontal em computador

O shell desconta 26 px de bordas, margens e padding horizontal. A gaveta ocupa 460 px, e sua abertura reserva 472 px na esquerda. (`app/static/css/hasner-ponto.css:277`, :295, `app/templates/chamados/painel_gestao.html:273`, :555`)

A conta abaixo é proposta, sem descontar eventual gutter de rolagem, cuja medida está [nao verificado].

Para ações no Resumo, estimar:

| Ação | Largura estimada |
|---|---:|
| Detalhada | 112 px |
| Resolver | 100 px + 6 px de margem |
| Raio-X | 89 px + 6 px de margem |
| Dois gaps | 12 px |
| **Total** | **325 px** |

Base de cálculo de cada botão: 28 px de padding, 2 px de borda, SVG de 16 px, gap de 6 px e largura do texto. Os textos precisam ser medidos no navegador. (`app/templates/chamados/painel_gestao.html:213`, :247, :253`)

| Viewport | Gaveta | Quadro disponível | Busca | Empresa | Praça | Urgência | Ações |
|---|---|---:|---:|---:|---:|---:|---:|
| 1920 | Fechada | 1894 | 378,75 | 378,75 | 378,75 | 378,75 | 325 |
| 1920 | Aberta | 1422 | 260,75 | 260,75 | 260,75 | 260,75 | 325 |
| 1366 | Fechada | 1340 | 240,25 | 240,25 | 240,25 | 240,25 | 325 |
| 1366 | Aberta | 868 | 276,67 | 276,67 | 276,67 | 846,00¹ | Linha posterior |

¹ Exemplo de quebra da grade de campos. A distribuição efetiva depende do layout construído e está [nao verificado].

Fórmula de uma linha: `(largura − 22 do contorno − 8 do gap das ações − 24 dos gaps entre campos − 325 das ações) / 4`. As medidas vêm de `app/templates/core/_filtro_campos.html:26` e `app/templates/chamados/painel_gestao.html:211`.

Na Detalhada, reservar ainda aproximadamente 95 px para Colunas e espaço variável para o contador. Etiqueta e aba de encerrados também ocupam largura variável. Permitir a quebra prevista no aval quando o conjunto não couber. (`app/templates/chamados/painel_gestao.html:211`, :218, :158, :171, `x_1_aval.txt:18`)

### (2.5) Mensagens diz pessoas — 8 linhas estimadas

> “Mensagens 266 pessoas, e 1 pessoa quando for uma.” (`x_1_aval.txt:19`)

Renderizar a palavra num elemento irmão do `<b id="placar-mensagens">`, escolhendo singular ou plural no render inicial. Manter somente o número dentro do `<b>`. (`app/templates/chamados/painel_gestao.html:47`)

Centralizar a escrita visual do número e da palavra numa pequena função chamada nos dois pontos de escrita existentes:

- Fotografia aceita do placar. (`app/templates/chamados/painel_gestao.html:303`)
- Desconto por leitura bem-sucedida. (`app/templates/chamados/painel_gestao.html:318`)

Preservar integralmente as guardas de idade, recorte, pendência e leitura. Atualizar a medida dos quadros após a mudança de texto. (`app/templates/chamados/painel_gestao.html:305`, :319, :523`)

A prova a 1920 com gaveta aberta precisa medir os três quadros com a legenda nova, incluindo o recolhimento do robô e sua dica atualizada. A largura real da barra com os números de produção está [nao verificado]. (`app/chamados/tests/test_smoke_central_limpa.py:55`, `x_1_aval.txt:19`)

### (2.6) Situacional — 4 linhas estimadas

> “O botao vira uma palavra, Situacional, com o icone situacional da casa.” (`x_1_aval.txt:20`)

A cópia já tem o SVG `situacional`, a classe `hx-atalho-fx`, as cores azuis e `title="Painel Situacional"` no botão compartilhado. Falta trocar o texto visível. (`app/templates/colaboradores/partials/botao_painel_situacional.html:3`)

- Trocar o texto no partial. Afeta Central e Painel Operacional. (`app/templates/chamados/painel_gestao.html:112`, `app/templates/core/painel_operacional.html:139`)
- No Vincular, mudar o `rotulo` para `Situacional` e acrescentar `title="Painel Situacional"` ao item da barra. (`app/colaboradores/views.py:138`, `app/templates/core/_barra_gestao.html:69`)
- No manual, trocar o nome do botão e tirar o emoji. (`app/templates/core/manual.html:108`)

O título da janela permanece exatamente como está, conforme o aval, inclusive o escopo de autorização existente. (`app/templates/colaboradores/partials/botao_painel_situacional.html:2`, :26`)

### (2.7) Comunicados — 2 linhas estimadas

> “COMUNICADOS troca o sino pelo balao icon-message.” (`x_1_aval.txt:21`)

Usar `icon-message` na Central e na chave `comunicados` de `_icone_barra.html`. Reusar a chave compartilhada na Central com tamanho opcional de 12 px, conservando os 20 px dos consumidores atuais. (`app/templates/chamados/painel_gestao.html:110`, `app/templates/core/_icone_barra.html:8`, `app/templates/includes/icons.html:47`)

Essa alteração chega ao Painel Situacional pelo item Comunicados de sua barra. Cobrar TODOS conserva o sino e seu funcionamento. (`app/colaboradores/views.py:2921`, `app/templates/chamados/painel_gestao.html:108`)

**Outras telas autorizadas:** Painel Operacional e Vincular em (2.6), Painel Situacional em (2.7). Os demais consumidores da peça de filtro continuam com a saída anterior. (`x_1_aval.txt:1`, :15, :20, :21`)

## D. O QUE NÃO PODE MUDAR

| Invariante | Ponto próximo da alteração |
|---|---|
| A consulta cumulativa da Central | Novo `fu` apenas apresenta os valores que já chegaram ao contexto. `montar_qs_filtrado()` fica intacto — `app/chamados/services/painel.py:113` |
| Nomes e significados no endereço | Opção de nome `praca_id` na peça e IDs atuais. Nenhuma migração para o aplicador universal — `app/chamados/views.py:854`, `app/core/filtro.py:33` |
| Direito | Mesmo `_is_gestor`, mesma condição do Resolver, mesmo acesso ao modal Situacional — `app/chamados/views.py:51`, :872, `app/colaboradores/mixins.py:368`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` |
| Ordem dos chamados na Detalhada | `_ordenar_lista()` intocado — `app/chamados/services/painel.py:99` |
| Ordem das pessoas e chamados no Resumo | Ordenações de grupos e chamados intactas — `app/chamados/services/painel.py:502`, :528 |
| Unidade e composição das pílulas | Mensagens conta pessoas distintas. As demais mantêm a partição existente — `app/chamados/services/painel.py:232`, :242 |
| Retenção da peça 1 | `abertos` separado d

[truncado em 20000 de 33846 caracteres]

## 31/12 07:50 · sessao 393c877ed7fe · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: passo 1, na vaga de leitura | onde: app/docs/RELATO.md:4523

- **(1.1) Conforme.** 22 + 2 + 4 + 7 = 35 fichas, com lacuna nominal zero. app/docs/RELATO.md:4523.
- Os 51 lugares pertencem às 34 fichas de dinheiro. A HL31 é a 35ª ficha, fora desse subtotal. app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:11.
- **Observação 1:** a cobertura individual dos 51 lugares pelos laudos originais está [nao verificado]. Os anexos do censo não estão disponíveis.
- **(1.2) Conforme.** Destino, dono e prova por lugar respeitam o ADR 0004:61-66 e app/docs/LEIS.md:124.
- **(1.3) Conforme.** A sonda cabe na regra de dado pessoal pelo envelope `--sonda`, com raspagem antes da entrega ao Codex. bin/codex_pergunta.sh:940-951.
- **(1.4) Conforme.** A prioridade por gravidade vale para o mapa. A ordem por camada continua valendo para a P4. app/docs/CORTES.md:1167.

- **(2.1) Conforme.** A referência guardada consta no registro. app/docs/BACKLOG.md:2434.
- **Observação 2:** existência atual da referência e conteúdo do código guardado [nao verificado].
- **(2.2) Conforme.** Os quatro pares bloqueados constam em app/docs/RELATO.md:2785.
- **(2.3) Conforme.** O ponto cego permanece destinado à ESMERIL-V2. app/docs/CORTES.md:1824.
- **(2.4) Conforme.** O passivo nominal já fazia parte do desenho da guarda. Os defeitos exigidos pelo ADR continuam obrigatórios. app/docs/RELATO.md:4211 e app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:69.
- **(2.5) Conforme.** O teto próprio de 60 segundos está expresso no aval. Tempo efetivo [nao verificado].
- **(2.6) Conforme.** As quatro incorporações de 23/12 constam em app/docs/BACKLOG.md:1012,1015,1059,1096.

- **ENTRADA:** a exceção ao item (4) é expressa. CLAUDE.md:273-280.
- **Observação 3:** para responder integralmente à pergunta (2) na abertura de futuros consertos, faltam minutos por competência e a prova de estratificação quando aplicável. O mapa pode seguir. CLAUDE.md:263-271.
- **VEZ:** preserva a vaga do motor e respeita o corte de 29/12. app/docs/CORTES.md:3904.
- **Observação 4:** cumprimento atual das dependências e disponibilidade após 05/01 [nao verificado].
- **TETO:** os novos limites estão expressos, inclusive as duas voltas. CLAUDE.md:277-281.
- **Proibido:** compatível com as zonas protegidas, a moratória de lei e o fechamento da P4. CLAUDE.md:194-197 e app/docs/LEIS.md:140.

**Rito do passo 2:** conforme. Censo, RED, mutantes, verificação independente, certificação e pouso no mesmo ato. CLAUDE.md:175-179 e .claude/skills/raias-e-pouso/SKILL.md:18-19.

**Contradição interna:** nenhuma identificada. O mapa antecipa somente a reconciliação nominal expressamente autorizada. O censo completo continua condicionado à P3. app/docs/CORTES.md:1167 e app/docs/RELATO.md:4523.

## 31/12 07:47 · sessao e1e232cf3c10 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e medir as 40 conversas | onde: app/chamados/services/fio.py:464

Diff entregue na cópia, sem commit. AST dos quatro arquivos e `git diff --check` passaram. Suite, mutantes, consultas efetivas e tempos [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| C-1 | Alimentação condicionada a `com_explicacao`. `app/chamados/services/fio.py:647` |
| C-2 | Uma chamada ao C6 em lote, incluindo disputas fechadas e externas. As instâncias recebem o memo do juiz. `app/chamados/services/fio.py:436`, `:464`, `:466` |
| C-3 | Memo com chave `(estado, None, None)`. Paridade individual preparada para os casos pedidos. `app/chamados/tests/test_conversa_em_lote.py:79` |
| C-4 | Batidas cruas alimentam o explicador. A apuração conserva sua autoridade existente. `app/chamados/services/explicador.py:179`, `app/ponto/turnos.py:3126` |
| C-5 | Eleição existente reaproveitada, com até duas consultas. `app/chamados/services/fio.py:137`, `:165`, `:437` |
| C-6 | Teste do GET inteiro, comparando `response.content` sob relógio congelado. `app/chamados/tests/test_conversa_em_lote.py:149`. Comparação efetiva entre BASE e diff [nao verificado]. |

**Achado C-2:** a contagem do botão Reabrir ainda consulta instâncias próprias pelo juiz `perguntas_corrigiveis`. Essa leitura pertence ao render e permanece fora dos arquivos autorizados neste corte. `app/chamados/templatetags/chamados_tags.py:253`, `app/chamados/juizes.py:1989`.

Casos conservados no avulso, conforme C-3:

- Projeção atual divergente da projeção no instante consultado.
- Conversa com data civil.
- Pergunta materializada cujo colaborador possui batida apurável posterior ao instante.

`app/chamados/services/fio.py:451`, `:459`. A incidência desses casos na amostra fornecida é [nao verificado].

## Teto

| Arquivo | Adições | Exclusões |
|---|---:|---:|
| `fio.py` | 53 | 32 |
| `explicador.py` | 39 | 8 |
| `test_conversa_em_lote.py` | 169 | 0 |
| `test_smoke_central_limpa.py` | 1 | 1 |

**Produto: 92/150. Testes: 170/170.** [nao verificado]

A correção da resposta atrasada está em `app/chamados/tests/test_smoke_central_limpa.py:279`.

## Consultas por juiz

Contagens anteriores das 20 conversas de cada grupo, fornecidas em `x_3_medida_de_antes.txt:9` e `:22`.

| Juiz | Pesadas antes | Comuns antes | Depois |
|---|---:|---:|---|
| `pergunta_viva` | 5.143 | 1.073 | [nao verificado] |
| `classificar_falta` | 476 | 405 | [nao verificado] |
| `turnos_do_colab` | 971 | 683 | [nao verificado] |
| `por_que_nao_fecha` | 2.541 | 1.310 | [nao verificado] |
| `motivo_fora_da_fabrica` | 498 | 153 | [nao verificado] |
| `estado_aplicacao_pergunta` | 818 | 237 | [nao verificado] |
| `classificar_resposta_validacao` | 107 | 26 | [nao verificado] |

Pela estrutura do diff, as batidas datadas do explicador passam a uma consulta conjunta, e a relação de perguntas usada pelo juiz de órfãos recebe uma carga compartilhada. `app/chamados/services/explicador.py:161`, `app/chamados/services/fio.py:643`.

## Mutantes para o RED-CERTO

Todos os testes abaixo estão em `app/chamados/tests/test_conversa_em_lote.py`. A execução dos mutantes cabe ao Code.

| Decisão | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|
| C-1 | Trocar `agora=timezone.now() if com_explicacao else None` por `agora=timezone.now()` | `test_RED_um_lote_inclui_fechada_e_externa_so_no_admin:45` |
| C-2 | Trocar `juizes.perguntas_vivas_em_lote(lote, agora=agora, julgadas=julgadas)` por `julgadas.update({p.pk: juizes.pergunta_viva(p) for p in lote})` | Mesmo teste, linha 45 | [nao verificado]
| C-3 | Retirar `atual != no_instante or` da guarda de elegibilidade | `test_RED_ato_posterior_conserva_o_avulso:109` |
| C-3, memo | Trocar `(juizes._chave_memo_pv(p), None, None)` por `(juizes._chave_memo_pv(p), None, agora)` | `test_RED_paridade_pergunta_a_pergunta_no_relogio_local:79` |
| C-4 | Trocar `Batida.objects.filter(alvo)` por `Batida.objects.filter(alvo, retratada_em__isnull=True)` | `test_RED_eleicao_e_batidas_cruas_em_lote:120` |
| C-5 | Substituir a chamada única de `disputas_do_chamado_em_lote(chamado_ids, ...)` por chamadas individuais de `disputas_do_chamado_em_lote([cid], ...)` | Mesmo teste, linha 120 | [nao verificado]
| C-6 | Trocar `perguntas=perguntas_por_disputa.get(d.pk)` por `perguntas=perguntas_por_disputa.get(d.pk) if d.aberta else []` | `test_RED_modal_inteiro_mesmo_html_do_avulso:149` |

A certificação dos REDs, a igualdade byte a byte contra a BASE e o alcance da meta de 1 s/2 s permanecem [nao verificado].

LEI-AKITA: origem=app/chamados/services/fio.py:436, testemunha=pergunta_viva pela carga da vida, RED=app/chamados/tests/test_conversa_em_lote.py:45, quem-mais-le=gaveta da conversa e Resolver, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0.

## 31/12 07:45 · sessao 90d2d1c72189 · VINCULAR-UI · leitura · origem=Code

RESUMO: a linha tem montador único, seis chaves de ordenação preserváveis e ficha de escala extensível por opção | proximo: brief do construtor | onde: app/templates/colaboradores/partials/vinculo_row.html:2, app/colaboradores/views.py:65, app/core/templatetags/hasner_filters.py:76

# A. MAPA

## Quem monta a linha

A fonte comum é `dados_vinculo`. Ela entrega o colaborador, posto, escala ativa, presença de geolocalização, estado do aplicativo e as duas marcas de vínculo incompleto. O HTML é produzido pelo mesmo partial em todas as respostas examinadas. (app/colaboradores/views.py:65-73,453-497)

| Resposta | Montagem |
|---|---|
| Página inteira | `vincular_colaboradores` → `vincular.html` → `vinculos_tabela.html` → `vinculo_row.html`. (app/colaboradores/views.py:156, app/templates/colaboradores/vincular.html:62, app/templates/colaboradores/partials/vinculos_tabela.html:3) |
| Busca HTMX | `vinculos_tabela.html`, com atualização da barra e endereço canônico. (app/colaboradores/views.py:151-155, app/templates/colaboradores/partials/vinculos_tabela.html:24) |
| Posto gravado | `dados_vinculo` e `resposta_render`, com eventual aviso. (app/colaboradores/views.py:458-463) |
| Posto recusado | Relê o colaborador gravado, monta a linha e devolve o toast de erro. (app/colaboradores/views.py:439-455) |
| Escala gravada | `_render_row`, inclusive no aceite e no caso idempotente. (app/colaboradores/views.py:492-519,538-541) |
| Escala recusada | Mesmo `_render_row`, com toast da recusa. (app/colaboradores/views.py:527-534) |
| Folga gravada | Resposta com mensagem, sem substituição da linha. (app/colaboradores/views.py:288-311) |

**Regra das marcas atuais:**

- Sem posto significa posto inexistente ou nome contendo `definir`, em minúsculas.
- Sem escala significa ausência de escala ativa.
- App OK exige usuário, onboarding e push ativo. Parcial exige usuário ou onboarding, nos demais casos é Pendente. [nao verificado]

Fonte única dessas três definições em app/colaboradores/views.py:65-73.

## Consultas

A lista carrega posto, empresa, praça e escalas antecipadamente. Há prefetch dos blocos de ciclo dos tipos de escala e duas consultas coletivas para geolocalização e push. Os recortes e contadores operam sobre `todos`. (app/colaboradores/views.py:110-134)

Há uma prova específica do custo constante, incluindo tipos personalizados distintos, com no máximo uma consulta à tabela de blocos. (app/colaboradores/tests/test_vincular_ui_filtros.py:134-146)

A forma curta pode ser feita **sem consulta adicional por linha**. Já estão disponíveis:

- `nome_canonico_partes()`, que usa os blocos antecipadamente carregados.
- `_estado_intervalo()` e `_horarios_pausas()`, que consultam atributos do tipo.
- `desenho_do_turno()`, que delega ao leitor do desenho.
- `data_inicio`, presente no objeto da escala.

(app/escala/models.py:552-596, app/core/templatetags/hasner_filters.py:82-95,187-235, app/escala/servico_jornada.py:167-205, app/templates/colaboradores/partials/vinculo_row.html:29)

Nas respostas individuais, escala e tipo são carregados sem prefetch de blocos. Hoje, um personalizado com horário pode consultar blocos em `nome_canonico()` e novamente em `nome_canonico_partes()`. A forma curta deve aproveitar essas mesmas leituras. (app/colaboradores/views.py:448-450,459-461,493-495, app/escala/models.py:507,572)

Quantidade efetiva de consultas em execução e em produção [nao verificado].

# B. CENSO

## Escritores de `data-value`

Todas as seis chaves são escritas por `vinculo_row.html`.

| Coluna | Valor que deve permanecer |
|---|---|
| `matricula` | `d.colaborador.matricula_hasner`. Linha 6. |
| `colab` | `d.colaborador.nome`. Linha 9. |
| `posto` | `d.posto_atual.nome`, com `default:'zzz'`. Linha 16. |
| `escala` | `d.escala_atual.tipo_escala.nome_canonico`, com `default:'zzz'`. Linha 24. |
| `status` | `1` quando incompleto, `0` quando completo. Linha 32. |
| `app` | `d.app_status`. Linha 39. |

Arquivo das seis linhas: app/templates/colaboradores/partials/vinculo_row.html.

Atenção ao posto denominado A DEFINIR. A célula mostra a pílula `A definir`, mas sua chave de ordenação continua sendo o nome do posto cadastrado. (app/templates/colaboradores/partials/vinculo_row.html:16-22)

## Leitores de `data-value`

- **Ordenação:** `getVal()` prefere `data-value` e converte texto para minúsculas. O clique ordena as linhas existentes no `tbody`. Matrícula, colaborador, posto e escala são ordenáveis como texto. Ok e App têm `data-fixed`. (app/static/js/hasner-table.js:193-218, app/templates/colaboradores/vincular.html:54-59)
- **Ajuste de largura:** `fitContent()` também prefere `data-value`. É chamado no duplo clique do redimensionador, que existe nas quatro colunas ordenáveis. (app/static/js/hasner-table.js:24-42,131-147)
- **Busca:** a desta tela é server-side. Lê nome, as duas matrículas, posto, CEP e razão social. O motor genérico só ativa sua busca quando encontra `#hx-search`, cuja ausência nesta tela é testada. (app/colaboradores/views.py:76-88,119, app/static/js/hasner-table.js:232-246, app/colaboradores/tests/test_vincular_ui_filtros.py:195)
- **Exportação:** a página examinada oferece a tabela e o painel, sem controle de exportação. Não foi localizado consumidor de exportação das seis chaves nessa tela. (app/templates/colaboradores/vincular.html:48-74) Consumidor externo à cópia [nao verificado].
- **Teste:** o leitor explícito de `data-value` da linha é `test_linha_htmx_preserva_estado_do_app_ao_vincular`, nas três respostas de posto gravado, posto recusado e escala gravada. (app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84-114)

## Escritores e leitores das classes

| Marca | Escritor | Leitores |
|---|---|---|
| `vinc-pendente` | Partial da linha | Regra local da tarja. (app/templates/colaboradores/partials/vinculo_row.html:3, app/templates/colaboradores/vincular.html:15) |
| `vinc-row` | Partial da linha | CSS, remoção da seleção anterior e sonda da tabela. (app/templates/colaboradores/vincular.html:12-14,106, app/colaboradores/tests/test_vincular_ui_filtros.py:168) |
| `ativo` | `abrirPainelVinculo` | CSS de seleção da linha. (app/templates/colaboradores/vincular.html:14,105-109) |
| `row-<pk>` | Partial da linha | Alvo HTMX de posto e escala, recarga do painel, âncora de retorno e testes. (app/templates/colaboradores/partials/vinculo_row.html:2, app/templates/colaboradores/partials/painel_vinculo.html:129,153, app/templates/colaboradores/vincular.html:136, app/colaboradores/tests/test_vincular_ui_filtros.py:67,197, app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:31) |

A marca `ativo` é visual. A condição `ativa=True` da escala pertence à leitura do vínculo no servidor. (app/templates/colaboradores/vincular.html:105-109, app/colaboradores/views.py:110,448,459,493)

## Censo de `rotulo_escala`

A forma curta deve ser pedida exclusivamente pelo partial da linha. Estas são todas as chamadas encontradas nos templates da cópia.

| Arquivo | Linha | Argumentos atuais |
|---|---:|---|
| app/templates/colaboradores/partials/vinculo_row.html | 28 | `d.escala_atual.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_vinculo.html | 44 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_colaborador.html | 73 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/colaboradores/partials/painel_posto.html | 58 | `c.escala_hoje size='sm'` |
| app/templates/colaboradores/partials/agenda_modal.html | 25, 154 | `escala_ativa.tipo_escala size='sm'` |
| app/templates/core/gestao_campo.html | 24 | `pessoa.escala_hoje "sm"` |
| app/templates/escala/_tipos_resultado.html | 12 | `t linha=True as rotulo` |
| app/templates/escala/_tipos_resultado.html | 43 | `f size="sm" linha=True as rotulo` |
| app/templates/escala/_wizard_preview.html | 4 | `tipo` |
| app/templates/escala/wizard_tipo_escala.html | 56, 61 | `pai` e `tipo` |
| app/templates/escala/minha_escala.html | 24 | `escala.tipo_escala` |
| app/templates/ponto/_fech_linha.html | 42 | `r.escala.tipo_escala size='sm'` |
| app/templates/folha/_gestao_colunas.html | 38 | `r.escala.tipo_escala size='sm'` |

O preview também usa a função irmã `rotulo_escala_texto`, que conserva seu contrato. (app/templates/escala/_wizard_preview.html:16, app/core/templatetags/hasner_filters.py:239-259)

## Testes encontrados que alcançam os sítios da peça [nao verificado]

**Vincular e sua casca**

- Filtros, contadores, identificadores, paginação, custo e navegador. (app/colaboradores/tests/test_vincular_ui_filtros.py:67-220)
- Posto, recusa e estado App. (app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:74-114)
- Clique da linha para trocar posto. (app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:29-45)
- Ausência do calendário de fase na lista. (app/colaboradores/tests/test_fase_12x36_tela.py:320-325)
- Hospedeira do painel e calendário de folgas. (app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:298-369,389-481)
- Data digitada nas duas cascas. (app/colaboradores/tests/test_smoke_data_digitada.py:89-108)
- Barra do Painel Situacional hospedada no Vincular. (app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:354-374, app/escala/tests/test_o122_etapa1_barra_em_tipos.py:131-145)

**Ficha da escala**

- Uma e duas pausas. (app/escala/tests/test_leitores_segundo_intervalo.py:227-243)
- Partes canônicas e texto do dropdown. (app/escala/tests/test_nome_canonico.py:74-108,137-161)
- Personalizadas e horários por dia. (app/escala/tests/test_rotulo_hpd.py:14-36)
- Desenho calculado na lista de tipos. (app/escala/tests/test_o74_pilula_le_desenho.py:59-72)
- Busca pelo conteúdo da ficha, apelido e desenho, inclusive raízes e filhas. (app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:486-615)
- Horário de sábado na Minha Escala, painel do vínculo e agenda. (app/escala/tests/test_horarios_por_dia.py:264-289)

**CSS da casa**

- Medida única das pílulas e família tipográfica. (app/core/tests/test_pilula_uma_medida.py:39-66,106-156)
- Medidas do modelo, paginação e Painel Situacional hospedado no Vincular. (app/core/tests/test_modelo_da_casa.py:64-94,117-166)
- Consumidores que examinam expressamente o CSS compartilhado, e cujas regras devem permanecer verdes: app/core/tests/test_relogio_riscado_tamanho.py:29,115; app/ponto/tests/test_contract_espelho_sem_emoji.py:194; app/ponto/tests/test_smoke_gestao_he_cascata.py:269; app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:195; app/colaboradores/tests/test_feriado_botao_cortado.py:227.

Execução e resultado desses testes [nao verificado]. [nao verificado]

# C. DESENHO PARA O CONSTRUTOR

## (1.1) Colaborador — 9 linhas de produto estimadas

Alterar app/templates/colaboradores/partials/vinculo_row.html:9-15.

- Bolinha azul de 24 × 24 px, letra branca 11 px, peso 700, primeira letra do nome e `aria-hidden="true"`.
- Nome 12 px, peso 600, empresa 10 px, cinza `#94a3b8`, em duas linhas de altura controlada.
- Alfinete SVG de 12 px ao lado do nome, conservando a condição `d.tem_geo` e a cor verde. Retirar o fundo e enchimento da pílula. [nao verificado]
- Preservar `aria-label="Geolocalização"` e acrescentar `title="Geolocalização"` ao ícone.
- Manter o texto completo do nome e da empresa nos respectivos `title`.

O modelo exato da bolinha, peso do nome e medida da empresa está em app/templates/chamados/partials/_lista_resumo.html:63-66. O alfinete atual está em app/templates/colaboradores/partials/vinculo_row.html:12. SVG com título é exigido por app/docs/LEIS-UI.md:121-124.

A empresa mostrada continua sendo a representação atual do objeto, que prefere nome fantasia à razão social. (app/colaboradores/models.py:165-166)

## (1.2) Matrícula, Posto, Ok e App — 13 linhas estimadas

Alterar app/templates/colaboradores/partials/vinculo_row.html:6-8,16-23,32-47.

| Elemento | Desenho proposto |
|---|---|
| Matrícula | 11 px, peso normal, `#64748b`. |
| Posto | 12 px, peso normal, `#0f172a`. Praça embaixo, 10 px e cinza. |
| Posto indefinido | Pílula `A definir`, amarela. |
| Ok completo | Ícone verde existente dentro da pílula pequena verde-clara. | [nao verificado]
| Ok incompleto | Ícone de aviso existente dentro da pílula pequena amarela. |
| App | Pílula pequena com OK, Parcial ou Pendente. |

Espécies e cores existentes em app/templates/colaboradores/partials/vinculo_row.html:6-7,17-22,32-45. A medida da pílula pequena de referência é 10 px, peso 600, enchimento vertical de 1 px e horizontal de 8 px. (app/templates/chamados/partials/_lista_resumo.html:71-75)

**Ok permanece visualmente um ícone.** Dentro da pílula, usar texto acessível `Vínculo completo` ou `Vínculo incompleto`, com `.sr-only`, SVG decorativo e `title` correspondente. Isso preserva a leitura da coluna de 50 px. A classe de texto acessível já existe. (app/static/css/hasner-ponto.css:507, app/templates/colaboradores/vincular.html:58)

App conserva os pares de cores `#dcfce7/#166534`, `#fef3c7/#92400e` e `#fee2e2/#991b1b`, já disponíveis nos tokens da casa. (app/static/css/hasner-ponto.css:11-13, app/templates/colaboradores/partials/vinculo_row.html:41-45)

## (1.3) Ficha curta da escala — 23 linhas estimadas

Alterar app/core/templatetags/hasner_filters.py:76-98 e app/templates/colaboradores/partials/vinculo_row.html:24-30.

Assinatura proposta:

```python
def rotulo_escala(tipo, size='md', linha=False, curta=False, desde=''):
```

A chamada exclusiva da linha será equivalente a:

```django
{% rotulo_escala d.escala_atual.tipo_escala size='sm' curta=True desde=d.escala_atual.data_inicio|date:"d/m/Y" %}
```

### Contrato da forma curta

Reutilizar `partes`, `est`, `pausas` e `desenho`, calculados pela ficha existente. Introduzir o ramo curto antes da montagem do HTML longo, mantendo os ramos padrão e `linha=True` com suas saídas originais. (app/core/templatetags/hasner_filters.py:76-109)

| Caso | Primeira linha | Segunda linha |
|---|---|---|
| 12x36 com pausa | `12x36 pausa 02:00-03:00` | `19:00-07:00` |
| Duas pausas | Tipo e os dois pares, na ordem cadastrada | Horário |
| INT | Tipo e `INT` | Horário |
| Sem horário | Tipo, eventual estado existente | Vazia ou travessão |
| Intermitente | `intermitente` | Vazia quando não há horário |
| Autogerenciada | Tipo e eventual pausa/INT | Horário canônico |
| Sem escala ativa | Pílula `A definir` | — |

Essas são saídas propostas para o aval. As fontes dos valores são app/escala/models.py:462-488,552-596,627-649 e app/core/templatetags/hasner_filters.py:187-235. A condição da pílula sem escala permanece a de app/templates/colaboradores/partials/vinculo_row.html:25-27.

A ficha curta deve colocar no `title` o tipo, apelido integral, dias, horário, pausas/INT, desenho e `desde DD/MM/AAAA`. Incluir também os pares completos quando houver reticências. O painel conserva a ficha longa e a data visível. (app/core/templatetags/hasner_filters.py:100-109,121-184, app/templates/colaboradores/partials/painel_vinculo.html:44-45)

Casos que merecem tratamento explícito:

- `_horarios_pausas()` reúne todos os pares com ` e `. Aproveitá-lo integralmente, com hífen simples na apresentação curta do caso de origem. (app/core/templatetags/hasner_filters.py:187-191)
- Uma personalizada pode trazer horários por dia dentro de `p['dias']`, com `p['horario']` vazio. Conservar esses horários completos na dica. (app/escala/models.py:562-566,572-592)
- Escala intermitente sem horário continua sendo escala vinculada. A representação canônica prevê o tipo intermitente e horário flexível. (app/escala/models.py:90-99,462-465,561-568)
- `AUTO-GERENCIADA` vem das partes canônicas e passa à dica na forma curta. (app/escala/models.py:569-570)
- Quando a leitura das partes lança exceção, o ramo atual usa `template_nome` ou `descricao` escapado. A opção curta deve apresentar esse texto em bloco truncável, com texto integral e data na dica. A saída padrão desse caso continua exatamente a do ramo existente. (app/core/templatetags/hasner_filters.py:81-87)
- Escapar texto e atributos por `format_html`, seguindo o tratamento da ficha atual. (app/core/templatetags/hasner_filters.py:78,113-126)

### Assinatura guardada literalmente

Alterar somente a impressão textual da assinatura em **app/core/juizes.py:1032**. Preservar `_TT3`, classe C, descrição do pendente e demais registros. O aval permite acompanhar a assinatura.

### Prova byte a byte

Antes da alteração, capturar a saída da ficha real com os quatro contratos usados no censo:

1. `size='md'`, padrão.
2. `size='sm'`, inclusive argumento posicional.
3. `linha=True`, tamanho padrão.
4. `size='sm', linha=True`.

A prova compara os bytes completos do HTML, inclusive espaços, estilos e atributos, e os três valores do dicionário `html`, `nome` e `desenho` nas chamadas do catálogo. Usar casos com uma e duas pausas, INT, apelido extenso, personalizada, autogerenciada, flexível e exceção das partes. Os quatro contratos cobrem todos os argumentos da tabela B. (app/core/templatetags/hasner_filters.py:76-109,112-184)

A captura anterior à alteração é indispensável para que a prova compare com a representação existente. A igualdade efetiva ainda está [nao verificado].

## (1.4) Tarja, seleção e teclado — 12 linhas estimadas

### Por que a tarja atual desaparece

A tarja é escrita duas vezes como borda esquerda do `tr`: inline e na classe `vinc-pendente`. A `.hx-table` utiliza `border-collapse: separate`, com espaçamento zero. Nesse modelo, as células recebem as bordas e os fundos desenhados individualmente, e a borda do grupo da linha não produz a tarja desejada. (app/templates/colaboradores/partials/vinculo_row.html:3-5, app/templates/colaboradores/vincular.html:15, app/static/css/hasner-ponto.css:427-449)

**Cura proposta:** aplicar `box-shadow: inset 3px 0 #f59e0b` na primeira célula de `.vinc-pendente`. O sombreado fica acima do fundo da própria célula, inclusive quando selecionada, e preserva a largura da matrícula. Retirar as duas bordas antigas. (Sítios: app/templates/colaboradores/partials/vinculo_row.html:5, app/templates/colaboradores/vincular.html:15)

### Precedência da seleção

O CSS da casa coloca o fundo nas células das linhas pares e das linhas sob o mouse. Seus seletores têm especificidade superior à regra atual `.vinc-row.ativo td`. O CSS local vem depois da folha da casa, mas essa ordem resolve apenas empates de especificidade. (app/static/css/hasner-ponto.css:472-475, app/templates/base.html:17, app/templates/colaboradores/vincular.html:12-15)

Usar seletor local de especificidade suficiente:

```css
#tbody-vinculos .vinc-row.ativo td { background:#eff6ff; }
```

A seleção deve vencer o fundo da linha par e o hover. Testar ambos e a coexistência da tarja. (Sítios: app/static/css/hasner-ponto.css:472-475, app/templates/colaboradores/vincular.html:14)

### Teclado e clique único

Colocar um botão nativo `type="button"` no nome, com fundo transparente, sem borda ou enchimento, fonte herdada e foco visível. Conservar o `onclick` existente no `tr`.

O clique do botão, inclusive quando gerado por Enter ou Espaço, propaga ao mesmo `onclick` da linha. O botão dispensa segundo manipulador de abertura. O clique nas demais células continua passando pela mesma função. (app/templates/colaboradores/partials/vinculo_row.html:4, app/templates/colaboradores/vincular.html:105-116)

Em `abrirPainelVinculo`, dar foco ao botão do nome, com `preventScroll`, antes de chamar `carregarPainel` uma única vez. Usar `type="button"` evita a regra global do botão de submit. (app/static/css/hasner-ponto.css:377-391)

**Cuidado pós-swap:** a linha devolvida pelo servidor nasce sem `ativo`. O manipulador atual recarrega o painel após troca, porém não reaplica a classe à nova linha. Restaurar a marca usando `_painelAtualCid` e o id da linha, sem adicionar outro pedido de painel. (app/templates/colaboradores/partials/vinculo_row.html:2-3, app/templates/colaboradores/vincular.html:134-139)

## (1.5) Colunas, reticências e vão branco — 12 linhas

[truncado em 20000 de 38614 caracteres]

## 31/12 07:41 · sessao f24055602a55 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · leitura · origem=Code

RESUMO: mesma classe | proximo: a, guarda geral e Enter | onde: app/templates/core/partials/_supervisores_script.html:462

**1. Mesma classe? Sim.**

- Leitura 1: “O segundo clique atrasado recolhe os postos da lista nova” — x_3_laco_1.md, anexo fornecido.
- Leitura 2: “A repetição do Enter pode então vincular Q” — x_1_leitura_2.md, B1.
- Leitura 3: “ele grava outro posto, mesmo com `detail=2`” — x_2_leitura_3.md, B1.

A mesma ativação repetida encontra novos postos após o redesenho. `_supervisores_script.html:97,379,460–466`.

**2. QUANTO AFETA.** Aval de 29/12: 216 postos ativos, cinco com dono, 211 sem dono por diferença. Zero colaboradores, zero minutos, nenhuma competência. `app/docs/CORTES.md:3953`. Incidência efetiva dos gestos involuntários em produção [nao verificado].

**3. As duas frases do aval.**

- UI Events define `detail` como contagem de cliques consecutivos. Tempo e tolerância espacial dependem da implementação. A afirmação de que mudar de botão necessariamente reinicia a contagem é forte demais. Comportamento concreto dos dois navegadores nesta tela [nao verificado].
- Volta c: bloqueia o segundo clique com `detail>1`, protegendo o dono. Se houve intenção deliberada de acionar o posto que acabou de chegar àquela posição, perde-se esse clique. `x_5_obra_antes_da_ultima_volta.diff`, anexo.
- Volta d: admite o segundo clique sobre outro posto ou praça. Se involuntário, fere “posto que muda de dono sem alguém mandar”. `_supervisores_script.html:460–466`.
- A guarda geral favorece a integridade da gravação. O clique intencional descartado pode ser repetido. A transferência indevida exige Desfazer, sujeito a recusas. `estrutura.py:341–355`.

**4. Decisão: (a), redução do desenho.**

O teto estourado admite reduzir ou encerrar. A guarda geral elimina o mecanismo de identidade coletiva e protege os três botões. A opção (b) conserva o caminho de gravação indevida. O próprio aval declara que o caso exige solução de produto. `CLAUDE.md:231–234,277–281`; `app/docs/CORTES.md:3968,3971`.

**5. Alterações exatas propostas.**

Produto — `app/templates/core/partials/_supervisores_script.html`
- Linha 8: retirar `, ultimoColetivo: null`.
- Linhas 459–463: substituir por `if (evento.detail > 1) return;` seguido da declaração existente de `quadro`.
- Linhas 762–765: conservar o cancelamento do Enter repetido.
- Saldo projetado sobre as 44 linhas informadas: −4 adições, **40/45**. Contagem Git [nao verificado].

Testes — `app/core/tests/test_smoke_supervisao_campo.py`
- Linha 293: trocar o `detail` de 2 para 1 na ativação distinta de Vincular.
- Linhas 549–551: extrair os três botões já enumerados para `botoes`, disparar `detail=2` em cada um, exigir ausência de novo POST e conservar a comparação do Enter. Quatro linhas substituindo três.
- Linhas 1520–1521: reunir os quatro acionamentos com `detail=1`, inclusive o Sul duplicado. Preservar todas as expectativas das três gravações e da fila.
- Volta a afirmação original: três ativações independentes gravam três postos em ordem. O teste sintético com contagens 1, 2, 3 não demonstra três gestos físicos independentes. `app/docs/CORTES.md:3960`.
- Saldo projetado: +1−1 = **120/120**. Execução e contagem efetiva [nao verificado].

**6. Fila.**

- Repetição involuntária com `detail=1` ou `0`, inclusive outras tecnologias de ativação. `_supervisores_script.html:457–466`.
- Prova específica de Enter segurado após recusa concorrente. `test_smoke_supervisao_campo.py:550–562`.
- Limites civis de férias, sobreposição com afastamento e realce do arrasto sem escolhido. `test_supervisao_campo.py:804–851`; `test_smoke_supervisao_campo.py:565–585`.

O pouso continua condicionado à prova real dos três cliques distintos, do clique repetido após redesenho e aos demais portões do aval. `app/docs/CORTES.md:3960,3971–3973`; `CLAUDE.md:166–171`.

DECIDIDO PELA LEI `CLAUDE.md:277–281`: reduzir pela opção (a) | contestável.

PERGUNTAS DE LEI: 0

## 31/12 07:41 · sessao ec4f25e5e37b · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: fechar os briefs e seguir a ordem autorizada | onde: app/docs/CORTES.md:1069

As três escolhas correspondem à pergunta respondida pelo Ronald nos anexos x_1:1 e x_2:1.

- **1a:** respeita a prioridade do trecho diurno e resolve a ordem entre os dois trechos. O corte literal tem autoridade pela L-117. `app/docs/CORTES.md:1069`, `app/docs/LEIS.md:140`.
- **2a:** recorte de 93/164, dentro de 120/170 e duas voltas, com o dia misto declarado como dúvida. Compatível com `CLAUDE.md:277-281`.
- **3a:** teto de produto passa a 170, conservando 180 de teste e três voltas. Preserva o caso de origem. `app/docs/BACKLOG.md:1136`, anexo x_3:14.
- O rito e as restrições continuam válidos. `app/docs/CORTES.md:3901-3908`, `CLAUDE.md:175-179`.

**Observações**
1. Depois das 05h, a classificação depende da prorrogação aplicável. Preservar a prioridade diurna conforme `app/docs/LEIS.md:85` e `app/docs/CORTES.md:1069`.
2. A opção integral da fatia 7 aparece como B no estudo fornecido e como A na pergunta respondida. Prevalece x_2:1.
3. Registro local dos avais novos, medidas de produção, estado final das fatias 3 e 4 e tamanho efetivo dos diffs [nao verificado].

Nenhuma nova parada de lei identificada. Seguir as condições de abertura do anexo x_3:7.

## 31/12 07:38 · sessao c62abc58354a · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: proteger o segundo clique quando a lista muda sob o mouse | onde: app/templates/core/partials/_supervisores_script.html:460

**B1 — Posto pode mudar de dono sem intenção.** Dois postos consecutivos na mesma praça: o primeiro é vinculado, sua linha desaparece e o segundo ocupa seu lugar. Se o segundo clique atingir esse botão, ele grava outro posto, mesmo com `detail=2`. A proteção também falha se outra praça ocupar o lugar da primeira. `app/templates/core/partials/_supervisores_script.html:45–47,97,378,460–466`.

A ocorrência desse gesto no navegador real está [nao verificado]. O caminho de gravação está aberto e se enquadra no critério de bloqueio de `app/docs/CORTES.md:3971`.

**1. Clique perdido.** Dois postos, duas praças distintas, posto→lote e lote→posto passam pela guarda. A fila elimina pares posto/dono já pedidos ao mesmo destinatário. Em caso de recusa, cancela pedidos conflitantes com aviso explícito. `app/templates/core/partials/_supervisores_script.html:341–358,380–385,460–466`.

O teste dos três postos conserva a quarta ativação duplicada e exige as três gravações. `app/core/tests/test_smoke_supervisao_campo.py:1520–1548`.

**2. Clique a mais.** O segundo clique com `detail>1` no mesmo lote ou na mesma praça fica barrado antes de recolher a lista nova. Para outro botão que passe a ocupar a mesma posição, permanece B1. `app/templates/core/partials/_supervisores_script.html:460–466`.

**3. Identidade.** Correta para a mesma praça em quadros diferentes, pela chave `quadro:pracaDe`. Após releitura ou Desfazer, `detail=1` passa pela guarda, sujeito às validações normais de gravação. `app/templates/core/partials/_supervisores_script.html:279–288,341–344,460–476`.

**4. Enter.** Os três tipos de botão têm o `keydown` repetido cancelado. O Enter seguinte com `repeat=false` passa. A guarda não altera o foco. `app/templates/core/partials/_supervisores_script.html:761–769`. A ativação nativa efetiva está [nao verificado].

**5. Compactação.** As três mudanças preservam as condições anteriores, conferidas contra o anexo.

- Cancelada e futura continuam verificadas individualmente pelos respectivos identificadores. `app/core/tests/test_supervisao_campo.py:828`.
- Busca e página continuam exigindo uma consulta de férias cada. `app/core/tests/test_supervisao_campo.py:836`.
- Continuam exigidos oito achados e ausência de Ana. `app/core/tests/test_supervisao_campo.py:848`.

**6. Demais critérios.** A conferência do dono e da elegibilidade permanece no servidor. A criação continua vinculada à pessoa, em transação e restrita ao superusuário. `app/colaboradores/services/estrutura.py:323–337`, `app/colaboradores/services/contas_setores.py:224–235,408–428`.

**Fila**

1. Repetição involuntária do mesmo coletivo que chegue com `detail=1` permanece indistinguível de nova ativação. Incidência [nao verificado]. `app/templates/core/partials/_supervisores_script.html:462`.
2. Completar a prova do Enter com teclado real, recusa concorrente, contagem de POSTs e nova ativação após soltar. A prova atual verifica apenas o cancelamento de eventos sintéticos. `app/core/tests/test_smoke_supervisao_campo.py:550–562`.

Execução dos testes, números em produção e equivalência integral com o que está no ar [nao verificado]. [nao verificado]

## 31/12 07:38 · sessao 2c092c665e29 · VINCULAR-UI · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: dossie da peca 1 | onde: app/docs/LEIS-UI.md:68

**Peça 1**

- (1.1) Conforme. A Central já apresenta a bolinha, o nome e a empresa nas medidas pedidas. `app/templates/chamados/partials/_lista_resumo.html:65`
- (1.2) Conforme. As pílulas da linha são distintas das pílulas da barra. `app/docs/CORTES.md:4359`
- (1.3) Conforme. Observação 1: preservar todas as pausas, a saída padrão e o registro da assinatura em `PENDENTES`. `app/core/templatetags/hasner_filters.py:76,187` e `app/core/juizes.py:1032`
- (1.4) Conforme. A condição da tarja já existe. `app/templates/colaboradores/partials/vinculo_row.html:5`
- (1.5) Conforme. Preservar também a busca sem paginação. `app/colaboradores/views.py:123`
- (1.6) Conforme. Observação 2: classes novas no CSS compartilhado não obrigam mudança de JavaScript, service worker ou template base. O deploy já trata o manifesto dos estáticos. `app/config/settings/saas.py:109` e `bin/deploy.sh:249`

**Peça 2**

- Conforme à L1 e à L6. Praça e Posto já pertencem ao contrato universal. Lista e contadores usam o mesmo aplicador. `app/docs/LEIS-UI.md:12,68` e `app/colaboradores/views.py:121,132`
- Aguardar a grade da Central conforme o anexo x_5, cujo pouso está [nao verificado]. [nao verificado]

**Peça 3**

- (3.1) Conforme. Observação 3: aproveitar o callback da gaveta para inicializar os scripts do painel que hoje são executados na abertura fixa. `app/templates/core/_drawer_generico.html:13,40` e `app/templates/colaboradores/vincular.html:124`
- (3.2) Conforme. Observação 4: a gaveta atual não tem trava de fechamento. Os três caminhos chamam `fecharDrawer`, permitindo proteção local. `app/templates/core/_drawer_generico.html:3,7,87,94`
- (3.3) Conforme. Observação 5: HTTP 200 também acompanha recusas, e sucesso sem aviso pode vir sem mensagem. A confirmação precisa ser inequívoca na porta. `app/colaboradores/views.py:451,470,549` e `app/core/respostas.py:208`
- (3.4) Conforme. A recarga única pode usar o evento de fechamento existente. `app/templates/core/_drawer_generico.html:92`
- (3.5) Conforme. Observação 6: a gaveta tem camada 10999, a agenda 9000 e o editor 9500. É possível resolver as camadas e o Esc localmente, sem tocar a casca. Preservar o editor usado pela Folha. `app/templates/core/_drawer_generico.html:4,94`, `app/templates/colaboradores/partials/agenda_modal.html:8,186`, `app/templates/colaboradores/partials/agenda_edit_dia.html:8,145` e `app/folha/portas_retencao.py:55`
- (3.6) Observação 7: referência de rescaldo e subida isolada do estado do aplicativo [nao verificado].
- Observação 8: a troca de posto recebeu emendas posteriores sobre folga manual. O Pronto deve considerar essas recusas. `app/docs/CORTES.md:4532,4561`

**Fechamento**

- Se a solução exigir tocar a casca ou seus partials, parar e voltar ao Ronald. A L-072 exige smoke de clique dele nas duas cascas. `.claude/skills/front-ui/SKILL.md:15` e `app/docs/LEIS.md:101`
- Nenhuma contradição interna identificada. O timeout do (3.2) e a busca cancelada do (3.1) são exceções expressas à recarga do (3.4), conforme anexo x_1.
- Rito compatível com `CLAUDE.md:162` e `.claude/skills/raias-e-pouso/SKILL.md:41`.
- Avais ausentes da cópia, situação em produção e hash Git [nao verificado].

## 31/12 07:35 · sessao b09952b363b1 · VINCULAR-UI · verificador · origem=Code

RESUMO: verde | fila 2 | proximo: seguir ao comboio | onde: app/colaboradores/views.py:450

1. **Linha completa.** As três portas usam `dados_vinculo`, que fornece todos os campos consumidos pelo template. A escala compartilha o montador entre sucesso, recusa, aceite e reaplicação. `app/colaboradores/views.py:65,450,461,495,507,515,532,539` e `app/templates/colaboradores/partials/vinculo_row.html:39`.
   - A busca no código encontrou somente esses três renderizadores e a inclusão pela tabela. `app/templates/colaboradores/partials/vinculos_tabela.html:3`.
   - A gaveta do posto devolve seu próprio painel, a transferência usa `resposta_acao` e a tela de escala devolve JSON. `app/colaboradores/views.py:835,1690` e `app/escala/views.py:556,702`.

2. **Mesma definição de aplicativo.** A tabela reúne os IDs com `PushSubscription.ativa=True`. A linha pergunta se existe uma inscrição ativa para aquele colaborador. Ambas classificam pelo mesmo `dados_vinculo`. Com os mesmos dados, o resultado será igual. `app/colaboradores/views.py:65,116,450,461,495`.
   - Divergência por alteração concorrente dos dados em produção é [nao verificado].

3. **Comportamento preservado.** Pelo diff fornecido, direitos, transações, juiz, executor, perguntas de aceite, mensagens e códigos de resposta permanecem iguais.
   - Posto mantém `editar_postos`, gravação atômica e recusa com toast de erro. `app/colaboradores/views.py:399,429,454,463`.
   - Escala mantém `editar_escalas`, julgamento, execução e tratamento das recusas. `app/colaboradores/views.py:482,501,513,528,540`.
   - Folgas e painel estão fora do diff apresentado. `app/colaboradores/views.py:226,314`.

4. **Custo adicional.** Uma consulta `exists()` por linha devolvida. Os demais campos já estavam carregados. `app/colaboradores/views.py:65,450,461,495`.
   - A catraca geral mede GETs. A específica de Vincular mede crescimento das consultas da listagem. Nenhuma delas cobre diretamente esses POSTs. `app/core/tests/test_selo_performance.py:353` e `app/colaboradores/tests/test_vincular_ui_filtros.py:134`.

5. **Teste correto por leitura.** Sem a cura, faltava `app_status`, deixando `data-value` vazio e exibindo Pendente. As nove verificações de estado nas três portas detectariam a ausência. `app/templates/colaboradores/partials/vinculo_row.html:39` e `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:101,114`.
   - Relógio congelado e fuso explícito. A ordem interna é intencional, com gravação da escala em OK e reaplicações idempotentes nos estados seguintes. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:20,25,93,111` e `app/colaboradores/services/vinculo.py:165`.
   - Execução RED/GREEN [nao verificado].

6. **Teto.** Pelo diff anexado, são 7 linhas adicionadas de produto e 33 de teste, dentro de 8/40. Todas atendem ao aval. `app/colaboradores/views.py:450,461,495` e `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:17,83`.
   - `git diff --numstat HEAD^ HEAD` falhou porque a cópia não contém metadados Git. Conferência independente do commit [nao verificado]. [nao verificado]

**Fila**

1. Selar o custo das portas POST. `app/colaboradores/views.py:450,461,495`.
2. Exercitar gravação efetiva de escala também em Parcial e Pendente. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:93,111`.

Nenhum bloqueio identificado pelo critério de `CLAUDE.md:166`.

## 31/12 07:34 · sessao 8c2a8a13fac8 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: corrigir e repetir as provas | onde: app/templates/chamados/painel_gestao.html:319

**1. Conferência do aval**

- **1.1 — Em parte.** “Na lista por pessoa, sai o pedido da lista na abertura da conversa; na Detalhada ele continua.” Cumprido. O desconto imediato apresenta a falha B1 abaixo. `painel_gestao.html:313-321,571`.
- **1.2 — Em parte.** “Elas ficam enquanto tiverem chamado no filtro, e saem quando eu trocar de filtro, de pagina ou de busca.” A retenção existe, mas tem duas situações de perda indevida, B2. `painel_gestao.html:299-301`, `services/painel.py:350,501-506`.
- **1.3 — Cumprido no código.** “O cartao da pessoa da gaveta fica com o fundo #eff6ff, e o chamado clicado tambem; pelo Abrir fio, so o cartao.” Seleção, transferência, fechamento e restauração implementados. `painel_gestao.html:426,518-530,613`.
- **1.4 — Em parte.** “O que eu cliquei fica na mesma altura da tela quando a gaveta abre e quando fecha, ate onde a rolagem da lista permitir.” Compensação e foco implementados. Medição efetiva dos 2 px [nao verificado]. `painel_gestao.html:520,608-613`.
- **1.5 — Cumprido no código.** “A linha dela, com nome, telefone e Abrir fio, fica presa no alto da lista, com fundo cheio”. Cabeçalho comum, sticky e clique preservado. `_lista_resumo.html:47-48,63-87`.
- **1.6 — Em parte.** “Se faltar espaco, a parte cinza do quadro Equipe, a do robo, se recolhe e o numero dela vai para a dica do quadro”. Implementado. Déficit real a 1920 e número no AVISO [nao verificado]. `painel_gestao.html:522-526`.

**2. Mensagens e concorrência**

- A e B não lidas, número 2. B responde primeiro: 1. A responde depois: 0. A resposta atrasada não substitui B. `painel_gestao.html:313-321,571-572`.
- Placar antigo durante a abertura fica retido. Lista antiga tem o indicador corrigido. Decisão posterior solicita a lista com contagens atuais. `painel_gestao.html:305-306,321,405,424-427`.
- **B1 — Duas abas.** A e B não lidas, número 2. Outra aba lê A. O placar atualiza para 1, mas A continua em negrito na primeira aba. Abrir A nela desconta novamente: mostra **0, certo 1**. Viola o desconto condicionado à leitura. `painel_gestao.html:307,318-319,373`.
- Outra sequência de B1: A lida, número 0. A recebe mensagem nova com a gaveta aberta. Placar mostra 1, cartão continua sem negrito. Reabrir A lê a mensagem, mas mostra **1, certo 0**. A prova existente refaz a lista antes de conferir o negrito, ocultando essa sequência. `painel_gestao.html:310-319,531`, `test_smoke_central_limpa.py:241-243`.
- Ambos os números podem se corrigir na próxima fotografia suficientemente recente. Nesta cópia, o intervalo é **120 segundos**, condicionado à visibilidade da página. `painel_gestao.html:305,410-413`.

**3. Retenção e direitos**

- **B2 — Pessoa desaparece sem trocar página.** A tem dois chamados de decisão e aparece na primeira página. Há outras 25 pessoas com um chamado cada, mais antigo que o restante de A. Resolver um chamado de A reduz sua prioridade e pode deslocá-la para a página 2, embora ainda pertença ao filtro. `services/painel.py:501-506`.
- Também após 100 aberturas sucessivas, os IDs antigos ocupam o limite mesmo quando seus chamados já saíram do recorte. A 101ª pessoa pode desaparecer após uma decisão. `painel_gestao.html:301,314`, `views.py:863`.
- Caminho: `abertos` → IDs positivos deduplicados → `ids_abertos` → união exclusivamente em Mensagens/Resumo, sobre o queryset previamente filtrado. `views.py:863-866`, `services/painel.py:113-132,332-350`.
- Outra empresa ou praça fora do filtro, encerrados e arquivados continuam excluídos. Usuário sem direito de gestor recebe 404. Restrição individual adicional por empresa [nao verificado]. `views.py:51-54,848-849`, `services/painel.py:127-130,332-350`.

**4. Outros leitores**

- `montar_contexto_painel` também é chamado pelo placar JSON, pelo lavrador da navbar e pelo backfill do fio. Nenhum passa os IDs. `views.py:1007`, `lavrar_badge_navbar.py:40`, `backfill_fio_morto_e4b.py:75`.
- Raio-X e PDF de histórico consultam universos próprios. Exportações não aparecem entre os chamadores do serviço. `views.py:1678-1694`, `relatorios/views.py:929-970`.
- `X-Fio-Lido-Em`: leitor de produto em `painel_gestao.html:569` e prova em `test_central_rapida.py:181`. `.hx-resumo-cab`: uso exclusivo do Resumo. `_lista_resumo.html:47-63`.
- O sexto parâmetro é opcional. Detalhada, endereço direto, Raio-X e simulador de folha continuam com cinco. `_lista_chamados.html:44`, `painel_gestao.html:495,539,668`, `test_os6_botao_do_dia_c6.py:207`.

**5. Detalhada, celular e gaveta fechada**

- **B3 — Detalhada alterada.** Continua pedindo a lista ao abrir, mas agora passa pela nova guarda temporal de Mensagens, inclusive sem abrir conversa. Antes, uma lista atrasada escrevia sua contagem; agora pode ser descartada. O aval proíbe essa mudança. `painel_gestao.html:303-307,424,529,571`.
- Até 600 px, o novo wrapper existe e a marca e a compensação também são executadas. O sticky fica acima de 600 px. Equivalência visual do arranjo estreito [nao verificado]. `_lista_resumo.html:47-56`, `painel_gestao.html:518-556`.
- Sem gaveta, o cabeçalho continua sticky quando expandido, e o Resumo desliga a ancoragem automática de rolagem. `_lista_resumo.html:48`.

**6. Decisão na gaveta**

- Mensagens conserva a pessoa enquanto houver chamado elegível, ressalvada B2. Validar recalcula a pertença pela regra anterior e retira quem ficou sem chamados daquele verbo. A marca reaparece nos elementos sobreviventes. `services/painel.py:335-350`, `painel_gestao.html:341,405,426`. Prova preparada em `test_smoke_central_limpa.py:266-289`.

**7. Falhas e sessão**

- Redirecionamento do GET passa a mostrar falha da conversa. Login em HTMX cancela o swap e mostra toast. Erros HTTP e de conexão continuam tratados. `painel_gestao.html:331,569,591`, `_dialogo.html:61-77`.

**8. As seis emendas dos testes** (antes conforme diff fornecido, depois na cópia) [nao verificado]

- `test_smoke_central_limpa.py:155` — Ana desaparecia → Ana permanece lida.
- `:193` — seis pedidos à Central → cinco.
- `:46` — espera lista refeita e Mensagens 0 → cartão conectado, Mensagens 24 e leitura local.
- `:212` — três pedidos à Central → um.
- `:413` — resposta velha provocava um ou dois pedidos → zero.
- `:431` — metadados desconectados → metadados continuam conectados.
- As seis correspondem à emenda. Existe ainda alteração de sincronização fora delas, registrada na fila 3. `test_smoke_central_limpa.py:387`.

**9. Proibido e demais entregas**

- Desenho novo: wrapper e marca correspondem ao aval. `_lista_resumo.html:47-48`, `painel_gestao.html:519`.
- Filtro, conta, ordem e direito novos: recortes, conta do servidor e ordenação conservados, com a união autorizada. `services/painel.py:113-132,238-242,350,502`.
- Pedido na abertura do Resumo: retirado. Detalhada: violação B3. `painel_gestao.html:424,571`.
- Outra tela, menu superior, `app/static/js`, `ponto/`, `folha/`, migrations: nenhuma alteração no diff fornecido. Confirmação pelo Git [nao verificado].
- **B4 — Emenda obrigatória esquecida.** Os dois pontos que o aval manda retirar continuam escritos no `BACKLOG.md:3595`.

**Fila**

1. Carimbo emitido após renderizar o fio pode encobrir mensagem nascida entre a escrita de leitura e o retorno. `views.py:1036-1046,1113-1114`.
2. Requisição de fio que permanece pendente congela as fotografias de Mensagens daquele recorte, mesmo após fechar a gaveta. Não há prazo próprio de cancelamento. Duração real [nao verificado]. `painel_gestao.html:306,567-591`.
3. A prova da Detalhada ficou mais fraca na ordem de entrega. Antes liberava Validar após o placar solicitado depois de Decidir. Agora libera junto ao pedido de Decidir. `test_smoke_central_limpa.py:387`, `navegador_com_portas.py:167-175`.
4. Legibilidade: `leituraFio` mistura carimbo, memória, DOM e desconto em uma condição extensa. Facilita novos erros de concorrência. `painel_gestao.html:313-321`.

**10. Teto.** O diff fornecido soma 75 linhas de produto e 150 de teste. `git diff --numstat HEAD^ HEAD` falhou porque a cópia não contém o histórico Git. Teto do commit e resultado dos 14 defeitos plantados [nao verificado]. [nao verificado]

## 31/12 07:34 · sessao 4c6241e1ad40 · GESTAO-DE-CAMPO-PAGINA-UNICA-F4 · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED-CERTO | onde: app/templates/core/partials/_supervisores_script.html:459

**Cura entregue na cópia, sem commit.** [nao verificado]

- **D-1:** guarda limitada ao mesmo botão coletivo. Praça identificada pelo quadro e pelo ID da praça. O botão individual recolhe somente seu próprio posto, e a fila filtra pedidos duplicados. `_supervisores_script.html:459–466,342–343`.
- **D-2:** identidade guardada no estado existente, sem prazo. Outro botão de gravação atualiza essa identidade. `_supervisores_script.html:8,463`.
- **D-3:** Enter repetido cancelado nos três tipos de botão. Espaço segurado só ativa ao soltar no navegador [nao verificado]. `_supervisores_script.html:762–765`.
- **D-4:** `devolverFoco` preservado. `_supervisores_script.html:321–327`.

**Saldo medido por `git diff --numstat HEAD`**

| Arquivo | Entradas | Saídas | Saldo |
|---|---:|---:|---:|
| `_supervisores_script.html:8` | 9 | 2 | +7 |
| `test_smoke_supervisao_campo.py:100` | 19 | 16 | +3 |
| `test_supervisao_campo.py:828` | 3 | 6 | −3 |
| **Total dos testes** | **22** | **22** | **0** | [nao verificado]

**Dois defeitos a plantar**

1. Restaurar a guarda indiscriminada `if (evento.detail > 1) return`. Deve cair `test_gravacao_espera_a_releitura_mais_nova_e_recebe_o_resultado_dela`, pelos cliques legítimos descartados. `test_smoke_supervisao_campo.py:1520–1549`.
2. Retirar o cancelamento do Enter repetido. Deve cair `test_vincular_tardio_nao_transfere_posto_de_outro`, pelo resultado de `dispatchEvent`. `test_smoke_supervisao_campo.py:550–564`.

A ausência da guarda coletiva também deve derrubar as provas do segundo clique no lote e na mesma praça. `test_smoke_supervisao_campo.py:290,549`.

`git diff --check HEAD` passou. Suíte, RED e mutantes aguardam execução pela sessão [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 07:31 · sessao 2756fccb53f9 · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e os mutantes | onde: app/colaboradores/views.py:450

Diff entregue na cópia, sem commit. Teto respeitado pelo `git diff --numstat HEAD`. [nao verificado]

- Produto, 7 inserções de 8 permitidas. `app/colaboradores/views.py:450`.
- Teste, 33 inserções de 40 permitidas. `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84`.

### C-1 — Cura

Os três caminhos passaram a usar `dados_vinculo` com a assinatura push ativa. [nao verificado]

- Recusa de posto — `views.py:450`.
- Sucesso de posto — `views.py:461`.
- Linha da escala — `views.py:495`.

### C-2 — Escopo

As portas de gravação, permissões e mensagens foram preservadas. `views.py:397-541`.

Nenhum outro montador manual de `vinculo_row.html` encontrado. A tabela inteira usa `dados_vinculo` em `views.py:117`.

### C-3 — Contrato do template

Todas as sete chaves consumidas estão presentes.

| Chave | Origem em `views.py` | Leitura em `vinculo_row.html` |
|---|---|---|
| `colaborador` | Objeto recebido, linha 68 | 2–14 |
| `posto_atual` | `c.posto`, linha 68 | 16–21 |
| `escala_atual` | Escala ativa, linha 68 | 24–29 |
| `sem_posto` | Ausência ou posto a definir, linha 69 | 17 |
| `sem_escala` | Ausência de escala ativa, linha 70 | 25 |
| `tem_geo` | Existência de batida geolocalizada, linha 70 | 12 |
| `app_status` | Conta, onboarding e push ativo, linhas 66–72 | 39–45 | [nao verificado]

### RED e dois defeitos a plantar

O teste HTTP/HTMX cobre as três respostas com aplicativo `ok`, `parcial` e `pendente`, usando a fixture existente. `test_troca_de_posto_avisa_o_vinculo.py:84-114`. [nao verificado]

1. Restaurar o dicionário manual em cada um dos três caminhos. A resposta perde `app_status` e exibe Pendente.
2. Retirar `ativa=True` das consultas de push. A assinatura inativa passa a produzir `ok` onde se espera `parcial`. [nao verificado]

Ambos devem falhar na asserção da linha 114. **Execução do RED, mutantes e suíte delegada ao Code — [nao verificado].** [nao verificado]

LEI-AKITA: origem=app/colaboradores/views.py:450, testemunha=dados_vinculo, RED=colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:84, quem-mais-le=linha parcial e lista inteira, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 07:27 · sessao 4cea20eb091f · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e verificação no navegador | onde: app/chamados/tests/test_smoke_central_limpa.py:196

Peça 1 construída na cópia, sobre o HEAD `3681ae37f25f431491584aed3efe471d8df58d28`. O `git diff --check HEAD` passou. Suíte, RED, mutantes e medições no navegador [nao verificado].

## C-1 a C-9

| Corte | Implementação |
|---|---|
| C-1 | Leitura local, carimbo do servidor após as escritas e atualização da pessoa antes da guarda da conversa atual. `app/chamados/views.py:1114`, `app/templates/chamados/painel_gestao.html:569` |
| C-2 | Regra compartilhada de frescor de Mensagens, com proteção durante leituras pendentes. `painel_gestao.html:303`, `:313`, `:372`, `:424` |
| C-3 | Retenção por filtro, busca e página, limitada a 100 IDs válidos e subordinada ao queryset existente. `painel_gestao.html:299`, `:397`, `app/chamados/views.py:863`, `app/chamados/services/painel.py:350` |
| C-4 | Marca da pessoa e do chamado, restaurada após troca da lista. `painel_gestao.html:426`, `:518` |
| C-5 | Compensação da rolagem pela diferença de altura e recuperação do foco. `painel_gestao.html:520`, `:556`, `:607` |
| C-6 | Cabeçalho único, sticky em desktop, com telefone e Abrir fio independentes. `app/templates/chamados/partials/_lista_resumo.html:47`, `:48`, `:63` |
| C-7 | Recolhimento do robô, dica atualizada e publicação do déficit em `data-faltam`. `painel_gestao.html:522`, `:525`, `:526` |
| C-8 | Seis afirmações emendadas e liberação da resposta atrasada condicionada a `verbo=decidir`. `app/chamados/tests/test_smoke_central_limpa.py:149`, `:196`, `:368`, `:387`, `:420` |
| C-9 | Acomodação síncrona, proteção por carimbos e reconciliação de atualização explícita por microtask. `painel_gestao.html:298`, `:427`, `:518` |

## Corridas do dossiê

Comportamento previsto pela implementação. Execução [nao verificado].

| Sequência | Resultado |
|---|---|
| A aberta antes de B, B responde primeiro | B conserva a seleção. Ambas as leituras produzem efeitos. `painel_gestao.html:571` |
| A responde depois do fechamento | Efeito de leitura preservado, gaveta fechada. `painel_gestao.html:572`, `:607` |
| Placar durante a abertura | Fotografia retida enquanto houver leitura pendente relevante. `painel_gestao.html:306` |
| Lista antiga após leitura | Indicadores corrigidos pelos carimbos confirmados. `painel_gestao.html:426` |
| Decisão em Mensagens | Pedido inclui abertos e restaura marca. `painel_gestao.html:397`, `:426` |
| Decisão em Validar | Recorte existente recalculado e marca restaurada. `painel_gestao.html:404`, `:426` |
| Recusa HTML 200 | Atualização normal da ação preservada. `painel_gestao.html:404` |
| Falha do GET | Indicadores e desconto preservados. `painel_gestao.html:591` |
| Sessão vencida | Redirecionamento recusado no GET e swap de login impedido na ação HTMX. `painel_gestao.html:331`, `:569` |
| Pessoa sai do recorte | Retenção subordinada aos filtros existentes. `app/chamados/services/painel.py:350` |
| Mensagem nova | Fotografia posterior pode restaurar indicador e número. `painel_gestao.html:305`, `:426` |
| Troca de filtro durante leitura | Memória reiniciada e desconto condicionado ao recorte correspondente. `painel_gestao.html:300`, `:319` |

## Teto

Medido por `git diff --numstat HEAD`.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/chamados/views.py` | 4 |
| `app/chamados/services/painel.py` | 2 |
| `app/templates/chamados/painel_gestao.html` | 64 |
| `app/templates/chamados/partials/_lista_resumo.html` | 5 |
| **Produto** | **75/75** |
| `app/chamados/tests/test_smoke_central_limpa.py` | 124 |
| `app/chamados/tests/test_central_rapida.py` | 26 |
| **Testes** | **150/150** | [nao verificado]

## Dez defeitos para plantar

Cada mutante deve ser aplicado individualmente pelo Code. Os vermelhos abaixo são previstos, com execução [nao verificado]. [nao verificado]

| # | Onde | Trecho literal → troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `painel_gestao.html:571` | `else atualizarListaCentral();` → `atualizarListaCentral();` | `test_origem_25_pessoas_47_chamados` |
| 2 | `painel_gestao.html:571` | Mover `if (_fioAberto !== id \|\| !abertura.isConnected) return;` para antes de `leituraFio(leitura, leitura.carimbo)` | `test_leituras_em_ordem_inversa_e_fotografias` |
| 3 | `painel_gestao.html:305` | `em <= ultimaLeitura \|\|` → remover | `test_leituras_em_ordem_inversa_e_fotografias` |
| 4 | `services/painel.py:350` | `pessoas_nao_lidas \| (set(ids_abertos) if f_modo == 'resumo' else set())` → `pessoas_nao_lidas` | `test_abertos_so_no_resumo_mensagens_e_no_recorte` e `test_decisoes_restauram_retencao_e_marca` |
| 5 | `painel_gestao.html:426` | `marcarFio();` → remover de `aplicarFiltros` | `test_decisoes_restauram_retencao_e_marca` |
| 6 | `painel_gestao.html:520` | `scrollTop += origem.getBoundingClientRect().top - topo` → `scrollTop += 0` | `test_origem_25_pessoas_47_chamados` |
| 7 | `_lista_resumo.html:48` | `position:sticky;` → `position:static;` | `test_origem_25_pessoas_47_chamados` |
| 8 | `painel_gestao.html:525` | `if (barra.scrollWidth > barra.clientWidth)` → `if (false)` | `test_origem_25_pessoas_47_chamados` |
| 9 | `painel_gestao.html:569` | `if (!r.ok \|\| r.redirected)` → `if (!r.ok)` | `test_leituras_em_ordem_inversa_e_fotografias` |
| 10 | `painel_gestao.html:300` | `if (memoriaFio?.chave !== chave)` → `if (!memoriaFio)` | `test_abertos_esquecidos_na_pagina_e_na_pilula` |

## AVISO AO RONALD

- Caso de origem preparado para 31/12/2026, com 25 pessoas, 47 chamados e matriz de mouse e teclado. `app/chamados/tests/test_smoke_central_limpa.py:196`
- Déficit real da barra a 1920 e diferença real de altura em pixels [nao verificado]. A prova coleta o déficit publicado pela Central. `painel_gestao.html:526` [nao verificado]
- O relógio dos testes distingue os carimbos das fotografias e permite testar empates controlados. `test_smoke_central_limpa.py:109`, `:217` [nao verificado]

**LEI-AKITA:** origem=`painel_gestao.html:303`, testemunha=carimbo do servidor, RED=`test_smoke_central_limpa.py:196`, quem-mais-le=gaveta, placar e Raio-X, juízes novos=0, padrão=Single Source of Truth.

**PERGUNTAS DE LEI: 0.**

## 31/12 07:27 · sessao d927a1ecb47c · O280 · leitura · origem=Code

RESUMO: achado | proximo: fechar a entrada diurna e a classificação da folga, abrir a 5 e devolver os tetos da 6 e da 7 com uma pergunta de lei | onde: app/ponto/calculador/pausa_janela.py:112-118

Os anexos foram recebidos no texto raspado. A conferência do código foi feita somente por leitura. Os números dos casos são contas de papel. O impacto atual em produção e o tamanho dos futuros diffs permanecem [nao verificado].

## A. As dez perguntas

### F5-1 — Compensação de saldo de outra jornada

**DECIDIDO PELA LEI L-093 e pelo corte O271, para a fatia 5.**

A L-093 determina que o desconto corresponde ao tempo faltante do dia. O O271 estabelece expressamente: “Banco de horas segue como esta (sem lei; nao exportado)”. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:1223`.

As cláusulas convencionais de compensação exigem acordo ou ajuste. A existência de saldo anterior, por si só, não comprova esse ajuste. `app/docs/LEIS.md:963,1004,1066`.

**B16 entrega 30 minutos de atraso.** Os 20 minutos de saldo anterior pertencem à futura conta de banco da fatia 9. F5-1 não segura a abertura da 5. `app/docs/LEIS.md:113`, `app/ponto/services/credito_parcial.py:86-97`.

### F6-1 — Dois blocos de cinco horas

**DECIDIDO PELA LEI O270, L-131 e L-132.**

O O270 determina: “jornada entre 4h e 6h sem pausa indeniza o suprimido do minimo [...] com o mesmo max(cadastro, piso) e a tolerancia de 10 min”. A unidade é a jornada julgada. `app/docs/PROMPTS.md:1221`.

A L-131 manda que “todo o deficit de intra indenizada vai no periodo apos o ultimo vao reconhecido”. A L-132 determina que “jornada nao atravessa troca de vinculo”. `app/docs/LEIS.md:154-155`.

No B15, sendo duas jornadas independentes já julgadas:

- Primeira jornada de 300 minutos: devido 15.
- Segunda jornada de 300 minutos: devido 15.
- Total indenizado: **30 minutos**.

Se os dois blocos constituírem uma única jornada julgada de 600 minutos, o piso será 60. O juiz do vão determina qual situação existe. `app/escala/models.py:10-24`, `app/core/juizes.py:217`.

### F6-2 — Bruto ou líquido no 12x36

**DECIDIDO PELA LEI O270 e L-032.**

O O270 inclui expressamente a folga curta e o caso de quem “saiu cedo em dia de 12h”. O corte INTERVALO-TURNO-CURTO estabelece que “nao se desconta pausa que a pessoa nao teve como tirar”. `app/docs/PROMPTS.md:1222`, `app/docs/CORTES.md:1008`.

O piso decorre da duração do trabalho. A pausa gozada é excluída dessa duração pela L-032. `app/docs/LEIS.md:82`, `app/escala/models.py:10-24`.

B12:

- Trabalho: 390 − 30 = 360.
- Pausa devida: 15.
- Pausa gozada: 30.
- Supressão e indenização: **0 minuto**.

Aplicar o bruto produziria indevidamente 30 minutos de indenização. `app/docs/PROMPTS.md:1221-1222`.

### F6-3 — Previsto ou trabalho efetivo autorizado

**DECIDIDO PELA LEI O270 e L-097.**

O complemento do O270 exclui especificamente os minutos além do marco “que a L-097 ja corta”. A razão da exclusão é o corte daqueles minutos pela janela. `app/docs/PROMPTS.md:1222`.

A L-097 estabelece que “Autorizar e porta propria” e que os minutos autorizados passam a contar. `app/docs/LEIS.md:117`.

B04 tem duração autorizada de 360 minutos e um segundo, superior a seis horas. O devido é 60 e, sem pausa gozada, a indenização é **60 minutos**. `app/escala/models.py:17-24`, `app/docs/LEIS.md:80`.

### F6-4 — Cadastro de dois blocos da mesma data

**CADASTRO OU AVISO.**

A autoridade existente é `vinculo_do_dia`, que responde pelo vínculo da célula e pela vigência da data. A L-132 e o O271 também mandam receber do juiz a separação da jornada e a identificação da sua cabeça. `app/escala/alimentacao.py:248-307`, `app/docs/LEIS.md:155`, `app/docs/BACKLOG.md:1776`.

O problema do B14 é a falta de atribuição comprovada de dois vínculos diferentes na mesma data. A fatia 4 entrega um cadastro por pessoa e dia. `app/ponto/calculador/cadastro.py:40-48,91`.

Enquanto essa atribuição faltar, o motor novo conserva o trabalho comprovado e declara a indenização indeterminada. Aplicar arbitrariamente a pausa de 60 ao segundo bloco acrescentaria 30 minutos de supressão no B14. `app/docs/LEIS.md:80`, `app/ponto/calculador/cadastro.py:76-91`.

### F6-5 — Tolerância de supressão em duas jornadas

**DECIDIDO PELA LEI L-031 (complemento) e pelo corte de 21/12.**

A L-031 determina: “suprimido de ate 10 min NAO indeniza; acima de 10 min indeniza o suprimido INTEIRO”. `app/docs/LEIS.md:80`.

O corte esclarece a unidade: “Da sonda so interessa se algum dia com MAIS de 10 min ficou sem indenizar: ai sim e defeito”. `app/docs/CORTES.md:1209`.

No B14, uma vez comprovados os dois cadastros, 5 + 6 = 11 minutos suprimidos no dia. Indenização de **11 minutos**. A L-131 determina a atribuição ao último período dentro de cada jornada. `app/docs/LEIS.md:80,154`.

### F6-6 — Comprovação da redução convencional para 30 minutos

**CADASTRO OU AVISO.**

A L-031 determina: “O DEVIDO e o do CADASTRO (30 min por ajuste entre empregado e empregador, cl. 35, ou 60 min)”. A cláusula 35 exige ajuste individual. `app/docs/LEIS.md:80,961`.

A L-034 determina a convenção aplicável pela empresa, praça declarada e vigência. `app/docs/LEIS.md:84`.

No B14:

- Com redução válida: 30 − 24 = **6 minutos** suprimidos no segundo bloco.
- Sem redução aplicável: 60 − 24 = **36 minutos**.

A existência do campo convencional de mínimo está confirmada. Sua capacidade de comprovar o ajuste individual está [nao verificado]. `app/core/models.py:66-67`, `app/core/regua_cct.py:82`.

Cabe ao cadastro e ao DP confirmar o ajuste exigido. O mecanismo já autorizado para esses casos é validação e aviso simples. `app/docs/PROMPTS.md:3758-3759`.

### F7-1 — Retorno da pausa dentro da tolerância

**DECIDIDO PELA LEI VOLTA-DA-PAUSA-NA-TOLERANCIA e RESPOSTA-LEI-NOTURNO-RAMO2.**

O corte de 13/10 diz: “volta da pausa dentro da tolerancia de conformidade [...] NAO desconta do adicional noturno”. O de 23/11 determina: “tolerancia art. 58 par. 1 igual para os dois ou nenhum”. A régua atual é a cadastrada, com 5/10 na ausência de valor. `app/docs/PROMPTS.md:1205,2841,2846,3636`.

B03:

- Trabalho comprovado pelas batidas: 240 + 115 = 355.
- Retorno cinco minutos depois do marco, dentro da tolerância.
- Realizado valorado e noturno: **360 minutos**.
- Noturno legal: 360 × 8/7 = **411,428571 minutos**.

O estudo recomendou 355 para ambos, contrariando a decisão expressa sobre a volta da pausa. `app/docs/PROMPTS.md:1205,2841`.

### F7-2 — Posição da pausa cadastrada somente por duração

**PERGUNTA DE LEI.**

As candidatas lidas são:

- INTERVALO-DUAS-LACUNAS determina que “o desconto sai primeiro da base e do trecho diurno”. Não estabelece a ordem entre dois trechos diurnos disponíveis. `app/docs/CORTES.md:1069`.
- V3-HE-ANCORA manda ancorar a HE no fim de cada período, com transbordo em ordem reversa. Não dá um horário à pausa cuja duração é conhecida. `app/docs/PROMPTS.md:344,1744,1754`.
- L-031 define a pausa e sua indenização. Não determina o instante da pausa por duração. `app/docs/LEIS.md:79-80`.
- V3-P5 determina a mesma janela noturna para a jornada e o intervalo. Não escolhe entre os dois trechos diurnos. `app/docs/PROMPTS.md:1759`.
- O corte do oráculo admite faixa para escala sem horário de intervalo. Resolve a apresentação da dúvida, sem escolher o número definitivo da HE noturna. `app/docs/PROMPTS.md:3629`.

**Situação:** uma pessoa trabalhou das 20h às 6h, tem uma hora de pausa confirmada sem horário, e os seus 60 minutos extras podem cair na parte diurna ou noturna conforme onde se descontar essa pausa.

| Opção | Resultado no B16 |
|---|---:|
| A. Descontar primeiro do diurno mais antigo | HE noturna 0 min |
| B. Descontar primeiro do diurno mais recente | HE noturna 60 min |

Em ambas, trabalho de 540 minutos, noturno de 420 e adicional de 480 minutos legais, sob as premissas cadastrais do caso. Diferença de **60 minutos de HE noturna**. `app/docs/CORTES.md:1069`, `app/docs/PROMPTS.md:1744`.

**Recomendação:** opção A, preservando a cauda extraordinária. Até a decisão, publicar os totais determinados e declarar a HE noturna indeterminada, entre 0 e 60 minutos. Incidência atual em produção [nao verificado].

### F7-3 — Folga-feriado no 12x36 com cláusula de dobra

**CADASTRO OU AVISO.**

A L-086 remete a dobra ao ciclo. A emenda da L-097 libera o feriado pela escala certa, ressalvando os cortes do 12x36. `app/docs/LEIS.md:117,120`.

O BACKLOG responde expressamente como encaminhar o caso: “aviso no cadastro do sindicato ao ligar a clausula, e so ai a pergunta vai ao Ronald”. A linha registra zero pessoas nas sondas de 02/11, 20/11, 08/12 e 25/12. `app/docs/BACKLOG.md:3468`.

No B20, permanecem determinados 660 minutos trabalhados e 420 noturnos. A eventual dobra de 660, dos quais 420 noturnos, fica indeterminada até o fato cadastral que dispara o aviso. Ocorrências posteriores às sondas [nao verificado].

---

## B. Contradições entre os estudos e seus donos

| Sobreposição | Dona e encaminhamento |
|---|---|
| Pausa marcada como indenizável nas três fatias | A **3** julga existência, recorte e desconto. A **6** calcula indenização. A **8** consome a devolução ao limite da HE. A 5 e a 7 leem esses resultados. `app/docs/LEIS.md:79-82`, `app/docs/PROMPTS.md:215`, `app/ponto/calculador/pausa_janela.py:80-118`. |
| Trabalho anterior à janela | A **3** entrega o trabalho da rubrica, o trabalho real e a base da HE. A **5** usa o real no teto. A **7** aplica o noturno ao trabalho admitido pela regra. `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`. |
| Retorno da pausa | A **5** entrega a decisão de tolerância da marcação e do dia. A **7** consome essa mesma decisão na valoração noturna. A tolerância de supressão da pausa continua sendo da **6**. `app/docs/PROMPTS.md:1205,2841,3636`, `app/docs/LEIS.md:80`. |
| `pausa_e_janela_dos_julgados` proposta para alterações pelas três fatias | A **3** é dona dos fatos. Corrigir uma vez o contrato de trabalho, pausa e janela antes dos cálculos consumidores. `app/ponto/calculador/pausa_janela.py:44-139`. |
| Cadastro alterado nas três propostas | A **4** é dona do vínculo, previsto, convenção e feriado. A atribuição de dois vínculos na mesma data permanece uma limitação do contrato. `app/ponto/calculador/cadastro.py:15,40-91`. |
| Identidade da jornada pedida pelas fatias 6 e 7 | A **2** já consulta a autoridade, mas ainda perde a identidade na saída. Transportar o julgamento existente uma vez. `app/ponto/turnos.py:1569-1592`, `app/ponto/calculador/dia_e_pares.py:14,41,49`. |
| Formação da quantidade de HE na fatia 7 | A **8** é dona da quantidade e das classes 50%/100%. A **7** é dona da interseção das peças de HE com a janela noturna. `app/docs/BACKLOG.md:1136,1784`, `app/docs/PROMPTS.md:1744,1754`. |

**A pausa indenizada precisa de uma conta única:** 60 minutos trabalhados durante a pausa podem gerar indenização de 60. A devolução ao limite da HE é limitada ao que o previsto já retirou. A fatia 5 trata separadamente a dedução do previsto do teto nas condições do corte de 22/12. `app/docs/PROMPTS.md:215`, `app/docs/CORTES.md:1221-1222`.

## C. Tetos das fatias 6 e 7

### Fatia 6

Conta do estudo fornecido:

- Produto: 84 + 9 + 28 + 24 + 9 = **154/120**.
- Teste: 148 + 14 + 14 + 16 = **192/170**. [nao verificado]
- Excesso: 34 linhas de produto e 22 de teste. Tamanho efetivo [nao verificado]. [nao verificado]

| Caminho | Produto | Teste | [nao verificado]
|---|---:|---:|
| A. Recorte da conta única | 93/120 | 164/170 |
| B. Fatia integral | 154 | 192 |

Estimativas do estudo, sem diff construído [nao verificado].

**Caminho A.** Entregar as regras 7–13 e 35 do mapa. Adiar o fechamento completo da regra 46, dia misto, para a classificação da folga na fatia 8 e a composição por vínculo na 11. As parcelas cujo cadastro estiver determinado são calculáveis. O total misto e seu efeito no limite da HE ficam indeterminados quando faltar atribuição de bloco. `app/docs/PROMPTS.md:299`, `app/ponto/calculador/cadastro.py:40-48,91`.

A conta de 93 resulta de 84 + 9. A de 164, de 148 + 16. Saem as linhas destinadas à alimentação específica por bloco. [nao verificado]

**Caminho B.** Pedir teto de **154/192**, condicionado à identificação de uma fonte válida para a atribuição por bloco. Aumentar o teto por si só não resolve a falta dessa fonte. `app/escala/alimentacao.py:248-307`, `app/ponto/calculador/cadastro.py:40-48`.

**Recomendo A.** Permite entregar a conta única usando as autoridades existentes, com a limitação do dia misto escrita para aprovação do dono. `CLAUDE.md:11-25,74-76`.

### Fatia 7

Conta do estudo fornecido:

- Produto: 118 + 30 + 6 + 8 + 8 = **170/150**.
- Teste: 151 + 12 + 8 + 5 = **176/180**. [nao verificado]
- Excesso: 20 linhas de produto. Tamanho efetivo [nao verificado].

| Caminho | Produto | Teste | [nao verificado]
|---|---:|---:|
| A. Núcleo noturno com cotas de HE recebidas | 140/150 | Até 176/180 |
| B. Fatia integral | 170 | 176 |

Estimativas [nao verificado].

**Caminho A.** Entregar as regras 19–23, consumindo também os fatos das regras 5, 6, 47 e 48. Retirar as 30 linhas de formação autônoma da cota de HE. O fechamento em produto das regras 24 e 25 fica para a fatia 8, embora sua interseção possa ser provada na 7 com cotas expressas nos testes. Sem cota julgada, o DIFF publica adicional noturno e declara a HE noturna indeterminada. `app/docs/BACKLOG.md:1136,1142`, `app/docs/PROMPTS.md:1744,1759`.

**Caminho B.** Pedir teto de **170 linhas de produto**, conservando as 180 de teste autorizadas, para uma estimativa de 176. Recontar antes a alimentação ainda ausente. `app/ponto/calculador/dia_e_pares.py:14,49`, `app/ponto/calculador/cadastro.py:88-91`.

**Recomendo B.** O caso de origem exige que o motor novo entregue os 60 minutos de HE noturna. Adiar a formação da cota para a 8 deixaria esse resultado sem prova completa pela porta real neste bloco. `app/docs/BACKLOG.md:1136`. Exigência do segundo aval fornecido no anexo [nao verificado como arquivo local].

### O que as fatias 3 e 4 já entregaram

| Fato conferido na cópia | Resultado da conferência |
|---|---|
| Dia, pares, abertos e pendências | Existem. A identidade inicial da jornada é consultada, porém descartada na resposta. `app/ponto/calculador/dia_e_pares.py:14,37-69`. |
| Trabalho, base, pausas e minutos fora da janela | Existem. A correção do trabalho da entrada diurna continua faltando. `app/ponto/calculador/pausa_janela.py:112-118`. |
| Pausa marcada para indenização | A guarda que impede o desconto presumido existe. A intenção de indenizar ainda precisa ser lida do cadastro pela 6. `app/ponto/calculador/pausa_janela.py:76-89,117-118`. |
| Célula sem geradora | A causa de pausa não confirmada já contempla geradora nula. `_ata_fecha` ainda exige identidade da geradora para confirmar. `app/ponto/calculador/pausa_janela.py:34-41,87-89`. |
| Pausa por duração sem instante | O desconto escalar já existe. A janela usada para identificar o diurno ainda passa `prorrogacao_pos5h=False`. `app/ponto/calculador/pausa_janela.py:128-138`. |
| Previsto, pausa declarada, vínculo, ciclo e parâmetros | Já disponíveis por dia. Reformar toda essa alimentação duplicaria trabalho da 4. `app/ponto/calculador/cadastro.py:15,48-54,72-91`. |
| Classificação completa da folga | Falta a certeza da escala e o repasse ao carregador. `app/ponto/calculador/cadastro.py:15,91`, `app/ponto/management/commands/diff_calculador.py:77-82`. |
| Hora de 60 minutos fora do 12x36 | A cláusula está escrita, mas a representação efetiva ainda é limitada ao 12x36. `app/docs/LEIS.md:990`, `app/core/regua_cct.py:501-503`. |

Portanto, é possível reduzir linhas de transporte já existente. Seria incorreto descontar todas as 61 linhas de alimentação da fatia 6 ou as oito de `pausa_janela.py` da 7 e afirmar que o contrato integral está pronto. `app/ponto/calculador/cadastro.py:40-48`, `app/ponto/calculador/dia_e_pares.py:14,49`.

As provas de carga já escritas exigem sete consultas para pares, seis para cadastro e zero para a composição em memória. A aprovação foi informada pelo usuário. `app/ponto/tests/test_o280_bateria_da_lei.py:6609,6727`, `app/ponto/tests/test_v3_cadastro_por_dia.py:121-129`.

## D. A fatia 5 pode abrir?

**A conta da fatia 5 ainda precisa de dois acertos prévios.** O estudo cabe no teto nominal e F5-1 não a segura. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:1223`, `app/ponto/management/commands/diff_calculador.py:77-82`.

### A conta de linhas

- Produto: 138 + 19 + 7 + 11 = **175/180**.
- Teste: 174 + 12 + 8 = **194/200**. [nao verificado]
- Margem disponível: cinco linhas de produto e seis de teste. [nao verificado]

Estimativas do estudo fornecido [nao verificado].

A carga já elimina a repetição de uma mesma batida por PK, e a pausa/janela já une trechos sobrepostos. Isso permite reaproveitamento, com uma prova específica de que a duplicação de par não altera a pontualidade. `app/ponto/calculador/dia_e_pares.py:18`, `app/ponto/calculador/pausa_janela.py:20-24,96`.

### Ordem de execução

1. **Fechar o item 1 da fila da fatia 3.** O caso 08 continua esperando 540 minutos trabalhados e 520 de base. Pela L-097, naquele turno diurno o trabalho da rubrica deve ser 520. Os 540 continuam sendo o real para o teto da pontualidade. `app/ponto/tests/test_o280_bateria_da_lei.py:6634`, `app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`.
2. **Fechar F4 antes da soma.** O DIFF carrega `cadastros`, mas chama `carga_dia_e_pares` sem `classificacao`. A porta já aceita essa informação. O cadastro fornece dia de trabalho e feriado, e a certeza da escala tem juiz existente. `app/ponto/management/commands/diff_calculador.py:77-82`, `app/ponto/calculador/dia_e_pares.py:71,99`, `app/escala/services/escala_certa.py:19-51`.
3. **Abrir a pontualidade.** Resolver os dois pontos acima e recontar se a composição cabe nas margens de 175/194. A alimentação da certeza precisa ter sua quantidade de consultas provada. `app/escala/services/escala_certa.py:31-47`, `app/docs/CORTES.md:3903`.
4. **F1 segue para a fatia 6.** É ela que decide quanto da pausa devida será efetivamente indenizado e devolvido ao limite da HE. `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:215`.

O primeiro aval registrado já permite abrir a fatia seguinte depois da prova verde da anterior, sem esperar o pouso. O segundo aval fornecido estende essa autorização às fatias 5–7. `app/docs/CORTES.md:3903`. Segundo aval [nao verificado como arquivo local].

### Quatro casos refeitos à mão

**B07 — Par repetido**

- 08:09–12:00 = 231.
- 13:30–17:00 = 210.
- Trabalho real = 441.
- Teto = 480 − 441 = 39.
- Atraso correto = **9 minutos**.

O resultado esperado está certo. Há um erro na descrição do mutante. Se duplicar o par inteiro, R = 231 + 231 + 210 = 672, o teto cai para zero e o atraso desaparece. Os 18 minutos do estudo só ocorreriam num mutante que duplicasse exclusivamente o atraso. `app/docs/LEIS.md:113`, `app/docs/BACKLOG.md:1813`.

**B09 — Parciais sobrepostas e crédito solto**

- Trabalho real = 215 + 200 = 415.
- Atraso após cobertura = 25 − 15 = 10.
- Cobertura da saída = 16:20–16:50 = 30.
- Antecipada após cobertura = 40 − 30 = 10.
- Teto = 480 − 415 = 65.
- Crédito solto utilizado = 8.
- Resultado: **atraso 2, antecipada 10**.

Correto. As duas parciais de saída cobrem 30 minutos distintos, e o crédito sem período abate o atraso do próprio dia. `app/docs/PROMPTS.md:3031`, `app/ponto/services/credito_parcial.py:34-69,86-97`.

**B11 — Entrada antecipada diurna**

- Bruto real trabalhado = 260 + 205 = 465.
- Trabalho da rubrica = 240 + 205 = 445.
- Entrada bloqueada = 20.
- Antecipada bruta = 35.
- Teto = 480 − 465 = 15.
- Resultado: **antecipada 15 minutos**.

Correto pelo estudo. O produtor ainda precisa entregar esses dois totais sem duplicar os 20 minutos. `app/docs/LEIS.md:113,117`, `app/docs/PROMPTS.md:14`, `app/ponto/calculador/pausa_janela.py:112-118`.

**B14 — Pausa batida cadastrada por duração**

- Trabalho real = 230 + 250 = 480.
- Previsto elegível para o teto = 540 − 60 = 480.
- 

[truncado em 20000 de 24789 caracteres]

## 31/12 07:23 · sessao 5b645bc3434b · - · - · origem=Ronald (tmux)

**F5-1 — DECIDIDO PELA LEI O271.** “Banco de horas segue como esta (sem lei; nao exportado)” (`app/docs/PROMPTS.md:1223`). A L-093 limita as pontas pelo déficit daquele dia (`app/docs/LEIS.md:113`). B16 deve entregar 30 minutos de atraso. A compensação de banco pertence à fatia 9. As cláusulas convencionais exigem acordo ou ajuste e não autorizam consumo automático do saldo (`app/docs/LEIS.md:963,1004,1066`).

**Abertura da fatia 5:** os totais estimados 175/180 e 194/200 deixam margens de 5 e 6 linhas, respectivamente [nao verificado]. Ainda é necessário fechar a entrada antecipada diurna, pois a pausa/janela publica trabalho anterior ao marco e a bateria conserva 540 trabalhados contra 520 de base (`app/ponto/calculador/pausa_janela.py:112-118`, `app/ponto/tests/test_o280_bateria_da_lei.py:6634`). É necessário passar a classificação do cadastro ao carregador (`app/ponto/management/commands/diff_calculador.py:77-82`, `app/ponto/calculador/dia_e_pares.py:71,99`). O juiz da escala certa já existe e usa vínculo e assinaturas por competência (`app/escala/services/escala_certa.py:19-51`).

**Contas conferidas:**

- B07: R = 231 + 210 = 441, teto 39, atraso 9. O mutante que duplica o par inteiro produz R = 672 e teto zero. Os 18 minutos alegados pelo estudo só ocorreriam se duplicasse exclusivamente o atraso (`app/docs/LEIS.md:113`).
- B09: R = 415, teto 65, atraso após parcial = 25 − 15 = 10, antecipada = 40 − 30 = 10. Crédito solto de 8 reduz atraso a 2 (`app/docs/PROMPTS.md:3031`, `app/ponto/services/credito_parcial.py:86-97`).
- B11: trabalho real 260 + 205 = 465, trabalho da rubrica 445, teto 480 − 465 = 15. Antecipada = 15 (`app/docs/LEIS.md:117`, `app/docs/PROMPTS.md:14`).
- B14: R = 230 + 250 = 480, previsto elegível 540 − 60 = 480, teto zero. Deve explicitar geradora compatível ou nula com vínculo vigente, ausência de feriado e pausa efetivamente descontada (`app/docs/CORTES.md:1221-1222`, `app/ponto/tests/test_teto_pausa_batida.py:476-572`).

**Saldo já registrado:** a questão da folga trabalhada no teto da L-093 permanece anotada em `app/docs/PROMPTS.md:4215` e `app/docs/BACKLOG.md:2976`. A diferença é teto zero ou 30 minutos. O dado histórico registra zero dias mistos em 950 examinados. Deve ser mencionada como dúvida anterior, fora da numeração das dez perguntas.

## 31/12 07:23 · sessao 73b07aba2f13 · - · - · origem=Ronald (tmux)

**F7-1 — DECIDIDO PELA LEI.** A volta dentro da tolerância conserva o adicional pelo marco previsto, aplicando-se a mesma tolerância ao realizado. B03 resulta em 360 minutos valorados, 360 noturnos e 411,428571 legais. As batidas físicas comprovam 355 minutos. `app/docs/PROMPTS.md:1205,2841,2846,3636`.

**F7-2 — PERGUNTA DE LEI.** O desconto por duração sai primeiro da base e do diurno. A HE ancora na cauda dos períodos, com transbordo reverso. Nenhuma dessas regras escolhe entre dois trechos diurnos disponíveis. A faixa admitida pelo oráculo permite declarar a incerteza, mas não fixa o valor da futura rubrica definitiva. B16 conserva 420 minutos noturnos e 480 legais, com HE noturna entre 0 e 60 minutos. Recomendo a primeira opção, condicionada à decisão do dono. `app/docs/CORTES.md:1069`, `app/docs/PROMPTS.md:344,1744,1754,3629`.

A combinação convencional usada em B16 exige cláusula cadastrada. A PR000573/2026 concede hora de 60 minutos junto à janela estrita, portanto não comprova a combinação sintética de redução mantida com prorrogação afastada. `app/docs/LEIS.md:85,990`, `app/docs/PROMPTS.md:1361`.

**F7-3 — CADASTRO OU AVISO.** A própria fila determina aviso ao ligar a cláusula e encaminhamento da pergunta somente nesse momento. O levantamento registrado encontrou zero pessoas nas quatro datas. B20 conserva 660 trabalhados e 420 noturnos, com a eventual dobra e sua parcela noturna indeterminadas. `app/docs/BACKLOG.md:3468`, `app/docs/LEIS.md:117,120`.

**Teto da fatia 7.** Recorte estimado em 140/176, retirando as 30 linhas de formação da cota de HE, entregues pela fatia 8. As regras 24–25 podem ser provadas com cotas sintéticas, mas o DIFF informa a ausência da cota real até a integração. A fatia inteira pede 170/176, sujeito à recontagem dos fatos já entregues pela 3 e 4 e das lacunas cadastrais. Recomendo o teto integral para cumprir o caso de origem pela porta real. Estimativas [nao verificado].

Os campos de trabalho, pausa, base e pontas já existem. Faltam a identidade estável da jornada, o consumo da prorrogação efetiva para a pausa por duração, a classificação completa da escala e a representação convencional da hora de 60 minutos fora da 12x36. `app/ponto/calculador/pausa_janela.py:15-17,112-138`, `app/ponto/calculador/dia_e_pares.py:14,41,49`, `app/ponto/calculador/cadastro.py:15,40,72,88-91`, `app/ponto/management/commands/diff_calculador.py:77-82`, `app/core/regua_cct.py:495-507`.

_2437 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
