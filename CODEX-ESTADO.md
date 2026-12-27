# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 06:14** · publicado em **27/12/2026 06:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 06:14 · sessao a62540a6ff8b · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · leitura · origem=Code

RESUMO: achado | proximo: fatia curta no painel de ausência | onde: app/templates/ponto/partials/painel_ausencia.html:323

### 1. O que acontece hoje

| Tela | Comportamento |
|---|---|
| Painel | Envia Aprovar sem `confirmar_desconto`. A porta recusa, redireciona e mostra a mensagem de erro. `app/templates/ponto/partials/painel_ausencia.html:320-337`; `app/ponto/views.py:2790-2806,2852-2857` |
| Lista | Abre o mesmo painel e herda o defeito. `app/templates/ponto/ausencias.html:223-246` |
| Lote | Envia somente os IDs. A porta força `confirmado=False`, pula os bloqueados e pode mostrar mensagem verde mesmo com bloqueios. `app/templates/ponto/ausencias.html:317-338`; `app/ponto/views.py:2387-2419` |
| Calendário da pessoa | O chip da ausência leva ao painel pela lista. `app/templates/colaboradores/partials/_calendario_grade.html:110`; `app/templates/ponto/ausencias.html:218-235` |
| Gaveta da Resolver | Mostra o motivo e **Aprovar assim mesmo**, enviando `confirmar_desconto=1`. A recusa aparece na própria gaveta. `app/chamados/services/resolver_caso.py:177-187`; `app/templates/chamados/partials/_js_resolver.html:351-360` |
| Fio do chamado | A decisão fica no registro de ausência, acessível pelo detalhe do chamado. `app/templates/chamados/detalhe_local.html:202-220`; `app/chamados/views.py:1630-1654` |
| Ficha | Exibe resumo das ausências recentes. `app/templates/colaboradores/detalhe.html:63-82` |

**O botão Corrigir citado na recusa inexiste no painel.** Existem Editar/Salvar alterações, Anexar/Substituir e Rejeitar. Em `somente_decisao=1`, a edição fica indisponível. `app/templates/ponto/partials/painel_ausencia.html:90-102,147-172,344-351`; `app/ponto/views.py:2105`.

A confirmação pela Resolver já existe, mas seu acesso exige `ver_saude_sistema`. `app/chamados/views_resolver.py:38-42`; `app/docs/BACKLOG.md:3052`.

### 2. A regra escrita

- **HX-GATE-ANEXO-DESCONTA, 18/08:** “Anexo + tipo que desconta so passa com confirmacao explicita do humano”. `app/ponto/services/ausencia.py:925-948`.
- **HX-APROVA-EXIGE-DOC, 20/08:** “a APROVACAO sem lastro e que exige confirmacao explicita”. `app/ponto/services/ausencia.py:949-960`.
- **A4:** em `aguardando_documento`, a aprovação fica impedida deliberadamente. No D+7 sem documento, o caso passa ao DP para decidir. `app/ponto/models.py:737-746`; `app/ponto/services/ausencia.py:1376-1387`.
- **Corte de 28/10:** exige “O QUE FAZER, como acoes da propria tela”. `app/docs/CORTES.md:687`.
- **Corte da Resolver:** prevê expressamente aprovação “com a confirmacao de desconto e o periodo parcial que elas pedem”. `app/docs/CORTES.md:2066`.

**A regra manda permitir a confirmação quando o caso aguarda decisão do DP.** Os testes escritos contemplam as duas confirmações. `app/ponto/tests/test_exige_doc_colab.py:21-39`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`.

### 3. Quanto afeta — x₂

- **92/228 raízes abertas (40,4%)**, envolvendo 58 colaboradores, encontram a recusa do gate. Das 92, **84 aguardam decisão** (80 sem documento e 4 faltas com anexo) e 8 aguardam documento. `x_2_medida_em_producao.txt:3-14` (anexo fornecido).
- Das 84, 65 aparecem com mês entre julho e novembro e 19 em dezembro. Tempo efetivo na fila, tentativas frustradas e quantidade de pessoas distintas nesses 84 casos [nao verificado].
- Das 2.170 aprovadas desde 16/09, nenhuma pediria confirmação hoje. A trilha fornecida de confirmações está vazia. `x_2_medida_em_producao.txt:15-17` (anexo fornecido).

**Falta medir:** tentativas reais por `linhas_do_arquivo` e `ler_linha`, filtrando `aprovar_ausencia`, motivo e `aid`, e deduplicando raízes. Idade da espera pela última transição A4. O lote não registra esses bloqueios pela mesma trilha. `app/core/recusa_critica.py:89-123`; `app/ponto/services/ausencia.py:1204-1207`; `app/ponto/views.py:2388-2391,2413-2419`.

### 4. Menor conserto na origem

O painel deve consultar o **mesmo `gate_aprovacao_ausencia`**, mostrar sua mensagem e oferecer o mesmo gesto explícito **Aprovar assim mesmo** da Resolver. O escritor já recebe a confirmação. `app/chamados/services/resolver_caso.py:177-187`; `app/ponto/views.py:2790-2806`.

Um aviso sozinho deixaria o DP sem confirmação. Um link exclusivo para a Resolver dependeria de permissões e da futura abertura da tela. `app/docs/BACKLOG.md:3052-3054`.

### 5. Dependências

- **RECUSA-DO-ADMIN:** coordenar a alteração de `app/ponto/views.py` com a obra viva, pelo arquivo compartilhado. A fatia atua no leitor do painel. `app/ponto/views.py:2084-2122`; `app/docs/BACKLOG.md:833`.
- **CENTRAL-DE-ACAO-LISTA, GAVETA-CARREGA e GESTAO-DE-CAMPO:** nenhuma dependência funcional se a cura ficar no painel de ponto e consumir o gate existente. `app/docs/BACKLOG.md:3053,3063,3066`; `app/ponto/services/ausencia.py:943`.

### 6. Pedido de construção proposto

**TETO: 1 lote, 2 voltas.**

- **ARQUIVOS** — `app/ponto/views.py:2084`, `app/templates/ponto/partials/painel_ausencia.html:320`, testes de aprovação em `app/ponto/tests/test_exige_doc_colab.py:21` e `app/ponto/tests/test_gate_anexo_desconta.py:32`.
- **D1.** Leitor do painel consulta o gate da raiz, exibe motivo e oferece confirmação explícita quando exigida. RED para atestado sem documento e falta com anexo. Defeito a plantar — omitir `confirmar_desconto`. `app/ponto/services/ausencia.py:943-960`.
- **D2.** Preservar permissão, estado, período parcial e aprovação dos irmãos. Escritores existentes `aprovar_ausencia` e `decidir`. RED de clique real aprovando o caso, recusa sem confirmação e recusa em `aguardando_documento`. Defeito a plantar — confirmar automaticamente qualquer aprovação. `app/ponto/views.py:2786-2831`; `app/ponto/services/ausencia.py:1260-1288`.
- **PROIBIDO** — segundo gate, confirmação coletiva, novo escritor, mudança de regra ou permissão e migration. `app/docs/LEIS.md:59-60`; `app/ponto/views.py:2388-2391`.
- **PRONTO** — os dois casos de origem terminam pelo painel no navegador, com confirmação e trilha pela porta real. `app/ponto/views.py:2804-2831`.

### 7. Pergunta de lei

**Nenhuma.** L-001, L-002, L-120, L4 da UI, HX-GATE-ANEXO-DESCONTA, HX-APROVA-EXIGE-DOC e o corte de 28/10 respondem ao caso. `app/docs/LEIS.md:59-60,143`; `app/docs/LEIS-UI.md:39-47`; `app/ponto/services/ausencia.py:943-960`; `app/docs/CORTES.md:687`.

## 27/12 06:13 · sessao 9a5ce07b3a63 · - · - · origem=Ronald (tmux)

- **Painel** — Aprovação visível apenas em `aguardando_decisao`. POST para a raiz, sem `confirmar_desconto`. Recusa volta à lista, com toast vermelho por 10 segundos. Existe **Editar / Salvar alterações**, Anexar/Substituir e Rejeitar, sem botão literal Corrigir. `app/ponto/models.py:737`, `app/templates/ponto/partials/painel_ausencia.html:90,147,172,320-351`, `app/ponto/views.py:2790,2804,2855`, `app/core/respostas.py:160-191`, `app/templates/core/_dialogo.html:26-55`.
- **Lista** — Abre o mesmo painel, e o badge `ANEXO!` recomenda conferir e corrigir. `app/templates/ponto/ausencias.html:149,161,223-246`.
- **Lote** — Confirma genericamente quantidade, envia somente IDs. Gate fixado em `False`, pula os bloqueados, e mensagem indevidamente atribui todo bloqueio a anexo com tipo descontado. Pode exibir toast de sucesso mesmo com bloqueios, pois `ok` desconsidera `bloq`. `app/templates/ponto/ausencias.html:317-338`, `app/ponto/views.py:2387-2394,2410-2419`.
- **Calendário da pessoa** — Inclui pendentes e abre a lista com `?registro=id`, que abre o mesmo painel. Resolver dia é outra ação. `app/colaboradores/services/calendario.py:714-720,883-893`, `app/templates/colaboradores/partials/_calendario_grade.html:110,152-159`, `app/ponto/views.py:2221-2223`, `app/templates/ponto/partials/_veredito_dia.html:37-60`.
- **Ficha do perfil** — Lista apenas data e tipo das ausências recentes. `app/templates/colaboradores/detalhe.html:63-82`.
- **Regra expressa de origem** — “a validacao NAO acontece dentro do chamado -- ela mora em /ponto/ausencias/, um lugar so.” `app/chamados/views.py:1630-1654`. O caminho do chamado redireciona ao painel defeituoso, corroborando corrigir o painel.
- **Medir tentativas** — `core/recusa_critica.py:70-84,88-123` registra e lê porta, objeto e motivo. Usar `ler_linha` para distinguir o motivo e deduplicar ausências, `contar` para totais por dia/porta. O lote pula o envelope de recusa. `app/ponto/views.py:2387-2394,2410-2419`. Tentativas efetivas em produção [nao verificado].

## 27/12 06:13 · sessao 3114ac408ecb · - · - · origem=Ronald (tmux)

- **x₂:** 92 de 228 raízes abertas recusariam hoje, em 58 colaboradores. Dessas, 84 aguardam decisão, 80 sem documento e 4 faltas com anexo. Outras 8 aguardam documento. São 65 casos de julho a novembro e 19 de dezembro. Fonte: x₂ fornecido, `app/ponto/services/ausencia.py:943-961`.
- O estado `aguardando_decisao` atribui o caso ao DP. A expiração do prazo também pode produzir esse estado sem documento. O mês do fato não demonstra a idade da espera nem tentativa frustrada. `app/ponto/services/ausencia.py:1355-1388`, `:1440-1449`, `app/ponto/models.py:755-756`, `:828-829`.
- Medir a entrada em espera pelas transições A4 em `LogAuditoria`, cruzando raízes e respectivos registros. `app/ponto/services/ausencia.py:1204-1207`, `app/core/models.py:285-316`.
- Medir tentativas frustradas pelo leitor existente `linhas_do_arquivo` e `ler_linha`, filtrando `aprovar_ausencia`, motivo do gate e `aid`, com contagem de tentativas e raízes distintas. `app/core/recusa_critica.py:58-123`, `app/core/respostas.py:163-166`, `app/ponto/views.py:2852-2855`, `app/ponto/urls.py:72`. O lote devolve JSON sem registrar individualmente os bloqueios desse gate. `app/ponto/views.py:2388-2391`, `:2413-2420`.
- A sonda registra zero aprovações desde 16/09 que hoje pediriam confirmação e nenhuma confirmação explícita na trilha fornecida. A trilha de confirmação é gravada com sucesso pela aprovação individual. `app/ponto/views.py:2828-2831`. Tentativas históricas, alterações posteriores dos casos e abrangência temporal dos logs [nao verificado].
- O corte já manda oferecer ações na própria tela e reaproveitar os juízes existentes. `app/docs/CORTES.md:687`. Alterar a apresentação do ponto permite preservar as obras em chamados, gaveta e gestão de campo. Qualquer mudança em `app/ponto/views.py` deve ser coordenada com RECUSA-DO-ADMIN. `app/docs/BACKLOG.md:833`, `:3053`, `:3063`, `:3066`. O conteúdo das cópias em voo [nao verificado].

## 27/12 06:12 · sessao 223969350251 · - · - · origem=Ronald (tmux)

As regras escritas resolvem o caso sem pergunta de lei.

- **HX-GATE-ANEXO-DESCONTA (18/08)** exige confirmação explícita do humano quando um documento acompanha tipo que desconta. Corrigir permite reclassificar. O gate consulta o efeito vigente do cadastro, conforme O137 (03/10). `app/ponto/services/ausencia.py:925-948`.
- **HX-APROVA-EXIGE-DOC (20/08)** determina que “a APROVACAO sem lastro e que exige confirmacao explicita”, para ausência do próprio colaborador cujo tipo exige documento. `app/ponto/services/ausencia.py:949-960`.
- Ambas as confirmações são previstas nos testes existentes. `app/ponto/tests/test_exige_doc_colab.py:21-39`; `app/ponto/tests/test_gate_anexo_desconta.py:32-38`.
- A espera deliberada ocorre em `aguardando_documento`. A aprovação aparece apenas em `aguardando_decisao`. `app/ponto/models.py:737-746`. Vencido o prazo documental, o caso passa à decisão humana, para declarar falta ou abonar. `app/ponto/services/ausencia.py:1376-1387,1440-1447`.
- O corte de 14/11 manda receber a ausência sem comprovante em `aguardando_documento`. `app/docs/CORTES.md:724`; `app/docs/BACKLOG.md:776`.
- O corte de 28/10 exige indicar “O QUE FAZER, como acoes da propria tela”, estendendo a forma às demais recusas, sem novo predicado. `app/docs/CORTES.md:687`. O BACKLOG registra saída simples em 23/12. `app/docs/BACKLOG.md:833`.
- O corte da Resolver de 25/12 prevê expressamente aprovação “com a confirmacao de desconto e o periodo parcial que elas pedem”. `app/docs/CORTES.md:2066`. A etapa mantém os demais caminhos existentes. `app/docs/LEIS.md:750`.
- L4 da UI determina “Sem acao, sem botao” e exige que o clique tenha efeito. `app/docs/LEIS-UI.md:39-47`. L-001 exige cura na origem, L-002 exige autoridade única e L-120 proíbe travas sem saída por defeito do sistema. `app/docs/LEIS.md:59-60,143`.

Reaproveitar a decisão do gate e a confirmação explícita na tela de origem satisfaz essas regras. Um link exclusivo para a Resolver depende de `ver_saude_sistema` e da decisão futura sobre sua abertura aos demais perfis. `app/docs/BACKLOG.md:3052-3054`.

## 27/12 06:06 · sessao 8b78b9942c49 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/chamados/services/resolver.py:182

**Decisões**

- F-1. Aplicada a face `q_respondida_com_texto()`, mantendo os dois vínculos e a decisão pela leitura composta. `resolver.py:182-185`. [nao verificado]
- F-2. A consulta dos dias da gaveta permanece integral, pois precisa das perguntas pendentes. `resolver.py:247-252`.
- F-3. Preservados os três campos da resposta, a escolha da mais recente e a âncora. `resolver.py:186-201`.

**RED e defeitos a plantar**

`test_resolver_lista_autoridades.py:39` contém os quatro estados pedidos.

1. **Retirar a face** (`resolver.py:182`).

   Antes
   ```python
   q_respondida_com_texto() & (Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids))
   ```
   Depois
   ```python
   Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids)
   ```
   RED esperado: quatro perguntas chegam à composta, contra uma esperada na linha 54.

2. **Filtrar somente pelo instante** (`resolver.py:182`).

   Antes `q_respondida_com_texto()`

   Depois `Q(respondida_em__isnull=False)`

   RED esperado: a pergunta com espaços também chega à composta, na linha 54 do teste. [nao verificado]

3. **Ler a coluna crua** (`resolver.py:183`).

   Antes `vigente = DecisaoPergunta.composta(p, agora=agora)`

   Depois `vigente = p`

   RED esperado: ausência de chamada à composta na linha 54 e resposta indevida antes do instante da resposta na linha 59.

4. **Filtrar os dias da gaveta** (`resolver.py:247`).

   Antes
   ```python
   Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids)
   ```
   Depois
   ```python
   q_respondida_com_texto() & (Q(chamado_destino_id__in=ids) | Q(disputa__chamado_id__in=ids))
   ```
   RED esperado no teste existente `GavetaTest.test_o_caso_de_varios_dias_lista_os_outros`, em `app/chamados/tests/test_resolver.py:548`, pela perda de `VESPERA`.

**Diff:** 25 inserções, 3 remoções, total de 28 linhas nos dois arquivos autorizados. Sintaxe AST e `git diff --check` conferidos.

**Pendente de certificação:** RED na base, execução dos quatro mutantes, suíte e desempenho após a cura [nao verificado]. [nao verificado]

LEI-AKITA: origem=resolver.py:182, testemunha=juizes.py:1769 e :1801; models.py:5157, RED=test_resolver_lista_autoridades.py:39, quem-mais-le=views_resolver.py:268 e resolver.py:253, juizes novos=0, padrao=CQRS com projecoes reconstruiveis.

## 27/12 06:03 · sessao 76d0d861abd8 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar base e RED nas duas cascas | onde: app/core/tests/test_smoke_supervisao_campo.py:979

- T-1. Cobra destino padrão vazio, escolha de Bruno e sua preservação após a primeira releitura (`:993-1009`, `:1080`).
- T-2. Cobra Bruno antes da última releitura e destino vazio após sua saída (`:1049-1052`, `:1075-1081`).
- T-3. Todas as expectativas anteriores foram preservadas (`:1079-1087`).

**Mutante** em `app/templates/core/partials/_supervisores_script.html:254-256`.

Antes:
```js
    const seletorDestino = um('[data-destino]');
    if (Array.from(seletorDestino.options).some(opcao => opcao.value === destino)) seletorDestino.value = destino;
    const buscaEmCurso = manterCriacao && buscaPessoas.trim();
```

Depois:
```js
    const seletorDestino = um('[data-destino]');
    const buscaEmCurso = manterCriacao && buscaPessoas.trim();
```

RED esperado em `destino_relido`, nas duas cascas (`:1009`, `:1080`) [nao verificado].

Diff: **9 inserções, 0 exclusões, 1 arquivo**. `git diff --check` limpo.

Base, suíte e mutante pendentes de certificação [nao verificado]. [nao verificado]

LEI-AKITA: origem=_supervisores_script.html:255, testemunha=test_smoke_supervisao_campo.py:1009, RED=test_releitura_da_gaveta_preserva_estado_rolagens_e_foco, quem-mais-le=_supervisores_script.html:118, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:50 · sessao b370bdfa3ce7 · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/views.py:2370

- **R-1:** três lotes restaurados byte a byte, conferidos contra o blob `e0f4c8cb3`. Auxiliares removidas. `app/ponto/views.py:2370–2498`
- **R-2:** o diff contra o blob anterior à obra contém somente o import e as quatro chamadas administrativas ao formatador. `app/ponto/views.py:26,2605,2768,2855,3048`
- **R-3:** removidos quatro testes exclusivos do texto dos lotes. Mantidos os três arquivos de testes antigos. [nao verificado]
- **R-4:** acrescentado teste dos três lotes, com comparação literal da mensagem, HTTP e todos os contadores. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:84–103`

### R-3 — Testes [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| R5, B3, B2 e `test_RED_outros_lotes_tambem_identificam_as_recusas_de_ferias` | Removidos, conforme BASE `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–169`. |
| `test_RED_lote_com_recusa_so_conta_a_recusa_real` | Mantido. Testa o Resolver dia. `app/ponto/tests/test_aviso_abono_portas_f2.py:447` |
| `test_01_sobreposicao_diz_qual_e_aponta_a_data` | Mantido. Testa edição. `app/ponto/tests/test_aus_salvar_erro.py:45` |
| `test_RED_R2_sobreposicao_diz_o_periodo_inteiro_e_mantem_o_campo` | Mantido. Testa os fatos da sobreposição. `app/ponto/tests/test_aus_salvar_erro.py:59` |
| `test_MUTANTE_ausencia_invalida_nao_deixa_afastado` | Mantido. Testa criação. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:107` |

O teste existente de reabertura foi complementado com a recusa injetada na porta explícita, preservando o caso real de relançamento. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:71–82`

### RED e defeitos a plantar

**M1 — Reintroduzir o conselho do lote**, `app/ponto/views.py:2415`.

```diff
- _msg += f' {bloq} bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar).'
+ _msg += f' {bloq} bloqueada(s): anexo com tipo que desconta - aprovar uma a uma (Corrigir ou confirmar). Abra a ausência para confirmar.'
```

RED esperado pela igualdade literal em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:102`.

**M2 — Criação**, `app/ponto/views.py:2605`.

```diff
- msg=mensagem_recusa_admin(e, request.user)
+ msg=str(e)
```

RED esperado em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:46–55`.

**M3 — Edição**, `app/ponto/views.py:3048`.

```diff
- msg=f'Nao salvou: {mensagem_recusa_admin(e, request.user)}'
+ msg=f'Nao salvou: {e}'
```

RED esperado em `app/ponto/tests/test_aus_salvar_erro.py:59–72`.

**M4 — Reabertura**, `app/ponto/views.py:2768`.

```diff
- msg=mensagem_recusa_admin(e, request.user)
+ msg=str(e)
```

RED esperado em `app/ponto/tests/test_recusa_diz_o_que_fazer.py:77–80`, pelo tratamento da exceção injetada.

### Diff e conferência

- Frente à BASE: **2 arquivos, 33 inserções, 119 remoções**.
- `views.py` frente ao blob anterior à obra: **5 inserções, 4 remoções**.
- AST dos dois arquivos e `git diff --check` conferidos.
- Motivo do RED na BASE, execução dos mutantes, suite e situação em produção: [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/views.py:2370, testemunha=app/ponto/services/ausencia.py:79, RED=app/ponto/tests/test_recusa_diz_o_que_fazer.py:84, quem-mais-le=app/templates/ponto/ausencias.html:318, juizes novos=0, padrao=Single Source of Truth.

## 27/12 05:49 · sessao 5267b67eef2e · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, suite e mutantes; Opus final e APROVA-DIFF | onde: bin/rc_sem_colher.py:894

**Construção F-1 a F-6 entregue.** [Relatório r.md](/tmp/tmp.GdovLA4SHA/r.md)

- Código: **116 linhas**, teto 180.
- Testes: **168 linhas**, teto 170. [nao verificado]
- Os 17 defeitos a plantar estão descritos no relatório, com trechos literais antes e depois.
- Conferências estáticas concluídas. Vereditos da suíte, REDs e mutantes [nao verificado]. [nao verificado]

Certificação pendente pelo Code e Opus final, conforme `CLAUDE.md:348-354`.

LEI-AKITA: padrao=Single Source of Truth.

## 27/12 05:46 · sessao d160aec9a7b6 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED-CERTO e opus verifica | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:54

- D-1. Uma chamada por fonte, com `-L` por título. Fonte sem título dispensada. `bin/tests/test_hora_da_secao_nao_e_futura.sh:63`
- D-2. Vivo com blame simples. Diário com `-M1 -C1 -C1`. `bin/tests/test_hora_da_secao_nao_e_futura.sh:68`
- D-3. Vereditos do x_3 preservados nas provas executadas. `bin/tests/test_hora_da_secao_nao_e_futura.sh:285`

**Mutantes executados**

Todos retornaram RC 1.

| Defeito | Antes | Depois | Motivo do RED |
|---|---|---|---|
| Retirar `-C` | `else ['-M1', '-C1', '-C1']` | `else ['-M1']` | Autoria virou a da rotação. `:294` |
| Terceiro `-C` | `else ['-M1', '-C1', '-C1']` | `else ['-M1', '-C1', '-C1', '-C1']` | Argumentos divergentes. `:298` |
| Retirar `-L` | `*opcoes, *intervalos,` | `*opcoes,` | Argumentos divergentes. `:298` |
| Pular formato desconhecido | `if linha.startswith('## ')` | `if any(forma.match(linha) for forma in TITULOS)` | Diagnóstico desapareceu. `:294` |

Arquivo das referências da tabela: `bin/tests/test_hora_da_secao_nao_e_futura.sh`.

**Medição final:** RC 0 em **12,79 s**, abaixo dos 40 s. Dois títulos julgáveis, zero futuros. `bin/tests/test_hora_da_secao_nao_e_futura.sh:368`

**Diff:** +76/-19, total de **95 linhas**, somente no selo autorizado.

**Pendente:** certificação pelo Code e opus. Desempenho em produção [nao verificado].

LEI-AKITA padrao=Single Source of Truth — leitor comum em `app/core/esteira_vigia.py:116`, consumido em `bin/tests/test_hora_da_secao_nao_e_futura.sh:58`.

## 27/12 05:40 · sessao af528f6aeeda · RECUSA-DO-ADMIN-DIZ-O-QUE-FAZER · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | commit 99b4fde3635d9b99e2011b7a80e1a40ada93c55f | proximo: sanar B3, demonstrar o RED, rodar bateria de selos e fazer leitura final da junção | onde: app/ponto/views.py:2395

## 1. B1, B2 e B3

| Bloqueio anterior | Resultado da volta | Onde |
|---|---|---|
| B1 — Exposição dos fatos | Curado na classe. O formatador verifica `ver_ausencias` antes de acrescentar os fatos. | `app/ponto/services/ausencia.py:79–88` |
| B2 — Identificação pessoal nos lotes | Curado nos três lotes. Todos passam pelo mesmo formatador de detalhes. | `app/ponto/views.py:2399,2417,2438–2441,2470,2506` |
| B3 — Conselho impossível | Parcialmente curado. Continua mandando confirmar uma aprovação para a qual a tela não oferece confirmação. | `app/ponto/views.py:2395–2398` |

A declaração de falta pelo copiloto também alcança o formatador indiretamente, pelo serviço do Resolver. O autor continua sendo `request.user`, portanto passa pela proteção de B1. `app/core/views_ia.py:796–798` · `app/ponto/services/declarar_dia.py:244–248` · `app/ponto/services/veredito_celula.py:631`

A medida fornecida em x_8 registra 745 contas ativas, 26 com alguma das três permissões examinadas e zero com essas permissões sem `ver_ausencias`. A distribuição foi informada pela sonda, sem confirmação independente [nao verificado].

## 2. Quem recusa — verde por leitura [nao verificado]

- Criação, reabertura, precedência, constraint e edição conservam `codigo='sobreposicao'`. `app/ponto/services/ausencia.py:638,677,732,786,857`
- A linha citada continua sendo aquela entregue pelo juiz de cada porta. `app/ponto/services/ausencia.py:624–638,671–677,851–857` · `app/ponto/services/checar_ausencia.py:38–40`
- A API conserva HTTP 409 e o código de máquina. `app/api/views.py:1818–1836`
- A edição conserva `X-Campo-Erro`. `app/ponto/views.py:3056–3072`
- Os três lotes conservam seus contadores e a expressão de `ok`. Inclusive o comportamento preexistente de retornar `ok=True` quando há somente bloqueadas pelo gate. `app/ponto/views.py:2391–2400,2430–2431,2476–2477,2519–2520`

Regressões na execução e na junção com a main atual [nao verificado].

## 3. Frases sem `ver_ausencias`

| Porta | Comparação com a frase anterior | Onde |
|---|---|---|
| Prévia | Igual, inclusive tipo e data inicial. | `app/ponto/services/ausencia.py:84–87` |
| Confirmação | Igual, inclusive duplicidade pela constraint. | `app/core/views_ia.py:1021–1023` |
| Resolver dia | Igual. | `app/ponto/services/veredito_celula.py:631` |
| Criar | Igual. | `app/ponto/views.py:2626` |
| Editar | Igual, inclusive o número que a frase antiga já informava. | `app/ponto/services/ausencia.py:855–857` · `app/ponto/views.py:3069` |
| Reabrir | Igual. | `app/ponto/services/ausencia.py:636–638` · `app/ponto/views.py:2789` |
| Aprovação individual | Igual. | `app/ponto/views.py:2826–2828,2876` |
| Lotes | **Diferente.** Exibem os IDs fornecidos no pedido e perdem a explicação anterior da primeira recusa. | `app/ponto/views.py:2417–2441,2470–2477,2506–2520` |

**F4 — Fila.** A alteração nos lotes protege o nome, mas empobrece a explicação para quem possui somente `editar_ausencias`. Os IDs apresentados já vieram no POST. A incidência atual desse perfil é zero na medida fornecida [nao verificado].

## 4. Estado, documento e conselho — bloqueia

**B3 — A tela continua sem a ação de confirmação que o lote ensina.**

Caminho concreto:

1. O colaborador envia um atestado sem documento pela API ou PWA. Nasce `aguardando_documento`. `app/api/views.py:1810–1817` · `app/ponto/services/ausencia.py:1156–1162`
2. Vencido o prazo, a porta de escalonamento move a ausência para `aguardando_decisao`, ainda sem documento. `app/ponto/services/ausencia.py:1475–1483`
3. O administrador seleciona essa ausência e usa Aprovar em lote. O gate recusa e `a.pode_aprovar` devolve verdadeiro. `app/ponto/models.py:737–746` · `app/ponto/views.py:2389–2395`
4. A mensagem diz «Abra a ausência para confirmar». `app/ponto/views.py:2396`
5. O painel oferece Aprovar, mas seu formulário não envia `confirmar_desconto=1`. A aprovação individual consulta esse parâmetro e volta a recusar pelo mesmo gate. `app/templates/ponto/partials/painel_ausencia.html:322–336` · `app/ponto/views.py:2812,2826–2828`

O mesmo problema alcança uma falta acompanhada de documento. `app/ponto/services/ausencia.py:961–983`

Existem ações concretas disponíveis:

- Anexar o documento diretamente pelo painel. `app/templates/ponto/partials/painel_ausencia.html:90–95`
- Reclassificar o tipo em **Editar**. `app/templates/ponto/partials/painel_ausencia.html:145–174`
- Rejeitar a ausência aberta. `app/templates/ponto/partials/painel_ausencia.html:344–350`

Quanto ao documento já recebido com `pode_aprovar=False`, a porta normal de anexo atualiza o estado no mesmo ato. Existe, porém, a possibilidade de documento referenciado, pois o backfill e o gate examinam o documento próprio, enquanto o painel examina também a raiz. A existência de linhas legadas nessa condição está [nao verificado]. `app/ponto/services/ausencia.py:987–995,1263–1272` · `app/ponto/migrations/0057_a4_backfill_pendente.py:36–43` · `app/ponto/views.py:2092`

**F1 anterior — Permanece em fila.** Conferir estados divergentes entre raiz e dependente. A decisão no painel aponta para `raiz.pk`. `app/templates/ponto/partials/painel_ausencia.html:323,344`

A porta individual conserva literalmente seu motivo antigo. `app/ponto/views.py:2826–2828` · `app/ponto/services/ausencia.py:79–83`

## 5. Os lotes — verde [nao verificado]

- Número e nome são acrescentados somente para quem possui `ver_ausencias`. `app/ponto/views.py:2438–2441`
- Recusadas e bloqueadas alimentam a mesma lista de detalhes.
- A apresentação limita essa lista a cinco e calcula `e mais N` sobre o total combinado. `app/ponto/views.py:2399,2418,2424–2425,2434–2435`
- O RED R5 exige oito itens, seis bloqueados e dois recusados, com cinco detalhes e `e mais 3`. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–108`
- O nome `<b>Outra pessoa</b>` percorre JSON, `history.state` e toast, cujo destino é `textContent`. Será exibido como texto. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:80,99` · `app/templates/ponto/ausencias.html:212–216,318–322` · `app/templates/core/_dialogo.html:37,245`

**F2 anterior encerrado.** A cobertura da mistura e do nome com HTML foi acrescentada. A segurança no navegador foi conferida pelo código [nao verificado] em execução.

## 6. Quem lê o texto

| Leitor | Resultado | Onde |
|---|---|---|
| Formulário de criação | Exibe a mensagem recebida. | `app/templates/ponto/lancar_ausencia.html:7–9` |
| Edição | Lê `HX-Trigger`, mostra texto e marca o campo informado pelo cabeçalho. | `app/templates/ponto/ausencias.html:270–280` |
| Lotes | Leem `msg` e `ok`. | `app/templates/ponto/ausencias.html:318–322` |
| Copiloto | Exibe `resposta` mediante `textContent`. | `app/templates/core/_copiloto.html:158–188` |
| API | Usa o código para decidir HTTP, com fallback antigo por substring quando o código está vazio. | `app/api/views.py:1824–1836` |
| PWA | Conserva mensagem própria e `str(e)`. | `app/ponto/views.py:2724–2742` |
| Push e trilha da API | Conservam a frase antiga e a deduplicação pelo código. | `app/api/views.py:1919–1928` |
| Log de recusas administrativas | Recebe a mensagem enriquecida. O contador lê porta, data e usuário. | `app/core/respostas.py:164–166,199–201` · `app/core/recusa_critica.py:78–86,118–126` |
| Declaração de falta | Transporta o eventual erro do Resolver para log e resposta do lote. | `app/ponto/services/declarar_dia.py:188–189,245–248,277–279` |
| Pauta de férias recusadas | Continua consumindo `str(e)`. | `app/ponto/services/ausencia.py:1689,1736` |

Os testes que procuravam o texto antigo nas portas administrativas passaram a exigir o número da ausência. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:118` · `app/ponto/tests/test_aviso_abono_portas_f2.py:450–465`

Outros consumidores externos, scripts de produção e exportações [nao verificado].

## 7. Segunda regra — verde [nao verificado]

O formatador utiliza as autoridades existentes:

- Conflito e absolvição — `linha_que_veta` e `ausencias_sobrepostas`. `app/ponto/precedencia.py:168–179` · `app/ponto/turnos.py:2946–2997`
- Situação aberta e possibilidade de aprovação — `esta_aberta` e `pode_aprovar`. `app/ponto/models.py:716–746`
- Permissões — `tem_acao`. `app/colaboradores/mixins.py:322–331`
- Período aberto e rótulo vigente. `app/ponto/services/ausencia.py:91–100`

A falha B3 decorre da interpretação de `pode_aprovar` como disponibilidade de confirmação pela interface. `app/ponto/views.py:2395–2398`

**F3 anterior — Permanece em fila.** Falta demonstrar o acesso tardio a `documento_referencia` após rollback. O teste existente cobre o documento referenciado, mas não força essa condição transacional. `app/ponto/services/ausencia.py:98` · `app/ponto/tests/test_recusa_diz_o_que_fazer.py:229–238`

## 8. Testes [nao verificado]

| Decisão da volta | RED apresentado | Avaliação |
|---|---|---|
| B1 — Proteção dos fatos e da constraint | R6 e B1 duplicidade. | Adequado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:180–216` |
| B2 — Proteção nos três lotes | RED B2. | Adequado para nome e detalhes. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:131–155` |
| B3 — Conselho conforme estado | RED B3. | **Insuficiente.** Exige literalmente a confirmação indisponível. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:118–129` |
| Limite combinado | RED R5. | Adequado. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:78–108` |

O placar x_5 informa a queda dos mutantes correspondentes e 162 mais 453 testes verdes nas baterias da volta. A execução independente está [nao verificado]. [nao verificado]

As alterações nos testes anteriores preservam as verificações de não gravação, campo culpado, contagem e registro da recusa. `app/colaboradores/tests/test_lote3_c6_recusa_nada_gravado.py:117–122` · `app/ponto/tests/test_aus_salvar_erro.py:49–56` · `app/ponto/tests/test_aviso_abono_portas_f2.py:457–466`

Não identifiquei afrouxamento nessas verificações. O RED B3 precisa demonstrar que a ação indicada é executável pela tela. `app/ponto/tests/test_recusa_diz_o_que_fazer.py:110–129`

## 9. O bloqueio é da mesma classe?

- **B1 — Não.** Curado. O retorno antecipado protege os fatos adicionais. `app/ponto/services/ausencia.py:84–88`
- **B2 — Não.** Curado quanto à exposição de identificação pessoal. `app/ponto/views.py:2438–2441`
- **B3 — Sim.** Mesma classe do bloqueio anterior.

Trecho do laudo anterior fornecido em x_7:

> O novo texto detalhado do lote precisa orientar uma ação que possa ser cumprida.

Trecho desta volta:

> A mensagem manda abrir a ausência para confirmar, mas o formulário disponível não envia a confirmação que o gate exige.

`app/ponto/views.py:2395–2398,2812,2826–2828` · `app/templates/ponto/partials/painel_ausencia.html:322–336`

## Próximo

Sanar B3 no texto do lote e demonstrar o RED pela ação efetivamente disponível. Depois, executar a bateria de selos e realizar a leitura final da junção com CENTRAL-DE-ACAO-GAVETA.

A fila contém F1, F3 e F4. A identidade Git da cópia com o commit informado, a situação dos registros nominais e a junção com a main permanecem [nao verificado]. [nao verificado]

## 27/12 05:39 · sessao d0b3b53f304e · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: bin/tests/test_hora_da_secao_nao_e_futura.sh:285

[Entrega completa — r.md](/tmp/tmp.davBzBCwVY/r.md).

- Autoria original preservada na fixture após a rotação, em 31/12/2026 às 14:35 (`bin/tests/test_hora_da_secao_nao_e_futura.sh:271-285`).
- Diff de **+60/-17 linhas**, todas no selo.
- Mutantes descritos no relatório incluem leitura exclusiva do vivo, autoria pela rotação ou nome do diário e supressão de falhas.
- Sintaxe e diff conferidos. RED, mutantes, suíte e eficácia na árvore da obra [nao verificado]. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth.

## 27/12 05:35 · sessao cccd250dc718 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e custo; opus verificar | onde: app/chamados/juizes.py:179

## Decisões construídas

- **E-1** — mapa de dias por colaborador, compartilhado pela fila e pelo enriquecimento, com duração de um pedido. `app/chamados/juizes.py:179`, `app/chamados/views_resolver.py:250`. Teste em `app/chamados/tests/test_resolver_lista_autoridades.py:77`.
- **E-2** — sondagem, leitura seletiva do histórico e novo julgamento das perguntas dependentes de turnos. `app/chamados/juizes.py:2878`, `app/chamados/services/carga_pergunta_viva.py:163`. Testes nas linhas 112 e 146 de `test_resolver_lista_autoridades.py`.
- **E-3** — primeiras rodadas agrupadas por mês, parâmetro `bloco` retirado. `app/chamados/juizes.py:2835`, `app/chamados/services/resolver_caso.py:365`. Teste em `test_resolver_lista_autoridades.py:175`.
- **E-4** — diff restrito aos seis arquivos de `app/chamados/` indicados abaixo.

A projeção de PK e colaborador usa `values_list` com tuples nomeadas explicitamente, preservando a compatibilidade com o dublê existente em `app/ponto/tests/dia_batida_c1_apoio.py:88`. Construção em `app/chamados/juizes.py:188`.

## REDs esperados na BASE

| Selo em `test_resolver_lista_autoridades.py` | Motivo esperado do RED |
|---|---|
| Linha 77 | Três chamadas ao juiz dos dias, contra duas esperadas, uma por pessoa. |
| Linha 112 | O histórico recebe três colaboradores quando apenas um pediu turno. Também exige o veredito real da falta. |
| Linha 146 | Histórico integral e histórico com corte provocam duas leituras das batidas, contra uma esperada. |
| Linha 175 | Dois dias do mesmo mês abrem duas cargas, contra uma esperada. |

Execução dos REDs [nao verificado].

O selo existente da linha 53 passou a exigir exatamente duas avaliações da pergunta que alcança os turnos, conservando a verificação das perguntas dispensáveis. [nao verificado]

## Mutantes para o Code plantar individualmente

### 1. Aproveitar o veredito provisório

`app/chamados/juizes.py:2882`

Antes:

```python
            if vida.sondagem_turnos:
                pediram.append(p)
            else:
                respostas[p.pk] = viva
        vida.restringir_turnos({p.disputa.colaborador_id for p in pediram})
        for p in pediram:
            respostas[p.pk] = pergunta_viva(p, carga=vida, agora=agora)
```

Depois:

```python
            if vida.sondagem_turnos:
                pediram.append(p)
            respostas[p.pk] = viva
        vida.restringir_turnos({p.disputa.colaborador_id for p in pediram})
        for p in pediram:
            pergunta_viva(p, carga=vida, agora=agora)
```

Selo esperado — linha 112, pergunta cuja falta morreu pelo turno completo.

### 2. Ler o histórico do bloco inteiro

`app/chamados/services/carga_pergunta_viva.py:166`

Antes:

```python
            self._colabs = {cid: self._colabs[cid] for cid in ids}
```

Depois:

```python
            self._colabs = self._colabs.copy()
```

Selo esperado — linha 112, `pediram=1`.

### 3. Ler somente a primeira pessoa que pediu

Mesmo local.

Antes:

```python
            self._colabs = {cid: self._colabs[cid] for cid in ids}
```

Depois:

```python
            self._colabs = {cid: self._colabs[cid] for cid in sorted(ids)[:1]}
```

Selo esperado — linha 112, `pediram=2`.

### 4. Dar dia à batida retratada

`app/chamados/juizes.py:188`

Antes:

```python
    Identificada = namedtuple('Identificada', 'pk colaborador_id')
    batidas = [Identificada(*linha) for linha in batidas_apuraveis(None)
               .filter(colaborador_id__in=faltam).values_list('pk', 'colaborador_id')]
    if batidas:
        dias = dias_das_batidas_identificadas(batidas)
        for b in batidas:
            mapa[b.colaborador_id][b.pk] = dias[b.pk]
```

Depois:

```python
    from ponto.models import Batida
    from ponto.turnos import data_local

    Identificada = namedtuple('Identificada', 'pk colaborador_id timestamp')
    batidas = [Identificada(*linha) for linha in Batida.objects
               .filter(colaborador_id__in=faltam).values_list('pk', 'colaborador_id', 'timestamp')]
    if batidas:
        dias = dias_das_batidas_identificadas(batidas)
        for b in batidas:
            mapa[b.colaborador_id][b.pk] = dias[b.pk] or data_local(b.timestamp)
```

Selo esperado — linha 77, segundo pedido após retratação e referências sem dia.

### 5. Deixar de ler colaboradores faltantes

`app/chamados/juizes.py:187`

Antes:

```python
    mapa.update({cid: {} for cid in faltam})
```

Depois:

```python
    mapa.update({cid: {} for cid in faltam})
    if len(mapa) > len(faltam):
        return
```

Selo esperado — linha 77, leitura e frase da segunda pessoa.

### 6. Restaurar bloco diário

`app/chamados/juizes.py:2870`

Antes:

```python
        blocos.setdefault((p.data_evento.year, p.data_evento.month), []).append(p)
```

Depois:

```python
        blocos.setdefault(p.data_evento, []).append(p)
```

Selo esperado — linha 175, contagem de cargas nas duas primeiras rodadas.

### 7. Guardar o mapa entre pedidos

`app/chamados/views_resolver.py:250`

Antes:

```python
    julgadas, dias_batidas = {}, {}
```

Depois:

```python
    julgadas, dias_batidas = {}, globals().setdefault('_dias_batidas_da_lista', {})
```

Selo esperado — linha 77, segundo pedido após retratação.

### 8. Desrespeitar o corte temporal da testemunha

`app/chamados/services/carga_pergunta_viva.py:181`

Antes:

```python
                self._batidas_lidas[ate] = {cid: [b for b in bs if b.timestamp <= ate]
                                          for cid, bs in self._batidas_lidas[None].items()}
```

Depois:

```python
                self._batidas_lidas[ate] = self._batidas_lidas[None]
```

Selo esperado — linha 146, saída posterior ao corte.

Mutantes descritos para certificação pelo Code. Resultado da execução [nao verificado].

## Contagem do diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/chamados/juizes.py:179` | 51 | 19 |
| `app/chamados/services/carga_pergunta_viva.py:91` | 21 | 0 |
| `app/chamados/services/resolver.py:82` | 4 | 4 |
| `app/chamados/services/resolver_caso.py:358` | 9 | 11 |
| `app/chamados/views_resolver.py:110` | 5 | 5 |
| `app/chamados/tests/test_resolver_lista_autoridades.py:53` | 116 | 1 |

**Código: 129 linhas de diff. Testes: 117 linhas de diff.** Dentro dos tetos. [nao verificado]

## Conferência

Sintaxe dos seis arquivos conferida por AST. `git diff --check` passou. [nao verificado]

Suite, REDs, mutantes, selo RF4-7, paridade das 11.807 linhas e meta de 17,4 segundos [nao verificado]. [nao verificado]

**LEI-AKITA** — padrao=Single Source of Truth. Autoridades preservadas em `app/ponto/turnos.py:3071`, `app/ponto/turnos.py:3367` e `app/chamados/juizes.py:960`.

## 27/12 05:35 · sessao bda3ce3ac0cc · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED-CERTO e Opus verificar | onde: app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259

### Decisões

- C-1. Ambas as leituras usam `ler_relato` com histórico inteiro. Preservados os quatro nomes, o markup e os skips. Teste em `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:288`.
- C-2. A porta AST reconhece o leitor comum e preserva os casos anteriores. Acrescentadas duas formas positivas e uma fixture negativa em `bin/tests/test_relato_guarda_pedido_de_patch.sh:232-254`.
- C-3. Comparador e antivacuidade recebem o histórico completo. `bin/tests/test_relato_guarda_pedido_de_patch.sh:325-345`.
- C-4. Cobertos pasta ausente, vazia, registro exclusivamente diário, retirada de token e erro de leitura. `bin/tests/test_relato_guarda_pedido_de_patch.sh:353-370`.

### Universo antes e depois

Censo estático executado nas duas versões. **1 leitor e 4 tokens em ambas**, pela descoberta dinâmica de `bin/tests/test_relato_guarda_pedido_de_patch.sh:277`.

Leitor `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:243-265`.

Tokens cobrados:

- `abaixo_limite`
- `autorizar_he_marcados`
- `limite_decisao_rotulo`
- `url_autorizar_marcados`

Os quatro estão presentes no vivo da cópia. `app/docs/RELATO.md:7072,7186,7557,7027`.

### RED na BASE

O registro exclusivamente diário falha porque as leituras originais abrem somente `RELATO.md`. A porta AST original também deixa escapar a nova expressão de caminho com `Path`. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259` e `bin/tests/test_relato_guarda_pedido_de_patch.sh:133-139`. Execução do RED [nao verificado].

### Defeitos a plantar

| Defeito | Antes | Mutante | RED esperado |
|---|---|---|---|
| Ler somente o vivo | `return '\n'.join(''.join(linhas) for _, linhas, _ in ler_relato(caminho))` | `return io.open(caminho, encoding='utf-8').read()` | Registro exclusivamente diário. `bin/tests/test_relato_guarda_pedido_de_patch.sh:366` |
| Esvaziar universo AST | `return _alcanca_o_vivo(ast.parse(src))` | `return False` | RED porta cega. `bin/tests/test_relato_guarda_pedido_de_patch.sh:232-269` |
| Retirar token obrigatório | `for nome in (VAR, 'abaixo_limite', ROTULO):` | `for nome in (VAR, ROTULO):` | Ausência do `AssertionError` exigido. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:260,302` |
| Aceitar pasta ilegível | `return '\n'.join(''.join(linhas) for _, linhas, _ in ler_relato(caminho))` | Envolver esse retorno em `try`, acrescentando `except PermissionError: return ''` | Ausência do `PermissionError` exigido. `bin/tests/test_relato_guarda_pedido_de_patch.sh:370` |

Mutantes e respectivos resultados [nao verificado].

### Diff

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py` | 27 | 2 |
| `bin/tests/test_relato_guarda_pedido_de_patch.sh` | 52 | 14 |
| **Total** | **79** | **16** |

Código produtivo: 0 linhas.

Conferidos `git diff --check`, sintaxe Bash, sintaxe AST e censo estático. Suíte, RED executado e morte dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:259, testemunha=app/core/esteira_vigia.py:116-154, RED=app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:288, quem-mais-le=bin/tests/test_relato_guarda_pedido_de_patch.sh:277-370, juizes novos=0, padrao=Single Source of Truth

## 27/12 05:24 · sessao 64a9975e530a · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes e suite | onde: bin/gerar_inventario.py:377

[Relatório r.md](/tmp/tmp.2S5R4hJuOH/r.md)

- **B-1** — Leitor comum adotado. A fixture cobra a resolução de `relato/2026-12-11.md:2` e preserva `RELATO:1`. `bin/tests/test_grade_fonte_em_dados.py:1136`
- **B-2** — ID inteiro, número físico, prova de estado e rito preservados. `bin/gerar_inventario.py:399`
- **B-3** — Contraprovas para ID errado, número errado e pasta ausente, vazia ou ilegível. `bin/tests/test_grade_fonte_em_dados.py:1131`
- **B-4** — Reendereçamento reservado à fatia 2. `bin/gerar_inventario.py:399`

**RED esperado:** na BASE, a referência diária de OB-UM fica INCERTO, contrariando a asserção da linha 1136 do teste. Execução [nao verificado]. [nao verificado]

**Mutantes a plantar**, com trechos literais antes/depois no r.md:

1. Retirar a alternativa de diário da expressão regular. `bin/gerar_inventario.py:403`
2. Substituir a exigência de ID inteiro por `if linha:`. `bin/gerar_inventario.py:414`
3. Substituir a indexação física por busca pelo ID. `bin/gerar_inventario.py:413`
4. Substituir a recusa da fonte ilegível por `pass`. `bin/gerar_inventario.py:391`

**Diff medido:** código +20/-6, testes +44/-1. Ambos dentro do teto. `git diff --check` sem apontamentos. [nao verificado]

RED, mutantes e suíte aguardam certificação pelo Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=bin/gerar_inventario.py:377, testemunha=app/core/esteira_vigia.py:116, RED=bin/tests/test_grade_fonte_em_dados.py:1105, quem-mais-le=bin/gerar_inventario.py:732, juizes novos=0, padrao=Single Source of Truth

## 27/12 05:24 · sessao 15ee6dbef1ad · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: resolver o acesso à HE do desligado e decidir a vigência da lista quando o TXT é idêntico | onde: app/ponto/services/he_pendente_lavrado.py:156, app/folha/management/commands/regerar_txt_dominio.py:118

## A — Decisão de hora extra do desligado

### A1 e A2. Portas existentes

As três portas HTTP que gravam decisões da L-097 pertencem à Gestão de HE. `app/ponto/urls.py:18-26`.

| Rota POST e view | Tela e permissão | Aceita desligado? |
|---|---|---|
| `/ponto/gestao-he/decidir/` — `decidir_he` | Gestão de HE, decisão individual. `autorizar_he`. `app/templates/ponto/gestao_he.html:261-282`, `app/ponto/portas/he.py:194-212` | **Sim.** Busca por PK, sem filtro de situação ou data de demissão. `app/ponto/views.py:535-542` |
| `/ponto/gestao-he/recusar-lote/` — `recusar_he_em_lote` | Botão Dar ciência, geral ou por pessoa. `autorizar_he`. `app/templates/ponto/gestao_he.html:73-86,144-157`, `app/ponto/views.py:554-555` | **Depende.** Itens explícitos aceitam desligado por PK. O fluxo pelo retrato exige que a pessoa conste nele. `app/ponto/views.py:580-623` |
| `/ponto/gestao-he/periodo/autorizar/` — `autorizar_he_periodo` | Autorização por período, precedida de `/ponto/gestao-he/periodo/previa/`. `autorizar_he`. `app/templates/ponto/gestao_he.html:171-184`, `app/ponto/views.py:683-679,735-736` | **Depende.** Seleciona dias do retrato acima do limite cadastrado. Sem a pessoa no retrato, a prévia recusa. `app/ponto/views.py:662-679,713-715` |

A porta individual valida permissão, estado, data, motivo e minutos positivos. Não verifica se o dia antecede a demissão. A recusa explícita em lote chama essa mesma porta. `app/ponto/portas/he.py:194-228,271-285`.

O recálculo do fechamento já admite desligados cuja demissão alcança a janela da competência. `app/ponto/services/fechamento.py:557-572,2384-2410`.

A permissão é global pela ação `rbac_autorizar_he`. A busca individual por PK não acrescenta filtro de empresa visível ao usuário. `app/colaboradores/mixins.py:322-349`, `app/ponto/views.py:535-542`.

**Demais telas examinadas:**

- Espelho de ponto encaminha à Gestão de HE. `app/ponto/views.py:172-186`.
- Central de Ação e Resolver encaminham à Gestão de HE. `app/chamados/views.py:846-866`, `app/chamados/services/resolver.py:206-209`.
- Folha e Relatórios também encaminham à Gestão de HE. `app/folha/portas_retencao.py:67-69`, `app/templates/relatorios/index.html:115`.

### A3. O link de hoje

URL existente, com empresa E, pessoa P e mês/ano da competência:

`/ponto/gestao-he/?empresa=E&mes=1&ano=2027&colab=P&dia=2026-12-27#foco-he`

É o mesmo endereço produzido pelo Espelho. `app/config/urls.py:29`, `app/ponto/views.py:172-186`.

| Situação | Resultado |
|---|---|
| Desligado presente no retrato, com o dia solicitado | Abre a pessoa e focaliza o dia. `app/ponto/services/gestao_he.py:350-352`, `app/templates/ponto/gestao_he.html:261-265` |
| Desligado ausente do retrato, com outras pessoas presentes | Mostra “Nenhum colaborador do retrato casa com esta busca”. `app/templates/ponto/gestao_he.html:328-332` |
| Retrato inexistente | Mostra aviso de ausência de lavratura. `app/templates/ponto/gestao_he.html:42-49` |

Quem possui `ver_folha` pode consultar a Gestão. Os botões de decisão exigem `autorizar_he`. `app/ponto/views.py:927-988`.

**Produção:** 137 dos 138 desligados medidos estavam sem linha no retrato de HE. Isso não comprova ausência de HE nesses desligados. Anexo `x_3_medida_producao.txt:34`, `app/ponto/services/he_pendente_lavrado.py:155-159`.

### A4. Menor mudança necessária

Nenhum link existente garante acesso à decisão de todos os desligados. A escrita individual aceita a pessoa, mas o retrato em lote seleciona exclusivamente `situacao='ativo'`. `app/ponto/views.py:535-542`, `app/ponto/services/he_pendente_lavrado.py:156-159`.

A menor alteração funcional é:

- Incluir os desligados pertinentes à competência no retrato existente. `app/ponto/services/he_pendente_lavrado.py:156-161`.
- Limitar os dias deles à data de demissão, inclusive. Hoje o recorte considera somente os extremos da competência. `app/ponto/services/he_pendente_lavrado.py:76-87`.
- Garantir a atualização do retrato antes do uso do link. A relavra individual exige retrato existente e a próxima lavratura em lote pode retirar novamente a pessoa. `app/ponto/services/he_pendente_lavrado.py:287-310,330-346`.

Isso exige aval de Ronald para tocar `ponto/`, expressamente proibido pelo corte atual. A decisão continua pela porta existente. `app/docs/CORTES.md:2215`, `app/ponto/portas/he.py:178-250`.

## B — Lista de participação com TXT idêntico

### B1. Comportamento atual

Uma pessoa pode entrar na seleção e contribuir com zero linhas. O montador devolve separadamente os IDs selecionados e as linhas do arquivo. `app/folha/export.py:828-859`.

| Caminho | Quando os bytes são iguais |
|---|---|
| Tela `gerar_dominio_txt` | **Grava novo registro.** Não compara o hash anterior antes de registrar. O registro mais recente torna-se vigente. `app/folha/views.py:333-357`, `app/folha/models.py:164-167,204-218` |
| Comando `regerar_txt_dominio --aplicar` | **Encerra para aquela empresa.** Se o hash coincide, executa `continue`. Conserva o registro anterior e não grava novo registro no banco. `app/folha/management/commands/regerar_txt_dominio.py:111-129` |

O contrato inclui na lista quem entrou na seleção, inclusive quem produziu zero linhas. Anexo `x_1_contrato_aprovado.md:78`.

### B2. Dois casos

Exemplos hipotéticos. Competência 01/2027, janela 21/12/2026–20/01/2027, data de início satisfeita, sem marca externa de paga, lista conhecida e outras pessoas produzindo linhas. Fundamentos da simulação: `app/folha/export.py:981-1000`, `app/docs/CORTES.md:2216-2217`.

**Caso 1 — Pessoa que entrou depois**

- 10/01: mensal gerado sem P.
- 12/01: P passa a integrar a seleção, com zero linhas.
- 13/01: regeneração produz bytes idênticos.
- 15/01: P é desligada.

| Tratamento da regeneração | Resposta da trava |
|---|---|
| Conservar o registro e a lista de 10/01 | P está fora do vigente. Pode gerar rescisão se houver eventos. |
| Gravar nova versão com a lista de 13/01 | P consta do vigente. Recusa a rescisão até nova regeneração que a exclua ou acerto no Domínio. |

Fundamento: `app/docs/CORTES.md:2216-2217`.

**Caso 2 — Pessoa que saiu depois**

- 10/01: mensal gerado incluindo P, com zero linhas dela.
- 12/01: P é desligada e deixa a seleção.
- 13/01: regeneração produz bytes idênticos.

| Tratamento da regeneração | Resposta da trava |
|---|---|
| Conservar o registro e a lista de 10/01 | P continua no vigente. Recusa. O comando idêntico não consegue liberar a rescisão. |
| Gravar nova versão com a lista de 13/01 | P consta somente do mensal substituído. Gera com confirmação e motivo escrito. |

Fundamento: `app/folha/export.py:981-990`, `app/docs/CORTES.md:2216-2217`.

**Risco de pagamento duplicado:** nenhum valor de P foi lançado nesses dois TXT, pela premissa dos exemplos. A importação e o pagamento efetivos no Domínio são [nao verificado].

**Risco de bloquear a rescisão:** existe nos dois casos, conforme a vigência da lista. A tela mensal oferece caminho de regeneração porque cria nova versão mesmo com bytes iguais. `app/folha/views.py:352-357`, `app/docs/CORTES.md:2216`.

### B3. O que as leis respondem

- **L-080:** preserva a identidade pelo cadastro. Não responde à mudança da seleção com bytes idênticos. `app/docs/LEIS.md:109`, `app/docs/CORTES.md:2217`.
- **L-097:** resolve o pagamento da HE sem decisão. Não define a vigência da lista. `app/docs/LEIS.md:117`.
- **L-113:** manda refazer quando o export diverge e conservar a versão anterior. Não resolve a igualdade dos bytes com seleção diferente. `app/docs/LEIS.md:160-161`.
- **DINHEIRO, item 3:** fixa um TXT vigente e preserva os anteriores. Não especifica quando o comando idêntico constitui outra geração. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`.
- **Contrato aprovado:** manda completar a lista faltante do vigente quando o comando retorna arquivo idêntico. Não define o caso de lista já conhecida e seleção diferente. Anexo `x_1_contrato_aprovado.md:85-87`.

**A decisão permanece aberta.** Duas opções para Ronald:

| Opção | Custo |
|---|---|
| Conservar registro e lista quando os bytes coincidem | Preserva o comportamento do comando, mas pode manter barrada uma pessoa já retirada da seleção. |
| Criar nova versão quando a seleção diverge, mesmo com hash igual | Atualiza a participação vigente e preserva a anterior. Muda o comportamento do comando e pode bloquear quem entrou sem produzir linhas. |

Fundamentos: `app/folha/management/commands/regerar_txt_dominio.py:118-129`, `app/docs/CORTES.md:2216-2217`.

Em ambas, a lista anteriormente capturada deve permanecer como evidência daquela geração. `app/docs/CORTES.md:2217`.

## O que ficou [nao verificado]

- Execução das portas de HE com desligados reais e atualização efetiva dos valores lavrados.
- Importação dos TXT e pagamentos no Domínio.
- Frequência em produção de regenerações idênticas com seleção diferente.
- Testes de navegador e banco dos dois cenários propostos. [nao verificado]
- Identidade Git do HEAD da cópia.

## 27/12 05:23 · sessao 112beb7851cf · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO e opus conferir DIFF | onde: bin/relato_afirma_com_prova.py:99

**Entrega do lote 1E:** [r.md](/tmp/tmp.npHj7T0BtL/r.md), com E-1 a E-5, destinos simulados e seis mutantes descritos literalmente.

- Código: 116 linhas de diff, teto 120.
- Testes: 65 linhas de diff, teto 65. [nao verificado]

Os mutantes cobrem omissão da prova, troca da fotografia, omissão da raspagem, omissão do pathspec, interrupção do ESTADO e envio parcial ao gist. [/tmp/tmp.npHj7T0BtL/r.md:20](/tmp/tmp.npHj7T0BtL/r.md:20)

Conferência sintática concluída. RED, mutantes e suíte [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]

## 27/12 05:23 · sessao 061e55a8ba8e · - · - · origem=Ronald (tmux)

- As portas de decisão HTTP encontradas são a individual, a recusa em lote e a autorização por período com prévia. Todas pertencem à Gestão de HE. `app/ponto/urls.py:18-26`.
- Central, Resolver, Folha e Relatórios remetem à Gestão de HE. `app/chamados/views.py:846-866`, `app/chamados/services/resolver.py:54-73,206-209`, `app/folha/portas_retencao.py:67-69`, `app/relatorios/views.py:28-60`.
- O POST individual aceita cadastro desligado e verifica permissão `autorizar_he`, estado, data, motivo e minutos positivos. A condição de corte no desligamento não existe nessa porta. `app/ponto/views.py:529-544`, `app/ponto/portas/he.py:194-228`.
- O lote explícito de recusa também aceita desligado. O lote pelo retrato e a autorização por período dependem de a pessoa constar desse retrato. `app/ponto/views.py:580-623,655-679`, `app/ponto/services/gestao_he.py:428-434`.
- O endereço existente é `/ponto/gestao-he/?empresa=<id>&mes=<mês da competência>&ano=<ano>&colab=<id>&dia=AAAA-MM-DD#foco-he`. `app/config/urls.py:29`, `app/ponto/views.py:172-186`.
- O endereço falha em apresentar a pessoa ausente da foto, cujo universo é limitado a `situacao='ativo'`. A relavra individual pode acrescentar linha, mas a próxima lavratura em lote exclui novamente. `app/ponto/services/he_pendente_lavrado.py:156-183,287-310`, `app/ponto/services/gestao_he.py:258-270,350-352`.
- A menor mudança para garantir o link existente consiste em incluir desligados pertinentes à competência no escritor do retrato e limitar seus dias à demissão, inclusive. `app/ponto/services/he_pendente_lavrado.py:156-161,178-183`. Exige aval para tocar `ponto/`.
- Execução das portas com desligados e resultados posteriores da relavra [nao verificado].

## 27/12 05:22 · sessao ac8dc79cc149 · - · - · origem=Ronald (tmux)

**B1.** A tela grava um novo registro a cada geração bem-sucedida, inclusive com hash idêntico, e torna-o vigente. O comando encerra para aquela empresa, mesmo com `--aplicar`, quando o hash coincide. Ele grava os arquivos locais de comparação, mas não um novo registro no banco. `app/folha/views.py:333-357,372-381`; `app/folha/models.py:164-167,204-218`; `app/folha/management/commands/regerar_txt_dominio.py:80-129`.

O montador devolve separadamente as pessoas selecionadas e as linhas produzidas. Uma pessoa selecionada pode contribuir com zero linhas. `app/folha/export.py:828-859`.

**B2.** Exemplo hipotético, competência 01/2027, geração em 10/01, regeneração em 13/01, demais requisitos satisfeitos e sem pagamento externo.

- Pessoa A entra na seleção dia 12/01, sem linhas, e é desligada dia 15/01. Se mantida a lista original, está fora do vigente e pode gerar sua rescisão se houver eventos. Se registrada nova versão com a seleção atualizada, fica barrada até regeneração que a exclua ou acerto pelo Domínio.
- Pessoa B foi selecionada dia 10/01, sem linhas, e desligada dia 12/01. Mantida a lista original, fica barrada e o comando idêntico não resolve. A geração pela tela pode criar novo vigente sem B. Nesse cenário, B consta somente do arquivo substituído e precisa confirmar e informar motivo.

Fundamento dos dois casos: `app/folha/export.py:54-60,985-990`; `app/docs/CORTES.md:2216-2217`. Não existe duplicação de valor proveniente dos dois TXT idênticos nesses exemplos de zero linhas. Pagamento efetivo ou importação no Domínio [nao verificado].

**B3.** A L-080 preserva identificação pelo cadastro, a L-097 exclui HE sem decisão e a L-113 manda refazer quando o export diverge. Nenhuma determina a vigência quando somente a seleção muda. `app/docs/LEIS.md:109,117,160`. DINHEIRO item 3 e o último aval exigem preservação do histórico, mas não resolvem essa lacuna. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`; `app/docs/CORTES.md:2217`.

Duas opções para decisão do Ronald:

- Preservar o registro e a lista original diante da igualdade dos bytes. Conserva a semântica do comando, mas pode manter bloqueada a pessoa que saiu da seleção.
- Registrar nova versão quando a seleção mudar, mesmo com hash igual, mantendo o registro anterior. Permite atualizar a vigência da participação, mas muda a semântica do comando e pode bloquear quem entrou sem produzir linhas.

`app/folha/management/commands/regerar_txt_dominio.py:118-129`; `app/docs/CORTES.md:2216-2217`.

## 27/12 05:19 · sessao fa572193c359 · FOLHA-GESTAO-ETAPA-2 · leitura · origem=Code

RESUMO: achado | proximo: despachar B1a e resolver as lacunas da fonte antes de B1c | onde: app/ponto/services/dia_pago.py:836

# FOLHA-GESTAO-ETAPA-2 — Parte B, fatia 1

## Ordem dos lotes

| Lote | Entrega | Por que nesta ordem |
|---|---|---|
| B1a | Três tabelas e restrições | Estabelece a identidade e a integridade do acervo. `app/folha/models.py:77-138` |
| B1b | Guarda de quem entrou no mensal | Produz a evidência que sustentará a trava por pessoa. `app/folha/export.py:804-859` |
| B1c | Fonte lavrada e montagem das linhas | Prova o dinheiro individual antes de permitir sua emissão. `app/ponto/services/dia_pago.py:836-914` |
| B1d | Data de início e trava por pessoa | Decide a elegibilidade em todas as versões do mensal. `app/folha/services/competencia_paga.py:23-63` |
| B1e | Escritor do TXT individual e correção | Reúne fonte, trava e persistência numa transação. `app/folha/export.py:601-620` |
| B1f | Gaveta, download e aviso de correção | Publica as respostas dos serviços anteriores. `app/folha/views_rescisao.py:27-111` |
| B1g | Emendas textuais e pétrea | Registra a exceção autorizada, com recibo próprio. `CLAUDE.md:344-357` |

Os três cortes de x_5 constam em `app/docs/CORTES.md:2215-2217`. Prevalece x_1 consolidado. Seleção múltipla e arquivo conjunto pertencem à fatia 2.

**Apetite comum:** uma passada por lote, até 400 linhas de alteração. Acima disso, repartir o lote. Duas voltas de correção no total da fatia 1. Bloqueio na segunda volta encerra a fatia e volta ao Ronald. `app/docs/PROMPTS.md:4421-4424` e x_1.

**Base:** primeiro lote na cópia indicada, `19a9fecc6f318d3b0b0ba12a463810ba95884be0`. Os seguintes recebem o HEAD aceito do anterior. A cópia está acessível, mas não contém `.git`; identidade do HEAD por Git [nao verificado].

## Mapa do TXT mensal atual

### Quem grava

| Caminho | Situação na cópia |
|---|---|
| Tela | `gerar_dominio_txt`, POST, `editar_folha`, transação. `app/folha/views.py:165-174` |
| Trava da tela | `travar_entrega(empresa.pk)` antes da porta. `app/folha/views.py:214-218` |
| Seleção | Apuração em memória, classificação e IDs que entram. `app/folha/views.py:255-265` |
| Montagem | Usa os mesmos itens e fechamentos da classificação. `app/folha/views.py:300-312` |
| Gravação | Valida, forma conteúdo, nome, trilha e chama `ExportacaoDominio.registrar`. `app/folha/views.py:314-357` |
| Comando | `regerar_txt_dominio`, `--aplicar`, ator, motivo, transação e mesma trava. `app/folha/management/commands/regerar_txt_dominio.py:54-75` |
| Comando, fonte | Monta pelo gravado e calcula o hash. `app/folha/management/commands/regerar_txt_dominio.py:90-103` |
| Comando, gravação | Se idêntico, encerra. Se divergente e autorizado, registra e invalida o anterior. `app/folha/management/commands/regerar_txt_dominio.py:111-129` |
| Escritor comum | `ExportacaoDominio.registrar`. A invalidação tem porta própria. `app/folha/models.py:173-218` |
| Selo do escritor | `app/core/portas.py:504-517` |

### Quem lê cada campo

| Campos do mensal | Leitores |
|---|---|
| Empresa, mês, ano, data, PK | Vigência, K6, K10 e comando. `app/folha/models.py:151-167,233-259`, `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-63` |
| Conteúdo, nome | Download TXT/PDF e histórico. `app/folha/views.py:656-671,949-967`, `app/folha/pdf_export.py:198-218` |
| Hash, conteúdo, total de linhas | Vigia, comparação e regeneração. `app/folha/services/vigia_txt.py:200-258,300-321`, `app/folha/export.py:769-791` |
| Autor, data, nome, quantidade, reexportação, hash | Histórico e histórico da Gestão. `app/folha/services/exportacoes.py:13-24`, `app/templates/folha/historico_exportacoes.html:17-30`, `app/folha/views_gestao.py:206-209`, `app/templates/folha/_gestao_historico.html:16-22` |
| Invalidação, motivo, substituição | K6, regeneração e Haiku Export. `app/folha/export.py:694-708`, `app/folha/haiku_export.py:38-107` |
| Matrícula contida no TXT | Preservação de quem foi entregue na classificação mensal perante HE pendente. `app/folha/export.py:1119-1134` |
| Entrega e pagamento derivados | Guarda da célula, marco do fechamento e K9. `app/folha/export.py:711-742`, `app/ponto/services/fechamento.py:1905-1937` |

**Trava existente:** `travar_entrega` toma a linha de Empresa com `select_for_update(no_key=True)`, dentro de `atomic`, antes da trava da pessoa. A marcação e a desmarcação de paga usam a mesma porta. `app/folha/export.py:601-620,652-667`, `app/folha/services/competencia_paga.py:93-137`.

## LOTE B1a

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1a  
APETITE: esquema e integridade do banco.

ARQUIVOS: `app/folha/models.py:105`, migration nova em `app/folha/migrations/`, teste novo de esquema. Precedente `app/folha/migrations/0014_competenciapagaforadosistema.py:7-39`.

leitores:
- Vigência mensal, `app/folha/models.py:233-259`.
- K6 e K10, `app/folha/export.py:670-708`, `app/folha/services/competencia_paga.py:23-63`.

escritores:
- Registro e invalidação mensal, `app/folha/models.py:173-218`.
- Escritores de rescisão a serem ligados no B1e.

decisoes:
- H1. Uma migration de `folha/` reúne as três tabelas autorizadas em `app/docs/CORTES.md:2215-2217`.
- H2. Participação mensal guarda FK do arquivo, FK da pessoa, código e empresa utilizados. Restrição única por arquivo e pessoa.
- H3. Distinguir lista ausente, lista capturada na geração e lista acrescentada posteriormente pelo comando. Ausência de filhos sozinha não comprova ausência de participação.
- H4. Arquivo rescisório guarda conteúdo, nome, autor, data e total de linhas. Participação rescisória guarda arquivo, pessoa, episódio de desligamento, competência, código utilizado, HE excluída por dia, motivo e substituição.
- H5. O banco recusa duas participações vigentes para a mesma pessoa e desligamento por restrição única condicional. FKs preservam a identidade e o histórico. Referência de implementação em `app/folha/models.py:77-99`.
- H6. Não preencher participantes de mensais antigos. A migration não altera conteúdo, hash ou vigência dos registros existentes.

RED na BASE:
- `test_esquema_tres_tabelas`: as três estruturas ainda não existem.
- `test_banco_recusa_duas_rescisoes_vigentes`: falta a restrição física.
- `test_banco_recusa_participante_mensal_repetido`: falta a restrição física.
- `test_lista_ausente_difere_da_lista_completa`: falta representação dos estados.

GUARDA: `test_migration_preserva_acervo_mensal`, com registros anteriores à migration, compara todos os campos originais e K6/K10 antes e depois.

perguntas de lei: 0

DEFEITOS A PLANTAR: retirar a unicidade parcial, retirar a unicidade mensal, trocar FK por código Domínio, confundir ausência de lista com lista completa.

PROIBIDO: backfill por código, apagar histórico, alterar `ponto/`, executar migration em produção. `app/docs/CORTES.md:2217`, `CLAUDE.md:194-196`.

ENTREGA: esquema, RED/VERDE, recusas efetivas do banco, demonstração da reversibilidade e prova do acervo preservado. [nao verificado]

## LOTE B1b

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1b  
APETITE: ligar os dois escritores mensais à guarda.

ARQUIVOS: `app/folha/models.py`, `app/folha/export.py`, `app/folha/views.py`, `app/folha/management/commands/regerar_txt_dominio.py`, selo de escritor e testes específicos.

leitores:
- Seleção do mensal, `app/folha/export.py:804-859`.
- Tela, `app/folha/views.py:255-265,300-312`.
- Comando, `app/folha/management/commands/regerar_txt_dominio.py:90-129`.

escritores:
- `ExportacaoDomino.registrar`, nome correto da classe na base `ExportacaoDominio`, `app/folha/models.py:204-218`.
- Tela e comando, `app/folha/views.py:354-357`, `app/folha/management/commands/regerar_txt_dominio.py:123-129`.

decisoes:
- H1. Um escritor comum da lista, na mesma transação da gravação mensal. Reaproveitar os IDs que o montador já devolve.
- H2. Fotografar código e empresa dos mesmos objetos utilizados na montagem. Nenhuma segunda classificação.
- H3. Guardar quem entrou mesmo quando aquela pessoa produziu zero linhas.
- H4. No comando idêntico com `--aplicar`, preencher a lista faltante do vigente. Preservar PK, data, nome, conteúdo e hash.
- H5. Preservar a origem tardia da lista para que os ausentes nela continuem com a incerteza histórica prevista em x_1.
- H6. Comando de leitura, recusa da porta ou falha de layout não grava participação.
- H7. Manter a trava existente e a ordem dos objetos da montagem. `app/folha/export.py:601-620,804-859`.

RED na BASE do lote:
- `test_tela_guarda_todos_que_entram_inclusive_zero_linhas`.
- `test_comando_guarda_mesma_selecao`.
- `test_comando_identico_completa_lista_legada`.
- `test_falha_da_lista_desfaz_registro_do_arquivo`.

Todos caem pela ausência da guarda nos caminhos reais.

GUARDA: `test_mensal_byte_a_byte_antes_depois` executado na base original e depois de B1a/B1b, pela tela e pelo comando. Mesmos cadastros, batidas, relógio e competência. Comparar IDs selecionados, motivos de exclusão, decisão da porta, linhas ordenadas, CRLF, nome, hash SHA-256 e carimbo de aprovação. `app/folha/export.py:553-581`, `app/folha/views.py:255-357`.

perguntas de lei: 0

DEFEITOS A PLANTAR: guardar somente matrículas das linhas, excluir pessoa sem evento, omitir o comando idêntico, gravar fora de `atomic`, alterar um terminador CRLF.

PROIBIDO: mudar `classificar_export`, quem entra, porta, fonte de cálculo mensal ou código do cadastro. `app/docs/CORTES.md:2217`.

ENTREGA: prova pré/pós da igualdade do mensal e os quatro REDs verdes pelos dois caminhos reais.

## LOTE B1c

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1c  
APETITE: fonte individual e montagem, sem gravação de arquivo.

ARQUIVOS: `app/folha/services/rescisao.py`, `app/folha/export.py`, testes específicos. Despacho condicionado à resolução da cobertura lavrada indicada no fim.

leitores:
- Recorte, `app/folha/services/rescisao.py:12-16`.
- Leitor da gaveta, `app/relatorios/cartao_pela_celula.py:326-378`.
- Soma e linhas diárias, `app/ponto/services/dia_pago.py:836-940`.
- Rubricas, `app/folha/export.py:388-474`.
- Faltas decididas, `app/folha/export.py:169-185`.

escritores:
- Nenhum escritor de dinheiro novo. A lavratura existente continua autoridade pela L-095, `app/docs/LEIS.md:115`.

decisoes:
- H1. Do início da competência da empresa ao desligamento inclusive, pela janela existente. L-026, `app/docs/LEIS.md:77`.
- H2. Ler lavratura diária. Comprovar cobertura antes de emitir, inclusive quando há alguns dias lavrados e outros ausentes.
- H3. Adaptar as somas ao insumo do montador existente, em memória. Reutilizar `montar_linhas_export`, rubricas, integração e validador.
- H4. Faltas usam `datas_falta_janela` até a demissão. Dia sem batida permanece informativo. `app/folha/export.py:169-185,1372-1374`.
- H5. Arredondar as parcelas da competência como o mensal, antes da composição da rubrica 8069 pela função `rubrica_atraso_parcial`. `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-417`.
- H6. A jornada iniciada na demissão conserva a saída na madrugada seguinte. L-085, `app/docs/LEIS.md:119`.
- H7. Código ausente ou não numérico recebe o motivo correspondente do mensal. Código de largura inválida é recusado pelo layout. `app/colaboradores/services/cadastro.py:53-60`, `app/folha/export.py:266-309,991-1001`.
- H8. Sem evento a lançar, recusar arquivo vazio. Reflexo de DSR e baixa do banco permanecem no Domínio. `app/folha/views.py:314-332`, `app/folha/export.py:466-474`.

RED na BASE:
- `test_rescisao_le_lavrado_ate_demissao`.
- `test_rescisao_recusa_buraco_diario`.
- `test_8069_arredonda_partes_como_mensal`.
- `test_faltas_param_na_demissao`.
- `test_rescisao_codigo_invalido_e_sem_evento`.

A base dispõe da fonte e do montador mensal, mas ainda não da emissão individual recortada.

perguntas de lei: 0

DEFEITOS A PLANTAR: ler fechamento gravado, incluir ajuste mensal, arredondar somente depois da soma, incluir dia posterior, converter dia sem batida em falta, emitir arquivo vazio.

PROIBIDO: recalcular dinheiro, tocar `ponto/`, regravar competência 10, criar montador paralelo ou mudar rubrica mensal. L-002 e L-095, `app/docs/LEIS.md:60,115`.

ENTREGA: valor esperado pela regra em cada caso, igualdade da rubrica 8069 e repetição da guarda mensal de B1b.

## LOTE B1d

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1d  
APETITE: cadastro da vigência de início e veredito individual. Despacho após resolver o encaixe da data no esquema.

ARQUIVOS: `app/folha/services/rescisao.py`, cadastro de empresa e respectivos testes. Superfícies existentes em `app/colaboradores/models.py:40-46`, `app/colaboradores/views.py:597-662`, `app/templates/colaboradores/empresa_form.html:54`.

leitores:
- K2, K4, K6, K9 e K10, `app/core/juizes.py:180-189,339-367`.
- Marca externa, `app/folha/services/competencia_paga.py:46-63`.
- Histórico de vínculo, `app/colaboradores/models.py:548-589`.
- Cadastro da empresa, `app/core/configuracao_efeito.py:183-239`.

escritores:
- Cadastro da empresa pela porta `app/colaboradores/services/estrutura.py:15-26`.
- Marca externa pelas portas existentes, `app/folha/services/competencia_paga.py:93-137`.
- Guarda mensal de B1b.

decisoes:
- H1. Uma função em `app/folha/services/rescisao.py` responde à participação da pessoa em TXT mensal daquela competência, por PK, transversalmente às empresas.
- H2. Essa função consulta o K6 para reconhecer vigência e reúne participação vigente, participação antiga, incerteza legada e ausência comprovada.
- H3. Data de início por empresa; ausente ou demissão anterior recusa antes das demais regras. Vale também na consulta da competência anterior.
- H4. Marca externa ativa da empresa e competência é lida diretamente do cadastro. O K10 preserva sua preferência pela fonte TXT.
- H5. Participação vigente recusa. Participação exclusivamente antiga ou arquivo sem lista exige confirmação e motivo escrito individual.
- H6. Transferência formal registrada na competência acrescenta a incerteza prevista no contrato. Edição posterior de código ou empresa jamais apaga participação conhecida. `app/colaboradores/views.py:1553-1584,1632-1652`.
- H7. Competência anterior mantém destino mensal pela H12. Na gaveta, informar o arquivo vigente quando a participação já existe. `app/folha/export.py:981-990`.
- H8. Correção exige episódio anterior da própria pessoa. Marca de paga externa não bloqueia correção, mas participação no mensal vigente bloqueia.

**Juiz único:** K2 responde elegibilidade mensal; K4, tranca; K6, entrega vigente por empresa; K9, fechamento para célula; K10, pagamento registrado por empresa. Nenhum responde participação histórica por cadastro da pessoa. `app/core/juizes.py:339-367`. A função nova compõe essas autoridades dentro do serviço rescisório. Não registrar juiz novo em `core/juizes.py`, cujo corte literal é exigido por `CLAUDE.md:74-76`.

RED na BASE: os testes de trava por pessoa, arquivo antigo, transferência, marca externa, data de início e competência anterior da matriz abaixo. Caem pela inexistência do veredito individual. [nao verificado]

perguntas de lei: 0

DEFEITOS A PLANTAR: usar matrícula como chave, consultar só a empresa atual, tratar mensal antigo como ausência comprovada, usar K10 booleano como recusa geral, inverter a precedência da data de início.

PROIBIDO: juiz novo de competência paga, alterar K10, criar marca para bloquear 10/11, reclassificar o mensal. `app/docs/CORTES.md:2216-2217`.

ENTREGA: uma resposta individual por situação, compartilhada por leitura e emissão.

## LOTE B1e

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1e  
APETITE: escritor rescisório, idempotência e concorrência.

ARQUIVOS: `app/folha/services/rescisao.py`, `app/folha/models.py`, `app/core/portas.py:504-517`, testes transacionais. 

leitores:
- Fonte de B1c e veredito de B1d.
- Decisões de HE, `app/ponto/services/gestao_he.py:69-107`.
- Pendências por dia e minutos, `app/folha/porta_export.py:160-205`.
- Histórico do desligamento efetivo, `app/colaboradores/services/desligamento.py:191-205,230-232,260-266`.

escritores:
- Um escritor do arquivo e da participação rescisória em `folha/`.
- Escritor mensal de B1b permanece próprio.
- Trava existente da pessoa, `app/chamados/models.py:3238-3248`.

decisoes:
- H1. Identificar o episódio efetivo, distinguindo agendamento, reativação e novo desligamento.
- H2. Abrir uma transação, tomar `travar_entrega` das empresas consultadas em ordem de PK, depois a trava da pessoa. Reler permissão, cadastro, participação mensal, marca de paga, fonte e versão rescisória dentro dela. `app/folha/export.py:601-620,652-667`.
- H3. A consulta transversal inclui acervo de empresas antigas. O filtro de empresas visíveis serve à UI. `app/colaboradores/queries.py:78-87`.
- H4. Primeira emissão grava arquivo e participação juntos. HE sem decisão fica fora do pagamento, com dias e minutos registrados. L-097, `app/docs/LEIS.md:117`.
- H5. Nova solicitação sem alteração devolve a cópia guardada. Correção exige motivo, gera a pessoa inteira, conserva o anterior e substitui a participação do mesmo desligamento.
- H6. A substituição deve respeitar a unicidade condicional também durante a escrita. Qualquer falha desfaz conjuntamente novo arquivo, participação e alteração da vigência anterior.
- H7. Dois cliques simultâneos: uma emissão vigente, segundo clique devolve a mesma cópia. Duas correções simultâneas não criam dois vigentes.
- H8. Mensal vence a trava: rescisão relê a lista e recusa quando a pessoa consta. Rescisão vence: mensal mantém a H12 e sua seleção atual. Marca externa vence: primeira emissão recusa.
- H9. Permissão `editar_folha` e escopo da pessoa em cada ato. `app/colaboradores/mixins.py:238-265,322-349`.

RED na BASE do lote: `test_duplo_clique_um_vigente`, `test_corrige_so_o_mesmo_desligamento`, `test_mensal_concorrente_vence`, `test_marca_paga_concorrente_vence`, `test_correcao_falha_desfaz_tudo`.

Usar conexões independentes e sincronização determinística. Precedente de teste de concorrência em `app/folha/tests/test_he_retem_so_o_colab.py:426`.

perguntas de lei: 0

DEFEITOS A PLANTAR: retirar trava de outra empresa, ler veredito só antes da transação, trocar ordem de locks, gravar arquivo fora da transação, substituir por pessoa sem episódio, emitir somente diferença.

PROIBIDO: segunda trava de entrega, segunda autoridade de dinheiro, emissão rescisória em `ExportacaoDominio`, modificar seleção mensal.

ENTREGA: arquivo individual baixável pelo serviço, histórico íntegro, recusas do banco e provas de concorrência.

## LOTE B1f

PAPEL: construir  
OBRA: FOLHA-GESTAO-ETAPA-2, fatia B1, lote B1f  
APETITE: gaveta, emissão, cópia e aviso de correção.

ARQUIVOS: `app/folha/views_rescisao.py`, `app/folha/urls.py`, `app/folha/services/rescisao.py`, `app/templates/folha/_rescisao_posicao.html`, `_rescisao_lista.html`, testes de tela.

leitores:
- Gaveta e posição, `app/folha/views_rescisao.py:27-57`.
- Busca inclusive de reativados, `app/folha/services/rescisao.py:19-32`.
- Lista, `app/folha/services/rescisao.py:47-51`.
- Link existente de HE, `app/ponto/views.py:172-186`.
- Decisão vigente de HE, `app/ponto/services/gestao_he.py:69-107`.

escritores:
- Serviço de B1e, por POST.
- Porta de decisão de HE existente, `app/ponto/views.py:508-555`.

decisoes:
- H1. Exibir motivos, arquivo mensal vigente identificado e, exclusivamente nesta gaveta, nome e data de mensal antigo, sem acesso ao conteúdo antigo.
- H2. Mostrar identificação explícita da incerteza. Confirmação e motivo escrito são por pessoa.
- H3. Antes de gerar, mostrar dias e minutos de HE sem decisão pelo leitor existente. O link precisa permitir encontrar e decidir o dia.
- H4. HE posteriormente autorizada marca a pessoa como necessitando correção na lista. Preservar a referência dos dias excluídos na emissão.
- H5. Cópia rescisória existente disponível a quem vê a folha e tem acesso à pessoa. Gerar e corrigir exigem `editar_folha`.
- H6. Corr

[truncado em 20000 de 32805 caracteres]

## 27/12 05:15 · sessao 614a3768ba6b · - · - · origem=Ronald (tmux)

**Mapa mensal conferido na cópia.**

- Tela: atomic e permissão em `app/folha/views.py:165-174`; trava e porta em `214-218`; classificação e objetos em `255-265`; montador em `300-312`; conteúdo, validação e nome em `314-339`; escritor em `345-357`.
- Comando: atomic e trava em `app/folha/management/commands/regerar_txt_dominio.py:54-75`; montagem gravada e hash em `90-103`; retorno antecipado quando idêntico em `111-120`; escritor e invalidação em `123-129`.
- Escritor comum: `app/folha/models.py:204-218`. Invalidação em `173-201`. `app/core/portas.py:504-517` restringe os escritores.
- Montador retorna a seleção de pessoas independentemente da quantidade de linhas emitidas, conforme `app/folha/export.py:804-859`. Guardar essa seleção com o cadastro e fotografia do código e empresa empregados.
- O caso de regeneração idêntica exige preservar a informação de que o arquivo foi originalmente emitido sem lista. Acrescentar sua lista agora não transforma a ausência de determinada pessoa em prova histórica.

**Autoridades relacionadas.**

- K6 verifica entrega da tripla e exclui vigente invalidado. `app/folha/export.py:670-708`.
- K9 considera K6 e holerite publicado. `app/folha/export.py:711-742`.
- K10 considera K6 ou marca ativa, privilegiando a primeira fonte. `app/folha/services/competencia_paga.py:23-63`.
- A classificação mensal extrai matrículas do conteúdo somente para preservar a entrega diante da HE pendente. `app/folha/export.py:1119-1134`.
- A nova consulta de pertencimento individual deve morar em serviço de `folha/`, reutilizando K6 para determinar quais mensais valem. Alterar o registro de juízes requer corte literal. `CLAUDE.md:74-76`.

**Concorrência.**

`app/folha/export.py:601-620` tem a trava de Empresa comum ao mensal, ao comando e à marca externa (`app/folha/services/competencia_paga.py:93-132`). A rescisão deve tomá-la para todas as empresas pertinentes, ordenadas por PK, antes da trava de pessoa existente em `app/colaboradores/services/colaborador.py:72-81`. O universo interno não deve ser limitado ao filtro de UI, conforme `app/colaboradores/queries.py:78-87`.

**Migration.**

O contrato exige as três tabelas numa migration de folha. A data inicial pertence à Empresa de outro app, `app/colaboradores/models.py:40-46`, cujo precedente de campo está em `app/colaboradores/migrations/0030_empresa_dia_inicio_competencia.py:6-17`. Se uma única migration incluir obrigatoriamente também esse campo, a estratégia cross-app permanece [nao verificado].

Nenhum arquivo alterado.

_7383 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
