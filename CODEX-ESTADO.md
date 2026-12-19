# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 22:15** · publicado em **18/12/2026 22:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 22:15 · sessao cd1d67e1783c · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: completar a invalidação das respostas da gaveta diante de qualquer troca de recorte ou escritor | onde: app/templates/core/_drawer_generico.html:12-48

## 1. Conferência do laudo anterior

| Item de s14 | Resultado em s16 | Evidência |
|---|---|---|
| Bloqueio 1 — Resposta antiga na gaveta da Folha | **Fechou no cenário original** | `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Fila 1 — Navegação e recortes parciais | Aberta | `app/templates/ponto/fechamento.html:37-60` |
| Fila 2 — Visibilidade e sanitização | Aberta | `app/folha/views.py:134-145,348-361,622-626` |
| Fila 3 — Custo da prévia automática | Aberta | `app/folha/fora_da_folha.py:150-178` |
| Fila 4 — Fixture sem produtor vivo | Aberta | `app/folha/tests/test_volta_do_fechamento.py:186-193` |
| Fila 5 — Limites do selo | Aberta, com melhora | `app/folha/tests/test_fechamento_para_folha.py:567-652` |
| Fila 6 — Competência civil e relógio | Aberta | `app/folha/views.py:93-105` |
| Fila 7 — Comentário falso | Aberta | `app/templates/folha/retrato_folha.html:26` |

A cura de s15 efetivamente impede que uma abertura superada escreva o fragmento, execute o callback ou entregue o corpo pela promessa. Fechar também invalida a abertura pendente. `app/templates/core/_drawer_generico.html:12-48,83-89`

## 2. PRONTO

| Caminho | Resultado |
|---|---|
| Fechamento → atalho Exportar | Preserva o trio selecionado no clique. `app/templates/ponto/fechamento.html:88` |
| Fechamento → menu Folha | Preserva o mesmo trio. `app/templates/base.html:259,345-356` |
| Fechamento → Voltar à Folha | Recupera o recorte empacotado na ida. `app/templates/folha/index.html:18-24,44-57` |
| Fechamento → Voltar a Exportar | Recupera o recorte quando existe envelope de origem. `app/folha/views.py:405-414,738-745` |
| Retrato → menu Folha | Recupera o recorte inicial ou o selecionado posteriormente. `app/templates/folha/retrato_folha.html:28-50` |

**O clique específico do aval está atendido pelo código.** Uma empresa visível em 11/2026 chega selecionada em ambas as telas, inclusive quando o mês civil é dezembro. `app/folha/views.py:95-105` `app/folha/tests/test_fechamento_para_folha.py:173-207,333-347`

Execução com J.A em produção [nao verificado].

**FILA 1 — Perdas de recorte restantes.**

- Todas as empresas em 11/2026 abre Folha sem empresa, no mês civil. `app/folha/views.py:99-105`
- Filtrar no Fechamento perde o envelope de volta. Avançar competência conserva o envelope anterior. `app/templates/ponto/fechamento.html:37-60`
- Abrir pelo menu de contexto do navegador pode utilizar o endereço anterior à troca, pois a atualização ocorre no evento `click`. `app/templates/base.html:345-356`
- Partir de Todas as empresas e selecionar E mantém o atalho Raio-X ausente até submeter o filtro. `app/templates/ponto/fechamento.html:53-60,89`

## 3. SEMÂNTICA

| Etapa | Escritor ou leitor |
|---|---|
| Chegada | `_seletores_folha` resolve o GET e a seleção visível. `app/folha/views.py:88-113` |
| Formulário | Os seletores recebem o trio resolvido. `app/templates/folha/index.html:95-129` `app/templates/folha/exportar.html:28-49` |
| Prévia | HTMX envia o trio e `dias_que_seguram` classifica a competência. `app/folha/views.py:348-361` |
| POST | Os campos do formulário principal ou os ocultos da prévia fornecem o trio. `app/templates/folha/index.html:87-137` `app/folha/views.py:465-475` |
| TXT | O POST sanitizado alimenta a classificação, a montagem, o nome e o registro do arquivo. `app/folha/views.py:134-158,204-210,260-303` |

Com corte 21, competência 11/2026 significa 21/10–20/11. O valor padrão da chegada continua sendo o mês civil. `app/ponto/janelas.py:22-45` `app/folha/views.py:93-105`

A prévia antiga é removida quando os seletores mudam. Os formulários ficam independentes e o TXT utiliza os parâmetros efetivamente submetidos. O contraexemplo do POST contendo a empresa anterior permanece corrigido. `app/templates/folha/index.html:85-99` `app/templates/folha/exportar.html:23-27` `app/folha/tests/test_fechamento_para_folha.py:361-416`

TXT incorreto efetivamente gerado em produção [nao verificado].

## 4. VISIBILIDADE

| Entrada | Resultado na chegada |
|---|---|
| Usuário sem a ação necessária | Redirecionamento ao dashboard. `app/folha/views.py:117-122,480-482` |
| Empresa inexistente, inativa ou de diagnóstico | Empresa vazia, competência civil. `app/folha/views.py:95-105` `app/colaboradores/queries.py:78-87` |
| Empresa textual ou ID excessivo | Mesmo fallback. `app/core/sanitiza.py:11-27` |
| Empresa válida, mês 0 ou 13 | Mês civil. `app/core/sanitiza.py:30-31` |
| Empresa válida, ano fora de 2000–2100 | Ano civil. `app/core/sanitiza.py:34-35` |
| Somente empresa válida | Mês e ano civis. `app/folha/views.py:99-105` |
| Somente mês e ano | Empresa vazia, competência civil. `app/folha/views.py:99-105` |

**FILA 2 — Portas diretas com validações diferentes.**

- A prévia consulta `Empresa.objects.get` e converte mês e ano com `int`. Empresa inativa pode ser consultada e mês 13 pode provocar erro na janela. `app/folha/views.py:348-361` `app/ponto/janelas.py:22-33`
- O Raio-X entrega o ID bruto ao ORM. `empresa=lixo` pode falhar antes da validação de competência. `app/folha/views.py:622-626`
- O POST sanitiza competência, mas consulta o gerente geral de empresas. O Retrato também consulta esse gerente. `app/folha/views.py:134-145` `app/folha/views_retrato.py:149-166`

A visibilidade do dropdown é determinada pela atividade e pelo CNPJ. O RBAC verifica ações do usuário. `app/colaboradores/queries.py:78-87` `app/colaboradores/mixins.py:322-331`

O código SaaS configura isolamento por schema. Vazamento entre clientes e aplicação dessa configuração na produção [nao verificado]. `app/config/settings/saas.py:34-95`

## 5. CHEGADA SEM RECORTE

O menu das demais telas conserva o comportamento da main descrito no diff fornecido. Empresa vazia, mês e ano civis, sem prévia automática. `app/templates/base.html:259` `app/folha/views.py:93-105` `app/templates/folha/index.html:97` `app/templates/folha/exportar.html:30`

**FILA 3 — Custo automático.** Uma empresa válida na chegada dispara a classificação de exportação e o detalhamento individual dos dias retidos. `app/folha/views.py:361` `app/folha/fora_da_folha.py:150-178`

A prévia consulta o estado da porta. O disparo da medição e o registro da exportação pertencem ao caminho POST. `app/folha/porta_export.py:1367-1459` `app/folha/views.py:156-158,298-303`

Custo real para J.A [nao verificado].

## 6. CASCAS

- São duas cascas distintas. A autoridade `app_shell` fornece `base_tpl`. As telas Folha, Exportar, Fechamento e Retrato estendem diretamente `base.html`. `app/core/context_processors.py:194-210` `app/templates/folha/index.html:1` `app/templates/folha/exportar.html:1` `app/templates/ponto/fechamento.html:1` `app/templates/folha/retrato_folha.html:1`
- Os blocos novos do menu ficam vazios nas demais telas administrativas. O ouvinte retorna quando inexiste formulário associado. `app/templates/base.html:259,345-348`
- O Retrato mantém seu formulário durante as substituições parciais HTMX. O selo exercita trocas sucessivas da empresa e competência. `app/templates/folha/retrato_folha.html:36-55` `app/folha/tests/test_fechamento_para_folha.py:282-331`
- Voltar pelo navegador pode reconstruir o recorte original da URL. O `pageshow` força recarga em restauração do cache e a URL prevalece sobre a preferência. Permanece na fila 1. `app/static/pwa.js:431` `app/folha/views_retrato.py:155-159`

Smoke de restauração pelo navegador, página inteira inserida por HTMX e WebView [nao verificado].

## 7. RAIO-X

| Caso | Resultado |
|---|---|
| Troca em Exportar | Limpa prévia e Raio-X, cancela a resposta pendente. `app/templates/folha/exportar.html:23-27` |
| Prévia e Raio-X simultâneos | Sincronizações independentes. `app/templates/folha/exportar.html:24,56` |
| Dois cliques em Exportar | `hx-sync` substitui a requisição anterior. `app/templates/folha/exportar.html:56` |
| Dois cliques na gaveta | Apenas a abertura vigente escreve. `app/templates/core/_drawer_generico.html:12-48` |
| Fechar e reabrir com outro recorte | Resposta e erro antigos são descartados. `app/templates/core/_drawer_generico.html:30-48,83-89` |
| Todas as empresas | Exportar devolve mensagem de seleção e Folha exige empresa. `app/folha/views.py:622-626` `app/templates/folha/index.html:34-38` |
| Cabeçalho | A razão social passa por `escape` no produtor comum do fragmento. `app/folha/views.py:674-678` |

### BLOQUEIA 1 — Troca de recorte com a gaveta ainda aberta

Contraexemplo deduzido do código.

1. Abrir Raio-X de E, 11/2026. `app/templates/folha/index.html:30-38`
2. Alcançar pelo teclado o seletor de mês e trocar para outubro. A gaveta utiliza uma sobreposição visual e os campos da página continuam habilitados. `app/templates/core/_drawer_generico.html:3-9,16-22` `app/templates/folha/index.html:91-129`
3. A troca limpa somente a prévia. A abertura do Raio-X permanece vigente e sua resposta de novembro ainda pode ser escrita. `app/templates/folha/index.html:91-92` `app/templates/core/_drawer_generico.html:30-31`

O contrato de acompanhar toda troca de recorte permanece incompleto nesse caminho. A reprodução pelo teclado em navegador [nao verificado].

## 7b. GAVETA GENÉRICA

### Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Prevalece a última abertura. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha | Mesmo comportamento. `app/templates/folha/_retrato_barra.html:74` `app/templates/folha/_retrato_lista.html:61` `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O callback ativa o script somente na abertura vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, arquivados e validação em lote | A abertura superada perde o direito de escrever. `app/templates/chamados/meu_atendimento.html:45` `app/templates/chamados/painel_gestao.html:17,435` |
| Atendimento, Raio-X | O callback instala os eventos das linhas vigentes. `app/templates/chamados/painel_gestao.html:647-660` `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites | As aberturas iniciais passam pela proteção. `app/templates/holerite/_quadrinho_celula.html:17` `app/templates/holerite/historico_lotes.html:7` `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229` `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86` `app/templates/colaboradores/partials/_ps_linha.html:4` `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro | O consumidor da promessa verifica `corpo` antes de restaurar o calendário. `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O callback inicializa o mapa da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

A restauração de posição pode provocar outra abertura durante o evento `contexto-volta:conteudo`. A verificação posterior ao evento protege o retorno da primeira promessa. `app/templates/core/_posicao_volta.html:144-165` `app/templates/core/_drawer_generico.html:42-43`

Dependência legítima de executar uma resposta superada depois de fechar [nao verificado].

### BLOQUEIA 2 — Escritores concorrentes fora da proteção

Há produtores efetivos capazes de substituir o conteúdo da abertura vigente.

**Contraexemplo em Postos**

1. Abrir posto A e solicitar um vínculo ou desvínculo. `app/templates/colaboradores/postos.html:65,129-136`
2. Fechar a gaveta e abrir posto B. `app/templates/core/_drawer_generico.html:83-89` `app/templates/colaboradores/postos.html:65`
3. O POST de A retorna seu painel, e `reinjeta` busca o corpo global e escreve nele. O B pode estar selecionado na lista enquanto o painel exibe A. `app/colaboradores/views.py:693-746` `app/templates/colaboradores/postos.html:63-65,94-101`

**Contraexemplo em Holerites**

O DP inicia a análise de um lote, fecha a gaveta e abre o quadrinho de outra empresa. O POST anterior conserva como alvo `#drawer-geral-corpo`. Seu retorno contém o progresso ou a prévia do lote anterior, podendo substituir o conteúdo sob o título da empresa posterior. Há formulário de publicação com o ID daquele lote. `app/templates/holerite/_lote_drawer.html:17-19` `app/templates/holerite/_quadrinho_celula.html:17` `app/holerite/views.py:1724-1735` `app/templates/holerite/_lote_progresso.html:120-124`

O HTMX local conserva o alvo no contexto da requisição. A identidade criada por s15 é verificada somente dentro da cadeia de `abrirDrawer`. `app/core/tests/vendor/htmx-1.9.10.min.js:1` `app/templates/core/_drawer_generico.html:23-48`

São caminhos preexistentes, com mistura de conteúdo ainda possível após a cura compartilhada. Ocorrência real ou publicação de lote errado [nao verificado].

Outros escritores diretos encontrados:

- Mapas escrevem título e corpo sem trocar a identidade da abertura. `app/templates/chamados/fio_colaborador.html:312-318` `app/templates/chamados/painel_gestao.html:606-612` `app/static/js/geo-colab-map.js:33-44`
- Buscas internas de arquivados escrevem no corpo global quando recebem resposta. Ativação desses scripts pelo fluxo normal da gaveta [nao verificado]. `app/templates/chamados/partials/_busca_arquivados.html:64-72` `app/templates/chamados/partials/_meus_arquivados.html:45-52`

### FILA 8 — Reinjeção do script e cobertura das duas cascas

Ambas incluem o mesmo partial, portanto recebem a cura. `app/templates/base.html:416` `app/templates/base_app.html:154`

Se o script executar novamente no mesmo documento, reinicializa `aberturaDrawerAtual` e registra ouvintes adicionais. Uma abertura pendente pode ser invalidada pela reinicialização. Dois ouvintes de Escape também podem fechar o lightbox e a gaveta no mesmo gesto. `app/templates/core/_drawer_generico.html:12,90-97,138-140`

Reinserção efetiva preservando a gaveta anterior em produção [nao verificado].

## 8. SELO

O anexo informa **50 testes verdes, RED de s15 com quatro falhas e dez mutantes mortos**, dos quais cinco pertencem à cura da gaveta. `x_3_red_mutantes.txt:1-12` [nao verificado]

Os novos testes mordem pela regra: [nao verificado]

- Identidade do fragmento preservada após resposta atrasada.
- Ausência de callback e evento da abertura superada.
- Promessa antiga resolvida com `undefined`.
- Uma única escrita e sequência correta de processamento na abertura vigente.

`app/folha/tests/test_fechamento_para_folha.py:592-603,635-652`

**FILA 4 — Fixture impossível pelo produtor vivo.** A retenção `nao_aprovado` continua sendo fabricada pelo mock para fazer nascer uma seta. O juiz declara aprovação como consequência da geração e deixou de emitir esse motivo. `app/folha/tests/test_volta_do_fechamento.py:186-193` `app/folha/export.py:879-892,968-972`

**FILA 5 — Limites do selo.** As empresas da fixture são representáveis pelo modelo. Os testes novos entregam fragmentos reais, mas a elegibilidade é fabricada nos testes de prévia, o POST é interceptado e a preferência testada usa chave artificial. `app/colaboradores/models.py:40-44` `app/folha/tests/test_fechamento_para_folha.py:164-207,398-416,567-574`

## 9. CLASSES HISTÓRICAS

**FILA 6 — Competência civil e relógio.** Em 25/12/2026, com corte 21 e somente empresa no GET, a Folha seleciona 12/2026 enquanto `janela_atual` responde 01/2027. O desvio segue registrado no juiz K8. `app/folha/views.py:93-105` `app/ponto/janelas.py:36-45,72-75` `app/core/juizes.py:837`

Permanece também a leitura independente do relógio entre classificação e detalhamento dos dias. `app/folha/fora_da_folha.py:141-152` `app/folha/export.py:1432-1439`

**FILA 7 — Comentário falso.** O Retrato afirma estar fora do menu, embora seja o destino de Fechamento. `app/templates/folha/retrato_folha.html:26` `app/templates/base.html:153`

| Classe histórica | Resultado |
|---|---|
| Segundo juiz do seletor | Chegadas consolidadas em `_seletores_folha`. Fila 6. |
| Derivação paralela | Bloqueios 1 e 2, fila 1. |
| Relógio fora da borda | Fila 6. |
| Selo sem mordida | Filas 4 e 5. |
| Campo com dois significados | Fila 6. |
| Órfão deixado pela volta | Fila 4. |
| Comentário falso | Fila 7. |

**Veredito:** o clique do aval e o bloqueio anterior estão corrigidos no código. A gaveta ainda admite divergência por troca de recorte sem fechamento e por escritores concorrentes que escapam à identidade da abertura. `app/templates/folha/index.html:34-38,91-99` `app/templates/core/_drawer_generico.html:12-48` `app/templates/colaboradores/postos.html:94-101`

Identidade Git do hash, execução independente da suíte e efeitos em produção [nao verificado]. [nao verificado]

## 18/12 22:14 · sessao c1f151c4036d · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e sessao rodar selo integral | onde: bin/disjuntor.py:2930

## 1. Diff por função

| Local | Alteração |
|---|---|
| `bin/disjuntor.py:2930` | `_b4_transicao` concentra a observação e a transição de estado sob a mesma trava nas duas portas. Remove somente `b4_para` quando desarmada. |
| `bin/disjuntor.py:2958` | Recupera a observação e o AVISO quando o estado está indisponível. Confere `gravou` e registra a falha de desarme. |
| `bin/disjuntor.py:2972` | `b4_decide` utiliza a transição comum e preserva a negativa do Agent com escada armada. |
| `bin/disjuntor.py:2997` | `b4_stop` utiliza a mesma transição, com a guarda DIFF/apply e a autorização por handoff. |
| `bin/tests/test_hook_stop_vivo.sh:51` | Confere a existência do hook após a escolha da cópia. |
| `bin/tests/test_hook_stop_vivo.sh:59` | Exige RC 0 e decisão recém-gravada na trilha temporária. O silêncio exige `ALLOW fila 1 vazia`. |
| `bin/tests/test_disjuntor.sh:747` | Rearme serial com reset absoluto fixo. |
| `bin/tests/test_disjuntor.sh:767` | Testemunhas novas de concorrência, indisponibilidade, persistência e ilegibilidade. |
| `bin/tests/test_disjuntor.sh:1017` | Fotografia adicional dos logs após o controle e testes de execução defeituosa do hook copiado. |
| `bin/tests/test_disjuntor.sh:2623` | Mutantes adaptados ao redesenho e novas cobranças registradas no inventário. |

O auxiliar `_b4_desarma` foi retirado. A transição usa o escritor existente `_com_estado`. `bin/disjuntor.py:367`, `:2930`.

## 2. RED e cura

Os casos foram executados com `python -B` e `PYTHONDONTWRITEBYTECODE=1`, extraindo as funções do selo candidato e utilizando cópias temporárias dos instrumentos.

**Base:** 11 passaram e quatro falharam.

**Cura:** 15 passaram.

| Caso | RC base | RC cura | Referência |
|---|---:|---:|---|
| `escada_rearme_concorrente` | 1 | 0 | `bin/tests/test_disjuntor.sh:767` |
| `escada_estado_indisponivel` | 1 | 0 | `bin/tests/test_disjuntor.sh:836` |
| `escada_desarme_sem_gravar` | 1 | 0 | `bin/tests/test_disjuntor.sh:866` |
| `escada_rearme_ilegivel` | 0 | 0 | `bin/tests/test_disjuntor.sh:914` |
| `hook_stop_vivo_execucao` | 1 | 0 | `bin/tests/test_disjuntor.sh:1041` |
| `hook_stop_vivo_isolado` | 0 | 0 | `bin/tests/test_disjuntor.sh:1017` |
| `escada_rearme` | 0 | 0 | `bin/tests/test_disjuntor.sh:747` |
| `escada_cota` | 0 | 0 | `bin/tests/test_disjuntor.sh:687` |
| `escada_estado_sem_disparo` | 0 | 0 | `bin/tests/test_disjuntor.sh:954` |
| `escada_leitura` | 0 | 0 | `bin/tests/test_disjuntor.sh:975` |
| `escada_aviso_stop` | 0 | 0 | `bin/tests/test_disjuntor.sh:1003` |
| `escada_aviso_precisao` | 0 | 0 | `bin/tests/test_disjuntor.sh:1011` |
| `b4` | 0 | 0 | `bin/tests/test_disjuntor.sh:623` |
| `b4_sem_freio` | 0 | 0 | `bin/tests/test_disjuntor.sh:1092` |
| `escada_palavra` | 0 | 0 | `bin/tests/test_disjuntor.sh:673` |

Saídas completas em [base.log](/tmp/tmp.tIZwwEjLUA/c4-prova/base.log) e [cura.log](/tmp/tmp.tIZwwEjLUA/c4-prova/cura.log).

### Diagnósticos do RED

**D2 — concorrência.** A base apresentou:

```text
Agent: disparo posterior apagado: {'sentinela': 42}
Stop: disparo posterior apagado: {'sentinela': 42}
```

A sincronização utiliza eventos de leitura, contenção da trava e conclusão do Stop concorrente. `bin/tests/test_disjuntor.sh:767`.

**D3 — estado indisponível e persistência.** A base apresentou:

```text
trava/80: Agent nao passou com AVISO novo [nao verificado]
trava/ilegivel: Agent nao passou com AVISO novo [nao verificado]
ilegivel/80: Agent nao passou com AVISO novo [nao verificado]
ilegivel/ilegivel: Agent nao passou com AVISO novo [nao verificado]
Agent: confirmacao da falha de desarme ausente
Stop: confirmacao da falha de desarme ausente
```

A falha de persistência foi reproduzida por `PermissionError` injetado no `os.replace` do estado. A testemunha verifica os bytes conservados no disco, a linha de diagnóstico, a tentativa seguinte e a exigência de novo handoff. `bin/tests/test_disjuntor.sh:836`, `:866`.

**D4 — RED já verde na base.** As cinco formas de ilegibilidade, partindo de disparo atendido, passaram também na base. A testemunha foi mantida e derruba os mutantes que condicionam o desarme à medida legível ou apagam as demais chaves. `bin/tests/test_disjuntor.sh:914`.

**D5 — execução do selo.** A base aceitou os quatro hooks defeituosos com RC 0. Saída na cura:

```text
ausente: selo vermelho (rc=1)
rc: selo vermelho (rc=1)
sem_decisao: selo vermelho (rc=1)
raiz_errada: selo vermelho (rc=1)
CASO hook_stop_vivo_execucao rc=0
```

O controle com hook que efetivamente decide também passou. A testemunha de isolamento passou na base e na cura. `bin/tests/test_disjuntor.sh:1017`, `:1041`.

## 3. Mutantes executados

**37 mutantes, 37 casos vermelhos**, com âncoras encontradas e código mutado sintaticamente válido. [mutantes.log](/tmp/tmp.tIZwwEjLUA/c4-prova/mutantes.log).

| Mutante e regra retirada | Caso que falhou | RC | Declaração |
|---|---|---:|---|
| `escada-observa-fora-trava` — observa antes da trava | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2643` |
| `escada-stop-desarma-medida-velha` — remove pela observação anterior | `escada_rearme_concorrente` | 1 | `bin/tests/test_disjuntor.sh:2650` |
| `escada-aviso-apos-estado` — posterga AVISO para após operação falível | `escada_estado_indisponivel` | 1 | `bin/tests/test_disjuntor.sh:2658` |
| `escada-descarte-gravou` — descarta confirmação da gravação | `escada_desarme_sem_gravar` | 1 | `bin/tests/test_disjuntor.sh:2670` |
| `escada-so-desarma-legivel` — conserva disparo com cota ilegível | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2671` |
| `escada-apaga-estado` — substitui `pop` por `clear` | `escada_rearme_ilegivel` | 1 | `bin/tests/test_disjuntor.sh:2672` |
| `escada-cota-limiar-estrito` — troca `>=` por `>` | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2627` |
| `escada-cota-igual` — troca `>=` por `==` | `escada_cota` | 20 | `bin/tests/test_disjuntor.sh:2632` |
| `hook-stop-vivo-sem-rc` — descarta RC do hook | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2677` |
| `hook-stop-vivo-sem-trilha` — dispensa decisão na trilha | `hook_stop_vivo_execucao` | 1 | `bin/tests/test_disjuntor.sh:2678` |
| `hook-stop-vivo-raiz-sem-base` — usa raiz julgada na fase sem base | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2679` |
| `hook-stop-vivo-copia-inexistente` — aponta para hook ausente | `hook_stop_vivo_isolado` | 5 | `bin/tests/test_disjuntor.sh:2676` |
| `escada-stop-sem-guarda` — retira proteção DIFF/apply | `escada_cota` | 22 | `bin/tests/test_disjuntor.sh:2623` |
| `escada-cota-limiar-99` — sobe limiar para 99 | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2626` |
| `escada-cota-ilegivel-arma` — arma com medida ilegível | `escada_cota` | 14 | `bin/tests/test_disjuntor.sh:2628` |
| `escada-cota-sem-ramo` — retira acionamento por cota | `escada_cota` | 4 | `bin/tests/test_disjuntor.sh:2631` |
| `escada-rearme-agent` — retira desarme do Agent | `escada_rearme` | 4 | `bin/tests/test_disjuntor.sh:2633` |
| `escada-rearme-stop` — retira desarme do Stop | `escada_rearme` | 8 | `bin/tests/test_disjuntor.sh:2634` |
| `escada-estado-regrava` — força gravação desnecessária | `escada_estado_sem_disparo` | 1 | `bin/tests/test_disjuntor.sh:2635` |
| `escada-cota-rele-agent` — relê medida no Agent | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2636` |
| `escada-cota-rele-stop` — relê medida no Stop | `escada_leitura` | 1 | `bin/tests/test_disjuntor.sh:2637` |
| `escada-stop-aviso-calado` — retira AVISO do Stop | `escada_aviso_stop` | 2 | `bin/tests/test_disjuntor.sh:2642` |
| `escada-aviso-arredonda` — arredonda a medida | `escada_aviso_precisao` | 2 | `bin/tests/test_disjuntor.sh:2673` |
| `hook-stop-vivo-sem-raiz` — retira raiz temporária | `hook_stop_vivo_isolado` | 1 | `bin/tests/test_disjuntor.sh:2674` |
| `hook-stop-vivo-base-escapa` — dispensa cópia na ausência da base | `hook_stop_vivo_isolado` | 6 | `bin/tests/test_disjuntor.sh:2675` |
| `escada-sem-palavra` — retira gatilho pela palavra | `escada_palavra` | 2 | `bin/tests/test_disjuntor.sh:2680` |
| `escada-qualquer-lugar` — aceita palavra em qualquer posição | `escada_palavra` | 5 | `bin/tests/test_disjuntor.sh:2681` |
| `escada-le-harness` — aceita mensagem do harness | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2682` |
| `escada-le-tool-result` — aceita resultado de ferramenta | `escada_palavra` | 3 | `bin/tests/test_disjuntor.sh:2683` |
| `freio-religado-agent` — volta freio gradual do Agent | `b4_sem_freio` | 1 | `bin/tests/test_disjuntor.sh:2594` |
| `freio-religado-codex` — volta freio do Codex | `b4_sem_freio` | 5 | `bin/tests/test_disjuntor.sh:2597` |
| `freio-religado-estado` — volta indicação de freio | `b4_sem_freio` | 11 | `bin/tests/test_disjuntor.sh:2600` |
| `b4-aviso-calado` — suprime AVISO numérico | `b4_sem_freio` | 2 | `bin/tests/test_disjuntor.sh:2601` |
| `P5-diff-cala-tudo` — suspende também negativa B4 | `b4` | 23 | `bin/tests/test_disjuntor.sh:2869` |
| `P6-nan-na-cota` — aceita NaN no leitor | `b4` | 5 | `bin/tests/test_disjuntor.sh:2872` |
| `P6-nan-na-statusline` — aceita NaN no produtor | `b4` | 16 | `bin/tests/test_disjuntor.sh:2873` |
| `P7-tipo-solto` — dispensa validação do payload | `b4` | 18 | `bin/tests/test_disjuntor.sh:2874` |

## 4. Limite aceito em D3

**Se a gravação falhar e nenhuma nova observação desarmada ocorrer antes do retorno a 98%, a autorização antiga ainda vale.** A falha fica registrada na trilha e a próxima observação desarmada tenta remover novamente o disparo. `bin/disjuntor.py:2959`, `:2967`, `:3006`.

## 5. Conferência final

- LEI-AKITA: origem `escada`, testemunha `ler_cota_e_reset`, portas `b4_decide` e `b4_stop`. Juízes novos: 0. `bin/disjuntor.py:2820`, `:2913`, `:2972`, `:2997`.
- Inventário de casos, controles e mutantes conferido, sem nomes ausentes ou duplicados. `bin/tests/test_disjuntor.sh:2982`.
- `bash -n` e `git diff --check` passaram. O diff contém os três arquivos autorizados.
- `find` em `bin/` e `app/` retornou vazio para `__pycache__`.
- Cópia sem commit. [nao verificado]

**Pendências:** selo integral, execução da fila integral de controles e mutantes, certificação pelo Code, opus final e APROVA-DIFF [nao verificado]. B5 permanece para após o pouso da LIMPEZA-3-ORIGEM, conforme D6 do brief. [nao verificado]

A ocorrência dos cenários em produção permanece [nao verificado].

## 18/12 22:13 · sessao efbae5ae4609 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: medir o impacto e corrigir a alimentação do juiz histórico | onde: app/ponto/turnos.py:1950

A cópia contém a B3 descrita no anexo. A confirmação criptográfica do HEAD está [nao verificado], pois a cópia não contém `.git`.

## 1. Causa

**Hipótese confirmada, com um segundo defeito no consumo do mapa.**

O caminho completo é:

| Sítio | Comportamento |
|---|---|
| `app/ponto/turnos.py:1864` | `turnos_do_colab` consulta o histórico. |
| `app/ponto/turnos.py:3222` | O carregador fornece `marcos_dna_periodo`. |
| `app/escala/utils.py:85` | O mapa contém exclusivamente dias com DNA e marcos preenchidos. |
| `app/ponto/turnos.py:1926` | O dono de cada dia é consultado corretamente. |
| `app/ponto/turnos.py:1898` | Os marcos de reserva saem dos atributos crus do template, via `marcos_do_template`. |
| `app/ponto/turnos.py:1950` | O segmento entrega esses marcos e o mapa ao pareador. |
| `app/ponto/turnos.py:1218` | `_ivm_de` procura a pausa pela data civil da batida. |

No sábado do teste, o template declara 09–18, pausa 12–13. A S12:01 está a um minuto da pausa e a 181 minutos da borda mais próxima do template. O pareador a consome como interna. O turno permanece aberto e `_completude` contabiliza zero saídas externas, produzindo `incompleto 0<1`. `app/ponto/tests/test_completude_marcos_do_dia.py:25`, `app/ponto/turnos.py:1366`, `app/ponto/management/commands/reconciliar_fantasmas.py:111`.

**Preencher o mapa sozinho é insuficiente.** Mesmo se receber `(08:00, 12:00, None, None)`, `_ivm_de` encontra `_cand` vazio e retorna a pausa crua do template. O empate de distância entre pausa e borda continua favorecendo a pausa. `app/ponto/turnos.py:1218–1224`, `app/ponto/turnos.py:1371`.

## 2. Decisão pela lei viva

**DECIDIDO PELA LEI L-001, L-020 e CLAUDE.md seção 4 — defeito do juiz.**

| Situação | Autoridade |
|---|---|
| Dia sem célula | Vínculo dono do dia, consultando os marcos do dia da semana. `app/escala/alimentacao.py:255`, `app/escala/models.py:335`, `app/escala/models.py:1280`. |
| Célula com marcos | DNA congelado. `app/escala/models.py:1271`. |
| Célula existente com marcos nulos | A previsão conserva seu contrato de consulta ao template. A pausa declarada para o realizado é vazia. `app/escala/models.py:1282`, `app/escala/models.py:1349`. |

A distinção do terceiro caso é expressa no corte RESPOSTAS-COERENCIA-1.5, que preserva a previsão com pausa do template quando os marcos são nulos. A regra R4 de `intervalo_do_dia` impede descontar do realizado uma pausa que a célula jamais declarou. `app/docs/CORTES.md:555`, `app/escala/models.py:1282–1311`.

### Portas de produção

**Batida apurável sem célula é um estado alcançável.**

- A API consulta o vínculo e registra a batida pela porta comum. `app/api/views_core.py:575`, `app/api/views_core.py:648`.
- PWA e regularização externa também alimentam essa porta. `app/ponto/services/triagem_batida.py:713`, `app/chamados/services/regularizacao_ext.py:53`.
- `registrar_batida` cria a batida sem exigir célula. `batidas_apuraveis` seleciona pelo estado de retratação, colaborador e instantes. `app/ponto/registro_batida.py:171–230`, `app/ponto/turnos.py:3017`.
- O cartório retorna quando falta célula. O núcleo pode materializar o turno independentemente dela. `app/ponto/services/cartorio.py:2415`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:90`.
- A geração de células tem janela limitada e condições de exclusão. A regeneração também pode encontrar competência lavrada e preservar um buraco. `app/ponto/management/commands/gerar_celulas.py:290`, `app/ponto/portas/celula.py:336`, `app/ponto/portas/celula.py:1460`.

**Célula existente com marcos nulos também é alcançável.** `montar_dna` declara marcos quando `trabalha is True`. Folga e dia indefinido podem produzir DNA com marcos nulos, inclusive pelas portas de geração e edição humana. `app/ponto/management/commands/gerar_celulas.py:73–109`, `app/ponto/portas/celula.py:729`, `app/ponto/portas/celula.py:1465`.

A existência de ocorrências concretas dessas duas classes nas competências 10, 11 e 12 está [nao verificado].

## 3. Quem mais lê e qual o risco

`turnos_do_colab`, `dia_das_batidas`, o julgamento de uma batida reapresentada e a leitura em lote convergem para o mesmo carregador histórico. `app/ponto/turnos.py:1876`, `app/ponto/turnos.py:3051`, `app/ponto/turnos.py:3091`, `app/ponto/turnos.py:3358`.

| Família potencialmente afetada | Leitores |
|---|---|
| Núcleo e alertas | `app/ponto/nucleo.py:40`, `app/ponto/signals.py:19`, `app/ponto/management/commands/processar_alertas_turno.py:67` |
| Faltas e abandono | `app/escala/servico_jornada.py:249`, `app/ponto/management/commands/marcar_abandono_provisorio.py:54` |
| Chamados e disputas | `app/chamados/juizes.py:464`, `app/chamados/juizes.py:2458`, `app/chamados/services/disputa_emissao.py:783` |
| Espelho, API, calendário e PDF | `app/ponto/services/espelho.py:483`, `app/api/views.py:1418`, `app/colaboradores/services/calendario.py:355`, `app/relatorios/pdf_espelho.py:252` |
| Esmeril e diagnóstico de escala | `app/ponto/services/esmeril_espelho.py:107`, `app/ponto/services/esmeril_espelho.py:186`, `app/escala/detector_proposta.py:65`, `app/escala/regua_defesa.py:353` |
| Fechamento | `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/ponto/services/fechamento.py:1487` |

### Motor e dinheiro

O motor utiliza o mesmo fornecedor `marcos_dna_periodo` e o mesmo pareador por dois caminhos:

- `turnos_via_autoridade`. `app/ponto/motor_calculo_v2.py:501–522`.
- `MotorBase._turnos_do_juiz`, via `turnos_de_batidas`. `app/ponto/motor_calculo_v2.py:970–998`, `app/ponto/turnos.py:1526`.

Uma alteração restrita à alimentação de `_turnos_do_colab_puro` deixa esses dois caminhos com sua alimentação atual. Uma alteração no fornecedor compartilhado ou no pareador pode modificar períodos e dinheiro. O próprio contrato da 4-tupla documenta esse risco. `app/escala/utils.py:36–39`.

Há também efeito potencial sobre dinheiro pelo fechamento, pelas sobras de turnos e pela materialização de `turnos_abertos`. Este último participa das retenções do export. `app/ponto/services/fechamento.py:603`, `app/ponto/services/fechamento.py:1273`, `app/folha/export.py:945`, `app/folha/export.py:1096`.

O TXT lê os fechamentos gravados. Qualquer diferença efetiva em competência entregue precisa observar L-092 com a emenda L-113, preservando a fotografia anterior e medindo o impacto. `app/folha/export.py:830–849`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:160`.

Dias, valores, rubricas e competências efetivamente afetados pela cura estão [nao verificado].

## 4. Cura menor na origem

A classe da cura é **alimentar o juiz com a autoridade do dia da jornada**, preservando os estados distintos de existência da célula. `CLAUDE.md:11–21`, `CLAUDE.md:126–132`.

Sítios da cura:

1. `_turnos_do_colab_puro`, em `app/ponto/turnos.py:1922` e `app/ponto/turnos.py:1950`. Completar a alimentação histórica consultando `EC.marcos_do_dia` do vínculo dono quando faltar célula, com DNA soberano quando existir.
2. `parear_turnos`, em `app/ponto/turnos.py:1218`. Distinguir resposta explícita de ausência de pausa de ausência de informação. Para célula existente com marcos nulos, respeitar `EC.pausas_do_dia`. `app/escala/models.py:1313–1355`.
3. Os consumidores dos marcos precisam respeitar o dia da jornada durante a travessia da meia-noite. Revisar `_ivm_de`, `_bm_de`, `_vespera` e o teto do fechamento. `app/ponto/turnos.py:1218`, `app/ponto/turnos.py:1226`, `app/ponto/turnos.py:1287`, `app/ponto/turnos.py:1437`, `app/docs/LEIS.md:119`.

A cura necessita preservar os caminhos de intervalo por duração e segundo intervalo, que hoje têm guardas próprias. `app/ponto/turnos.py:1208`, `app/ponto/turnos.py:1954`, `app/escala/models.py:290`.

### Casos adicionais pela regra

| Caso | Resultado exigido | Mutante derrubado |
|---|---|---|
| Sábado com DNA congelado 08–12 sem pausa, template 09–18 com pausa 12–13. E08 S12:01. | Um turno fechado, respeitando o DNA. | Sobrescrever DNA pelo template vivo ou recuperar pausa do template quando a pausa do dia é vazia. `app/ponto/turnos.py:1221`. |
| Célula com `dna.marcos=null`, template e override declarando pausa 12–13. E08 S12:01, sem ata declarando pausa. | Saída externa fecha o turno, sem inventar pausa. | Equiparar célula existente sem marcos a célula ausente. `app/escala/models.py:1349`. |
| Sexta 23–09, pausa 07–08, sábado com override 08–12 sem pausa. E23 sexta, S07 E08 S09 sábado. | Um turno de sexta, com pausa interna 07–08. | Consultar os marcos de sábado para julgar a continuação da jornada de sexta. `app/ponto/turnos.py:1219`, `app/ponto/turnos.py:1227`, `app/docs/LEIS.md:119`. |

A execução desses três casos e seus mutantes está [nao verificado]. O teste de entrada na madrugada pertencente à véspera já existe em `app/ponto/tests/test_completude_marcos_do_dia.py:70`.

### Destino da B3

**Conservar a B3 na cópia pendente e manter o bloqueio.** O reconciliador consulta o histórico inteiro e emprega a completude como diagnóstico. O núcleo decide o encerramento. `app/ponto/management/commands/reconciliar_fantasmas.py:91`, `app/ponto/management/commands/reconciliar_fantasmas.py:179`, `app/ponto/management/commands/reconciliar_fantasmas.py:224`.

A origem da regressão está fora da lista de arquivos do brief f17. O encaixe técnico proposto é a obra existente MOTOR-LE-O-TURNO, que já possui o assunto do dia do par, como dependência do pouso da B3, sujeito à medida da ENTRADA-DE-OBRA. `app/docs/BACKLOG.md:2132`, `app/docs/BACKLOG.md:2538`.

A obrigação de corrigir a regressão permanece pelo portão de pouso. `CLAUDE.md:162–170`. Reintroduzir o pareamento com marcos fixos de d0 faria retornar o defeito histórico cobrado pelo RED da B3, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119`.

## 5. ENTRADA-DE-OBRA

- **Já faz?** A fonte dos marcos por dia já existe. A alimentação histórica perde sua resposta quando falta célula, e o pareador perde a ausência explícita de pausa. `app/escala/models.py:335`, `app/ponto/turnos.py:1898`, `app/ponto/turnos.py:1218`.
- **Quanto afeta?** [nao verificado]. O placar raspado demonstra uma regressão de teste. Não fornece população afetada em produção. [nao verificado]
- **Cabe na origem?** Sim, pela alimentação e pelo consumo dos marcos no juiz existente. `app/ponto/turnos.py:1950`, `app/ponto/turnos.py:1218`. Abrir uma fatia adicional depende da medida prevista em `CLAUDE.md:233–238`.

### Sonda somente leitura

A sonda usa as competências das empresas, o universo apurável e o dia atribuído pelo juiz atual. Consulta o histórico inteiro para preservar a vizinhança das jornadas noturnas. `app/ponto/janelas.py:66`, `app/ponto/turnos.py:2992`, `app/ponto/turnos.py:3140`.

Compara duas alimentações experimentais no mesmo pareador:

- `marcos_do_dia` literal, inclusive sua resposta para célula nula.
- Marcos respeitando também a soberania da célula nula quanto à pausa e à ausência de marcos declarados. `app/escala/models.py:1245`, `app/escala/models.py:1313`.

A alteração experimental ocorre exclusivamente na memória do processo. Ela permite medir a sensibilidade aos marcos e à ausência explícita de pausa. O resultado final da cura, inclusive uma eventual alteração da ancoragem noturna e dos modos de intervalo, continua [nao verificado].

Envelope existente: `bin/sonda_leitura.sh:233–241`. Sonda preparada por leitura, execução [nao verificado].

```python
import inspect
from collections import defaultdict
from copy import copy
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction

from colaboradores.models import Colaborador
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    vinculo_do_dia,
)
from ponto.janelas import janela_fechamento
from ponto import turnos as juiz

MESES = (10, 11, 12)
ANO = 2026

# Executa uma variante exclusivamente em memoria do pareador real.
# app/ponto/turnos.py:1218-1232
fonte = inspect.getsource(juiz.parear_turnos)

for funcao, fornecedor in (
    ("_ivm_de", "_sonda_pausas"),
    ("_bm_de", "_sonda_bordas"),
):
    trecho = f"    def {funcao}(b):\n"
    assert fonte.count(trecho) == 1
    fonte = fonte.replace(
        trecho,
        trecho
        + "        dia = timezone.localdate(b.timestamp)\n"
        + f"        if dia in {fornecedor}:\n"
        + f"            return {fornecedor}[dia]\n",
    )

codigo_pareador = compile(fonte, "<sonda-pareador>", "exec")
codigo_corpo = compile(
    inspect.getsource(juiz._turnos_do_colab_puro),
    "<sonda-corpo>",
    "exec",
)


def contrafactual(cid, marcos, pausas):
    # Isola a alimentacao experimental no corpo historico.
    contexto = dict(vars(juiz))
    contexto["_sonda_pausas"] = {
        dia: [hora for par in pares for hora in par]
        for dia, pares in pausas.items()
    }
    contexto["_sonda_bordas"] = {
        dia: [hora for hora in m[:2] if hora is not None]
        for dia, m in marcos.items()
    }

    exec(codigo_pareador, contexto)
    pareador = contexto["parear_turnos"]

    def parear_com_marcos(*args, **kwargs):
        mapa = dict(kwargs.get("marcos_por_dia") or {})
        mapa.update(marcos)
        kwargs["marcos_por_dia"] = mapa
        return pareador(*args, **kwargs)

    contexto["parear_turnos"] = parear_com_marcos
    exec(codigo_corpo, contexto)

    with patch.object(
        juiz,
        "_turnos_do_colab_puro",
        contexto["_turnos_do_colab_puro"],
    ):
        return juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))


def assinatura_por_dia(resposta):
    turnos, dias = resposta
    resultado = defaultdict(set)

    # Inclui toda PK apuravel, inclusive marca sem reclamante.
    # app/ponto/turnos.py:3105
    for pk, dia in dias.items():
        resultado[dia].add(("batida", pk))

    for turno in turnos:
        resultado[turno.data_turno].add((
            "turno",
            getattr(turno.entrada, "pk", None),
            getattr(turno.saida, "pk", None),
            tuple(b.pk for b in turno.batidas),
            turno.aberto,
            turno.cross_meianoite,
        ))

    return resultado


@lru_cache(maxsize=None)
def janelas(empresa_id):
    return {
        mes: janela_fechamento(mes, ANO, empresa_id)
        for mes in MESES
    }


def mes_do_dia(dia, empresa_id):
    for mes, (ini, fim) in janelas(empresa_id).items():
        if ini <= dia <= fim:
            return mes
    return None


def override_diferente(te, dia):
    # Consulta a mesma autoridade com e sem HPD,
    # em copia do objeto, sem save.
    if not te._override_do_dia(dia):
        return False

    template = copy(te)
    template.horarios_por_dia = {}

    return (
        te.marcos_do_dia(dia),
        te.pausas_do_dia(dia),
    ) != (
        template.marcos_do_dia(dia),
        template.pausas_do_dia(dia),
    )


contagem = defaultdict(set)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
        )

    ids = (
        juiz.batidas_apuraveis(None)
        .order_by()
        .values_list("colaborador_id", flat=True)
        .distinct()
    )

    colaboradores = (
        Colaborador.objects.filter(pk__in=ids)
        .order_by("pk")
        .values_list("pk", "empresa_id")
    )

    for cid, empresa_id in colaboradores.iterator(chunk_size=100):
        base = juiz._carregar_dias_das_batidas(
            [cid], None, None
        ).get(cid, ([], {}))

        dias_alvo = {
            dia: mes_do_dia(dia, empresa_id)
            for dia in set(base[1].values())
        }
        dias_alvo = {
            dia: mes
            for dia, mes in dias_alvo.items()
            if mes is not None
        }

        if not dias_alvo:
            continue

        ini, fim = min(dias_alvo), max(dias_alvo)
        celulas = celulas_do_periodo([cid], ini, fim)
        escalas = escalas_do_periodo_por_colab(
            [cid],
            ini,
            fim,
            mais=[
                c.escala_geradora_id
                for c in celulas.values()
                if c.escala_geradora_id is not None
            ],
        ).get(cid, ())

        candidatos = {}
        marcos_literais = {}
        pausas_literais = {}
        marcos_soberanos = {}
        pausas_soberanas = {}

        for dia, mes in dias_alvo.items():
            ec = vinculo_do_dia(
                cid, dia, escalas, celulas=celulas
            )

            if ec is None:
                continue

            if not override_diferente(ec.tipo_escala, dia):
                continue

            cel = celulas.get((cid, dia))

            if cel is None:
                classe = "a_sem_celula"
            elif (cel.dna or {}).get("marcos") is None:
                classe = "b_marcos_nulos"
            else:
                continue

            candidatos[dia] = (mes, classe)
            contagem[mes, classe, "total"].add((cid, dia))

            m = ec.marcos_do_dia(dia, celulas=celulas)
            marcos_literais[dia] = m

            pausas_literais[dia] = (
                ((m[2], m[3]),)
                if m[2] is not None and m[3] is not None
                else ()
            )

            if cel is None:
                marcos_soberanos[dia] = m
            else:
                marcos_soberanos[dia] = (None, None, None, None)

            pausas_soberanas[dia] = ec.pausas_do_dia(
                dia, celulas=celulas
            )

        if not candidatos:
            continue

        antes = assinatura_por_dia(base)

        literal = assinatura_por_dia(
            contrafactual(cid, marcos_literais, pausas_literais)
        )
        soberano = assinatura_por_dia(
            contrafactual(cid, marcos_soberanos, pausas_soberanas)
        )

        for dia, (mes, classe) in candidatos.items():
            if antes[dia] != literal[dia]:
                contagem[mes, classe, "mudam_marcos_do_dia"].add(
                    (cid, dia)
                )

            if antes[dia] != soberano[dia]:
                contagem[mes, classe, "mudam_celula_soberana"].add(
                    (cid, dia)
                )

for mes in MESES:
    for classe in ("a_sem_celula", "b_marcos_nulos"):
        print(f"COMP={mes:02d}/{ANO} CLASSE={classe}")

        for medida in (
            "total",
            "mudam_marcos_do_dia",
            "mudam_celula_soberana",
        ):
            dias_colab = contagem[mes, classe, medida]
            pks = sorted({cid for cid, _ in dias_colab})

            print(
                f"  {medida}"
                f" dias_colab={len(dias_colab)}"
                f" colabs={len(pks)}"
                f" pks={pks}"
            )

print("FIM")
```

A medida de mudança considera dia atribuído, composição das batidas, entrada, saída e estado aberto do turno. As intervenções são simultâneas nos dias candidatos de cada colaborador. O deslocamento de minutos e o efeito monetário ainda precisam de medida própria. `app/ponto/turnos.py:43`, `app/docs/CORTES.md:706`.

## 6. Perguntas de lei

**Zero.**

- LEI-AKITA 1 e 2 determinam origem única e consumidores da autoridade. `CLAUDE.md:11–16`.
- LEI-AKITA 4 determina aplicar a lei existente. `CLAUDE.md:19–21`.
- L-020 responde pela soberania do DNA. `app/docs/LEIS.md:71`.
- L-085 responde pelo dia da jornada noturna. `app/docs/LEIS.md:119`.
- W12X36-HPD responde pela prevalência dos horários por dia. `app/docs/CORTES.md:377`.
- RESPOSTAS-COERENCIA-1.5 e a regra R4 respondem pela distinção entre previsão e pausa declarada da célula nula. `app/docs/CORTES.md:555`, `app/escala/models.py:1282`.

Resta uma decisão técnica condicionada à medida de impacto. A regra de negócio está escrita. `CLAUDE.md:193–203`, `CLAUDE.md:233–238`.

## 18/12 22:09 · sessao 627593ddca7e · - · - · origem=Ronald (tmux)

**Item 2 — defeito do juiz.** A lei prevê a célula soberana e admite expressamente a consulta ao vínculo quando ela falta. `CLAUDE.md:120-132`, `app/docs/LEIS.md:71`, `app/escala/alimentacao.py:240-259`.

- **Sem célula:** o vínculo vigente continua respondendo pelo dia, pela autoridade `vinculo_do_dia`. `app/escala/alimentacao.py:281-298`. Seus marcos devem incorporar o override daquele dia. `app/escala/models.py:335-354,1245-1280`, `app/docs/CORTES.md:377`.
- **Célula com marcos nulos:** o previsto pode consultar o template, inclusive sua pausa, conforme `app/docs/CORTES.md:555`. Para julgar pausa efetivamente declarada, a célula existente com marcos nulos informa ausência de pausa. `app/escala/models.py:1282-1311,1336-1355`. Preservar os contratos distintos.

**Portas de produção:**

- API, inclusive retroativa, consulta o vínculo e grava pela porta comum. `app/api/views_core.py:575-590,648-662`. PWA também grava pela porta. `app/ponto/services/triagem_batida.py:713-727`. Regularização externa confirmada materializa batidas oficiais. `app/chamados/services/regularizacao_ext.py:37-72`.
- A porta comum cria a batida sem exigir célula. O universo apurável independe da sua existência. `app/ponto/registro_batida.py:171-230`, `app/ponto/turnos.py:2992-3024`.
- O signal de batida aciona o cartório, que retorna quando inexiste célula. O núcleo materializa o turno independentemente dela, sem fabricá-la para emitir eventos. `app/ponto/signals.py:97-114,167-171`, `app/ponto/services/cartorio.py:2415-2420`, `app/ponto/nucleo.py:40-71,90-97`.
- Embora todo dia com vínculo vigente deva ter célula, o gerador opera numa janela limitada e pula vínculos inativos no presente/passado. A regeneração pode barrar a criação em competência lavrada. `app/ponto/portas/celula.py:1422-1434,1460-1471,336-346`, `app/ponto/management/commands/gerar_celulas.py:290-300`.
- A geração e a edição humana produzem legitimamente DNA sem marcos em folga ou dia indefinido. `app/ponto/management/commands/gerar_celulas.py:73-109`, `app/ponto/portas/celula.py:729-759,1465-1471`, `app/escala/models.py:1399-1402`. A lei contempla folga trabalhada. `app/docs/LEIS.md:120`.

A ocorrência e frequência desses casos nas competências solicitadas permanecem **[nao verificado]**. Nenhuma pergunta de lei adicional necessária, conforme `CLAUDE.md:11-21`.

## 18/12 22:09 · sessao 458a5e4ac1de · - · - · origem=Ronald (tmux)

### Consumidores e impacto da cura

A correção em `_turnos_do_colab_puro` alcança tanto `turnos_do_colab` quanto `dia_das_batidas`, a consulta de uma batida reapresentada e o julgamento em lote. Todos convergem para `_carregar_dias_das_batidas`. `app/ponto/turnos.py:1876,3051,3091,3223,3358`.

Consumidores potencialmente afetados:

- Materialização dos turnos e alertas. `app/ponto/nucleo.py:40`, `app/ponto/signals.py:19`, `app/ponto/management/commands/processar_alertas_avancados.py:57`.
- Classificação de faltas, disputas e abandono. `app/escala/servico_jornada.py:249,403`, `app/chamados/juizes.py:464,2458`, `app/chamados/services/disputa_emissao.py:783`, `app/ponto/management/commands/marcar_abandono_provisorio.py:54,104`.
- Espelho, API, PDF e calendário. `app/ponto/services/espelho.py:483,632`, `app/api/views.py:1418`, `app/relatorios/pdf_espelho.py:252`, `app/colaboradores/services/calendario.py:355`.
- Esmeril, proposta, defesa da escala e realizado. `app/ponto/services/esmeril_espelho.py:107,186`, `app/escala/detector_proposta.py:65`, `app/escala/regua_defesa.py:353,514`, `app/escala/utils.py:1141,1587`.

**Motor:** usa o mesmo fornecedor `marcos_dna_periodo`, tanto para a geometria de `turnos_via_autoridade` quanto para a atribuição do dia em `_turnos_do_juiz`. Uma correção circunscrita ao corpo histórico não alcança diretamente essas duas chamadas. Alterar o fornecedor comum pode modificar períodos e valores. `app/ponto/motor_calculo_v2.py:515,521,551,578,975,983,985,2599`. A própria implementação registra que modificar essa alimentação pode afetar o dinheiro. `app/escala/utils.py:36-39`.

**Fechamento e exportação:** o fechamento usa o juiz histórico para descontar sobras de turnos abertos e limitar a afirmação de furos. Esses dados integram as retenções e lavraturas. `app/ponto/services/fechamento.py:603,500,1273,1487`, `app/folha/export.py:945,1096`. O TXT utiliza fechamentos gravados e existe guarda da competência entregue. `app/folha/export.py:830-849`, `app/ponto/services/fechamento.py:1106-1132`. O efeito efetivo sobre dinheiro, colaboradores e competências entregues nas três competências é [nao verificado].

O arquivo do motor exige aval explícito. A cura de seu fornecedor exige medir o alcance antes de abrir obra. `CLAUDE.md:119,233-238`.

## 18/12 22:09 · sessao fa82c66a5d59 · - · - · origem=Ronald (tmux)

A hipótese está confirmada, com uma segunda falha no consumo do mapa. `marcos_dna_periodo` omite dias sem célula e células sem marcos. `_turnos_do_colab_puro` alimenta o pareador com esse mapa e os atributos crus do template. Ainda que o mapa passe a conter `(08:00, 12:00, None, None)`, `_ivm_de` recai no intervalo cru quando não encontra horários de pausa. A S12:01 fica interna e o turno segue aberto porque não existe batida posterior. `app/escala/utils.py:85-107`, `app/ponto/turnos.py:1898-1899,1950-1961,1206-1232,1334-1384,1154-1160`.

A correção deve utilizar o vínculo dono do dia, já obtido em `turnos.py:1926`, e alimentar os marcos vivos do dia sem célula. Célula com DNA conserva os seus próprios marcos. Célula existente sem marcos declara ausência de pausa, conforme `EscalaColaborador.intervalo_do_dia` e `pausas_do_dia`; o fallback de `marcos_do_dia` continua válido para a grade. `app/escala/models.py:1245-1280,1282-1311,1313-1355`.

Casos adicionais pela regra, execução [nao verificado]:

- Célula com DNA 08–12 sem pausa, template 09–18 com pausa 12–13 e batidas E08 S12:01. Fecha um turno. Derruba substituição do DNA pelo template e fallback da pausa vazia. `app/ponto/turnos.py:1218-1224`.
- Célula com `dna.marcos=null`, template e override declarando pausa 12–13, E08 S12:01. Fecha um turno sem inventar pausa. Derruba equiparação entre célula ausente e célula sem marcos. `app/escala/models.py:1349-1355`.
- Sexta 23–09, pausa 07–08, sábado override 08–12 sem pausa. E23 sexta, S07 E08 S09 sábado devem formar um turno de sexta. Derruba consumo do mapa pela data civil da batida, inclusive o ramo de pausa deslocada. `app/ponto/turnos.py:1219,1227,1473-1474`.

O fornecedor DNA também alimenta o motor, nos dois caminhos `app/ponto/motor_calculo_v2.py:520-521,982-985`. O parecer requer avaliar os ramos de modo de duração e turno partido presentes em `app/ponto/turnos.py:1208-1210,1318,1474` e `app/ponto/motor_calculo_v2.py:523-527`. A mudança de mapa isoladamente é insuficiente.

Conservar B3 e os dois selos, com bloqueio até a correção na origem. O diagnóstico recebe o juiz histórico e o núcleo decide o encerramento. Reintroduzir o pareamento fixo volta à falha do RED apresentado. `app/ponto/management/commands/reconciliar_fantasmas.py:91,179-186,224-231`.

O diretório fornecido contém a alteração B3 do anexo, mas `git rev-parse HEAD` retornou ausência de repositório Git. Confirmação criptográfica do HEAD [nao verificado].

## 18/12 22:03 · sessao b4f80ff8c137 · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

RESUMO: vermelho | proximo: Code executar REDs concorrentes, mutantes e inteira | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:265

## Entrega c15

Implementei a opção C na cópia fornecida.

- Os invalidadores sincronizam pelo Colaborador e consultam K6 sob a trava. `app/ponto/services/fechamento.py:2071`
- POST e command de TXT adquirem os donos dos mensais existentes antes da geração. `app/folha/views.py:135`, `app/folha/management/commands/regerar_txt_dominio.py:67`
- A alteração do corte sincroniza com os colaboradores alcançados. A transferência recusa o colaborador relido como desligado. `app/colaboradores/services/estrutura.py:19`, `app/colaboradores/views.py:1528`
- Acrescentei quatro testes para resposta do app, preservação do guardado, ordem concorrente e persistência da batida. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`

## Verificação executada

**101 testes sem banco passaram.** [nao verificado]

| Recorte | Resultado |
|---|---:|
| Resolver e saída noturna | 42/42 |
| Backfill | 41/41 |
| Ordem da folga legada | 18/18 |

Resultados registrados em `c15-final-resolver.log:3`, `c15-final-backfill.log:3` e `c15-lavra-final.log:21`, em `/tmp/tmp.jFxITUsTcF/`.

O teste `test_r2_saida_declarada` passou com as funções da base `5f5967071`, reproduziu o ImportError da c14 e passou na c15, em ensaio sem banco. `app/ponto/tests/test_resolver_f1a.py:283`

## Testes envelhecidos tratados [nao verificado]

| Arquivo | Causa da alteração |
|---|---|
| `app/ponto/tests/test_previsto_zerado_sem_guarda.py:130` | Barreiras das corridas ajustadas à sincronização pelo Colaborador. |
| `app/ponto/tests/test_materializar_turnos.py:114` | A transferência simulada declara intenção de mudar Empresa. |
| `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268` | Troca adversarial do cartão na trava posterior à sua leitura. |
| `app/chamados/tests/test_e4_backfill_porta_c3.py:465` | Contexto de cascata fornecido ao dublê. |
| `app/chamados/tests/test_e4b_c4v14_memoria.py:80` | Dependências do escritor extraído por AST fornecidas à fixture. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1037` | Dublê contempla a sincronização mensal e verifica a ausência de aquisição adicional na regeneração sem cobrança. |
| `app/escala/tests/test_atomicidade_plano_folgas.py:18` | Verificação da ordem SQL e da identidade da transação. |
| `app/colaboradores/tests/test_lote3_c5_recusa_e_trava.py:71` | Asserção adicional da FK preservada. |

## Mutantes

Mutante C48 executado em memória. Retirar a reconferência do cartão sob trava provocou duas falhas, incluindo a tentativa indevida de `save()`. `app/chamados/services/acoes_disputa.py:410`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:268`

Os mutantes dos quatro novos testes ficam pendentes de execução: [nao verificado]

- Reintroduzir a exigência de Empresa após Colaborador ou suprimir a invalidação livre. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:265`
- Retirar o veto do derivado guardado. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:278`
- Retirar a sincronização da entrega ou inverter a ordem das travas. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:291`
- Antecipar a aquisição de Empresa à persistência da batida ou suprimir a lavra posterior. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:307`

## Saldo

- REDs PostgreSQL, hash da 09, cinco operações administrativas, REGEN nominal, mutantes restantes e suíte inteira **[nao verificado]**. [nao verificado]
- C7 e grade do Resolver encontram dependências Django ausentes neste ambiente. `app/chamados/tests/test_e4b_c4v14_memoria.py:51`, `app/ponto/tests/test_resolver_f1a_grade.py:25`
- Demais ocorrências da triagem dos 68 vermelhos, inclusive relógio, cobrança, relatórios e pendências cadastrais **[nao verificado]**.
- B8 permanece com seu dono próprio. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343`
- Divergências do diagrama permanecem pendentes pela restrição de edição de `app/docs/`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`

**A obra permanece vermelha até a certificação do Code e do opus verificador.**

## 18/12 22:01 · sessao 334d17b2023f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: construir o núcleo determinável da fatia 2 e medir as duas lacunas restantes | onde: app/docs/CORTES.md:767

## A. ESCOPO DO `!`

**O aval foi restringido quanto à arquitetura, sem revogação integral da autorização para tocar o motor.** A cópia contém o corte de 18/12 às 16:15, inclusive seu texto integral. (`app/docs/PROMPTS.md:3700,4013`; `app/docs/CORTES.md:767`)

O aval vigente autoriza retirar as decisões locais, transportar a resposta do juiz e consumi-la num único sítio. A linha c73 termina como medida. (`app/docs/CORTES.md:767`)

| Sítio da seção 5 de x₁ | Situação do `!` |
|---|---|
| `motor_calculo_v2.py:625-677,725-769` | Autorizado para transportar a resposta e sua testemunha. |
| `motor_calculo_v2.py:2741-2744` | Autorizado para entregar a resposta ao consumidor. |
| `motor_calculo_v2.py:3068-3093` | Perde o `!` para desenvolver julgamento próprio do 12x36. Autorizado para retirar a derivação. |
| `motor_calculo_v2.py:3530-3550` | Mesma restrição para o Comercial. |
| `motor_calculo_v2.py:1089-1125,3100,3555` | Autorizado para consumir o abatimento noturno decidido pelo juiz e preservar o escritor da régua. A escolha local da distribuição perde o `!`. |

Fundamento de todas as linhas da tabela — `app/docs/CORTES.md:767`; `CLAUDE.md:189-192`.

Há três outras delimitações vigentes.

- Dia L-084 conserva integralmente a resposta da main e segue para Cadastro × Realidade. (`app/docs/PROMPTS.md:3996`)
- O contrato deve partir da main sem a PAR, inclusive sem herdar seu C9 oficial e sua HE por jornada. (`app/docs/CORTES.md:713`)
- As sondas antigas c71 e c73 tiveram seu destino encerrado posteriormente. A entrega abaixo é um instrumento de custo para as lacunas identificadas neste contrato. (`app/docs/PROMPTS.md:4015`; `app/docs/RELATO.md:10389,10397`)

Nenhuma proibição posterior localizada individualiza os endereços de x₁ por número de linha. A restrição é sobre a decisão que cada sítio pode exercer. (`app/docs/CORTES.md:767`)

## B. LACUNAS

### B.1. Crédito em jornada aberta

**LACUNA REAL — composição financeira da pausa entre a parcela anteriormente paga e o crédito admitido.**

| Comp. | Dias abertos avaliados / colabs | Crédito admitido / colabs | Conflito com par pago / colabs | Déficit candidato, min |
|---|---:|---:|---:|---:|
| 10 | 259 / 136 | 74 / 54 | 12 / 2 | 840 |
| 11 | 278 / 154 | 100 / 70 | 3 / 3 | 790 |
| 12 | 415 / 249 | 175 / 112 | 1 / 1 | 1.320 |
| Total | 952 / 539 | **349 / 236** | 16 / 6 | **2.950** |

Fonte — `x_4_censo.txt:40-66`. Os totais de colaboradores são pares colaborador–competência.

Os créditos admitidos representam 92.883,5274 minutos trabalhados na main. Os 2.950 minutos de déficit são valores calculados nos candidatos, cujo efeito financeiro independente continua bloqueado. (`x_4_censo.txt:48,57,66`; `app/ponto/motor_calculo_v2.py:2838-2857`)

**Candidatas examinadas**

| Lei ou corte | Por que não completa a resposta |
|---|---|
| R3, BO-B-DIAPAGO-SE-CONTRADIZ | Determina o crédito dos pares fechados, rotulado, sem presumir saída. A composição da indenização com os períodos anteriormente valorados fica sem fórmula. (`app/docs/PROMPTS.md:1356-1358`) |
| L-031 | Determina o suprimido e seu fundamento. Falta determinar como aplicá-lo uma única vez ao conjunto parcialmente pago. (`app/docs/LEIS.md:79-81`) |
| L-032 | Determina a dedução da pausa. Falta estabelecer qual parte do crédito absorve uma dedução já incidente no outro período. (`app/docs/LEIS.md:82`) |
| L-095 e L-007 | Determinam lavratura e escritor únicos. A quantidade financeira da recomposição permanece em aberto. (`app/docs/LEIS.md:65,115`) |
| L-115 | Decide a saída posicional. A composição financeira permanece distinta dessa decisão geométrica. (`app/docs/LEIS.md:158`) |
| L-131 | Determina o destinatário após o último vão reconhecido. Falta a regra de composição com períodos anteriormente pagos em jornada aberta. (`app/docs/LEIS.md:154`) |

Existe uma guarda expressa para o conflito de geometria. No caso col749, o juiz responde 447 minutos, o motor conserva 351 e registra o conflito. Esse comportamento é selado pelo teste vigente. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`)

**Opções a medir**

- **A:** conservar o crédito financeiro atual e encaminhar os conflitos ao DP.
- **B:** recompor, uma única vez, a porção fechada conhecida da jornada e valorar nela a pausa e o suprimido.

O volume de crédito admitido supera o limiar MENOS-E-MAIS nas três competências. A questão financeira merece medição. A proteção por exportação ou guarda desses dias está [nao verificado]. (`x_4_censo.txt:40-66`; `CLAUDE.md:233-239`)

### B.2. Duração sem distribuição entre base HE, cauda e noturno

**LACUNA REAL — distribuição quantitativa de uma pausa escalar entre trechos de natureza financeira diferente.**

| Comp. | Duração sem distribuição base HE, dias / colabs | Dias com delta da classe parcialmente noturna / colabs |
|---|---:|---:|
| 10 | 460 / 61 | 511 / 61 |
| 11 | 457 / 63 | 569 / 70 |
| 12 | 429 / 66 | 427 / 74 |
| Total | **1.346 / 190** | **1.507 / 205** |

Fontes — `x_4_censo.txt:4,17,30`; `x_1_medida_frota.txt:54,74,96`, reproduzido em x₁.

A interseção entre as duas colunas e o número exato de dias que exigem distribuição noturna estão [nao verificado]. Os 1.346 dias da primeira coluna têm zero ocorrências protegidas no censo publicado. (`x_4_censo.txt:4,17,30`) [nao verificado]

**Candidatas examinadas**

- **L-032:** estabelece quanto descontar do trabalhado integral. A localização de uma duração sem horário fica indeterminada. (`app/docs/LEIS.md:82`)
- **L-097:** classifica a base e a cauda. Falta a fração da pausa escalar correspondente a cada trecho. (`app/docs/LEIS.md:117`)
- **RAMO2-B-C2-RESPOSTA-PAUSA-2611-1600:** resolve a pausa cuja localização na cauda é conhecida, inclusive HE, indenização e pendência. A duração sem localização permanece sem distribuição. (`app/docs/PROMPTS.md:3071`)
- **L-035 e L-036:** determinam a janela noturna, a prorrogação e a conversão legal. A quantidade escalar a retirar da parte noturna permanece em aberto. (`app/docs/LEIS.md:85-86`)
- **INTERVALO-TURNO-CURTO-1712-1710:** determina quando incide a dedução da duração. A divisão entre os trechos permanece em aberto. (`app/docs/CORTES.md:719`)

#### O sentido de «noturno como na base»

O histórico da obra usa *base* para a árvore de referência da construção e para a base de incidência da HE. O aval de 11/12 não identifica um commit nem uma fórmula quantitativa de distribuição. (`app/docs/RELATO.md:325,2913`; `app/docs/PROMPTS.md:3718`; `app/docs/BACKLOG.md:2903`)

A pergunta quantitativa já aparece no histórico como respondida. O registro da resposta localizada contém a remissão à base, sem revelar a quantidade a retirar do noturno. (`app/docs/RELATO.md:11149`; `app/docs/PROMPTS.md:3026,3718`)

Na cópia atual, o noturno desconta os segmentos reconhecidos de pausa. Uma duração escalar sem segmentos carece desse abatimento. (`app/ponto/motor_calculo_v2.py:1089-1107,2167-2182`)

| Situação | Julgamento |
|---|---|
| 19–07, pausa por duração de 60, sem prorrogação | T660. N de relógio entre 360 e 420. **Lacuna real** quanto ao valor exato. (`app/docs/LEIS.md:82,85-86`) |
| 22–05, pausa por duração de 60, sem cauda | **DECIDIDO PELA LEI L-032, L-035 e L-036:** T360, N360 de relógio. Toda a presença descontável é noturna. (`app/docs/LEIS.md:82,85-86`) |
| Pausa batida ou fixa com localização conhecida | **DECIDIDO PELA LEI L-032:** retirar a interseção alcançada, inclusive da parcela noturna correspondente. (`app/docs/PROMPTS.md:3990`; `app/ponto/motor_calculo_v2.py:121-139`) |

O próprio histórico rejeitou N420 com T375 no caso parcialmente noturno da c25 e a remuneração noturna da pausa no caso 22–05. (`app/docs/RELATO.md:2913,2934`)

Portanto, a remissão à base é ambígua para distribuição escalar mista. A jornada integralmente noturna, sem cauda, tem resposta aritmética única. O commit específico referido no aval de 11/12 está [nao verificado]. [nao verificado]

**Opções a medir**, conforme x₁.

- A — descontar primeiro da base HE, privilegiando a parcela diurna dentro de cada trecho.
- B — ratear o desconto proporcionalmente entre os trechos trabalhados.

Para bruto 780, base 720 e duração 60, A deixa base líquida 660 e cauda 60. B deixa base líquida 664,6154 e cauda 55,3846. O total trabalhado é 720 em ambas. A incidência na HE noturna pode ainda depender da posição da pausa dentro da base. (`app/ponto/motor_calculo_v2.py:399-472,1950-1975`)

### B.3. Déficit com último gozo dentro de período fundido

**Lacuna teórica, sem abertura de construção pelo MENOS-E-MAIS.**

A L-131 resolve os vãos reconhecidos entre períodos distintos. Seu exemplo de 480 minutos trabalhados, devido 60 e dois vãos de 15 resulta em 0/0/30 de indenização. A expressão «período após o último vão» deixa em aberto o destinatário quando existe apenas um período fundido. (`app/docs/LEIS.md:154`)

A L-031 determina o montante do déficit. A L-007 exige escrita única. Ambas deixam em aberto esse destinatário específico. (`app/docs/LEIS.md:65,80`)

O censo integral identificou **zero ocorrências** de `DESTINO_DEFICIT_PAUSA_INTERNA`. (`x_4_censo.txt:1,38`)

**DECIDIDO PELA LEI MENOS-E-MAIS:** registrar a lacuna latente, encerrar sua construção nesta fatia e reavaliar diante de ocorrência medida. Nenhuma pergunta adicional de lei precisa subir agora. (`CLAUDE.md:175-180,233-239`)

A fatia 3 experimental teve delta zero nos 59.213 dias. O precedente de atribuição da L-131 fica como propriedade da lei para os casos com períodos distintos. (`x_1_contrato_f2.md:seção 1`; `app/docs/LEIS.md:154`)

## C. SONDAS DE CUSTO

Código completo do **condutor das duas sondas**, reutilizando literalmente o envelope e os instrumentos fornecidos em `x_2_sonda.py`. O anexo é entrada do programa. O laço original limitado a `CASOS` fica fora da execução.

O condutor utiliza a porta real de fechamento, a projeção em memória do escritor real de DiaPago, uma transação `REPEATABLE READ, READ ONLY`, rollback e controle zero integral por colaborador. (`app/ponto/services/fechamento.py:648-676,1389`; `app/ponto/services/dia_pago.py:369-396`)

**Hipóteses explícitas da medida**

- Para a lacuna a, B recompõe a geometria fechada conhecida usando a valoração vigente, preservando as sentinelas abertas. Isso mede o efeito independente da composição. Jornadas cuja recomposição exigiria decidir outro vão ou inventar uma saída são publicadas como pendentes. (`app/ponto/turnos.py:592-687`; `app/ponto/motor_calculo_v2.py:2796-2857`)
- Para a lacuna b, os segmentos hipotéticos existem exclusivamente em memória, para permitir que os escritores reais calculem as rubricas. Em A, a prioridade lexicográfica é base, diurno, posição. Em B, o rateio é por trecho. O início de cada trecho é o desempate experimental. Isso condiciona especialmente o custo de HE noturna. (`app/ponto/motor_calculo_v2.py:399-472,1089-1145`)
- A flag histórica é publicada como estrato da exposição. Nas duas alternativas de b é utilizada a mesma hipótese B1 da x₂, com indenização zero, em conformidade com o adiamento da ativação da flag. (`app/docs/PROMPTS.md:3717-3718`; `app/docs/LEIS.md:79`)

Uso previsto no shell Django da sombra, fornecendo o conteúdo de x₂ pela entrada padrão ou o caminho de um anexo existente pela variável `SONDA_X2`. `SONDA_LACUNA=a`, `b` ou `ambas` seleciona a medida.

**Execução, valores resultantes e cobertura da nova sonda [nao verificado].**

```python
import sys

sys.dont_write_bytecode = True

import os
from pathlib import Path

# Reutiliza integralmente o envelope de x_2_sonda.py,
# inclusive conferir(), rodar(), projetar_dia_pago(),
# diferencas(), cadastro_do_dia() e as guardas de evidência.
# O laço antigo de CASOS não é executado.

caminho = os.environ.get("SONDA_X2")
fonte = (
    Path(caminho).read_text(encoding="utf-8")
    if caminho else sys.stdin.read()
)

ancora = "\nuniverso = Counter()"
if fonte.count(ancora) != 1:
    raise RuntimeError("anexo x2 divergente")

prefixo = fonte.split(ancora, 1)[0]
exec(compile(prefixo, "<x_2_sonda.py>", "exec"), globals())

from ponto.turnos import _fim_fechado

BASE_MES = REAL_MES
ALVO_A = set()

SELECAO = os.environ.get("SONDA_LACUNA", "ambas")
if SELECAO not in ("a", "b", "ambas"):
    raise RuntimeError("SONDA_LACUNA inválida")


# ==========================================================
# LACUNA A
# motor_calculo_v2.py:2796-2857
# turnos.py:592-687
# ==========================================================

def recompor_aberto(
    motor, dia, abertos, turnos, pos, candidatos,
    pagos, resultado, donos,
):
    if dia not in ALVO_A:
        return False

    marcar(4, dia, "CREDITO_OU_CONFLITO_A_RECOMPOR")

    if ATUAL["modo"] != "B4":
        return False

    try:
        if not isinstance(motor, (m.Motor12x36, m.MotorComercial)):
            raise Pendente("FAMILIA_FORA_DA_HIPOTESE")

        if any(donos[id(p)] == dia for p in resultado.periodos_ft):
            raise Pendente("FOLGA_MISTA")

        if pos is not None:
            turno, ultima, (a, z) = pos
            ini = m.localizar(turno.entrada.timestamp)
            fim = m.localizar(ultima.timestamp)
            itvs = ((m.localizar(a.timestamp),
                     m.localizar(z.timestamp)),)
        else:
            partes = []

            for t in turnos:
                f = _fim_fechado(t)
                if f is None:
                    continue

                a = m.localizar(t.entrada.timestamp)
                z = m.localizar(f.timestamp)

                if a < z:
                    pausas = tuple(
                        (m.localizar(i), m.localizar(j))
                        for i, j in intervalos_do_turno(t)
                        if j <= f.timestamp
                    )
                    partes.append((a, z, pausas))

            if len(partes) != 1:
                raise Pendente(
                    "VAOS_ENTRE_PARES_SEM_COMPOSICAO_RESOLVIDA"
                )

            ini, fim, itvs = partes[0]

        if not ini < fim:
            raise Pendente("ENVELOPE_INVERTIDO")

        if any(not ini <= a < z <= fim for a, z in itvs):
            raise Pendente("GOZO_FORA_DO_ENVELOPE")

        ps = resultado.periodos
        antigos = [
            p for p in ps
            if donos[id(p)] == dia and not p.turno_aberto
        ]

        if any(
            p.saida is None
            or not ini <= m.localizar(p.entrada)
            < m.localizar(p.saida) <= fim
            for p in antigos
        ):
            raise Pendente("PAR_PAGO_FORA_DA_GEOMETRIA")

        if motor._dia_do_turno_do_par(ini)[0] != dia:
            raise Pendente("DONO_NAO_RESOLVIDO")

        if classificar_l084(motor, ini, fim) != "L084_NEGATIVA":
            raise Pendente("L084_OU_MARCO_INDETERMINADO")

        # Cenário de recomposição com a mesma valoração
        # vigente, isolando a composição da lacuna B.
        q = motor.calcular_periodo(
            ini, fim, itvs, dia_jornada=dia
        )

        if q.turno_aberto or q.minutos_trabalhados <= 0:
            raise Pendente("SEM_CREDITO_RECOMPOSTO")

        # Preserva a pontualidade anteriormente julgada.
        # O teto real do motor continua sendo executado.
        q.minutos_atraso = sum(
            p.minutos_atraso or 0 for p in antigos
        )
        q.minutos_saida_antecipada = sum(
            p.minutos_saida_antecipada or 0 for p in antigos
        )

        # Troca a parcela financeira em memória.
        # Todas as sentinelas abertas permanecem.
        velhos = {id(p) for p in antigos}
        ultimo = max(
            i for i, p in enumerate(ps)
            if donos[id(p)] == dia
        )

        novos = []
        for i, p in enumerate(ps):
            if id(p) not in velhos:
                novos.append(p)
            if i == ultimo:
                novos.append(q)

        ps[:] = novos

        for k in velhos:
            donos.pop(k)

        donos[id(q)] = dia
        motor._dia_aberto_creditado += 1
        ATUAL["aplicados"][4].add(dia) [nao verificado]
        return True

    except Pendente as exc:
        pendencia(4, dia, str(exc))
        return False

    except Exception:
        ATUAL["erro"] = True
        raise


def inserir_a(linha):
    return emitir_linhas(linha, [
        "if _recompor_aberto(self, _d_a, _abs, _do_dia_a, "
        "_pos_a, _pares_a, _pagos_a, resultado, "
        "_dia_jornada_por_periodo): continue"
    ])


def inicializar_a(linha):
    return emitir_linhas(linha, [
        "_cred_a = _fora_a = _base_a = 0.0; "
        "_saida_base_a = None"
    ])


# Duas linhas substituídas por duas.
# Preserva as âncoras do trace de rodar() da x2.
SONDA_A = compilar_metodo(
    BASE_MES,
    [
        (2833, "_cred_a =", inserir_a),
        (2834, "_saida_base_a = None", inicializar_a),
    ],
    {"_recompor_aberto": recompor_aberto},
)


# ==========================================================
# LACUNA B
# motor_calculo_v2.py:121-193,399-472,1089-1145
# motor_calculo_v2.py:3068-3093,3530-3550
# ==========================================================

def make_b(modo):
    def decidir(
        motor, entrada, saida, e, s, s_he,
        base, bruto, intervalos, dia_jornada, corte,
    ):
        ctx = contexto(motor, entrada, dia_jornada)
        geo, origem, dia, dono, laco, credito = ctx

        if bruto <= 240:
            return None

        try:
            if not elegibilidade(
                2, motor, entrada, saida, ctx, bruto
            ):
                return None

            cad = cadastro_do_dia(motor, geo)
            if not cad["livre"]:
                return None

            validar_par_unico(motor, entrada, saida, geo, laco)
            raw = raw_do_par(entrada, saida, laco)

            ev = evidencia_pela_geometria(
                motor, cad, geo, entrada, saida, raw
            )

            if {k for k, _, _ in ev} != {"B1"}:
                return None

            bruto_n = m.minutos_noturnos(
                e, s,
                prorrogacao=motor.prorrogacao_noturna_pos5h,
            )

            if s_he != s:
                marcar(2, dia, "DURACAO_SEM_DISTRIBUICAO_BASE_HE")

            if 0 < bruto_n < bruto:
                marcar(2, dia, "DURACAO_SEM_DISTRIBUICAO_NOTURNO")

            if s_he == s and not 0 < bruto_n < bruto:
                return None

            marcar(2, dia, "LACUNA_B")

            flag = cad["te"].intervalo_indenizavel
            marcar(2, dia, "FLAG_TRUE" if flag else "FLAG_FALSE")

            desconto = float(cad["nominal"])

            if (
                intervalos
                or not 0 < desconto <= bruto
                or not 0 <= bruto_n <= bruto
                or not e <= s_he <= s
            ):
                raise Pendente("B_GEOMETRIA_OU_MEDIDA_INCONSISTENTE")

            if modo == "B0":
                return None

            pecas = []
            a = e

            while a < s:
                hora_cheia = (
                    m.localizar(a).replace(
                        tzinfo=None,
                        minute=0,
                        second=0,
                        microsecond=0,
                    )
                    + dt.timedelta(hours=1)
                )

                proxima = m.localizar(
                    m.TZ_LOCAL.localize(hora_cheia)
                )

                if proxima <= a:
                    proxima = a + dt.timedelta(minutes=1)

                z = min(s, proxima)
                if a < s_he < z:
                    z = s_he

                n = motor._noturno_dos_intervalos(
                    e, s, ((a, z),)
                )
                t = minutos(a, z)

                if min(abs(n), abs(n - t)) > 1e-6:
                    raise Pendente("B_JANELA_NAO_HOMOGENEA")

                pecas.append((a, z, t, n > 1e-6, a >= s_he))
                a = z

            if abs

[truncado em 20000 de 48535 caracteres]

## 18/12 21:56 · sessao 89bb4bb83c96 · - · - · origem=Ronald (tmux)

- Lacuna (a) permanece real. R3 determina o crédito dos pares fechados, L-031/L-032 determinam a pausa, L-115 determina a saída posicional e L-131 determina o destinatário após um vão reconhecido. A composição com períodos anteriormente pagos permanece sem julgamento localizado. (`app/docs/PROMPTS.md:1356-1358`; `app/docs/LEIS.md:79-82,154,158`)
- A opção A está concretamente selada para conflitos entre a pausa posicional e o par pago. No exemplo col749, o juiz responde 447 minutos, o motor conserva 351 minutos e registra o conflito. (`app/ponto/tests/test_bob_dia_pago_se_contradiz.py:221-232`)
- Cobertura integral da lacuna: 349 dias de crédito admitido, 236 pares colaborador–competência e 2.950 minutos de déficit candidato. O efeito financeiro independente permanece bloqueado. (`x_4_censo.txt:42,48,51,57,60,66`)
- Enviei ao agente principal a implementação proposta de `make_a(mode)`, preservando as âncoras do controle zero de x₂ e contando separadamente as composições cuja autoridade permanece insuficiente. A execução está [nao verificado].
- Nenhum arquivo foi criado, editado ou apagado.

## 18/12 21:54 · sessao f9ffffefcadb · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suite, seguido do opus verificador | onde: app/folha/fora_da_folha.py:353

## 1. Construção

| Arquivo | Bloqueio | Alteração |
|---|---|---|
| `app/folha/fora_da_folha.py:353` | B1 | Preserva o texto do fio do colaborador, consulta as permissões das ofertas administrativas e devolve `aviso_cadastral` em campo próprio. |
| `app/escala/services/cadastro_realidade.py:1126` | B2 | Compara vínculo histórico e mês civil da medição antes de suprimir a A11 agregada. |
| `app/ponto/services/esmeril_espelho.py:278` | B2 | A lavra passa a conservar `medido_ate` e `ecs_a11`, testemunhas da medição existente. |
| `app/ponto/services/esmeril_espelho.py:38` | B3 | Extrai a caminhada por competência, compartilhada pela janela do Esmeril e pelo leitor dos Retratos. |
| `app/escala/services/cadastro_realidade.py:660` | B3 | Percorre as competências abertas até a primeira entregue ou o Retrato mais antigo. |
| `app/escala/services/cadastro_realidade.py:1349` | B4 | Retira a A11 datada quando o desempate obtém resposta diferente de CADASTRO. Conserva-a perante `None`. |
| `app/folha/fora_da_folha.py:22` e `app/escala/services/cadastro_realidade.py:1429` | F7 | Corrige a descrição do aviso cadastral e a legenda do PDF. |
| `app/folha/tests/test_dono_cadastral_do_dia.py:216` | B1–B4 | Acrescenta e reforça os casos de regressão, com relógio congelado. |

Em B2, acrescentei as duas testemunhas à lavra porque a data da publicação pode diferir do fim da janela medida e o vínculo histórico pode ser corrigido posteriormente. Ambas vêm da medição existente. Lavras anteriores usam o carimbo e o carregador histórico como evidência disponível. Sem data ou vínculo recuperável, conserva-se a agregada. `app/ponto/services/esmeril_espelho.py:115-119,250-279`, `app/escala/services/cadastro_realidade.py:1126-1142,1226-1230`

## 2. Provas pedidas

### B1 — Oferta e permissão

`enderecos` já chega filtrado à retenção individual.

- `publicacoes_dos_dias` chama `destinos_das_datas` e entrega ao serializador somente os destinos resultantes. `app/folha/portas_retencao.py:340-355`
- O C19 aplica `pode_abrir` às telas administrativas e verifica as permissões da Central e do chamado. `app/chamados/services/tarefa_do_dia.py:1015-1058`
- O fio do colaborador publica `porta_app`. A projeção dos endereços administrativos mora em `_ofertas_da_retencao`. `app/chamados/services/tarefa_do_dia.py:847,923-980`
- A retenção individual usa essa oferta e o portão existente `enderecos_autorizados_na_foto` para distinguir a ausência de endereço administrativo da falta de permissão. `app/chamados/services/tarefa_do_dia.py:1150-1161`, `app/folha/fora_da_folha.py:353-376`

O caso do dia 16/12 informado no laudo fica coberto pelo selo do fio colab. O resultado efetivo em produção permanece [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:216-236`

### B2 — Identidade da pendência

A medição da A11 consulta `vinculo_do_dia_carregado` para o fim da janela. A lista consulta sua versão plural, que usa a mesma autoridade, e exige coincidência do vínculo e do mês civil. `app/ponto/services/esmeril_espelho.py:113-119`, `app/escala/alimentacao.py:329-346`, `app/escala/services/cadastro_realidade.py:1139-1142,1226-1230`

### B3 — Universo

`janelas_da_lista` consulta K6 durante a caminhada. `janela` conserva a competência inicial e a parada por célula, terminando ontem. O leitor do Retrato acrescenta o limite do acervo existente. `app/ponto/services/esmeril_espelho.py:38-78`, `app/escala/services/cadastro_realidade.py:660-669`

`competencias_a_lavrar` permanece com seu contrato anterior, incluindo o uso pelo C11. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/escala/services/cadastro_realidade.py:612-640`

### B4 — Precedência confirmada

O juiz retorna CADASTRO diante de folga indefinida na linha 98, antes dos ramos BATIDA nas linhas 104 e 106. A condição exigida pelo brief está garantida. `app/ponto/management/commands/e6_oraculo.py:98-110`

## 3. Quem mais lê

- **`o_que_segura`** — consumidores encontrados nos selos de retenção, fio, portas, HE, alimentação e desligamento. `app/folha/tests/test_haiku_fora_da_folha.py:91`, `app/folha/tests/test_os6_botao_do_dia_c3.py:151`, `app/folha/tests/test_os6_botao_do_dia_c6.py:63`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:131`, `app/folha/tests/test_he_retem_so_o_colab.py:589`, `app/folha/tests/test_lei_desligado_nao_trava.py:102`, `app/chamados/tests/test_e3_portas_tarefa.py:269`, `app/chamados/tests/test_e3_leitores_c17_chamadores.py:122`, `app/chamados/tests/test_n1_alimentacao_unica.py:161`, `app/chamados/tests/e3_v8_apoio.py:110`, `app/chamados/tests/test_e3_r3_c15_sem_banco.py:282`. Outros consumidores externos à cópia [nao verificado].
- **`janela` e `assinaturas_do_colab`** — anomalias individuais, frota, API da mensageria e escala certa. `app/ponto/services/esmeril_espelho.py:222-260`, `app/api/views_mensageria.py:1824`, `app/escala/services/escala_certa.py:42`.
- **Lavra do Esmeril** — Cadastro x Realidade, aplicação de proposta, escala automática, validação dos chamados, pautas e comando do Esmeril. `app/escala/services/cadastro_realidade.py:1017`, `app/escala/views.py:723`, `app/escala/services/escala_auto.py:168`, `app/chamados/services/validacao.py:1358`, `app/ponto/services/pautas_do_esmeril.py:57`, `app/ponto/management/commands/esmeril_espelho.py:16`.
- **`_folgas_retidas_publicadas` e `um_dono_por_dia`** — chamadas por `lista`. Seus resultados alimentam HTML, PDF, vigia do fio e os comandos consumidores de C7 e C8. `app/escala/services/cadastro_realidade.py:1096,1116`, `app/escala/views.py:760-766`, `app/chamados/services/vigia_fio.py:192-197`, `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28-34`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36-42`.

## 4. RED esperado

Todos os selos abaixo pertencem a `app/folha/tests/test_dono_cadastral_do_dia.py`. O motivo do RED indicado é por leitura estática. A execução contra a BASE permanece [nao verificado].

| Caso | Teste | Motivo esperado do RED | [nao verificado]
|---|---|---|
| B1a | `test_pendente_no_app_tem_dono_unico_e_dia_na_lista` — linha 216 | Texto de destravamento do app substituído pela falta de acesso. |
| B1b | `test_retencao_individual_endereco_administrativo_sem_permissao` — linha 238 | Ausência do campo próprio do aviso. Confere também o usuário autorizado. |
| B2a | `test_a11_agregada_e_datada_do_mes_anterior_do_mesmo_vinculo` — linha 425 | Supressão indevida entre meses distintos. |
| B2b | `test_a11_agregada_do_vinculo_de_ontem_e_datada_do_novo` — linha 435 | Supressão pelo vínculo de hoje. |
| B2c | `test_a11_datada_representa_agregada_do_mes_e_vinculo_medidos` — linha 444 | A agregada sobra apesar da identidade histórica. Inclui controles da lavra antiga e da falta de data. |
| B2 adicional | `test_a11_usa_fim_medido_quando_carimbo_da_lavra_e_de_outro_mes_da_janela` — linha 460 | Supressão usando o mês incorreto da medição. |
| B2 adicional | `test_a11_preserva_agregada_quando_vinculo_historico_muda_apos_lavra` — linha 470 | Perda da pendência do vínculo originalmente medido. |
| B3a | `test_a11_visita_retrato_da_terceira_competencia_aberta` — linha 491 | Aviso da terceira competência ausente. |
| B3b | `test_a11_para_na_competencia_entregue_sem_pular_para_a_anterior` — linha 498 | Falha no controle anterior à entrega. Depois da entrega, exige a exclusão das duas competências anteriores. |
| B4 | `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual` — linha 512 | A11 antiga permanece após resposta BATIDA. |

**Inversão solicitada em B4:** o teste passa a exigir somente C9 no dia, com dono BATIDA e ação de regularização. Confere a ausência da ordem cadastral falsa no HTML e PDF e a conservação da A11 quando o juiz responde `None`. `app/folha/tests/test_dono_cadastral_do_dia.py:512`

## 5. Mutantes

Os quatro blocos foram conferidos individualmente com `git apply --check --no-index`, com rc 0. A morte dos mutantes pela execução dos selos permanece [nao verificado].

### M-B1

Restaura a associação entre aviso cadastral sem link e falta de acesso, retirando o campo próprio do aviso. RED esperado em B1a e B1b.

```diff
--- a/app/folha/fora_da_folha.py
+++ b/app/folha/fora_da_folha.py
@@ -348,32 +348,15 @@
     portas = {d['data']: _porta(colab, d['data'], _cg, turnos_por_data=turnos) for d in _dias}
     publicacoes = publicacoes_dos_dias(colab, _dias, portas, agora, para_lavra=False, usuario=usuario,
                                       pode_abrir=pode_abrir, turnos_por_data=turnos)
-    # A publicação individual recebe endereços já filtrados. Quando faltam,
-    # leia a oferta do C19 e o portão de permissão, inclusive o da Central.
-    sem_links = [(d, p) for d, p in zip(_dias, publicacoes)
-                 if p.get('aviso_cadastral') and not p['enderecos'] and p['acao']['acao']]
-    sem_acesso = set()
-    if sem_links:
-        from chamados.services.tarefa_do_dia import _ofertas_da_retencao, enderecos_autorizados_na_foto
-
-        ofertas = [(d['data'], destino) for d, p in sem_links
-                   for destino in _ofertas_da_retencao(
-                       portas[d['data']] or {}, colab, d['data'], {p['acao']['acao']}, d)]
-        autorizados = {dia for dia, destino in enderecos_autorizados_na_foto(ofertas, usuario)
-                       if destino['tela'] in ('central_chamados', 'chamado')
-                       or pode_abrir is None or pode_abrir(destino['tela'])}
-        sem_acesso = {dia for dia, _ in ofertas} - autorizados
     for d, _publicacao in zip(_dias, publicacoes):
         _f = _publicacao['fio']
         _links = [link_da_publicacao(_publicacao, destino) for destino in _publicacao['enderecos']]
         _dest = texto_das_portas(_links) if _publicacao['causal'] else DESTRAVA[_f]
-        if d['data'] in sem_acesso:
+        if _publicacao.get('aviso_cadastral') and not _links:
             _dest = 'Sem acesso à tela da ação'
         _out.append({'data': str(d['data']), 'veredito': d['veredito'], 'motivo': d['motivo'],
                      'fio': _f, 'destrava': _dest, 'chamado': _publicacao['fila'],
                      **_publicacao['acao'], 'portas': _links, 'nao_sei': _publicacao['nao_sei']})
-        if 'aviso_cadastral' in _publicacao:
-            _out[-1]['aviso_cadastral'] = _publicacao['aviso_cadastral']
     # DESLIGADO NAO RETEM (LEI-DESLIGADO-NAO-TRAVA, corte Ronald 13/11 11:22): os dias sem decisao dele saem aqui como
     # INFORMATIVO para o DP (rescisao), nunca em `dias` (trava) -- pela porta `folha/export.py::informativo_rescisao`,
     # que pergunta ao MESMO laco do retentor. Nao desligado = lista vazia.
```

### M-B2

Restaura a supressão pelo vínculo de hoje, retirando a comparação com a medição e o mês. RED esperado nos cinco testes B2. [nao verificado]

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1223,11 +1223,7 @@
                 continue
             if cod == 'A11':
                 da_lavra.add(cid)
-                ec_da_lavra = getattr(ecs_da_lavra.get(cid), 'pk', None)
-                ec_medido = (d['ecs_a11'] or {}).get(str(cid)) if 'ecs_a11' in d else ec_da_lavra
-                if ec_da_lavra is not None and ec_medido == ec_da_lavra and any(
-                        a['codigo'] == 'A11' and a['ec_do_dia'] == ec_da_lavra
-                        and a['data'][:7] == mes_da_lavra for a in cad.get(cid, ())):
+                if any(a['codigo'] == 'A11' and a['ec_do_dia'] == v.get('ec_id') for a in cad.get(cid, ())):
                     continue
                 _e = por_cod.setdefault(cod, {'colabs': set(), 'ocorrencias': 0})
                 _e['colabs'].add(cid)
```

### M-B3

Restaura o universo de duas competências do leitor de Retratos. RED esperado em B3a e no controle inicial de B3b.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -648,20 +648,19 @@
     from colaboradores.models import Empresa
     from escala.alimentacao import vinculos_dos_dias
     from folha.models import RetratoFolha
+    from folha.export import competencia_entregue
     from folha.portas_retencao import avisos_cadastrais_da_linha
-    from ponto.services.esmeril_espelho import janelas_da_lista
+    from ponto.services.he_pendente_lavrado import competencias_a_lavrar
 
     emps = Empresa.objects.filter(ativa=True)
     if empresas is not None:
         emps = emps.filter(pk__in=empresas)
     por_dia = {}
     for emp in emps.order_by('pk'):
-        fotos = RetratoFolha.objects.filter(empresa=emp)
-        mais_antiga = fotos.order_by('ano', 'mes').values_list('ano', 'mes').first()
-        if mais_antiga is None:
-            continue
-        for _, fim in janelas_da_lista(emp, hoje, competencia_minima=mais_antiga):
-            foto = fotos.filter(ano=fim.year, mes=fim.month).first()
+        for mes, ano in competencias_a_lavrar(emp, hoje):
+            if competencia_entregue(emp.pk, mes, ano):
+                continue
+            foto = RetratoFolha.objects.filter(empresa=emp, mes=mes, ano=ano).first()
             if foto is None:
                 continue
             for linha in foto.linhas or ():
```

### M-B4

Retira a remoção da A11 obsoleta após a resposta do juiz. RED esperado em `test_a11_lavrada_e_c9_divergentes_leem_o_juiz_atual`.

```diff
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1346,8 +1346,6 @@
         for a in assinaturas:
             if a['codigo'] == 'C14' and not cadastro_do_dia(cid, dia)['sem_vinculo_no_dia']:
                 cad[cid].remove(a)
-            elif a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
-                cad[cid].remove(a)
             else:
                 a['dono_do_dia'] = dono
         if not cad[cid]:
```

## 6. Entrega para certificação

Verificação estática de sintaxe concluída nos quatro arquivos alterados. Execução Django, RED, morte dos mutantes, suíte integral e resultado em produção [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=leitores da publicação do C19 e da A11 datada, testemunha=`RetratoFolha.linhas`, K6, fim e vínculo da lavra, RED=casos da seção 4, quem-mais-le=seção 3, juízes novos=0, padrão=juiz único. `app/folha/fora_da_folha.py:353-376`, `app/escala/services/cadastro_realidade.py:644-683,1126-1142,1349`, `app/ponto/services/esmeril_espelho.py:38-78,115-119`.

## 18/12 21:54 · sessao 7c309a3df4c3 · - · - · origem=Ronald (tmux)

A sonda da lacuna b foi encaminhada ao agente principal com as duas alternativas, controle inativo, critérios de elegibilidade da x₂ e hipóteses explícitas sobre a distribuição da duração.

O rateio da HE noturna depende da localização hipotética da pausa dentro da base. O escritor vigente calcula essa parcela recuando pelo tempo trabalhado a partir do fim do período. `app/ponto/motor_calculo_v2.py:430-472,1127-1145`

O histórico registra a pergunta quantitativa como respondida, mas a resposta localizada permanece “noturno como na base”, sem estabelecer a distribuição escalar. `app/docs/RELATO.md:11149`, `app/docs/PROMPTS.md:3026,3718`

Execução da sonda e resultados financeiros [nao verificado]. Nenhum arquivo alterado.

## 18/12 21:54 · sessao fd1a3f4a1039 · ESCADA-PELA-COTA-1312-1825 · leitura · origem=Code

RESUMO: achado | proximo: redesenhar a prova do disparo e do rearme | onde: bin/disjuntor.py:2932

O LAÇO disparou corretamente. As duas conferências apontam `bin/disjuntor.py`, com cinco bloqueios em cada volta. A próxima construção depende da decisão do LAÇO conferida pelo Code. `x_1_laudo_c3.md:1`, `x_2_laudo_c2.md:1`, `CLAUDE.md:212-218`.

## 1. Julgamento dos cinco bloqueios

| Bloqueio | Classificação | Destino |
|---|---|---|
| B5 | Persistência do mesmo defeito da c2 | Bloqueia |
| B6 | Regressão nova da cura de B1 | Bloqueia |
| B7 | Regressão nova das classes B1 e B2 | Bloqueia |
| B8 | Deficiência nova do selo da cura de B1 | Bloqueia |
| B9 | Deficiência da cura de B4, da c2 | Bloqueia |

A classificação decorre da comparação dos laudos com as transições e testemunhas da candidata. `bin/disjuntor.py:2932-2941`, `bin/tests/test_disjuntor.sh:740-778`, `bin/tests/test_hook_stop_vivo.sh:47-70`, `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `CLAUDE.md:163-168`.

**B5 — Regra vigente.** A skill ainda determina que a escada arma exclusivamente pela palavra. A contradição documental está provada e integra a lei operacional. Uma sessão pode seguir orientação incompatível com o comportamento do hook. Ocorrência efetiva dessa consequência [nao verificado]. `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `CLAUDE.md:312-315`, `app/docs/PROMPTS.md:3895`.

**B6 — Concorrência.** O Agent pode observar 97%, esperar pela trava enquanto o Stop dispara a 98% e posteriormente apagar esse novo disparo. As duas portas existem, e o escritor admite ambas as medidas. O próximo Stop pode pedir outro handoff, perdendo a identidade do disparo e invalidando uma entrega já feita. A mesma inversão pode ocorrer entre dois Stops. Perda de conteúdo do HANDOFF ou ocorrência em sessão real [nao verificado]. `bin/disjuntor.py:384-401`, `:2932-2941`, `:2963-2983`, `bin/statusline_cota.py:45-54`.

**B7 — Persistência e aviso.** A falha de gravação conserva o estado anterior, enquanto `_b4_desarma` descarta a confirmação disponível em `_com_estado`. A sessão pode admitir outro Agent e, quando a cota voltar a 98%, liberar pelo handoff antigo. A técnica de reprodução por diretório sem permissão de escrita já existe no selo. Há ainda perda do AVISO quando a aquisição da trava ou a leitura do estado levanta exceção antes dele. A autorização fica desatualizada e o diagnóstico se perde. Ocorrência efetiva [nao verificado]. `bin/disjuntor.py:389-419`, `:2932-2947`, `:2978`, `:4507`, `bin/tests/test_disjuntor.sh:1175-1192`.

**B8 — Selo insuficiente.** O mutante que desarma somente quando `medida is not None` atravessa as testemunhas descritas porque os casos de ilegibilidade começam com `b4_para` já removido. A expiração natural constitui caminho real para a ilegibilidade. Consequência do mutante, conservar autorização anterior e aceitar handoff vencido. A segunda lacuna permite trocar a remoção seletiva por `est.clear()`, com potencial perda das demais chaves do estado. Sobrevivência dos mutantes por execução [nao verificado]. `bin/disjuntor.py:2827`, `:2932-2941`, `:2978`, `bin/tests/test_disjuntor.sh:707-728`, `:740-778`.

**B9 — Certificação falsa.** O caminho do hook é conferido antes de mudar para a cópia temporária. Depois, stdout vazio é aceito mesmo quando a execução falha. Também falta comparar a raiz viva na segunda modalidade do selo. A consequência é certificação sem execução comprovada ou consumo indevido do disparo real pelo selo. Ocorrência efetiva [nao verificado]. `bin/tests/test_hook_stop_vivo.sh:26`, `:47-75`, `bin/tests/test_disjuntor.sh:823-843`, `bin/disjuntor.py:2974-2983`.

Nenhum dos cinco exige ampliar o aval. B6 e B7 envolvem observações efetivamente realizadas pelas portas existentes. A queda completamente invisível continua como saldo, conforme o PRINCÍPIO 7b. `CLAUDE.md:163-168`, `bin/disjuntor.py:2937`, `:2963`, `bin/statusline_cota.py:54`.

## 2. Desenhos possíveis

### (a) Manter o desarme persistido

Sítios envolvidos:

- `bin/disjuntor.py:367-421` — confirmar persistência e ordenar as transições.
- `bin/disjuntor.py:2913-2951` — decisão e aviso do Agent.
- `bin/disjuntor.py:2961-2983` — disparo, desarme e liberação pelo Stop.

A leitura que fundamenta a transição precisa ocorrer sob a mesma trava nas duas portas. Comparar apenas `b4_para.desde` com o `agora` da chamada é insuficiente, pois esse relógio antecede a leitura da cota. Essa ordenação cura B6, mantendo a medida única para decisão e aviso. `bin/disjuntor.py:384-401`, `:4473`, `bin/hook_stop_fila1.py:1698-1700`.

Cumpre a matriz em condições normais. B7 permanece se a gravação falhar definitivamente. Conferir `gravou` permite reconhecer o erro, porém a autorização antiga continua no disco. Impedir o Agent abaixo de 98% por esse motivo ampliaria a restrição autorizada. `bin/disjuntor.py:415-419`, `:2940-2941`, `app/docs/BACKLOG.md:3367`.

### (b) Stop como único responsável pelo disparo, usando `resets_at`

Retirar a transição de estado do Agent. O Stop conservaria no `b4_para` a identidade da janela semanal que originou o disparo, além de `desde`, e removeria o marcador ao observar a escada desarmada. `bin/disjuntor.py:2820-2838`, `:2930-2941`, `:2961-2983`.

**Esse desenho cumpre as sete linhas literais da matriz de x_4**, inclusive a sequência em que Agent e Stop observam 3%. Elimina a dependência do Agent da trava e da gravação do estado B4. Ainda precisa serializar Stops concorrentes. `bin/tests/test_disjuntor.sh:688-737`, `bin/disjuntor.py:2963-2983`.

Entretanto, **a troca de login não garante mudança de `resets_at`**. O escritor copia o valor recebido no payload. `session_id` e `hora` são dados de forense pelo contrato vigente. O leitor verifica apenas a validade temporal do reset. O valor efetivamente enviado pelo harness após troca de login [nao verificado]. `bin/statusline_cota.py:11-13`, `:45-54`, `bin/disjuntor.py:2820-2838`.

Contraexemplo alcançável pelo escritor:

1. 98%, reset R, disparo atendido.
2. 97%, mesmo reset R, Agent passa.
3. 98%, mesmo reset R, Stop encontra a autorização antiga.

Essa alternativa reproduz B1 da c2. A matriz literal é insuficiente para certificar o rearme completo. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:2974-2978`, `bin/tests/test_disjuntor.sh:740-753`.

### (c) Usar outra evidência existente

| Evidência | Limitação |
|---|---|
| `hora` ou mtime da cota | Muda inclusive em atualizações sucessivas de 98%. Pode exigir outro handoff durante a mesma escada. `bin/statusline_cota.py:51-54` |
| AVISO do Agent | Abaixo de 75% inexiste aviso numérico. A própria gravação da trilha pode falhar. `bin/disjuntor.py:222-233`, `:2944-2951` |
| Transcript | O leitor existente de Agents cobre lançamentos assíncronos sem entrega e admite cauda incompleta. O Stop também pode chegar sem transcript. `bin/disjuntor.py:499-532`, `bin/hook_stop_fila1.py:1845-1848` |
| Consumir `b4_para` após a liberação | Resolve o reaproveitamento de uma autorização já consumida, mas pode repetir o primeiro `siga` em Stops concorrentes ou perder a continuidade de uma escada ainda armada. `bin/disjuntor.py:2974-2983` |

**Conclusão técnica.** Existe desenho sem gravação de estado pelo Agent que satisfaz a matriz literal. A prova do rearme completo, incluindo a queda observada exclusivamente pelo Agent, continua faltando nesse desenho. Dois históricos podem terminar com exatamente a mesma medida atual, reset, `b4_para` e handoff, embora somente um tenha admitido trabalho intermediário. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:2971-2983`.

O redesenho deve começar por essa distinção, com o Stop como candidato a dono exclusivo do disparo. Sua aceitação depende de passar também o RED de B1 da c2. A solução definitiva sem essa dependência de persistência ainda está [nao verificado].

## 3. MENOS-E-MAIS e ENTRADA-DE-OBRA

**MENOS-E-MAIS:** aplica-se expressamente ao LAÇO. Três bloqueios nasceram da tentativa de persistir o desarme nas duas portas. Há motivo técnico para reconsiderar essa responsabilidade antes de acrescentar novas transições. `CLAUDE.md:175-180`, `bin/disjuntor.py:2930-2941`.

**ENTRADA-DE-OBRA:**

- **Já faz?** A escada pela palavra já existia. O acionamento pela cota é a entrega nova autorizada. `app/docs/BACKLOG.md:3367`.
- **Quanto afeta?** Sessões afetadas, frequência das intercalações e duração das falhas [nao verificado]. O limite em colaboradores e minutos por competência dos cortes posteriores não fornece medida de impacto deste instrumento. `app/docs/CORTES.md:717`, `:724`.
- **Cabe na origem?** Sim. O predicado, o leitor e as portas B4 já existem. `bin/disjuntor.py:2820-2838`, `:2913-2983`.

A obra tem corte expresso e permanece dentro do seu dono original. `app/docs/BACKLOG.md:3367`, `app/docs/LEIS.md:59`, `:62`, `:146`.

## 4. B9 — menor cura do selo

Em `_dec`, exigir sucesso da execução e uma decisão recém-gravada na **trilha da raiz temporária existente**. Para o cenário neutro preparado pelo selo, cobrar silêncio acompanhado de `ALLOW fila 1 vazia`. O RC sozinho deixaria passar um hook que simplesmente executasse `exit 0`. `bin/tests/test_hook_stop_vivo.sh:43-44`, `:59-70`, `bin/hook_stop_fila1.py:144-154`, `:1921-1922`.

Na fase de base ausente, tirar nova fotografia dos logs após o controle que deliberadamente modifica a raiz de prova e comparar após o selo, mantendo também a cobrança da ausência da base. `bin/tests/test_disjuntor.sh:839-843`.

## 5. B5 — colisão com LIMPEZA

**Espera o pouso da LIMPEZA.** Ela está na primeira posição da raia INSTRUMENTO, e a lei veda construção concorrente de obras sobre o mesmo arquivo. `app/docs/BACKLOG.md:9`, `:2967`, `app/docs/CORTES.md:768`, `.claude/skills/raias-e-pouso/SKILL.md:36-38`.

Após esse pouso, corrigir a skill sobre a base atualizada e regenerar `claude_md_linhas.ref` no mesmo commit. B5 continua bloqueando o pouso da ESCADA. `bin/tests/test_claude_md_regras_preservadas.sh:118-138`, `CLAUDE.md:312-315`.

O pré-requisito PETREA-CODEX também continua registrado. Seu pouso na main [nao verificado]. `app/docs/BACKLOG.md:2966`, `:3367`.

## DECISÃO

**REDESENHAR**

## Brief do próximo construtor — DECISÕES

- **D1 — Provar a identidade do disparo.** Avaliar primeiro a responsabilidade exclusiva do Stop. Exigir equivalência com o rearme observado pelas duas portas antes de aceitar a retirada da persistência do Agent. **RED:** 98 → liberação → 97 vista somente pelo Agent → 98, com reset absoluto fixo, exige handoff novo. **Mutante:** considerar suficiente a igualdade de `resets_at`. `bin/disjuntor.py:2930-2983`, `bin/tests/test_disjuntor.sh:617-619`, `:740-753`.
- **D2 — Eliminar inversão temporal.** **RED:** atrasar uma observação desarmada enquanto outro Stop registra disparo posterior; o disparo posterior sobrevive. **Mutante:** apagar indiscriminadamente `b4_para` sob a trava. `bin/disjuntor.py:399-401`, `:2932`, `:2963-2983`.
- **D3 — Preservar decisão e diagnóstico quando falha o estado.** **RED:** estado com autorização anterior, falha real de persistência ou aquisição da trava, Agent desarmado com AVISO e retorno posterior a 98% sem reaproveitar autorização velha. **Mutante:** descartar confirmação da gravação ou executar operação falível antes do AVISO. `bin/disjuntor.py:389-419`, `:2940-2947`, `bin/tests/test_disjuntor.sh:1175-1192`.
- **D4 — Selar ilegibilidade e preservação de estado.** **RED:** disparo atendido, cota torna-se ilegível, Agent passa com AVISO, cota volta a 98% e exige novo handoff. Cobrar preservação de chaves alheias com `b4_para` presente. **Mutantes:** desarmar somente com medida legível; `est.clear()`. `bin/tests/test_disjuntor.sh:707-728`, `:740-778`.
- **D5 — Certificar execução e isolamento do Stop.** **RED:** ambas as modalidades devem produzir decisão na trilha temporária e preservar os logs da raiz julgada. **Mutantes:** caminho copiado inexistente, `exit 0` sem decisão, `HOOK_STOP_RAIZ="$R"` somente na fase de base ausente. `bin/tests/test_hook_stop_vivo.sh:47-75`, `bin/tests/test_disjuntor.sh:823-843`.
- **D6 — Atualizar a lei vigente após LIMPEZA.** **RED:** selo de preservação das regras acusa alteração legítima antes de atualizar a referência. **Mutante:** restaurar o texto de escada exclusivamente pela palavra após regenerar a referência correta. Conferência semântica contra o aval. `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `bin/tests/test_claude_md_regras_preservadas.sh:116-138`.
- **D7 — Preservar a entrega original.** Matriz integral, limiar inclusivo, palavra prioritária, passagem do Codex e guarda DIFF/apply. **RED e mutantes:** conservar as cobranças existentes contra igualdade, limiar estrito, freio gradual religado e ilegibilidade que arma. Retirar auxiliares órfãos que resultarem do redesenho. Selo integral verde, opus final e APROVA-DIFF. `bin/tests/test_disjuntor.sh:2389-2408`, `app/docs/LEIS.md:139`, `CLAUDE.md:172-174`, `:301`.

Execução dos REDs, mutantes e selos [nao verificado]. A escolha do desenho e do encaixe é decisão técnica coberta pela lei existente. `.claude/skills/paradas-e-avais/SKILL.md:40-46`, `CLAUDE.md:219-227`.

perguntas de lei: 0

## 18/12 21:53 · sessao 11da010255ff · - · - · origem=Ronald (tmux)

- **Escopo:** o aval de 10/12 continua autorizando a migração no motor dentro das quatro invariantes. O corte de 18/12 restringe o desenho a uma decisão no juiz declarado e uma leitura no motor. Não existe revogação literal por número de linha. Os sítios financeiros da seção 5 de x₁ perdem autorização para decidir autonomamente, mas seguem autorizados para retirar derivações próprias e transportar a resposta. (`app/docs/PROMPTS.md:3700,4013`; `app/docs/CORTES.md:767`; `CLAUDE.md:189-192`)

- **Base noturna:** o histórico emprega base como árvore de comparação, em oposição às candidatas ainda em construção, e também como base da HE. A frase do aval não identifica um commit ou fórmula quantitativa. (`app/docs/RELATO.md:325,2913`; `app/docs/BACKLOG.md:2903`; `app/docs/PROMPTS.md:3718`). O código presente desconta noturno exclusivamente pela geometria dos intervalos (`app/ponto/motor_calculo_v2.py:1089-1107,2167-2178`). O histórico rejeitou pagar pausa inteiramente noturna e produzir N420 com T375 (`app/docs/RELATO.md:2934,2913`). Logo, jornada inteiramente noturna com desconto escalar determinável de 60 exige N360 em 22–05, enquanto jornada parcialmente noturna conserva a lacuna quantitativa.

- **Cauda:** o precedente RAMO2 determina o resultado para pausa localizada na cauda, mas não determina distribuição de duração sem localização. (`app/docs/PROMPTS.md:3071`; `app/docs/LEIS.md:79-82,117`).

- **Crédito aberto:** L-115 resolve saída posicional após pausa fechada, L-095 resolve lavratura única e L-131 resolve atribuição depois de vão reconhecido. Nenhuma responde à composição financeira com períodos previamente pagos em jornada aberta. (`app/docs/LEIS.md:115,154,158`; `app/ponto/motor_calculo_v2.py:2795-2857`).

- **Déficit fundido:** zero ocorrência em x₄ permite registrar sem obra ou sonda nova pelo MENOS-E-MAIS. (`CLAUDE.md:175-180,233-239`; `app/docs/LEIS.md:154`).

- **Brief:** `padrao=juiz unico` existe em `app/docs/GLOSSARIO.md:12` e `app/docs/PLANO-PADROES.md:58`. O caso col1023 06/11 e 12/11 deve conservar main porque é L-084, conforme corte posterior (`app/docs/PROMPTS.md:3996`; `app/docs/RELATO.md:10218`). As sete provas do laço c71 são obrigatórias (`app/docs/CORTES.md:767`), mas o registro disponível enumera sete sítios sem descrição integral das fixtures (`app/docs/RELATO.md:10340`). Valores exatos da main e detalhes desses casos [nao verificado].

## 18/12 21:52 · sessao 7a76e6661017 · - · - · origem=Ronald (tmux)

**O desenho sem gravação de estado pelo Agent cumpre a matriz literal de x_4, mas deixa escapar o B1 de c2.** A diferença precisa ser decidida explicitamente pelo laço. `bin/disjuntor.py:2932-2941,2961-2983`.

- **Manter desarme persistido.** Serializar leitura e transição B4 sob a mesma trava nas duas portas, preservar a medida usada no AVISO e observar `gravou`. Elimina inversão B6. A falha de persistência B7 continua exigindo uma decisão, pois liberar o Agent preserva o marcador antigo, enquanto negá-lo abaixo de 98% amplia o aval. Sítios `bin/disjuntor.py:367-423,2913-2951,2961-2983`.
- **Stop como único responsável por `b4_para`, identificado pelo reset.** Remover `_b4_desarma` do Agent, guardar o reset no disparo do Stop e limpar quando o Stop observar escada desarmada. Cumpre as sete linhas literais de x_4, incluindo Agent seguido de Stop a 3%. Falha em 98→97→98 com reset idêntico e queda observada exclusivamente pelo Agent. A palavra continua prioritária e independe do reset. Serializar as observações no Stop resolve a corrida entre Stops, permanecendo a atualização independente da status line. Sítios `bin/disjuntor.py:2917-2941,2961-2983`.
- **Prova pela hora da medida ou evidências existentes.** `hora` muda inclusive em sucessivas medidas de 98%, portanto rearmaria indevidamente e quebraria o único `siga`. A trilha do Agent não registra baixas inferiores a 75%, tem resolução de segundos e engole falhas. O transcript de agentes em voo cobre apenas os lançamentos async sem entrega e pode estar truncado. Esses dados não provam universalmente o fim do disparo anterior. `bin/statusline_cota.py:45-54`, `bin/disjuntor.py:222-233,499-530,2944-2951,2974-2983`.

**Login não garante mudança de `resets_at`.** O escritor copia o reset recebido do harness, independentemente de `session_id`. O contrato registra hora e sessão apenas para forense, e o leitor valida pelo reset futuro. Medidas sucessivas com percentuais distintos e reset idêntico são aceitas pelo produtor. Qual valor o harness realmente envia em troca de login [nao verificado]. `bin/statusline_cota.py:4-13,45-54`, `bin/disjuntor.py:2820-2838`.

RED necessário para qualquer desenho que invoque a janela semanal, usando reset absoluto fixo na sequência 98→97→98. O auxiliar atual calcula `date + segundos` a cada chamada, podendo mascarar um mutante que rearmaria somente quando o reset mudasse. `bin/tests/test_disjuntor.sh:617-619,740-760`.

Minha recomendação é **REDESENHAR**, mantendo a responsabilidade de disparo no Stop e explicitando o limite da observação persistida pelo Agent. A escolha entre abandonar o rearme observado exclusivamente pelo Agent e manter sua garantia em falha de gravação não pode ser ocultada pela matriz literal. `CLAUDE.md:163-168,175-179,213-220`.

## 18/12 21:51 · sessao 7d45e6ab4d3d · - · - · origem=Ronald (tmux)

- **B8** introduz lacuna de selo na cura de B1 da c2. Os testes de ilegibilidade executam após a remoção de `b4_para`, e o teste de rearme só exercita cota legível baixa. `bin/tests/test_disjuntor.sh:707–729`, `:746–755`. O mutante que pula o desarme quando `medida is None` conserva a autorização antiga. A expiração natural constitui produtor real da ilegibilidade. `bin/disjuntor.py:2827`, `:2937–2941`, `:2978`. Exigir RED pelas duas portas, com disparo anterior atendido, queda ilegível, retorno a 98% e novo handoff. A preservação dos demais campos precisa ser cobrada com `b4_para` presente, matando `est.clear()`. `bin/tests/test_disjuntor.sh:768–778`. Sobrevivência integral dos mutantes [nao verificado].

- **B9** continua a classe de isolamento de B4 da c2, acrescida de falso verde na modalidade de cópia. O caminho inicial é checado antes de `HOOK` mudar, e a execução sem stdout é aceita independentemente do RC. `bin/tests/test_hook_stop_vivo.sh:26`, `:47–49`, `:59–75`. A menor prova robusta exige RC zero e decisão correspondente recém-gravada na trilha temporária existente. Para o cenário neutro atual, cobrar silêncio e `ALLOW fila 1 vazia`. `bin/tests/test_hook_stop_vivo.sh:43–44`, `bin/hook_stop_fila1.py:40–56`, `:144–154`, `:1178–1183`, `:1921–1922`. RC sozinho permite mutante `exit 0`. Na segunda fase do isolamento, tirar nova fotografia de logs após o controle que os altera e comparar depois do selo, mantendo a base ausente. `bin/tests/test_disjuntor.sh:839–843`. Mutantes incluem caminho copiado inexistente, execução vazia com sucesso e redirecionamento explícito para `$R` somente com base ausente.

- **B7** dispõe de reprodução por falha real de escrita já empregada no selo, com diretório sem permissão de gravação. `bin/tests/test_disjuntor.sh:586–590`, `:1172–1192`. Sem modificar B3, reutilizar a técnica para a anterior autorização B4 conservada após falha do desarme. `bin/disjuntor.py:404–419`, `:2932`, `:2978`. A trava também pode ser disputada por chamadas reais, incluindo Stop que executa B3. `bin/hook_stop_fila1.py:1704`, `bin/disjuntor.py:1892–1897`, `:2050`. Frequência real [nao verificado].

- **B6** também admite inversão por Stop desarmado atrasado. `bin/disjuntor.py:2963–2967`. Comparar `desde` ao `agora` da chamada sozinho deixa inversão possível, pois o timestamp antecede a observação. `bin/disjuntor.py:4473`, `bin/hook_stop_fila1.py:1698–1700`.

A inspeção foi estática. Execução dos REDs e mutantes [nao verificado].

## 18/12 21:51 · sessao 26f28a7e312c · - · - · origem=Ronald (tmux)

**REDESENHAR**, preservando o corte e o PRONTO de ESCADA-PELA-COTA. O laço dispara por 5 → 5 bloqueios no mesmo arquivo. A próxima construção depende da decisão conferida e registrada pelo Code. `CLAUDE.md:212-218`

- **MENOS-E-MAIS:** exige revisão do desenho antes da próxima construção. A cura deve permanecer na origem B4, com o menor mecanismo capaz de atender ao contrato inteiro. `CLAUDE.md:175-180`, `CLAUDE.md:11-13`.
- **ENTRADA-DE-OBRA:** a base somente armava pela palavra, conforme x_5. A obra é instrumento expressamente autorizado, com porta e escritor existentes. Impacto em sessões reais [nao verificado]. A medida em colaboradores e minutos por competência dos cortes posteriores pertence ao contexto de folha, e sua ausência não demonstra impacto zero. `app/docs/BACKLOG.md:3367`, `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`, `app/docs/CORTES.md:724`.
- **B5 deve esperar o encaixe após LIMPEZA**, mantendo-se como bloqueio do pouso da ESCADA. A lei impede raias concorrentes sobre arquivo comum, e LIMPEZA ocupa a primeira posição da raia de instrumentos. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2967`, `app/docs/CORTES.md:768`, `.claude/skills/raias-e-pouso/SKILL.md:36-38`. A referência deve ser regenerada sobre a base atualizada no mesmo commit da alteração da skill. `bin/tests/test_claude_md_regras_preservadas.sh:118-138`, `CLAUDE.md:312-315`.
- **Rito de pouso:** selo verde, opus final e APROVA-DIFF, com pouso próprio de instrumento. `CLAUDE.md:172-174`, `CLAUDE.md:293-307`, `app/docs/LEIS.md:133`. Pouso do pré-requisito PETREA na main [nao verificado].
- **Perguntas de lei: 0.** O encaixe e a cura são decisões técnicas cobertas pela lei existente. `CLAUDE.md:194-225`, `.claude/skills/paradas-e-avais/SKILL.md:47-53`, `app/docs/LEIS.md:140`.

## 18/12 21:49 · sessao 7924ff6ad460 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | proximo: construir o núcleo determinável da fatia 2 após ! do Ronald no motor | onde: app/ponto/motor_calculo_v2.py:3068

## 1. Soma sem dupla contagem

A segunda medida completa a primeira para as fatias 2 e 3. Os 28 pares competência–colaborador de `CASOS` da sonda são exatamente os 28 pares publicados como `FALHA_CONTROLE` em x₁. A seleção é por competência e ID conjuntamente. São 22 colaboradores em outubro e seis em novembro. Dezembro já estava completo. (`x_4_sonda.py:10`; `x_1_medida_frota.txt:4-31`) [nao verificado]

| Competência | Colabs lidos x₁ + x₂ | Dias-colab lidos x₁ + x₂ | Controle zero |
|---|---:|---:|---:|
| 10 | 675 + 22 = 697 | 20.250 + 660 = 20.910 | 20.910 |
| 11 | 647 + 6 = 653 | 20.057 + 186 = 20.243 | 20.243 |
| 12 | 602 + 0 = 602 | 18.060 + 0 = 18.060 | 18.060 |
| **Total** | **1.952** | **59.213** | **59.213** |

Fonte — `x_1_medida_frota.txt:32-47`; `x_2_medida_846.txt:364-366,432-434,485-492`.

A partição por chave está comprovada. A identidade do conteúdo da base entre os dois momentos de medição está [nao verificado].

### Efeito consolidado da fatia 2

| Competência | Colabs com delta | Dias-colab com delta | Colabs com delta mensal | Colabs com delta no exportador |
|---|---:|---:|---:|---:|
| 10 | 438 + 21 = **459** | 3.637 + 161 = **3.798** | 448 | 445 |
| 11 | 473 + 6 = **479** | 4.002 + 48 = **4.050** | 464 | 460 |
| 12 | **465** | **3.284** | 452 | 449 |
| **Total** | **1.403** | **11.132** | **1.364** | **1.354** |

Fonte — `x_1_medida_frota.txt:34,39,44`; `x_2_medida_846.txt:366,434,487`.

O total de colaboradores representa pares colaborador–competência. O número de pessoas únicas nas três competências está [nao verificado].

Nas duas medidas, o delta de grade, competências exportadas e guardadas foi zero. A fatia 3 também apresentou zero delta nos 59.213 dias-colab. (`x_1_medida_frota.txt:32-47`; `x_2_medida_846.txt:366,423,434,476,487,489`)

### Minutos líquidos por rubrica diária — x₁ + x₂

Valores aproximados. As somas por classe de x₁ foram publicadas com uma casa decimal. [nao verificado]

| Rubrica | Comp. 10 | Comp. 11 | Comp. 12 |
|---|---:|---:|---:|
| horas_intra_indenizada | −79.260,3 | −83.983,8 | −67.363,1 |
| horas_trabalhadas | −85.823,1 | −92.525,3 | −74.264,6 |
| horas_noturnas | −6.371,4 | −6.008,6 | −5.262,9 |
| horas_atraso | +1.332,7 | +1.876,1 | +1.496,1 |
| horas_saida_antecipada | +1.081,8 | +1.183,3 | +710,4 |
| horas_extras_100 | −195,2 | −231,3 | −41,0 |
| horas_extras_100_feriado | −181,0 | −227,4 | −21,6 |
| horas_extras_100_noturna | −60,0 | 0 | 0 |
| horas_extras_50 | −8,8 | −5,6 | −0,6 |
| horas_extras_50_noturna | 0 | 0 | −0,1 |

Fonte — soma das classes de `x_1_medida_frota.txt:50-111` com `RUBRICAS_DIA TOTAL` de `x_2_medida_846.txt:421,474`.

As HE de feriado e noturnas incluem classificações da HE. Somá-las entre si como se fossem rubricas independentes duplicaria minutos. (`app/folha/export.py:419-475`)

**Limites da soma**

- Minutos mensais, eventos do exportador, ajustes sem dia, medidas auxiliares do motor e volumes absolutos estão disponíveis em x₂. Seus correspondentes integrais de x₁ estão [nao verificado]. (`x_2_medida_846.txt:384-421,450-474`)
- Para a fatia 4, x₁ já informa cobertura integral do censo. Somar posteriormente o censo de x₂ ao de x₁ duplicaria a exposição dos casos selecionados. O agregado da frota da fatia 4 está [nao verificado]. (`x_1_medida_frota.txt:47`; `x_4_sonda.py:10`)

Os 11.132 dias medem o efeito da troca experimental. A quantidade de dias que receberiam uma cura integralmente correta ainda está [nao verificado].

## 2. Tamanho das lacunas

### Contagem efetivamente publicada [nao verificado]

Cada célula contém **dias / colaboradores**.

| Lacuna | Comp. 10, x₂ | Comp. 11, x₂ | Comp. 12, x₂ | Frota completa |
|---|---:|---:|---:|---|
| a. Crédito admitido em jornada aberta | 3 / 2 | 4 / 2 | 0 / 0 | [nao verificado] |
| b. Duração sem distribuição na base HE | 0 / 0 | 0 / 0 | 0 / 0 | [nao verificado] |
| c. Destino do déficit da pausa interna fundida | 0 / 0 | 0 / 0 | 0 / 0 | [nao verificado] |

Fonte — `x_2_medida_846.txt:380-383,425-431,446-449,478-484,490-491`.

Os zeros de b e c representam ausência dessas pendências na publicação de x₂. Em dezembro, a segunda sonda sequer tem colaboradores selecionados. A publicação fornecida de x₁ não contém o censo correspondente de pendências. (`x_2_medida_846.txt:380-383,446-449,485-492`; `x_1_medida_frota.txt:32-47`)

### a. Crédito da fatia 4 em jornada aberta

| Competência | Dias abertos avaliados | Crédito admitido | Trabalhado creditado | Déficit calculado no par |
|---|---:|---:|---:|---:|
| 10 | 14 / 7 | 3 / 2 | 689,7443 min | 0 min |
| 11 | 7 / 3 | 4 / 2 | 1.406,8206 min | 180 min |
| 12 | 0 / 0 | 0 / 0 | 0 min | 0 min |

Fonte — `x_2_medida_846.txt:426-431,479-484,491`.

**Lei escrita parcial.** L-031 determina o déficit, L-032 determina a dedução da pausa e L-131 determina a atribuição do déficit depois do último vão reconhecido. A composição com pagamentos anteriores em jornada aberta continua sem resposta localizada. (`app/docs/LEIS.md:79-82,154`)

A main calcula o período candidato e transporta trabalhado, minutos fora da janela e base HE para o período aberto. O déficit indenizável calculado naquele candidato não é transportado pelo mesmo ramo. (`app/ponto/motor_calculo_v2.py:2836-2857`)

Os 180 minutos da competência 11 representam exposição calculada no candidato. Seu efeito financeiro independente está [nao verificado].

**MENOS-E-MAIS.** Os sete dias de quatro pessoas de x₂ caberiam numericamente em lista ao DP, e suas exposições estão publicadas como não exportadas e não guardadas. Falta o censo de crédito admitido, conflito com par pago e proteção financeira da frota de x₁ para aplicar definitivamente o critério. (`x_2_medida_846.txt:92-93,165-166,336,344-348,426-431,479-484`; `CLAUDE.md:175-180,233-239`) [nao verificado]

### b. Duração sem horário com cauda HE

**Lei escrita parcial.** A dedução da duração cadastrada está estabelecida. A classificação da cauda também. A divisão do desconto entre a base HE e a cauda permanece sem regra quantitativa localizada. (`app/docs/LEIS.md:82,117`; `app/docs/CORTES.md:708`)

Falta publicar, para toda a frota, `DURACAO_SEM_DISTRIBUICAO_BASE_HE`, com dias distintos, IDs distintos, duração descontável, duração da cauda e situação exportada/guardada. (`x_2_medida_846.txt:380-383,446-449`; `app/ponto/motor_calculo_v2.py:1950-1975`)

**Há uma distribuição igualmente necessária no noturno.** A classe `DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL` produziu os seguintes efeitos em x₁.

| Competência | Dias com delta | Colabs da classe |
|---|---:|---:|
| 10 | 511 | 61 |
| 11 | 569 | 70 |
| 12 | 427 | 74 |

Fonte — `x_1_medida_frota.txt:54,74,96`.

Esses números identificam dias com delta da classe. O número exato de dias que precisam de distribuição noturna permanece [nao verificado].

O histórico registra a pergunta sobre o desconto noturno por duração como respondida. A resposta disponível diz que o noturno segue a base. O critério quantitativo de distribuição continua [nao verificado]. (`app/docs/RELATO.md:10395`; `app/docs/PROMPTS.md:3718`)

**MENOS-E-MAIS.** Para a cauda HE falta o censo integral. Para o noturno parcialmente atingido, a classe medida tem dimensão superior ao limiar de dez colaboradores em cada competência. (`CLAUDE.md:233-239`; `x_1_medida_frota.txt:54,74,96`)

### c. Último gozo dentro de período fundido

**Lei escrita parcial.** L-131 decide completamente os vãos entre períodos distintos. Para o exemplo de 480 minutos trabalhados e dois vãos de 15 minutos, com devido de 60, a indenização correta é 0/0/30. A atribuição dentro de um único período fundido permanece em aberto. (`app/docs/LEIS.md:154`; `x_1_medida_frota.txt:2`)

Falta o censo integral de `DESTINO_DEFICIT_PAUSA_INTERNA`, distinguindo gozo interno, déficit positivo e período destinatário. O zero delta da fatia 3 não mede essa pendência. (`app/ponto/motor_calculo_v2.py:3198-3209,3257-3297`; `x_2_medida_846.txt:422-424,475-477`)

Os quatro dias de `SEM_DESTINATARIO_UNICO_DA_PAUSA` em outubro pertencem à guarda da fatia 2, que exige um par destinatário único. São uma contagem diferente. (`x_2_medida_846.txt:383`; x₄, função `validar_par_unico`)

**MENOS-E-MAIS.** A aplicação definitiva depende da contagem ausente de x₁. (`CLAUDE.md:175-180,233-239`)

### Perguntas de lei restantes ao Ronald

As três perguntas abaixo ficam condicionadas à recuperação do censo integral e à aplicação do MENOS-E-MAIS. Seus casos ficam fora da construção imediata.

1. **Quando parte de uma jornada aberta já foi paga, como acertar o intervalo?** Sete dias e quatro pessoas conhecidos.

   - A. Conservar o crédito atual e entregar os conflitos ao DP. Custo conhecido de sete dias para conferir.
   - B. Recompor o dia inteiro, acertando uma única vez a pausa e o suprimido. Exige alterar a composição do crédito aberto. Há 180 minutos de déficit candidato a conferir.

   Dimensão restante e custo financeiro [nao verificado]. (`x_2_medida_846.txt:426-431,479-484`; `app/ponto/motor_calculo_v2.py:2836-2857`)

2. **Quando a pausa tem somente duração, de qual trecho devem sair os minutos?**

   - A. Descontar primeiro da base HE e, quando houver parte diurna suficiente, primeiro do diurno.
   - B. Ratear o desconto pela duração dos trechos efetivamente trabalhados, inclusive cauda e noturno.

   No exemplo bruto 780, base 720 e pausa 60, a opção A produz base líquida 660 e cauda 60. O rateio produz base líquida aproximada de 664,62 e cauda de 55,38. O trabalhado total é 720 em ambas. O custo é escolher uma regra nova para distribuição, com reflexo em HE e adicional noturno. Foram publicados 1.507 dias alterados da classe parcialmente noturna. O número de dias com cauda nessa situação e o custo em dinheiro estão [nao verificado]. (`app/docs/LEIS.md:82,85-86,117`; `x_1_medida_frota.txt:54,74,96`)

3. **Quando o último intervalo fica dentro de um único período fundido, onde registrar o suprimido?**

   - A. Registrar todo o déficit uma vez naquele período.
   - B. Exigir a resolução administrativa da geometria antes de atribuir o déficit.

   A opção A exige completar a atribuição da L-131. A opção B exige trabalho do DP para cada ocorrência. x₂ publicou zero ocorrências. Quantidade na frota e custo financeiro [nao verificado]. (`app/docs/LEIS.md:154`; `x_2_medida_846.txt:422-424,475-477`)

## 3. LAMPADA_ACESA_SEM_INSTANTE

| Competência | Dias | Colabs |
|---|---:|---:|
| 10 | 39 | 22 |
| 11 | 9 | 6 |
| 12 | 0 | 0 |

Fonte — `x_2_medida_846.txt:382,449`.

**Sim, existe um produtor que acende a lâmpada sem batida.** A dispensa por ausência integral ou justificativa aprovada grava `acesa=True`, `luz=None` e o motivo `dispensada`. Uma ausência parcial pode dispensar especificamente o marco alcançado por sua cobertura. (`app/ponto/services/cartorio.py:852-883`; `app/escala/utils.py:1352-1378`)

Também é possível faltar um instante legível. A identificação do motivo particular dos 48 dias está [nao verificado]. (`app/ponto/marcos.py:20-29`; `app/ponto/juiz_batida.py:89-122`)

### Resposta pela regra

A dispensa satisfaz a obrigação de marcar. O gozo apurável exige seu próprio fundamento temporal. A resposta validada torna-se registro de intervalo, enquanto falta de resposta ou recusa mantém a indenização aplicável. (`app/docs/LEIS.md:97,121`; `app/docs/CORTES.md:449`)

### Resposta atual da main

Em `periodos_do_dia`, o ramo de pausa batida exige ambos os instantes. Quando essa condição falha, `elif ii or fi` responde:

- `minutos = cad_min`
- `fonte = cad_fonte`
- Acrescenta pergunta de intervalo sem batida completa quando o nominal é positivo.

A saída ainda pode conter `inicio=None`, `fim=None`, lista de pausas vazia e nominal positivo. (`app/ponto/juiz_batida.py:385-406,430-439`)

O B1 de duas lâmpadas apagadas, a marcação de uma ponta e a lâmpada acesa sem instante podem cair nesse mesmo retorno. (`app/ponto/juiz_batida.py:385-406`)

**Contrato:** transportar a dispensa e distinguir esses estados por pausa. A ausência de instante impede fabricar um gozo. Havendo ato de dispensa, respeitar a autoridade da ausência. Sem evidência suficiente, preservar a pendência e encaminhá-la à origem. (`app/ponto/services/cartorio.py:623-627,873-882`; `app/docs/LEIS.md:124`)

O dinheiro efetivamente apurado nesses 48 dias está [nao verificado].

## 4. Contrato da fatia 2

### 4.1 Origem única

Construir no juiz existente `periodos_do_dia`, com o leitor cadastral `intervalo_cadastrado`. Preservar os papéis, instantes e geometria fornecidos pelas autoridades atuais. (`app/core/juizes.py:1214-1221`; `app/ponto/juiz_batida.py:136-188,225-239`)

O cadastro vem do vínculo vigente e do DNA do dia, utilizando `pausas_do_dia`, com template na ausência de célula. Validar piso, modo e janelas na origem cadastral. (`app/escala/models.py:594-623,1313-1355`)

Proposta de contrato de saída por pausa:

- Origem e valor nominal, modo fixo ou duração, flag indenizável e devido aplicável.
- Evidências reais, dispensa, resposta validada ou recusada e estado de completude.
- Janela cadastral, quando existente, e segmento de gozo reconhecido, quando existente.
- Decisão de dedução, déficit aplicável e atribuição temporal determinável.
- Motivo explícito de pendência quando faltar julgamento.

Manter a assinatura e as chaves existentes de `periodos_do_dia`, inclusive `com_intervalo=False`. O juiz entrega a decisão e seus fundamentos. Os escritores financeiros existentes materializam as rubricas. (`app/ponto/juiz_batida.py:225-234,371-372,430-439`; `app/ponto/tests/test_juiz_batida.py:222-250`)

### 4.2 Tabela de casos pela regra

**Gabarito de construção.** Valores em minutos. T é trabalhado, I é indenizado, N é noturno de relógio e HE é hora extra. Exemplos condicionados a jornada ordinária, sem feriado, sem cauda, com o previsto líquido correspondente e regime noturno 22h–05h sem prorrogação. São casos construídos pela regra, com execução [nao verificado]. (`app/docs/LEIS.md:79-86`; `app/ponto/motor_calculo_v2.py:2018-2055,3148-3166`)

| Classe | Cadastro e batidas | T | I | N | HE |
|---|---|---:|---:|---:|---:|
| PAUSA_NOMINAL, flag False | 07–19, fixa 12–13. E07 S19 | 660 | 0 | 0 | 0 |
| PAUSA_NOMINAL + RECORTE_NOTURNO | 19–07, fixa 01–02. E19 S07 | 660 | 0 | 360 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL | 19–07, duração 60. E19 S07 | 660 | 0 | 360–420 | 0* |
| MINIMO | 07–19, devido 60. E07 S12 E12:58 S19 | 662 | 2 | 0 | 0 |
| MINIMO + RECORTE_NOTURNO | 19–07, devido 60. E19 S01 E01:58 S07 | 662 | 2 | 362 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO | 14–02, duração 60. E14 S18 E18:58 S02 | 662 | 2 | 240 | 0 |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO + RECORTE_NOTURNO | 14–02, duração 60. E14 S23 E23:58 S02 | 662 | 2 | 182 | 0 |
| PAUSA_EM_PARTE + PAUSA_NOMINAL | 07–19, fixa 12–13. E12:50 S17 | 240 | 0 | 0 | 0 |
| PAUSA_EM_PARTE + PAUSA_NOMINAL + RECORTE_NOTURNO | 18–06, fixa 22–23. E22:58 S06 | 420 | 0 | 360 | 0 |
| MINIMO + UMA_PONTA, sem validação | 07–19, pausa 12–13. E07 S12 S19, bordas reconhecidas | 720 | 60 | 0 | 0 |
| L084_COM_PAUSA + PAUSA_NOMINAL | 07–19, fixa 12–13. E14 S02 | 720 | 60 | 240 | 0 |
| L084_COM_PAUSA + PAUSA_NOMINAL + RECORTE_NOTURNO | 13–01, fixa 23–00. E17 S05 | 720 | 60 | 420 | 0 |

Fontes — L-031/L-032/L-035/L-036 e L-084 em `app/docs/LEIS.md:79-86,118`; `app/docs/CORTES.md:449,708`; `app/docs/BACKLOG.md:1754`; `app/ponto/motor_calculo_v2.py:1738-1762,1875-1878,1927-1929,3070-3093,3151-3165`.

\* O exemplo estabelece T e I, sem cauda HE. O valor exato do noturno permanece sujeito à distribuição da pausa sem horário. (`app/docs/LEIS.md:82,85-86`)

### Casos complementares obrigatórios

| Caso | Cadastro e batidas | T | I | N | HE |
|---|---|---:|---:|---:|---:|
| Jornada toda noturna, pausa por duração | 22–05, duração 60, False. E22 S05 | 360 | 0 | 360 | 0 |
| Até 4h, duração | 07–19, duração 60. E07 S11 | 240 | 0 | 0 | 0 |
| Até 4h, fixa fora da presença | Fixa 12–13. E07 S11 | 240 | 0 | 0 | 0 |
| Até 4h, fixa parcialmente alcançada | Fixa 12–13. E12:50 S16:50 | 230 | 0 | 0 | 0 |
| Ajuste individual comprovado | 07–19, devido 30. Pausa batida de 20 | 700 | 10 | 0 | 0 |
| SDF válido, B1, pré-assinalado | 07–19, pausa 60. E07 S19 | 660 | 0 | 0 | Regra SDF |
| SDF válido, gozo efetivo | 07–19, pausa batida de 20 | 700 | 0 | 0 | Regra SDF |

Fontes — `app/docs/LEIS.md:79-86,625,632-633`; `app/docs/CORTES.md:708`; `app/docs/BACKLOG.md:1754`; `app/escala/models.py:6-21`.

**Condições que o construtor precisa respeitar**

- **Flag True:** na ausência de gozo, aplicar o suprimido da L-031. Preservar a valoração do núcleo vigente nesse ramo. A troca universal para T660/I0 é incorreta. (`app/docs/LEIS.md:79-80`; `app/docs/PROMPTS.md:3715`; `app/docs/RELATO.md:260,1802`)
- **Flag False:** pré-assinalação B1 elegível, com desconto nominal incidente e I0. A cobrança das marcas segue o núcleo vigente. (`app/docs/LEIS.md:79,82`; `app/docs/BACKLOG.md:2903`)
- **Pausa batida a menor:** indenizar exatamente o devido menos o gozo reconhecido, independentemente da flag. Preservar o piso de reconhecimento do par, inclusive o caso das duas marcas separadas por dois minutos. (`app/docs/LEIS.md:80`; `app/docs/PROMPTS.md:3718`)
- **Ajuste individual:** exigir fundamento válido para o devido de 30 minutos. Cadastro abaixo do piso sem fundamento segue a validação existente e a lista ao DP. (`app/docs/LEIS.md:80,632`; `app/docs/BACKLOG.md:2948`)
- **SDF:** zerar a indenização somente com reconhecimento cadastral próprio. A existência de leitor SDF completo na cópia está [nao verificado]. (`app/docs/LEIS.md:81,625`)
- **Uma ponta validada:** utilizar o registro resultante da validação e retirar a indenização conforme o corte. Recusa ou falta de resposta mantém o suprimido. Validação sem registro temporal suficiente fica pendente para quantificação do gozo. (`app/docs/CORTES.md:449`)

### 4.3 Limites imediatos da construção

| Pendência adicional em x₂ | Comp. 10, dias/colabs | Comp. 11, dias/colabs |
|---|---:|---:|
| ATA_SEM_RESPOSTA_FINANCEIRA_SEGURA | 30/14 | 3/2 |
| FOLGA_SEM_MARCO | 10/6 | 3/2 |
| SEM_DESTINATARIO_UNICO_DA_PAUSA | 4/3 | 0/0 |
| DEFICIT_DIA_CURTO_SEM_REGRA_ESPECIFICA | 0/0 | 1/1 |

Fonte — `x_2_medida_846.txt:380-383,446-449`.

Preservar a resposta vigente nas chamadas sem autoridade suficiente, L-084, crédito da fatia 4, Partido e gozo real do 12x36 curto reservado à fatia 1. (`app/docs/LEIS.md:118,124`; `app/ponto/motor_calculo_v2.py:2183-2201,2796-2857,3061-3068,3198-3209`)

Nos três dias de x₁ com classe combinada L-084 e PAUSA_NOMINAL houve delta. A origem desse delta em uma chamada L-084 específica está [nao verificado]. (`x_1_medida_frota.txt:88-91,110-111`)

A fatia 3 pode permanecer sem construção. O precedente de encerramento sem pouso por impacto zero existe. Antes de encerrá-la definitivamente, falta recuperar seu censo de pendências de x₁. (`app/docs/BACKLOG.md:3342`; `CLAUDE.md:233-239`)

### 4.4 Propriedades fixas

1. Cada pausa é julgada uma vez, pela origem existente, com cadastro do dia e evidência correspondente.
2. A geometria e os instantes reais conservam sua testemunha. A duração declarada é uma quantidade escalar.
3. T resulta do bruto menos o desconto devido. A base HE e a cauda conservam sua atribuição própria.
4. N de relógio fica entre zero e T de relógio. A conversão legal de N utiliza a régua vigente do regime.
5. I é o déficit exato quando devido. A mesma parcela já retirada do previsto entra uma única vez no limite da HE.
6. A soma das partes coincide com o total. Recalcular é idempotente. O previsto conserva independência do realizado.
7. DiaPago, mensal, espelho, PDF e TXT leem os resultados da mesma decisão. Grade e realizado factual conservam sua finalidade própria.

Fontes — `CLAUDE.md:11-25,39-45`; `app/docs/LEIS.md:80-86,117,159`; `app/ponto/motor_calculo_v2.py:1089-1146,2018-2055`; `app/ponto/services/es

[truncado em 20000 de 25883 caracteres]

## 18/12 21:48 · sessao 26140206359f · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 5 | proximo: curar rearme concorrente, falhas de desarme, selos e regra vigente | onde: bin/disjuntor.py:2932

## 1. Conferência dos bloqueios de c2

| Bloqueio | Veredito c3 |
|---|---|
| B1 — Rearme | Curado na sequência serial. Agent e Stop removem `b4_para` quando observam o desarme. Restam os problemas B6 e B7 abaixo. `bin/disjuntor.py:2932`, `:2940`, `:2967` |
| B2 — Aviso divergente | Curado no caminho normal. As duas portas recebem a medida da própria decisão e o Stop avisa quando ela é ilegível. Resta a exceção descrita em B7. `bin/disjuntor.py:2922`, `:2941`, `:2966` |
| B3 — Mutante de igualdade | Curado. Ambas as portas são cobradas a 99%, sem a palavra. O mutante `>=` → `==` encontra essas cobranças. `bin/tests/test_disjuntor.sh:735`, `:2396` |
| B4 — Selo consumindo disparo real | Curado com os arquivos estáveis. O hook recebe raiz temporária e o alarme consulta a trilha original. Resta a deficiência de certificação B9. `bin/tests/test_hook_stop_vivo.sh:47`, `:59`, `:78` |
| B5 — Regra vigente contraditória | **Continua bloqueando.** A lei operacional ainda declara escada exclusivamente pela palavra. `.claude/skills/paradas-e-avais/SKILL.md:14` |

**B5 não pode ficar para depois.** O texto integra a lei vigente da casa e contradiz diretamente o novo comportamento autorizado. `CLAUDE.md:312`, `app/docs/PROMPTS.md:3895`. Destino pelo PRINCÍPIO 7b, `CLAUDE.md:163`.

**F1 e F3 podem ficar para a fila.** O AST incompleto é deficiência estrutural anterior, e o produtor normal exclui booleanos antes de gravar a cota. `bin/tests/test_disjuntor.sh:889`, `bin/statusline_cota.py:28`, `CLAUDE.md:166`, `:168`.

## 2. Bloqueios restantes

### B6 — Desarme atrasado apaga disparo posterior

A condição `se` está corretamente dentro da trava. A observação da cota, entretanto, ocorre antes de adquiri-la. O desarme apaga qualquer `b4_para` encontrado. `bin/disjuntor.py:399`, `:2932`, `:2937`, `:2963`.

Intercalação possível pelas portas reais:

1. Agent lê 97% e demora a adquirir a trava. `bin/disjuntor.py:2937`
2. A status line grava 98%. `bin/statusline_cota.py:54`
3. Stop adquire a trava e grava novo disparo. `bin/disjuntor.py:2976`
4. Agent retoma e apaga esse disparo posterior à sua leitura. `bin/disjuntor.py:2932`
5. O próximo Stop volta a emitir o primeiro `siga`, podendo exigir outro handoff. `bin/disjuntor.py:2974`, `:2978`, `:2981`

A trava preserva escritas de outros campos, mas permite essa inversão temporal da transição B4. A ocorrência real dessa intercalação [nao verificado].

**Destino: bloqueia.** Regressão concorrente introduzida pelo desarme no Agent. `CLAUDE.md:163`, `:173`.

### B7 — Desarme que falha conserva a autorização antiga

Se `_com_estado` falhar ao gravar, registra FALHA e devolve o resultado da transição em memória. `_b4_desarma` descarta esse resultado e o Agent passa. `bin/disjuntor.py:407`, `:414`, `:419`, `:2932`, `:2941`.

Estado errado alcançável:

- Disparo anterior atendido com handoff e `PAREI`.
- Cota cai para 97%. A remoção de `b4_para` falha na gravação.
- Agent passa. A cota retorna a 98%.
- Stop encontra o disparo conservado e aceita o handoff anterior. `bin/disjuntor.py:2940`, `:2978`

Há também perda do AVISO de ilegibilidade no Agent se a trava estiver ocupada ou o estado estiver ilegível. A exceção ocorre antes do aviso e alcança o caminho de falha aberta do PreToolUse. `bin/disjuntor.py:389`, `:396`, `:2940`, `:4507`.

**Destino: bloqueia.** A cura introduziu dependência de uma transição persistida sem conferir seu sucesso. `CLAUDE.md:163`.

### B8 — Selo aceita desarme incorreto diante de cota ilegível

Mutante sobrevivente por inspeção em `bin/disjuntor.py:2940`:

```python
if medida is not None:
    _b4_desarma(raiz)
```

O caso de rearme cobra somente a queda para 97%. Os casos de cota ilegível começam depois de o disparo já ter sido removido. `bin/tests/test_disjuntor.sh:707`, `:715`, `:746`, `:755`.

Esse mutante conserva `b4_para` quando o Agent observa cota ilegível, permite outro Agent e posteriormente aceita o handoff antigo. O AST também admite essa alteração. `bin/tests/test_disjuntor.sh:890`, `:897`.

A preservação de estado alheio também é cobrada apenas quando `b4_para` está ausente. Uma remoção que apagasse todo o estado quando ele estivesse presente escaparia dessa testemunha. `bin/tests/test_disjuntor.sh:768`, `:775`.

**Destino: bloqueia.** Falta mordida na transição central da cura. `CLAUDE.md:164`, `:173`. Sobrevivência por execução [nao verificado].

### B9 — A cópia temporária do selo pode passar sem provar a execução

O selo descarta o stderr e aceita stdout vazio independentemente do RC do hook. `bin/tests/test_hook_stop_vivo.sh:59`, `:60`, `:70`.

Mutante sobrevivente por inspeção em `bin/tests/test_hook_stop_vivo.sh:49`:

```bash
HOOK="$_tmp/bin/inexistente.py"
```

Na fase de base ausente, o Python falharia, o selo declararia silêncio e a testemunha encontraria a base viva ainda ausente. O caso passaria pela verificação de isolamento. `bin/tests/test_disjuntor.sh:841`, `:843`.

Além disso, essa segunda fase confere exclusivamente a ausência da base. Uma regressão que redirecionasse o hook à raiz viva somente nessa modalidade escaparia da comparação dos logs, feita na primeira fase. `bin/tests/test_disjuntor.sh:835`, `:843`.

**Destino: bloqueia.** A nova modalidade de execução precisa provar que o hook realmente decidiu e preservou a raiz viva. `CLAUDE.md:164`, `:173`.

## 3. Saldo da queda invisível

**Fila.** A queda e o retorno entre duas observações podem conservar o disparo. A autoridade concedida é a cota lida pelas portas existentes, enquanto a status line permanece escritora da medida. Nesse intervalo, nenhuma porta B4 observou o desarme. `bin/disjuntor.py:2913`, `:2937`, `:2963`, `bin/statusline_cota.py:54`.

B6 e B7 são distintos desse saldo porque envolvem queda efetivamente observada e transição perdida ou malsucedida. `bin/disjuntor.py:2932`, `:2940`, `:414`. A deficiência fora do marco observado segue o destino do saldo. `CLAUDE.md:168`.

## 4. Estado, concorrência e censo

| Objeto | Resultado da conferência |
|---|---|
| `_com_estado` | Condição conferida após leitura e validação do estado, sob `flock`. Retorno antecipado fecha o descritor pelo `finally`. Preserva inode e bytes quando não há disparo. `bin/disjuntor.py:384`, `:399`, `:421` |
| `escada` | Um único predicado, palavra prioritária e limiar inclusivo. `bin/disjuntor.py:2917`, `:2925` |
| `b4_decide` | Porta Agent existente em `_pretool`. `bin/disjuntor.py:4421` |
| `b4_stop` | Porta Stop existente, com raiz explícita. `bin/hook_stop_fila1.py:1700` |
| `ler_cota` | Continua delegando à mesma leitura e validação de `ler_cota_e_reset`. `bin/disjuntor.py:2820`, `:2838` |
| `cota.json` | Escritor único conserva gravação atômica. Arquivo segue excluído como prova de ESPERANDO. `bin/statusline_cota.py:54`, `bin/hook_stop_fila1.py:800` |
| ESTADO | Continua consumindo a medida numérica pelo leitor existente. `bin/disjuntor.py:4625`, `bin/gerar_estado.py:279` |

O censo não revelou segundo juiz ou segundo escritor de cota. O desarme utiliza o escritor existente do estado. `bin/disjuntor.py:2922`, `:2932`, `:407`.

## 5. Saída da sessão

No caminho serial, o par `PAREI: ! COTA` e handoff posterior ao disparo libera. O primeiro `siga` transforma-se em lembrete se o par faltar. A guarda DIFF/apply permanece. `bin/disjuntor.py:2972`, `:2978`, `:2981`, `bin/hook_stop_fila1.py:1876`.

A concorrência de B6 pode repetir o primeiro `siga` e invalidar handoffs sucessivos. O estado é compartilhado pela raiz e contém apenas `desde`. `bin/disjuntor.py:141`, `:2976`, `.claude/settings.json:9`, `:68`.

Uma cota de 99% antiga permanece válida até seu reset ou substituição, inclusive após troca de login. Isso decorre do contrato existente de validade da medida. `bin/statusline_cota.py:8`, `:11`, `bin/disjuntor.py:2827`. Frequência e duração desse estado em sessões reais [nao verificado].

## 6. Selo e isolamento

As novas testemunhas cobram rearme serial pelas duas portas, preservação do estado sem disparo, leitura única, aviso do Stop, precisão de 97,9% e isolamento inicial. Os respectivos mutantes estão declarados. `bin/tests/test_disjuntor.sh:740`, `:760`, `:781`, `:809`, `:817`, `:823`, `:2396`.

Os casos B4 usam cota de prova e raiz temporária. R15 também recebeu raiz explícita, vazia. `bin/tests/test_disjuntor.sh:57`, `:124`, `:619`, `bin/tests/test_orcamento_contexto.sh:798`.

O selo irmão, em sua configuração normal, consulta settings, HEAD e trilha da raiz viva. O hook de prova recebe outra raiz. A criação da base fica isolada quando sua ausência é constatada antes da chamada. Resta uma janela entre a verificação de existência e a leitura do checador caso a base desapareça nesse intervalo. `bin/tests/test_hook_stop_vivo.sh:21`, `:47`, `:59`, `:78`, `bin/relato_afirma_com_prova.py:94`, `:101`. Produtor dessa remoção concorrente [nao verificado].

## 7. Fila

| Achado | Estado errado ou saldo | Destino |
|---|---|---|
| F1 | Leitor indireto em auxiliar fora do conjunto `DECISAO` escapa do AST. `bin/tests/test_disjuntor.sh:890` | Fila |
| F2 | AVISO de 97,9% corrigido, mas ESTADO e status line ainda mostram 98% arredondados. `bin/disjuntor.py:2949`, `:4862`, `bin/statusline_cota.py:62` | Fila |
| F3 | Booleano gravado externamente pode ser aceito como 1%. O produtor normal o rejeita. `bin/disjuntor.py:2827`, `bin/statusline_cota.py:28` | Fila |
| F4 | Queda e retorno sem observação intermediária pelas portas. `bin/disjuntor.py:2937`, `:2963` | Fila |
| F5 | Selo principal, quando chamado diretamente sem proteção contra bytecode, pode gerar cache Python na árvore julgada. `bin/tests/test_disjuntor.sh:124`, `:127`, `:2305` | Fila, deficiência preexistente |

Classificação dos cinco saldos pelo `CLAUDE.md:166`, `:168`.

## 8. Portão do pouso [nao verificado]

O BACKLOG mantém a dependência da PETREA-CODEX-1212-0945. A autorização técnica existe no wrapper da cópia. O pouso do pré-requisito na main [nao verificado]. `app/docs/BACKLOG.md:3367`, `bin/codex_pergunta.sh:355`.

Continuam obrigatórios selo integral verde, opus final e APROVA-DIFF da candidata. `CLAUDE.md:172`, `:301`. Resultados de execução declarados em x_4 [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos cinco bloqueios.** `CLAUDE.md:163`, `:164`.

Inspeção exclusivamente estática, sem executar selos ou modificar arquivos.

## 18/12 21:45 · sessao 7bf6d47000be · - · - · origem=Ronald (tmux)

**Exemplos condicionados a uma jornada ordinária 12x36, com cadastro de 60 minutos, sem feriado, cauda ou ajuste individual.** São resultados deduzidos do código, sem execução.

| Cadastro e batidas | T | I | N relógio | HE |
|---|---:|---:|---:|---:|
| L084, 07–19, E14 S02 | 720 | 60 | 240 | 0 |
| L084, 13–01, E17 S05 | 720 | 60 | 420 | 0 |
| Dia curto, fixa 12–13, E07 S11 | 240 | 0 | 0 | 0 |
| Dia curto, duração 60, E07 S11 | 240 | 0 | 0 | 0 |
| Uma ponta sem validação, E07 S12 S19 | 720 | 60 | 0 | 0 |

Fontes: `app/ponto/motor_calculo_v2.py:90-123,1738-1762,1875-1878,1927-1929,2018-2055,3068-3093,3151-3165`; `app/docs/CORTES.md:449,708`; `app/docs/LEIS.md:80-82`.

Para HE de outras famílias, aplicar os respectivos limites, feriados e CCT. O comercial usa 480 minutos no cálculo do par e recalcula por marcos no mês quando o turno não cruza a meia-noite (`motor_calculo_v2.py:3578-3590,3679-3718`).

SDF explicitamente cadastrado, plantão ordinário diurno 07–19: B1 de 60 minutos resulta em T660/I0/N0, gozo reconhecido de 20 em T700/I0/N0. A HE segue as parcelas e condições da cláusula 25. O cadastro SDF com leitor ainda está pendente (`app/docs/LEIS.md:81,625`).

O oráculo de produção precisa consumir a resposta financeira em `app/ponto/calculador/alimentacao.py:518-525,600-608` e `app/ponto/calculador/regras.py:823-830,849-871,925-953`. O caminho `periodo.py:748-780` também recompõe T/I/N, mas as chamadas localizadas de `reler` são testes. O efeito no oráculo de produção permanece [nao verificado].

Nenhum arquivo alterado.

## 18/12 21:45 · sessao 40dfed7f4e39 · - · - · origem=Ronald (tmux)

- **B1 `True`:** indeniza o devido integral se não houve gozo. T bruto é coerente com o núcleo existente e com o registro que reprova 720/60 → 660/0, mas a L-032 não explicita a relação entre trabalhado e base HE nesse caso. `app/docs/LEIS.md:79-82`; `app/docs/RELATO.md:1802`.
- **SDF cadastrado:** I=0, com ou sem batida. A regra não exige valor específico da flag nem determina T próprio. `app/docs/LEIS.md:81`.
- **Uma ponta:** sem resposta ou recusada, conserva indenização do suprimido. Validada, torna-se registro do intervalo e retira a indenização. O desconto de T depende do gozo apurável registrado. `app/docs/CORTES.md:449`; `app/docs/LEIS.md:80,82`; `app/docs/PROMPTS.md:3718`.
- O resumo antigo do B1 diverge da regra posterior expressamente registrada, que manda observar a flag no intervalo totalmente não batido. `app/docs/BACKLOG.md:2903`; `app/docs/RELATO.md:260`; `app/docs/PROMPTS.md:3715`.

_4571 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
