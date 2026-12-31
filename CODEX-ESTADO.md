# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 15:20** · publicado em **31/12/2026 15:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 15:20 · sessao a50407903253 · SENHA-ERRADA-MEDE-O-LIMITE · leitura · origem=Code

RESUMO: [nao verificado] | estimativa [nao verificado]/180 e [nao verificado]/250 | proximo: conferir instrumentação e retenção em revisão defensiva | onde: app/api/login_helpers.py:130 (anexo)

O dado fornecido sustenta a necessidade de medição por conta. Uma rede compartilhada apresentou 29 recusas diárias e até dez pessoas distintas. O impacto individual de um limite permanece [nao verificado]. (Anexos x_1 e x_2.)

A fatia 1 está autorizada exclusivamente para medição durante 30 dias. (Anexo x_3.)

**Dossiê incompleto.** A árvore atual não foi conferida. O censo integral dos caminhos de autenticação, as exclusões, a estimativa por arquivo e a concorrência entre obras permanecem [nao verificado].

PERGUNTAS DE LEI: [nao verificado]

## 31/12 15:19 · sessao 1c68a12d93dc · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: seguir a fila sem esperar 05/01 | onde: .claude/skills/paradas-e-avais/SKILL.md:14

- A retirada da espera por cota respeita a regra viva. O corte Ronald vale nos seus limites (CLAUDE.md:214).
- As quatro condições da VEZ e a reserva da vaga do motor permanecem (app/docs/CORTES.md:4691).
- A leitura prévia do item (2.2), o rito, o teto, o Proibido e o Pronto permanecem (app/docs/CORTES.md:4684-4696).
- A P4 continua fechada e o ponto cego permanece destinado ao ESMERIL-V2 (app/docs/CORTES.md:1836,4685,4689).
- O Haiku conserva sua própria espera e precedência condicional (app/docs/CORTES.md:4719).

Observações

1. A cópia ainda contém a data antiga nos três registros. A atualização indicada pela sessão está [nao verificado] (app/docs/CORTES.md:647, app/docs/LEIS.md:899, app/docs/BACKLOG.md:2434).
2. O cumprimento atual das quatro condições e a disponibilidade da vaga estão [nao verificado].

A execução proposta respeita o escopo da emenda fornecida e do aval anterior (app/docs/CORTES.md:4689-4696).

## 31/12 15:17 · sessao 4b90b36668f6 · SDF-CADASTRO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes | onde: app/ponto/management/commands/gerar_celulas.py:132

- **S-1:** marca SDF gravada independentemente de `trabalha`. `app/ponto/management/commands/gerar_celulas.py:132`
- **S-2:** teste renomeado para `test_dna_em_todo_dia_marcado`, exigindo `sdf=True` na folga. `app/escala/tests/test_sdf_cadastro.py:55,66`
- **S-3:** seis resultados preservados em 18 subcasos, com trabalho em 12/12, folga em 13/12 e intermitente em 12/12. `app/ponto/tests/test_v3_intrajornada_julgada.py:52-74`

**Contagem verificada pelo Git**

| Arquivo | Entram | Saem |
|---|---:|---:|
| gerar_celulas.py | 1 | 1 |
| test_sdf_cadastro.py | 2 | 2 |
| test_v3_intrajornada_julgada.py | 23 | 23 |
| **Total** | **26** | **26** |

**Mutantes para o RED-CERTO**

Na linha 132, substituir o trecho literal:

```python
if getattr(te, 'intervalo_pago_na_parcela_sdf', False):
```

1. `if trabalha is True and getattr(te, 'intervalo_pago_na_parcela_sdf', False):` — deve derrubar o teste da folga (`test_sdf_cadastro.py:66`) e o da indenização intermitente (`test_v3_intrajornada_julgada.py:69`). [nao verificado]
2. `if True:` — deve derrubar a igualdade do DNA desmarcado (`test_sdf_cadastro.py:63`).

Diff entregue na cópia, sem commit. Suíte, RED e mutantes [nao verificado], reservados ao Code. Usei o anexo fornecido porque `x_1_laco.md` não estava disponível na cópia. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 15:17 · sessao 511a53a72e11 · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: registrar conferencia e fechar dossie da fatia 1 | onde: app/docs/CORTES.md:3776

**Não falta outra palavra do Ronald para a fatia 1.** A resposta literal corresponde à autorização pedida no aviso, inclusive quanto aos 30 dias e ao teto de 180/250/1. x_1_aval.txt:1 e x_2_o_aviso_respondido.txt:1 (raspados).

A fatia 2 continua dependendo de novo aval. CLAUDE.md:31–32.

O rito proposto é compatível com a mão única exigida pela migration. CLAUDE.md:175–178; .claude/skills/codex-e-agentes/SKILL.md:24–33.

**Observações para a sessão:**

1. A entrada pelo código ou alias já existe na cópia. O censo precisa incluir também o `/admin/`. app/core/signals.py:101–125; app/docs/CORTES.md:3935.
2. Preservar as exclusões do contador, o sigilo e a ausência de novas recusas. x_3_contrato.md:38–48 (raspado).
3. Cumprir o expurgo de 30 dias respeitando a proibição de cron novo pelo construtor Codex. .claude/skills/codex-e-agentes/SKILL.md:42.
4. A suíte inteira deve estar verde antes do opus final. .claude/skills/cura-e-selos/SKILL.md:50–51.
5. A janela obrigatória de autenticação por horário foi retirada em 06/12. bin/deploy.sh:127–130.
6. O pouso efetivo das contas em 30/12 é [nao verificado]. A resolução dos aliases consta no código da cópia. app/core/signals.py:101–125.
7. Os arquivos dos anexos e o registro de 31/12 na árvore estão [nao verificado]. O aval de origem foi localizado em app/docs/CORTES.md:3330,3776.

**Pode seguir com a fatia 1**, registrando a conferência pelo rito vigente. bin/disjuntor.py:3395–3414.

## 31/12 15:17 · sessao b8b7f5b76db2 · SENHA-ERRADA-MEDE-O-LIMITE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar aval e fechar dossiê da fatia 1 | onde: app/docs/BACKLOG.md:2960

**Não falta outra palavra do Ronald para a fatia 1.** A resposta autoriza exatamente a medição por conta durante 30 dias, no teto de 180/250/1. x_1_aval.txt:1; x_2_o_aviso_respondido.txt:1.

A fatia 2 continua dependente de novo aval. x_2_o_aviso_respondido.txt:1.

A espera das contas está documentalmente satisfeita desde 30/12, às 13:14. app/docs/BACKLOG.md:2959. Produção efetiva [nao verificado].

**Observações:**

1. Registrar a resposta de 31/12, cuja inclusão no CORTES.md está [nao verificado].
2. O censo deve abranger site, APIs e `/admin/`, considerando código e alias da mesma conta. app/core/views.py:58; app/api/views_core.py:204; app/api/views.py:225; app/core/admin.py:144; app/core/signals.py:100.
3. Preservar no brief todas as exclusões, o sigilo, o escritor único e as perguntas da entrada de obra. x_3_contrato.md:38–48; CLAUDE.md:263–283.
4. A suíte inteira da cópia deve estar verde antes do opus final, com APROVA-DIFF correspondente à migration. .claude/skills/cura-e-selos/SKILL.md:50–55; .claude/skills/codex-e-agentes/SKILL.md:28–31.
5. A janela de autenticação por horário foi retirada em 06/12. Conferi-la é compatível com o rito vigente. bin/deploy.sh:127–130.

O merge e o deploy no mesmo ato seguem a L-107. app/docs/LEIS.md:135.

Pode seguir a fatia 1 dentro do aval recebido.

## 31/12 15:17 · sessao 4bfcc4c090b9 · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval e fechar dossie | onde: app/docs/BACKLOG.md:2954

A resposta contém exatamente a autorização que faltava. Pode construir, sem outra palavra do Ronald. (x_1_aval.txt:1; app/docs/BACKLOG.md:2954)

O ato administrativo, o recálculo, o Desfazer e o encaixe na RESOLVER-F1 respeitam o corte de origem. (app/docs/CORTES.md:3750; app/docs/BACKLOG.md:2599)

**Observações para o brief**

1. Preservar todas as condições de elegibilidade, inclusive a tolerância de 10 minutos e o ensaio dos dias vizinhos. (app/docs/LEIS.md:80; x_2, fornecido no prompt)
2. A invalidação deve identificar o par confirmado pelo admin. Já existem outras batidas gravadas com `is_intervalo`. (app/ponto/services/veredito_celula.py:619)
3. Usar a competência do fato, consultar K10 sob trava e manter as guardas existentes, inclusive no Desfazer. (app/ponto/services/fechamento.py:2015; app/folha/services/competencia_paga.py:23-63)
4. A suíte inteira da obra deve estar verde antes do opus final. (.claude/skills/cura-e-selos/SKILL.md:51)
5. A prova de dinheiro igual sem clique deve abranger a frota. Se houver alteração de conta no pouso, aplica-se POUSO-REGRAVA. (.claude/skills/dinheiro-e-exportacao/SKILL.md:22-35)
6. O aval de 31/12 e os anexos foram fornecidos no prompt, mas não encontrados na cópia. Os números de produção, o estado atual das competências e as provas futuras permanecem [nao verificado].

Nenhuma dessas observações exige novo aval para iniciar a construção. (CLAUDE.md:190-207; .claude/skills/paradas-e-avais/SKILL.md:39-45)

## 31/12 15:17 · sessao e8776f73b891 · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval conferido e fechar dossie | onde: app/docs/BACKLOG.md:2954

**Pode construir.** A frase recebida é exatamente a que o registro da obra exigia. Nenhuma palavra adicional do Ronald é necessária para o escopo aprovado. (x_1_aval.txt:1, raspado; app/docs/BACKLOG.md:2954)

O corte de origem confirma o botão, o Desfazer, o limite de 120 minutos e o encaminhamento ao DP. O campo e o escritor único já existem. (app/docs/CORTES.md:3750; app/ponto/models.py:31; app/ponto/registro_batida.py:337)

**Observações para o brief:**

1. Preservar a exigência de pausa paga, a tolerância de 10 minutos e o ensaio pelo dia da jornada, inclusive à meia-noite. (app/docs/CORTES.md:3750; app/docs/LEIS.md:80; app/ponto/turnos.py:3571)
2. Aplicar o início em 12/2026 pela competência da empresa. Consultar K10 e as guardas existentes também no Desfazer, sob trava. (app/ponto/services/fechamento.py:2015; app/folha/services/competencia_paga.py:23-63)
3. A invalidação posterior do par deve respeitar a competência entregue. Conflito segue ao DP. A batida de chão continua entrando normalmente. (CLAUDE.md:190-193; app/docs/LEIS.md:78)
4. Preservar o juiz do turno e o motor. Nos dias terminados em entrada, deixar a última marca sob a autoridade existente. (app/docs/CORTES.md:3750-3754; app/docs/LEIS.md:158)
5. Estourado o teto, reduzir ao que cabe ou encerrar pela lista ao DP e comunicar Ronald. (CLAUDE.md:277-283)
6. Registrar o recibo do aval conferido. A suíte inteira da cópia precede o opus final, e a árvore que pousa deve ser certificada. (bin/disjuntor.py:3395; .claude/skills/cura-e-selos/SKILL.md:47-52; .claude/skills/raias-e-pouso/SKILL.md:41-45)

**[nao verificado]** Os anexos físicos e o registro do aval de 31/12 não estão disponíveis na cópia. O aval de origem foi localizado em app/docs/CORTES.md:3750.

A medida raspada informa 12 pessoas, 17 dias e 1.040 minutos na competência 12. A estratificação completa e a prova do dinheiro igual ainda estão [nao verificado].

## 31/12 15:14 · sessao fb3e84810551 · UNIFORMES · leitura · origem=Code

RESUMO: cabe | estimativa de 57/70 linhas de produto e 118/120 de teste | proximo: RED depois das obras anteriores | onde: app/colaboradores/views_uniformes.py:43

O aval foi lido pelo texto fornecido. O arquivo `x_1_aval.txt` não está presente na cópia, e ela não contém `.git`. O hash e os números de produção são [nao verificado].

## A. Os motivos

- A lista do celular nasce em `MOTIVOS_PROPRIOS`, que exclui deliberadamente `primeira_entrega`. `meus()` entrega essa lista ao template, que monta os botões. `app/colaboradores/services/uniformes.py:34`, `app/colaboradores/views_uniformes.py:224`, `app/templates/colaboradores/uniformes/meus.html:50`.
- O POST chama `u.pedir(..., proprio=True)`. A porta valida o motivo contra `MOTIVOS_PROPRIOS` e depois contra as opções do modelo, gravando pedido e autor. `app/colaboradores/views_uniformes.py:214`, `app/colaboradores/services/uniformes.py:74-104`.
- Basta acrescentar `('primeira_entrega', 'Ainda não recebi')` no início da lista própria. O valor aceito já existe no modelo, dispensando migration. `app/colaboradores/services/uniformes.py:34`, `app/colaboradores/models.py:1182-1189`.
- Hoje, Meus pedidos usa diretamente `get_motivo_display`. Para primeira entrega, mostrar **Ainda não recebi** em Pedido e Separado. Em Entregue, mostrar somente a situação. Em Recusado, preservar a situação e o motivo visível da recusa. `app/templates/colaboradores/uniformes/meus.html:60-62`.
- Central e Histórico usam `get_motivo_display`, assim como PDF e gaveta. Os quatro já mostram **Primeira entrega** para esse valor. `app/templates/colaboradores/uniformes/lista.html:22`, `app/colaboradores/views_uniformes.py:65`, `app/templates/colaboradores/uniformes/_gaveta.html:3`.
- Os contadores encontrados contam pedidos por estado, independentemente do motivo. Uma contagem específica de primeiras entregas como trocas é [nao verificado]. `app/colaboradores/services/uniformes.py:251-257`, `app/colaboradores/views_uniformes.py:70-74`.
- Os sete motivos inadequados entre nove pedidos são o relato fornecido. Quantos eram efetivamente primeiras entregas é [nao verificado].

## B. Uma pessoa, um bloco

- `ler_pedidos` carrega colaborador, peça, posto, município e passos com seus autores, além dos feriados em lote. O universo aberto contém Pedido e Separado. `app/colaboradores/services/uniformes.py:32`, `:226-245`.
- A ordem atual é posto Exigente primeiro, data de criação crescente e PK crescente como desempate. O Histórico usa a data do último passo em ordem decrescente. `app/colaboradores/services/uniformes.py:247-248`.
- **Ponto de agrupamento:** depois de `cf.aplicar` e do retorno antecipado do PDF, antes de renderizar. Uma passagem pelas linhas ordenadas, com dicionário pela chave `(colaborador_id, posto_id)`, reúne as peças na ordem da primeira ocorrência. `app/colaboradores/views_uniformes.py:43-67`, `:91-102`.
- Preservar `linhas` como lista plana. Entregar adicionalmente os blocos ao template, com nome e posto na primeira linha e `rowspan` correspondente às peças visíveis. O nome abre o primeiro pedido e cada peça, seu próprio pedido. `app/templates/colaboradores/uniformes/lista.html:18-32`.
- Filtrar antes de agrupar garante que uma camisa escondida pelo filtro não deixe a calça sem identificação. Os contadores continuam usando `len(linhas)` e `len(universo)`. `app/core/filtro.py:171-226`, `app/colaboradores/views_uniformes.py:86-90`.
- O servidor já entrega todos os abertos. A paginação Django de 50 existe somente no Histórico. `app/colaboradores/views_uniformes.py:91`.
- A tabela comum pagina automaticamente `.hx-table` dentro de `.hx-table-wrapper`. O tamanho padrão é 50 e a unidade é cada `tr`, que é ocultado pelo índice. `app/static/js/hasner-table.js:287-305`, `:360-365`.
- A busca local usa `#hx-search`, texto da linha e `data-filtered`. A ordenação movimenta linhas individualmente por `th[data-col]`. `app/static/js/hasner-table.js:201-243`. Esses controles não estão definidos na tabela de Uniformes. `app/templates/colaboradores/uniformes/lista.html:15-19`.
- Com `rowspan`, a paginação atual pode esconder a linha que contém o nome e deixar outra peça visível. Vários `tbody` também seriam inadequados, pois a paginação seleciona somente o primeiro. `app/static/js/hasner-table.js:288-305`.
- Não existe opção explícita de desativar a paginação. Acrescentar uma condição para `data-no-pagination` no inicializador e usar o atributo somente nos abertos é suficiente. `app/static/js/hasner-table.js:360-365`.
- **Divergência com a premissa da troca de uma linha por HTMX:** o servidor grava somente o pedido acionado, mas devolve `HX-Redirect`, que recarrega a página inteira e reabre a gaveta. `app/colaboradores/services/uniformes.py:142-168`, `app/colaboradores/views_uniformes.py:117-139`, `app/core/respostas.py:179-192`.
- Reagrupar na recarga resolve o bloco. Separar conserva a peça no universo aberto, Entregar a remove. Sob filtro Pedidos, a peça separada deve desaparecer da seleção. Hoje o redirecionamento descarta esse filtro, ponto a considerar no acerto. `app/colaboradores/services/uniformes.py:32`, `:178-186`, `app/colaboradores/views_uniformes.py:117-120`.

## C. Quem pediu

- A condição exata é `passo.autor_id == colaborador.usuario_id`, aplicada ao passo original `pedido`. A conta de gestão usa nome completo ou username. `app/colaboradores/services/uniformes.py:220-224`, `:243-245`.
- Acrescentar esse indicador à leitura já carregada permite exibir **A própria pessoa** somente nos abertos, sem consulta adicional. `app/colaboradores/services/uniformes.py:228-245`.
- A coluna sai de `p.pedido_por` na lista e no Histórico. O PDF usa o mesmo atributo. A gaveta usa `passo.nome_autor` para cada passo. `app/templates/colaboradores/uniformes/lista.html:23`, `app/colaboradores/views_uniformes.py:65`, `app/templates/colaboradores/uniformes/_gaveta.html:10`.
- Conservar esses nomes nos três últimos atende ao corte anterior que substituiu CPF por nome. `app/docs/CORTES.md:4538`.

## D. O botão

- Vence o seletor `button[type="submit"]`, com padding `6px 14px` e letra `12.5px`. Sua especificidade supera `.hx-btn-sm`, que define `3px 8px` e `11px`. `app/static/css/hasner-ponto.css:377-405`.
- A classe correta já é `.hx-btn-sm`. Acrescentar um seletor restrito a `#uniformes-lista` à declaração existente resolve a precedência com a mesma medida da casa, preservando o formulário de envio. `app/static/css/hasner-ponto.css:405`, `app/templates/colaboradores/uniformes/lista.html:28`.
- O indicador atual é um `div` separado, que ocupa uma linha adicional. O HTMX controla sua opacidade. `app/templates/colaboradores/uniformes/lista.html:27-29`, `app/static/js/htmx-1.9.10.min.js:1`.
- Usar alinhamento flexível e feedback no espaço reservado, com `hx-disabled-elt`, `hx-indicator` e o par de rótulos da casa. `app/static/css/hasner-ponto.css:537-539`, `app/docs/LEIS-UI.md:56-59`.

## E. PDF na faixa

- Acrescentar uma opção `fu.pdf_ativos_url`, ausente por padrão, e incluir `_btn_pdf.html` na faixa quando ela existir, alinhado à direita. `app/templates/core/_filtro_ativos.html:9-29`, `app/templates/core/_btn_pdf.html:44`.
- Usar opção própria dessa faixa porque `fu.pdf_url` já é consumido pelos campos do filtro. `app/templates/core/_filtro_campos.html:148-153`.
- O filtro recalcula a URL do PDF a partir dos campos selecionados. A resposta HTMX atualiza `#fu-ativos` por OOB. Assim o PDF novo acompanha a seleção. `app/colaboradores/views_uniformes.py:68-102`, `app/templates/colaboradores/uniformes/lista.html:7`.
- O PDF recebe todas as linhas filtradas antes da paginação, inclusive no Histórico. `app/colaboradores/views_uniformes.py:60-67`.

Consumidores da faixa comum:

| Tela | Referência |
|---|---|
| Uniformes e Histórico | `app/templates/colaboradores/uniformes/lista.html:10` |
| Tipos de escala | `app/templates/escala/tipos_lista.html:54`, `_tipos_resultado.html:67` |
| Célula do holerite | `app/templates/holerite/_drawer_celula.html:49`, `_celula_parcial.html:10` |
| Retrato da folha | `app/templates/folha/retrato_folha.html:50`, `_retrato_parcial.html:10` |
| Gestão da folha | `app/templates/folha/gestao.html:28`, `_gestao_parcial.html:6` |
| Contas e setores | `app/templates/core/config/contas_setores.html:61`, `_contas_setores_contas.html:38` |

## F. Voltar

- Vincular e Central perguntam `tem_contexto_volta` antes de renderizar `{% voltar %}`. `app/templates/colaboradores/vincular.html:25-27`, `app/templates/chamados/painel_gestao.html:11-12`.
- O componente lê `contexto_volta` ou os parâmetros legados e resolve o destino pela função comum. `app/core/templatetags/nav_extras.py:42-51`, `app/core/respostas.py:38-48`.
- A lista de Uniformes hoje não tem Voltar. Meus pedidos tem retorno próprio ao dashboard. O Histórico tem o atalho Abertos. `app/templates/colaboradores/uniformes/lista.html:4-6`, `meus.html:27`, `app/colaboradores/views_uniformes.py:76-85`.
- A linha da pílula a alterar é `app/colaboradores/services/uniformes.py:257`. Acrescentar a origem do Painel, cujo endereço é `/`. `app/core/urls.py:21`, `app/colaboradores/views.py:2893-2901`.
- Propagar a origem por filtros, pílulas, gavetas e redirecionamentos. O modelo existente está em `app/colaboradores/views.py:121-138`.
- Dois cuidados: `contexto_volta` lê POST pelo corpo, enquanto Uniformes passa extras pela URL, e o atual `{% if extra %}` liga `app=1` sempre que houver qualquer extra. Ambos precisam ser considerados. `app/core/respostas.py:38-48`, `app/templates/colaboradores/uniformes/lista.html:8`.
- O próprio menu ainda está guardado na cópia, conforme teste explícito. Sua disponibilidade em produção é [nao verificado]. `app/colaboradores/tests/test_uniformes.py:350`.

## G. Testes [nao verificado]

Os dois testes autorizados pelo aval que precisam mudar: [nao verificado]

- `test_primeira_entrega_tamanho_e_inativo`, **linha 97**, exige ausência de pedido após submeter primeira entrega. Conservar as recusas por tamanho e situação inválidos. `app/colaboradores/tests/test_uniformes_pessoa.py:94-102`.
- `test_nome_do_autor_na_central`, **linha 66**, exige o nome na célula de autor. Alterar a expectativa para os abertos, conservando as verificações da gaveta e PDF. `app/colaboradores/tests/test_uniformes_pessoa.py:52-73`.

Outras dependências:

- Manter `context['linhas']` plano evita quebrar `app/colaboradores/tests/test_uniformes.py:244`, `:274-275`, `:331`.
- Se o feedback entrar dentro do botão, a busca por `textContent` do smoke móvel terá de acompanhar a mudança. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:20-23`.
- O smoke central exige botão travado e indicador dentro do formulário, além de provar o PDF filtrado. `app/colaboradores/tests/test_smoke_uniformes.py:69`, `:165-169`.

Testes de consultas: [nao verificado]

- Igualdade de consultas para 1 e 500 pedidos e ordem Exigente. `app/colaboradores/tests/test_uniformes.py:253-268`.
- Painel sem direito não consulta Uniformes. `app/colaboradores/tests/test_uniformes.py:316-318`.
- `/api/me/` faz uma consulta COUNT para o número do celular. `app/colaboradores/tests/test_uniformes_pessoa.py:210-225`.
- Aplicador de filtros com zero consultas. `app/core/tests/test_contract_filtro_universal.py:148`.
- Acrescentar prova de consultas constantes da própria view agrupada. Execução dos testes nesta leitura [nao verificado]. [nao verificado]

## H. Quatro contra-exemplos

1. Pessoa pede três peças pela primeira vez. As três gravam `primeira_entrega`, aparecem num bloco e contam três pedidos. `app/colaboradores/models.py:1183`, `app/colaboradores/views_uniformes.py:89`.
2. Pessoa mudou de posto entre dois pedidos. Deve ter dois blocos, pois o posto é o registrado em cada pedido. `app/colaboradores/services/uniformes.py:84-87`, `:102-103`.
3. Pedido mais antigo fica fora do filtro, ou o bloco cruza a posição 50. O primeiro pedido visível leva o nome e nenhuma peça fica órfã. `app/core/filtro.py:190-226`, `app/static/js/hasner-table.js:297-305`.
4. Conta da central com nome igual ao colaborador pediu uma peça. Continua mostrando o nome da conta. Somente a igualdade dos IDs identifica pedido próprio. `app/colaboradores/services/uniformes.py:220-223`.

## I. Teto estimado

| Arquivo de produto | Linhas |
|---|---:|
| `app/colaboradores/services/uniformes.py:34` | 4 |
| `app/colaboradores/views_uniformes.py:43` | 21 |
| `app/templates/colaboradores/uniformes/lista.html:18` | 19 |
| `app/templates/colaboradores/uniformes/meus.html:60` | 3 |
| `app/templates/core/_filtro_ativos.html:29` | 4 |
| `app/static/js/hasner-table.js:363` | 1 |
| `app/static/css/hasner-ponto.css:405` | 5 |
| **Total estimado** | **57/70** |

| Arquivo de teste | Linhas | [nao verificado]
|---|---:|
| `app/colaboradores/tests/test_uniformes_pessoa.py:52` | 14 |
| `app/colaboradores/tests/test_uniformes.py:253` | 32 |
| `app/colaboradores/tests/test_smoke_uniformes.py:107` | 32 |
| `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:49` | 30 |
| `app/core/tests/test_contract_filtro_universal.py:376` | 10 |
| **Total estimado** | **118/120** |

Cabe com margem de 13 linhas de produto e apenas duas de teste. A contagem do diff efetivo é [nao verificado]. [nao verificado]

## J. Obras em voo e rito

- **VINCULAR-UI:** toca `hasner-ponto.css` na peça 1. A gaveta está destinada ao c68. `app/docs/CORTES.md:4647`, `app/docs/BACKLOG.md:3034`.
- **CENTRAL-DE-ACAO-LISTA-F5:** sua peça 2 muda o componente de campos do filtro e a barra. Aguarda a peça 1. `app/docs/CORTES.md:4594-4600`, `app/docs/RELATO.md:31764`.
- **PILULA-UMA-MEDIDA:** as duas fatias constam como já publicadas, com medidas comuns que este acerto deve respeitar. `app/docs/BACKLOG.md:3125`, `app/docs/LEIS-UI.md:203-227`.
- O cruzamento dos diffs das obras em voo é [nao verificado].
- **Mão dupla.** Executei o classificador sobre os doze caminhos estimados, com resultado `mao dupla`. O rito decorre de `bin/mao_unica.py:254-293` e `CLAUDE.md:162-164`.
- A mudança do JavaScript exige smoke nas duas cascas e a conferência do JS próprio. `.claude/skills/front-ui/SKILL.md:14-17`.
- O aval novo emenda expressamente a restrição anterior de primeira entrega exclusivamente pela Central. As leis L5, L6 e L9 permitem o desenho descrito. `app/docs/CORTES.md:4348`, `app/docs/LEIS-UI.md:56-75`, `:95-115`.

PERGUNTAS DE LEI: 0

## 31/12 15:12 · sessao 4f6800cb999e · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão conferir RED-CERTO, hashes e navegador | onde: app/chamados/tests/test_central_filtro.py:39

Construção entregue na cópia, sem commit. Sintaxe Python conferida por AST e `git diff --check HEAD` limpo. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

## Entrega

| Item | Implementação |
|---|---|
| F-1 | Filtro compartilhado com `fu.uma_linha` opcional. `app/templates/core/_filtro_campos.html:26` |
| F-2 | Contexto da Central com os oito campos e IDs originais. `app/chamados/views.py:875` |
| F-3 | Busca independente de formulário e urgências sem emoji. `app/templates/core/_filtro_busca.html:7` |
| F-4 | Etiquetas e botões dentro do quadro. `app/templates/chamados/partials/_acoes_filtro.html:1` |
| F-5 | Altura medida antes de compensar a rolagem. `app/templates/chamados/painel_gestao.html:421` |
| F-6 | Singular e plural centralizados. `app/templates/chamados/painel_gestao.html:206` |
| F-7 | Situacional, com dica preservada. `app/colaboradores/views.py:138`, `app/templates/core/manual.html:108` |
| F-8 | Comunicados com `icon-message`. `app/templates/core/_icone_barra.html:8` |
| F-9 | Contrato renderizado, medidas da casa e retrato atualizado. `app/chamados/tests/test_contract_filtros_painel.py:24` |
| F-10 | Oito recortes, endereços, hashes e provas de navegador escritos. `app/chamados/tests/test_central_filtro.py:39` |
| F-11 | Equipe com duas linhas fixas e seis números visíveis. `app/templates/chamados/painel_gestao.html:133` |

**Decisão de implementação:** `_filtro_praca.html` já existia na base, com consumidores próprios. A extração foi feita em `_filtro_campo_praca.html`, preservando o arquivo existente. `app/templates/core/_filtro_campos.html:32`

## Teto

| Categoria | Linhas que entram | Transferências literais | Contagem final |
|---|---:|---:|---:|
| Produto | 170 | 96 | **74/124** |
| Testes | 188 | 0 | **188/188** | [nao verificado]

Contagem pelo `git diff --numstat HEAD`, complementada pelo numstat dos seis arquivos novos.

## Afirmações dos testes emendados [nao verificado]

| Teste | Antes | Depois | [nao verificado]
|---|---|---|
| Contrato 01 | Existência de `hx-include` | Quatro disparadores renderizados com os oito IDs |
| Contrato 02 | ID existente na fonte | ID presente exatamente uma vez na página |
| Contrato 03 | Placar lê recorte efetivo | Mesma afirmação sobre o JavaScript servido |
| Contrato 04 | Partial Detalhada publica filtros | Respostas reais dos dois modos publicam filtros |
| Contrato 05 | Campo encontrado tem autocomplete desligado | Os oito campos existem e têm autocomplete desligado |

Referência dos cinco testes: `app/chamados/tests/test_contract_filtros_painel.py:28`.

- **Modelo da casa:** padding vertical de 5 px e lateral de 8/10 px passa para altura de 30 px, padding de 4/8 px e pertencimento ao quadro universal. `app/core/tests/test_modelo_da_casa.py:73`
- **Retrato O122 bruto:** `6920/6987` → `6734/6801`. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242`
- **Retrato O122 sem espaços:** `6720/6888` → `6534/6702`. `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:257`

## Nove defeitos para plantar

Mutantes especificados para execução pela sessão. Resultado de cada mutante [nao verificado].

| Nº | Trecho e troca literal | Teste que deve cair | [nao verificado]
|---:|---|---|
| 1 | `_filtro_campos.html:26`, `if fu.uma_linha` → `if fu.uma_linha or not fu.uma_linha` | `test_bytes_dos_consumidores` |
| 2 | `_filtro_campos.html:32`, inverter os includes de Empresa e Praça | `test_linha_tab_foco_e_equipe` |
| 3 | `chamados/views.py:881`, `'nome_praca': 'praca_id'` → `'nome_praca': 'praca'` | `test_recortes_e_enderecos` |
| 4 | `chamados/views.py:882`, retirar `,#f-modo` | `test_01_todo_hx_include_carrega_o_conjunto_completo` |
| 5 | `painel_gestao.html:148`, `hx-target="#lista-chamados"` → `hx-target="#fu-campos"` | `test_linha_tab_foco_e_equipe` |
| 6 | `painel_gestao.html:261`, `p.set(k, fe.dataset[k])` → `p.set(k, k === 'empresa_id' ? document.getElementById('f-empresa').value : fe.dataset[k])` | `test_linha_tab_foco_e_equipe` |
| 7 | `painel_gestao.html:208`, `Number(n) === 1 ? 'pessoa' : 'pessoas'` → `'pessoas'` | `test_linha_tab_foco_e_equipe` |
| 8 | `_icone_barra.html:8`, `href="#icon-message"` → `href="#icon-bell"` | `test_linha_tab_foco_e_equipe` |
| 9 | `painel_gestao.html:135`, `line-height:1.15` → `line-height:1.5` | `test_linha_tab_foco_e_equipe` |

## Pendência de certificação

Os dez hashes foram obtidos do molde da base com contextos representativos dos produtores. A comparação isolada produziu bytes iguais antes e depois. A confirmação pelo Django e pelos contextos efetivamente produzidos pelas oito telas está [nao verificado]. `app/chamados/tests/test_central_filtro.py:16`

**LEI-AKITA:** origem=app/templates/core/_filtro_campos.html, testemunha=montar_contexto_painel, RED=app/chamados/tests/test_central_filtro.py, quem-mais-le=oito consumidores do filtro, Painel Operacional, Vincular e Painel Situacional, juizes novos=0, padrao=Single Source of Truth.

**PERGUNTAS DE LEI: 0**

## 31/12 15:11 · sessao 6e468a9f564c · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: validar Página 2 na sessão | onde: app/chamados/tests/test_smoke_central_limpa.py:124

**A-1** ([linha 124](chamados/tests/test_smoke_central_limpa.py:124))

```javascript
async function ativar(el, segundaLinha = false, alvo = el.closest('.hx-resumo-chamado') || el) { let topo; await esperar('Tela assentada', () => !um('.htmx-settling'));
```

**A-2** ([linha 297](chamados/tests/test_smoke_central_limpa.py:297))

```javascript
await fetch('/hora/?central_pagina=1'); await atualizarListaCentral(); confere(pessoa(f.id) && n(msg)===26, 'Pessoa fica na página original');
```

Diff verificado: 2 inserções, 2 remoções, somente no arquivo autorizado. `git diff --check HEAD` limpo.

**Mutante proposto:** retirar a espera `Tela assentada` da linha 124.

Anexo consultado pelo texto fornecido. RED e resultado do navegador [nao verificado].

## 31/12 15:10 · sessao 7a83e5d38b33 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO | onde: app/ponto/calculador/intrajornada.py:35

**Cura entregue**

- **I-1:** piso zero implica intervalo devido zero. `app/ponto/calculador/intrajornada.py:35`.
- **I-2:** B01 cobre ambas as escalas com cadastro de 60 minutos, preservando os quatro casos existentes. `app/ponto/tests/test_v3_intrajornada_julgada.py:55-57`.

**Teto conferido — `git diff --numstat HEAD`**

| Arquivo | Entram | Saem |
|---|---:|---:|
| `intrajornada.py:35` | 1 | 1 |
| `test_v3_intrajornada_julgada.py:55-57` | 3 | 3 |

Saldo líquido zero.

**Mutantes propostos para a linha 35**

Trecho vigente: `if trabalho and piso else 0`.

1. Trocar por `if trabalho else 0`. B01 deve falhar nas duas escalas.
2. Trocar por `if trabalho and (piso or not c.vinculo.tipo_escala.intervalo_indenizavel) else 0`. B01 deve falhar na escala não marcada.

Ambos detectáveis pela asserção em `app/ponto/tests/test_v3_intrajornada_julgada.py:57`. Execução dos mutantes e RED [nao verificado], conforme reservado ao Code.

Utilizado o x_1 fornecido no brief. Arquivo local ausente. Suíte não executada, conforme solicitado. Diff sem commit. [nao verificado]

## 31/12 15:10 · sessao e5df3183b007 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: cabe | estimativa 70/70 linhas de produto e 130/130 de teste [nao verificado] | proximo: abrir o RED sobre a peça 2 publicada | onde: app/chamados/services/painel.py:113

A leitura foi feita sobre a cópia indicada. Os dois anexos foram lidos pelo texto fornecido. Seus arquivos e a confirmação independente do HEAD estão [nao verificado].

## A. Censo do recorte

| Leitor | Mudança necessária |
|---|---|
| Entrada da Central | `painel_gestao` recebe `supervisor_id` e repassa ao contexto. `app/chamados/views.py:855` |
| Consulta comum | `montar_qs_filtrado` aplica o recorte pelo posto da ficha do colaborador. `app/chamados/services/painel.py:113` |
| Universo vivo | `qs_vivos` aceita e repassa o novo filtro. `app/chamados/services/painel.py:135` |
| Fila | `qs_na_fila` repassa o filtro ao universo vivo. `app/chamados/services/painel.py:158` |
| Lista por pessoa | `_ctx_resumo` recebe os chamados já recortados e publica `f_supervisor`. `app/chamados/services/painel.py:469,540` |
| Detalhada | `montar_contexto_painel` recorta antes da ordenação e paginação, e publica `f_supervisor`. `app/chamados/services/painel.py:200,361,456` |
| Contadores de estados | Herdam o queryset comum. `app/chamados/services/painel.py:218` |
| Pílulas | A partição recebe o queryset recortado. `app/chamados/services/painel.py:236` |
| Mensagens | A contagem de pessoas não lidas herda a partição recortada. `app/chamados/services/painel.py:237` |
| Equipe, resoluções humanas e automáticas | Herdam o queryset comum, pelas janelas de resolução. `app/chamados/services/painel.py:261,270,293` |
| Equipe, validações | `_valid_base` precisa receber expressamente o mesmo recorte através de `disputa__colaborador`. Hoje tem filtro próprio de empresa e praça. `app/chamados/services/painel.py:278–283` |
| Placar vivo, navegador | `atualizarPlacar` acrescenta `supervisor_id` aos campos lidos de `#filtros-efetivos`. `app/templates/chamados/painel_gestao.html:344,352` |
| Placar vivo, servidor | `placar_json` acrescenta o supervisor à tupla `filtros` e à chamada de contexto. `app/chamados/views.py:969,1015` |
| Marca de mudança, ETag | O supervisor entra na tupla que já alimenta o hash. Convém incluir também os postos efetivos, para distinguir redistribuição de postos no mesmo intervalo de tempo. `app/chamados/services/painel.py:79,91` |
| Gravado, página inteira | Acrescentar `f_supervisor` ao `not any(...)` que autoriza ler o gravado de Equipe. `app/chamados/services/painel.py:246` |
| Gravado, placar | A nova posição em `filtros` faz `_sem_filtro` ficar falso quando houver supervisor escolhido. `app/chamados/views.py:996` |
| Paginação por pessoa | Acrescentar supervisor aos dois `href` e aos dois `hx-get`, com valor codificado para URL. `app/templates/chamados/partials/_lista_resumo.html:12,17` |
| Paginação Detalhada | Mesma alteração. `app/templates/chamados/partials/_paginacao_chamados.html:6,11` |
| Recorte efetivo | Acrescentar `data-supervisor_id` e `supervisor_id` em `data-volta-filtros-pagina`, nos dois modos. `app/templates/chamados/partials/_lista_resumo.html:2,4` e `app/templates/chamados/partials/_lista_chamados.html:2,4` |
| Volta de contexto | Já mistura os parâmetros publicados pela lista. Receberá o novo campo automaticamente. `app/templates/core/_posicao_volta.html:65–66` |
| Memória de Mensagens | `chaveLista` ganha supervisor para trocar a memória de pessoas retidas quando muda o recorte. `app/templates/chamados/painel_gestao.html:298–299` |
| Pessoas retidas | A interseção com os grupos já recortados impede que um ID de outro supervisor volte à lista. `app/chamados/services/painel.py:352,505–508` |
| Contador ao abrir o fio | `recorteMensagens` envia `fio_supervisor_id`. `_resp_modal_full` recebe e passa ao contexto `so_mensagens=True`. `app/templates/chamados/painel_gestao.html:301,555` e `app/chamados/views.py:1050–1053` |
| Cobrar TODOS, navegador | `cobrarMassa` acrescenta `supervisor_id` ao corpo comum da prévia e do envio. `app/templates/chamados/painel_gestao.html:62,67,79` |
| Cobrar TODOS, servidor | `cobrar_massa` acrescenta o sexto valor aos filtros da Central. A prévia assina esse recorte e o envio reaplica a consulta. `app/chamados/views_cobrar.py:163,167,174,235–236` |
| Arquivar em lote | `arquivar_lote` recebe o supervisor no POST e repassa à consulta comum. `app/chamados/views_arquivar.py:135–142` |
| Busca, pedidos da lista | O `hx-include` canônico ganha `#f-supervisor`. `filtrosDaTela` já lê esse atributo da Busca. `app/templates/chamados/painel_gestao.html:151,454–460` |
| Troca Detalhada/Resumo, etiqueta e Limpar | Herdam `filtrosDaTela` ou `pedirLista`. `app/templates/chamados/painel_gestao.html:438,703,709` |

**O gravado do sistema inteiro** nasce em `lavrar_badge_navbar`, que chama o contexto sem filtros e grava `PlacarNavbar.payload_placar`. A peça 3 só restringe seus dois leitores na Central. `app/core/management/commands/lavrar_badge_navbar.py:40–42,93`.

O Raio-X continua com sua conta de aceite por empresa, conforme a exclusão do aval. `app/chamados/services/painel.py:316` e `app/chamados/services/verbos.py:287`.

## B. A conta única

Proposta de `recorte_supervisor(valor)` em `app/colaboradores/services/estrutura.py`, junto de `donos_dos_postos` e `recorte_gestao_campo`. `app/colaboradores/services/estrutura.py:242,441`.

| Valor recebido | Resultado da função |
|---|---|
| Vazio | Sem restrição, zero consultas. |
| ID válido | Conjunto dos postos cujo dono efetivo tem aquele ID. |
| `sem` | Conjunto dos postos ativos com dono, usado como exclusão. |
| ID desconhecido, sem postos ou torto | Conjunto vazio, usado como inclusão. |

A fonte para os conjuntos é `donos_dos_postos`, que já exige posto ativo, vínculo ativo, exclui dono desligado e resolve vínculos concorrentes pelo maior PK. `app/colaboradores/services/estrutura.py:242–257`.

**Custo estimado:** uma consulta para obter o mapa de donos, passando os IDs candidatos como subconsulta, à maneira do leitor móvel existente. Zero consultas para valor ausente ou sintaticamente inválido. `app/colaboradores/services/estrutura.py:248,446–449`.

A partir do conjunto:

- Supervisor escolhido: `Colaborador.objects.filter(posto_id__in=postos)`.
- Sem supervisor: `Colaborador.objects.exclude(posto_id__in=postos_com_dono)`. Inclui posto nulo, posto sem dono e posto inativo, pois nenhum deles aparece entre as chaves do mapa. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:242–257`.
- Usar os IDs desses colaboradores como subconsulta para chamados e validações. Materializar o recorte uma vez por requisição, inclusive quando o placar precisa do ETag. `app/chamados/services/painel.py:200,278–283` e `app/chamados/views.py:976`.

**A armadilha da praça:** `if f_praca.isdigit()` ignora o valor torto e deixa a consulta sem esse filtro, tanto nos chamados quanto nas validações. O supervisor precisa distinguir ausência de valor inválido. `app/chamados/services/painel.py:129–130,282–283`.

Preservar o valor inválido na tela, nos pedidos e nas URLs para que uma troca de página ou de pílula continue devolvendo zero pessoas. `app/templates/chamados/partials/_lista_resumo.html:2,12,17`.

## C. As pessoas do campo

`supervisores(postos_e_donos(), com_equipe=False, com_situacao=False)` é a chamada apropriada na abertura da página inteira.

| Leitura | Consultas estimadas |
|---|---:|
| Postos ativos | 1 — `app/core/views_supervisao_campo.py:26–30` |
| Donos dos postos | 1 — `app/core/views_supervisao_campo.py:31` |
| Ligações vivas de Campo e usuário | 1 — `app/core/views_supervisao_campo.py:66` |
| Motivos para receber postos | 1 — `app/colaboradores/services/estrutura.py:458–459` |
| Afastamentos, quando solicitados | 1 — `app/core/views_supervisao_campo.py:76` |
| Férias, quando solicitadas | 1 — `app/core/views_supervisao_campo.py:77` |

Total estimado de **4 consultas sem situação e 6 com situação**, podendo cair em universos vazios. Medição executada [nao verificado].

Dispensar equipe e situação elimina trabalho que o campo não exibe. A função ainda calcula motivos, mesmo com essas opções desligadas. `app/core/views_supervisao_campo.py:44–77`.

A lista deve aproveitar todos os nomes devolvidos por `supervisores`, ordenados por nome. A rota `lista` da gaveta tem permissão própria e exclui destinos com motivo de recusa. `app/core/views_supervisao_campo.py:56–90,111–119`.

**Quem abre a Central recebe os nomes**, inclusive sem direito à Gestão de campo. A função de leitura não recebe usuário nem consulta permissões. A autorização da Central continua em `_is_gestor`. `app/core/views_supervisao_campo.py:56` e `app/chamados/views.py:53,848–852`.

Carregar as opções depois do retorno antecipado HTMX mantém esse custo fora das trocas da lista. `app/chamados/views.py:870–874`.

## D. A tela

- Opção `fu.mostrar_supervisor`, desligada por ausência, na peça de filtro, com uma definição do campo. `app/templates/core/_filtro_campos.html:26,73`.
- Na ordem da peça 2, inserir Supervisor entre Praça e Urgência. Usar `id="f-supervisor"`, `name="supervisor_id"`, `autocomplete="off"` e título pequeno. `app/docs/CORTES.md:4594–4596` e `app/templates/chamados/painel_gestao.html:199`.
- Opções vazia, `sem` e IDs dos colaboradores devolvidos por `supervisores`. Para valor ausente das opções, acrescentar a opção selecionada **Supervisor fora da lista**, com o valor recebido preservado. `app/core/views_supervisao_campo.py:56–90`.
- Pessoa com conta de Campo ativa e zero postos continua aparecendo pelo nome. Escolhê-la devolve lista vazia. `app/core/views_supervisao_campo.py:67–72`.
- A opção desligada deve preservar inclusive os espaços e quebras de linha dos outros usos do componente. `app/docs/CORTES.md:4594`.

**Grade desktop estimada**

| Largura | Gaveta fechada | Gaveta aberta |
|---|---|---|
| 1920 | Cinco campos e ações na mesma linha | Cerca de 1448 px antes das margens, pode quebrar em duas linhas |
| 1366 | Cinco campos, ações podendo quebrar | Cerca de 894 px antes das margens, duas linhas previstas |

O desconto da gaveta é 472 px no painel esquerdo. `app/templates/chamados/painel_gestao.html:272,542,599`. A peça 2 já permite quebra nos espaços menores e mede a altura superior. `app/docs/CORTES.md:4597`. A grade final e suas larguras reais estão [nao verificado], pois a peça 2 ainda está em construção.

## E. Botão Resolver

Em `abrirResolver`, acrescentar `f-supervisor` à lista literal da linha 669. O laço já usa o nome do campo para substituir ou retirar o parâmetro no endereço da Central. `history.replaceState` efetiva a volta na linha 675. `app/templates/chamados/painel_gestao.html:669–675`.

O endereço de destino da Resolver continua sendo montado separadamente, pelas linhas 676–684, sem receber supervisor. `app/templates/chamados/painel_gestao.html:676`.

## F. Testes [nao verificado]

| Arquivo | Afirmação que ganha o supervisor |
|---|---|
| `app/chamados/tests/test_contract_filtros_painel.py:25–27` | Nono ID no canônico, sexto campo no placar. Cobrir a publicação nos dois modos, linha 67. |
| `app/chamados/tests/test_central_rapida.py:72,81` | Novos recortes no gabarito das pílulas e chamada de Mensagens. |
| `app/chamados/tests/test_central_rapida.py:176,185` | Retenção pelo supervisor e `fio_supervisor_id`. |
| `app/chamados/tests/test_central_rapida.py:263` | Acrescentar `f-supervisor` ao conjunto lido por Cobrar TODOS. |
| `app/chamados/tests/test_e5b_cobrar_massa.py:124,140` | Sexto campo `supervisor_id` no corpo esperado, na prévia e confirmação. |
| `app/chamados/tests/test_smoke_central_limpa.py:411,451` | Supervisor no endereço de troca de modo e conjunto permitido do placar. |
| `app/chamados/tests/test_smoke_central_abre_resolver.py:19,62,72–74` | Trocar A por B antes da resposta, verificar B na volta e ausência no destino. |
| `app/core/tests/test_contract_filtro_universal.py:290,350` | Provar ausência do campo nas telas antigas e funcionamento da opção ligada. |
| `app/core/tests/test_modelo_da_casa.py:87` | Prova da Central passa a medir cinco campos na peça. |
| `app/chamados/tests/test_f4_arquivar_lote.py:39` | Lote respeita supervisor e idade, inclusive recorte vazio. |
| `app/chamados/tests/test_selo_cadeia_placar.py:60,90` | ETag de A difere de B e muda quando muda seu conjunto de postos. |
| `app/core/tests/test_selo_placar_lavrado.py:99,135` | Supervisor ligado recomputa e estreita o resultado. |

O `core/filtro.py` não precisa ganhar outro aplicador. O corte da peça 2 adota só a peça visual e mantém a consulta própria da Central. `app/docs/CORTES.md:4594` e `app/core/filtro.py:34–36,68`.

**Teto de consultas a conferir**

- `app/chamados/tests/test_central_rapida.py:101` — 85 na página cheia, 65 no HTMX, além da igualdade entre tamanhos de frota. Previsão de +4 na página sem supervisor e +1 nos leitores com recorte.
- `app/chamados/tests/test_central_rapida.py:186,191` — diferença atual de quatro consultas em Mensagens. Com supervisor, previsão de cinco.
- `app/core/tests/test_selo_performance.py:118,145,153` — tetos de 36 para placar, 54 para Central e 92 para modal.
- `app/chamados/tests/test_selo_cadeia_placar.py:72` — conservar as duas consultas do marcador sem filtro.
- `app/chamados/tests/test_selo_teto_placar.py:46` — teto de 45. Acrescentar medição do caminho filtrado.
- `app/core/tests/test_supervisao_campo.py:428` — precedente para provar consultas constantes por posto e supervisor.

## G. Quatro contraexemplos

1. Pessoa sem posto, outra em posto solto e outra em posto inativo com vínculo antigo. As três entram em `sem`. `app/colaboradores/models.py:324` e `app/colaboradores/services/estrutura.py:248`.
2. Posto com dois vínculos ativos históricos para A e B. Vale o dono devolvido pela autoridade, inclusive seu desempate. `app/colaboradores/services/estrutura.py:245–257`.
3. ID torto ou supervisor com conta ativa e zero postos. Lista, pílulas, Equipe, prévia e lote devolvem zero. O caso da praça malformada evidencia o defeito a evitar. `app/chamados/services/painel.py:129,282`.
4. Escolher A, abrir Mensagens, trocar para B e clicar Resolver antes da resposta. Os retidos de A saem do recorte e a volta guarda B. `app/templates/chamados/painel_gestao.html:298,669` e `app/chamados/services/painel.py:508`.

## H. Teto estimado

São linhas acrescentadas ou substituídas, estimadas antes da construção [nao verificado].

| Produto | Linhas |
|---|---:|
| `app/colaboradores/services/estrutura.py:242` | 11 |
| `app/chamados/services/painel.py:113` | 18 |
| `app/chamados/views.py:855` | 12 |
| `app/chamados/views_cobrar.py:163` | 3 |
| `app/chamados/views_arquivar.py:135` | 1 |
| `app/templates/core/_filtro_campos.html:26` | 11 |
| Peça 2, ajuste do include canônico em Busca | 1 |
| `app/templates/chamados/painel_gestao.html:62` | 5 |
| `app/templates/chamados/partials/_lista_resumo.html:2` | 4 |
| `app/templates/chamados/partials/_lista_chamados.html:2` | 2 |
| `app/templates/chamados/partials/_paginacao_chamados.html:6` | 2 |
| **Total** | **70/70** |

Testes estimados nos arquivos do item F, na ordem em que aparecem, agrupando Central Rápida: 4 + 34 + 18 + 8 + 10 + 6 + 2 + 10 + 13 + 6 = 111. Mais 19 nas provas de navegador e combinações da peça 2. **130/130** [nao verificado]. [nao verificado]

Cabe no limite, sem folga. A estimativa pressupõe que a peça 2 concentre o `hx-include` em uma configuração compartilhada. Se mantiver quatro cópias literais, a conta sobe para pelo menos 73 linhas [nao verificado]. O excesso precisa voltar ao Ronald.

## I. Obras em voo e leis

- Peça 2 toca diretamente `_filtro_campos.html`, `painel_gestao.html`, `views.py`, os contratos de filtros e Central Rápida. O quadro Equipe entra nessa mesma peça. `app/docs/CORTES.md:4594–4601,4739`.
- Vincular, peça 2, reutilizará a grade de uma linha, com Posto. Supervisor precisa permanecer uma opção desligada nessa tela. `app/docs/CORTES.md:4648,4658`.
- Modelo da casa modifica a prova dos campos da Central. A peça 3 deve partir do teste já emendado. `app/docs/CORTES.md:4558,4601`.
- Conversa em um segundo pode coincidir em `modal_fio_colaborador`. Seu diff em construção está [nao verificado]. `app/docs/CORTES.md:4513,4735`.

**Divergências e limites:** a L6 prevê um contrato universal, porém o corte da peça 2 autoriza expressamente os nomes e o aplicador próprios da Central. `app/docs/LEIS-UI.md:68` e `app/docs/CORTES.md:4594`. Nenhuma divergência de lei encontrada. Equipe hoje aplica busca e urgência às resoluções, enquanto as validações aplicam empresa e praça. Acrescentar supervisor preservando essa diferença existente. `app/chamados/services/painel.py:200,261,278–283`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:242, testemunha=app/chamados/services/painel.py:113, RED=app/chamados/tests/test_central_rapida.py:66, quem-mais-le=item A, juízes novos=0, padrão=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 15:09 · sessao c2793834746f · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registro e dossie | onde: CLAUDE.md:29 [nao verificado]

(1) Verde. `primeira_entrega` já existe no modelo e na migration original. A exclusão do celular está na porta de escrita e foi expressamente emendada. app/colaboradores/models.py:1183, app/colaboradores/services/uniformes.py:34,78.

(2) Verde. Agrupar a apresentação preservando pedidos, contadores e ordem respeita a L1. app/docs/LEIS-UI.md:12, app/colaboradores/services/uniformes.py:248.
Obs. 1 — A paginação atual corta por linha. Existe precedente da tabela `hx-table-modelo` sem paginação automática. Se tocar no JS comum, exige clique do Ronald nas duas cascas. app/static/js/hasner-table.js:304, app/docs/CORTES.md:4557, .claude/skills/front-ui/SKILL.md:15.

(3) Verde. A autoria continua identificada na origem, com alteração de apresentação autorizada. app/colaboradores/services/uniformes.py:220, app/docs/CORTES.md:4538.

(4) Verde. A medida pequena já existe. O feedback de envio continua obrigatório pela L5. app/static/css/hasner-ponto.css:405, app/docs/LEIS-UI.md:56.

(5) Verde. Respeita o filtro universal e o botão PDF da casa. app/docs/LEIS-UI.md:68,95.
Obs. 2 — Conferir a atualização do PDF ao filtrar e limpar, inclusive na troca da faixa por HTMX. app/templates/core/_filtro_universal.html:7, app/colaboradores/tests/test_smoke_uniformes.py:168.

(6) Verde. Segue a mesma porta de Voltar do Vincular e da Central. app/templates/colaboradores/vincular.html:22, app/templates/chamados/painel_gestao.html:11.
Obs. 3 — Preservar a origem durante filtros e ações. app/core/respostas.py:38, app/colaboradores/views_uniformes.py:117.

EMENDA — Verde. Os três cortes foram localizados e as alterações estão delimitadas. Nenhuma contradição interna encontrada. app/docs/CORTES.md:3844,4348,4538.
Obs. 4 — A pílula permanece no quadro Atalhos, conforme o corte posterior. app/docs/CORTES.md:4373.

ENTRADA — Verde. A exceção abaixo de dez colaboradores foi expressamente autorizada por Ronald. CLAUDE.md:270. [nao verificado]
Obs. 5 — Os números de produção foram informados no anexo, sem confirmação independente. [nao verificado]

TETO — Verde. Há limite de linhas e voltas. Os dois testes nominados correspondem às mudanças autorizadas. CLAUDE.md:280, app/colaboradores/tests/test_uniformes_pessoa.py:52,94.
Obs. 6 — Caber nas 70 linhas de produto e 120 de teste ainda precisa ser demonstrado. [nao verificado] [nao verificado]

## 31/12 15:04 · sessao 9b9c34e3fefe · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar conferencia e abrir a volta da fatia 6 | onde: CLAUDE.md:239 [nao verificado]

**(1) O280 — VERDE.** [nao verificado]

- Uma volta adicional, nos tetos 94 e 170, com subida conjunta das três fatias, está expressamente autorizada (anexo x_1_aval.txt:2).
- Refazer a fatia 7 sobre a 6, preservando seu conteúdo, é encaixe técnico permitido (.claude/skills/paradas-e-avais/SKILL.md:40).
- A saída pela opção (b) está autorizada. A fatia 8 recebe o achado como saldo, respeitando a autorização futura de construção (anexo x_1_aval.txt:2; app/docs/CORTES.md:4629).
- O piso zero até quatro horas está confirmado (app/escala/models.py:10-24).

**(2) SDF-CADASTRO — VERDE.** [nao verificado]

- A volta adicional, nos tetos 90 e 170, e a subida atrás do motor estão autorizadas (anexo x_1_aval.txt:3).
- A cura descrita atende à L-031. A saída pela opção (b), pela mesma causa, foi expressamente autorizada (app/docs/LEIS.md:81; anexo x_1_aval.txt:3).

**Observações**

1. Originais dos anexos, registro local do aval da tarde, código candidato, contagem efetiva de linhas e dados de produção [nao verificado].
2. A liberação automática do B3 exige classificação pertinente, opus independente e aprovação da árvore que efetivamente sobe, inclusive se a fatia 5 subir sozinha (.claude/skills/paradas-e-avais/SKILL.md:20-34).
3. Na saída excepcional da SDF, o rearme pelo Ronald continua obrigatório. Se houver migration ou outro caminho guardado, também será exigido o recibo APROVA-DIFF (bin/disjuntor.py:2576-2601,2651-2693). Presença desses caminhos [nao verificado].
4. A prova do dinheiro deve cobrir as competências 10/2026 a 01/2027, campo a campo, no mesmo banco e horário (app/docs/CORTES.md:3913). Resultado futuro [nao verificado].



## 31/12 15:04 · sessao 68b9e22de33e · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registro e dossie, aguardar peca 2 no ar | onde: app/docs/CORTES.md:4594

(1) Verde. Componente unico, campo opcional e mudanca de aparencia expressamente autorizada. app/docs/LEIS-UI.md:68,216.

(2) Verde. A funcao existente inclui donos de postos e titulares de contas de Campo ativas, ordenados por nome. app/core/views_supervisao_campo.py:56-89.

(3) Verde. A fonte existente considera postos ativos e exclui donos desligados. app/colaboradores/services/estrutura.py:242-255.

(4) Verde. O recorte unico atende L1 e L2. Censo inicial da copia: [nao verificado]

- Lista, pilulas, Mensagens e Equipe: app/chamados/services/painel.py:113,198,238,244,280,350,454,536.
- Placar, ETag e lavrado: app/chamados/views.py:860,971,973,994,1012.
- Filtros, pedidos e retorno: app/templates/chamados/painel_gestao.html:62,151,328,425,627.
- Paginacao e recorte publicado: app/templates/chamados/partials/_lista_resumo.html:2,12,17; app/templates/chamados/partials/_lista_chamados.html:2; app/templates/chamados/partials/_paginacao_chamados.html:6,11.
- Cobrar TODOS e arquivar: app/chamados/views_cobrar.py:163,174; app/chamados/views_arquivar.py:135.

(5) Verde. Recorte vazio para valor invalido preserva a coerencia exigida pela L1. app/docs/LEIS-UI.md:12.

(6) Verde. Resolver ja separa endereco de volta e destino. app/templates/chamados/painel_gestao.html:625-642.

EMENDA: verde. As excecoes e alteracoes nomeadas sao suficientes. A busca e a praca continuam seguindo para Resolver. app/docs/CORTES.md:3871,4327,4594-4595.

ENTRADA: verde. Excecao de impacto expressa pelo Ronald, com precedente na mesma obra. CLAUDE.md:256-288; app/docs/CORTES.md:4602.

TETO: verde. As 70/130 linhas e duas voltas atendem ao requisito de apetite. CLAUDE.md:281-285. [nao verificado]

RITO: verde, sujeito à classificacao efetiva do diff e aos selos de front. CLAUDE.md:163-178; .claude/skills/front-ui/SKILL.md:15-17.

Nenhuma contradicao interna identificada no aval fornecido. [nao verificado]

Observacao 1. O ETag deve considerar mudanca de dono do posto durante o mesmo intervalo de atualizacao. app/chamados/services/painel.py:64-92.
Observacao 2. Provar tambem arquivamento com supervisor e a passagem da previa assinada ao envio. app/chamados/views_arquivar.py:135-145; app/chamados/views_cobrar.py:164-174.
Observacao 3. Preservar a emenda posterior do quadro Equipe, com seis numeros visiveis. app/docs/CORTES.md:4739-4748.
Observacao 4. Aval novo ainda ausente dos documentos da copia. Contagem de postos, impacto em producao e subida da peca 2 [nao verificado].

## 31/12 14:52 · sessao 7926a06aaec3 · O280 · leitura · origem=Code

RESUMO: carga semanal cadastrada e comparação diária disponíveis, com lacunas na atribuição de HE por período | proximo: rodar a sonda | onde: app/ponto/calculador/cadastro.py:54

- **F8-2:** `pontualidade_dos_julgados` declara indeterminado o desconto do dia misto, inclusive seu bruto. NAO MEDIDO. `app/ponto/calculador/pontualidade.py:125`.
- **F8-5:** `noturno_dos_julgados` exige cotas por período. A lavra agrega as extras por dia, perdendo essa atribuição. NAO MEDIDO. `app/ponto/calculador/noturno.py:110`, `app/ponto/services/dia_pago.py:187`.
- **F7-N:** `_jornada` e `_janela` permitem comparar a extensão noturna após um vão dentro da mesma jornada. `app/ponto/calculador/noturno.py:23`, `:46`.
- **F5-S:** `pontualidade_dos_julgados`, `_dia_encerrado_motivo_puro`, `perto_do_marco` e `DiaPago.horas_saida_antecipada`. Linha gravada ausente deixa a comparação indeterminada. `app/ponto/calculador/pontualidade.py:151`, `app/ponto/turnos.py:2208`, `app/escala/regua_defesa.py:440`, `app/ponto/models.py:340`.
- **F9-6:** carga semanal vigente de `CadastroDia.parametros['carga_semanal_min']`. Compara relógio e hora legal após retirar HE diária decidida. `app/ponto/calculador/cadastro.py:54`, `app/ponto/calculador/noturno.py:142`.
- **F9-7:** atribuição hipotética ao último dia trabalhado versus distribuição cronológica do excedente. As cotas diárias alimentam o cálculo. `app/ponto/calculador/noturno.py:88`, `app/ponto/motor_calculo_v2.py:3624`.
- **F9-8:** `datas_falta_janela` e os dois repousos cadastrados permitem medir alcance e diferença em descansos. A conversão da perda do repouso regular em minutos permanece [nao verificado]. `app/folha/export.py:239`, `app/ponto/calculador/cadastro.py:54`.
- **F9-9:** descanso trabalhado pela escala e trabalho julgado. Reflexo hipotético sobre a HE elegível gravada, condicionado à elegibilidade do DSR. `app/ponto/motor_calculo_v2.py:3094`.
- **F9-10:** crédito integral decidido por `carga_creditos_v3`. Compara os divisores com e sem os dias abonados. `app/ponto/calculador/pontualidade.py:20`, `app/ponto/turnos.py:2946`.
- **F9-11:** cadastro abrangente de remuneração horista ainda em aberto. NAO MEDIDO. `app/docs/FILA.md:52`, `app/folha/tests/test_inventario_folha.py:206`.
- A sonda usa semanas de segunda a domingo inteiramente contidas na união das competências. Em F9, `dias=N` significa semanas. `app/ponto/motor_calculo_v2.py:3050`, `app/ponto/janelas.py:66`.
- A alimentação em memória de `escala_vigente` evita a consulta individual por dia, preservando o juiz original. `app/escala/servico_jornada.py:39`, `app/escala/alimentacao.py:248`.
- Feriado coincidente com descanso de escala pode impedir sua classificação para F9-8/9. `app/escala/models.py:1336`.
- Os anexos foram utilizados conforme fornecidos no texto. Execução da sonda e números efetivos de produção [nao verificado].

```python
import datetime as dt
import json
from collections import defaultdict, Counter
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from escala import servico_jornada as SJ
from escala.alimentacao import (
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
)
from escala.regua_defesa import perto_do_marco, RAIO_DO_MARCO_MIN
from escala.utils import cadeia_do_dia
from folha.export import datas_falta_janela, minutos_de_falta_por_dia
from ponto.calculador import noturno as N
from ponto.calculador import pontualidade as P
from ponto.calculador.cadastro import cadastro_dos_dias
from ponto.calculador.dia_e_pares import carga_dia_e_pares
from ponto.calculador.intrajornada import intrajornada_dos_julgados
from ponto.calculador.regras import intermitente_do_tipo
from ponto.catalogo.ausencias import descontam_vigentes
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia, DiaPago
from ponto.turnos import _q_cobertura, _dia_encerrado_motivo_puro

ANO = 2026
MESES = (11, 12)
EPS = 1e-6
UM = dt.timedelta(days=1)

AGORA = timezone.localtime(timezone.now())
print("INICIO|" + AGORA.isoformat())

PERGUNTAS = (
    "F8-2", "F8-5", "F7-N", "F5-S",
    "F9-6", "F9-7", "F9-8", "F9-9",
    "F9-10", "F9-11",
)

FIXOS = {
    "F8-2": (
        "classificacao normal/folga por bloco e bruto indisponiveis "
        "(pontualidade.py:125)"
    ),
    "F8-5": (
        "cotas HE por periodo indisponiveis; DiaPago agrega o dia "
        "(noturno.py:110; dia_pago.py:187)"
    ),
    "F9-11": (
        "sem cadastro abrangente de regime horista "
        "(app/docs/FILA.md:52)"
    ),
}

R = defaultdict(lambda: {
    "pessoas": set(),
    "casos": set(),
    "exemplos": [],
    "minutos": Counter(),
})
avaliados = Counter()
indeterminados = Counter()
sem_delta = Counter()
sem_split = Counter()


def soma(k, cid, dia, **numeros):
    r = R[k]
    chave = (cid, dia)
    if chave in r["casos"]:
        return
    r["pessoas"].add(cid)
    r["casos"].add(chave)
    r["minutos"].update(numeros)
    if len(r["exemplos"]) < 5:
        r["exemplos"].append((cid, dia.isoformat()))


def datas(ini, fim):
    return [ini + n * UM for n in range((fim - ini).days + 1)]


def semanas(ini, fim, competencia):
    seg = ini + dt.timedelta(days=(-ini.weekday()) % 7)
    while seg + 6 * UM <= fim:
        ds = datas(seg, seg + 6 * UM)
        if ds[-1] < AGORA.date() and all(d in competencia for d in ds):
            yield ds
        seg += 7 * UM


def grupos_do_dia(r, d, rs):
    grupos = defaultdict(list)
    for q in rs:
        identidade = (r.jornadas_por_bloco or {}).get((d, q.envelope[0]))
        grupos[identidade].append(q)
    return grupos


def retornos(d, c, p):
    internos = {
        m for tp, m in cadeia_do_dia(d, c.marcos, c.pausas)[1:-1]
        if tp == "E"
    }
    if p and p.tolerada:
        return {
            m + dt.timedelta(minutes=delta): m
            for m, delta in p.variacoes if m in internos
        }
    return {}


def cortes_de_vao(qs, pares):
    # Somente saidas e novas entradas dos pares efetivamente julgados.
    fechados = N._unir(
        (timezone.localtime(a), timezone.localtime(z))
        for a, z in pares
        if any(
            q.envelope[0] is not None
            and q.envelope[1] is not None
            and q.envelope[0] <= a < z <= q.envelope[1]
            for q in qs
        )
    )
    if len(fechados) < 2:
        return ()

    inicio, fim = fechados[0][0], fechados[-1][1]
    cortes = []
    for dia in datas(inicio.date(), fim.date() + UM):
        zero = timezone.make_aware(dt.datetime.combine(dia, dt.time.min))
        noite = zero - dt.timedelta(hours=2)
        cinco = zero + dt.timedelta(hours=5)
        sete = zero + dt.timedelta(hours=7)

        for (_, sai), (entra, _) in zip(fechados, fechados[1:]):
            if noite < sai < cinco and sai < entra < sete and cinco < fim:
                a = max(cinco, entra)
                if a < fim:
                    cortes.append((a, fim))

    return N._unir(cortes)


def medir_vao(cid, d, r, c, p, n, rs, pares):
    k = "F7-N"
    if not c or not c.cct:
        indeterminados[k] += 1
        return
    if not c.cct.prorrogacao_pos5h:
        avaliados[k] += 1
        return

    grupos = grupos_do_dia(r, d, rs)
    cortes = {
        identidade: cortes_de_vao(qs, pares)
        for identidade, qs in grupos.items()
    }
    if not any(cortes.values()):
        avaliados[k] += 1
        return

    if None in grupos or n is None or n.noturno_relogio_min is None:
        indeterminados[k] += 1
        return

    retorno = retornos(d, c, p)
    trabalhos = []
    janelas_com = []
    janelas_sem = []

    for identidade, qs in grupos.items():
        trabalho, _, janela = N._jornada(qs, c, retorno)
        trabalhos.extend(trabalho)
        janelas_com.extend(janela)
        janelas_sem.extend(N._fora(janela, cortes[identidade]))

    trabalho = N._unir(trabalhos)
    com = N._medida(N._dentro(trabalho, N._unir(janelas_com)))
    sem = N._medida(N._dentro(trabalho, N._unir(janelas_sem)))

    if abs(com - n.noturno_relogio_min) > EPS:
        indeterminados[k] += 1
        return

    avaliados[k] += 1
    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7
    soma(k, cid, d,
         com_relogio=com, sem_relogio=sem,
         delta_relogio=com - sem,
         com_legais=com * fator, sem_legais=sem * fator,
         delta_legais=(com - sem) * fator)


def linha_com_rubricas(x):
    if x is None:
        return False
    # Retrato criado sem lavratura tem rubricas preenchidas com zero.
    return (x.detalhe or {}).get("o_que") != (
        "retrato da competencia exportada: dia da grade sem linha de lavratura"
    )


def medir_saida(cid, d, c, p, pares, blocos, abertos, celulas, gravado):
    k = "F5-S"
    if not c or not c.vinculo or c.trabalha is None:
        indeterminados[k] += 1
        return

    cadeia = cadeia_do_dia(d, c.marcos, c.pausas)
    if not c.trabalha or len(cadeia) < 4 or not pares or d in abertos:
        avaliados[k] += 1
        return

    ultimo = timezone.localtime(max(z for _, z in pares))
    hf = cadeia[-1][1]

    ida = any(
        tp == "S"
        and perto_do_marco(marco, ultimo)
        and abs((ultimo - marco).total_seconds()) <= RAIO_DO_MARCO_MIN * 60
        for tp, marco in cadeia[1:-1]
    )

    if not ida or perto_do_marco(hf, ultimo):
        avaliados[k] += 1
        return

    if _dia_encerrado_motivo_puro(
        blocos, c.vinculo, d, AGORA, celulas=celulas
    ) is not None:
        avaliados[k] += 1
        return

    avaliados[k] += 1
    if p is None or p.antecipada is None:
        sem_delta[k] += 1
        soma(k, cid, d)
        return

    if not linha_com_rubricas(gravado):
        sem_delta[k] += 1
        soma(k, cid, d, novo_sem_par_gravado=p.antecipada)
        return

    antigo = 60 * float(gravado.horas_saida_antecipada)
    soma(k, cid, d,
         novo=p.antecipada,
         gravado=antigo,
         delta=p.antecipada - antigo)


def trabalho_do_dia(d, noturno):
    n = noturno.get(d)
    # A resposta N cobre os dias com pares, abertos ou pendencias.
    if n is None:
        return 0.0
    return n.trabalho_min


def saldo_do_dia(d, c, noturno):
    n = noturno.get(d)
    if n is None:
        return (0.0, 0.0, 0.0, 0.0)

    campos = (
        n.trabalho_min,
        n.noturno_relogio_min,
        n.noturno_legais_min,
        n.he50_min,
        n.he100_min,
        n.he50_noturna_min,
        n.he100_noturna_min,
    )
    if any(x is None for x in campos):
        return None

    he = n.he50_min + n.he100_min
    he_not = n.he50_noturna_min + n.he100_noturna_min
    rel = n.trabalho_min - he
    not_rel = n.noturno_relogio_min - he_not

    if min(rel, not_rel) < -EPS or not_rel > rel + EPS:
        return None

    rel = max(0.0, rel)
    not_rel = max(0.0, not_rel)
    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7

    return (
        rel,
        rel + not_rel * (fator - 1),
        not_rel,
        not_rel * fator,
    )


def plano_do_dia(d, r, c, p, intra, n, rs, creditado):
    grupos = grupos_do_dia(r, d, rs)
    if not grupos or None in grupos:
        return None

    retorno = retornos(d, c, p)
    partes = [N._jornada(qs, c, retorno) for qs in grupos.values()]
    trabalho, base, janela = (
        N._unir(t for ps in componente for t in ps)
        for componente in zip(*partes)
    )
    cotas = []

    if n.he50_min + n.he100_min > EPS:
        if len(grupos) != 1:
            return None
        cotas, _ = N._cotas(
            rs, c, p, intra, base,
            creditado or bool(p and (p.credito or any(p.cobertura or ())))
        )
        if cotas is None:
            return None

    he = N._he(base, janela, cotas)
    esperado = (
        n.he50_min, n.he100_min,
        n.he50_noturna_min, n.he100_noturna_min,
    )
    if he is None or any(abs(a - b) > EPS for a, b in zip(he, esperado)):
        return None

    fator = 1 if c.cct.hora_reduzida_afastada else 8 / 7
    return trabalho, base, janela, cotas, fator


def saldo_prefixo(plano, ate):
    trabalho, base, janela, cotas, fator = plano
    prefixo = ((trabalho[0][0], ate),)
    j_not = N._dentro(janela, prefixo)

    he = N._he(base, prefixo, cotas)
    he_not = N._he(base, j_not, cotas)

    rel = (
        N._medida(N._dentro(trabalho, prefixo))
        - he[2] - he[3]
    )
    not_rel = (
        N._medida(N._dentro(trabalho, j_not))
        - he_not[2] - he_not[3]
    )

    return rel, rel + not_rel * (fator - 1), not_rel, not_rel * fator


def prefixo_ate_carga(plano, alvo, unidade):
    trabalho = plano[0]
    lo, hi = trabalho[0][0], trabalho[-1][1]

    # Encontra a fronteira dentro do trecho efetivamente trabalhado.
    for _ in range(42):
        meio = lo + (hi - lo) / 2
        if meio == lo or meio == hi:
            break
        if saldo_prefixo(plano, meio)[unidade] < alvo:
            lo = meio
        else:
            hi = meio

    return saldo_prefixo(plano, hi)


def extras_gravadas(cid, ds, competencia, trabalho, gravadas, ajustes):
    if any((cid, competencia[d]) not in ajustes for d in ds):
        return None

    bruto = elegivel = 0.0
    for d in ds:
        x = gravadas.get((cid, competencia[d], d))
        if x is None:
            if trabalho[d] != 0:
                return None
            continue
        if not linha_com_rubricas(x):
            return None

        total = 60 * (x.horas_extras_50 + x.horas_extras_100)
        feriado = 60 * x.horas_extras_100_feriado
        if total < -EPS or feriado < -EPS or feriado > total + EPS:
            return None

        bruto += total
        elegivel += total - feriado

    return bruto, elegivel


def atribuicao(ds, saldos, carga, unidade, ultimo, obter_plano):
    acumulado = movidos = excedente_noturno = 0.0
    total = 0.0
    split_decidido = True

    for d in ds:
        saldo = saldos[d][unidade]
        antes = max(0.0, acumulado - carga)
        depois = max(0.0, acumulado + saldo - carga)
        parcela = depois - antes
        acumulado += saldo

        if parcela <= EPS:
            continue

        total += parcela
        if d != ultimo:
            movidos += parcela

        noturno = saldos[d][unidade + 2]
        if parcela >= saldo - EPS:
            excedente_noturno += noturno
        elif noturno > EPS:
            plano = obter_plano(d)
            if plano is None or not plano[0]:
                split_decidido = False
                continue

            fim = saldo_prefixo(plano, plano[0][-1][1])
            if abs(fim[unidade] - saldo) > EPS:
                split_decidido = False
                continue

            prefixo = prefixo_ate_carga(plano, saldo - parcela, unidade)
            excedente_noturno += max(0.0, noturno - prefixo[unidade + 2])

    return total, movidos, (
        excedente_noturno if split_decidido else None
    )


for e in Empresa.objects.filter(ativa=True).order_by("pk"):
    janelas = {mes: janela_fechamento(mes, ANO, e) for mes in MESES}
    ini = min(a for a, _ in janelas.values())
    fim = max(z for _, z in janelas.values())

    competencia = {
        d: mes
        for mes, (a, z) in janelas.items()
        for d in datas(a, z)
    }

    pessoas = list(
        Colaborador.objects.filter(empresa=e)
        .select_related("empresa")
        .order_by("pk")
    )
    ids = [c.pk for c in pessoas]
    ids_set = set(ids)
    if not ids:
        continue

    cad = cadastro_dos_dias(pessoas, ini, fim)
    classes = defaultdict(dict)
    cad_por_colab = defaultdict(dict)

    for (cid, d), c in cad.items():
        classes[cid][d] = (c.trabalha, d in c.feriados, None)
        cad_por_colab[cid][d] = c

    creditos = P.carga_creditos_v3(ids, ini, fim)

    # Alimentacao em lote do mesmo escala_vigente usado pelo juiz.
    celulas = celulas_do_periodo(ids, ini, fim)
    vinculos = escalas_do_periodo_por_colab(
        ids, ini, fim,
        mais=[
            cel.escala_geradora_id
            for cel in celulas.values()
            if cel.escala_geradora_id is not None
        ],
    )
    indice = {
        ec.pk: ec
        for vs in vinculos.values()
        for ec in vs
    }

    original = SJ.escala_vigente

    def vigente_alimentada(
        colaborador, data, celulas=None, *, escalas_por_id=None
    ):
        cid = getattr(colaborador, "pk", colaborador)
        if (
            celulas is None and escalas_por_id is None
            and cid in ids_set and ini <= data <= fim
        ):
            return original(
                colaborador, data,
                celulas=celulas_lote,
                escalas_por_id=indice,
            )
        return original(
            colaborador, data,
            celulas=celulas,
            escalas_por_id=escalas_por_id,
        )

    celulas_lote = celulas
    with patch.object(SJ, "escala_vigente", vigente_alimentada):
        lote = carga_dia_e_pares(
            ids, ini, fim, empresa=e, classificacao=classes
        )

    gravadas = {}
    ajustes = set()

    for x in DiaPago.objects.filter(
        colaborador_id__in=ids,
        ano=ANO,
        mes__in=MESES,
        versao="motor",
    ):
        if x.tipo == DiaPago.TIPO_DIA:
            gravadas[x.colaborador_id, x.mes, x.data] = x
        elif x.tipo == DiaPago.TIPO_AJUSTE:
            ajustes.add((x.colaborador_id, x.mes))

    faltas_registros = defaultdict(list)
    for a in Ausencia.objects.filter(
        colaborador_id__in=ids,
        tipo__in=descontam_vigentes(),
        status="aprovada",
    ).filter(_q_cobertura(ini, fim)).select_related("colaborador__empresa"):
        faltas_registros[a.colaborador_id].append(a)

    semanas_empresa = list(semanas(ini, fim, competencia))

    for pessoa in pessoas:
        cid = pessoa.pk
        r = lote[cid]
        cs = cad_por_colab[cid]
        inteiras, parciais, soltos = creditos[cid]

        pt = P.pontualidade_dos_julgados(
            r, cs,
            ausencias_inteiras_por_dia=inteiras,
            parciais=parciais,
            creditos_por_dia=soltos,
        )

        intra = intrajornada_dos_julgados(
            r, cs, jornadas_por_bloco=r.jornadas_por_bloco
        )

        creditados = (
            set(inteiras) | set(soltos)
            | {a.data - n * UM for a in parciais for n in (0, 1)}
        )

        noturno = N.noturno_dos_julgados(
            r, cs, pontualidade=pt, intrajornada=intra,
            dias_com_credito=creditados,
        )

        opcoes_falta = dict(
            empresa=e,
            dias_inteiros=inteiras,
            periodo_dias_inteiros=(ini, fim),
            registros=faltas_registros[cid],
        )

        faltas = set(datas_falta_janela(pessoa, ini, fim, **opcoes_falta))
        faltas_min = minutos_de_falta_por_dia(
            pessoa, ini, fim, **opcoes_falta
        )

        rs_dia = defaultdict(list)
        pares_dia = defaultdict(list)
        blocos_dia = defaultdict(list)

        for q in r.pausa_janela:
            rs_dia[q.dia].append(q)

        for a, z, d in r.pares:
            if z is not None:
                pares_dia[d].append((a, z))

        for b in r.blocos:
            blocos_dia[b.data_turno].append(b)

        abertos = {d for _, _, d in r.abertos}

        for d, pares in pares_dia.items():
            if d not in competencia:
                continue

            c = cs.get(d)
            p = pt.get(d)
            n = noturno.get(d)
            rs = tuple(dict.fromkeys(rs_dia[d]))

            medir_vao(cid, d, r, c, p, n, rs, pares)

            medir_saida(
                cid, d, c, p, pares, blocos_dia[d],
                abertos, celulas,
                gravadas.get((cid, competencia[d], d))
            )

        for ds in semanas_empresa:
            seg, dom = ds[0], ds[-1]

            if pessoa.data_admissao and pessoa.data_admissao > seg:
                continue
            if pessoa.data_demissao and pessoa.data_demissao < dom:
                continue

[truncado em 20000 de 29071 caracteres]

## 31/12 14:47 · sessao 4792014757d0 · - · - · origem=Ronald (tmux)

É possível manter o juiz original com `celulas` e `escalas_por_id` alimentados. Ambas as consultas por dia são evitadas, inclusive no dia sem célula. A vigência continua julgada pela função real. `app/escala/servico_jornada.py:39`, `app/escala/alimentacao.py:248`.

O cache das assinaturas continua operando por pessoa e competência. O caminho `so_escala=True` retorna antes do motor e nenhuma escrita foi identificada no caminho examinado. `app/escala/services/escala_certa.py:19`, `app/ponto/services/esmeril_espelho.py:94`, `app/ponto/turnos.py:1993`, `app/ponto/turnos.py:3290`.

## 31/12 14:46 · sessao 26d967509ba3 · - · - · origem=Ronald (tmux)

Mantenha a exclusão explícita de feriados. A célula congelada tem precedência sobre o parâmetro `feriados`. A exclusão pode deixar de contar semanas em que feriado e descanso coincidem. `app/escala/models.py:1336-1362,1640-1643`.

## 31/12 14:45 · sessao 26d967509ba3 · - · - · origem=Ronald (tmux)

Confirmado. O reflexo atual exclui a HE de feriado do numerador, mas conta os dias presentes em `resultado.periodos` no divisor. Quando `dsr_ok` é falso, não acumula reflexo naquela semana. `app/ponto/motor_calculo_v2.py:3058-3121`.

`c.parametros['repousos_semana']` vem da carga semanal geral. Exigir valor 2 consistente nos sete dias. `app/ponto/calculador/cadastro.py:54`, `app/core/regua_cct.py:346`.

## 31/12 14:45 · sessao 39c4c2dd0566 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: executar RED-CERTO, mutante e suíte | onde: app/chamados/tests/test_smoke_central_limpa.py:295

**1. Cobertura dos cartões**

- 25 → 25; 26 → 25+1; 51 → 25+25+1. Fatias consecutivas, sem omissão nem repetição. `_lista_resumo.html:111-115`
- O agrupamento e a retenção preservam a unicidade por colaborador. `services/painel.py:475-509`
- As respostas são reunidas e associadas pelo ID do colaborador, independentemente da ordem de chegada. `views.py:893-895`, `_lista_resumo.html:120-124`

**2. Falhas.** HTTP recusado, rejeição de rede ou JSON inválido acionam o aviso. Os sinais começam ocultos e só são atualizados após todas as respostas válidas. `_lista_resumo.html:73,108,120-126`

**3. Troca de lista.** A referência ao elemento original e `isConnected` impedem respostas antigas de alterar a lista nova. `_lista_resumo.html:111,119,124-125`, `painel_gestao.html:460`
- O HTMX restaura apenas `class`, `style`, `width` e `height`. `htmx-1.9.10.min.js:1`
- Tanto sucesso quanto falha concluída encerram `aria-busy`. `_lista_resumo.html:125-126`. Comportamento efetivo no leitor de tela [nao verificado].

**4. Teste RED/GREEN.** [nao verificado]

- Linha 292 aguarda a substituição da lista; 294 exige exatamente 26 cartões.
- Linha 295 aguarda conclusão ou aviso visível.
- Sem cura, a view devolve 400; o aviso libera a espera e a linha 296 falha. `views.py:891-892`
- Com cura, ambas as respostas válidas encerram `aria-busy` e a linha 296 passa. A navegação seguinte só começa na linha 297.
- A espera consulta a cada 10 ms, aguarda 30 ms após encontrar o elemento e falha ao atingir o prazo. `test_smoke_resolver_portas.py:51-62`. Determinismo em execução [nao verificado].

**5. Teto.** Recontagem do anexo integral x_1, incluindo x_2: **95/95 produto** (15+13+52+15) e **180/180 teste** (35+141+4). Conferência independente por Git [nao verificado]. [nao verificado]

**Fila desta volta**

1. Requisição indefinidamente pendente pode manter `aria-busy=true` e atrasar o aviso. `_lista_resumo.html:117-126`. Ocorrência real [nao verificado].
2. Smoke verifica ausência de falha, mas não exige todos os IDs pedidos nem os sinais corretos. `test_smoke_central_limpa.py:294-296`.
3. Precisão numérica dos IDs acima de 2⁵³, condição preexistente. `views.py:891`, `_lista_resumo.html:124`. IDs reais nessa faixa [nao verificado].

Nenhum bloqueio demonstrado pelo `CLAUDE.md:166-171`. Anexos x_2, x_3 e x_5 indisponíveis no disco; utilizados os fornecidos no texto. Nenhuma gravação ou suíte executada. [nao verificado]

_2585 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
