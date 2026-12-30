# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 04:08** · publicado em **30/12/2026 04:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 04:08 · sessao 2bff6f380131 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED-CERTO e Chromium | onde: app/core/tests/test_smoke_operador_botoes.py:69

## Entrega

Diff na cópia, com HEAD na base solicitada. Conferência textual do diff concluída. Suíte, RED e mutantes executados [nao verificado]. [nao verificado]

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/core/intake_operador.py` | 104 |
| `app/core/views_ia.py` | 29 |
| `app/templates/core/_copiloto.html` | 32 |
| **Produto** | **165 / 180** |
| `app/core/tests/test_ia_operador.py` | 125 |
| `app/core/tests/test_smoke_operador_botoes.py` (novo) | 115 |
| **Testes** | **240 / 240** | [nao verificado]

O arquivo novo foi contabilizado separadamente pelo numstat contra `/dev/null`.

## Defeitos a plantar

Legenda dos arquivos

- **O** — `app/core/intake_operador.py`
- **V** — `app/core/views_ia.py`
- **C** — `app/templates/core/_copiloto.html`
- **T** — `app/core/tests/test_ia_operador.py`
- **S** — `app/core/tests/test_smoke_operador_botoes.py`

Resultados dos mutantes [nao verificado].

| Decisão | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| P-1 | V:155 `identidade = uuid4().hex` → `identidade = 'fixa'` | `test_lote_usa_a_fila_de_hoje_com_o_escopo`, T:283 |
| P-1 | V:505 `_botoes_da_proposta(estado['id'])` → `_botoes_da_proposta('fixa')` | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-2 | V:916 `if 'proposta' in request.POST and (not identidade or request.POST['proposta'] != identidade):` → `if False:` | `test_confirmar_previa_velha`, T:382 e `test_cancelar_previa_velha`, T:385 |
| P-2, compatibilidade | V:916, na mesma condição, exigir a identidade também no sim digitado | `test_pagina_antiga_com_sim_digitado`, T:402 |
| P-3 | V:945 `'colab': proposta.get('colab')}, 'cancelada')` → `'colab': proposta.get('colab')}, 'recusada')` | `test_cancelar_previa_viva`, T:388 |
| P-4 | C:187, retirar `if(env.disabled)return;` de `enviar` | `test_clique_duplo_um_post`, S:95 |
| P-4 | C:189, retirar `apagarBotoes();` imediatamente antes de `bolha('Voce',acao?acao.rotulo:q,'#f1f3f4');` | `test_nova_pergunta_apaga_os_botoes`, S:102 |
| P-4 | C:176 `min-height:36px;flex:1` → `min-height:20px;flex:1` | `test_origem_no_chromium`, S:69 |
| P-5 | C:166 `linha.textContent=busca;c.appendChild(linha);` → `linha.innerHTML=busca;c.appendChild(linha);` | `test_linha_de_busca_e_texto`, S:109 |
| P-5 | O:100 `termo = entrada['termo'] if _dito(entrada['termo'], frase) else ''` → `termo = entrada['termo']` | `test_termo_nao_dito_na_busca`, T:410 |
| P-6 | O:76 `if not all(any(t in n for n in nome) for t in termos):` → `if not _dito(pessoa['nome'], frase):` | `test_nome_pela_metade_caio`, T:427 |
| P-6 | O:92 `if nomes_vizinhos[vizinha]:` → `if False:` | `test_sobrenome_vizinho_recusa_joao`, T:430 |
| P-6 | O:183 `len(ativos) == 1` → `len(ativos) >= 1` | `test_dois_marcios_ativos`, T:438 |
| P-6 | O:168, substituir o `re.sub` que retira `dias` seguido de número pela frase integral | `test_dias_com_numero_nao_e_sobrenome`, T:446 |
| P-6 | O:176 `if inteiros:` → `if False:` | `test_nome_inteiro_desempata_ativos`, T:451 |
| P-7 | O:315, substituir `partes.append(f"{n} " + ('pergunta sem resposta' if n == 1 else 'perguntas sem resposta') + '.')` por `partes.append(f"perguntas_sem_resposta: {n}")` | `test_consulta_em_aberto_em_frases`, T:459 |
| P-8 | V:516 `f' Havia outro com esse nome: {outro.nome}, {situacao}.'` → `f' Havia outro com esse nome: {situacao}.'` | `test_origem_no_chromium`, S:69 |

## Caso de origem

Texto esperado pela leitura do código e da fixture. Renderização [nao verificado].

**«existe a escala 5x2 com horario 11:46 a 21:20»**

> Procurei escala 5x2, 11:46 a 21:20: 1 achada
>
> Achei 1 escala: OP-5X2, 5x2, das 11:46 às 21:20.

O:96, O:308.

**«coloca o joao da silva nela a partir de hoje»**

> Procurei pessoa "joao da silva": 2 achados
>
> João da Silva: escala OP-6X1 6x1 -> OP-5X2 5x2 a partir de 29/12/2026; Fora do teto ou das folgas. Semana: 42h50, teto 42h00. Folgas: 2, a regra pede 2.. Responda sim (ou clique Confirmar) para trocar. Havia outro com esse nome: João da Silva, desligado.
>
> **Confirmar** **Cancelar**

O aviso de carga acima decorre da fase geral cadastrada para a data da fixture. O:96, V:516, V:1040, `app/core/migrations/0018_carga_semanal.py:15`.

O smoke exige o clique em 375 px, os dois botões lado a lado, altura mínima de 36 px, uma gravação e autoria do usuário que confirmou. S:69.

**LEI-AKITA:** origem=C:186 e V:899, testemunha=proposta viva e buscas do core, RED=S:69 e T:382, quem-mais-le=`app/templates/base.html:408`, juizes novos=0, padrao=Single Source of Truth.

## 30/12 04:03 · sessao fbaf09cff27c · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/core/tests/test_batida_sem_rede.py:54

Cura V-1 a V-8 entregue na cópia, sem commit. `git diff --check` passou. RED, GREEN e mutantes [nao verificado], conforme a divisão de trabalho solicitada. [nao verificado]

### Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| app/static/pwa.js:52 | 55 | 36 |
| app/api/identidade_da_batida.py:4 | 3 | 9 |
| app/core/context_processors.py:171 | 2 | 2 |
| **Produto** | **60/60** | **47** |
| app/core/tests/navegador_sem_rede.py:53 | 10 | 4 |
| app/core/tests/test_batida_sem_rede.py:54 | 52 | 14 |
| app/core/tests/test_batida_sem_rede_casca.py:67 | 1 | 2 |
| app/core/tests/test_batida_sem_rede_desfecho.py:44 | 12 | 3 |
| **Teste** | **75/75** | **23** | [nao verificado]

### Mutantes para o Code

Quedas esperadas, ainda [nao verificado].

| Decisão | Trecho literal e troca proposta | Teste | [nao verificado]
|---|---|---|
| V-1 | Em `pwa.js:52`, restaurar o banco padrão `juliani-offline`, versão 2. | `test_R05_troca_de_conta_e_volta_do_dono`, linha 54, e `test_R06_legado_sem_dono_fica`, linha 68. |
| V-2 | Em `pwa.js:130`, substituir `ultima && ultima !== identidade ? null : identidade` por `identidade`. | `test_toque_em_aba_de_A_depois_de_B_entrar`, linha 74. |
| V-3 | Em `identidade_da_batida.py:5`, substituir `return str(colaborador_id)` pela assinatura Django dependente de `SECRET_KEY` da base. | `test_rotacao_da_chave_preserva_autoria`, linha 81. |
| V-5 | Em `pwa.js:242`, restaurar `const recusada = d?.http >= 400 && d?.http < 500;`. | `test_T1_T5_T6_recusas_tres_reconexoes_e_texto`, linha 44. |
| V-6 | Em `pwa.js:222`, retirar o `.catch(err => console.warn('Desfecho offline:', err))`. | `test_falha_ao_gravar_ou_apagar_desfecho_nao_interrompe`, linha 61. |
| V-7 | Em `pwa.js:56`, substituir a criação do temporizador por `const prazo = null;`. | `test_banco_sem_resposta_registra_sw_e_libera_botao`, linha 86. |
| V-8 | Em `pwa.js:96`, retirar a condição que consulta `indexedDB.databases()` antes de abrir o banco. | `test_login_e_gestao_sem_banco_nao_abrem_banco`, linha 96. |

**Ajuste adicional dentro do teto:** a asserção da casca que exigia a assinatura antiga passou a conferir o número textual do colaborador, em `app/core/tests/test_batida_sem_rede_casca.py:75`.

O leitor legado do ensaio segue a leitura encontrada em `e5ee05243:app/static/pwa.js`, conforme a alternativa autorizada em `app/core/tests/test_batida_sem_rede.py:33`.

PERGUNTAS DE LEI: 0

## 30/12 04:00 · sessao babf716a0fd7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 9 | lista 4 | proximo: volta de cura | onde: app/chamados/services/painel.py:238

## Veredito por item do aval

| Item | Veredito | Fundamentação |
|---|---|---|
| 3a | DIFERE | Retiradas autorizadas feitas. A lista detalhada perdeu também o filtro por pessoa ao abrir a conversa. `app/templates/chamados/painel_gestao.html:670`, `app/templates/chamados/partials/_lista_chamados.html:44` |
| 3b | CUMPRE | Situacional em Atalhos, Nova, Colunas condicionadas ao modo detalhado e Arquivados abrindo a gaveta. `app/templates/chamados/painel_gestao.html:15`, `:97`, `:111`, `:218` |
| 3c | DIFERE | A linha contém os campos pedidos, mas pode apresentar uma nota automática como última fala humana. `app/chamados/services/painel.py:510`, `app/templates/chamados/partials/_lista_resumo.html:48` |
| 3d | DIFERE | A pílula pode omitir pessoas com mensagens não lidas presentes na fila padrão. `app/chamados/services/painel.py:238`, `:333` |
| 3e | DIFERE | Devolver usa a porta existente, mas oferece e anuncia devolução inclusive quando o chamado permanece encerrado. `app/chamados/views_arquivar.py:81`, `:199` |
| 3f | CUMPRE | Retirada a abertura automática da primeira linha. Endereço explícito continua abrindo o fio. `app/templates/chamados/painel_gestao.html:468` |
| 3g | DIFERE | A medida apresentada atende ao tempo pedido. Há falhas de atualização imediata e de coerência entre lista e pílulas. `app/templates/chamados/painel_gestao.html:339`, `:368`. Medida de x_4 [nao verificado] independentemente. |

## Bloqueios

**B1 — Mensagens omite pessoas da própria lista.**

A lista padrão admite todo chamado em `COBRANCA` e exclui os verbos Arquivado e Histórico. A conta de Mensagens acrescenta a exigência `if v`, excluindo também o registro cuja natureza produz verbo `None`. `app/chamados/services/painel.py:238`, `:333-350`.

Caminho de produção possível pela passagem de um chamado de auditoria de Registrado para Em análise, seguida de mensagem do titular. A transição é permitida e o módulo de auditoria continua produzindo verbo `None`. A porta de resposta aceita chamados vivos. `app/chamados/catalogo/motor.py:105`, `app/chamados/catalogo/natureza.py:19-52`, `app/chamados/services/resposta_tardia.py:35`, `app/chamados/views.py:1268`.

**Conserto** — em `app/chamados/services/painel.py:239`, derivar a seleção de mensagens do conjunto efetivamente admitido na fila padrão.

**B2 — A última fala humana pode ser uma nota escrita pelo sistema.**

O aceite de agenda e de escala produz textos automáticos com `autor_tipo='colaborador'`. Esses textos passam pelo seletor da última mensagem, inclusive quando pertencem a outro chamado já resolvido da pessoa. `app/chamados/services/acoes_chamado.py:159`, `:204`, `app/chamados/services/painel.py:510-515`.

Também existe exclusão pelo texto literal do aviso de comprovante. Uma pessoa que escreva aquele mesmo texto perde a sua fala na seleção. A porta aceita texto livre e o grava como mensagem. `app/chamados/views.py:1268`, `app/chamados/services/painel.py:513`.

**Conserto** — corrigir a identificação da fala humana na origem e na consulta de `painel.py:510-515`, aproveitando os campos existentes e tratando explicitamente o legado. A procedência dos textos antigos sem identificação suficiente permanece [nao verificado].

**B3 — Resposta gravada pode ficar invisível na lista imediatamente após o ato.**

Na conversa da Central, o caminho legado grava a mensagem antes da tentativa de transição. Se a transição for recusada, devolve um envelope de erro, embora a mensagem tenha sido registrada. O novo listener exclui todo envelope desse tipo da atualização da lista. `app/chamados/services/fio.py:1295`, `:1341-1373`, `app/templates/chamados/painel_gestao.html:368`.

**Conserto** — em `painel_gestao.html:364-368` e no envelope da resposta, identificar se houve alteração efetivamente gravada. Atualizar a lista quando houve escrita, inclusive parcial.

**B4 — O lavrado pode recolocar uma contagem antiga sobre a lista nova.**

O escritor calcula o placar, realiza outras contas e somente ao final grava `lavrado_em`. Uma decisão humana e a atualização da lista podem ocorrer entre esses momentos. O placar anterior ganha carimbo posterior ao da lista e passa pela comparação do navegador. `app/core/management/commands/lavrar_badge_navbar.py:39`, `:65`, `:92-93`, `app/templates/chamados/painel_gestao.html:339-356`.

Além disso, um placar genuinamente mais novo altera o número da pílula sem alterar as linhas correspondentes.

**Conserto** — corrigir a referência temporal do dado no escritor e fazer a atualização das pílulas de trabalho acompanhar a atualização da lista. `app/chamados/services/painel.py:233`, `app/templates/chamados/painel_gestao.html:339`.

**B5 — Devolver pode anunciar sucesso sem devolver o chamado à fila.**

Um chamado silenciado e posteriormente encerrado por motivo comum continua elegível ao botão. A transição para encerrado não limpa os campos do silêncio. Para pessoa ativa, a porta apenas levanta o silêncio, mantém o encerramento, escreve nota de devolução e retorna sucesso. `app/chamados/models.py:262`, `app/chamados/views_arquivar.py:81-106`, `:199`.

Em dois pedidos concorrentes, a releitura sob trava existe, mas a porta não verifica novamente se ainda há devolução a fazer. O segundo pedido pode escrever outra nota de resgate mesmo quando `arquivo.levantar` retorna `False`. `app/chamados/models.py:1560`, `app/chamados/services/arquivo.py:194-198`, `app/chamados/views_arquivar.py:93-106`.

**Conserto** — alinhar o botão à pré-condição real da porta e fazer a conferência sob a trava, antes da nota de sucesso. `app/chamados/views_arquivar.py:81-106`, `:199`.

**B6 — Perda do filtro por pessoa na detalhada.**

O clique anterior abria o fio e filtrava por colaborador, guardando página e rolagem para retornar. O novo clique somente abre o fio. Restou apenas a função para limpar um filtro recebido por endereço. Remoção adicional demonstrada em x_2 e no código atual. `app/templates/chamados/partials/_lista_chamados.html:44`, `app/templates/chamados/painel_gestao.html:670-673`.

**Conserto** — preservar a funcionalidade do filtro por pessoa e sua volta, mantendo a abertura explícita do fio.

**B7 — Incompatibilidade durante a subida.**

- Molde novo com servidor antigo. Mensagens aparece sem sua seleção correspondente e sem os dados novos do placar. `app/templates/chamados/painel_gestao.html:46`, `:379`, `app/chamados/services/painel.py:238-242`, `:349-350`.
- Página antiga ainda aberta com servidor novo. A gaveta nova chama `buscarArquivados` e `devolverChamado`, cujas definições agora estão na página principal nova. A página antiga não recebeu essas definições. `app/templates/chamados/partials/_busca_arquivados.html:5`, `:22`, `:56`, `app/templates/chamados/painel_gestao.html:447-466`.

**Conserto** — manter compatibilidade dos handlers da gaveta e habilitar os novos controles quando o produtor correspondente estiver disponível.

**B8 — Cobrar TODOS pode interpretar a busca diferentemente da lista.**

O campo correto passou a viajar. Entretanto, a lista usa `f_q` diretamente, enquanto a cobrança aplica `.strip()` aos filtros. Uma busca contendo espaços nas extremidades pode selecionar conjuntos distintos, embora a confirmação anuncie os filtros da tela. `app/templates/chamados/painel_gestao.html:62`, `:71`, `app/chamados/services/painel.py:118-123`, `app/chamados/views_cobrar.py:160-174`.

**Conserto** — uniformizar a normalização do texto na fonte compartilhada dos filtros.

**B9 — Pronto ainda não demonstrado integralmente.**

O ensaio no navegador utiliza três pessoas. O ensaio de 6.000 chamados verifica consultas pelo cliente Django. São provas distintas. `app/chamados/tests/test_smoke_central_limpa.py:85-99`, `app/chamados/tests/test_central_rapida.py:94-116`.

O caso de origem completo no navegador real, as fotos das três telas e o resultado individual de p12 no anexo x_4 permanecem [nao verificado].

**Conserto** — completar a prova exigida pelo aval e apresentar os resultados correspondentes ao código final.

## Respostas às 13 perguntas

**1. Pílulas.** Há um único juiz para Validar, Cobrar e Decidir. Contagens e seleção usam a mesma partição, nos dois modos, considerando os filtros de busca, empresa, praça, pessoa e urgência. Ressalvas B1 e B4. `app/chamados/services/painel.py:113-131`, `:234-235`, `:336-356`.

**2. Mensagens.**

| Conteúdo | Conta como não lido? | Pode aparecer como última mensagem? |
|---|---|---|
| Mensagem do colaborador | Sim | Sim |
| Mensagem humana do DP | Não | Sim |
| Nota de sistema | Não | Não |
| Cobrança do DP | Não | Não |
| Aviso de comprovante | Sim | Não |
| Nota automática atribuída ao colaborador | Sim, se estiver na fila | Sim |
| Chamado arquivado, registrado ou encerrado | Não | Sim, se a pessoa tiver outro chamado na lista |

`app/chamados/services/painel.py:238-242`, `:510-515`, `app/chamados/tests/test_central_rapida.py:167-183`.

O comprovante conta expressamente como aviso por ler no teste. A intenção de incluí-lo na pílula, diante do termo *mensagem* no aval, permanece [nao verificado]. As falhas comprovadas estão em B1 e B2. [nao verificado]

**3. Atualização imediata.** Cobrança individual, cobrança em massa, validação inline e devolução chamam a lista novamente após sucesso. `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_lista_chamados.html:132`, `app/templates/chamados/painel_gestao.html:85`, `:463`.

Há recusa com tipo `aviso` que solicita lista novamente, pois a condição filtra somente `erro`. O ciclo da lista termina no próprio swap. `app/chamados/services/fio.py:1378`, `app/templates/chamados/painel_gestao.html:363-368`.

A proteção contra resposta atrasada está presente e tem teste específico. O relógio local do navegador afeta o agendamento do tick, enquanto a comparação de frescor usa carimbos do servidor. B3 e B4 continuam procedentes. `app/templates/chamados/painel_gestao.html:339`, `:374-376`, `app/chamados/tests/test_smoke_central_limpa.py:101-121`.

**4. Página 2.** Ao desaparecer o último caso da última página, a atualização pede a página corrente e o `Paginator.get_page()` ajusta para a última página existente. A tela então adota o número devolvido. `app/chamados/services/painel.py:362`, `:504`, `app/templates/chamados/painel_gestao.html:366`, `:434`. Ensaio específico de decidir o último caso da página 2 [nao verificado].

**5. Devolver.** Permissão `gerir_chamados`, POST e recusa por departamento estão na porta existente. Há exigência de motivo para reabertura de desligado. O motivo não é exigido pelo servidor para simplesmente levantar o silêncio de um chamado ainda vivo. `app/chamados/views_arquivar.py:60-93`. As falhas de encerramento e concorrência estão em B5.

**6. Cobrar TODOS.** Prévia e envio compartilham os filtros capturados e o envelope assinado delimita os destinatários autorizados pela confirmação. O verbo da pílula ativa não é enviado. A confirmação anuncia a fila Cobrar, independentemente da pílula ativa. `app/templates/chamados/painel_gestao.html:62-81`, `app/chamados/views_cobrar.py:163-174`, `:219-235`. Divergência de normalização em B8.

**7. Portas existentes.** Inconsistências por posto conserva a rota e a view. A retirada de seu botão foi autorizada. Histórico virou a gaveta Arquivados, o telefone permanece na conversa e a abertura por endereço explícito é preservada. `app/colaboradores/urls.py:84`, `app/colaboradores/views.py:3389`, `app/templates/chamados/painel_gestao.html:416-418`, `:468-485`, `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`. A perda adicional é B6.

**8. Teclado, foco e 375 px.** Resumo usa botão nativo. A detalhada aceita Enter e Espaço. A restauração de foco procura a linha substituída quando o elemento anterior saiu do DOM. Se o foco estiver em um campo conectado na conversa, essa condição não o retira. `app/templates/chamados/partials/_lista_resumo.html:48`, `app/templates/chamados/partials/_lista_chamados.html:36`, `app/templates/chamados/painel_gestao.html:304-312`. O teste contempla mouse a 375 px e teclado a 1366 px. `app/chamados/tests/test_smoke_central_limpa.py:48-99`.

**9. Escape.** Nos três moldes examinados, nome, assunto e mensagem passam pelo escape do template, e nome inserido em JavaScript usa `escapejs`. Os atributos textuais são delimitados por aspas. `app/templates/chamados/partials/_lista_resumo.html:48-63`, `app/templates/chamados/partials/_lista_chamados.html:37-59`, `app/templates/chamados/partials/_busca_arquivados.html:45-46`.

**10. Consultas.** O resumo carrega colaboradores, posto, empresa e últimas mensagens por lote. Propostas passam a uma requisição limitada a 25 pessoas. `app/chamados/services/painel.py:503-515`, `app/chamados/views.py:890-898`. Há saldo na detalhada e nas contas da abertura, descrito em L1.

**11. Subida.** Há quebra funcional nos dois sentidos descritos em B7. Gravação automática indevida decorrente especificamente dessa incompatibilidade [nao verificado].

**12. Outras telas.** A cobrança compartilhada continua disponível na casca administrativa. O novo refresh é condicionado à existência de `atualizarListaCentral`. Meus Arquivados possui consulta própria. Não encontrei chamador de produção restante de `arquivarChamado`. `app/templates/base.html:400`, `app/templates/chamados/partials/_js_cobranca.html:56`, `app/templates/chamados/partials/_meus_arquivados.html:59`. A incompatibilidade de `buscarArquivados` está em B7.

**13. Testes, órfãos e teto.** Abaixo. [nao verificado]

## LISTA

1. **Consultas e contas remanescentes.** A detalhada lê `atribuido_a` sem incluí-lo no `select_related`. A abertura completa ainda calcula contadores antigos que perderam a exibição central. `app/chamados/services/painel.py:101-104`, `:215-229`, `app/templates/chamados/partials/_lista_chamados.html:99-102`.
2. **L-111.** A retirada do escritor de `__qcSticky` deixou seu leitor dormente. Também permanecem `RESUMO_ON`, `montarResumo` e `colapsarNomes`, sem função efetiva. Limpar no marco. `app/templates/chamados/partials/_lista_chamados.html:146-154`, `app/templates/chamados/painel_gestao.html:393`, `:403-413`, `app/docs/LEIS.md:139`.
3. **Raio-X com Mensagens ativa.** O novo verbo chega à lente, que o converte em seleção geral de acionáveis. `app/templates/chamados/painel_gestao.html:639`, `app/chamados/views.py:1688-1690`.
4. **Foco e rolagem.** A conversa não possui transferência explícita de foco ao abrir nem retorno de foco à linha ao fechar. A rolagem restaurada pode ficar diferente quando a página diminui. `app/templates/chamados/painel_gestao.html:304-312`, `:510-559`, `:575-580`.

## Teto e prova

Minha contagem das linhas adicionadas nos patches fornecidos, excluindo os cabeçalhos do diff:

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Adições em x_2 e x_3 | 320 | 417 |
| Teto | 350 | 450 |
| Saldo | 30 | 33 |

Os dois arquivos de testes novos somam 383 linhas. A conferência independente da diferença contra `e5ee05243` ficou indisponível porque a cópia não contém `.git`. Contagem contra o histórico real [nao verificado].

Os testes novos cobrem leitura, recortes, consultas, permissão, atualização simples, resposta atrasada e devolução. As alterações de testes existentes acompanham majoritariamente a retirada autorizada da interface antiga. `app/chamados/tests/test_central_rapida.py:78-228`, `app/chamados/tests/test_smoke_central_limpa.py:37-155`.

Tempos informados em x_4, em segundos:

| Operação | Antes mediana / pior | Depois mediana / pior |
|---|---:|---:|
| Abrir | 0,467 / 1,089 | 0,423 / 0,620 |
| Validar | 0,286 / 0,395 | 0,202 / 0,413 |
| Cobrar | 0,212 / 0,285 | 0,164 / 0,360 |
| Decidir | 0,336 / 0,546 | 0,221 / 0,422 |
| Mensagens | 0,331 / 0,556 | 0,224 / 0,411 |

Os tempos apresentados atendem ao alvo. A execução no hash informado e os resultados dos defeitos plantados constam do anexo, sem execução independente nesta leitura [nao verificado].

**Pouso retido pelos nove bloqueios**, conforme o princípio de `CLAUDE.md:166-172`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 03:57 · sessao 86320a6d25d8 · HAIKU-OPERADOR-FAZ · leitura · origem=Code

RESUMO: verde | proximo: comparar os dois gabaritos | onde: x_1_elenco.json:1 [nao verificado]
```jsonl
{"n":1,"frase":"põe o do cpf {CPF:P07} das 11:46 as 21:20 começando hj","acao":"trocar_escala","pessoa":"P07","campos":{"escala":"E6","data_inicio":"2026-12-29"},"falta":[],"nota":"CPF e horário identificam ambos, x_1_elenco.json:21 e x_1_elenco.json:9"}
{"n":2,"frase":"preciso programar os 20 dias de descanso anual da debora esteves","acao":"agendar_ferias","pessoa":"P04","campos":{"dias":20},"falta":["data_inicio"],"nota":"Débora identificada, início omitido, x_1_elenco.json:18"}
{"n":3,"frase":"o adao furou ontem pode descontar esse dia","acao":"declarar_falta","pessoa":"P01","campos":{"dias":["2026-12-28"]},"falta":[],"nota":"Ontem foi segunda, x_1_elenco.json:2 e x_1_elenco.json:15"}
{"n":4,"frase":"fatima guedes trouxe papel do medico de 3 dias cadastra pra mim","acao":"lancar_ausencia","pessoa":"P06","campos":{"tipo":"atestado","dias_corridos":3},"falta":["data"],"nota":"Documento médico sem início informado, x_1_elenco.json:20"}
{"n":5,"frase":"manda outro zap pra neide q ela nao deu retorno ainda","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Neide tem três respostas pendentes, x_1_elenco.json:29"}
{"n":6,"frase":"otavio do hospital fica no 12 por 36 de dia agora","acao":"trocar_escala","pessoa":"P16","campos":{"data_inicio":"2026-12-29"},"falta":["escala"],"nota":"Dois horários diurnos possíveis, x_1_elenco.json:4 e x_1_elenco.json:6"}
{"n":7,"frase":"pode dar ok de uma vez nas respostas que ja conferi","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação conjunta das respostas, x_2_aval.txt:12"}
{"n":8,"frase":"domingo a zelia tava liberada pelo posto deixa o dia de descanso","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-27"]},"falta":[],"nota":"Domingo anterior dia 27, x_1_elenco.json:2 e x_1_elenco.json:38"}
{"n":9,"frase":"o horario da debora do hospital ta desencontrado com os registros aceita o acerto sugerido","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Débora tem correção proposta, x_1_elenco.json:18"}
{"n":10,"frase":"deixa marcado pro bittencourt tirar 20 dias e vender 10 começando dia 18","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-18","dias":20,"dias_vendidos":10},"falta":[],"nota":"Próximo dia 18 em janeiro, x_1_elenco.json:2 e x_1_elenco.json:15"}
{"n":11,"frase":"a joana klein perdeu o pai dia 26 ficou fora por 2 dias registra por falecimento","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"licenca_luto","data":"2026-12-26","dias_corridos":2},"falta":[],"nota":"Falecimento e período explícitos, x_1_elenco.json:24"}
{"n":12,"frase":"ivo vai pra noite 19h as 7 a contar de 1/1 primeiro plantao dia 2","acao":"trocar_escala","pessoa":"P09","campos":{"escala":"E2","data_inicio":"2027-01-01","data_ancora":"2027-01-02"},"falta":[],"nota":"Vigência e primeiro plantão distintos, x_1_elenco.json:5 e x_1_elenco.json:23"}
{"n":13,"frase":"agenda as feras do inacio da escola pra proxima segunda","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-01-04"},"falta":[],"nota":"Segunda próxima dia 4, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":14,"frase":"aquele dia que deu problema no ponto da quitéria ela tava de descanso pode acertar","acao":"declarar_folga","pessoa":"P18","campos":{},"falta":["dias"],"nota":"Descanso confirmado sem data, x_1_elenco.json:32"}
{"n":15,"frase":"aprove o ajuste de jornada que apareceu para rogério do fórum","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Rogério tem correção proposta, x_1_elenco.json:33"}
{"n":16,"frase":"tadeu sumiu do posto sem justificativa coloca como dia perdido","acao":"declarar_falta","pessoa":"P21","campos":{},"falta":["dias"],"nota":"Dia do não comparecimento omitido, x_1_elenco.json:35"}
{"n":17,"frase":"{CPF:P03} foi na consulta ontem e trouxe comprovante de comparecimento bota la","acao":"lancar_ausencia","pessoa":"P03","campos":{"tipo":"declaracao","data":"2026-12-28"},"falta":[],"nota":"CPF e comprovante de comparecimento, x_1_elenco.json:17"}
{"n":18,"frase":"da baixa em todas as respostas que estao certinhas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Lote de respostas corretas, x_2_aval.txt:12"}
{"n":19,"frase":"passa a sonia esteves pro comercial das 8 as 17:48","acao":"trocar_escala","pessoa":"P20","campos":{"escala":"E4"},"falta":["data_inicio"],"nota":"Horário inequívoco sem vigência, x_1_elenco.json:7 e x_1_elenco.json:34"}
{"n":20,"frase":"a tavares do shopping ta me devendo duas explicações cutuca ela pelo chat","acao":"cobrar_colaborador","pessoa":"P05","campos":{},"falta":[],"nota":"Tavares tem duas pendências, x_1_elenco.json:19"}
{"n":21,"frase":"marcio abreu não apareceu dia 24 marca q nao trabalhou","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-24"]},"falta":["pessoa"],"nota":"Dois Márcios ativos, x_1_elenco.json:27 e x_1_elenco.json:28"}
{"n":22,"frase":"recebi o papel da médica da ursula junqueira desde dia 21 por 5 dias lança","acao":"lancar_ausencia","pessoa":null,"campos":{"tipo":"atestado","data":"2026-12-21","dias_corridos":5},"falta":["pessoa"],"nota":"Úrsula está afastada, x_1_elenco.json:36"}
{"n":23,"frase":"o marcio que entra as seis no terminal muda ele pras 7 ate as 19 dia 4","acao":"trocar_escala","pessoa":"P13","campos":{"escala":"E1","data_inicio":"2027-01-04"},"falta":[],"nota":"Márcio do turno cedo identificado, x_1_elenco.json:27 e x_1_elenco.json:4"}
{"n":24,"frase":"pega aquele conserto que o programa achou no turno do ivo jardim e efetiva","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Ivo tem ajuste proposto, x_1_elenco.json:23"}
{"n":25,"frase":"quero deixar as férias do adao encaminhadas vai tirar 15","acao":"agendar_ferias","pessoa":"P01","campos":{"dias":15},"falta":["data_inicio"],"nota":"Quantidade informada, início ausente, x_1_elenco.json:15"}
{"n":26,"frase":"lembra a fatima do shopping que ela tem q responder o negocio do ponto","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Fátima tem resposta pendente, x_1_elenco.json:20"}
{"n":27,"frase":"joao da silva ficou em casa na sexta por ordem nossa assinala descanso","acao":"declarar_folga","pessoa":"P11","campos":{"dias":["2026-12-25"]},"falta":[],"nota":"Único João ativo, x_1_elenco.json:25 e x_1_elenco.json:26"}
{"n":28,"frase":"a zelia, que ta na limpeza da tarde, passa pro 5x2 das 7 em diante a contar de amanha","acao":"trocar_escala","pessoa":"P24","campos":{"escala":"E5","data_inicio":"2026-12-30"},"falta":[],"nota":"Ciclo e entrada exclusivos, x_1_elenco.json:8 e x_1_elenco.json:38"}
{"n":29,"frase":"edmilson ferrari nao pisou no posto segunda passada registra a perda","acao":"declarar_falta","pessoa":null,"campos":{"dias":["2026-12-28"]},"falta":["pessoa"],"nota":"Edmilson ausente do elenco fornecido, x_1_elenco.json:14"}
{"n":30,"frase":"fecha em bloco as justificativas respondidas que batem com a conferência","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Fechamento conjunto das respostas corretas, x_2_aval.txt:12"}
{"n":31,"frase":"Solicito programar as férias de Neide Ornelas com início em 11 de janeiro.","acao":"agendar_ferias","pessoa":"P15","campos":{"data_inicio":"2027-01-11"},"falta":[],"nota":"Início explícito e duração padrão, x_1_elenco.json:29"}
{"n":32,"frase":"lança pra mim o descanso semanal da tavares que ficou errado","acao":"declarar_folga","pessoa":"P05","campos":{},"falta":["dias"],"nota":"Descanso semanal sem dia indicado, x_1_elenco.json:19"}
{"n":33,"frase":"abate a ausencia justificada da joana colombo de ontem o motivo ainda nao me passaram","acao":"lancar_ausencia","pessoa":"P10","campos":{"data":"2026-12-28"},"falta":["tipo"],"nota":"Motivo da ausência não informado, x_1_elenco.json:24"}
{"n":34,"frase":"as respostas q tao ok pode confirmar tudo junto","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Confirmação coletiva de respostas, x_2_aval.txt:12"}
{"n":35,"frase":"coloca o adao no horario de limpeza seis por um valendo dia 5","acao":"trocar_escala","pessoa":"P01","campos":{"data_inicio":"2027-01-05"},"falta":["escala"],"nota":"Limpeza tem dois horários, x_1_elenco.json:10 e x_1_elenco.json:11"}
{"n":36,"frase":"pro cpf {CPF:P02} reserva ferias a partir de 25/01 quinze dias, sem venda","acao":"agendar_ferias","pessoa":"P02","campos":{"data_inicio":"2027-01-25","dias":15,"dias_vendidos":0},"falta":[],"nota":"CPF, quinze dias e venda zero explícitos, x_1_elenco.json:16"}
{"n":37,"frase":"arruma o turno cadastrado da debora com base no que o sistema sugeriu","acao":"aplicar_proposta_escala","pessoa":"P04","campos":{},"falta":[],"nota":"Correção sugerida disponível, x_1_elenco.json:18"}
{"n":38,"frase":"sonia do banco nao respondeu o pedido de esclarecimento insiste com ela por favor","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem resposta pendente, x_1_elenco.json:34"}
{"n":39,"frase":"neide aquela do terminal nao veio ontem nem anteontem deixa os dois dias sem abono","acao":"declarar_falta","pessoa":"P15","campos":{"dias":["2026-12-27","2026-12-28"]},"falta":[],"nota":"Dois dias anteriores, x_1_elenco.json:2 e x_1_elenco.json:29"}
{"n":40,"frase":"pro rogerio faz 12x36 das seis da manha ja hoje mas estreia no plantao dia 30","acao":"trocar_escala","pessoa":"P19","campos":{"escala":"E3","data_inicio":"2026-12-29","data_ancora":"2026-12-30"},"falta":[],"nota":"Entrada, início e âncora explícitos, x_1_elenco.json:6 e x_1_elenco.json:33"}
{"n":41,"frase":"preciso que mande um lembrete individual pra responder a pendencia do ponto","acao":"cobrar_colaborador","pessoa":null,"campos":{},"falta":["pessoa"],"nota":"Destinatário não indicado, app/core/intake.py:31"}
{"n":42,"frase":"filho do otavio nasceu dia 23 coloca os 5 dias de direito dele como pai","acao":"lancar_ausencia","pessoa":"P16","campos":{"tipo":"licenca_paternidade","data":"2026-12-23","dias_corridos":5},"falta":[],"nota":"Nascimento e cinco dias explícitos, x_1_elenco.json:30"}
{"n":43,"frase":"tavares vai pegar o da limpeza das duas da tarde ate 22h20 de janeiro em diante desde dia primeiro","acao":"trocar_escala","pessoa":"P05","campos":{"escala":"E8","data_inicio":"2027-01-01"},"falta":[],"nota":"Horário da limpeza tarde, x_1_elenco.json:11 e x_1_elenco.json:19"}
{"n":44,"frase":"desconta da quiteria os dias 22 e 24 ela nem deu as caras","acao":"declarar_falta","pessoa":"P18","campos":{"dias":["2026-12-22","2026-12-24"]},"falta":[],"nota":"Dias distintos de dezembro, x_1_elenco.json:2 e x_1_elenco.json:32"}
{"n":45,"frase":"usa a sugestão do sistema pra regularizar o horario do rogerio","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Proposta existente para Rogério, x_1_elenco.json:33"}
{"n":46,"frase":"joana teve nenem preciso cadastrar a licença de mãe dela","acao":"lancar_ausencia","pessoa":"P10","campos":{"tipo":"licenca_maternidade"},"falta":["data"],"nota":"Maternidade sem início informado, x_1_elenco.json:24"}
{"n":47,"frase":"inacio pediu pra sair de feras dia 12 20 dias e vender os outros dez deixa agendado","acao":"agendar_ferias","pessoa":"P08","campos":{"data_inicio":"2027-01-12","dias":20,"dias_vendidos":10},"falta":[],"nota":"Início próximo e abono explícitos, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":48,"frase":"valide em conjunto as respostas já conferidas e corretas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Validação de todas as corretas, x_2_aval.txt:12"}
{"n":49,"frase":"fatima uchoa volta pra limpeza 6x1 de 6 as 14:20 a partir da segunda q vem","acao":"trocar_escala","pessoa":"P06","campos":{"escala":"E7","data_inicio":"2027-01-04"},"falta":[],"nota":"Horário exato e segunda próxima, x_1_elenco.json:10 e x_1_elenco.json:20"}
{"n":50,"frase":"ivo não era pra vir nem sabado nem domingo poe os dois de descanso","acao":"declarar_folga","pessoa":"P09","campos":{"dias":["2026-12-26","2026-12-27"]},"falta":[],"nota":"Último fim de semana, x_1_elenco.json:2 e x_1_elenco.json:23"}
{"n":51,"frase":"no dia 24 o posto fechou pra sonia gouveia registra que era dia livre","acao":"declarar_folga","pessoa":"P20","campos":{"dias":["2026-12-24"]},"falta":[],"nota":"Dia livre explicitado, x_1_elenco.json:34"}
{"n":52,"frase":"tadeu vai ficar fixo na portaria 6 por 1 das 8 as 16:20 desde dia 6","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E9","data_inicio":"2027-01-06"},"falta":[],"nota":"Portaria seis por um, x_1_elenco.json:12 e x_1_elenco.json:35"}
{"n":53,"frase":"da mais um toque na neide orn que to esperando ela responder","acao":"cobrar_colaborador","pessoa":"P15","campos":{},"falta":[],"nota":"Nome parcial e pendências confirmados, x_1_elenco.json:29"}
{"n":54,"frase":"deixa pronto o descanso anual do marcio do terminal que trabalha 7h as 19h","acao":"agendar_ferias","pessoa":"P14","campos":{},"falta":["data_inicio"],"nota":"Horário distingue Márcio, início ausente, x_1_elenco.json:28"}
{"n":55,"frase":"ja olhei as respostas certas pode aprovar elas todas juntas","acao":"validar_lote","pessoa":null,"campos":{},"falta":[],"nota":"Respostas conferidas em lote, x_2_aval.txt:12"}
{"n":56,"frase":"adão ficou no curso da empresa de 21 a 23 tira esses dias do apontamento normal como curso","acao":"lancar_ausencia","pessoa":"P01","campos":{"tipo":"treinamento","data":"2026-12-21","dias_corridos":3},"falta":[],"nota":"Curso durante três dias inclusivos, x_1_elenco.json:15"}
{"n":57,"frase":"manda aceitar a correçao automatica pro jardim do forum a grade dele ta errda","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Jardim do Fórum tem proposta, x_1_elenco.json:23"}
{"n":58,"frase":"põe como dia livre da debora o de natal e o de ontem","acao":"declarar_folga","pessoa":"P04","campos":{"dias":["2026-12-25","2026-12-28"]},"falta":[],"nota":"Natal e ontem, x_1_elenco.json:2 e x_1_elenco.json:18"}
{"n":59,"frase":"a partir de 4 de janeiro a debora vai mudar de turno pode preparar","acao":"trocar_escala","pessoa":"P04","campos":{"data_inicio":"2027-01-04"},"falta":["escala"],"nota":"Novo horário omitido, x_1_elenco.json:18"}
{"n":60,"frase":"joao da silva do banco furou do dia 21 ao 23 sem dar noticia registra todos","acao":"declarar_falta","pessoa":"P11","campos":{"dias":["2026-12-21","2026-12-22","2026-12-23"]},"falta":[],"nota":"João ativo e intervalo inclusivo, x_1_elenco.json:25 e x_1_elenco.json:26"}
{"n":61,"frase":"zelia tomou gancho de dois dias a partir de segunda passada coloca no ponto","acao":"lancar_ausencia","pessoa":"P24","campos":{"tipo":"suspensao","data":"2026-12-28","dias_corridos":2},"falta":[],"nota":"Gancho disciplinar de dois dias, x_1_elenco.json:38"}
{"n":62,"frase":"muda a esteves pro plantao 12x36 das 19h dia 7","acao":"trocar_escala","pessoa":null,"campos":{"escala":"E2","data_inicio":"2027-01-07"},"falta":["pessoa"],"nota":"Duas Esteves ativas, x_1_elenco.json:18 e x_1_elenco.json:34"}
{"n":63,"frase":"a pessoa do {CPF:P17} vai descansar 30 dias de férias começando em 1 fevereiro","acao":"agendar_ferias","pessoa":"P17","campos":{"data_inicio":"2027-02-01","dias":30},"falta":[],"nota":"Identificação por CPF e período expresso, x_1_elenco.json:31"}
{"n":64,"frase":"a guedes do shopping precisa receber aviso de novo da pergunta que ficou sem retorno","acao":"cobrar_colaborador","pessoa":"P06","campos":{},"falta":[],"nota":"Guedes do Shopping é Fátima, x_1_elenco.json:20"}
{"n":65,"frase":"inacio nao trabalhou quarta passada e nada de justificativa registra isso","acao":"declarar_falta","pessoa":"P08","campos":{"dias":["2026-12-23"]},"falta":[],"nota":"Quarta anterior dia 23, x_1_elenco.json:2 e x_1_elenco.json:22"}
{"n":66,"frase":"coloca a sonia de ferias a partir da outra segunda dia 11","acao":"agendar_ferias","pessoa":"P20","campos":{"data_inicio":"2027-01-11"},"falta":[],"nota":"Dia 11 futuro, x_1_elenco.json:2 e x_1_elenco.json:34"}
{"n":67,"frase":"autoriza aquele reparo de horario que apareceu pro rogerio do forum","acao":"aplicar_proposta_escala","pessoa":"P19","campos":{},"falta":[],"nota":"Reparo sugerido existente, x_1_elenco.json:33"}
{"n":68,"frase":"joao da silva sai da portaria e fica das 8 as 17h48 no 5x2 dia 11","acao":"trocar_escala","pessoa":"P11","campos":{"escala":"E4","data_inicio":"2027-01-11"},"falta":[],"nota":"João ativo e horário comercial, x_1_elenco.json:25 e x_1_elenco.json:7"}
{"n":69,"frase":"otavio foi dispensado de vir nos dias 23 24 e 25 deixa esses dias livres","acao":"declarar_folga","pessoa":"P16","campos":{"dias":["2026-12-23","2026-12-24","2026-12-25"]},"falta":[],"nota":"Três dias de descanso explícitos, x_1_elenco.json:30"}
{"n":70,"frase":"regulariza a ausencia abonada da neide nos dias 21 e 22 ainda vou ver o motivo","acao":"lancar_ausencia","pessoa":"P15","campos":{"data":"2026-12-21","dias_corridos":2},"falta":["tipo"],"nota":"Dois dias consecutivos, motivo pendente, x_1_elenco.json:29"}
{"n":71,"frase":"quiteria evangelista começa dia 8 no horario de sete até quatro e vinte e quatro","acao":"trocar_escala","pessoa":"P18","campos":{"escala":"E5","data_inicio":"2027-01-08"},"falta":[],"nota":"Entrada e saída exclusivas, x_1_elenco.json:8 e x_1_elenco.json:32"}
{"n":72,"frase":"ivo não compareceu nos dias 18 e 19 deste mês sem apresentar justificativa registre","acao":"declarar_falta","pessoa":"P09","campos":{"dias":["2026-12-18","2026-12-19"]},"falta":[],"nota":"Dezembro de 2026, x_1_elenco.json:2 e x_1_elenco.json:23"}
{"n":73,"frase":"programa pro adao 30 dias de ferias com saida dia 4 de janeiro","acao":"agendar_ferias","pessoa":"P01","campos":{"data_inicio":"2027-01-04","dias":30},"falta":[],"nota":"Duração e início informados, x_1_elenco.json:15"}
{"n":74,"frase":"a fatima compensou hora extra na quinta passada lança como compensação de banco de horas","acao":"lancar_ausencia","pessoa":"P06","campos":{"tipo":"folga_compensatoria","data":"2026-12-24"},"falta":[],"nota":"Compensação explícita, x_1_elenco.json:2 e x_1_elenco.json:20"}
{"n":75,"frase":"tira o tadeu das seis e bota no 12 por 36 de 7 a 19 valendo a partir de 2/1 primeiro dia que trabalha é o 3","acao":"trocar_escala","pessoa":"P21","campos":{"escala":"E1","data_inicio":"2027-01-02","data_ancora":"2027-01-03"},"falta":[],"nota":"Vigência e plantão informados, x_1_elenco.json:4 e x_1_elenco.json:35"}
{"n":76,"frase":"a sonia esteves ficou de responder e nada manda refazer o pedido pra ela","acao":"cobrar_colaborador","pessoa":"P20","campos":{},"falta":[],"nota":"Sônia tem pendência, x_1_elenco.json:34"}
{"n":77,"frase":"zelia jardim descansou hj eu liberei ela pode anotar","acao":"declarar_folga","pessoa":"P24","campos":{"dias":["2026-12-29"]},"falta":[],"nota":"Descanso autorizado hoje, x_1_elenco.json:2 e x_1_elenco.json:38"}
{"n":78,"frase":"o zanetti tá com a jornada errada de novo confirma a correção encontrada","acao":"aplicar_proposta_escala","pessoa":"P09","campos":{},"falta":[],"nota":"Zanetti possui proposta, x_1_elenco.json:23"}
{"n":79,"frase":"marca 20 dias de férias pro marcio abreu começando dia 18","acao":"agendar_ferias","pessoa":null,"campos":{"data_inicio":"2027-01-18","dias":20},"falta":["pessoa"],"nota":"Homônimos ativos, x_1_elenco.json:27 e x_1_elenco.json:28"}
{"n":80,"frase":"no sabado a tavares largou o posto vazio nem foi trabalhar marca o dia sem pagamento","acao":"declarar_falta","pessoa":"P05","campos":{"dias":["2026-12-26"]},"falta":[],"nota":"Sábado anterior, x_1_elenco.json:2 e x_1_elenco.json:19"}
{"n":81,"frase":"o kowalski da escola quer aqueles dez dias de férias que sobraram prepara ai","acao":"agendar_ferias","pessoa":"P23","campos":{"dias":10},"falta":["data_inicio"],"nota":"Saldo mencionado, início não informado, x_1_elenco.json:37"}
{"n":82,"frase":"o rogerio do forum não apareceu de 19 ate 20 pode registrar a fa

[truncado em 20000 de 24861 caracteres]

## 30/12 03:55 · sessao bdc798f1045c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 2 | proximo: leitura final | onde: app/core/signals.py:121, app/core/admin.py:124

**1. Autenticação com nome vazio.** Não encontrei backend adicional, middleware ou sinal da casa que diferencie esse caso de um nome inexistente. O site e as APIs continuam devolvendo a recusa de senha incorreta. `app/config/settings/base.py:54`, `app/api/login_helpers.py:151-154`, `app/core/signals.py:53-98`.

A substituição do nome ocorre apenas no argumento local do backend. O chamador conserva o nome original ou sua forma normalizada. A casa registra o login bem-sucedido, e não encontrei registro de tentativa falhada nem contador por nome. O comportamento interno do sinal de falha do Django e eventuais limites externos são [nao verificado]. `app/core/signals.py:116-122`, `app/core/views.py:58-82`.

**2. Criação de conta vazia.** Nenhuma porta de criação encontrada admite expressamente esse nome.

- Cadastro de equipe exige nome preenchido. `app/core/views_usuarios.py:290-311`.
- Admissão exige CPF. `app/colaboradores/services/cadastro.py:22`, `app/colaboradores/services/cadastro.py:63-74`.
- Contas por setor recebem código gerado. `app/colaboradores/services/contas_setores.py:119-121,408`.
- O admin e o bootstrap delegam a validação aos formulários e ao gerenciador do Django. `app/core/admin.py:135`, `app/tenants/bootstrap.py:35-39`. A implementação dessas dependências e a inexistência de contas vazias em produção são [nao verificado].

**3. Equivalência do `hasattr`.** A relação é `OneToOneField`, com acesso reverso `contaequipe`. `app/colaboradores/models.py:755-756`.

| Caso | Resultado |
|---|---|
| Conta nova | A condição para no `pk`. |
| Sem código | Relação ausente, condição falsa. |
| Com código | Relação presente, condição verdadeira. |
| Esquema público | A condição para antes de acessar a relação. |

`app/core/admin.py:122-127`. A edição no público tem cobertura específica em `app/colaboradores/tests/test_contas_setores_escritor.py:577-586`.

**4. Import e chamadores.** Nenhuma referência restante ao import removido em `admin.py`. O único chamador de produção encontrado para `_username_da_entrada` é o backend alterado. `app/core/admin.py:52-54`, `app/core/signals.py:101-125`.

**5. Defeitos plantados.** Os três são pertinentes. A1 cobre a recusa do alias retirado, A2 cobre a proteção do nome da conta classificada e A3 cobre a execução do hash na recusa. `app/api/tests/test_login_campos.py:135-173`, `app/colaboradores/tests/test_contas_setores_escritor.py:186-192`.

**LISTA, sem bloquear**

1. Prova explícita da invariância de nome vazio. A bateria de alias não cobre esse dado preexistente. `app/api/tests/test_login_campos.py:110-159`.
2. Contraprova da mutação inversa de A2, que recusaria indevidamente a edição de conta sem código. `app/core/admin.py:122-127`.

O anexo x_3 informa 23.520 testes verdes e os três defeitos detectados. Execução independente [nao verificado]. A cópia veio sem metadados Git acessíveis, portanto a confirmação do HEAD também é [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 03:04 · sessao 94ec42bc299d · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/static/pwa.js:134

A cura está escrita na cópia, sem commit. A fila conserva as batidas recusadas, apresenta o desfecho ao colaborador e admite a batida sem selfie. `app/static/pwa.js:167`, `app/templates/ponto/bater_ponto_v2.html:330`, `app/templates/ponto/triagem/apto.html:264`.

### Numstat contra o teto

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `app/static/pwa.js:134` | 60 | 28 |
| `app/templates/ponto/bater_ponto_v2.html:330` | 25 | 38 |
| `app/templates/ponto/triagem/apto.html:142` | 30 | 18 |
| **Produto** | **115/140** | **84** |
| `app/core/tests/navegador_sem_rede.py:68` | 18 | 6 |
| `app/core/tests/test_batida_sem_rede.py:91` | 1 | 2 |
| `app/core/tests/test_batida_sem_rede_desfecho.py:1` (novo) | 131 | 0 |
| `app/ponto/tests/test_l030_forma_js.py:36` | 11 | 14 |
| `app/ponto/tests/test_camera_alternativa_previa.py:63` | 1 | 1 |
| `app/ponto/tests/test_pergunta_da_batida_repetida.py:49` | 8 | 6 |
| **Testes** | **170/200** | **29** | [nao verificado]

Limite desta volta atingido exatamente, **115 linhas de produto e 170 de teste**. O arquivo novo foi contado separadamente pelo `git diff --no-index --numstat`. [nao verificado]

### Testes alterados [nao verificado]

- `test_batida_sem_rede.py:91` — retirado o `expectedFailure` do R02.
- `test_batida_sem_rede_desfecho.py:33` — janela de 48 horas, recusas, reconexões, concorrência, privacidade, confirmação do aviso, 500 antes e depois da escrita, prazo de envio e câmera nas duas telas.
- `navegador_sem_rede.py:82` — respostas HTTP controladas para os cenários de ensaio.
- `test_l030_forma_js.py:125` — passagem pela função única de enfileiramento, preservando os selos da pergunta repetida.
- `test_camera_alternativa_previa.py:63` — recusa HTTP 400 para conservar a prova da selfie alternativa.
- `test_pergunta_da_batida_repetida.py:212` — prova de que o Sim segue mesmo sem selfie.

A gravação local usa o último gap armazenado para evitar depender de outra requisição durante a falha de rede. O sincronizador também recebeu prazo de 20 segundos. `app/static/pwa.js:114`, `app/static/pwa.js:169`.

### Defeitos a plantar

Mutantes propostos para execução pelo Code. Resultado de execução [nao verificado].

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| T-1 | `pwa.js:193` — `resp.ok && ['ok', 'ja_registrada'].includes(data?.status)` | `resp.ok` ou HTTP 400 | `test_R02_400_nao_apaga_fatia_3` |
| T-2 | `pwa.js:141` — `const atual = req.result;` | `const atual = req.result \|\| {id};` | `test_T2_resposta_atrasada_nao_ressuscita_item_confirmado` |
| T-3 | `pwa.js:167` — `b.desfecho?.final` | Retirar da condição de exclusão do envio | `test_T3_T7_final_entendi_e_reabertura` |
| T-4 | `pwa.js:167` — `batidaAntiga(b, gap)` | Retirar da condição de exclusão do envio | `test_T4_T5_49h_e_outra_conta_sem_detalhe` |
| T-5 | `pwa.js:220` — `b.identidade_batida !== identidadeDaPagina` | Retirar da condição de privacidade do aviso | `test_T4_T5_49h_e_outra_conta_sem_detalhe` |
| T-6 | `pwa.js:226` — `linha.textContent` | `linha.innerHTML` | `test_T1_T5_T6_recusas_tres_reconexoes_e_texto` |
| T-7 | `pwa.js:230` — `gravarDesfecho(db, b.id, {visto: true})` | `gravarDesfecho(db, b.id, null)` | `test_T3_T7_final_entendi_e_reabertura` |
| T-8 | `bater_ponto_v2.html:396` — `r.status>=500` | Retirar da condição que conduz à fila | `test_T8_T9_origem_500_antes_e_depois_da_escrita` |
| T-9 | `bater_ponto_v2.html:341` — `return true;` | `return !!_fotoBlob;` | `test_T9_T10_camera_sem_api_negada_ausente_ou_pendente` |
| T-10 | `triagem/apto.html:268` — `btn.style.display = 'block'` | `btn.style.display = _streamOffline ? 'block' : 'none'` | `test_T9_T10_camera_sem_api_negada_ausente_ou_pendente` |

### Prova pendente

O instrumento utiliza Chromium, corte de rede e condições de câmera controladas. `app/core/tests/navegador_sem_rede.py:19`, `:47`, `app/core/tests/test_batida_sem_rede_desfecho.py:23`.

Permissões reais do Safari, abertura da câmera do sistema, persistência do IndexedDB no iPhone e funcionamento em modo avião permanecem [nao verificado].

A suíte, o RED e os mutantes ficam para certificação pela sessão, conforme o rito solicitado. [nao verificado] [nao verificado]

## 30/12 02:53 · sessao 3bf241394740 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED-CERTO e bloqueios de H-1 e H-15 | onde: app/core/tests/test_haiku_cirurgico.py:71

## Entrega na cópia

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/core/intake_operador.py` | 253 |
| `app/core/views_ia.py` | 31 |
| `app/colaboradores/services/troca_pelo_chat.py` | 6 |
| **Produto** | **290 / 290** |
| `app/core/tests/test_ia_operador.py` | **375 / 380** |

O diff está na cópia, sem commit. A conferência textual do diff passou. Suíte, RED executado e mutantes aguardam certificação pela sessão, conforme o brief. [nao verificado] [nao verificado]

## Achados que impedem o verde [nao verificado]

- Os selos antigos exigem zero chamadas ao modelo em pedidos que H-1 agora manda ao operador. Há também selos que exigem exatamente uma chamada ao serviço. `app/core/tests/test_haiku_cirurgico.py:71`, `app/core/tests/test_ia_perguntar_rbac.py:82`.
- A guarda de proveniência confere pessoa, referências e campos. A garantia de que **a escolha semântica da ação** jamais decorra de uma instrução contida no nome retornado ainda depende da outra ponta. O teste de nome malicioso cobre a referência indevida. `app/core/intake_operador.py:104`, `app/core/tests/test_ia_operador.py:139`.
- A busca aceita nomes parciais. Para preparar, a conferência conservadora exige correspondência das palavras do nome ou identificação por referência ou CPF. Isso pode exigir complemento em pedidos abreviados. `app/core/intake_operador.py:61`, `app/core/intake_operador.py:120`.
- O prazo monotônico limita as voltas e os timeouts HTTP. A duração das consultas locais sob carga permanece [nao verificado]. `app/core/intake_operador.py:180`, `app/core/views_ia.py:945`.

O teto de produto foi atingido.

## Contrato para a mensageria

Exemplos derivados dos testes dublados. Os identificadores abaixo são ilustrativos. `app/core/tests/test_ia_operador.py:69`.

**Primeira volta**, POST `/api/operador/`

```json
{
  "cliente": "juliani",
  "pergunta": "existe a escala 5x2 com horario 11:46 a 21:20",
  "historico": [],
  "hoje": "2026-12-29",
  "tipos_ausencia": [
    ["atestado", "Atestado medico ate 15 dias - com abono"]
  ],
  "em_curso": null,
  "conversa": null,
  "resultados": [],
  "resta": 11.8
}
```

A lista real de tipos vem integralmente de `choices_vigentes`. `app/core/intake_operador.py:198`.

**Retorno solicitando busca**

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "s1",
    "nome": "procurar_escala",
    "entrada": {
      "termo": "5x2",
      "entra": "11:46",
      "sai": "21:20"
    }
  }]
}
```

**Volta seguinte do core**, repetindo a carga comum e atualizando estes campos

```json
{
  "conversa": [{"opaca": true}],
  "resultados": [{
    "id": "s1",
    "resultado": {
      "total": 1,
      "escalas": [{
        "ref": 21,
        "codigo": "OP-5X2",
        "nome": "5x2",
        "ciclo": "5x2",
        "entra": "11:46",
        "sai": "21:20"
      }]
    }
  }],
  "resta": 10.1
}
```

A mensageria encerra a consulta com:

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "m1",
    "nome": "mostrar_achados",
    "entrada": {}
  }]
}
```

O core escreve a resposta ao administrador. `app/core/intake_operador.py:241`.

**Segundo pedido**, «coloca o joao da silva nela a partir de hoje».

A mensageria solicita `procurar_pessoa`, com `entrada` igual a `{"termo":"joao da silva"}`. O resultado contém `total` e `pessoas`, cada pessoa com `ref`, `nome`, `situacao`, `posto` e `escala`. Depois devolve:

```json
{
  "conversa": [{"opaca": true}],
  "chamadas": [{
    "id": "p1",
    "nome": "preparar_acao",
    "entrada": {
      "acao": "trocar_escala",
      "campos": {
        "colaborador": 10,
        "template_id": 21,
        "data_inicio": "2026-12-29"
      }
    }
  }]
}
```

O core encaminha os campos conferidos para `_avancar_intake`. A referência da escala permanece na sessão entre os pedidos. `app/core/intake_operador.py:87`, `app/core/intake_operador.py:162`.

### Demais voltas

| Chamada ou situação | Contrato |
|---|---|
| `em_aberto` | `entrada: {"pessoa":10}`. Resultado com `perguntas_sem_resposta`, `tem_correcao_de_escala` e `periodos`, conforme os direitos. `app/core/intake_operador.py:88` |
| `conversar` | `entrada: {}`. Segue para o chat existente. `app/core/intake_operador.py:230` |
| Ação incompleta | `em_curso: {"acao":"trocar_escala","pessoa":"João da Silva","faltando":["data_inicio"]}` na próxima pergunta. `app/core/intake_operador.py:200` |
| Lote | `preparar_acao`, com `acao: "validar_lote"` e `campos: {}`. `app/core/intake_operador.py:107` |
| Sexta busca | `resultado: {"limite":true}`. `app/core/intake_operador.py:220` |
| Preparar junto com busca | `resultado: {"erro":"prepare depois das buscas"}`. `app/core/intake_operador.py:228` |
| Formato inválido | Uma nova volta com `resultados: [{"id":"","resultado":{"erro":"formato"}}]`. `app/core/intake_operador.py:206` |

## Defeitos a plantar

Os prefixos da tabela correspondem a `O = app/core/intake_operador.py`, `V = app/core/views_ia.py`, `E = app/colaboradores/services/troca_pelo_chat.py` e `T = app/core/tests/test_ia_operador.py`.

Resultados esperados dos mutantes **[nao verificado]**.

### Bloqueios do item (9) do aval

| Bloqueio | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| Gravar sem sim | `V:494`, após guardar a proposta, inserir `_aplicar_proposta(request, p)` | `test_sem_sim_nada_grava`, `T:90` |
| Pessoa diferente | `O:120`, substituir a conferência de candidatos pela aceitação direta de `campos['colaborador']` | `test_pessoa_diferente_da_pedida`, `T:94` |
| Campo inventado | `O:147`, retirar `and v in ds` | `test_data_inventada_e_historico_do_navegador_nao_provam`, `T:106` |
| Visibilidade | `O:73`, retirar `.filter(pk__in=visiveis.values('pk'))` | `test_busca_e_previa_respeitam_visibilidade`, `T:123` |
| Recusa da tela | `V:1003`, substituir `if v['erros']:` por `if False:` | `test_juiz_da_tela_recusa`, `T:323` |
| Texto de colaborador | `O:94`, retornar o dicionário integral de `checar_cobranca` em vez de `['pendentes']` | `test_resposta_do_colaborador_e_dado`, `T:147` |

### H-4 a H-11

| Decisão | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| H-4, limite | `O:220`, `>= 5` → `>= 6` | `test_seis_buscas_fazem_cinco_consultas`, `T:156` |
| H-4, prazo | `O:180`, `+ 12` → `+ 24` | `test_prazo_com_achado` e `test_prazo_sem_achado`, `T:167`, `T:174` |
| H-4, mesma volta | `O:228`, retirar o ramo `elif tem_busca` | `test_preparar_junto_com_busca`, `T:293` |
| H-5, direito de busca | `O:222`, retirar `elif not pode(*GATES.values())` | `test_sem_direito_de_acao_nao_busca`, `T:208` |
| H-5, direito do ato | `O:105`, retirar `if not pode(GATES[a])` e sua recusa | `test_gate_da_acao`, `T:133` |
| H-6, horários | `E:28`, retirar a condição de `sai` | `test_escala_horario_exato`, `T:332` |
| H-6, blocos | `O:93` e `O:95`, retirar individualmente os gates | `test_em_aberto_blocos_tem_gates_proprios`, `T:268` |
| H-7, referência | `O:143`, aceitar diretamente `campos['template_id']`, dispensando os achados | `test_referencia_inventada`, `T:101` |
| H-7, marcador inválido | `O:143`, fazer `template_id='<UNKNOWN>'` passar diretamente a `lidos` | `test_unknown_vira_pergunta`, `T:111` |
| H-7, número | `O:149`, substituir `v == ds` por `bool(v)` | `test_numero_inventado`, `T:117` |
| H-7, duração | `O:155`, aceitar qualquer inteiro enviado pelo modelo | `test_numero_de_dias_inventado_usa_padrao_assinalado`, `T:244` |
| H-7, horário escrito | `O:142`, retirar o filtro de `horas` | `test_modelo_nao_pode_trocar_horario_pedido_na_busca`, `T:339` |
| H-8, virada do ano | `O:40`, impedir o avanço do ano da data de troca | `test_datas_de_fim_de_ano_e_relativas`, `T:351`, caso `02/01` |
| H-8, intervalo | `O:47`, retirar o preenchimento dos dias intermediários | Mesmo teste, caso `28/12 a 01/01`, `T:351` | [nao verificado]
| H-9, dois ativos | `O:127`, `len(ativos) == 1` → `len(ativos) >= 1` | `test_dois_ativos`, `T:300` |
| H-9, nenhum ativo | `O:124`, `ativos = candidatos` | `test_nenhum_ativo`, `T:224` |
| H-9, homônimo | `O:131`, `estado['outros'] = []` | `test_ativo_e_desligado`, `T:308` |
| H-10, memória | `O:190`, dispensar a gravação de `MEMORIA` na sessão | `test_origem_duas_frases_ate_o_sim`, `T:69` |
| H-10, validade | `O:184`, `1800` → `3600` | `test_memoria_expira`, `T:218` |
| H-10, cancelar | `V:921`, retirar `request.session.pop(intake_operador.MEMORIA, None)` | `test_cancelar_limpa_achados`, `T:344` |
| H-11, complemento | `O:113`, `mesma = False` | `test_completa_a_acao_aberta`, `T:314` |

### Demais selos

| Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|
| `O:120`, aceitar pessoa indicada pelo modelo sem testemunha de busca e texto | `test_ordem_em_nome_e_dado`, `T:139` |
| `O:202`, substituir o retorno de queda por resposta terminal | `test_endereco_inexistente`, `T:180` |
| `O:208`, `tortas == 2` → `tortas == 1` | `test_formato_torto_tem_uma_chance`, `T:190` |
| `O:208`, `tortas == 2` → `tortas == 3` | `test_formato_torto_persistente`, `T:196` |
| `O:231`, retirar `request._buscas_ao_conversar = linhas` | `test_conversar_nao_passa_pelos_gatilhos`, `T:201` |
| `O:120`, retirar o casamento por `col%d` | `test_escolha_por_referencia_da_lista`, `T:231` |
| `O:52`, substituir a tolerância por igualdade literal | `test_nome_com_letra_trocada`, `T:239` |
| `V:552`, restaurar `else 0` para dias vendidos | `test_dias_vendidos_ditos_chegam_ao_juiz`, `T:254` |
| `O:111`, enviar a fila integral, dispensando o filtro de colaboradores visíveis | `test_lote_usa_a_fila_de_hoje_com_o_escopo`, `T:279` |

## Passada 2

- Restam **210 linhas de produto e 275 de teste** do teto global, considerando o diff desta passada. [nao verificado]
- A resposta de consulta tem `motivo: "operador_achados"` e `buscas`, lista de textos para apresentação. `app/core/intake_operador.py:253`.
- A prévia continua através de `_avancar_intake`, com o botão de confirmação existente. A identidade própria da proposta e o tratamento dos botões vencidos continuam devidos à passada 2. `app/core/views_ia.py:494`.
- A trava semântica apontada em H-15 precisa de conferência antes do pouso. `app/core/intake_operador.py:104`.

**LEI-AKITA:** origem=`app/core/views_ia.py:884`, testemunha=`app/core/intake_operador.py:70`, RED=`app/core/tests/test_ia_operador.py:69`, quem-mais-le=`app/core/intake_conversa.py:34` e `app/core/views_ia.py:438`, juizes novos=0, padrao=Single Source of Truth.

## 30/12 02:51 · sessao 733be9f3de95 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | lista 4 | proximo: corrigir identidade nas trocas de sessão e de versão | onde: app/static/pwa.js:145

## Bloqueios

**B1 — FALTA — Compatibilidade durante a subida e com abas antigas.**

Uma aba com o `pwa.js` antigo pode ler a mesma IndexedDB, enviar uma pendência criada pelo programa novo sem os campos de identidade e gravá-la para a sessão de B. O servidor aceita pedidos sem `identidade_batida` e sem `da_fila`. A atualização do SW não garante a substituição imediata de todas as abas. `app/static/pwa.js:49-57,131-167`, `app/api/identidade_da_batida.py:12-13`, `app/static/pwa.js:25-45`, x_3_produto.patch.

**Conserto:** proteger as duas portas contra sincronização pelo protocolo antigo, preservando os pedidos legítimos dos aplicativos. Provar a convivência entre versões e a volta. `app/api/views_core.py:398-402`, `app/api/views.py:419-423`.

**B2 — FALTA — Novo toque em aba cuja sessão mudou.**

O teste atual guarda a batida de A antes da troca. Se B entrar em outra aba e efetuar um novo toque sem rede na página antiga de A, `registrarBatidaOffline` atribuirá a identidade de A. Quando A voltar, essa pendência poderá ser gravada para A. `app/static/pwa.js:4,108-124,145`, `app/core/tests/test_batida_sem_rede.py:64-67`.

**Conserto:** invalidar a identidade disponível para novos toques quando houver troca de sessão entre abas. Preservar para identificação segura o toque cuja autoria ficou incerta. Acrescentar o teste de toque posterior à troca. `app/static/pwa.js:4,108-124`, `app/core/tests/test_batida_sem_rede.py:64`.

**B3 — FALTA — Continuidade da identidade quando a chave mudar.**

Uma troca de chave produz uma assinatura diferente para o mesmo colaborador. A comparação literal no navegador deixa a pendência antiga sem envio, mesmo que o servidor pudesse reconhecer a assinatura anterior mediante uma chave de reserva. `app/config/settings/base.py:7`, `app/api/identidade_da_batida.py:7-20`, `app/static/pwa.js:145`.

**Conserto:** estabelecer uma identidade verificável durante todo o período de retenção da fila e provar sua continuidade na troca de chave. A política efetiva de rotação em produção é [nao verificado].

## Respostas aos 11 pontos

**1. DIFERE — Autoria.** Com ambas as pontas atualizadas, uma pendência corretamente identificada de A recebe 409 na sessão de B e permanece guardada. O mesmo vale para duas abas, saída e entrada sem recarregar e documento antigo com identidade de A. Restam B1 e B2. A casca neutra e o cache antigo pertencem à fatia 2. `app/api/identidade_da_batida.py:12-20`, `app/static/pwa.js:145-187`, `app/core/tests/test_batida_sem_rede.py:47-67`.

**2. CUMPRE — Compatibilidade ordinária.**

- Android e iPhone nativos continuam aceitos quando enviam o protocolo anterior. O comportamento dos aplicativos instalados é [nao verificado]. `app/api/identidade_da_batida.py:12-13`, `app/core/tests/test_batida_sem_rede.py:109-110`.
- A tela antiga e a triagem herdam a casca que fornece a identidade e usam a fila comum. `app/templates/ponto/bater_ponto.html:1,543,597`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/templates/ponto/triagem/apto.html:282`.
- A conta da equipe que também é colaborador já estava excluída da sincronização. **Lista L1.** `app/static/pwa.js:133`, `app/templates/base.html:16-17`, x_3_produto.patch.
- O legado sem dono permanece guardado, conforme o contrato. Sua apresentação e identificação segura precisam aparecer no desfecho da fatia 3. `app/static/pwa.js:145,204-210`, `app/core/tests/test_batida_sem_rede.py:60-62`.

**3. DIFERE — Assinatura.** A assinatura é estável enquanto a chave permanecer igual. Obtê-la não concede autenticação. As duas portas exigem usuário autenticado e comparam o colaborador da sessão com o colaborador assinado. A troca de chave é B3. `app/api/identidade_da_batida.py:7-20`, `app/api/views_core.py:390-402`, `app/api/views.py:411-423`.

**4. DIFERE — Ordem 409/404.** Sem os campos novos, o usuário sem colaborador continua recebendo 404. Com identidade ou indicação de fila, recebe 409. A sincronização web conserva a pendência e pode tentar novamente nos próximos eventos de sincronização. O tratamento nativo do 409 é [nao verificado]. A fatia 3 cobre o desfecho visível. `app/api/views.py:419-423`, `app/api/views_core.py:398-402`, `app/static/pwa.js:168-187,330-341`.

**5. CUMPRE — Concorrência entre as duas portas.**

- Ambas chamam `registrar_batida` fora de transação explícita. O contexto `_batida_que_agenda_mensal` também não abre transação. `app/api/views_core.py:668`, `app/api/views.py:684`, `app/config/settings/saas.py:83-92`, `app/ponto/registro_batida.py:30-38`.
- A releitura usa a chave única colaborador e timestamp. Quem efetivamente gravou executa o fechamento. Quem perdeu a corrida devolve a existente. `app/ponto/models.py:111`, `app/ponto/registro_batida.py:202-205,231-247`.
- O `except IntegrityError` é amplo. Poderia engolir uma exceção de escrita posterior ao INSERT. Os principais sinais já protegem suas exceções. Não encontrei produtor de outra violação de unicidade nas duas portas examinadas. **Lista L2.** `app/ponto/signals.py:19-33,245-276`, `app/colaboradores/signals.py:86-102`, `app/ponto/registro_batida.py:236-242`.
- A cura da concorrência preserva a lei da batida de chão nesse caminho. `CLAUDE.md:124`, `app/ponto/registro_batida.py:236-247`.

**6. FALTA — `codigo_toque` sem leitor de produto.** Ele fica na IndexedDB, viaja no formulário e é conferido pelo teste. A idempotência do servidor continua baseada no timestamp. **Lista L3.** Consumir o código na fatia 3, caso necessário para reconhecer reenvios, ou retirar o campo. `app/static/pwa.js:110-120,154`, `app/core/tests/test_batida_sem_rede.py:73-75`, `app/ponto/registro_batida.py:202-205`.

**7. DIFERE — Hora.** A leitura única antecipa o timestamp bruto em relação ao comportamento anterior, eliminando a espera de `obterGap`. Entretanto, o valor corrigido pelo gap continua sem chegar ao servidor. Viaja `timestamp_dispositivo`, e a autoridade existente usa a janela de 48 horas. O instante também é capturado depois dos preparativos de câmera e GPS. **Lista L4**, com atenção na fatia 3 ao reenvio após falha. `app/static/pwa.js:108-121,157`, `app/api/hora_do_aparelho.py:63,124-153`, `app/templates/ponto/bater_ponto_v2.html:380-415`, x_3_produto.patch.

**8. CUMPRE — Falhas esperadas.** R12 nomeia a fatia 2 e R02 nomeia a fatia 3. Quando as respectivas curas funcionarem, passarão a ser sucessos inesperados até a retirada de `expectedFailure`. `app/core/tests/test_batida_sem_rede.py:85-93`.

**9. CUMPRE — Corte de rede no ensaio.** Há Chromium real, corte por CDP, fechamento da conexão HTTP pelo servidor e verificação de falha de `fetch`. O ensaio não comprova Safari, WebKit, câmera física nem persistência da fila no iPhone. A prova física permanece no pouso conjunto. `app/core/tests/navegador_sem_rede.py:15-18,43-48,67-75`.

**10. CUMPRE — Teto.** Contagem das linhas acrescentadas no x_3_produto.patch e x_4_teste.patch.

| Arquivo de produto | Entram |
|---|---:|
| `identidade_da_batida.py:1` | 20 |
| `views.py:419` | 6 |
| `views_core.py:398` | 6 |
| `context_processors.py:171` | 2 |
| `registro_batida.py:185` | 14 |
| `pwa.js:4` | 16 |
| `base.html:16` | 2 |
| `base_app.html:16` | 2 |
| **Produto** | **68/160** |
| `navegador_sem_rede.py:1` | 112 |
| `test_batida_sem_rede.py:1` | 118 |
| **Teste** | **230/230** | [nao verificado]

Saldo de 92 linhas de produto e zero de teste. Contagem pelo diff fornecido, pois a cópia não dispõe de metadados Git verificáveis. [nao verificado]

**11. FALTA — Subida.**

| Momento | Efeito |
|---|---|
| Template novo, processo antigo | Identidade ausente no contexto. |
| Estático antigo ainda em uso | Sincronização sem proteção de autoria. |
| JS novo com contexto antigo | Pendência guardada com identidade nula. |
| Ambos atualizados | Proteção ativa para as pendências identificadas. |
| Volta ao JS antigo | Risco de B1 reaparecer. |

`app/templates/base.html:16-21`, `app/core/context_processors.py:171-172`, `app/static/pwa.js:4,120,145`, `bin/deploy.sh:242-275,302-305`.

A publicação prévia do módulo resolve a dependência dos imports. A proteção contra incompatibilidade entre versões segue pendente em B1. `app/api/views_core.py:398`, `app/api/views.py:419`, `app/core/context_processors.py:171`.

## Prova

O anexo x_5 relata nove testes verdes com duas falhas esperadas no hash informado e a repetição bem-sucedida dos defeitos b08, b12 e b13. A execução independente e a ordem cronológica do RED são [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 02:35 · sessao 6c95d7ac16ef · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/static/sw.js:49

**Fatia 2 construída na cópia, sem commit.** A casca neutra permite escolher o tipo de batida, guardar o toque com a identidade local e voltar automaticamente ao dashboard após a reconexão. `app/static/sem-rede.html:103`, `app/static/pwa.js:111`.

### Numstat

| Categoria | Linhas acrescentadas | Margem desta volta | Teto |
|---|---:|---:|---:|
| Produto | 167 | 170 | 200 |
| Testes | 190 | 190 | 220 | [nao verificado]

Contagem contra `6bb2926d755984fedcafc9a13cf53e7d86b28a11`, incluindo os dois arquivos novos. `git diff --check` sem ocorrências.

### Testes entregues [nao verificado]

| Arquivo | Prova preparada |
|---|---|
| `test_batida_sem_rede.py:87` | R12 sem `expectedFailure`. |
| `test_batida_sem_rede_casca.py:34` | Caso de origem, escolha obrigatória, toque duplo, foto e sincronização. |
| `test_batida_sem_rede_casca.py:49` | Logout, gestão e troca A → B. |
| `test_batida_sem_rede_casca.py:80` | R14/R16, atualização, cache legado e preservação da fila. |
| `test_batida_sem_rede_casca.py:102` | Seis minutos, `pageshow`, `controllerchange` e reconexão durante a gravação. |
| `test_sw_offline_fallback.py:112` | Instalação renovada, arquivo faltante e respostas HTTP preservadas. |
| `test_sw_casca_versao.py:131` | Mudança da versão pela chave, com a restrição de banco do `SimpleTestCase`. |
| `navegador_sem_rede.py:83` | Troca da chave no servidor de ensaio e leitura do SW da cópia. |

### Defeitos a plantar

| Decisão | Trecho literal e mutação | Teste que deve cair | [nao verificado]
|---|---|---|
| S-3 | `pwa.js:85` — substituir a atribuição de `identidadeDaTela` por `Promise.resolve(identidadeDaPagina)`. | Casca `:34`, `:68` |
| S-4 | `pwa.js:338` — condicionar `salvarConfig` a `if (identidadeDaPagina)`. | Casca `:49`, `:60` |
| S-5 | `sw.js:16` — substituir `cache: 'reload'` por `cache: 'default'`. | Fallback `:112` |
| S-6 | `sw.js:52` — trocar `doCacheOuErroDeRede('/static/sem-rede.html')` por `doCacheOuErroDeRede(event.request)`. | Fallback `:119`, R12 `:87` |
| S-7 | `sw.js:24` — trocar `k !== CACHE_NAME` por `false`, preservando caches antigos. | Casca `:80` |
| S-8 | `bater_ponto_v2.html:371` — retirar `navigator.onLine &&`. | Casca `:102` |
| S-9 | `sem-rede.html:66,72` — retirar as duas verificações de `toquePendente`. | Casca `:113` |
| S-10 | `core/views.py:564,576` — substituir `settings.PWA_TELA_SEM_REDE` por `False`. | Versão `:131` |

**Mutante complementar de S-7:** restaurar o ramo `comCache` da base, com `cache.put` para `/` e `/ponto/bater/`, antes do ramo genérico em `sw.js:71`. Deve derrubar o teste da casca `:96`. [nao verificado]

RED, GREEN e mordida efetiva dos mutantes permanecem **[nao verificado]**, conforme a ordem de a sessão executar e certificar.

### Para a fatia 3

- Tratar os desfechos HTTP e a exclusão de pendências em `app/static/pwa.js:171–190`.
- Completar o tratamento de câmera e erro HTTP das telas existentes em `app/templates/ponto/bater_ponto_v2.html:332,398` e `app/templates/ponto/triagem/apto.html:244`.
- Reaproveitar o escritor único em `app/static/pwa.js:111`, que agora aceita o instante original do toque como último argumento.

**Achado fora do pedido:** existe outra recarga automática na tela de turnos abertos, em `app/templates/ponto/turnos_abertos.html:147`.

### iPhone

Os testes usam Chromium e fecham o documento navegando para `about:blank` (`app/core/tests/test_batida_sem_rede_casca.py:11`). Safari, encerramento do aplicativo, modo avião físico, câmera e persistência efetiva do IndexedDB no iPhone permanecem **[nao verificado]**.

## 30/12 02:27 · sessao 6d7e12984102 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/templates/chamados/painel_gestao.html:339

Construção entregue na cópia, sem commit. `git diff --check` sem ocorrências. [nao verificado]

Execução da suíte, certificação dos mutantes, tempos de resposta e fotografias das três larguras [nao verificado]. [nao verificado]

## Teto da passada

| Entrega | Linhas entrando | Teto |
|---|---:|---:|
| Produto | 150 | 150 |
| Testes existentes | 23 | | [nao verificado]
| Smoke novo | 152 | |
| **Total de testes** | **175** | **175** | [nao verificado]

Numstat conferido contra `e472cce9c129073c46de09574c70abf38382c591`. O arquivo novo foi contado separadamente.

## Cura entregue

- Barra limpa, pílulas ordenadas e controles de Colunas restritos à detalhada. `app/templates/chamados/painel_gestao.html:13,46,217`
- Números provenientes da lista, com proteção contra placar antigo e respostas atrasadas. `app/templates/chamados/painel_gestao.html:261,339,381`
- Atualização após abertura da conversa, resposta, decisão, cobrança e devolução. `app/templates/chamados/painel_gestao.html:368,434,463,539`
- Devolver pela porta existente, com confirmação, motivo e recusas exibidas na gaveta. `app/templates/chamados/painel_gestao.html:452`, `app/chamados/views_arquivar.py:60,199`
- Telefone já disponível no cabeçalho da conversa. `app/templates/colaboradores/partials/_cabecalho_ficha.html:9`

Mantive a semântica existente da aba explícita de encerrados. Escolher uma pílula de trabalho volta à fila ativa e mantém os demais filtros. `app/templates/chamados/painel_gestao.html:435`, `app/chamados/services/painel.py:334`

A exigência de assinatura do desligado permanece sob as condições da porta atual. `app/chamados/views_arquivar.py:80`

## Testes alterados [nao verificado]

| Teste | Motivo | [nao verificado]
|---|---|
| `app/chamados/tests/test_central_rapida.py:209` | R10 verifica barra limpa, ordem das pílulas, gaveta única e fragmento detalhado. |
| `app/chamados/tests/test_smoke_central_limpa.py:37` | Caso de origem com mouse nas três larguras e teclado real em 1366. Também cobre atraso, placar antigo e recusas. |
| `app/chamados/tests/test_badge_topo_coerente.py:61` | Retirada da manchete da Central, preservando a prova da navbar. |
| `app/core/tests/test_ui12_nenhum_numero_sem_rotulo.py:39` | Retirada da manchete e do contador do resumo. |
| `app/chamados/tests/test_ui45_a_gaveta_nao_engole_a_acao.py:202` | Contador somente na detalhada. |
| `app/chamados/tests/test_smoke_central_abre_resolver.py:44` | Arquivados passa a abrir a gaveta. |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py:156` | Atualiza o seletor e o título da gaveta, preservando a prova de resposta atrasada. |

## Defeitos a plantar

Resultado dos mutantes [nao verificado].

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| P-1 | `app/templates/chamados/painel_gestao.html:13` — `<h1 class="hx-title">Central de Atendimento</h1>` | Acrescentar a antiga legenda `Gestão de chamados · Grupo Juliani`. | R10 |
| P-2 | `app/templates/chamados/painel_gestao.html:217` — `{% if not modo_resumo %}` | `{% if True %}` | R10 |
| P-3 | `app/templates/chamados/painel_gestao.html:445` — `pedirLista(1);` | `pedirLista(_paginaAtual());` | `test_detalhada_e_resposta_atrasada` |
| P-4 | `app/templates/chamados/painel_gestao.html:97` — `onclick="abrirBuscaArquivados()"` | `onclick="setVerboFiltro(this,'arquivado')"` | `test_caso_de_origem` |
| P-5 | `app/templates/chamados/painel_gestao.html:339` — comparação dos carimbos com `Date.parse` | `if (true) {` | `test_lavrado_velho_so_atualiza_equipe` |
| P-6 | `app/templates/chamados/painel_gestao.html:539` — `atualizarListaCentral();` | Apagar a chamada após a abertura do fio. | `test_caso_de_origem` |
| P-6 | `app/templates/chamados/painel_gestao.html:261` — `hx-sync="#lista-chamados:replace"` | Remover o atributo. | `test_detalhada_e_resposta_atrasada` |
| P-7 | `app/templates/chamados/painel_gestao.html:454` — `btn.disabled = true;` | `btn.disabled = false;` | `test_caso_de_origem` |
| P-7 | `app/templates/chamados/painel_gestao.html:462` — `erro.textContent = (d.erros \|\| [d.erro]).join(' \| ');` | `erro.textContent = '';` | `test_devolver_recusas_na_gaveta` |
| P-8 | `app/templates/chamados/partials/_lista_chamados.html:84` — `{% elif item.verbo == "cobrar" %}` | Restaurar o botão com `title="Resgatar: devolve o chamado a fila agora"`. | R10 |
| P-9 | `app/templates/chamados/painel_gestao.html:468` — evento `DOMContentLoaded` | Restaurar a abertura automática da primeira `.linha-chamado`. | `test_detalhada_e_resposta_atrasada` |
| P-10 | `app/templates/chamados/partials/modal_fio.html:14` — `{% include "colaboradores/partials/_cabecalho_ficha.html" with ficha=ficha %}` | Remover o include. | `test_caso_de_origem` |

## Conferência do Ronald

1. Abrir a Central em 1920, 1366 e 375 px e conferir a barra e a conversa. `app/chamados/tests/test_smoke_central_limpa.py:37`
2. Clicar Mensagens, abrir a pessoa, responder e decidir. Conferir a atualização das pílulas e da lista.
3. Abrir Arquivados, devolver um chamado e conferir a fila. Repetir o percurso pelo teclado. `app/chamados/tests/test_smoke_central_limpa.py:78`

**PERGUNTAS DE LEI: 0**

## 30/12 02:22 · sessao 9f558e2bac37 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:559

Diff entregue na cópia, sem commit. A gaveta foi enxugada, Passar usa o molde da página e a releitura do Dia a dia considera a data escolhida. `app/templates/core/partials/_supervisor_gaveta.html:1`, `app/templates/core/partials/_supervisores_script.html:404,559`

## Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| `core/views_painel_campo.py:163` | 2 | 2 |
| `_gaveta_posto_script.html:26` | 5 | 21 |
| `_supervisor_gaveta.html:1` | 4 | 22 |
| `_supervisores_moldes_postos.html:1` | 4 | 4 |
| `_supervisores_script.html:1` | 45 | 144 |
| **Produto** | **60/60** | **193** |
| `test_painel_campo_postos.py:104` | 0 | 1 |
| `test_smoke_supervisao_campo.py:613` | 73 | 288 |
| `test_supervisao_campo.py:165` | 2 | 4 |
| **Testes** | **75/75** | **293** | [nao verificado]

## Defeitos a plantar

| Decisão | Trecho literal → mutante | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `_supervisor_gaveta.html:13` — reinserir `<div data-postos="proprios"></div>` | Smoke, linha 726 |
| V-2 | `_supervisores_script.html:406` — após o filtro de dono, acrescentar `.slice(0, 1)` | Smoke, linha 613 |
| V-2 | `_supervisores_script.html:408` — `Passar os postos de` → `Soltar os postos de` | Smoke, linhas 613 e 1327 |
| V-2 | `views_supervisao_campo.py:176` — apagar a guarda `_GANHOU_POSTO` | Smoke, linha 1027 |
| V-3/V-8 | `_supervisor_gaveta.html:17` — `{% if carga.postos and pode_editar %}` → `{% if carga.postos %}` | Smoke, linha 692 |
| V-4 | `_gaveta_posto_script.html:31` — acrescentar ao `abrirDrawer` um callback que insira `<button data-voltar-supervisor>Voltar</button>` | Smoke, linha 1351, e `test_smoke_gaveta_do_posto.py:256` |
| V-5 | `_supervisor_gaveta.html:26` — reinserir o include `_supervisores_moldes_postos.html` | Smoke, linha 726 |
| V-6 | `_supervisores_script.html:543` — retirar `secao.dataset.diaPedido \|\|` | Smoke, linha 613 |
| V-6 | `_supervisores_script.html:666` — restaurar a guarda que exige foco na atividade do supervisor | Smoke, linha 841 |
| V-7 | `_supervisores_script.html:215` — substituir a condição de fechamento por `false` | Smoke, linha 1027 |
| V-7 | `_supervisores_script.html:329` — substituir `return esperados?.some(...)` por `return false` | Smoke, linha 1327 |

Os mutantes foram descritos para execução pelo Code. RED e morte dos mutantes [nao verificado].

## Testes alterados [nao verificado]

Linhas de `app/core/tests/test_smoke_supervisao_campo.py`.

| Linha | Alteração |
|---|---|
| 613 | Passar sem destino, duas trocas de dia, resposta antiga presa e Desfazer. |
| 692 | Leitor e servidor antigo sem chave de edição. |
| 726 | Abertura por mouse e teclado, ausência de listas, três quadros, largura e Escape. |
| 841 | Atualização pelo ato da gaveta do posto, inclusive com data vazia e foco fora da atividade. |
| 975 | Releitura atrasada e troca de abertura. |
| 1008 | Escape durante o POST de Passar. |
| 1027 | Recusa por posto ganho, gaveta extinta e falha de releitura. |
| 1314 | Marcadores dos três quadros da página. |
| 1327 | Passar com destino, confirmação, foco e vencimento de Desfazer. |
| 1351 | Equipe e troca de supervisor pela gaveta do posto aberta na página. |
| 1378 | Foco após atualização da página com gaveta aberta. |

Também ajustados `test_supervisao_campo.py:165,570` e `test_painel_campo_postos.py:104`.

## Testes retirados [nao verificado]

| Teste na base | Prova que permanece | [nao verificado]
|---|---|
| `test_recusa_da_gaveta_preserva_so_donos_vistos_e_o_dia_nao_apaga_marcas:1029` | Recusa, releitura e Dia a dia nas linhas 1027, 613 e 1118. |
| `test_desfazer_respeita_todos_os_donos_na_volta_e_na_releitura_automatica:1196` | Vencimento de Desfazer na linha 1327. |
| `test_gaveta_da_varios_donos_tira_e_desfaz_no_mesmo_corpo:1243` | Ações pelos quadros nas linhas 667 e 1327. Lote com vários donos em `test_supervisao_campo.py:480`. |
| `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor:1545` | Atualização da equipe na linha 1351 e retirada pelo Cadastro em `test_smoke_gaveta_do_posto.py:256`. |

A confirmação antiga após substituição da gaveta e o lote com vários donos no navegador ficaram sem provas específicas equivalentes. O teto de testes foi alcançado. [nao verificado] [nao verificado]

## Órfãos apagados

- `limitarMarcas`, `marcadosDe`, `desenhoSupervisor`, `guardarSupervisor` e os estados de marcação, busca e praça exclusivos da gaveta. `_supervisores_script.html:73,133,531`
- `mostrarVolta`, `retorno`, `voltarSupervisor` e o terceiro parâmetro de `abrirPainelPosto`. `_gaveta_posto_script.html:26`
- Marcas, prévia, Dar postos, listas próprias e candidatas e molde da gaveta. `_supervisor_gaveta.html:1`, `_supervisores_moldes_postos.html:1`
- Chaves `postos` e `abre_posto` exclusivas do contexto da gaveta. `views_painel_campo.py:171`

**Conferência textual:** `git diff --check` sem apontamentos. Suíte e compiladores reservados à sessão, conforme solicitado. Resultado funcional [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 01:57 · sessao d8bca6057dac · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia: 0 | lista: 0 | onde: app/folha/tests/test_os6_botao_do_dia_c5.py:113

1. **Preserva a prova.** As quatro asserções continuam intactas. A função real resolve o NameError sem mascarar a regra do produto (test_os6_botao_do_dia_c5.py:130–134; fio.py:217,662).
2. **Fonte real.** `funcao()` lê, extrai e executa a declaração original (e4_apoio.py:14–20; e4_catracas.py:8–9).
3. **Nenhum outro teste ficou para trás.** C2 já carrega a função real (test_os6_botao_do_dia_c2.py:183–185). C6 simula o montador (test_os6_botao_do_dia_c6.py:295–299). [nao verificado]
4. **Escopo correto.** O diff fornecido altera exclusivamente a linha 113 do teste, sem mudança de produto, dinheiro ou competência entregue (test_os6_botao_do_dia_c5.py:113). [nao verificado]

Confirmação pelo histórico Git e resultado da nova suíte [nao verificado]. A cópia não contém `.git`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 01:56 · sessao 253207e0b0ff · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: sessão validar R07 e mutantes | onde: app/ponto/registro_batida.py:236

Cura entregue na cópia. O `IntegrityError` fora de transação provoca nova leitura da mesma chave e devolve a batida gravada, antes do recálculo. `app/ponto/registro_batida.py:229–246`

**Numstat contra a BASE**

- Produto: **14/14** linhas adicionadas, 4 removidas.
- Testes: **0/0** linhas adicionadas. [nao verificado]

**Defeitos a plantar**

1. `app/ponto/registro_batida.py:237`
   - Literal: `if transaction.get_connection().in_atomic_block:`
   - Troca: `if not transaction.get_connection().in_atomic_block:`
   - RED esperado: retorno do HTTP 500.

2. `app/ponto/registro_batida.py:242`
   - Literal: `return mesma_chave, None`
   - Troca: `return None, None`
   - RED esperado: falha na entrega do recibo (`app/api/views_core.py:683–684`).

Ambos devem morrer em `test_R07_duplo_envio_concorrente` (`app/core/tests/test_batida_sem_rede.py:79`). Execução e certificação [nao verificado].

## 30/12 01:53 · sessao 5000a950bfea · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir GREEN, mutantes e teto dos selos | onde: app/ponto/registro_batida.py:233

Cura aplicada. A escrita ganhou um ponto de volta próprio. Em caso de `IntegrityError`, a porta consulta novamente a mesma chave e devolve a batida existente. Se ela não existir, propaga o erro. `app/ponto/registro_batida.py:201–245`.

**Numstat:** `14 entradas, 5 saídas`, produto **14/14**, testes **0/0**. Somente `app/ponto/registro_batida.py` editado.

**Contagem de consultas:** previsão de +2 comandos SQL por criação dentro de uma transação, `SAVEPOINT` e `RELEASE SAVEPOINT`. O selo possui teto de 26 registrado com folga zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:110,384`. Resultado efetivo [nao verificado].

**Defeitos a plantar:**

| Arquivo e linha | Trecho literal | Troca | Teste que deve pegar | [nao verificado]
|---|---|---|---|
| `app/ponto/registro_batida.py:237` | `except IntegrityError:` | `except ValueError:` | `test_R07_duplo_envio_concorrente` (`app/core/tests/test_batida_sem_rede.py:79`) |
| `app/ponto/registro_batida.py:201` | `filter(colaborador=colaborador, timestamp=timestamp)` | Acrescentar `tipo=tipo` ao filtro | `test_MORDE_mesmo_instante_com_outro_tipo_devolve_a_batida_gravada` (`app/ponto/tests/test_bater_mesma_chave_idempotente.py:40`) |

Os ensaios sem banco que executam a porta real também merecem conferência pelo Code, pois usam armazenamento dublê sem dublar `transaction.atomic()`. `app/ponto/tests/test_dedup_retratada_c3.py:43,79`.

GREEN, mutantes e suíte [nao verificado]. Nenhum teste ou compilador executado. Diff entregue sem commit. [nao verificado]

## 30/12 01:51 · sessao 90acb1f9543b · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e medir consultas | onde: app/chamados/services/painel.py:197

Construção entregue na cópia, sem commit. Certificação da suíte e dos mutantes [nao verificado]. [nao verificado]

### Teto da passada

| Arquivo | Linhas entrando |
|---|---:|
| `services/painel.py` | 93 |
| `views.py` | 17 |
| `urls.py` | 1 |
| `_lista_resumo.html` | 56 |
| **Produto** | **167/175** |
| `test_central_rapida.py` | 207 |
| Demais testes alterados | 13 | [nao verificado]
| **Testes** | **220/220** | [nao verificado]

Numstat conferido contra a BASE, incluindo o arquivo novo separadamente. `git diff --check` passou. [nao verificado]

### Consultas

- Página inteira sem filtro e com Equipe lavrada elimina as doze consultas das janelas, mediante uma leitura do placar. `app/chamados/services/painel.py:244`
- Lista HTMX elimina sete contagens de status e urgência e doze contagens das janelas. `app/chamados/services/painel.py:211,247`
- O resumo elimina a materialização dos chamados e retira o propositor do pedido principal. `app/chamados/services/painel.py:470`, `app/chamados/views.py:890`

| Pedido | Antes, medido | Depois, medido | Teto do R2 |
|---|---|---|---:|
| Página inteira | [nao verificado] | [nao verificado] | 85 |
| Lista | [nao verificado] | [nao verificado] | 65 |
| Mensagens | [nao verificado] | [nao verificado] | 65 |
| Validar | [nao verificado] | [nao verificado] | 65 |
| Cobrar | [nao verificado] | [nao verificado] | 65 |
| Decidir | [nao verificado] | [nao verificado] | 65 |
| Arquivados | [nao verificado] | [nao verificado] | 65 |

O R2 registra as consultas para 3, 30, 60 e 600 pessoas, chegando a 6.000 chamados. A execução foi reservada à sessão conforme o brief. `app/chamados/tests/test_central_rapida.py:93`

### Testes alterados [nao verificado]

- `test_central_rapida.py:77` — R1 a R9, com relógio fixo.
- `test_resumo_so_a_pagina.py:23` — exige 25 linhas por página e zero objetos Chamado materializados.
- `test_contract_origem_do_catalogo.py:86` — conserva o contrato de origem da lista detalhada.
- `test_proposta_faixa_na_tela.py:117` — verifica a etiqueta carregada pela nova rota.

O aviso automático de comprovante continua contando como mensagem por ler, mas é excluído da última fala humana pelo texto fixo gravado na sua origem. `app/api/views.py:3150`, `app/chamados/tests/test_central_rapida.py:164`

### Defeitos a plantar

Referências aos arquivos sob `app/`. Resultado dos mutantes [nao verificado].

| Decisão | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| C-1 | `chamados/services/painel.py:211` — `if so_lista:` | `if False:` | R3 |
| C-2 | `chamados/services/painel.py:247` — `calcular_equipe = not so_lista and not (...)` | `calcular_equipe = not so_lista` | R3 |
| C-3 | `templates/chamados/partials/_lista_resumo.html:6` — `{{ verbos_contagens.validar.n\|unlocalize }}` | `0` | R1 |
| C-4 | `chamados/services/painel.py:199` — `leve=True` | `leve=False` | R1 |
| C-5 | `chamados/services/painel.py:482` — `chave_fio = (ORD[v], criado_em, urg, c_id)` | `chave_fio = (criado_em, ORD[v], urg, c_id)` | R5 |
| C-6 | `chamados/views.py:894` — `len(ids) > 25 or` | Remover essa condição | R7 |
| C-7 | `chamados/services/painel.py:513` — `.exclude(conteudo='Comprovante anexado pelo colaborador.', autor_tipo='colaborador')` | Remover a exclusão | R6 |
| C-8 | `chamados/services/painel.py:350` — `chamados_qs.filter(colaborador_id__in=pessoas_nao_lidas)` | `chamados_qs` | R5 |
| C-9 | `templates/chamados/partials/_lista_resumo.html:48` — `<button type="button" class="hx-grp hx-resumo-grid"` | Trocar o botão por `div` | `test_o_cartao_segue_com_nome_e_chamado` |

Mutantes complementares para os demais RED:

- R2 — retirar a junção de posto em `painel.py:508` para provocar consultas por pessoa.
- R4 — remover `lido_dp_em__isnull=True` em `painel.py:240`.
- R8 — remover a guarda `_is_gestor` em `views.py:891`.
- R9 — retirar `'mensagens': mensagens` em `painel.py:309`.

### Passada 2

O resumo publica em `#filtros-efetivos` os cinco atributos `data-n-mensagens`, `data-n-validar`, `data-n-cobrar`, `data-n-decidir`, `data-n-arquivado` e o carimbo ISO `data-lido-em`. O filtro é `verbo=mensagens`. `app/templates/chamados/partials/_lista_resumo.html:6`, `app/chamados/services/painel.py:349`

Mensagens é um inteiro separado no payload de `so_placar`, pois conta pessoas. A segunda passada precisa ligar as pílulas aos números frescos do fragmento e ajustar a atualização periódica, que ainda lê o placar lavrado. `app/chamados/services/painel.py:309`, `app/templates/chamados/painel_gestao.html:342`

A linha usa botão nativo para teclado, foco visível e grade responsiva. A abertura a 375 px, a compatibilidade de subida e o clique real no navegador permanecem [nao verificado]. `app/templates/chamados/partials/_lista_resumo.html:29`

**LEI-AKITA:** origem=app/chamados/services/painel.py:197, testemunha=app/chamados/services/verbos.py:30, RED=app/chamados/tests/test_central_rapida.py:77, quem-mais-le=placar_json, lavrar_badge_navbar e pílulas, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 01:50 · sessao 72c2594c04b7 · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/templates/core/partials/_supervisores_script.html:351

Construção entregue no diff da cópia, com os três quadros, seleção, fila de cliques, atualização local, arraste e Habilitar. `app/templates/core/partials/_supervisores_script.html:32,351,402,503`

## Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| `core/views_painel_campo.py:49` | 12 | 6 |
| `core/views_supervisao_campo.py:40` | 1 | 1 |
| `_supervisores_linha.html:2` | 9 | 9 |
| `_supervisores_moldes_postos.html:1` | 5 | 5 |
| `_supervisores_quadros.html:9` | 24 | 21 |
| `_supervisores_script.html:32` | 189 | 85 |
| **Produto** | **240/240** | **127** |
| `test_painel_campo.py:169` | 5 | 5 |
| `test_painel_campo_postos.py:79` | 5 | 4 |
| `test_smoke_gaveta_do_posto.py:103` | 1 | 1 |
| `test_smoke_painel_campo.py:108` | 1 | 1 |
| `test_smoke_supervisao_campo.py:480` | 210 | 381 |
| `test_supervisao_campo.py:146` | 8 | 8 |
| **Testes** | **230/230** | **400** | [nao verificado]

## RED-CERTO — defeitos a plantar

Os testes abaixo são os candidatos à certificação pelo Code. Execução e morte dos mutantes [nao verificado]. [nao verificado]

| Decisão | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| T-2 | `linhas.find(elegivel)` → `linhas[0]`. `_supervisores_script.html:33` | `test_smoke_supervisao_campo.py:507` |
| T-3 | `carga.situacao\|default:carga.motivo` → `carga.motivo`. `_supervisores_linha.html:5` | `test_smoke_supervisao_campo.py:507,1688` |
| T-4 | `preencher(raiz, estado, 'dele', dele, true)` → passar `[]` no lugar de `dele`. `_supervisores_script.html:62` | `test_smoke_supervisao_campo.py:662` |
| T-5 | Retirar `linha['empresa']` da busca. `views_supervisao_campo.py:40` | `test_smoke_supervisao_campo.py:662` |
| T-5 | Retirar a comparação de equipe zero da ordenação. `_supervisores_script.html:38` | `test_smoke_supervisao_campo.py:507` |
| T-6 | `universo.filter` → `postos.filter` na contagem da barra de soltos. `_supervisores_script.html:57` | `test_smoke_supervisao_campo.py:507` |
| T-7 | Retirar o filtro `!fila.some(...)` que elimina pedidos repetidos. `_supervisores_script.html:354` | `test_smoke_supervisao_campo.py:1660` |
| T-7 | Retirar `esta !== leitura` da guarda de resposta atrasada. `_supervisores_script.html:266` | `test_smoke_supervisao_campo.py:1660` |
| T-7 | Retirar a recusa por `recusados.has(...)`. `_supervisores_script.html:365` | `test_smoke_supervisao_campo.py:798` |
| T-8 | Trocar `linhaDe(estado.destinatario)` por `null` no destino central. `_supervisores_script.html:506` | `test_smoke_supervisao_campo.py:1620` |
| T-9 | `visto.length > 20` → `visto.length > 21`. `_supervisores_script.html:357` | `test_smoke_supervisao_campo.py:1660` |
| T-10 | `pessoa.codigo \|\| leitura.codigo` → `leitura.codigo`. `_supervisores_script.html:409` | `test_smoke_supervisao_campo.py:687` |
| T-10 | `continue` → `break` na recusa de revisão ou código. `_supervisores_script.html:414` | `test_smoke_supervisao_campo.py:662` |
| T-11 | Trocar a contagem da pílula Sem acesso por `0`. `_supervisores_script.html:56` | `test_smoke_supervisao_campo.py:687` |
| T-12 | `{% elif pode_editar %}` → `{% else %}` no botão do posto. `_supervisores_moldes_postos.html:3` | `test_smoke_supervisao_campo.py:687` |

## Testes alterados [nao verificado]

**Servidor e templates**

| Arquivo:linha | Motivo |
|---|---|
| `test_supervisao_campo.py:146` | Apresentação do dono do posto. |
| `test_supervisao_campo.py:189,201` | Precedência da situação apresentada. |
| `test_supervisao_campo.py:240,256` | Três quadros, lado inicial e barra. |
| `test_painel_campo_postos.py:79,104` | Retirada do turno da linha, preservando a equipe. |
| `test_painel_campo_postos.py:169` | Empresa pesquisável. |
| `test_painel_campo_postos.py:232` | Seta para a gaveta. |
| `test_painel_campo.py:169,274,349,441` | Última atividade consultada na gaveta. |
| `test_painel_campo.py:651` | Pílula Sem acesso. |
| `test_smoke_gaveta_do_posto.py:231` | Abertura pela seta. |
| `test_smoke_painel_campo.py:133` | Abertura pela seta. Este leitor adicional foi encontrado durante a conferência, fora da lista inicial de arquivos. |

**Navegador — `app/core/tests/test_smoke_supervisao_campo.py`**

| Linha | Motivo |
|---|---|
| 480 | Três colunas em 1920 e 1366, uma em 375, nas duas cascas. |
| 507 | Seleção inicial, carga proporcional, busca, partição, situação e vazios no fim. |
| 530,553 | Endereços antigos e filtro de praça. |
| 607 | Botão de praça limitado ao recorte. |
| 624 | Soltar pela gaveta, incluindo cancelamento. |
| 651 | Arraste, botão de praça e Desfazer. |
| 662 | Caso de origem e nova confirmação após revisão vencida. |
| 687 | Conta bloqueada, busca por CPF e permissões separadas por dublê. |
| 714 | Seleção por mouse e teclado reais. |
| 798 | Recusa, cancelamento do pedido dependente e continuação do independente. |
| 852 | Dia a dia pela seta. |
| 1411 | Seleção, filtros, rolagem e foco atravessando a releitura. |
| 1477 | Três listas na página e as listas da gaveta. |
| 1492 | Transferência, retirada por arraste e Desfazer. |
| 1513 | Retorno da gaveta do posto e preservação da escolha. |
| 1594 | Foco na seta após troca do dono. |
| 1620 | Vincular e arrastar limitados à busca. |
| 1631 | Falha de gravação, recusa e falha de releitura. |
| 1660 | Três cliques ordenados, duplicata, leitura atrasada e confirmação de 21 postos. |
| 1688 | Afastado e desligado. |
| 1705 | Abertura da gaveta e atribuição sem regressão por leitura atrasada. |

## Passada 3

Emagrecer a gaveta, retirar Dar postos, transformar Soltar em Passar e tratar a atualização do Dia a dia e a volta da gaveta do posto. `app/templates/core/partials/_supervisor_gaveta.html:14,22,30,37`

**Verificação pendente:** execução dos smokes, RED, mutantes, suíte, consulta e latência real [nao verificado]. Conforme o rito solicitado, executei a conferência textual do diff, com `git diff --check` sem apontamentos. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 01:50 · sessao 6f4d844e58e6 · O280 · verificador · origem=Code

RESUMO: mesma classe sim | desenho em 56 linhas de produto e 18 de teste | proximo: devolver ao Ronald para novo aval | onde: app/ponto/turnos.py:1320-1337

**1. MESMA CLASSE? SIM.**

- Primeira volta, B2: «O juiz posterior recebe o bloco inteiro». O pareamento permitia ultrapassar as 26 horas. `app/ponto/turnos.py:398-400`
- Segunda volta, B5: «O juiz considera 02:00:30 como fim». A decisão passou a acontecer antes de conhecer a saída efetiva. `app/ponto/turnos.py:1334`
- B4 tem a mesma raiz. O juiz recebe um turno provisoriamente aberto e sua resposta impede o próprio pareador de completá-lo. `app/ponto/turnos.py:1325-1337`
- B3 e B6 são bloqueios documentais, de outra natureza. `x_1_aval.txt:17`, `app/docs/BACKLOG.md:2443`

**2. ONDE NASCEM AS DÚVIDAS**

Uma distinção necessária para interpretar x_3. O carimbo final `E` pode representar tanto uma entrada externa quanto um `Ei` interno. A sonda não preserva essa distinção. `app/ponto/turnos.py:902-904,1342`

- **(a) 06:58–19:03.** Às 13:03, o papel `E` impede reconhecer a sequência S/E em **1322**. Às 13:56, com o turno anterior ainda aberto e sem prova de entrada nova, o juiz devolve `aberto` em **397**. A saída das 19:03 pode fechar fisicamente o turno, mas **1561** a elimina. `app/ponto/turnos.py:1324-1337,1538-1561`. A origem exata do papel das 13:03 está [nao verificado].
- **(b) 09:53–22:07.** Às 12:51, `X` não satisfaz `ida` em **1322** e é absorvido em **1418-1423**. A volta das 13:52 encontra o turno aberto. Se seu papel original for `Ei`, falta a prova exigida em **1328**, sobrevindo `aberto` em **397** e `duvida` em **1559**. A confirmação do papel original está [nao verificado].
- **(c) 06:58–19:00.** Aqui o S/E pode ser reconhecido corretamente em **1322**. Entretanto, se a entrada da manhã herdou `aberto`, **1331** descarta até a saída das 13:01 que acabou de receber. A dúvida passa à volta em **397**. O histórico anterior necessário para confirmar essa propagação está [nao verificado].
- **(d) 04/12–07/12.** São 61h50 entre 04/12 19:01 e 07/12 08:51. O retorno antecipado em **396-397** pode produzir `aberto` antes mesmo de examinar o teto de 26h em **399**. Às 15:06, **1331** pode perpetuar essa dúvida, seguida da supressão da saída em **1561**. Se ambas as entradas forem externas e comprovadas, esse percurso não explica o resultado. A ata original está [nao verificado].

**3. O QUE A LEI MANDA**

L-085 fixa o dia de início, L-087 dá autoridade aos marcos e à ata, L-088 mantém furos reais em aberto, L-132 separa vínculos. O aval acrescenta as seis horas inclusivas e o teto de 26 horas. `app/docs/LEIS.md:119,121-122,155`, `x_1_aval.txt:5`

Para os dias comuns descritos, confirmados os papéis e o vínculo:

- **(a)** Fecha 365 + 307 = **672 min**. A divergência das 13:03 precisa ser resolvida pela autoridade da L-087. `app/docs/LEIS.md:119,121`
- **(b)** Fecha 178 + 495 = **673 min**. Uma perna de pausa deduzida tem tratamento previsto pelo próprio juiz. `app/ponto/turnos.py:1836-1854`
- **(c)** Fecha 363 + 302 = **665 min**. A dúvida anterior não invalida um par efetivamente resolvido. `app/docs/LEIS.md:119,122`
- **(d)** A saída esquecida de 04/12 permanece pendente. O dia 07 deve ser julgado independentemente. Seus registros mostram E/E/S, portanto o fechamento integral depende de conhecer o papel das 15:06. O par de 57 minutos fecha se essa volta estiver comprovada. Eventual saída realmente faltante fica com o DP. `app/docs/LEIS.md:121-122`

**4. DESENHO MENOR**

- Em `parear_turnos`, conservar a autoridade dos papéis e as rotinas de fechamento existentes. `app/ponto/turnos.py:883-904,1548-1549`
- Retirar de `aberto` provisório o poder de impedir o reconhecimento de uma pausa comprovada. `app/ponto/turnos.py:1336-1337`
- Preservar os cortes obrigatórios de vínculo, entrada nova e envelope durante o consumo das marcas. `app/ponto/turnos.py:398-399`
- Consolidar os pares efetivos, inclusive os recuperados, antes da decisão definitiva sobre a ligação entre blocos. Reutilizar `_pares_marcados` e `vao_da_jornada`. `app/ponto/turnos.py:791,393,1548-1561`
- No juiz do vão, considerar os cortes comprovados mesmo quando falta a saída anterior. Preservar a dúvida quando houver sobreposição ou faltar prova da separação. `app/ponto/turnos.py:396-400`
- Estimativa por função: `parear_turnos` 48 linhas, `vao_da_jornada` 8, `test_casos_da_lei` 18. Total **56/18**, contagem efetiva [nao verificado].
- Casos em risco: origem, seis horas inclusivas, plantão, jornada partida, aberto sem prova, fechos recuperados e casos 31–36. `app/ponto/tests/test_o280_bateria_da_lei.py:6485-6528`

**5. A MEDIDA DE ENCERRAMENTO**

- B4 soma **679** blocos. `aberto sem ida perto` soma **1.068**. B5 soma **zero**. `x_3_medida.txt:6,18,31,74`
- O alvo é **zero dúvidas inventadas** nas duas primeiras categorias e B5 permanecendo zero, inclusive nos casos sintéticos.
- Dos 679 B4, 483 têm saída posterior e 196 não têm saída na janela da sonda. Entre os 1.068 sem ida próxima, 839 têm saída posterior. São candidatos à conferência. `x_3_medida.txt:6-44,74-86`
- Devem sobrar furos reais, papéis disputados e atas efetivamente recusadas. O número exato de dúvidas legítimas restantes está [nao verificado]. Exigir zero na contagem bruta apagaria dúvidas protegidas pela L-088. `app/docs/LEIS.md:122`

**6. FATIAS 3 E 4**

Não podem avançar. O aval condiciona ambas à prova verde da fatia 2 e manda devolver ao Ronald após duas voltas esgotadas. O teto original é 220/160. `x_1_aval.txt:10,16` [nao verificado]

A fatia 3 depende dos pares fechados, seus intervalos e extremos. A fatia 4 depende do dia atribuído para selecionar vínculo, convenção e feriado. A porta já entrega esses dias e pares. `app/ponto/calculador/dia_e_pares.py:12,37-60`, `x_1_aval.txt:6-7`

PERGUNTAS DE LEI: 0

## 30/12 01:44 · sessao 348c2cd93632 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 9 | proximo: suíte inteira | onde: app/colaboradores/services/contas_setores.py:211

**Peça B**

- **(4) CUMPRE.** Sem pessoa conta somente classificadas vagas. Integrais, superusuários ativos. Provisórias, troca obrigatória sem bloqueio. Paradas, ativas sem acesso há 60 dias ou nunca acessadas. Bloqueadas, inativas. As duas últimas excluem Campo e preparação. `app/core/views_contas_setores.py:268`
- **(4) CUMPRE.** Pílulas filtram faixa e quadros, busca e praça são cumulativas, `setor=CAMPO` direciona o foco e a guarda exige superusuário ativo. `app/core/views_contas_setores.py:103`, `:421`, `:439`; `app/static/js/contas-setores.js:180`.
- **(5) CUMPRE.** Faixa, conversão obrigatória em lote, exclusão da própria conta com motivo no clique, protegidas apagadas ao final e bloqueadas sem código somente na pílula correspondente. `app/core/views_contas_setores.py:159`, `:439`; `app/colaboradores/services/contas_setores.py:358`; `app/core/credenciais.py:288`.
- **(5) DIFERE — LISTA 1.** Arrastar e escolher pelo quadro confirmam o código previsto. Entretanto, o formulário de classificação na gaveta permite gravar sem essa confirmação. O mesmo vale para a antiga porta de criação. `app/static/js/contas-setores.js:163`; `app/templates/core/config/_contas_setores_conta.html:64`; `app/core/views_contas_setores.py:655`.
- **(6) CUMPRE.** Cinco quadros, totais, Criar, código, pessoa, alias, etiquetas, gaveta, busca limitada a oito resultados e De fora. Campo exige pessoa cadastrada e exclui alias e De fora. `app/templates/core/config/_contas_setores_contas.html:25`; `app/core/views_contas_setores.py:611`; `app/colaboradores/services/estrutura.py:550`.
- **(7) DIFERE — LISTA 2.** Gaveta organizada e atos inadmissíveis omitidos. Cobrir e Encerrar são acrescentados separadamente em `_contexto_gaveta`, fora de `atos_da_conta`. `app/core/views_contas_setores.py:508`, `:520`; `app/templates/core/config/_contas_setores_conta.html:52`.
- **(8) CUMPRE.** Classificar, criar e retirar a última praça aceitam lista vazia. A gravação afeta somente `ContaPraca`. `app/colaboradores/services/contas_setores.py:148`, `:161`, `:339`, `:399`, `:455`.
- **(9) CUMPRE** quanto aos inversos, revisão, cobertura encerrada, pessoa inativa a restaurar e exclusão de código, criação, senha e bloqueio. `app/colaboradores/services/contas_setores.py:513`, `:521`, `:528`; `app/colaboradores/services/estrutura.py:521`.
- **(9) DIFERE — LISTA 3.** Desfazer compara a revisão, mas alterações externas ao escritor podem conservar essa revisão. Um bloqueio pelo desligamento, por exemplo, não invalida necessariamente o Desfazer anterior de alias. `app/colaboradores/services/contas_setores.py:521`; `app/core/credenciais.py:423`.
- **(10) CUMPRE.** Setores conserva arrastar, Desfazer, Restaurar e Só vê. As três limpezas, frases dos novos atos e busca por alias estão presentes. `app/templates/core/config/_contas_setores_setores.html:3`, `:36`, `:41`; `app/core/views_contas_setores.py:318`, `:394`; `app/core/atos_de_gestao.py:403`.
- **(11) DIFERE — LISTA 4.** Usa as peças da casa, porém introduz regras locais de apresentação, inclusive sobrescrita de aparência dos botões. A etiqueta superior foi corrigida. `app/templates/core/config/contas_setores.html:15`, `:23`, `:45`. Validação visual nas três larguras consta da prova fornecida. `app/core/tests/test_smoke_contas_setores.py:302`; `x_6_prova.txt:5`.

**Junção e segurança da gravação**

- **(a) DIFERE — LISTA 5.** A consulta aceita `True` e `NULL`, rejeita `False` e exclui código, como na peça A. A entrada conserva uma expressão equivalente própria, sem chamar a definição compartilhada. `app/colaboradores/services/contas_setores.py:173`; `app/core/signals.py:108`.
- **(b) CUMPRE.** O `atomic(savepoint=False)` interno propaga a falha ao bloco atômico de `_ato`, que desfaz o lote inteiro, incluindo trilha e revisão, mesmo dentro de uma transação do chamador. `app/colaboradores/services/contas_setores.py:211`, `:366`; `app/colaboradores/tests/test_contas_setores_escritor.py:325`.
- **(c) CUMPRE.** Converter, vincular, alterar alias, praça e seus inversos não escrevem grupos, permissões, `is_staff`, `is_superuser` ou `is_active`. `app/colaboradores/services/contas_setores.py:339`, `:418`, `:445`, `:455`, `:473`, `:528`.
- A vinculação de Campo conserva o comportamento autorizado de conceder `gestao_campo` ao login pessoal por meio da ligação viva. `app/colaboradores/mixins.py:348`; `app/colaboradores/services/estrutura.py:521`.
- **(d) CUMPRE.** A trava de revisão serializa as gravações. Revisão velha é recusada, e o JavaScript impede cliques repetidos durante o ato. `app/colaboradores/services/contas_setores.py:46`, `:211`; `app/static/js/contas-setores.js:158`.
- **(d) DIFERE — LISTA 6.** Converter envia somente identificadores. Uma renomeação externa permitida, conservando os mesmos identificadores, pode alterar o código previsto entre a confirmação e a gravação. `app/static/js/contas-setores.js:186`; `app/colaboradores/services/contas_setores.py:368`; `app/core/admin.py:208`.
- **(e) DIFERE — LISTA 7.** Na janela merge–recarga, o template novo depende de `faixa` e `quadros_contas`, ausentes no contexto antigo. Também chama `configurarContas`, ausente no JavaScript antigo. As rotas já existentes tornam insuficiente a guarda atual. `app/templates/core/config/_contas_setores_contas.html:10`, `:25`; `app/templates/core/config/contas_setores.html:77`; `app/core/urls.py:52`.
- **Ordem de subida proposta.** Primeiro `contas-setores.js` e `views_contas_setores.py` com compatibilidade com os templates anteriores, seguido da recarga. Depois os templates novos juntos. O ensaio fornecido simula ausência de rota, sem reproduzir integralmente a mistura de versões acima. `app/core/tests/test_contas_setores_sombra.py:268`.
- **(f) CUMPRE.** Identidades, praças, titulares, coberturas, aliases e motivos são carregados em lote. O cálculo individual dos 33 direitos saiu da lista. Número fixo por tentativa de leitura, inclusive com a faixa. `app/core/views_contas_setores.py:123`, `:331`; `app/colaboradores/services/contas_setores.py:230`; `app/core/tests/test_contas_setores_sombra.py:184`.
- **(g) DIFERE — LISTA 8.** A busca devolve HTML com identificador, nome, cargo e posto, sem campo CPF. Entretanto, a página imprime `username` de contas pessoais protegidas que integrem a gestão, podendo exibir CPF usado como login. `app/core/views_contas_setores.py:126`, `:611`; `app/templates/core/config/_contas_setores_contas.html:2`, `:15`; `app/colaboradores/views.py:1442`. Ocorrência em produção [nao verificado].

**Teto, Proibido e prova**

- **Teto B:** contagem manual aproximada dos anexos, 478 linhas de produto e 499 de teste, ante 500/500. Conferência exata [nao verificado]. [nao verificado]
- **Proibido:** os diffs fornecidos preservam `tem_acao`, a restrição de um alias e os arquivos de ponto, folha, escala e holerite. `x_2_peca_b_produto.patch`; `app/colaboradores/models.py:770`.
- **FALTA — LISTA 9.** Registro individual dos três pedidos de BACKLOG [nao verificado].
- **Prova:** o anexo informa 30 defeitos detectados na rodada anterior e a detecção do restante na rodada final, com 44 e 177 testes verdes no código certo. `x_6_prova.txt:5`, `:39`. [nao verificado]
- **Pouso:** zero regressões bloqueantes identificadas na peça B. A decisão da peça A permanece fechada. A comparação efetiva dos 33 direitos e das entradas em produção continua [nao verificado]. `x_5_decisao_da_peca_a.md:24`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 01:25 · sessao 9ebe6b8531eb · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 2 | proximo: suíte inteira | onde: app/templates/chamados/painel_gestao.html:17

**(1) CUMPRE.** O botão mostra apenas Validar em lote, abre a prévia e perdeu a consulta automática. A rota e a função saíram. A única referência restante é o teste que exige sua ausência. Nenhuma outra chamada encontrada na cópia. `painel_gestao.html:17`, `app/chamados/urls.py:48-50`, `app/chamados/views_cobrar.py:446-455`, `app/chamados/tests/test_fila_validar_lote.py:433-437`.

**(2) Mesma regra.** A prévia continua classificando perguntas, selecionando a classe A, respeitando o teto de 200 e contando chamados distintos. Saiu somente a classificação antecipada da abertura. `app/chamados/services/validacao.py:1587-1615`, `app/chamados/views_cobrar.py:463-472`, `app/templates/chamados/partials/_lote_preview.html:13-14`.

**(3) Subida.** O template novo funciona com as rotas antigas. A prévia permanece disponível antes e depois da recarga. Uma página antiga já aberta conserva o número que recebeu. `app/templates/chamados/painel_gestao.html:17`, `app/chamados/urls.py:48-50`.

- **LISTA 1:** se o GET antigo ainda estiver pendente quando a rota desaparecer, poderá receber 404 e mostrar “Não deu: Endereço não existe mais.” O botão continua abrindo a prévia. F5 atualiza o rótulo. `app/templates/core/_dialogo.html:61-73`, `app/templates/chamados/painel_gestao.html:17`. Ocorrência real [nao verificado].

**(4) HTMX.** Identidade byte a byte confirmada por `cmp` e SHA-256 dos dois arquivos. O hash coincide com o selo em `app/core/tests/test_smoke_chromium.py:237-241`.

- Nenhuma tela referencia o arquivo novo. `app/templates/base.html:19`, `app/templates/base_app.html:19`.
- Service worker não o inclui no pré-cache nem no cálculo da versão. `app/static/sw.js:3-12`, `app/core/views.py:542-566`.
- O deploy prevê collectstatic antes da recarga e da prova de casca. `bin/deploy.sh:242-276`.
- O `node_check.sh` incluirá o arquivo na checagem sintática. `bin/node_check.sh:30-37`. Resultado [nao verificado], Node indisponível na cópia.
- Os selos de posição e navegação excluem arquivos `.min.js`. `app/core/selo_js.py:79`, `app/core/tests/test_selo_volta_ao_contexto.py:417`.

**(5) Correto.** Publicar primeiro o arquivo evita citar um caminho ausente do manifesto. As duas molduras e o mapa continuam com seus endereços atuais. `bin/deploy.sh:262-276`, `app/templates/base.html:19`, `app/templates/base_app.html:19`, `app/templates/chamados/fio_colaborador.html:304`.

**(6) Testes.** As duas classes herdam o relógio congelado da cena. A data explícita equivale à data anterior do teste, e a comparação do SLA usa o mesmo instante. `app/chamados/tests/test_resolver.py:28-44`, `app/chamados/tests/test_resolver_decide.py:42`, `app/chamados/tests/test_resolver_mais_fio.py:55`, `app/chamados/tests/test_resolver_mais_portas.py:80`.

- O selo de diálogo exclui o caminho exato do HTMX. `app/core/tests/test_contract_l8_dialogo.py:64`.
- **LISTA 2:** o selo de interpolação exclui por substring. Atualmente alcança somente o fornecedor pretendido, mas poderá excluir outro arquivo próprio cujo caminho contenha esse nome. `app/core/tests/test_contract_template_bem_formado.py:127-137`.
- A troca na lista do dia civil conserva ambas as funções, alterando apenas a ordem. `app/core/tests/test_medida_turno_do_par.py:403-404`.
- O anexo de prova registra 179 testes verdes, quatro defeitos plantados detectados e 235 testes da casa verdes após as correções. `x_3_prova.txt:2-10`. [nao verificado]

**(7) Teto.** Pelo recorte fornecido da fatia 1, produto +2/-15 e teste +22/-4. Cabe contando as linhas que entram, conforme o precedente de `app/docs/CORTES.md:2881` e `app/docs/RELATO.md:83`. Fonte do recorte: `x_2_diff.patch`.

A cópia está sem metadados Git. O `git show --numstat` e a atribuição exata por commit ficaram [nao verificado]. Produção e suíte inteira [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 01:23 · sessao e5611ad30db7 · PWA-FILA-OFFLINE-400 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO e conferir concorrência R07 | onde: app/core/tests/test_batida_sem_rede.py:79

### Entrega

Cura e testes escritos na cópia, com o teste construído primeiro. [nao verificado]

- Identidade assinada pelo servidor, contendo somente o número do colaborador. `app/api/identidade_da_batida.py:7`
- Fila com identidade, código do toque e instante original, preservando o IndexedDB existente. `app/static/pwa.js:109–123`
- Conferência de autoria nas duas APIs antes da escrita e da deduplicação. `app/api/views_core.py:398`, `app/api/views.py:419`
- Chromium com HTTP local, service worker ativo, cookies reais e corte efetivo da conexão. `app/core/tests/navegador_sem_rede.py:43–98`

### Teto

| Arquivo | Linhas novas |
|---|---:|
| `api/identidade_da_batida.py` | 20 |
| `api/views.py` | 6 |
| `api/views_core.py` | 6 |
| `core/context_processors.py` | 2 |
| `static/pwa.js` | 16 |
| `templates/base.html` | 2 |
| `templates/base_app.html` | 2 |
| **Produto** | **54/160** |
| `core/tests/navegador_sem_rede.py` | 112 |
| `core/tests/test_batida_sem_rede.py` | 118 |
| **Teste** | **230/230** | [nao verificado]

Contagem pelo `git diff --numstat` contra a BASE, acrescida dos três arquivos novos ainda sem registro no índice.

### RED escritos

| Caso | Testemunha |
|---|---|
| R05 — Troca A → B → A, com recuperação da hora original | `test_batida_sem_rede.py:48` |
| R06 — Pendência antiga sem dono | `test_batida_sem_rede.py:62` |
| 409 — Sessão trocada em aba aberta | `test_batida_sem_rede.py:66` |
| R07 — Dois envios concorrentes | `test_batida_sem_rede.py:79` |
| R08 — HTTP 500 depois da escrita | `test_batida_sem_rede.py:82` |
| R12 — Recarga sem rede, `expectedFailure` da fatia 2 | `test_batida_sem_rede.py:86` |
| R02 — HTTP 400 apaga a pendência, `expectedFailure` da fatia 3 | `test_batida_sem_rede.py:91` |
| Assinatura adulterada, autoria, compatibilidade Android e paridade das APIs | `test_batida_sem_rede.py:95` |
| Meta restrita ao colaborador nas duas cascas | `test_batida_sem_rede.py:112` |

Reprodução efetiva dos defeitos e resultado dos testes **[nao verificado]**, conforme a execução reservada à sessão. [nao verificado]

### Mutantes para o Code

| Arquivo e linha | Trecho literal e troca | Teste que deve morrer | [nao verificado]
|---|---|---|
| `app/static/pwa.js:145` | Trocar a guarda por `if (!b.identidade_batida) continue;` | R05 |
| `app/api/identidade_da_batida.py:18` | Retirar `== str(colaborador_id)`, aceitando qualquer assinatura válida | Duas portas |
| `app/api/views_core.py:399`, `app/api/views.py:420` | Mover `if not identidade_confere(...)` para depois de `registrar_batida(...)` | Duas portas |
| `app/static/pwa.js:176` | Trocar `resp.status === 400` por `resp.status === 400 \|\| resp.status === 409` | Retenção 409 |
| `app/static/pwa.js:145` | Trocar a guarda por `if (b.identidade_batida && b.identidade_batida !== identidadeDaPagina) continue;` | R06 |
| `app/static/pwa.js:337` | Retirar `salvarConfig('identidade_batida', identidadeDaPagina)` | R05 |
| `app/static/pwa.js:154` | Retirar `form.append('codigo_toque', b.codigo_toque)` | R07 e R08 |
| `app/api/identidade_da_batida.py:13` | Trocar `return 'da_fila' not in dados` por `return True` | Duas portas |
| `app/templates/base.html:17`, `app/templates/base_app.html:17` | Retirar a `meta` de identidade de qualquer casca | Meta nas duas cascas |

### Achado B-7

Existe uma janela de corrida entre a consulta da batida existente e sua criação. A chave única impede duas linhas com o mesmo colaborador e instante, mas o segundo pedido concorrente pode receber erro em vez do mesmo recibo. `app/ponto/registro_batida.py:201–205,229–232`, `app/ponto/models.py:111`

O R07 exige dois HTTP 200 com o mesmo ID. Sua reprodução está **[nao verificado]**. O escritor permanece fora do diff, conforme B-7.

### Conferência e saldo

- AST Python, sintaxe JavaScript em V8 e `git diff --check` conferidos.
- Suíte, mutantes e teste existente do SW pendentes de execução pela sessão. `app/core/tests/test_sw_offline_fallback.py:79`
- Fatia 2 conserva o RED da recarga. Fatia 3 conserva o RED do HTTP 400 e recebe câmera e desfechos restantes.
- HEAD preservado em `1a5294c403ccdb9cf510faf4661412f35e564777`.

**PERGUNTAS DE LEI: 0**

_8646 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
