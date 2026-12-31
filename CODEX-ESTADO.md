# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 18:23** · publicado em **31/12/2026 18:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 18:23 · sessao f2b4a6fd9097 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: sessão conferir RED, mutantes e suíte | onde: app/templates/core/_drawer_generico.html:15

**Diff entregue na cópia, sem commit.** [nao verificado]

- **V-1** — GPS aposenta especificamente a abertura da ausência. Endereços com e sem `somente_decisao=1` e `app=1` conferidos estaticamente. `app/ponto/urls.py:77`, `app/templates/core/_drawer_generico.html:15`, `app/static/js/geo-colab-map.js:35`.
- **V-2** — A moldura conserva a origem externa do foco durante a abertura pela ficha. `app/templates/core/_drawer_generico.html:16,41,106`.
- **V-3** — GET real retido até a abertura do GPS, com conferência posterior de título, conteúdo e moldura. `app/ponto/tests/test_smoke_gaveta_ausencia.py:55`.
- **V-4** — Esc pela Folha exige retorno do foco ao link original. `app/ponto/tests/test_smoke_gaveta_ausencia.py:42`.
- **V-5** — Conferências anteriores preservadas no diff. `app/ponto/tests/test_smoke_gaveta_ausencia.py:74`.

**Teto conferido por `git diff --numstat HEAD`**

| | Acréscimo líquido | Total | Teto |
|---|---:|---:|---:|
| Produto | 4 − 2 = 2 | 57 | 57 |
| Teste | 25 − 1 = 24 | 144 | 144 | [nao verificado]

**Quatro defeitos para plantar**

1. **A — perder a identificação da ausência.** Em `app/templates/core/_drawer_generico.html:15`, trocar `window.aberturaDrawerDeAusencia = /\/ponto\/ausencias\/\d+\/painel\/(?:[?#]|$)/.test(url || '');` por `window.aberturaDrawerDeAusencia = false;`. RED esperado em `GPS após resposta atrasada`, teste linha 71.
2. **A — suprimir a aposentadoria.** Em `app/static/js/geo-colab-map.js:35`, excluir `if (window.aberturaDrawerDeAusencia) numeroAberturaDrawer++;`. Mesmo RED esperado, teste linha 71.
3. **B — sobrescrever a origem externa.** Em `app/templates/core/_drawer_generico.html:16`, retirar `if (!document.activeElement.closest('#drawer-geral'))`. RED esperado em `fechamento e foco Folha`, teste linha 50.
4. **B — perder a origem conservada.** Em `app/templates/core/_drawer_generico.html:41`, trocar `painelAusencia.origemFoco = document.getElementById('drawer-geral').origemFoco;` por `painelAusencia.origemFoco = document.activeElement;`. Mesmo RED esperado, teste linha 50.

**Conferência:** `git diff --check` passou. RED, mutantes, navegador e suíte aguardam execução pela sessão [nao verificado]. Node indisponível para validação sintática do JavaScript [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 18:19 · sessao be38cc898e27 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir a volta unica da gaveta | onde: x_1_aval.txt:4 [nao verificado]

**(1) Segue.** Os tetos 57/144, os dois casos e a saída (b), inclusive na leitura final, estão expressamente autorizados. A gaveta já consome sua volta extra do (4). `x_1_aval.txt:4`

- Obs. 1. A cura nomeada toca arquivos compartilhados. Interpreto a autorização específica como válida para esses dois casos. `x_3_laco_da_gaveta.md:21-31`
- Obs. 2. Continua obrigatório o clique do Ronald nas duas cascas antes do pouso. Para dispensá-lo, falta palavra expressa dele. `app/docs/LEIS.md:101`

**(2) Segue.** A classificação temporária está dentro do corte. `x_1_aval.txt:5,11`
- Obs. 3. Na dúvida, executar o passo a passo no navegador.

**(3) Segue.** O destino é o BACKLOG da mesma obra. `x_1_aval.txt:6`
- Obs. 4. Se já houver volta aberta pelo (2), incluir o achado nela. Registrar a triagem como descartada e sem bloqueio para o LACO. `x_1_aval.txt:6`

**(4) Segue.** A volta adicional de 20/30 está autorizada uma vez por peça. `x_1_aval.txt:7,11`
- Obs. 5. Nas duas saídas, avisar o que ficou de fora e passar a vaga à peça seguinte. `x_1_aval.txt:7`

**(5) Segue.** Preservadas as decisões reservadas ao Ronald e as portas vigentes do B3. `CLAUDE.md:193-196`, `.claude/skills/paradas-e-avais/SKILL.md:20-36`

**(6) Segue.** Prazo até 03/01 às 21h, sem incorporação permanente. `x_1_aval.txt:9`
- Obs. 6. O aviso de 04/01 deve discriminar voltas, paradas, fila, defeitos posteriores e turnos no intervalo definido, pela conta das acordadas de 30/12. `x_1_aval.txt:9`

**Rito:** compatível com os portões vigentes. `app/docs/LEIS.md:133-135`
- Obs. 7. Incluir o RED primeiro e a volta intermediária antes do verificador. `CLAUDE.md:19-20,150-154`
- Obs. 8. Base `5b049ff69a`, estado do c68, classificação dos dois testes dos Uniformes e conteúdo da opção (b) da Central [nao verificado].

## 31/12 18:16 · sessao 550649f1a018 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: encerrar pela opção (b) do aval | onde: app/inteligencia/metricas.py:47

**BLOQUEIOS**

1. **Período antigo pode ser sobrescrito.** Em 02/02, grave a janela 03/01–01/02 com duas contas. Em 03/02, o expurgo elimina a tentativa de 03/01. Recalcule com início em 04/01 e o mesmo fim. A guarda aceita, mas a gravação substitui o snapshot anterior pelo resultado de uma conta, pois `data_ini` não integra a chave do snapshot. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362, app/inteligencia/metricas.py:47–56.

2. **Corrida na virada do dia.** Um cálculo passa pela guarda antes da meia-noite. Outra execução expurga as tentativas depois da meia-noite, antes de o primeiro cálculo executar seu SELECT. O primeiro prossegue e publica o número incompleto. Falta sincronização entre guarda, leitura e gravação. app/inteligencia/calculadores.py:362–369, app/core/credenciais.py:100–102, app/inteligencia/metricas.py:42–56.

**DEMAIS CONFERÊNCIAS**

- Período antigo com datas originais é recusado, inclusive fechado. O comando informa a falha e continua as outras métricas. app/inteligencia/management/commands/calcular_metricas.py:45–64.
- O dia exatamente no corte é aceito. Cálculo e expurgo empregam meia-noite local, com fuso configurado em São Paulo. app/core/credenciais.py:96–102, app/inteligencia/calculadores.py:362–367, app/config/settings/base.py:95.
- Busca cumprida para contas ativas e inativas. O ramo acrescentado alcança somente login e troca de senha pelo dono. A FK simples evita multiplicação de linhas. app/core/views.py:725–736, app/core/models.py:359, app/core/tests/test_medida_login.py:70–75.
- A auditoria abrange o schema inteiro, incluindo suas empresas. Isolamento efetivo entre schemas [nao verificado]. app/core/views.py:709–736, app/config/settings/saas.py:34–50.
- Aplicativo cumprido. A asserção exige simultaneamente 401, conta, empresa e resultado `errada`. Sem medição na porta, o `get()` falha. app/core/tests/test_medida_login.py:135.

**PROIBIDOS DO AVAL**

- Recusar entrada: resultado original da autenticação preservado. Falha da medida contida pelo bloco transacional e `engolir`. app/core/signals.py:133–136, app/core/credenciais.py:72–92.
- Guardar senha ou nome digitado: descrição por PK, identificador desconhecido por HMAC, senha ausente da tabela. app/core/views.py:74, app/core/credenciais.py:67–92,587–590.
- Mexer no limite: cálculo apenas simula a espera. app/inteligencia/calculadores.py:374–393.
- Prazo: coleta encerra à meia-noite de 04/02/2027. app/core/credenciais.py:64,76–77.

**TETO E PROVAS**

- 190 linhas de produto e 265 de teste, somadas pelo anexo x_1. Comparação direta contra 88f321421b [nao verificado], pois a cópia não contém Git.
- Placar registra os 17 mutantes anteriores com falha e os novos mutantes também com falha. x_6_placar.txt:38–60 (anexo).

**FILA NOVA**

- Timeout de 300 ms, conforme aval. app/core/credenciais.py:79.
- Conferir os marcadores `certo=NAO` do placar, apesar das falhas registradas nos testes correspondentes. x_6_placar.txt:41,56–59 (anexo). [nao verificado]

## 31/12 18:14 · sessao 2d936ca6e76b · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: opção (b), encaminhar a linha à peça 3 | onde: app/chamados/tests/test_contract_filtros_painel.py:29

1. O botão plantado anterior agora é capturado. Ainda escapa `<BUTTON hx-get="?" hx-include="#busca">Filtrar</BUTTON>`, pois a expressão exige início de tag minúsculo. A expressão original capturava esse atributo (`x_1_peca.patch`, versão anterior do teste:37; teste atual:29). [nao verificado]
2. Os quatro disparadores estão confirmados no cenário ensaiado. Nenhum quinto nesse cenário. `app/chamados/tests/test_contract_filtros_painel.py:41`, `x_6_placar.txt:2`.
3. Prova correta, vermelha com o botão plantado e verde após a cura. `x_6_placar.txt:1-2`. [nao verificado]
4. O patch substitui exclusivamente uma linha de teste, preservando a contagem declarada de 188/74. Comparação independente dos totais [nao verificado]. `x_2_so_a_volta.patch:9-10`. [nao verificado]

O aval autoriza seguir pela opção (b). `x_4_aval.txt:6`.

## 31/12 18:11 · sessao fbef231f85f0 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code | onde: app/ponto/registro_batida.py:374

- **J-1:** `@transaction.atomic` incondicional aplicado. [nao verificado]
- **J-2:** Uma linha em branco retirada da própria função. Retornos preservados. `app/ponto/registro_batida.py:374–395`.
- **J-3:** Varredor executado com rc 0, `VIOLACAO=0`, 99 de 99 travas cobertas. `bin/atomicidade_da_porta.py:97`.

**RED:** `VIOLACAO=1` confirmado antes da alteração. Mutante consiste em retirar o decorador da linha 374.

**Teto conferido** por `git diff --numstat 6a41a8ed76`.

- Produto: **370/370**
- Testes: **290/290** [nao verificado]

Diff restrito a `app/ponto/registro_batida.py:374`, com uma inclusão e uma remoção. Entregue sem commit.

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

_2661 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
