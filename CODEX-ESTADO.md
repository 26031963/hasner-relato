# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 18:05** · publicado em **31/12/2026 18:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 18:05 · sessao 51efd1fcc72b · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: dois bloqueios | proximo: pedir | onde: app/templates/core/_drawer_generico.html:34

**1. Mesma classe**

- A — **Sim.** Antes, “Resposta atrasada sobre GPS”. Agora, “Continua sem aposentar o GET anterior”. `x_2:5`, `x_1:5`.
- B — **Sim.** Antes, “Teclado incompleto”. Agora, “foco permanece no painel recolhido”. Mesma classe de foco, agora no fechamento. `x_2:7`, `x_1:7`.

**2. Produção**

- A — O código de produção já permite sobrescrever o mapa. A peça acrescenta a troca do título, a moldura da ausência **e o roubo do foco**. Ocorrência real em produção [nao verificado]. `x_5`, `app/templates/core/_drawer_generico.html:34-41`.
- B — Em produção, o link destruído deixa o foco no documento, normalmente no `body`. A peça passa a deixar o foco dentro da gaveta recolhida. Comportamento observado em navegador de produção [nao verificado]. `app/templates/core/_drawer_generico.html:25,39-41,95-107`.

**3. Classificação**

- A — Regressão e descumprimento do item (2) do aval. O defeito antigo de concorrência foi agravado. `x_3:7`, `CLAUDE.md:166-174`.
- B — Regressão introduzida pela gestão nova do foco. O fechamento por teclado fica incompleto. `x_3:6,20`, `CLAUDE.md:166-171`.
- O aval permite proteger o GPS da abertura atrasada da ausência, pois cita expressamente esse caso. A aposentadoria indiscriminada de outras gavetas ampliaria o escopo. `x_3:7,19`, `app/docs/LEIS.md:62`.

**4. Cura**

A — Aposentar especificamente a abertura da ausência. Duas linhas adicionais de produto, nos respectivos lugares.

- Após `_drawer_generico.html:14` — `window.aberturaDrawerDeAusencia = /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');`
- Após `geo-colab-map.js:34` — `if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;`

Prova proposta de A (+19 linhas de teste) com o GET real, entrega atrasada, abertura direta do GPS e conferência da moldura após a resposta. `app/ponto/tests/test_smoke_gaveta_ausencia.py:49-58`. Execução [nao verificado].

B — Guardar a origem externa da primeira abertura, conservando-a quando a ficha chama a ausência. Duas substituições de linhas já acrescentadas.

- `_drawer_generico.html:15` — `if (!document.activeElement.closest('#drawer-geral')) document.getElementById('drawer-geral').origemFoco = document.activeElement;`
- `_drawer_generico.html:40` — `painelAusencia.origemFoco = document.getElementById('drawer-geral').origemFoco;`

Produto +0. Teste +5 para focar a origem, abrir a ficha, focar Decidir ausência, fechar com Esc e conferir o retorno à origem. `app/ponto/tests/test_smoke_gaveta_ausencia.py:41-45`.

**5. Decisão**

- **A — (iii) Pedir +2 linhas de produto e +19 de teste.** `x_3:17`. [nao verificado]
- **B — (iii) Pedir +0 de produto e +5 de teste.** `x_3:17`. [nao verificado]
- Um único pedido ao dono, para **57 linhas de produto, 144 de teste e uma volta comum**. O aval atual está esgotado e manda devolver o excesso ao dono. `x_3:17`, `x_4:18-26`. [nao verificado]

DECIDIDO PELA LEI seção 7b, PRINCÍPIO e ENTRADA-DE-OBRA (5), combinado com o teto literal do aval. `CLAUDE.md:166-174,277-281`, `x_3:17`.

PERGUNTAS DE LEI: 0

## 31/12 18:04 · sessao 5f2eff690b43 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir mutantes | onde: app/ponto/tests/test_intervalo_admin.py:67

**INTERVALO-PELO-ADMIN construído na cópia.** Entrega sem commit, pendente de certificação. [nao verificado]

### Teto

| | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 370 | 370 |
| Testes | 290 | 290 | [nao verificado]

Contagem por `git diff --numstat HEAD`, somados os arquivos novos. Há também 13 linhas removidas do produto. Verificação estática de sintaxe Python, comprimento das linhas adicionadas e `git diff --check` concluída.

### Decisões I-1 a I-18

| Decisão | Implementação |
|---|---|
| I-1 | Escrita conjunta e repetição idempotente. `app/ponto/registro_batida.py:342`, `app/ponto/services/intervalo_admin.py:175` |
| I-2 | Proveniência e confirmação vigente pela auditoria. `app/ponto/services/intervalo_admin.py:35` |
| I-3 | Auditoria estrita dentro da transação. `app/ponto/registro_batida.py:354` |
| I-4 | Permissão, motivo e ordem das travas. `app/ponto/services/intervalo_admin.py:147`, `:165` |
| I-5 | Guardas de pausa paga, duração, competência e pagamento. `app/ponto/services/intervalo_admin.py:55`, `:62`, `:80`, `:170` |
| I-6 | Recusa de múltiplas duplas com encaminhamento ao DP. `app/ponto/services/intervalo_admin.py:137`, `:184` |
| I-7 | Ensaio pelo histórico do juiz e comparação dos dias vizinhos. `app/ponto/services/intervalo_admin.py:70`, `:75`, `:111` |
| I-8 | Sinais após gravação conjunta e exigência de lavra completa. `app/ponto/registro_batida.py:353`, `app/ponto/services/intervalo_admin.py:157`, `app/ponto/services/fechamento.py:2368` |
| I-9 | Desfazer pela mesma porta e pelas mesmas guardas. `app/ponto/services/intervalo_admin.py:165` |
| I-10 | Invalidação centralizada nas alterações e exclusões. `app/ponto/registro_batida.py:374`, `:437`, `:513` |
| I-11 | Conferência independente do outbox, com transação por par e recuperação de falhas. `app/ponto/services/intervalo_admin.py:197`, `:229`, `app/chamados/management/commands/consumir_eventos_celula.py:33` |
| I-12 | Pauta DP idempotente em competência paga. `app/ponto/services/intervalo_admin.py:211` |
| I-13 | Chamado de esclarecimento do dia pela porta existente. `app/ponto/services/intervalo_admin.py:221` |
| I-14 | Oferta em lote, confirmação e desfazer no partial compartilhado. `app/colaboradores/services/calendario.py:870`, `:1099`, `app/templates/colaboradores/partials/_calendario_grade.html:142` |
| I-15 | Aviso à Resolver pelo POST. `app/ponto/views.py:3538` |
| I-16 | Motor e juiz do turno preservados. `git diff --numstat HEAD` |
| I-17 | Transações incondicionais e importação local do modelo de chamados conforme A16. `app/ponto/services/intervalo_admin.py:196`, `app/core/tests/test_contract_direcao_a16.py:123` |
| I-18 | Casos escritos nos três arquivos de testes. Execução e mordida dos mutantes [nao verificado]. | [nao verificado]

### Módulo escolhido para I-13

`disputa_supervisao_manual`, cujo catálogo prevê **Esclarecimento de um dia**, de supervisão. Sem pergunta viva, o verbo é `decidir`. Sua premissa de fechamento automático exige a subcategoria `orfao_14h`, distinta da usada nesta obra.

`app/chamados/catalogo/modulos.py:146`, `app/chamados/catalogo/natureza.py:44`, `app/chamados/catalogo/premissa.py:51`.

O módulo `par_relampago` acusa vãos de até dez minutos. O cluster pode ser encerrado pelo próprio cartório quando perde sua assinatura. `app/ponto/management/commands/detectar_par_relampago.py:11`, `app/ponto/services/cluster_espurio.py:55`.

### Doze mutantes para o Code plantar

Os testes indicados são os destinados a morrer com cada mutante. Resultado efetivo [nao verificado]. [nao verificado]

| Defeito | Trecho literal → troca | Teste | [nao verificado]
|---|---|---|
| 1. Gravar uma ponta | `pk__in=dados['pks']` → `pk=dados['pks'][0]` | `test_origem_par_repetir_desfazer`, `test_noturno_dia_da_entrada_e_vizinho` |
| 2. Eliminar idempotência | `if bool(log) != desfazer:` → `if False:` | `test_origem_par_repetir_desfazer` |
| 3. Desconsiderar as guardas de duração | Corpo de `validar_duracao` → `return ''` | `test_limites_da_pausa_devida` |
| 4. Aceitar competência 11 | `< (2026, 12)` → `< (2026, 11)` | `test_competencia_11_e_permissao` |
| 5. Ignorar pagamento | `if paga:` e `if competencia_ja_paga(*chave):` → `if False:` | `test_entregas_recusam_as_duas_acoes`, `test_entrega_entre_batida_e_passada` |
| 6. Omitir invalidação | `if _derrubar_intervalo(gravada, acao, ator or getattr(request, 'user', None)):` → `if False:` | `test_alteracao_de_qualquer_ponta_e_foto` |
| 7. Recusar jornada aberta | Guarda de abertura do ensaio → `or turnos[-1].aberto` | `test_termina_em_entrada_e_conserva_pendencia` |
| 8. Aceitar dupla ambígua | `if len(pares) != 1 or ...` → `if not pares or ...` | `test_duas_duplas_e_marca_de_trabalhou` |
| 9. Suprimir trilha | Apagar chamada `evento(acao, MODELO, colab.pk, ...)` | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry` |
| 10. Aceitar lavra incompleta | `if (colab.empresa_id, colab.pk, *competencia_do_fato(colab, dia)) not in completas:` → `if False:` | `test_trilha_e_lavra_falham_atomicamente`, `test_falha_da_passada_tem_retry` |
| 11. Retirar conferência periódica | `conferir()` no consumidor → `pass` | `test_passada_celular_e_manual_entram_na_resolver` |
| 12. Descartar alimentação em lote | Em `vigentes`, `if trilhas is None:` → `if True:` e acrescentar `list(qs)` antes da consulta final | `test_passada_sem_conflito_ate_duas_consultas`, `test_oferta_e_desfazer_mesma_saida_e_custo_do_mes` |

Sítios dos mutantes: `app/ponto/registro_batida.py:353`, `:354`, `:438`, `app/ponto/services/intervalo_admin.py:35`, `:55`, `:62`, `:111`, `:160`, `:175`, `:184`, `:211`, `app/chamados/management/commands/consumir_eventos_celula.py:34`.

### Pendências para certificação

- Resultado integrado do caso col990, variante noturna, dinheiro, vizinhos, pendências, REDs e mutantes [nao verificado].
- Custos SQL efetivos do calendário, consumidor e batida de chão [nao verificado].
- Acrescentei a trava de entrega também nos caminhos existentes de inversão, recusa de geofence e regularização externa. Há custo adicional de trava por lote de regularização externa, inclusive quando o lote só insere batidas. A conformidade desse custo com I-11 precisa ser conferida. `app/ponto/services/flip_batida.py:24`, `app/chamados/services/acoes_chamado.py:389`, `app/chamados/services/fio.py:1026`, `app/chamados/services/regularizacao_ext.py:106`.

O teto de adições está integralmente ocupado.

**PERGUNTAS DE LEI: 0**

## 31/12 17:59 · sessao fae02d9c10cc · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED | onde: app/chamados/tests/test_contract_filtros_painel.py:29

```python
        disparos = [t for t in re.findall(r'<[a-z][^<]*>', self._html()) if 'hx-include=' in t or (re.search(r'hx-(get|post)=', t) and re.search(rf'hx-target="#lista-chamados"|hx-\w+="{reverse("chamados:painel_gestao")}[?"]', t))]
```

- Diff: uma linha substituída, conforme o teto (`:29`).
- Contagem exigida: quatro disparadores (`:41`).
- Prova isolada: botão plantado detectado, com sete filtros faltantes (`:29-35`).
- Mutante: remover `'hx-include=' in t or` faz o quinto botão escapar (`:29`).

Teste com página renderizada [nao verificado]. [nao verificado]

## 31/12 17:59 · sessao def2acd5e27c · UNIFORMES · leitura · origem=Code

RESUMO: duas lacunas de teste guardado, com provas executadas verdes | proximo: seguir | onde: CLAUDE.md:166-174 [nao verificado]

**1. MESMA CLASSE? SIM.**

- Anterior: “Prova dos 60 pedidos perdida” e “Prova de compatibilidade retirada”. (x_2_leitura_anterior.md:5-6)
- Nova: “A prova dos 60 pedidos continua ausente” e “A prova do endereço legado continua ausente”. (x_1_leitura_nova.md:5-6)

**2. Os itens (2) e (6) estão cumpridos e provados? SIM.**

- Item (2): abertos sem paginação no servidor e fora do paginador do navegador. A suíte conserva a conferência de 502 pedidos, ordem, agrupamento e consultas constantes. (views_uniformes.py:101-108; lista.html:17; hasner-table.js:360-365; test_uniformes.py:254-286) [nao verificado]
- Item (6): o endereço legado é adaptado, e o contexto segue pelas pílulas e gavetas. A suíte conserva a conferência do Referer, formulário, filtros e Separar. (respostas.py:32-48; views_uniformes.py:33-36,77-90; lista.html:5-11,23-26; test_uniformes.py:353-369; test_smoke_uniformes_pessoa.py:36-46) [nao verificado]
- Os 21 testes antigos passaram sobre o produto de hoje. O placar atual registra 251 testes verdes e três mutantes detectados. (x_4_prova_executada.txt:1-11; x_5_placar_de_hoje.txt:1-4) [nao verificado]
- Ficam sem teste guardado a visibilidade dos 60 pedidos, a travessia da posição 50, a soma dos rowspan, a autoria nesse cenário e a propagação específica de `next=/` pelas pílulas e gaveta. (x_1_leitura_nova.md:5-6) [nao verificado]

**3. Risco hoje?** Nenhum erro demonstrado por essas ausências. Uma alteração futura poderia voltar a cortar blocos ou perder a origem legada sem ser detectada. (hasner-table.js:287-304; respostas.py:38-48; x_4_prova_executada.txt:1-11). Ocorrência em produção [nao verificado].

**4. DECISÃO (i).** Sobe como está, com os dois testes na fila `UNIFORMES-P2-FILA`. (app/docs/BACKLOG.md:3593; CLAUDE.md:166-174)

O impacto informado é de quatro colaboradores, zero minutos e nenhuma competência, com abertura expressamente autorizada pelo dono. (x_3_aval.txt:3)

Teto respeitado segundo os anexos, 54/70 e 120/120. (x_1_leitura_nova.md:14). Fotos, preservação dos nove pedidos reais e demais portões do comboio [nao verificado].

**DECIDIDO PELA LEI 7b, PRINCIPIO**, CLAUDE.md:162-178. Os dois achados seguem para a fila, satisfeitos os demais portões de pouso. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 17:58 · sessao ebe42b309c16 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir concorrência e retorno do foco | onde: app/templates/core/_drawer_generico.html:34

**Os quatro pontos da primeira leitura**

1. **BLOQUEIA — GPS atrasado.** Continua sem aposentar o GET anterior. A resposta da ausência pode sobrescrever o mapa, o título e a moldura. `app/static/js/geo-colab-map.js:33-44`, `app/templates/core/_drawer_generico.html:34-41`.
2. **FECHOU — nome comprido.** Reticências desativadas, quebra de linha permitida e mutante do corte do nome derrubado. `app/static/css/hasner-ponto.css:418-420`, `x_6_placar.txt:14`.
3. **BLOQUEIA — teclado pela Folha.** O foco entra corretamente na ausência. Entretanto, o link Decidir ausência é destruído ao substituir o conteúdo da ficha. Ao fechar com Esc, o foco permanece no painel recolhido porque a origem foi desconectada. `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/templates/core/_drawer_generico.html:15,35-41,95-107`.
4. **FECHOU — volta de contexto.** Reverter dispara POST nativo e exige reabertura automática, âncora, guia e posição restauradas. `app/ponto/tests/test_smoke_gaveta_ausencia.py:68-74`.

**Outras gavetas**

- Ficha, conversa, Folha e Vincular conservam a abertura comum. O contador aposenta respostas anteriores e o CSS exige a presença da ausência. `app/templates/core/_drawer_generico.html:14-35`, `app/static/css/hasner-ponto.css:408-425`, `app/templates/colaboradores/vincular.html:124-127`.
- A ficha tem conferência efetiva de título, padding, cantos e rolagem. `app/ponto/tests/test_smoke_gaveta_ausencia.py:56-57`.
- GPS continua sendo a exceção à proteção contra respostas atrasadas. `app/static/js/geo-colab-map.js:33-44`.

**Provas**

- Os cinco POSTs são reais. Duas aprovações, Salvar período, Rejeitar e Reverter. A sonda exige quantidade de POSTs, estados finais e horários gravados. `app/ponto/tests/test_smoke_gaveta_ausencia.py:47-74,109-112`.
- A posição 80 em Esta ausência exige restauração efetiva. Na Auditoria, posição zero por si só pode passar sempre, mas a visibilidade da guia precisa ser restaurada. `app/ponto/tests/test_smoke_gaveta_ausencia.py:47,70-74`.
- Foco de entrada e fechamento pela lista têm asserções efetivas. Foco após POST e fechamento pela Folha escapam da sonda. `app/ponto/tests/test_smoke_gaveta_ausencia.py:41-58,73-74`.
- O placar registra 16 mutantes derrubados e duas rodadas verdes dos quatro casos após a alteração final. `x_6_placar.txt:5-20,27-28`.

**Casca do aplicativo**

- A lista Ausências sempre estende `base.html`, inclusive com `?app=1`. O teste força artificialmente a outra casca. `app/templates/ponto/ausencias.html:1`, `app/ponto/views.py:2380`, `app/ponto/tests/test_smoke_gaveta_ausencia.py:97-105`.
- A injeção de `hasner-filter.js` corrige uma dependência dessa montagem artificial. A lista real já recebe o programa. `app/templates/base.html:85`, `app/templates/ponto/ausencias.html:69`.
- Existe caminho real para a **gaveta** no aplicativo pela Gestão da Folha, passando pela ficha. `app/templates/folha/gestao.html:1`, `app/templates/folha/_gestao_lista.html:36`, `app/templates/colaboradores/partials/painel_colaborador.html:26`.

**Teto e proibido**

- **Produto 55/55.** CSS 20 + drawer 15 + lista 3 + painel 43 − 26 realocações literais = 55. `app/static/css/hasner-ponto.css:407-426`, `app/templates/core/_drawer_generico.html:15,36-42,102-108`, `app/templates/ponto/ausencias.html:119,205-206`, `app/templates/ponto/partials/painel_ausencia.html:23-59,94-96,320-326`.
- **Teste 120/120.** 117 linhas novas + 3 inserções no teste existente. `app/ponto/tests/test_smoke_gaveta_ausencia.py:117`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:223-229`.
- Gravações, migrations, menu superior, textos visíveis e `app/ponto` fora de teste respeitam o diff fornecido. A exclusividade da gaveta falha no bloqueio GPS. Conferência contra o commit-base sem `.git` [nao verificado]. [nao verificado]

**Fila nova**

1. Exercitar Tab real e conferir foco após POST. `app/ponto/tests/test_smoke_gaveta_ausencia.py:54,74`.
2. Exercitar a gaveta pelo caminho natural da Gestão da Folha na casca do aplicativo. `app/templates/folha/_gestao_lista.html:36`.
3. Aferir a busca de arquivados, cujo callback preexistente escreve no corpo global sem conferir abertura. `app/templates/chamados/partials/_meus_arquivados.html:59-62`.

## 31/12 17:58 · sessao e8cf59de8ef0 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: abrir terceira volta | onde: CLAUDE.md:214 [nao verificado]

- A terceira volta, limitada a uma linha de teste, está autorizada. O teto de linhas permanece (anexo x_1_aval.txt:4-8, CLAUDE.md:277-281). [nao verificado]
- A prova isolada, a leitura e a opção (b) às 18:35 conferem com o aval (anexo x_1_aval.txt:5-6).
- O prazo das 19:10, a ordem do c68 e a janela sem trabalho pesado na VM estão respeitados (anexo x_1_aval.txt:9-10).
- O rito de mão dupla e o deploy em ato único conferem (.claude/skills/cura-e-selos/SKILL.md:55-57, app/docs/LEIS.md:135).

**Observações**

1. Na opção (b), registrar expressamente no RELATO que as cinco afirmações ficam inteiras na peça 3, sem gastar seu teto (anexo x_1_aval.txt:6-8,11).
2. Os dois `certo=NAO` continuam sem crédito até a explicação no RELATO (anexo x_1_aval.txt:7).
3. Exigir bateria verde, árvore certificada e conferência do laudo pela sessão (.claude/skills/suite-e-pistas/SKILL.md:22-27, .claude/skills/raias-e-pouso/SKILL.md:41-48).
4. A tabela antes/depois e as fotos do PRONTO original estão [nao verificado] (app/docs/CORTES.md:4608).
5. O commit `1a7b432bd0` e o registro dos dois avais mais recentes estão [nao verificado]. A cópia disponível já apresenta a busca geral de `hx-include` na linha 37 (app/chamados/tests/test_contract_filtros_painel.py:37).

Segue a fila, nas condições do aval (anexo x_1_aval.txt:17).

## 31/12 17:56 · sessao 50f69113b375 · UNIFORMES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: devolver a Ronald para restaurar as provas | onde: app/colaboradores/tests/test_smoke_uniformes.py:158

**Bloqueios**

1. A prova dos 60 pedidos continua ausente. O navegador recebe dois pedidos. Permanecem sem conferência as 60 linhas visíveis, o bloco atravessando a posição 50, a soma dos `rowspan` e a autoria. `app/colaboradores/tests/test_smoke_uniformes.py:158-177`.
2. A prova do endereço legado continua ausente. O teste confere a origem pelo Referer e o smoke confere formulário, filtros e Separar. Falta conferir `next=/` e a propagação pelas pílulas e pela gaveta. `app/colaboradores/tests/test_uniformes.py:350-369` e `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:36-44`.

**Contagem e produto**

- A visita adicional aquece o cache de pautas, cuja chave depende do usuário e cuja carga independe dos pedidos. Não esconde crescimento por pedido no caminho de leitura de Uniformes. `app/pautas/context_processors.py:23-33` e `app/colaboradores/services/uniformes.py:231-253`.
- Continua exigida igualdade exata de consultas para 500 pedidos no serviço e 502 na tela. `app/colaboradores/tests/test_uniformes.py:257-276`.
- A correção para `assertTemplateNotUsed` está presente. `app/colaboradores/tests/test_uniformes.py:353`.
- O produto de Uniformes coincide com a peça anterior nos pontos conferidos. As duas correções são de teste. `app/colaboradores/tests/test_uniformes.py:257-258,353`.
- Teto por adições de Uniformes **54/70 produto e 120/120 teste** (13+57+26+24). Contagem dos anexos. Comparação independente contra a base [nao verificado]. [nao verificado]
- O placar corrigido ainda apresenta somente o resultado do mutante u2. Suíte corrigida completa [nao verificado]. [nao verificado]

**Proibido** — conferência da peça fornecida.

- Migration: nenhuma prevista. Motivo já existente. `app/colaboradores/models.py:1183`.
- Passo, prazo, direito e aviso: mecanismos preservados. `app/colaboradores/services/uniformes.py:38-65,134-218`.
- Separação coletiva: ausente. `app/templates/colaboradores/uniformes/lista.html:30-32`.
- Template base, app nativo, service worker, `ponto/`, `folha/` e `escala/`: nenhuma alteração de Uniformes nos anexos. Comparação contra a base [nao verificado].
- Fotos antes/depois, preservação dos nove pedidos reais e aviso de publicação [nao verificado].

## 31/12 17:53 · sessao 93f692c0402f · SMOKE-CONTAS-SETORES-INTERMITENTE · construtor · origem=Code

RESUMO: achado | proximo: Code verificar 12 rodadas e mutante | onde: app/core/tests/test_smoke_contas_setores.py:282

- **R-1.** Os retornos de `redefinir` e `exigir` disparam GETs da lista (`app/templates/core/config/contas_setores.html:180`). O primeiro pode acender `listaAtualizada` prematuramente (`app/core/tests/test_smoke_contas_setores.py:284`).
- **R-2.** A espera verifica `htmx-request` antes de instalar o listener e antes do logout, exigindo também a atualização da lista (`app/core/tests/test_smoke_contas_setores.py:282`, `:292`).
- **R-3.** Prazo e conferências preservados (`app/core/tests/test_smoke_contas_setores.py:178`, `:293`, `:294`, `:324`).
- **R-4.** A mesma espera protege o reload (`app/core/tests/test_smoke_contas_setores.py:247`). As demais navegações ocorrem em páginas distintas da configuração de contas (`:194`, `:199`, `:211`).

**Teto:** 4 linhas inseridas, 1 removida, um arquivo. Zero alterações no produto.

**Mutante proposto:** suprimir `atualizarLista` quando `aposentada` for verdadeira (`app/templates/core/config/contas_setores.html:180`). O teste deverá falhar pelo prazo da gravação (`app/core/tests/test_smoke_contas_setores.py:182`).

Diff conferido. Resultado 12/12 e RED do mutante [nao verificado].

## 31/12 17:50 · sessao 7b66e0fdf9a8 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: certificação pelo Code | onde: app/ponto/tests/test_smoke_gaveta_ausencia.py:102

- **A-1:** sonda carrega o `hasner-filter.js` real nas duas cascas, na linha 102.
- **A-2:** veredito e console limpo preservados na linha 108.
- **Teto:** 120/120 linhas adicionadas, confirmado pelo `git diff --numstat`.
- **Produto:** zero alterações.
- **Mutante:** retirar o `<script>` da linha 102. RED esperado nos testes das linhas 116–117, conforme o anexo fornecido. [nao verificado]

Diff entregue na cópia, sem commit. Suíte e mutante [nao verificado]. [nao verificado]

## 31/12 17:50 · sessao d8dfe309a8d6 · VINCULAR-UI · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: concluir placar do código certo | onde: x_6_placar.txt:1 [nao verificado]

**1. Bloqueio anterior fechado.**
- Praça reúne 37 pessoas. Posto A DEFINIR conserva 35 (00–29 e 32–36). Empresa Alfa reduz para 30 (00–29). A pílula volta a distinguir 35 de 30. `app/colaboradores/tests/test_vincular_ui_filtros.py:37-43,259,288-290`
- O mutante `v8_empresa_nao_soma` falhou nas três larguras. Anexo `x_6_placar.txt:17`.

**2. Gesto da gaveta corrigido.**
- Ramo local confere desaparecimento da pessoa, gaveta fechada, duas cargas, endereço, página e filtros preservados. `app/colaboradores/tests/test_vincular_gaveta.py:74`
- Ramo original conserva todas as conferências, inclusive altura. Ambos alcançam `fim(null)` após sucesso. `app/colaboradores/tests/test_vincular_gaveta.py:75-79; app/core/tests/test_smoke_resolver_portas.py:80`
- Os mutantes v9 e v10 derrubaram o teste novo. O placar ainda registra `certo=NAO` para ambos. Controle positivo [nao verificado]. Anexo `x_6_placar.txt:10,18`. [nao verificado]

**3. Fila mantida.**
- Homônimos e nomes vazios: ampliar fixture. As opções preservam os PKs distintos. `app/colaboradores/views.py:121-155`
- Vírgula e `<script>`: ampliar teste. A comparação exata e o escape continuam presentes. `app/core/filtro.py:165-168,197-199; app/templates/core/_filtro_posto.html:5`
- Mudanças individuais de Praça e Posto no navegador: ampliar prova. Ambos incluem o formulário completo. `app/templates/core/_filtro_campo_praca.html:3; app/templates/core/_filtro_posto.html:3`

**4. Teto cumprido.** Produto **14/60**. Testes **100/100** (84 filtros, 9 gaveta, 5 modelo, 2 Central). Contagem das adições do anexo `x_1_peca.patch`, conforme `app/docs/CORTES.md:4660`. Diff integral por Git [nao verificado].

**5. Proibido do aval, pelo patch fornecido.**
- Gravação, recusa e perguntas do painel preservadas. `app/colaboradores/views.py:82-165`
- Escala, posto e folga preservados no produto. `app/colaboradores/views.py:114-124`
- Outras telas preservadas pelos indicadores exclusivos e pela prova dos dez hashes. `app/chamados/tests/test_central_filtro.py:40-59`
- Lista e barra protegidas durante a gaveta. `app/templates/colaboradores/vincular.html:202-226`
- Ponto/, folha/ e migrations sem alterações no patch fornecido. Integridade do diff completo [nao verificado].

**Pronto da peça 2:** oito combinações e sete endereços antigos contemplados. `app/colaboradores/tests/test_vincular_ui_filtros.py:118-177`. Suíte completa [nao verificado].

## 31/12 17:49 · sessao a04088d67a0a · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: pedir | onde: app/chamados/tests/test_contract_filtros_painel.py:29

**1. MESMA CLASSE? SIM.**
- x_2: “Um quinto disparador da lista, colocado fora dele com recorte incompleto, escaparia” (`x_2_leitura_anterior.md:6`, anexo).
- x_1: “Um quinto disparador com `hx-get` relativo, `hx-target` herdado e `hx-include` incompleto ainda escapa” (`x_1_leitura_nova.md:6`, anexo).
- A perda de alcance permanece (`app/chamados/tests/test_contract_filtros_painel.py:29`).

**2. Alcance.** Sim. O `or` recupera todo `hx-include=` e preserva a condição atual, pois `and` tem precedência (`app/chamados/tests/test_contract_filtros_painel.py:29`).
- São quatro campos: Busca, Empresa, Praça e Urgência (`app/templates/core/_filtro_busca.html:9`, `app/templates/core/_filtro_empresa.html:4`, `app/templates/core/_filtro_campo_praca.html:3`, `app/templates/core/_filtro_campos.html:35`).
- A Central inclui somente a peça dos campos. `_filtro_ativos.html:17` não entra por ela (`app/templates/chamados/painel_gestao.html:160`, `app/templates/core/_filtro_universal.html:22-24`). Renderização efetiva [nao verificado].

**3. Teto.** A troca mantém as 188 linhas de teste declaradas, dentro das 192 autorizadas (`app/docs/CORTES.md:4605`, `:4747`). A contagem independente está [nao verificado].
- O teto também limita voltas. As duas já foram usadas segundo o enunciado. Bloqueio confirmado exige cura e nova verificação (`.claude/skills/cura-e-selos/SKILL.md:44-50`).
- O aval diz expressamente “Estourou, volta a mim” (`app/docs/CORTES.md:4605`). A autorização do meio-dia contempla outras peças (`app/docs/CORTES.md:4730`, `:4735`).

**4. DECISÃO (iii): pedir ao dono autorização para o acerto de teste.** [nao verificado]
DECIDIDO PELA LEI L-004 e seção 7b, ENTRADA-DE-OBRA (5). O teto é literal e o contrato exige preservar as cinco afirmações (`app/docs/LEIS.md:62`, `CLAUDE.md:277-281`, `app/docs/CORTES.md:4601`).

**5. Defeito plantado.** Logo após `{% include 'core/_filtro_campos.html' %}`, antes do fechamento do toolbar (`app/templates/chamados/painel_gestao.html:160`), inserir:

```html
<button type="button" hx-get="?modo=lista" hx-include="#busca">Prova</button>
```

Herdará o alvo da linha 148. O teste atual ignora o botão e a troca detecta os sete campos faltantes (`app/chamados/tests/test_contract_filtros_painel.py:19-41`). Execução do mutante [nao verificado].

PERGUNTAS DE LEI: 0

## 31/12 17:49 · sessao 9d7f17f4ea2a · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: validação pelo Code | onde: app/colaboradores/tests/test_uniformes.py:257

- **W-1:** `assertTemplateNotUsed` com `core/_voltar.html` (`:353`).
- **W-2:** visita prévia sem medição (`:257`), mantendo igualdade para 502 pedidos (`:276`).
- **W-3:** duas linhas reunidas em 111 colunas (`:258`). Todas as exigências preservadas.

**Teto confirmado:** 13 + 57 + 26 + 24 = **120/120 linhas adicionadas**. Produto zero. Apenas o arquivo autorizado alterado.

**Mutantes propostos:** incluir o molde de voltar (`:353`) e introduzir uma consulta por pedido (`:276`). RED [nao verificado].

Sintaxe validada. Diff entregue na cópia, sem commit, execução da suíte ou acesso ao banco. [nao verificado]

## 31/12 17:48 · sessao bd020174bc72 · SENHA-ERRADA-MEDE-O-LIMITE · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED, mutantes e suíte | onde: app/inteligencia/calculadores.py:362

**Construção entregue na cópia, sem commit.** [nao verificado]

- **W-1:** corte compartilhado entre cálculo e expurgo. Janela vencida gera recusa antes da gravação. `app/core/credenciais.py:96`, `app/inteligencia/calculadores.py:362`, `app/inteligencia/metricas.py:42`.
- **W-2:** busca por username nas ações de login e troca de senha pelo dono, inclusive para contas inativas. `app/core/views.py:735`, `app/core/tests/test_medida_login.py:70`.
- **W-3:** asserção literal do laudo incorporada. `app/core/tests/test_medida_login.py:135`.
- **W-4:** teste exige preservação integral do snapshot após o expurgo e permite repetir a janela completa. `app/inteligencia/tests/test_command_metricas.py:79`.
- **W-5:** preservados os 300 ms, a origem e o limite da medida. `app/core/credenciais.py:80`, `app/inteligencia/calculadores.py:383`.

**Teto medido**

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 190 | 190 |
| Testes | 265 | 265 | [nao verificado]

Contagem por `git diff --numstat HEAD^`. O pai real é `88f321421ba68d896312bbad65a5993985da1095`.

**Defeitos para plantar**

| Decisão | Mutante | Asserção que deve cair |
|---|---|---|
| W-1 | Remover o `if data_ini < primeiro_dia_das_tentativas(timezone.localdate()):` e seu `raise`. | `test_command_metricas.py:90` |
| W-2 | Remover `\| Q(acao__in=('login', 'senha_trocada_pelo_dono'), usuario__username__icontains=busca)`. | `test_medida_login.py:75` |
| W-3 | Retirar `'/api/auth/login/': 'app'` do mapa da medida em `credenciais.py:75`. | `test_medida_login.py:135` |
| W-4 | Trocar `<` por `<=` no corte em `calculadores.py:362`. | `test_command_metricas.py:106` |
| W-5 | Trocar `statement_timeout = 300` por `statement_timeout = 301`. | `test_medida_login.py:181` |

LEI-AKITA: origem=app/core/credenciais.py, testemunha=app/inteligencia/metricas.py, RED=app/inteligencia/tests/test_command_metricas.py, quem-mais-le=cálculo diário e auditoria, juizes novos=0, padrao=Policy Enforcement Point

AST dos cinco arquivos e `git diff --check` conferidos. RED, mutantes, suíte e os 17 defeitos anteriores **[nao verificado]**, conforme o rito da sessão. [nao verificado]

## 31/12 17:47 · sessao 9946e71075a3 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: encerrar a volta | onde: bin/tests/test_claude_md_regras_preservadas.sh:110

1. **Fechou.** Ambas as consultas preservam os bytes e os padrões originais. A sonda em memória confirmou a reprovação do NUL no nome e na descrição. `bin/tests/test_claude_md_regras_preservadas.sh:110–111`. O placar confirma 60/60 vermelhos no caso do nome. `x_6_placar.txt:7–8`.

2. **Pipefail:** a sonda com 3.000 linhas confirmou `awk=141`, `grep=0` e resultado novo `0` nas duas consultas. O produtor encerrou normalmente por SIGPIPE, sem ficar preso. `bin/tests/test_claude_md_regras_preservadas.sh:40,110–111`.

3. **Fila 1:** falhas reais do produtor após emitir resultado parcial também podem ter seu status ignorado. Confirmei essa diferença com saída de erro simulada. Regressão efetiva do selo nesse cenário [nao verificado]. `bin/tests/test_claude_md_regras_preservadas.sh:77–83,110–111`.

Nenhuma perda de cobertura demonstrada para conteúdo legível. Os oito MORDE permanecem presentes. `bin/tests/test_claude_md_regras_preservadas.sh:154–225`.

Selo integral não executado, pois cria arquivos temporários. `bin/tests/test_claude_md_regras_preservadas.sh:137`. Usei os anexos fornecidos no enunciado, pois o `cat` não os encontrou na cópia.

## 31/12 17:45 · sessao 2dfa9231f065 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: fechar a brecha restante do contrato 01 | onde: app/chamados/tests/test_contract_filtros_painel.py:29

**Bloqueios anteriores**

- **BACKLOG — fechado no código.** A resposta atrasada preserva a conversa atual e a compensação mantém o cartão no lugar. A sessão pode retirar os dois pontos. `app/templates/chamados/painel_gestao.html:480`, `:434`.
- **Contrato 01 — parcialmente fechado.** Um quinto disparador com `hx-get` relativo, `hx-target` herdado e `hx-include` incompleto ainda escapa. A expressão anterior examinava todos os `hx-include`. Perda de alcance demonstrável pela leitura. `app/chamados/tests/test_contract_filtros_painel.py:29`, `app/templates/chamados/painel_gestao.html:148`.

**Altura e posição**

- Sem leitura, na Detalhada, o `ResizeObserver` recalcula a altura quando o painel estreita. `app/templates/chamados/painel_gestao.html:428`, `:436`, `:464`.
- Com leitura, a medida acontece antes da compensação da rolagem e do foco. `app/templates/chamados/painel_gestao.html:431-434`.
- Fechar captura a posição antes de restaurar a largura e medir. Trocar de pessoa repete a compensação para a nova origem. `app/templates/chamados/painel_gestao.html:439`, `:517-522`.
- Paginar recalcula a altura, reinicia a memória do recorte e reaplica a marca quando a pessoa permanece visível. `app/templates/chamados/painel_gestao.html:302-308`, `:330-331`.
- Nenhuma regressão de posição identificada nesses caminhos. A prova existente mede abertura e fechamento com tolerância de 2 px. `app/chamados/tests/test_smoke_central_limpa.py:53-59`.

**Isolamento e provas**

- `hx-filtro-uma-linha` está exclusivamente no ramo opcional e sua regra alcança apenas os rótulos filhos diretos. Só a Central ativa a opção em produção. `app/templates/core/_filtro_campos.html:31`, `app/static/css/hasner-ponto.css:349`, `app/chamados/views.py:876`.
- Alinhamento endurecido de 3 para 1 px. Contratos 02 e 05 reforçados, 03 preservado e 04 ampliado aos dois modos. Medidas novas da Central autorizadas pelo aval. `app/chamados/tests/test_central_filtro.py:127`, `app/chamados/tests/test_contract_filtros_painel.py:43-77`, `app/docs/CORTES.md:4601`.
- Placar registra 14 grupos verdes e 12 mutantes com falha. Dois ainda trazem `certo=NAO`. `x_6_placar.txt:1-26`.

**Proibido, item a item**

- Desenho novo, filtro ou conta nova — nenhuma infração identificada. `app/templates/core/_filtro_campos.html:26`, `app/chamados/views.py:855-884`.
- Ordem, direito e composição das pílulas — nenhuma alteração identificada. `app/chamados/services/painel.py:110`, `:239`, `app/chamados/views.py:850`, `:886`.
- Pedido da lista na abertura por pessoa — continua ausente. `app/templates/chamados/painel_gestao.html:480`.
- Detalhada — conserva abertura seguida de filtragem da pessoa. `app/templates/chamados/partials/_lista_chamados.html:44`.
- Outras telas — alterações de Situacional e Comunicados correspondem às exceções autorizadas. `app/colaboradores/views.py:138`, `app/templates/core/_icone_barra.html:8`.
- Menu superior, JS compartilhado, ponto, folha e migrations — nenhuma alteração nos patches fornecidos. Comparação independente do commit [nao verificado]. [nao verificado]

**Fila**

1. Identidade dos bytes com contextos reais dos consumidores. `app/chamados/tests/test_central_filtro.py:16`.
2. Conciliar os dois `certo=NAO` e anexar tabela antes/depois e fotos [nao verificado]. `x_6_placar.txt:24-25`.
3. Medir ausência de rolagem adicional da página. `app/chamados/tests/test_central_filtro.py:125`.
4. Medir geometria com Colunas, etiqueta ativa, encerrados e números de três dígitos. `app/chamados/tests/test_central_filtro.py:126-132`.

## 31/12 17:42 · sessao a51fe7871303 · SENHA-ERRADA-MEDE-O-LIMITE · construtor · origem=Code

RESUMO: achado | proximo: revisão local das três correções | onde: app/core/credenciais.py:100

Nenhum arquivo foi alterado. Os pontos W-1 a W-5, os mutantes e a contagem final do teto permanecem [nao verificado].

## 31/12 17:42 · sessao 92f0cc3a01d8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: verificação Code e opus | onde: bin/tests/test_claude_md_regras_preservadas.sh:110

- **S-5:** variável removida e ambas as consultas usam `< <(awk ...)`. `:103,110–111`
- **S-6:** listas `nomes_doc` e `nomes_pis` preservadas. `:77–78`
- **Teto:** 7 inclusões de 12 permitidas, num único arquivo.
- **Byte NUL:** `rc=1`, mensagem `SKILL SEM name: codex-e-agentes`. `:110`
- **Cabeçalho de 3.000 linhas:** 60/60 verdes. `:110–111`
- **Mutantes:** restaurar a variável aceita indevidamente o NUL. Restaurar os canos produz 60/60 vermelhos. `:110–111`
- **Selo integral:** `rc=0`, oito MORDE vermelhos. `:225` Houve aviso `Broken pipe`, de origem [nao verificado].

Diff entregue na cópia, sem commit. [nao verificado]

## 31/12 17:41 · sessao a3e81c4fe97b · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: fechar o brief e aguardar a vaga | onde: CLAUDE.md:273–284 [nao verificado]

**Conferência do aval**

- Os três pontos correspondem literalmente ao autorizado, inclusive o POST do aplicativo com prova do HTTP 401 na mesma linha. Anexos x_1_aval.txt:5–7 e x_3_laco.md:25–31.
- O teto de 190/265 vale para a obra inteira. A última volta e a saída pela opção (b) estão expressamente autorizadas. Anexo x_1_aval.txt:9.
- A busca por usuário de conta desligada preserva a autorização existente da auditoria. app/core/views.py:708–735,748.
- Os 300 ms ficam na fila. O endereço de rede permanece como está. O limite continua dependendo de outro aval. Anexo x_1_aval.txt:8–11.
- A prioridade do comboio está autorizada. Anexo x_1_aval.txt:10.
- O rito de mão única, suíte inteira, opus final com APROVA-DIFF e pouso num ato está correto. CLAUDE.md:175–179; .claude/skills/codex-e-agentes/SKILL.md:28–33; .claude/skills/raias-e-pouso/SKILL.md:49–53.

**Observações**

1. A janela de autenticação por horário saiu do portão de pouso em 06/12. Conferi-la pode ser rotina informativa. bin/deploy.sh:127–130.
2. O replay na sombra deve abranger as 50 credenciais, antes e depois. app/docs/CORTES.md:665; app/docs/RELATO.md:28486.
3. O brief deve conservar o censo de leitores e escritores. .claude/skills/fila-e-dossie/SKILL.md:32–35.
4. O import tardio roda após o commit do construtor e antes da reserva da VM. app/docs/CORTES.md:2485–2487.
5. Anexos examinados pelo texto fornecido. Registro de 31/12, commit 9b3a8332cc e execução dos 17 defeitos [nao verificado].

**Conclusão:** nenhuma palavra adicional do Ronald é necessária para esta volta. Anexo x_1_aval.txt:1–13; CLAUDE.md:225–237.

## 31/12 17:39 · sessao 18fd4bf6ab7e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: preservar os bytes do cabecalho | onde: bin/tests/test_claude_md_regras_preservadas.sh:110

1. **Perguntas preservadas para texto comum.** Mesmos padrões, mensagens e `ruins=1`. Lista vazia continua reprovando nome exigido. `for nome in $nomes` não gera nomes vazios, e os padrões de frontmatter não aceitam linha vazia. `bin/tests/test_claude_md_regras_preservadas.sh:77–83,109–112`.

2. **Sem o mesmo defeito.** `comm` consome as listas até o fim. Os laços de ponteiros consomem a saída completa de `sort`, e seus `grep -q` consultam arquivos diretamente. `bin/tests/test_claude_md_regras_preservadas.sh:68,74–75,89–90`.

3. **Os oito MORDE estão presentes**, sem alteração indicada pelo diff fornecido. `bin/tests/test_claude_md_regras_preservadas.sh:155–226`.

4. **Nenhum cano restante termina em `grep -q`** no arquivo inspecionado. `bin/tests/test_claude_md_regras_preservadas.sh:1–227`.

5. **Bloqueante — perda de byte NUL no cabeçalho.** Caso exato reproduzido em memória, com `name: codex-e-\x00agentes`, sendo `\x00` um byte NUL real:
   - Consulta antiga: rc 1.
   - Consulta nova: Bash descarta o NUL na substituição de comando, e o `grep` retorna rc 0.

   A pergunta de `name` ficou mais fraca. O MORDE 6 testa exclusivamente a retirada do índice. `bin/tests/test_claude_md_regras_preservadas.sh:110–111,192–197`. Efeito sobre o selo integral nesse caso [nao verificado].

**Placar:** a cura eliminou os vermelhos falsos em 60/60 rodadas e preservou a reprovação por regra ausente em 60/60. Ambos os mutantes evidenciaram o defeito original. `x_6_placar.txt:1–6`.

**Limite da verificação:** inspeção integral da cópia concluída. O `git show` falhou porque a cópia não contém repositório Git. A identidade dos oito MORDE com o hash-base permanece [nao verificado].

## 31/12 17:30 · sessao 16028ba8894c · VINCULAR-UI · construtor · origem=Code

RESUMO: achado | proximo: Code verificar veredito e mutantes | onde: app/colaboradores/tests/test_vincular_gaveta.py:73

- **V-1 cumprida.** O ramo `f.local` termina normalmente e alcança `fim(null)` (`test_vincular_gaveta.py:73`, `test_smoke_resolver_portas.py:80`).
- **V-2 cumprida.** As conferências originais e seus recuos foram preservados (`test_vincular_gaveta.py:74-77`).
- **Teto conferido:** 100/100 linhas. Diff desta intervenção de +2/-2, exclusivamente no arquivo autorizado.

**Dois mutantes de produto para o Code verificar**

1. Pessoa permanece no recorte (`app/colaboradores/views.py:124`).

   Trocar:
   ```python
   dados = cf.aplicar(todos, filtro, _VINCULO_LEITOR, estados)
   ```
   Por:
   ```python
   dados = cf.aplicar(todos, {k: v for k, v in filtro.items() if k != "posto"}, _VINCULO_LEITOR, estados)
   ```

2. Fechamento perde a página 2 (`app/templates/colaboradores/vincular.html:134`).

   Trocar:
   ```javascript
   location.replace(url.href);
   ```
   Por:
   ```javascript
   url.searchParams.delete('page'); location.replace(url.href);
   ```

Ambos devem reprovar na conferência da linha 74 [nao verificado].

`git diff --check` passou. Diff entregue na cópia, sem commit, alteração de produto ou execução de suíte e banco. Tempo real e RED pendentes de certificação pelo Code. [nao verificado]

_2656 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
