# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 16:36** · publicado em **27/12/2026 16:40** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 16:36 · sessao 7d07c702ccba · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: verde | proximo: RED-CERTO e mutantes do passo 2 de 4 pela sessão | onde: app/chamados/views.py:248

## Decisões implementadas

- **V1–V2.** Arquivados encaminha cada cartão à rota correspondente. O ticket acessível tem prioridade sobre o PK local, preservando o alias legítimo e o envelope de volta. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:261-268`
- **V3–V5.** A consulta respeita A1. O detalhe GLPI do titular apresenta os históricos remoto e local, inclusive os anexos locais. O formulário utiliza o `ticket_id` recebido pela rota. `app/chamados/views.py:260-302`, `app/templates/chamados/detalhe.html:109-131`
- **V6–V8.** Ambos os detalhes materializam as notas e chamam o escritor existente após renderização bem-sucedida do GET do titular. O filtro reúne a fotografia dos IDs, o chamado autorizado e o autor DP/RH. `app/chamados/views.py:248-253,291-302,579-582`
- **V9–V11.** Os nove REDs utilizam rotas reais, HTML devolvido e conferência dos carimbos persistidos. `app/chamados/tests/test_chamado_interno_colab.py:282-484`

## RED-CERTO

Motivos esperados de queda na BASE e mutantes a plantar pela sessão. Execução e morte efetiva dos mutantes [nao verificado].

| RED | Teste que mata | Motivo esperado da queda na BASE | [nao verificado]
|---|---|---|
| R1 | `test_gaveta_abre_local_e_ticket_com_origem` — linha 282 | Ausência do link por ticket. |
| R2 | `test_ticket_precede_pk_local_do_mesmo_titular` — linha 303 | Redirecionamento ao PK local sob colisão. |
| R3 | `test_comentario_usa_ticket_do_formulario_e_retorna_ao_ticket_em_colisao` — linha 323 | Action do formulário contém o PK local. |
| R4 | `test_detalhe_local_encerrado_antigo_carimba_so_o_chamado` — linha 344 | Nota apresentada permanece com carimbo nulo. |
| R5 | `test_detalhe_glpi_entrega_historicos_e_carimba_ids_locais_dp` — linha 361 | Nota local ausente do HTML. |
| R6 | `test_glpi_fora_do_ar_entrega_e_carimba_nota_local` — linha 388 | Nota local ausente durante indisponibilidade. |
| R7 | `test_detalhes_carimbam_apenas_fotografia_inclusive_com_chegada_concorrente` — linha 398 | Escritor de leitura não chamado. |
| R8 | `test_reabrir_detalhes_preserva_carimbo_autoria_e_estado` — linha 420 | Primeiro carimbo permanece nulo. |
| R9 | `test_so_get_do_titular_autorizado_carimba` — linha 437 | Controles de autorização permanecem válidos, mas o GET autorizado não carimba. |

Arquivo dos nove testes — `app/chamados/tests/test_chamado_interno_colab.py`.

## Defeitos a plantar

Em cada item, o trecho vigente aparece primeiro, seguido da substituição proposta.

**R1 — `app/templates/chamados/partials/_meus_arquivados.html:29`**

```django
{% if c.ticket_id_glpi %}{% next_para 'chamados:detalhe' c.ticket_id_glpi herdar=True da_pagina_pai=True origem=origem_arquivo %}{% else %}{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}{% endif %}
```

```django
{% next_para 'chamados:detalhe_local' c.pk herdar=True da_pagina_pai=True origem=origem_arquivo %}
```

**R2 — `app/chamados/views.py:264`**

```python
local_check = None if tem_ticket else chamados.filter(pk=ticket_id, ticket_id_glpi__isnull=True).first()
```

```python
local_check = chamados.filter(pk=ticket_id, ticket_id_glpi__isnull=True).first()
```

**R3 — `app/templates/chamados/detalhe.html:131`**

```django
{% url 'chamados:followup' ticket_id %}
```

```django
{% url 'chamados:followup' chamado.pk %}
```

**R4 — `app/chamados/views.py:582`**

```python
return _marcar_leitura_do_detalhe(request, resposta, chamado, colaborador, gestor, followups)
```

```python
return resposta
```

**R5 — `app/chamados/views.py:295`**

```python
'followups':     followups + followups_locais,
```

```python
'followups':     followups,
```

**R6 — `app/chamados/views.py:291`**

```python
followups_locais = [] if gestor else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

```python
followups_locais = [] if gestor or ticket is None else list(local.followups.select_related('autor_user').order_by('criado_em'))
```

**R7 — `app/chamados/views.py:251`**

```python
lado='colaborador', pk__in=[fu.pk for fu in followups],
```

```python
lado='colaborador',
```

A corrida insere a segunda nota imediatamente antes do escritor real, nos dois detalhes. `app/chamados/tests/test_chamado_interno_colab.py:398-417`

**R8 — `app/chamados/services/nota.py:138`**

```python
return FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
```

```python
return FollowupChamado.objects.filter(**filtro).update(
```

**R9 — mutantes independentes**

Sigilo dos internos — `app/chamados/services/janela_colab.py:52-53`

```python
return ChamadoColaborador.objects.filter(colaborador=colaborador).exclude(
    modulo_origem__in=MODULOS_INTERNOS)
```

```python
return ChamadoColaborador.objects.filter(colaborador=colaborador)
```

Titularidade — mesmo sítio.

```python
return ChamadoColaborador.objects.all().exclude(
    modulo_origem__in=MODULOS_INTERNOS)
```

Guarda administrativa — `app/chamados/views.py:249`

```python
if request.method == 'GET' and resposta.status_code == 200 and not gestor:
```

```python
if request.method == 'GET' and resposta.status_code == 200:
```

Guarda do GET — mesmo sítio.

```python
if resposta.status_code == 200 and not gestor:
```

Renderização anterior ao carimbo — `app/chamados/views.py:580-582`

```python
resposta = render(request, 'chamados/detalhe_local.html',
                  montar_contexto_detalhe(request, chamado, gestor, followups))
return _marcar_leitura_do_detalhe(request, resposta, chamado, colaborador, gestor, followups)
```

```python
_marcar_leitura_do_detalhe(request, JsonResponse({}), chamado, colaborador, gestor, followups)
return render(request, 'chamados/detalhe_local.html',
              montar_contexto_detalhe(request, chamado, gestor, followups))
```

O teste R9 inclui falha de renderização, seis internos, outro titular, gestores, redirecionamento e POST isolado. `app/chamados/tests/test_chamado_interno_colab.py:437-484`

## Testes vizinhos [nao verificado]

Zero expectativas anteriores alteradas. A fixture `_criar` recebeu o argumento opcional `pk` para montar a colisão determinística. `app/chamados/tests/test_chamado_interno_colab.py:97`

As novas expectativas derivam das frases do aval B **“abrir a conversa marca como lida”** e **“chamado com ticket e chamado encerrado, se contam e onde abrem”**. `app/docs/CORTES.md:2279`

## Contagem do diff

| Arquivo | Entradas | Saídas |
|---|---:|---:|
| `app/chamados/views.py` | 24 | 19 |
| `app/templates/chamados/detalhe.html` | 5 | 1 |
| `app/templates/chamados/partials/_meus_arquivados.html` | 1 | 1 |
| **Produção** | **30/130** | **21/130** |
| `app/chamados/tests/test_chamado_interno_colab.py` | 219 | 3 |
| **Testes** | **219/230** | **3/230** | [nao verificado]

Diff conferido com `git diff --check` e sintaxe Python conferida por AST. Resultado da suíte, RED antecedente, mutantes e APROVA-DIFF [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`app/chamados/views.py:248`, testemunha=`chamados_do_colab` e `FollowupChamado`, RED=R1–R9, quem-mais-le=L1–L6, juízes novos=0, padrão=Single Source of Truth e Single Writer Principle. `CLAUDE.md:63`, `app/chamados/services/nota.py:132-139`

**Perguntas de lei:** 0. `app/docs/CORTES.md:2279-2280`

## 27/12 16:33 · sessao c06a629b163c · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | commit f4e2cc52623f8940ba40dc57cf72f72ab59e67b5 | proximo: volta 2 de 2 do construtor | onde: app/escala/escopo.py:69

## BLOQUEIOS

**B7 — `no_key` abriu uma corrida de autorização.** O supervisor conclui a reconferência de um calendário exclusivo. Antes da gravação, o DP atribui esse calendário a uma pessoa de outra empresa por `/colaboradores/<cid>/vincular/folga/`. A FK pode confirmar. O editor então relê os vínculos e altera também a foto da pessoa invisível. `app/escala/views.py:684-728`, `app/colaboradores/views.py:255-270`, `app/escala/folgas.py:828-890`

- A mesma janela existe no aplicar calendário e no wizard, mediante atribuição concorrente de um tipo por `/colaboradores/<cid>/vincular/escala/`. `app/escala/views.py:768-793`, `app/escala/views_wizard.py:137-152`, `app/escala/services/cadastro_tipo.py:396,455`, `app/colaboradores/services/vinculo.py:324`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:486` com duas conexões e atribuição alheia entre a reconferência e a escrita. Exigir serialização ou recusa, preservando o retrato alheio.
- Mesma classe de B5, concorrência entre escritores. A trava integral anterior impedia a confirmação da FK (`x_4`, `app/escala/views.py:680-687`); a volta introduziu `select_for_update(no_key=True)` em `app/escala/views.py:684`.

**B8 — B6 permanece parcialmente aberto.** Criar 6x1 com folga semanal, retirar a folga pelo wizard de edição, vincular várias pessoas e abrir o Plano. Cada vínculo com previsão calculável acrescenta uma consulta de defeito. `app/escala/services/cadastro_tipo.py:164-168,265-266`, `app/escala/models.py:1107,1508-1517`, `app/escala/views_plano_folgas.py:125`

- RED: repetir a medição de `app/escala/tests/test_escopo_do_supervisor.py:396` com 6x1 sem folga definida. O teste atual força 5x2 na linha 397.
- Mesma classe de B6. Antes havia consulta por dia (`models.py:1359-1360`); agora permanece consulta por vínculo (`models.py:1516-1517`).

**B9 — O lote passou a denunciar célula alheia em data inválida.** DP transfere pessoa de B para A e cria vínculo a partir de D. A célula anterior a D conserva a geradora de B. Supervisor de A envia o vínculo novo com um dia válido e outro anterior a D. A presença da geradora invisível produz 404 integral. Sem ela, o dia inválido entra em `erros` e o válido segue. `app/colaboradores/views.py:427-436`, `app/colaboradores/services/vinculo.py:248-256,365,750-762`, `app/escala/views_plano_folgas.py:237-254`

- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:244`, com vigências consecutivas e duas datas da mesma pessoa. Exigir resposta independente da célula invisível na data inválida.
- Mesma classe de B2, exposição pela célula de outro vínculo. Antes a vigência precedia `previa_folgas`; agora a consulta da geradora antecede a validação da data. `app/escala/views_plano_folgas.py:237-250`

**B10 — Inversão Empresa/vínculo permanece nas travas da fatia.** DP altera o tipo de um vínculo existente com cobrança viva na janela, conservando o calendário. Detém o vínculo após `save()`. Supervisor edita o calendário, detém Empresa e espera aquele vínculo. O DP, na regeneração, espera Empresa. `app/colaboradores/services/vinculo.py:311-320,365`, `app/escala/escopo.py:51-56`, `app/ponto/portas/celula.py:290-301`

- RED: adaptar `app/escala/tests/test_escopo_do_supervisor.py:583` para os dois POSTs reais, coordenando a aquisição das linhas e exigindo conclusão de ambos.
- Mesma classe de B5. A inversão anterior era calendário/Empresa. Esta é Empresa/vínculo, e sobrevive à troca para `no_key`. `app/escala/views.py:684-690`, `app/escala/escopo.py:51-56`

## FILA

1. **Fatia 2:** B1, condição de não conceder edição ao perfil limitado. `x_3_o_que_entrava_na_volta.md:7`
2. **ESCOPO-POR-BASE:** B4, nome de calendário repetido. `app/escala/folgas.py:784-796`
3. **ESMERIL:** exclusão de variante denuncia filha oculta. `app/escala/views.py:513-514`
4. **ESCOPO-POR-BASE:** ordem de importação já apontada na x_4. `app/colaboradores/mixins.py:9`
5. **ESCOPO-POR-BASE:** ampliar prova dos perfis amplos. `app/escala/tests/test_escopo_do_supervisor.py:377-393`
6. **EC141/ESMERIL:** ciclo preexistente do serviço `salvar_tipo`, detalhado abaixo. `app/escala/services/cadastro_tipo.py:396,467`

## RESPOSTAS 1 A 9

1. B2 fecha o caso original na prévia e na confirmação das duas portas, com ressalva B9. B3 fecha nas quatro portas para alcance estável. B5 fecha o ciclo específico da FK do calendário, mas restam B7/B10. B6 permanece parcial. `app/escala/views_plano_folgas.py:166,237`, `app/escala/views.py:496,683,766`, `app/escala/views_wizard.py:133-147`
2. Célula sem geradora é admitida. Geradora encerrada da mesma pessoa e mesmo posto continua visível, pois não há filtro de `ativa`. Vínculo sem posto é vedado pelo modelo. Repetir pessoa em vínculos visíveis funciona, ressalvado B9. `app/escala/escopo.py:13-20,35-37`, `app/escala/models.py:1129`, `app/escala/views_plano_folgas.py:223-237`
3. Os predicados antecipados correspondem aos posteriores. O wizard preserva o campo quando presente, inclusive sob pai. O literal `'None'` seria limpeza no serviço, mas já recebia recusa na conferência posterior. A tela envia vazio. Não encontrei nova recusa por campo ignorado. `app/escala/views_wizard.py:49-72,135-147`, `app/escala/services/cadastro_tipo.py:197-208`, `app/templates/escala/_wizard_cal_select.html:3`
4. A carga conserva a resposta diária: mesmo município do vínculo, feriado nacional quando sem lugar, foto completa inclusive antiga, célula indexada por pessoa/dia independentemente da geradora. O defeito 6x1 conserva a resposta e a consulta individual. `_grid_ctx` tem um chamador de produção e dois testes diretos. `app/core/feriados.py:57-83,124-132`, `app/escala/models.py:1354-1363,1508-1517,1621-1641`, `app/escala/views_plano_folgas.py:70,88-125`, `app/escala/tests/test_plano_folgas_filtro.py:50,66`
5. Sim, B7. Na exclusão, a atribuição concorrente também pode confirmar entre a contagem e o `delete`, provocando recusa técnica. A referência permanece protegida por FK/PROTECT. RED concorrente sobre `app/escala/views.py:504-517`. `app/escala/models.py:1130`, `app/escala/services/cadastro_tipo.py:528-530`
6. O ciclo residual existe pelo wizard amplo: trava integral do tipo → regeneração espera Empresa. Em paralelo, DP vincula outra pessoa ao mesmo tipo → regeneração com cobrança viva detém Empresa → confirmação da FK espera tipo. A ordem já está registrada na EC141, antes desta fatia. `app/escala/services/cadastro_tipo.py:396,438,467`, `app/colaboradores/services/vinculo.py:324,365`, `app/ponto/portas/celula.py:293-301`, `app/docs/RELATO.md:25224`
7. DP, gerência, admin e supervisão ampla conservam o universo da escala. O número de consultas muda, sobretudo no Plano. Igualdade absoluta e medição dos quatro perfis contra o estado anterior [nao verificado]. `app/escala/escopo.py:15-16`, `app/escala/views_plano_folgas.py:88-99`, `app/escala/tests/test_escopo_do_supervisor.py:377-434`
8. R1–R5 possuem asserções que devem falhar na base. R5 exige alimentação e compara os dias. Os testes congelam a data, mas R2/R3 dependem de prazos reais de execução, especialmente a espera de oito segundos por bloqueio. `app/escala/tests/test_escopo_do_supervisor.py:244-281,395-468,554-609`
9. O diff fornecido não altera RBAC de produção, motor, folha ou batida. Reutiliza os juízes existentes. O prefetch de blocos possui consumidor no nome canônico. Órfão criado nesta volta não identificado. `app/escala/escopo.py:13-37`, `app/escala/views_plano_folgas.py:88,126`, `app/escala/models.py:507,993-996`

## NAO VERIFICADO

- Execução independente dos REDs, interleavings concorrentes, 34 mutantes, suíte, navegador HTTP real e igualdade da frota antes/depois [nao verificado]. [nao verificado]
- Anterioridade exata do commit da trava integral de `salvar_tipo` e confirmação independente do hash por Git [nao verificado]. [nao verificado]
- Ocorrência atual dos cenários na produção [nao verificado]. As sequências dos bloqueios foram verificadas estaticamente pelas portas citadas, conforme o critério de `CLAUDE.md:166-172`.

## 27/12 16:31 · sessao edd449d810e9 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · leitura · origem=Code

RESUMO: achado | proximo: palavra do Ronald e prova dirigida | onde: app/templates/core/partials/_supervisores_script.html:762

## 1. Os cinco testes [nao verificado]

### 1. `test_enderecos_abrem_os_dois_quadros_na_mesma_casca`

**TESTE — 1 queda.** [nao verificado]

O roteiro abre a página por diferentes endereços e ainda exige três quadros. A retirada de `dele` foi deliberada e consta da Lápide 84, autorizada pelo aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740. A página agora contém Supervisores e Postos. A gaveta contém os postos próprios e os candidatos. `app/core/tests/test_supervisao_campo.py:261-274`, `app/docs/LAPIDES.md:1064-1069`, `app/templates/core/partials/_supervisores_quadros.html:27,56`, `app/templates/core/partials/_supervisor_gaveta.html:17,27`.

O x_4 comprova a retirada entre a base `45d8f85dd` e o commit informado `2c48852539afd08fdae083c8a0fa13ae06184391`. A cópia não contém o histórico Git. O hash intermediário que realizou a retirada está [nao verificado].

### 2. `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca`

**TESTE — 6 quedas.** [nao verificado]

As verificações anteriores conferem a casca, o dia e os endereços da barra. A última cobrança ainda exige `dele`. São três combinações de casca e carimbo, multiplicadas por duas abas, explicando as seis quedas de x_1. `app/core/tests/test_supervisao_campo.py:277-298`.

O contrato correto dos dois quadros já está expresso em outro teste da própria obra. `app/core/tests/test_smoke_supervisao_campo.py:1727-1731`.

### 3. `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`

**TESTE — 2 quedas.** [nao verificado]

`turno_antes` existe nos **dois lados** da comparação.

- No resultado do navegador, é lido antes da abertura do posto. O x_2 mostra o valor `'0'`. `app/core/tests/test_smoke_supervisao_campo.py:284`.
- No esperado, também existe com valor `'0'`, mas aparece em outra posição do dicionário. `app/core/tests/test_smoke_supervisao_campo.py:1777-1778`.

O roteiro terminou, passou pela conferência dos pedidos e chegou à comparação dos dicionários. A divergência completa foi truncada. `app/core/tests/test_smoke_supervisao_campo.py:572-577,592-593`.

Há um erro demonstrável na expectativa final. A preparação cria Norte, Sul e Cais. Ana recebe Norte e Sul. Depois Bruno recebe Norte, além do Cais que já possuía. Ao final, o roteiro limpa a busca e desliga Com gente. Os três postos têm supervisor. Portanto, `outro` deve valer **3**, enquanto o esperado exige **2**. `app/core/tests/test_painel_campo.py:60-62`, `app/core/tests/test_smoke_supervisao_campo.py:522-524,1763,1773,323-326,1784`, `app/templates/core/partials/_supervisores_script.html:28-38`.

Se essa foi a única divergência efetiva do dicionário, [nao verificado].

### 4. `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`

**14 quedas, em três etapas distintas.**

**Teclado — 8 quedas. Causa provável no TESTE.** [nao verificado]

Tab alcançou o botão, pois o roteiro teria emitido outro erro caso não alcançasse. O Enter seguinte foi enviado pelo CDP com `key`, `code` e código numérico, sem `text`. O x_2 registra zero pedidos. O botão nativo abre a gaveta pelo evento de clique. O mesmo adaptador atende às duas cascas. `app/core/tests/test_smoke_supervisao_campo.py:888-909,115-135`, `app/templates/core/partials/_supervisores_linha.html:3`, `app/templates/core/partials/_supervisores_script.html:414-416`.

A confirmação de que a ausência de `text` explica a falha de ativação no Chromium da pista está [nao verificado].

**Mouse, `Prazo: alvo da mão` — 5 quedas.**

A gaveta abriu e recebeu foco. O roteiro acionou a marca da praça, mas a prévia permaneceu em zero. O próximo alvo era Dar, que permanece oculto enquanto nenhuma marca existe. É esse alvo que não apareceu. `app/core/tests/test_smoke_supervisao_campo.py:907-920`, `app/templates/core/partials/_supervisores_script.html:558-561`.

A hipótese localizada no TESTE é a medição das coordenadas durante a animação de 250 ms da gaveta. Há dois comandos assíncronos de mouse após uma única medição do alvo. `app/core/tests/test_smoke_supervisao_campo.py:898-904`, `app/templates/core/_drawer_generico.html:4,22`.

O movimento efetivo das coordenadas durante aqueles cliques está [nao verificado].

**Mouse, `Prazo: equipe` — 1 queda.**

Desta vez, Dar gravou, a página e a gaveta foram relidas e a carga passou para dois postos e uma pessoa. O roteiro tentou abrir a praça e o posto, mas nenhum GET do posto foi emitido. `app/core/tests/test_smoke_supervisao_campo.py:921-927`, `app/templates/core/partials/_supervisores_script.html:668-674`.

A perda ocorreu antes da leitura do posto. A causa específica do gesto perdido está [nao verificado].

O prazo de `alvo da mão` pertence exclusivamente ao ramo de mouse. O teclado caiu antes dessas etapas. A causa exata das seis quedas de mouse e eventual influência da carga da pista continuam [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:71-77,892-905`.

### 5. `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`

**Modo `linha` — 2 quedas. PRODUTO.**

O roteiro prende a transferência do posto, fecha sua gaveta e abre o Dia a dia pela linha do supervisor. Esse botão passou a abrir a gaveta completa. `app/core/tests/test_smoke_supervisao_campo.py:1061-1073`, `app/templates/core/partials/_supervisores_script.html:414-416,593-610`.

Quando o POST termina, o evento `postos:mudaram` atualiza a página e chama `relerHistorico`. A guarda da linha 762 encerra a função por reconhecer a gaveta do supervisor. Com isso, a atividade não é atualizada. O x_2 comprova a abertura, a releitura da página e a ausência do pedido posterior da atividade. `app/templates/colaboradores/partials/_gaveta_posto_script.html:188,250,267-271`, `app/templates/core/partials/_supervisores_script.html:758-767,785-791`.

Os outros modos com Histórico ou detalhe isolado passam por essa guarda. `app/templates/core/partials/_supervisores_script.html:763-767`.

**Modo `direta` — 2 quedas. Causa provável no TESTE.** [nao verificado]

É o único modo que tenta abrir o Histórico com Enter real enquanto a gaveta do posto está aberta. Tab alcança o botão e o mesmo envio CDP omite `text`. O x_2 registra `troca_direta=False` e nenhum GET do Histórico. A execução que confirmaria a causa está [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:1076-1091`, `app/core/views_painel_campo.py:60-61`, `app/templates/core/_drawer_generico.html:13-25`.

## 2. O usuário sente?

O defeito de produto demonstrado é o modo `linha`. A gerência pode ver a transferência aparecer nos quadros e continuar vendo a atividade anterior no Dia a dia do supervisor. `app/templates/core/partials/_supervisores_script.html:762,785-791`.

Ocorrência em produção e eventual defeito de interação física com mouse ou teclado [nao verificado].

## 3. Onde a leitura que passou errou [nao verificado]

- Conferiu alterações da última volta sem alcançar todas as cobranças antigas afetadas pela retirada de `dele` e pela nova definição de postos com supervisor. `app/core/tests/test_supervisao_campo.py:269,298`, `app/core/tests/test_smoke_supervisao_campo.py:1784`.
- Considerou D3 resolvido pela eliminação da releitura excedente, mas a guarda eliminou também a releitura necessária quando a abertura partiu do Dia a dia. `app/templates/core/partials/_supervisores_script.html:762`, `app/core/tests/test_smoke_supervisao_campo.py:1073,1107`.
- A prova de entrada real permaneceu sem execução certificada, conforme a própria ressalva de x_3. O caminho CDP precisava ser confirmado antes de concluir sua operabilidade. `app/core/tests/test_smoke_supervisao_campo.py:115-135,888-905`.

## 4. Menores acertos

Contagem de linhas físicas incluídas e retiradas. Os acertos de entrada real são candidatos pendentes de confirmação na prova.

| Arquivo e linha | Alteração | Produto +/− | Teste +/− | [nao verificado]
|---|---|---:|---:|
| `test_supervisao_campo.py:269` | Esperar `{'supervisores', 'postos'}` | 0 | 1/1 |
| `test_supervisao_campo.py:298` | Mesma expectativa | 0 | 1/1 |
| `test_smoke_supervisao_campo.py:1784` | Trocar `'outro': 2` por `'outro': 3` | 0 | 1/1 |
| `test_smoke_supervisao_campo.py:124` | Completar o envio CDP compartilhado | 0 | 1/0 |
| `test_smoke_supervisao_campo.py:898` | Esperar a gaveta assentar antes de medir o alvo | 0 | 1/0 |
| `_supervisores_script.html:762` | Restringir a guarda conforme a origem da abertura | 1/1 | 0 |
| `test_smoke_supervisao_campo.py:1144-1145` | Preparar a resposta parcial do Dia a dia | 0 | 1/2 |

**Teclado**, no adaptador compartilhado, logo após a leitura de `dados`. `app/core/tests/test_smoke_supervisao_campo.py:123-125`.

```js
if (method === 'Input.dispatchKeyEvent' && dados.type === 'keyDown' && ['Enter', ' '].includes(dados.key)) dados.text = dados.key === 'Enter' ? String.fromCharCode(13) : ' ';
```

Cobre Enter e Espaço, inclusive o modo `direta`. Eficácia [nao verificado].

**Mouse**, antes de `scrollIntoView`, para estabilizar a animação. `app/core/tests/test_smoke_supervisao_campo.py:898`.

```js
await esperar('gaveta parada', () => !document.getElementById('drawer-geral').getAnimations().length);
```

Acerto definitivo das duas manifestações de mouse [nao verificado].

**Histórico `linha`**, aproveitar a origem já guardada pelo código, cujo seletor identifica o botão Dia a dia. Isso permite utilizar a releitura parcial existente, preservando a cobrança D3 da abertura pelo nome. `app/templates/core/partials/_supervisores_script.html:314-330,607-610,762-767`, `app/core/tests/test_smoke_supervisao_campo.py:1798-1802`.

```js
if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

Na fixture, substituir as duas linhas da URL por uma. `app/core/tests/test_smoke_supervisao_campo.py:1144-1146`.

```python
url = detalhe + f'?dia={DIA}' + (f'&dia_lista={DIA}&q_lista={app}' if modo == 'detalhe' else '')
```

Permanece a cobrança de `n + 1` atividades.

**Total proposto**, incluindo os candidatos de teclado e mouse:

- Produto — 1 inclusão, 1 retirada. **2 linhas.**
- Testes — 6 inclusões, 5 retiradas. **11 linhas.** [nao verificado]

## 5. O teto

**Exige palavra do Ronald.** A volta autorizada era a última e o saldo informado é de duas linhas de produto e uma de teste. A ENTRADA-DE-OBRA determina que, estourado o teto, somente cabe reduzir ao que comporta o contrato ou encerrar pela saída existente. `CLAUDE.md:277-281`. [nao verificado]

| | Gasto informado em x_3 | Acerto proposto | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 28 | 2 | 30 | 30 |
| Testes | 109 | 11 | 120 | 110 | [nao verificado]

Só corrigir as duas cobranças de `dele` já consumiria quatro linhas de teste. [nao verificado]

A redução a uma parte independente e comprovadamente correta está [nao verificado]. A prova fornecida é da obra inteira e terminou vermelha. O PRINCÍPIO exige entrega obrigatória cumprida e suíte verde antes do pouso. `CLAUDE.md:166-178`. [nao verificado]

A PARADA 2 exige aval para atalhos ou supressão de testes. A PARADA 3 permite decidir pela lei existente dentro dos limites autorizados. `CLAUDE.md:193-203`. [nao verificado]

## 6. O que a prova precisa ter antes de outra leitura

- Hash efetivamente executado e diff completo, com a contagem de linhas confrontada com o novo aval. `CLAUDE.md:29-32,277-281`.
- Dicionários completos de esperado e recebido na queda de `turno_antes`, sem truncamento. `app/core/tests/test_smoke_supervisao_campo.py:592-593`.
- Evidência dos eventos reais de teclado e mouse, foco, alvo atingido, coordenadas e pedidos emitidos, nas duas cascas e quatro larguras. `app/core/tests/test_smoke_supervisao_campo.py:881-965`.
- Prova de que `linha` atualiza a atividade, `direta` abre o Histórico e D3 conserva seu limite de pedidos. `app/core/tests/test_smoke_supervisao_campo.py:1054-1153,1798-1802`.
- RED pela causa correta, mutantes pertinentes, cobranças de concorrência da volta 3 preservadas e suíte inteira verde no mesmo hash. `CLAUDE.md:22-25,175-178`. [nao verificado]

Execução dessas provas, banco, logs e produção [nao verificado].

## 27/12 16:31 · sessao e08a3f9492e9 · HE-GAVETA-CABECALHO-LEGIVEL · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | commit 8be35bb57cde6f6d35444fc5a59d98c5cfe4a126 | proximo: pouso | onde: app/chamados/tests/test_atalho_he_na_central.py:619

- **500 px:** os quatro cabeçalhos passam pela medição horizontal informada em r_v1. `app/chamados/tests/test_atalho_he_na_central.py:639-641`
- **Vertical:** os 28 px são altura mínima da célula de tabela. Duas linhas de 12 px, mais 5 px de padding e borda, fazem a linha crescer para pelo menos 29 px. `app/static/css/hasner-ponto.css:419-444`
- **Cascata:** a Central herda `base.html`, que carrega `hasner-ponto.css`. `app/templates/chamados/painel_gestao.html:1`, `app/templates/base.html:17`
- **RED:** ao restaurar `nowrap`, a largura integral do texto volta a disputar uma única linha. A medição captura esse excesso pelo motivo esperado. `app/chamados/tests/test_atalho_he_na_central.py:614-619`. Queda na BASE [nao verificado].
- **Fila 1 — ESMERIL:** conferir também os limites superior e inferior dos retângulos do texto. O teste atual mede somente largura. `app/chamados/tests/test_atalho_he_na_central.py:619`
- **Fila 2 — ESMERIL:** legibilidade no celular. A gaveta fica limitada a 92vw, as colunas encolhem e os demais títulos conservam `nowrap`. Testar larguras menores que 500 px. `app/templates/core/_drawer_generico.html:4-9`, `app/static/css/hasner-ponto.css:411-426`. Resultado visual [nao verificado].
- **Leitores:** único consumidor de produção localizado é a gaveta da Central. Os testes de links leem as células do corpo. `app/chamados/views.py:869`, `app/chamados/tests/test_atalho_he_na_central.py:80-88`
- **Escopo:** diff fornecido soma 2 linhas de produto e 16 de teste, dentro do teto. Texto, ordem, números, links e `data-fixed` preservados. `app/templates/chamados/partials/_he_da_central.html:5-22`, `app/chamados/tests/test_atalho_he_na_central.py:605-641`
- **7b:** nenhum bloqueio demonstrado no caso contratado de 500 px. Os dois saldos seguem ao ESMERIL. `CLAUDE.md:166-174`
- Identidade Git da cópia, execução do RED e aparência efetiva no navegador [nao verificado].

## 27/12 16:30 · sessao 53dee0cebd08 · - · - · origem=Ronald (tmux)

- `dele` saiu deliberadamente pelo aval CAMPO-GAVETA-DO-SUPERVISOR-2712-0740, itens 1, 5 e 7 (`app/docs/LAPIDES.md:1064-1069`). A página tem dois quadros (`_supervisores_quadros.html:27,56`), coerentes com o teste atualizado (`test_smoke_supervisao_campo.py:1727-1731`). O hash exato da retirada intermediária está [nao verificado], pois a cópia não contém `.git`. O x4 comprova a retirada entre a base e o hash final fornecidos.
- Corrigir os dois conjuntos esperados em `test_supervisao_campo.py:269,298` custa **+2/-2 testes, zero produto**. Uma falha no primeiro teste e seis no segundo decorrem dos respectivos laços e subtestes (`:263-269,280-298`). [nao verificado]
- `turno_antes` existe nos dois lados da comparação (`test_smoke_supervisao_campo.py:284,1778`). A ordem de inserção explica a apresentação truncada. O valor `outro: 2` esperado em `:1784` precisa ser `3`, pois Norte, Sul e Cais permanecem atribuídos (`:522-524,1763,1773`), e o roteiro retira ambos os filtros (`:323-326`). O contador considera todos os postos com dono (`_supervisores_script.html:28-43`). Custo **+1/-1 teste, zero produto**. O restante do diff truncado está [nao verificado]. [nao verificado]
- Só esses ajustes consomem seis linhas da métrica soma de inclusões e retiradas, diante de uma restante. A volta adicional depende da palavra do Ronald. A lei autoriza reduzir ao que cabe ou encerrar (`CLAUDE.md:231-233,277-281`), preservando os bloqueios e a suíte verde (`:166-178`). Não há prova de recorte independente apto ao pouso [nao verificado]. Retirar cobranças ou pular provas exige `!` (`:193-196`). [nao verificado]
- Antes da próxima leitura, exigir comparação integral dos dicionários, eventos e alvo efetivo dos gestos, pedidos e resultados por modo/casca/largura, RED pela causa correta, adversarial, mutantes e suíte inteira no hash candidato (`CLAUDE.md:22-25,175-178`; `.claude/skills/cura-e-selos/SKILL.md:31-37,50-54`).

## 27/12 16:29 · sessao ace895334466 · - · - · origem=Ronald (tmux)

- **Teclado e histórico `direta` — defeito provável do TESTE.** Tab alcança os botões, mas o adaptador CDP envia Enter sem `text`. Os dois erros precedem qualquer GET. Acrescentar no adaptador compartilhado o texto `String.fromCharCode(13)` para Enter e `' '` para Espaço no `keyDown`. **Teste +1/−0, produto 0.** Comportamento após a correção [nao verificado]. `app/core/tests/test_smoke_supervisao_campo.py:123-125,888-909,1079-1091`.

- **Mouse `alvo da mão` — defeito provável do TESTE.** A prévia zero comprova que o gesto anterior não marcou a praça. O botão Dar permanece oculto, causando o prazo seguinte. O teste mede a posição enquanto a gaveta pode estar animando durante 250 ms. Aguardar seu assentamento antes de medir, preservando o gesto real. **Teste +1/−0, produto 0.** `app/core/tests/test_smoke_supervisao_campo.py:898-920`; `app/templates/core/_drawer_generico.html:4,22`; `app/templates/core/partials/_supervisores_script.html:558-561`.

- **Mouse `equipe`, 360 px.** Os dois gestos seguintes retornam, mas nenhum GET do posto ocorre. Com o estado destravado, um clique entregue ao controle correto abriria o posto. O motivo preciso da perda do gesto [nao verificado]. Acrescentar ao adaptador a conferência de clique `isTrusted` no alvo para localizar a falha — **teste +3/−0**, além da estabilização anterior. `app/core/tests/test_smoke_supervisao_campo.py:921-927`; `app/templates/core/partials/_supervisores_script.html:668-674`.

- **Histórico `linha` — defeito do PRODUTO.** O botão Dia a dia passou a abrir a gaveta completa. A guarda de `relerHistorico` exclui essa gaveta e deixa a atividade antiga após o POST. Conservar `atividade` no contexto em `:609` e restringir a guarda de `:762` às aberturas pelo nome. Assim a seção Dia a dia usa a releitura parcial existente em `:767`, preservando o corte D3. **Produto +2/−2.** Adequar a URL da fixture em `:1144-1145` para a porta parcial, **teste +1/−2**. A cobrança de `n+1` permanece. `app/templates/core/partials/_supervisores_script.html:414-416,609,758-767`; `app/core/tests/test_smoke_supervisao_campo.py:1107,1143-1146,1798-1802`.

  O usuário vê o Dia a dia com a contagem anterior embora a transferência tenha sido gravada. `app/core/tests/test_smoke_supervisao_campo.py:1102-1108`.

## 27/12 16:28 · sessao 3d7755912f3b · - · - · origem=Ronald (tmux)

**Histórico — `linha`: defeito de produto.** O roteiro abre o Dia a dia enquanto o POST está preso. O clique agora abre a gaveta completa do supervisor. Liberado o POST, o evento atualiza os quadros, mas a guarda da linha 762 impede a atualização do Dia a dia. O x_2 confirma precisamente essa sequência e a ausência do último GET. As modalidades com Histórico e detalhe isolado passam pela guarda. `test_smoke_supervisao_campo.py:1061-1073,1094-1109`, `_supervisores_script.html:414-416,593-610,758-791`.

O usuário vê a contagem antiga de atividades mesmo após a mudança aparecer nos quadros. `_supervisores_script.html:762,785-791`.

Menor acerto preservando D3 e a cobrança de ausência de nova leitura da gaveta completa em `test_smoke_supervisao_campo.py:1802`:

- Produto, linha 762, +1/-1, usando a origem já guardada em `_supervisores_script.html:314-330,607-610`.

```js
if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

- Teste, linhas 1144-1145, +1/-2, preparar o parcial do Dia a dia que `atualizarAtividade` pede nas linhas 710,767. [nao verificado]

```python
url = detalhe + f'?dia={DIA}' + (f'&dia_lista={DIA}&q_lista={app}' if modo == 'detalhe' else '')
```

**Histórico — `direta`: defeito do teste de teclado.** Tab alcançou o botão, pois passou pela guarda de 1087. O x_2 registra `troca_direta=False` e nenhum GET de Histórico. O Enter enviado pelo CDP nas linhas 1080-1088 omite `text`; o botão nativo possui o `onclick` de abertura que incrementa a identidade antes do GET. `views_painel_campo.py:60-61`, `_drawer_generico.html:13-25`. Mesmo mecanismo da falha de teclado do supervisor. [nao verificado]

Menor acerto sugerido, teste, +1/-1, linha 1083: [nao verificado]

```js
dados: {type, key, code: key, windowsVirtualKeyCode: numero, text: key === 'Enter' && type === 'keyDown' ? '\r' : undefined}
```

Execução e confirmação da correção CDP [nao verificado].

## 27/12 16:26 · sessao 4af3b2ab3693 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: passo 2 de 4 | onde: app/chamados/views.py:248

A cópia contém o campo e a porta de escrita entregues pelo passo 1. A confirmação independente do hash informado ficou [nao verificado], pois a cópia não possui metadados Git. `app/chamados/models.py:1897`, `app/chamados/services/nota.py:90`

## 1. Como é hoje

| Porta | Funcionamento |
|---|---|
| Arquivados | Consulta o universo do titular, inclusive quando ele é gestor. O cartão sempre envia o PK local ao detalhe local, mesmo quando existe ticket GLPI. Não carimba. `app/chamados/views_arquivar.py:200-222`, `app/templates/chamados/partials/_meus_arquivados.html:29` |
| Detalhe local | Recebe `chamado_id`, exige ticket nulo e aplica o universo A1 para o titular. O gestor tem acesso administrativo. Mostra os followups locais em ordem cronológica. Não carimba. `app/chamados/views.py:382-393,574-577` |
| Detalhe GLPI | Recebe `ticket_id`, mas procura primeiro um chamado local sem ticket cujo PK seja igual ao número recebido. Se encontrar, redireciona. Caso contrário, verifica o acesso ao ticket e consulta o GLPI. Mostra os followups remotos. Não carimba. `app/chamados/views.py:248-297` |
| Comentário local | Recebe o PK local pelo POST do detalhe e delega à porta de resposta livre, que grava pela porta de notas. `app/chamados/views.py:571-572`, `app/chamados/services/acoes_chamado.py:354-355` |
| Comentário GLPI | O formulário envia `chamado.pk`, embora a porta espere `ticket_id`. A porta verifica o acesso do titular pelo ticket e grava o comentário remotamente. Não carimba mensagens locais. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334` |

**Colisão de identidade:** é possível pelo modelo, que possui campos independentes para PK e ticket GLPI. Se o ticket do chamado A coincide com o PK de um chamado B sem ticket, e ambos são acessíveis ao titular, hoje abre B. O comentário por aquele mesmo número pode atingir A. `app/chamados/models.py:52-53`, `app/chamados/views.py:251-261,311-327`

**Ocorrência dessa colisão em produção:** [nao verificado]. Os anexos fornecidos não trazem um par de identificadores que demonstre a colisão.

Existe ainda uma falha de apresentação no GLPI. O cliente remoto entrega dicionários com `id`, `data` e `conteudo`. A conversa local possui seus próprios identificadores e carimbos persistidos. `app/chamados/glpi_client.py:204-217`, `app/chamados/models.py:1887-1928`

## 2. Menor caminho

| Sítio | Cura |
|---|---|
| Cartão de Arquivados | Escolher a rota pelo campo existente `ticket_id_glpi`. Preservar `next_para`, origem e parâmetros de volta. `app/templates/chamados/partials/_meus_arquivados.html:29` |
| Detalhe GLPI | Consultar primeiro o ticket dentro do universo autorizado e reutilizar o objeto encontrado. Manter a compatibilidade existente do endereço por PK sem ticket quando não houver ticket acessível com aquele número. `app/chamados/views.py:248-282` |
| Conversa GLPI | Acrescentar as notas locais à conversa entregue ao titular, preservando o histórico remoto, inclusive os comentários anteriormente enviados ao GLPI. `app/chamados/views.py:271-297`, `app/templates/chamados/detalhe.html:82-116` |
| Detalhe local | Materializar os followups que já alimentam o contexto e chamar o escritor de leitura após renderizar a página. `app/chamados/views.py:393,574-577` |
| Comentário GLPI | Corrigir o argumento do formulário para `chamado.ticket_id_glpi`. A porta já recebe esse identificador e verifica o acesso correspondente. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334` |

As autoridades necessárias já existem.

- Universo do titular — `chamados_do_colab`. `app/chamados/services/janela_colab.py:49-53`
- Escritor de leitura — `marcar_lidas`, que aceita filtros ORM e preserva carimbos existentes. `app/chamados/services/nota.py:132-139`
- Apresentação da conversa local — relação `followups` e carregamento de `autor_user`. `app/chamados/views.py:393`
- Contexto de volta — `next_para` e `destino_volta`. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:257`

## 3. A corrida

A fotografia fica fixada na própria view, mediante materialização da lista de notas locais que será entregue ao template. Essa mesma lista fornece os PKs ao escritor após o `render` bem-sucedido. `app/chamados/views.py:393,574-577`, `app/chamados/services/nota.py:132-139`

A chamada deve restringir simultaneamente:

- `pk__in` aos IDs locais apresentados.
- `chamado__in` ao chamado aberto dentro de `chamados_do_colab(colaborador)`.
- `autor_tipo='dp_rh'`.
- `lado='colaborador'`.

O escritor existente acrescenta a condição de carimbo nulo. `app/chamados/services/nota.py:132-139`, `app/chamados/views.py:1241,1256`

Se uma segunda mensagem chegar depois da materialização, seu PK estará fora da fotografia. Ela continuará não lida até outra abertura que efetivamente a apresente. Mensagens legadas e automáticas classificadas como DP/RH conservam o regime existente de leitura, enquanto sua exclusão do número pertence ao passo 4. `app/chamados/services/nota.py:132-139`, `app/docs/CORTES.md:2279`

---

## 4. Pedido integral do construtor

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 2 de 4, volta 1 de 2  
APETITE: 1 passada, teto de **130 linhas de produção e 230 de teste**, somando entradas e saídas separadamente. Cabimento efetivo [nao verificado].   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: chamado comum antigo ou arquivado com ticket, identificador de produção [nao verificado] → abre a conversa correspondente ao ticket, apresenta as notas locais e carimba exclusivamente as entregues. `app/docs/CORTES.md:2279`, `app/chamados/views.py:248-297`

ARQUIVOS:

- `app/chamados/views.py`
- `app/templates/chamados/partials/_meus_arquivados.html`
- `app/templates/chamados/detalhe.html`
- `app/chamados/tests/test_chamado_interno_colab.py`

A lista proposta reutiliza as fixtures e os testes das portas reais existentes. `app/chamados/tests/test_chamado_interno_colab.py:92,156-265`

leitores:

- L1. Gaveta Arquivados e seu cartão. `app/chamados/views_arquivar.py:200-222`, `app/templates/chamados/partials/_meus_arquivados.html:29`
- L2. Detalhe local e contexto GET existente. `app/chamados/views.py:382-393,574-577`, `app/chamados/services/acoes_chamado.py:481`
- L3. Detalhe por ticket GLPI. `app/chamados/views.py:248-297`
- L4. Formulário de comentário e endereço de retorno. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:333`
- L5. Links por ticket já publicados pelo fio e pela tabela. `app/templates/chamados/fio_colaborador.html:291`, `app/templates/chamados/partials/tabela_chamados.html:46`
- L6. Universo A1 e carimbos persistidos. `app/chamados/services/janela_colab.py:49-53`, `app/chamados/models.py:1903`

escritores:

- E1. Carimbo pelo escritor único `nota.marcar_lidas`. `app/chamados/services/nota.py:132-139`
- E2. Comentário remoto pela porta GLPI existente. `app/chamados/views.py:327`, `app/chamados/glpi_client.py:219-230`
- E3. Resposta local pela porta de notas existente. `app/chamados/services/acoes_chamado.py:354-355`

decisoes:

- V1. O cartão da gaveta usa `detalhe_local(c.pk)` quando não há ticket e `detalhe(c.ticket_id_glpi)` quando há. Conservar o envelope de volta. `app/templates/chamados/partials/_meus_arquivados.html:29`
- V2. Na porta por ticket, resolver primeiro o ticket no universo autorizado. Reutilizar o resultado para o detalhe do titular. A compatibilidade do endereço antigo por PK local permanece quando inexiste ticket acessível com o número recebido. `app/chamados/views.py:248-282`
- V3. Conservar as guardas A1, inclusive os seis módulos internos e o outro titular. Preservar a consulta e as operações administrativas existentes. `app/chamados/services/janela_colab.py:30-53`, `app/docs/CORTES.md:2274,2280`
- V4. No detalhe GLPI do titular, entregar também os followups locais do chamado encontrado, inclusive na indisponibilidade do GLPI. Conservar o histórico remoto consultável para que os comentários anteriores continuem visíveis. `app/chamados/views.py:271-297`, `app/templates/chamados/detalhe.html:82-116`
- V5. O formulário de comentário GLPI envia o ticket verdadeiro à porta atual. A correção alcança o envio e o retorno para a conversa certa. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:301-334`
- V6. Nos dois detalhes, materializar os followups locais que serão apresentados. Após renderização bem-sucedida de GET do titular, chamar `nota.marcar_lidas` com os IDs dessa fotografia, universo A1, chamado correspondente e autor DP/RH. `app/chamados/views.py:289-297,393,574-577`, `app/chamados/services/nota.py:132-139`
- V7. Preservar carimbos antigos, inclusive na segunda abertura. GET administrativo, POST isolado, redirecionamento e resposta negada não efetuam esse carimbo do titular. `app/chamados/services/nota.py:132-139`, `app/docs/CORTES.md:2276,2280`
- V8. Permitir leitura dos chamados fechados, antigos e arquivados, mantendo seus estados e suas operações atuais. `app/chamados/services/janela_colab.py:49-53`, `app/templates/chamados/detalhe.html:122-153`
- V9. A fotografia do GET nativo e das portas unitária e em lote pertence ao passo 3. O predicado, o número e a gaveta marcada pertencem ao passo 4. `app/api/views.py:1032`, `app/chamados/views.py:1234-1258`, `app/chamados/services/pergunta_no_app.py:146-161`

RED:

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| R1. Gaveta com chamado local e chamado com ticket | Cada cartão abre sua conversa, com origem de volta preservada | Restaurar link local incondicional. `app/templates/chamados/partials/_meus_arquivados.html:29` |
| R2. Dois chamados comuns do mesmo titular, um com ticket igual ao PK do outro | URL por ticket abre o chamado com ticket. URL local explícita abre o outro | Restaurar prioridade do PK local. `app/chamados/views.py:252-261` |
| R3. Comentário pelo formulário renderizado, com PK diferente do ticket | GLPI recebe o ticket correto. O retorno abre a conversa correspondente, inclusive sob colisão | Restaurar `chamado.pk` no formulário. `app/templates/chamados/detalhe.html:127`, `app/chamados/views.py:327-333` |
| R4. Detalhe local antigo e encerrado | Nota DP entregue recebe carimbo. Nota alheia e carimbo antigo são preservados. Estado permanece encerrado | Omitir escritor ou retirar restrição ao chamado. `app/chamados/views.py:574-577` |
| R5. Detalhe GLPI com notas locais e histórico remoto | Ambos são consultáveis. Apenas IDs das notas locais DP/RH apresentadas recebem carimbo | Entregar somente followups remotos ou usar seus identificadores no carimbo. `app/chamados/views.py:271-297` |
| R6. GLPI indisponível, chamado local autorizado com ticket | Página continua mostrando e carimbando as notas locais entregues | Condicionar notas locais ao sucesso da chamada remota. `app/chamados/views.py:270-288` |
| R7. Corrida parametrizada nos dois detalhes | Inserir a segunda mensagem após a fotografia. A primeira aparece e é carimbada. A segunda fica ausente do HTML e com carimbo nulo | Retirar `pk__in`, carimbando pelo chamado inteiro. `app/chamados/services/nota.py:132-139` |
| R8. Repetição de abertura | Mesmo carimbo anterior, sem alterar estado nem autoria | Retirar a condição de carimbo nulo da porta existente. `app/chamados/services/nota.py:137-139` |
| R9. Seis internos, outro titular, gestor e POST isolado | Internos e chamado alheio continuam inacessíveis ao titular. Gestor mantém seus poderes. Nenhuma dessas aberturas carimba leitura do titular | Retirar guarda A1, retirar guarda de gestor ou carimbar antes da decisão de retorno. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/views.py:250,390,395` |

A corrida deve ser determinística, inserindo a mensagem imediatamente antes da chamada real ao escritor, depois de materializado o contexto. Conferir o HTML retornado e o banco de teste. `app/chamados/views.py:574-577`, `app/chamados/services/nota.py:132-139`

perguntas de lei: 0

**PROIBIDO:** arquivo fora de ARQUIVOS, juiz novo, segundo resolvedor de identidade, segundo escritor de leitura, lista paralela de internos, alteração de histórico, novo import dentro de função, alteração de poderes administrativos, janela, API nativa, portas de carimbo em lote, contadores, motor, ponto/, folha/, afrouxar testes, rodar suíte pelo construtor, criar `__pycache__`, usar `py_compile` ou fazer commit. `CLAUDE.md:8-36`, `app/docs/CORTES.md:2276-2280`

**ENTREGA:** r.md com RESUMO na primeira linha, decisões e RED com arquivo:linha, motivo da queda na BASE, trecho literal antes/depois de cada defeito plantado, teste que o mata e contagem ± separada. A sessão executa RED-CERTO, mutantes, volta intermediária, suíte inteira, verificador Codex e opus final com APROVA-DIFF. O pouso é integrado aos quatro passos. `CLAUDE.md:150-177`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`, `app/docs/CORTES.md:2277-2281`

LEI-AKITA: origem=app/chamados/views.py:248, testemunha=chamados_do_colab e FollowupChamado, RED=R1–R9, quem-mais-le=L1–L6, juizes novos=0, padrao=Single Source of Truth e Single Writer Principle. `CLAUDE.md:63`, `app/docs/GLOSSARIO.md:11-12`

---

## 5. Testes vizinhos [nao verificado]

### Portas e leitores de fonte

| Teste | Conferência exigida | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:156-165,216-265` | Preservar alias local legítimo, negação dos internos, comentário por ticket e acesso aos comuns antigos e arquivados. Acrescentar colisão e carimbos. |
| `app/chamados/tests/test_chamado_interno_colab.py:184-214,317-354` | Preservar ausência de acesso sem vínculo e operações administrativas. |
| `app/core/tests/test_selo_volta_ao_contexto.py:510-550` | Renderiza o cartão de Arquivados e confere o envelope de volta. |
| `app/core/tests/test_selo_volta_ao_contexto.py:608-615` | Lê a AST e exige que a saída do ramo de alias encaminhe a query pelo empacotador. |
| `app/colaboradores/tests/test_volta_calendario_chamado.py:169-192` | Alias, origem, parâmetros e percurso webview. |
| `app/chamados/tests/test_bo_rotulo_encerrado.py:313-341,368-374` | Detalhe GLPI disponível e indisponível, template correspondente e rótulos. |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:401-467` | Preservar links de resposta, distinção entre gestor e titular e encaminhamento à aba correta. |
| `app/chamados/tests/test_selo_acoes_orfas.py:51-99` | Preservar as ações do detalhe local e seus controles de autorização. |
| `app/chamados/tests/test_porta_nota_do_fio.py:61-105,235-240` | Varredura da fonte, escritor único, classificação explícita e idempotência. |
| `app/core/tests/test_contract_portas.py:20-51` | Preservar as portas existentes e seus nomes. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:504-506` | Preservar o censo das portas de chegada e exibição de perguntas. |

### Selos de posição e número de linha

- `app/chamados/tests/e4b_c12_ast.py:18-29` — algumas identidades têm número de linha fixo em `models.py`. O conjunto proposto evita mexer nesse arquivo.
- `app/chamados/tests/e4b_c12_verificar.py:85-98,144-163` — as identidades dos sítios de fecho são recuperadas por texto e ordinal. Preservar ambos.
- `app/chamados/tests/test_e4b_c12_selo.py:22-36,154-163` — nove sítios nominais e inventário de escritores nas migrations.
- `app/core/tests/test_selo_volta_ao_contexto.py:129-134,608-615` — percorre funções por localização AST e inspeciona a estrutura do alias.

### Tetos de consultas

| Teste | Teto ou propriedade | [nao verificado]
|---|---|
| `app/chamados/tests/test_chamado_interno_colab.py:380-392` | Duas consultas para a janela do titular. |
| `app/chamados/tests/test_rotulo_do_estado_um_nome.py:287-297` | Mesma quantidade de consultas para um e cinco cartões. |
| `app/core/tests/test_selo_performance.py:118,145,153` | Placar 36, painel 54 e modal 92 consultas. |
| `app/core/tests/test_selo_performance.py:278-279` | Navbar com lavra 3 e sem lavra 12 consultas. |
| `app/chamados/tests/test_resolver_lista.py:395-425` | Custo constante para 1/50/51 casos. |
| `app/chamados/tests/test_resolver_lista_autoridades.py:823-831,854-881,914-942` | Consultas limitadas por carga e leitura em memória. |

A nova leitura local do detalhe GLPI deve custar uma carga de followups com os autores associados e um UPDATE em conjunto. No detalhe local, a materialização reaproveita a consulta existente. A medição efetiva desses custos está [nao verificado]. `app/chamados/views.py:393`, `app/chamados/services/nota.py:137-139`

### Expectativas que mudam de propósito

- O detalhe do titular passa a carimbar as mensagens exibidas, pela frase **“abrir a conversa marca como lida”**. `app/docs/CORTES.md:2279`
- O cartão e o comentário passam a levar ao chamado correto, pela exigência **“chamado com ticket e chamado encerrado, se contam e onde abrem”**. `app/docs/CORTES.md:2279`
- Os testes do carimbo global do GET nativo e das portas em lote permanecem com as expectativas atuais durante este passo. A emenda correspondente entra no passo 3. `app/chamados/tests/test_chamado_interno_fatia2.py:149-182`

Nenhum afrouxamento dos selos citados está autorizado pelo B. O resultado efetivo da bateria permanece [nao verificado].

## 6. O que muda para o titular

- **Arquivados:** o cartão com ticket passa a abrir a conversa correspondente. `app/templates/chamados/partials/_meus_arquivados.html:29`
- **Detalhe local:** abrir a conversa passa a marcar as mensagens apresentadas como lidas, inclusive em chamado encerrado. `app/chamados/views.py:382-393,574-577`
- **Detalhe GLPI:** passa a mostrar também as mensagens locais do DP e a carimbar sua leitura. `app/chamados/views.py:271-297`
- **Comentário GLPI:** a mensagem passa a ser enviada ao ticket da conversa aberta. `app/templates/chamados/detalhe.html:127`
- **Meu Atendimento, app nativo e ícone da PWA:** as alterações de apresentação e do número estão programadas para os passos 3 e 4. `app/chamados/views.py:1234-1258`, `app/chamados/services/pergunta_no_app.py:146-161`

## 7. Lei

Zero perguntas de lei.

- **SIGILO A1** define o universo e os poderes administrativos. `app/docs/CORTES.md:2274`
- **SIGILO B** determina leitura, alcance dos chamados encerrados e com ticket e autoria das mensagens. `app/docs/CORTES.md:2279-2280`
- **LEI-AKITA** determina cura na origem, escritor único e RED antecedente. `CLAUDE.md:8-36`
- **PARADA 5** permite decidir autonomamente o encaixe técnico das portas existentes. `.claude/skills/paradas-e-avais/SKILL.md:40-48`
- **Emenda de ordem** estabelece que B espera somente a LISTA. `app/docs/CORTES.md:2592`

A resolução da colisão e a fotografia dos IDs são decisões técnicas cobertas por essas leis. `CLAUDE.md:197-208`

Leitura encerrada. Nenhum arquivo alterado, nenhuma suíte executada. Certificação do código e ocorrência de colisão em produção [nao verificado]. [nao verificado]

## 27/12 16:25 · sessao 2eb06e7875a6 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: construir B1c com a montagem unica e provar a cobertura lavrada | onde: app/folha/export.py:804-859

A solução cabe em dois arquivos de produção da Folha. O achado principal é que o objeto do ensaio ainda não passa diretamente pelo montador mensal. Outro achado é a limitação da prova de que uma HE recém-autorizada já chegou à lavratura. `app/folha/export.py:832-841`, `app/ponto/services/gestao_he.py:15-26`.

## 1. A fonte

| Função existente | O que entrega | Onde |
|---|---|---|
| `periodo_da_rescisao` | Início da competência, desligamento e fim da competência da empresa. | `app/folha/services/rescisao.py:12-16` |
| `soma_do_periodo` | Soma de cada rubrica diária até a data final, sem ajuste mensal de DSR ou banco. | `app/ponto/services/dia_pago.py:836-914` |
| `linhas_do_periodo` | Dicionário de datas e respectivas linhas `DiaPago`. | `app/ponto/services/dia_pago.py:917-940` |
| `soma_da_competencia` | Soma arredondada das rubricas, com possibilidade de recorte diário. | `app/ponto/services/dia_pago.py:621-640` |
| `datas_falta_janela` | Datas das ausências decididas que efetivamente descontam. | `app/folha/export.py:169-183` |

**`soma_do_periodo` já acusa ausência de cobertura**, distinguindo `sem_lavratura` de `sem_apuracao`. Entretanto, uma única linha diária na competência tocada basta para satisfazer sua cobertura padrão. Um buraco entre dias lavrados passa despercebido por essa função. `app/ponto/services/dia_pago.py:847-862,893-914`.

O que entra do `ler_diario` do ensaio, pela decisão 1 de x_4, é precisamente a composição:

```text
esperados = datas da grade que exigem lavratura
          ∪ datas de faltas decididas
          ∪ datas de turnos fechados

faltantes = esperados − datas das linhas lavradas
```

As autoridades desses conjuntos já existem:

- `grade_da_celula` e `por_dia_da_grade`. `app/escala/services/leitor_celula.py:494-533`, `app/ponto/services/dia_pago.py:386-422`.
- `datas_falta_janela`. `app/folha/export.py:169-183`.
- `turnos_do_colab`, com `ate=agora` e a data da jornada. `app/ponto/turnos.py:1864-1886`.
- `linhas_do_periodo`, para conferir a presença de cada dia. `app/ponto/services/dia_pago.py:917-940`.

O trabalho novo é reunir essas respostas, devolver as datas faltantes e projetar os campos lavrados num objeto para o TXT. A gaveta já utiliza a soma recortada, mas seu leitor tem também caminhos para o fechamento da competência. Convém chamar diretamente a fonte diária. `app/relatorios/cartao_pela_celula.py:326-378`.

## 2. A montagem

O ensaio fornece `status=None` e omite `colaborador_id`. O montador exige ambos, aceitando os estados `aberto` e `aprovado`. `app/folha/export.py:801-843`, anexo x_5.

O objeto em memória precisa conter:

- `colaborador`, `colaborador_id`, `mes`, `ano` e `status='aberto'`.
- Os campos de `CAMPOS_DIA`, com as rubricas separadas e já arredondadas.
- Um item individual de entrada passado por `itens=`.

`app/folha/export.py:388-474,804-859`, `app/ponto/services/dia_pago.py:33-46`.

**Alteração mínima proposta:** acrescentar `faltas_por_colaborador=None` como parâmetro nomeado de `montar_linhas_export`. A rescisão recebe a data final, obtém as faltas recortadas uma vez e entrega essas mesmas datas ao montador. O caminho padrão conserva a chamada existente a `datas_falta`. Isso também evita uma segunda consulta das faltas usadas na conferência de cobertura. `app/folha/export.py:169-185,853-858`.

Um segundo parâmetro opcional pode receber os diagnósticos de rubricas ausentes, dentro do próprio laço de montagem. O ensaio recusa essa situação e o mensal atualmente ignora eventos sem rubrica mapeada. `app/folha/export.py:845-858,1156-1164`, anexo x_5.

### Chamadores atuais do montador

| Chamador | Onde |
|---|---|
| Geração pela tela | `app/folha/views.py:311` |
| Conferência do TXT vigente | `app/folha/export.py:771` |
| Validação do PDF | `app/folha/validacao_pdf.py:66` |
| Vigia do TXT | `app/folha/services/vigia_txt.py:232` |
| `regerar_txt_dominio` | `app/folha/management/commands/regerar_txt_dominio.py:93` |
| `simular_folha` | `app/folha/management/commands/simular_folha.py:134` |
| Materialização do passivo | `app/chamados/management/commands/materializar_passivo_validado.py:293` |

Todos podem conservar as chamadas atuais e o retorno `(linhas, entra_set)`. O selo que extrai o montador por AST também depende desse formato. `app/folha/tests/_inventario_c3_mutantes.py:259-294,477-494`.

## 3. O arredondamento

O mensal arredonda separadamente:

```python
fechamento.horas_atraso = round(max(resultado.horas_atraso - _usados / 60, 0), 2)
fechamento.horas_saida_antecipada = round(resultado.horas_saida_antecipada, 2)
```

`app/ponto/services/fechamento.py:1286-1287`.

Esse trecho mora em `app/ponto/`. A função de arredondamento usada ali é a própria `round` do Python. A função compartilhada que **compõe a rubrica 8069** é `rubrica_atraso_parcial`, em `app/folha/export.py:400-417`.

A rescisão arredonda cada soma antes de entregar o objeto ao montador. O crédito parcial já está atribuído à lavratura do dia. A composição da 8069 será chamada pelo montador existente. `app/ponto/services/dia_pago.py:279-283`, `app/folha/export.py:465-466`.

Exemplo pela regra aprovada:

- Atraso de 1 minuto → 0,02 h.
- Saída antecipada de 1 minuto → 0,02 h.
- Rubrica 8069 → **0,04 h**.

É possível fazer isso sem alteração em `app/ponto/`. `app/ponto/services/dia_pago.py:621-640`, `app/folha/export.py:400-417`.

## 4. Os ramos do mensal que mudam o número

| Ramo | O que o objeto em memória precisa fornecer |
|---|---|
| Isento do art. 62 | O colaborador real, para `isento_ponto` suprimir os eventos de horas. O tratamento separado do bloco de faltas continua sendo o do montador. `app/folha/export.py:431-437,853-858` |
| Feriado em 12x36 | Colaborador, competência e parcelas distintas de HE100 total e HE100 feriado. O leitor de ciclo e cláusula da CCT usa o fim da competência. `app/folha/export.py:341-382,437-441` |
| Feriado classificado no mensal | `mes` e `ano` da competência original. Desde 11/2026, salvo competência guardada, prevalece a classificação já lavrada. `app/folha/export.py:385-397,1192-1198` |
| Folga trabalhada | `horas_folga_trabalhada`, separada das HE50 e HE100. `app/folha/export.py:454-459` |
| Noturno | `horas_noturnas` e os totais de HE. As variantes noturnas da HE são subconjuntos e não geram linhas adicionais. `app/folha/export.py:442-453,460-461` |
| Intrajornada | `horas_intra_indenizada` lavrada, emitida pela rubrica própria. `app/folha/export.py:462-463` |

A competência do objeto deve continuar sendo a do desligamento mesmo quando a data final da parcial cai no mês civil anterior. `app/folha/services/rescisao.py:12-16`, `app/folha/export.py:341-397`.

## 5. Os buracos

| Caso | Resposta pela decisão 1 |
|---|---|
| Folga sem linha e sem ocorrência | Dia dispensado da cobertura. Folga trabalhada com turno fechado exige linha. `app/ponto/services/dia_pago.py:386-422`, `app/ponto/turnos.py:1864-1886` |
| Antes da admissão | Dia fora da grade. A ausência de linha não constitui buraco. `app/escala/services/leitor_celula.py:49-71` |
| Férias e afastamento | O tratamento da ausência vem da grade e do catálogo. Se participa dos mapas da grade, exige linha, inclusive de valor zero. Férias não se transformam em falta. `app/ponto/services/dia_pago.py:398-422`, `app/folha/export.py:169-183,207-214` |
| Dia sem célula | Sem ocorrência exigível, fica informativo. Com falta decidida ou turno fechado, exige lavratura. A saída sem célula e sem batida se resolve no veredito B1d, conforme x_3. `app/escala/services/leitor_celula.py:526-533`, `app/folha/export.py:1470-1486` |
| Turno atravessando meia-noite | A jornada pertence ao dia inicial. O corte é pela data do turno e pelo instante de encerramento, conservando a saída da madrugada seguinte. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1864-1886,2006-2151` |
| Dois desligamentos da mesma pessoa | Cada desligamento tem sua identidade e seu recorte. A tabela já distingue `(colaborador, data_demissao)`. Se ambos caírem na mesma competência, os intervalos podem se sobrepor pela regra escrita. A decisão 1 não prescreve dedução de uma rescisão anterior. `app/folha/services/rescisao.py:12-16`, `app/folha/models.py:270-289` |

A reconstrução histórica de dois desligamentos pelo cadastro atual e sua ocorrência em produção estão [nao verificado].

Há dois cuidados adicionais:

- Sem nenhuma linha diária, preservam-se os motivos de número indisponível do ensaio. Uma linha lavrada com zero é evidência diferente da ausência de linha. `app/ponto/services/dia_pago.py:836-914`.
- Para a saída com batida sem conta, inclusive batida órfã, existe `dia_das_batidas`. O tratamento desse caso no veredito pertence ao B1d. `app/ponto/turnos.py:3041-3069`, anexo x_3.

### A HE que ficou de fora

A leitura individual disponível é `dias_na_janela`, complementada por `pendencias_he_da_janela` e `estado_por_dia`. Cada ponta traz repetido o total de minutos do dia, que deve ser contado uma vez. `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/folha/porta_export.py:157-204`, `app/ponto/services/gestao_he.py:69-105`.

A autorização posterior à última lavratura pode ser identificada pela ausência da linha ou pela comparação dos carimbos. Existe uma limitação na prova inversa. O `DiaPago` não guarda a origem dos minutos de HE e seu carimbo também pode mudar por alterações de grade ou furo. `app/ponto/models.py:379-385,1356-1374`, `app/ponto/services/gestao_he.py:15-26`, `app/ponto/services/dia_pago.py:596-615,738-750`.

A identificação exata de todas as autorizações ainda não refletidas no dinheiro está [nao verificado]. É um achado técnico a provar no lote.

---

## 6. PEDIDO PRONTO DO CONSTRUTOR

PAPEL: construir  
OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1c, fonte lavrada e montagem da rescisão de uma pessoa.  
APETITE: 1 passada, até 600 linhas de alteração, com no máximo 180 de produção e 420 de teste, contando entradas e saídas. A fatia 1 inteira tem 2 voltas de correção. Teto proposto nesta leitura.   [nao verificado]
BASE: @H@. COPIA: @W@. Base do B1b.  
x_1: contrato, que manda. x_2: pedido anterior do B1c. x_3: emenda da prévia, P-1 a P-3. x_4: decisões da sessão, especialmente decisão 1. x_5: ensaio dos números lavrados aprovados. x_6: modelo de forma do B1b.

CASO-DE-ORIGEM: pessoa desligada com 90 minutos de HE50 lavrados até a saída, 13 horas lavradas depois e uma falta decidida de cada lado da saída → 1,50 h de HE50 e uma falta com sua data no TXT da rescisão. `app/ponto/services/dia_pago.py:836-940`, `app/folha/export.py:169-221,454-454`.

ARQUIVOS: `app/folha/services/rescisao_txt.py` (novo), `app/folha/export.py`, `app/folha/tests/test_rescisao_txt.py` (novo). O módulo próprio preserva a importação leve do serviço atual exigida pelos testes puros. `app/folha/services/rescisao.py:1-5,91-101`, `app/folha/tests/test_rescisao_periodo.py:35-75`.

leitores:
- `app/folha/services/rescisao.py:12-16` — período da rescisão.
- `app/relatorios/cartao_pela_celula.py:37-39,335-350` — limite de ontem e leitura parcial lavrada.
- `app/ponto/services/dia_pago.py:33-46,836-940` — campos diários, soma recortada, silêncios e linhas por data.
- `app/escala/services/leitor_celula.py:494-533` e `app/ponto/services/dia_pago.py:386-422` — grade e datas exigíveis.
- `app/ponto/turnos.py:1864-1886,2006-2151` — turnos e encerramento.
- `app/folha/export.py:169-185,215-221` — faltas decididas e bloco de faltas.
- `app/ponto/services/fechamento.py:1233-1289` — precisão das parcelas mensais.
- `app/folha/export.py:388-474,804-859` — eventos e montagem única.
- `app/folha/export.py:23-45,266-309,1156-1164` — integração, linha, validador e rubricas.
- `app/colaboradores/services/cadastro.py:53-60` — código Domínio numérico.
- `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/folha/porta_export.py:157-204` e `app/ponto/services/gestao_he.py:69-105` — dias, minutos e estado da HE.
- `app/folha/export.py:1391-1403,1431-1486` — informativo do desligado.

escritores:
- Nenhum escritor novo. A função do TXT devolve dados em memória. `app/folha/export.py:811-813`.
- A lavratura continua sendo o dado de autoridade pela L-095. `app/docs/LEIS.md:115`.

decisoes:
- C-1. A função individual recebe a pessoa, a data final e o instante `agora`. A competência vem de `periodo_da_rescisao`. Soma somente as linhas diárias da versão motor entre o início da competência e a data final, inclusive. Preserva os motivos `sem_lavratura`, `sem_apuracao` e `sem_linha_diaria`. `app/folha/services/rescisao.py:12-16`, `app/ponto/services/dia_pago.py:836-914`.
- C-2. Cobertura pela decisão 1 de x_4. União das datas dos mapas de `por_dia_da_grade(grade_da_celula(...))`, das faltas decididas e dos turnos fechados. Compara com `linhas_do_periodo`. Qualquer dia esperado ausente torna o número indisponível, com a data e o motivo. `app/ponto/services/dia_pago.py:386-422,917-940`, `app/folha/export.py:169-183`, `app/ponto/turnos.py:1864-1886`.
- C-3. Projeta em memória o colaborador real, seu id, mês, ano, status aceito pelo montador e campos lavrados. Passa o item individual por `itens=` e o objeto por `fechamentos=`. A classificação mensal continua na sua porta. `app/folha/export.py:801-859,987-990`.
- C-4. Arredonda cada parcela de horas para duas casas depois da soma diária do período. A 8069 usa a mesma `rubrica_atraso_parcial` do mensal. Os campos de grade conservam sua unidade em minutos. `app/ponto/services/fechamento.py:1286-1289`, `app/ponto/services/dia_pago.py:33-46`, `app/folha/export.py:400-417,465-466`.
- C-5. Acrescenta a `montar_linhas_export` um parâmetro nomeado opcional com as faltas por colaborador já recortadas. O montador conserva a chamada atual de `datas_falta` quando o parâmetro está ausente. A mesma lista de datas serve à cobertura e ao bloco de faltas. `app/folha/export.py:169-185,853-858`.
- C-6. Usa o montador único para todas as rubricas, inclusive isenção, feriado 12x36, feriado classificado, folga, HE, noturno, intrajornada e 8069. O mês e o ano são os da competência original. `app/folha/export.py:341-474,840-859`.
- C-7. Valida código ausente, não numérico e largura inválida, integração, rubrica ausente e layout. A ausência de mapa é diagnosticada no próprio laço de montagem, por opção da rescisão, preservando o comportamento padrão. Sem linhas, devolve o motivo de ausência de evento a lançar. `app/folha/export.py:23-45,266-309,845-858,992-1001,1156-1164`.
- C-8. P-1 e P-2 de x_3. Uma função de montagem para parcial e final, diferenciadas pela data final. Usa `ate_ontem`. Passada a saída com o último dia ainda por lavrar, a data final da parcial é a véspera da saída. O B1d decidirá quando essa condição se aplica. `app/relatorios/cartao_pela_celula.py:37-39`, `app/folha/services/rescisao.py:12-16`.
- C-9. Só incluir turno encerrado. Os dias ainda em curso vêm do leitor de encerramento, que pode receber os turnos já carregados. Se a borda da parcial ainda estiver em curso, recua ao último dia encerrado e informa o motivo. Folga trabalhada com par fechado conserva seu valor. Sem dia encerrado no recorte, devolve a informação correspondente. `app/ponto/turnos.py:1864-1886,2006-2151`.
- C-10. P-3 de x_3. A função devolve linhas, data final aplicada, recusas e dias e minutos que ficaram de fora. A HE sem decisão vem dos leitores existentes, agrupada por dia, sem duplicar pontas. Decisão vigente de recusa deixa de ser pendência. Autorização ainda não refletida no lavrado aparece com esse motivo. `app/folha/porta_export.py:157-255`, `app/ponto/services/gestao_he.py:69-105`, `app/ponto/models.py:1356-1374`.
- C-11. Provar a identificação da autorização posterior à linha lavrada. Conferir também se a presença de carimbo mais recente sustenta a conclusão sobre o dinheiro. Registrar eventual limitação técnica com o caso reproduzível. A origem dos minutos não está individualizada no `DiaPago`. `app/ponto/services/gestao_he.py:15-26`, `app/ponto/services/dia_pago.py:596-615,738-750`.
- C-12. O informativo de dia sem decisão usa a leitura existente. No agendado, informar sua indisponibilidade quando a porta atual exige desligamento efetivado. A alteração P-5 para o dia da saída fica no B1d. `app/folha/export.py:1391-1403,1470-1486`.
- C-13. Mantém a ordem, as linhas, o retorno e todos os chamadores atuais do montador mensal. Repetir a guarda literal de bytes, hash e participantes do B1b. `app/folha/tests/test_lista_do_mensal.py:212-225,250-271`.
- C-14. A identidade fornecida ao próximo lote é pessoa e data do desligamento. O conteúdo do objeto e o recorte dizem respeito ao desligamento pedido. `app/folha/models.py:270-289`.

RED (`app/folha/tests/test_rescisao_txt.py`):

Cada esperado abaixo é escrito pela regra aprovada em x_1, x_3 e x_4.

- R-1. `test_rescisao_le_lavrado_ate_demissao`. 90 minutos de HE50 dentro do recorte e 13 horas depois. Esperado 1,50 h. Uma linha de ajuste mensal com DSR e banco não produz evento. Plantar: ler o fechamento gravado, incluir ajuste ou incluir dia posterior. `app/ponto/services/dia_pago.py:836-862`.
- R-2. `test_rescisao_recusa_buraco_diario`. Dois dias exigíveis, apenas um lavrado. Esperado número indisponível e data exata do faltante. Repetir com falta decidida e com jornada fechada sem grade. Plantar: aceitar cobertura com uma linha qualquer. `app/ponto/services/dia_pago.py:386-422,847-862,917-940`.
- R-3. `test_8069_arredonda_partes_como_mensal`. Um minuto de atraso e um minuto de saída antecipada. Esperado 0,04 h na rubrica 8069 mensal e individual, com as linhas iguais. Plantar: arredondar somente depois de somar as duas parcelas. `app/ponto/services/fechamento.py:1286-1287`, `app/folha/export.py:400-417`.
- R-4. `test_faltas_param_na_demissao`. Saída dia 27, faltas decididas nos dias 26 e 28. Esperado registro 10 de uma falta e exatamente o registro 11 `[cpf]`, para dezembro de 2026. No mensal de janeiro seguinte entram as duas datas, pela competência de corte 21. Plantar: esquecer o recorte ou perder o registro 11. `app/folha/export.py:169-221`, `app/ponto/janelas.py:66-72`.
- R-5. `test_dias_sem_ocorrencia_nao_viram_falta`. Folga sem ocorrência, data anterior à admissão, ausência que não desconta e saída sem célula nem batida. Esperado nenhuma falta criada por esses fatos. Havendo linha diária exigível pelos mapas de ausência, sua ausência gera motivo de cobertura. Plantar: exigir todos os dias civis ou transformar dia sem batida em falta. `app/escala/services/leitor_celula.py:49-71,526-533`, `app/ponto/services/dia_pago.py:386-422`.
- R-6. `test_parcial_e_final_usam_a_mesma_montagem`. Uma hora lavrada ontem e duas horas lavradas no dia da saída. Na própria data da saída, esperada parcial de 1,00 h. Depois da saída lavrada, esperada final de 3,00 h. Plantar: ler a competência inteira ou incluir hoje na parcial. `app/relatorios/cartao_pela_celula.py:37-39`, `app/ponto/services/dia_pago.py:836-862`.
- R-7. `test_turno_da_demissao_cruza_meia_noite`. Jornada das 19h do dia 27 às 7h do dia 28, com 60 minutos de HE lavrados pertencentes ao dia 27. Às 3h do dia 28, o turno ainda em curso fica de fora. Depois de encerrado e lavrado, esperada 1,00 h na competência da jornada. Plantar: cortar a saída pela data civil ou incluir turno aberto. `app/docs/LEIS.md:119`, `app/ponto/turnos.py:1864-1886,2006-2151`.
- R-8. `test_parcial_sem_dia_encerrado`. Desligamento no primeiro dia da competência, antes de haver dia encerrado. Esperadas zero linhas e informação de que ainda não há dia encerrado. Plantar: montar a competência inteira ou declarar número lavrado zero. `app/relatorios/cartao_pela_celula.py:37-39`, `app/relatorios/pdf_espelho.py:226-235`.
- R-9. `test_rescisao_respeita_ramos_mensais`. Casos parametrizados pela regra: isento com 2 h de HE gera zero eventos de horas; 12x36 histórico sem cláusula, com 3 h de HE100 das quais 1 h de feriado, gera 2 h de HE100 normal; com dobra, gera também 1 h de fer

[truncado em 20000 de 28705 caracteres]

## 27/12 16:23 · sessao 7911184cfaa9 · - · - · origem=Ronald (tmux)

Fonte conferida na cópia de leitura.

- `soma_do_periodo` lê as rubricas de `DiaPago` até a data final, sem ajuste mensal. Recusa ausência de toda cobertura, mas não identifica dias individuais faltantes. `linhas_do_periodo` permite essa conferência. [app/ponto/services/dia_pago.py:836-940]
- A cobertura aprovada exige a união das datas da grade, faltas decididas e turnos fechados. As autoridades já existem. [app/ponto/services/dia_pago.py:386-422; app/folha/export.py:169-185; app/ponto/turnos.py:1864-1886]
- `dias_encerrados` permite verificar turnos ainda em curso no dia anterior, com uma carga de turnos. O resultado `sem_previsto` não deve impedir folga trabalhada ou a informação de dia sem célula. [app/ponto/turnos.py:2006-2151]
- `dia_das_batidas` identifica o dia correto da jornada, inclusive batidas órfãs, para verificar o dia da saída. [app/ponto/turnos.py:3041-3069]
- A HE excluída pode ser lida pelo espelho individual e pelos leitores existentes de pendências e decisões vigentes. A gestão coletiva não garante incluir desligados. [app/ponto/services/he_pendente_lavrado.py:76-95,155-159; app/folha/porta_export.py:157-204; app/ponto/services/gestao_he.py:69-105]
- Uma autorização posterior à última escrita do `DiaPago` ainda não chegou àquela linha. A recíproca não é demonstrável pelo timestamp, que também muda com escritas de grade e de furo. A origem individual dos minutos de HE não é guardada. [app/ponto/services/dia_pago.py:596-615,738-750; app/ponto/services/gestao_he.py:15-26]

A regra está decidida. O último ponto é uma limitação de prova da implementação atual, sem pergunta de lei nova. Não foi realizada gravação nem execução de testes. [nao verificado] quanto à confirmação independente do hash, pois a cópia não contém `.git`. [nao verificado]

## 27/12 16:22 · sessao 1a8ffb4ae5f6 · - · - · origem=Ronald (tmux)

A inspeção identificou os seguintes vizinhos prioritários:

- **Mensal byte a byte e guarda B1b:** `app/folha/tests/test_lista_do_mensal.py:212-225`, com AST dos chamadores em `:250-271`.
- **Montador único e leitura sem escrita:** `app/folha/tests/test_pdf_export_conservacao.py:294-316`.
- **Arredondamento e rubricas:** `app/folha/tests/test_export_8069_antecipada.py:22-33`, `test_export_59a.py:61-136`, `test_export_invariante_he.py:53-75`, `test_export_dsr_reflexo.py:32-40`, `test_isento_cargo_export.py:43-77`.
- **AST e linhas da fonte:** `app/core/tests/test_medida_turno_do_par.py:528-575` congela ocorrências por função e aceita deslocamento de linhas. `app/ponto/tests/test_contract_no_batida_date.py:243-244,387-429` registra expressão e ordinal. Pin absoluto em `export.py` [nao verificado].
- **Tetos:** lista e histórico da rescisão conservam uma consulta por página, para 10 ou 200 pessoas (`app/folha/tests/test_rescisao.py:841-881`). O histórico mensal admite até uma consulta (`app/folha/tests/test_export_vigente.py:85-97`). O mensal conserva uma consulta de decisões para uma ou cinco pessoas (`app/folha/tests/test_he_retem_so_o_colab.py:549-575`).

Recomendo `app/folha/services/rescisao_txt.py` como módulo da nova leitura. A fonte existente tem imports mínimos em `app/folha/services/rescisao.py:1-5` e o teste puro importa `posicao` antes de instalar os módulos simulados em `app/folha/tests/test_rescisao_periodo.py:35-75`.

As leis L-002, L-026, L-039, L-085, L-095 e L-097 foram conferidas em `app/docs/LEIS.md:60,77,89,119,115,117`. O contrato e suas decisões fornecidas respondem às questões deste lote. Perguntas de lei: 0. Nenhum teste executado.

## 27/12 16:22 · sessao df449d2ea672 · - · - · origem=Ronald (tmux)

A mudança mínima é incluir um parâmetro nomeado opcional em `montar_linhas_export`, mantendo o caminho atual de `datas_falta` quando ausente e usando `datas_falta_janela` no recorte. O objeto precisa de `colaborador`, `colaborador_id`, `mes`, `ano`, `status='aberto'` em memória e dos campos lavrados. O ensaio com `status=None` não entra no montador atual. `app/folha/export.py:169-185,801-859`.

O mensal usa `round(..., 2)` separadamente nas parcelas do atraso e da saída antecipada. A lavratura já abate o crédito do próprio dia. A rescisão deve arredondar cada soma antes de chamar a função compartilhada `rubrica_atraso_parcial`, em `folha/export.py`, que soma as parcelas. `app/ponto/services/fechamento.py:1286-1287`, `app/ponto/services/dia_pago.py:279-283`, `app/folha/export.py:400-417,465-466`.

Para os demais eventos, manter o colaborador real e os campos separados de HE50, HE100 total, HE100 feriado, folga trabalhada, noturno e intrajornada. Preservar mês e ano da competência da rescisão durante a parcial. A regra histórica do feriado examina a janela inteira da competência, enquanto a partir de novembro de 2026 prevalece o feriado já classificado no lavrado, salvo competência guardada. `app/folha/export.py:341-397,419-474,1192-1198`.

O montador mensal ignora rubricas que não constam do mapa. O ensaio recusa essa situação. Proponho captar esse diagnóstico dentro do mesmo montador, por parâmetro opcional, sem repetir a resolução de rubricas ou alterar o mensal. `app/folha/export.py:845-858,1156-1189`; x_5 fornecido.

Os chamadores atuais estão em `app/folha/views.py:311`, `app/folha/export.py:771`, `app/folha/validacao_pdf.py:66`, `app/folha/services/vigia_txt.py:232`, `app/folha/management/commands/regerar_txt_dominio.py:93`, `app/folha/management/commands/simular_folha.py:134` e `app/chamados/management/commands/materializar_passivo_validado.py:293`.

O selo que extrai a função por AST injeta `datas_falta` e chama com cinco argumentos posicionais. A extensão deve preservar essa assinatura e o par de retorno. Os testes do feriado também substituem `datas_falta`. `app/folha/tests/_inventario_c3_mutantes.py:259-294,477-494`, `app/folha/tests/test_export_59a.py:61-134`.

Houve uma janela de leitura de 149 linhas em `app/folha/export.py:329-477`, sem declaração prévia. A janela não foi relida. Nenhum arquivo foi escrito e nenhum teste foi executado.

## 27/12 16:19 · sessao d03b845f887c · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO e volta intermediária do passo 1 | onde: app/chamados/services/nota.py:75

Construção concluída. Certificação pela suíte, RED e mutantes [nao verificado]. [nao verificado]

## Decisões

| Decisão | Entrega | Referência |
|---|---|---|
| V1 | Campo nullable com escolhas `pessoa` e `sistema`. Migration sem preenchimento histórico. | `app/chamados/models.py:1897`, `app/chamados/migrations/0064_origem_mensagem_dp.py:5` |
| V2 | Classificação obrigatória para DP/RH. Demais autores recebem NULL. | `app/chamados/services/nota.py:90` |
| V3 | Os 18 sítios escritores classificados explicitamente. | Censo abaixo. |
| V4 | Deduplicação preservada, inclusive recuperação de nota legada. | `app/chamados/services/nota.py:97-118` |
| V5 | Escrita concentrada na porta existente, com assinatura do wrapper preservada. | `app/chamados/models.py:1869`, `app/chamados/services/nota.py:75` |
| V6 | Selo ampliado para autoria dinâmica e `create(**campos)`. | `app/chamados/tests/test_porta_nota_do_fio.py:42-105` |
| V7 | Predicado e apresentação do número reservados ao passo 4. | `app/chamados/services/pergunta_no_app.py:146` |
| V8 | Primeira alteração em `models.py` na linha 1897. | `app/chamados/models.py:1897` |
| V9 | Nenhuma consulta adicional introduzida pela classificação. Medição dos tetos [nao verificado]. | `app/chamados/services/nota.py:90-118` |

## R3 — censo e mutantes por escritor

Cada teste consulta a nota persistida e confere origem, autor e usuário. Na BASE, o campo está ausente. Com apenas a migration, as notas desses escritores permanecem NULL. `app/chamados/tests/test_origem_mensagem_dp.py:60-64`

| Escritor | Trecho correto → defeito a plantar | Teste destinado a matar | [nao verificado]
|---|---|---|
| E1 `app/chamados/views.py:1092` | `origem_mensagem_dp='pessoa'` → `origem_mensagem_dp='sistema'` | `app/chamados/tests/test_origem_mensagem_dp.py:109` |
| E2 `app/chamados/services/fio.py:1119` | `origem_mensagem_dp='pessoa'` → `origem_mensagem_dp='sistema'` | `app/chamados/tests/test_origem_mensagem_dp.py:114` |
| E3 `app/chamados/services/acoes_chamado.py:355` | `'pessoa' if gestor else None` → `'sistema' if gestor else None` | `app/chamados/tests/test_origem_mensagem_dp.py:121` |
| E4 `app/colaboradores/views.py:2376` | `'pessoa' if resposta else 'sistema'` → `'sistema' if resposta else 'pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:134` |
| E5 `app/chamados/views_arquivar.py:51` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:150` |
| E6 `app/chamados/views_arquivar.py:103` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:150` |
| E7 `app/chamados/views.py:1578` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:157` |
| E8 `app/chamados/services/acoes_chamado.py:114` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:167` |
| E9 `app/chamados/services/acoes_chamado.py:278` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:175` |
| E10 `app/chamados/services/acoes_chamado.py:336` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:175` |
| E11 `app/chamados/services/acoes_disputa.py:462` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:185` |
| E12 `app/chamados/services/validacao.py:1095` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:194` |
| E13 `app/chamados/services/disputa_emissao.py:2022` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:201` |
| E14 `app/chamados/services/cobranca.py:186` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:207` |
| E15 `app/chamados/views_cobrar.py:64` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:222` |
| E16 `app/chamados/views_cobrar.py:148` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:229` |
| E17 `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:104` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:236` |
| E18 `app/chamados/management/commands/arquivar_competencia_encerrada.py:300` | `origem_mensagem_dp='sistema'` → `origem_mensagem_dp='pessoa'` | `app/chamados/tests/test_origem_mensagem_dp.py:236` |

## Demais RED e mutantes

**R1 — Estoque histórico**

O teste cria quatro notas pelo modelo histórico da migration 0063 e compara todos os campos depois da 0064, incluindo autores, conteúdo, carimbos e chave de evento. Na BASE, a migration e o campo estão ausentes. `app/chamados/tests/test_origem_mensagem_dp.py:24-52`

Mutante em `app/chamados/migrations/0064_origem_mensagem_dp.py:13`:

```python
null=True, blank=True,
```

→

```python
null=True, blank=True, default='pessoa',
```

**R2 — Validação da porta**

Na BASE, uma nota DP sem classificação é aceita. O teste exige recusa antes da gravação, cobre valor inválido e confirma NULL nos demais autores. `app/chamados/tests/test_origem_mensagem_dp.py:66-84`

Mutantes em `app/chamados/services/nota.py:77,90-91`:

- `origem_mensagem_dp=None` → `origem_mensagem_dp='pessoa'`.
- Remover integralmente o bloco de validação que lança `ValueError`.

**R4 — Perfis e texto digitado**

Na BASE, as notas dos dois perfis e as avaliações de benefício carecem do campo. Os testes cobrem gestor, titular, resposta escrita, resposta vazia e motivo interpolado. `app/chamados/tests/test_origem_mensagem_dp.py:121-148`

Mutante adicional em `app/colaboradores/views.py:2376`:

```python
origem_mensagem_dp='pessoa' if resposta else 'sistema'
```

→

```python
origem_mensagem_dp='pessoa' if msg else 'sistema'
```

Mutante por usuário em `app/chamados/services/nota.py:95`:

```python
origem_mensagem_dp=origem_mensagem_dp if autor_tipo == 'dp_rh' else None
```

→

```python
origem_mensagem_dp='pessoa' if autor_user else None
```

Destinados aos testes R2 e R4. [nao verificado]

**R5 — Fio administrativo e Resolver**

Ambas as portas são exercitadas. Na BASE, falta a origem nas respostas persistidas. `app/chamados/tests/test_origem_mensagem_dp.py:114-119`

Mutante em `app/chamados/services/fio.py:1118-1119`, retirando o argumento `origem_mensagem_dp='pessoa'` da chamada compartilhada.

**R6 — Deduplicação**

O teste compara o registro inteiro antes e depois da repetição, tanto para nota automática nova quanto para nota legada NULL. Na BASE, falta o campo cuja preservação é exigida. `app/chamados/tests/test_origem_mensagem_dp.py:86-107`

Mutante em `app/chamados/services/nota.py:115`:

```python
nota = FollowupChamado.objects.get(evento_chave=chave)
```

→

```python
nota = FollowupChamado.objects.get(evento_chave=chave)
nota.origem_mensagem_dp = origem_mensagem_dp
nota.save(update_fields=['origem_mensagem_dp'])
```

**R7 — Tripwire**

O selo acusa os 18 sítios sem classificação na BASE. A prova sintética inclui autor literal, autor dinâmico e argumentos expandidos. A escrita direta já era abrangida pelo censo existente, agora exercitado também com `create(**campos)`. `app/chamados/tests/test_porta_nota_do_fio.py:42-105`

Mutantes:

- Omitir a classificação em E2 ou E3. Teste em `app/chamados/tests/test_porta_nota_do_fio.py:83`.
- Em `app/chamados/views_cobrar.py:62`, plantar a escrita direta:

```python
campos = {'chamado': ch, 'autor_tipo': 'dp_rh', 'conteudo': 'x'}
FollowupChamado.objects.create(**campos)
```

Teste em `app/chamados/tests/test_porta_nota_do_fio.py:61`.

## Apetite e lacunas

| Grupo | Inclusões | Exclusões | Total ± | Teto |
|---|---:|---:|---:|---:|
| Produção | 62 | 18 | **80** | 120 |
| Testes | 281 | 6 | **287** | 360 | [nao verificado]

Contagem conferida pelo diff e pelos dois arquivos novos. `app/chamados/migrations/0064_origem_mensagem_dp.py:1`, `app/chamados/tests/test_origem_mensagem_dp.py:1`

Sintaxe AST conferida nos 17 arquivos alterados e `git diff --check` sem apontamentos. Volta intermediária, execução das migrations, motivo efetivo dos RED, morte dos mutantes, desempenho e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA — origem em `app/chamados/services/nota.py:75`, testemunha `FollowupChamado`, escritor único preservado e RED R1–R7 entregues para certificação.

## 27/12 16:17 · sessao 50de9a8d35d2 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os dois testes e conferir o mutante | onde: app/escala/tests/test_escopo_do_supervisor.py:543

- D-1. Permissões recompostas por `get_or_create` antes da carga, com o tipo de conteúdo da migração. `app/escala/tests/test_escopo_do_supervisor.py:544-549`
- D-2. As duas permissões são cobradas explicitamente no supervisor. `app/escala/tests/test_escopo_do_supervisor.py:550-552`
- D-3. Seis portas, prazos e asserções preservados. `app/escala/tests/test_escopo_do_supervisor.py:566-611`

**Diff** — Teste +9/-0. Produção +0/-0. Sintaxe e `git diff --check` conferidos. [nao verificado]

**Mutante** — Remover a recomposição das permissões nas linhas 545–548. A asserção da linha 550 deve falhar no segundo teste. [nao verificado] [nao verificado]

**Pendente** — Execução dos dois testes e certificação do mutante pelo Code. [nao verificado] [nao verificado]

LEI-AKITA: juizes novos=0 | padrao=Single Source of Truth | app/escala/tests/test_escopo_do_supervisor.py:550

## 27/12 16:15 · sessao 72e737b97580 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, guarda e mutantes na copia | onde: app/folha/tests/test_lista_do_mensal.py:119

Lote B1b construído. [r.md completo](/tmp/tmp.rG5itFD9wh/r.md), com as nove decisões, os motivos esperados dos REDs e os nove mutantes descritos com trechos literais antes e depois.

- Escritor único e transacional da lista mensal. `app/folha/models.py:213-245`
- Tela e comando ligados ao mesmo escritor. `app/folha/views.py:362-366`, `app/folha/management/commands/regerar_txt_dominio.py:121-133`
- Sete testes entregues, incluindo a guarda byte a byte. `app/folha/tests/test_lista_do_mensal.py:119-271`
- Trava existente da tela conferida. `app/folha/views.py:167,216`

**Apetite:** 41 linhas de produção e 279 de testes, total de 320 linhas de alteração. [nao verificado]

Conferência estática dos sete arquivos e `git diff --check` concluídos. Execução dos REDs, suíte, guarda e mutantes [nao verificado]. Certificação reservada ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/folha/models.py:213-245, testemunha=app/folha/export.py:881-1153, RED=app/folha/tests/test_lista_do_mensal.py:119,190, quem-mais-le=app/folha/views.py:362 e app/folha/management/commands/regerar_txt_dominio.py:121-133, juizes novos=0, padrao=Single Source of Truth.

## 27/12 16:10 · sessao 7184f4548c13 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: verde | proximo: passo 1, campo de autoria e escritores | onde: app/chamados/services/nota.py:75

## 1. O que mudou desde o contrato de 26/12

**Os 18 sítios escritores continuam 18.** Todos foram reencontrados, com suas referências atualizadas no pedido do passo 1 abaixo. A Resolver ganhou outra entrada para o mesmo escritor do fio. `app/chamados/views_resolver.py:411`, `app/chamados/services/fio.py:1118`

| Mudança | Situação nesta cópia |
|---|---|
| A1 — universo do titular | Já existe `chamados_do_colab`, excluindo os seis módulos internos. A janela deriva dele. `app/chamados/services/janela_colab.py:30-76` |
| A2 — contador | Já exclui internos, ainda exige `VIVOS` e aceita qualquer nota DP/RH. `app/chamados/services/pergunta_no_app.py:146-150` |
| A2 — gravação e push | Guardas incorporadas nas respostas, carimbos e notificações. `app/chamados/views.py:1146-1152,1233-1257`, `app/chamados/services/fio.py:1121-1133`, `app/chamados/services/acoes_chamado.py:357-369` |
| Lista — Resolver | Quatro portas administrativas, incluindo decisão que chama `processar_post_fio(estado_primeiro=True)`. `app/chamados/urls.py:31-34`, `app/chamados/views_resolver.py:393-415` |
| Lista — leitor novo | A gaveta administrativa lê mensagens da conversa. `app/chamados/services/resolver_caso.py:345-353` |
| Tabela pronta | `CasoResolverLavrado` e `AvisoResolver`, escritor e reconstrução próprios. Ainda sem leitor de tela da tabela. `app/chamados/models.py:5625,5695`, `app/chamados/services/lista_resolver_lavrada.py:188-217`, `app/chamados/management/commands/reconstruir_lista_resolver.py:25` |
| Gaveta de postos | Porta administrativa de equipe e escala, sem leitura de followups. `app/colaboradores/views.py:707-719`, `app/colaboradores/services/gaveta_posto.py:39,53` |

**Emenda de ordem:** o corte de 27/12 dispensa B de esperar a fatia 1 da velocidade. Espera somente a Lista. `app/docs/CORTES.md:2592`

### Censo atualizado das portas relevantes

| Porta ou leitor | Situação e referência atual |
|---|---|
| Meu Atendimento | Universo seguro, contagem própria por cartão. `app/chamados/views.py:686-689,732-733` |
| Arquivados | Universo seguro, complemento da lista antes de datas e limite de 50. `app/chamados/views_arquivar.py:198-221` |
| Detalhe local | Universo seguro, exige ticket nulo. `app/chamados/views.py:382-393` |
| Detalhe GLPI | Universo seguro para titular, mas tenta PK local antes do ticket e carrega followups do GLPI. `app/chamados/views.py:248-297` |
| Comentário GLPI | Guarda do titular presente. Formulário ainda envia PK local à rota por ticket. `app/chamados/views.py:301-334`, `app/templates/chamados/detalhe.html:127` |
| Lista parcial | Universo seguro. `app/chamados/views.py:338-363` |
| Anexo do espelho | Guarda do titular incorporada. `app/relatorios/views.py:1078,1098` |
| Responder pelo cartão | Universo seguro. `app/chamados/views.py:1146-1152` |
| Corrigir disputa | Guarda incorporada. `app/chamados/models.py:2718-2728` |
| Carimbo unitário/lote | Universo seguro, ainda carimba por chamado inteiro. `app/chamados/views.py:1233-1257` |
| API v2 POST | Universo seguro. `app/api/views.py:975-981` |
| API v2 GET | Nova fotografia compartilhada da janela, mas carimba todo universo acessível antes da serialização. `app/chamados/services/janela_colab.py:89-102`, `app/api/views.py:1004-1032,1113-1127` |
| API v2 resposta | Ainda sem `chamados_nao_lidos`. `app/api/views.py:1173-1176` |
| Cartão e navegador | Marcador por DP/RH sem autoria. `chamLidos` ainda guarda ID permanente e confirma antes do sucesso. `app/templates/chamados/partials/_card_atendimento.html:53-65`, `app/templates/chamados/meu_atendimento.html:164-177` |
| `/api/me/` | Ambos os kernels leem a mesma projeção. `app/api/views.py:323-327,368-383`, `app/api/views_core.py:309-313,354-367` |
| Painel do colaborador | Lê a projeção e conserva prioridade de perguntas. `app/colaboradores/views.py:1169-1170`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196` |
| Badge administrativo | Continua pertencendo à fila administrativa. `app/core/context_processors.py:185-189`, `app/templates/base.html:173` |
| Avisos e cobrança | Perguntas de internos preservadas e cobrança segue seu regime. `app/docs/CORTES.md:2275-2276,1912` |

O dado x_3 registra 273 chamados fora da tela, dos quais 41 internos e 232 antigos ou arquivados. A quantidade atual e a autoria humana efetiva são [nao verificado].

## 2. App 34, iPhone, 35 e PWA

**Percurso que o servidor oferece:**

- App 35 recebe `painel → Chamados → /chamados/meu-atendimento/ → Arquivados`. `app/api/painel_do_app.py:50`, `app/templates/chamados/meu_atendimento.html:45`, `app/chamados/urls.py:18,40`
- Ponte autenticada `POST /api/webview/token/` com `next=/chamados/meu-atendimento/` → token de uso único → `/webview/entrar/` → sessão e redirecionamento. `app/api/urls.py:65`, `app/api/views.py:2997-3023`, `app/core/views.py:1241-1276`
- API v2 serve uma tela nativa. `app/api/urls.py:73`, `app/api/views.py:1034-1036`
- PWA já possui o caminho até Chamados. A view fornece apenas o número de perguntas ao dashboard V2. `app/core/views.py:253-273`, `app/templates/core/dashboard_colaborador_v2.html:74-83`

**Prova exclusiva do aparelho:** app 34 e iPhone efetivamente chamarem a ponte ou API v2, apresentarem as chaves antigas e possuírem navegação até a gaveta [nao verificado]. O repositório do app é externo. `app/docs/CORTES.md:1812,1906`

**Decisão pelo contrato:** manter `chamados_nao_lidos=0` nas chaves legadas de apresentação e `chamados_badge` de perguntas quando houver. Sem perguntas, badge legado nulo. O número verdadeiro vai pelo `painel` do 35, pela PWA e pela projeção comum. `app/chamados/services/pergunta_no_app.py:151-161`, `app/api/painel_do_app.py:49-50`

Existe identificador do Android 35+ no User-Agent das páginas. Sua presença nas requisições nativas de `/api/me/` é [nao verificado]. A supressão pode ser aplicada às chaves legadas em ambos os kernels, independentemente desse identificador. `app/core/utils.py:68-80`

O template antigo do dashboard ainda contém um leitor de `chamados_nao_lidos`. O corte preserva esse painel antigo. `app/templates/core/dashboard_colaborador.html:90-91`, `app/docs/CORTES.md:1907`

## 3. Divisão da construção

Quatro passos intermediários, cada um com seus RED e bateria verde, dentro de uma obra integrada com teto total de duas voltas. A migration e o número devem chegar no mesmo pouso, após todos os escritores classificados. `CLAUDE.md:150-177`, `app/docs/CORTES.md:2279`

| Passo | Entrega independente | Teto produto ± | Teto teste ± | [nao verificado]
|---|---|---:|---:|
| 1 | Campo, migration, 18 escritores e selo de autoria. `app/chamados/services/nota.py:75` | 120 | 360 |
| 2 | Detalhes local/GLPI, link correto, colisão ticket/PK, comentário e carimbo das mensagens entregues. `app/chamados/views.py:248-297,390-393` | 130 | 230 |
| 3 | Fotografia e carimbo por IDs no GET nativo e nas portas web. Retirar `chamLidos`, confirmar após sucesso e preservar mensagem concorrente. `app/api/views.py:1032,1113`, `app/chamados/views.py:1233-1257` | 160 | 270 |
| 4 | Predicado único, gaveta marcada, abas, número pós-carimbo, PWA, painel 35 e supressão legada. `app/chamados/services/pergunta_no_app.py:146`, `app/chamados/views_arquivar.py:207` | 200 | 350 |
| **Total** | | **610** | **1.210** |

Tetos propostos, contando inclusões e exclusões somadas. Cabimento efetivo [nao verificado].

No passo 4, destacar todo chamado elegível antes do filtro por data e do limite de 50. O histórico inclui também chamados correntes com notas DP legadas, sem duplicar os destacados. O predicado conta chamados distintos do universo A1, inclusive encerrados, com mensagem humana pós-pouso ainda não lida. `app/chamados/services/janela_colab.py:49-53`, `app/chamados/views_arquivar.py:207-221`, `app/chamados/services/pergunta_no_app.py:146-150`

Primeira exclusão de escopo se faltar apetite: habilitação do número nos clientes legados mediante prova de aparelho. O restante é aceite obrigatório do B. Bloqueio na segunda volta retorna ao Ronald. `app/docs/CORTES.md:2279-2281`, `CLAUDE.md:277-280`

## 4. Pedido integral do passo 1

PAPEL: construir  
OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, passo 1 de 4, volta 1 de 2  
APETITE: 1 passada, teto de 120 linhas de produção e 360 de teste, somando entradas e saídas. Estimativa [nao verificado].   [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa)

CASO-DE-ORIGEM: chamado comum antigo do grupo de 173 da sonda x_3, ID/dia/competência [nao verificado] → mensagem histórica conserva autoria indeterminada, nova resposta digitada recebe `pessoa` e texto automático recebe `sistema`. `app/docs/CORTES.md:2279`

ARQUIVOS: app/chamados/models.py, app/chamados/migrations/0064_origem_mensagem_dp.py (nova), app/chamados/services/nota.py, app/chamados/views.py, app/chamados/services/fio.py, app/chamados/services/acoes_chamado.py, app/colaboradores/views.py, app/chamados/views_arquivar.py, app/chamados/services/acoes_disputa.py, app/chamados/services/validacao.py, app/chamados/services/disputa_emissao.py, app/chamados/services/cobranca.py, app/chamados/views_cobrar.py, app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py, app/chamados/management/commands/arquivar_competencia_encerrada.py, app/chamados/tests/test_porta_nota_do_fio.py, app/chamados/tests/test_origem_mensagem_dp.py (novo).

leitores:

- Projeção dos dois kernels e painel do colaborador, cuja conta será alterada no passo 4. `app/chamados/services/pergunta_no_app.py:131-162`
- Gaveta, detalhes, cartões e API nativa. `app/chamados/views_arquivar.py:207`, `app/chamados/views.py:271,393,686`, `app/api/views.py:1113`
- Conversa administrativa da Resolver e SLA existente. `app/chamados/services/resolver_caso.py:345-353`, `app/chamados/tests/test_sla.py:158-166`
- Modelo e porta canônica de notas. `app/chamados/models.py:1887-1928`, `app/core/portas.py:244`

escritores:

- E1. Mensagem rápida — pessoa, antiga linha 1103 → `app/chamados/views.py:1091`
- E2. Resposta DP — pessoa, 1085 → `app/chamados/services/fio.py:1118`
- E3. Resposta livre — pessoa quando gestor, 304 → `app/chamados/services/acoes_chamado.py:351`
- E4. Benefício avaliado — pessoa se resposta digitada, sistema se texto automático, 2355 → `app/colaboradores/views.py:2360-2375`
- E5. Arquivamento — sistema, 49 → `app/chamados/views_arquivar.py:47-50`
- E6. Resgate — sistema, 100 → `app/chamados/views_arquivar.py:101`
- E7. Questionário reaberto — sistema, 1588 → `app/chamados/views.py:1576`
- E8. Exceção aprovada — sistema, 72 → `app/chamados/services/acoes_chamado.py:113`
- E9. Geofence autorizado — sistema, 229 → `app/chamados/services/acoes_chamado.py:274-276`
- E10. Geofence recusado — sistema, 286 → `app/chamados/services/acoes_chamado.py:331-333`
- E11. Horário corrigido — sistema, 449 → `app/chamados/services/acoes_disputa.py:458-461`
- E12. Resposta recusada — sistema, 1090 → `app/chamados/services/validacao.py:1092-1094`
- E13. Recobrança — sistema, 2021 → `app/chamados/services/disputa_emissao.py:2018-2021`
- E14. Cobrança — sistema, 185 → `app/chamados/services/cobranca.py:181-185`
- E15. Cobrança push — sistema, 63 → `app/chamados/views_cobrar.py:63-64`
- E16. Cobrança push em massa — sistema, 146 → `app/chamados/views_cobrar.py:146-147`
- E17. Arquivamento sem dia — sistema, 103 → `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:102-103`
- E18. Arquivamento competência — sistema, 299 → `app/chamados/management/commands/arquivar_competencia_encerrada.py:297-299`
- Escritor canônico único de todos esses sítios: `app/chamados/services/nota.py:75-111`

decisoes:

- V1. Acrescentar `origem_mensagem_dp`, nullable, choices `pessoa` e `sistema`. Migration 0064, dependente de `0063_lista_resolver`, sem preenchimento histórico. `app/chamados/models.py:1887-1917`, `app/chamados/migrations/0063_lista_resolver.py:1-8`
- V2. Exigir classificação explícita e válida para cada nova nota `dp_rh` na porta existente. Outros autores recebem NULL. `app/chamados/services/nota.py:75-101`
- V3. Classificar os 18 sítios conforme o censo. Motivo digitado interpolado em registro automático continua sistema. Resposta efetivamente digitada do benefício é pessoa. `app/colaboradores/views.py:2360-2375`
- V4. Conservar `autor_tipo`, `autor_user`, deduplicação, conteúdo e carimbos. Retorno de nota histórica deduplicada conserva NULL. `app/chamados/services/nota.py:91-109`, `app/chamados/models.py:1895-1917`
- V5. A autoridade da classificação é a porta de escrita. O wrapper de notas de sistema conserva sua assinatura. `app/chamados/models.py:1869-1880`
- V6. Acrescentar tripwire de classificação explícita ao selo existente, incluindo chamadas com autor dinâmico e escrita por `create(**campos)`. `app/chamados/tests/test_porta_nota_do_fio.py:24-77`
- V7. Campo e escritores entram nesta passada. A troca do predicado e a apresentação do número ficam no passo 4. `app/chamados/services/pergunta_no_app.py:146-161`

RED:

- R1. Migration sobre estoque com autores e carimbos mistos, todos preservados, novo campo NULL. Plantar preenchimento histórico como `pessoa`. `app/chamados/models.py:1895-1917`
- R2. Nova nota DP sem classificação ou com classificação inválida é recusada antes da gravação. Nota de colaborador ou sistema permanece NULL. Plantar valor padrão humano ou retirada da validação. `app/chamados/services/nota.py:75-101`
- R3. Exercitar E1–E18 pelas respectivas portas, conferindo a nota efetivamente persistida, com operador autenticado quando aplicável. Plantar em cada sítio a classificação oposta à exigida. Referências E1–E18 acima.
- R4. E3 nos dois perfis e E4 com resposta escrita, vazia e motivo automático. Plantar classificação pela existência de `autor_user` ou pelo texto preenchido. `app/chamados/services/acoes_chamado.py:351`, `app/colaboradores/views.py:2360-2375`
- R5. Resposta do fio pela porta administrativa existente e pela decisão da Resolver, ambas gravando `pessoa`. Plantar omissão da classificação no escritor compartilhado. `app/chamados/views_resolver.py:411`, `app/chamados/services/fio.py:1118`
- R6. Repetição de nota automática deduplicada conserva identidade e origem, inclusive nota legada NULL. Plantar atualização da origem da nota recuperada. `app/chamados/services/nota.py:91-109`
- R7. Selo acusa nova chamada DP sem classificação e escrita direta fora de nota.py. Plantar ambos os desvios. `app/chamados/tests/test_porta_nota_do_fio.py:24-77`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, outro escritor ou juiz, reescrita histórica, alteração da janela, contadores, poderes administrativos, push, motor, ponto/ ou folha/, import novo dentro de função, afrouxar/pular teste, rodar suíte ou navegador pelo construtor, criar `__pycache__`, usar `py_compile`, commit. `app/docs/CORTES.md:2276,2280`, `CLAUDE.md:22-32`, `.claude/skills/codex-e-agentes/SKILL.md:22-31`

ENTREGA: r.md com RESUMO na primeira linha, cada decisão e RED com arquivo:linha, motivo da queda na BASE, trecho literal antes/depois de cada defeito plantado e teste que o mata, contagem ± de produção e testes separada, lacunas verificadas. Sessão executa a volta intermediária, suíte inteira, mutantes, verificador Codex e opus final com APROVA-DIFF. `CLAUDE.md:150-177`, `.claude/skills/codex-e-agentes/SKILL.md:23-31`

LEI-AKITA: origem=app/chamados/services/nota.py:75, testemunha=FollowupChamado, RED=R1–R7, quem-mais-le=censo acima, juizes novos=0, padrao=Single Writer Principle. `app/docs/GLOSSARIO.md:12`

## 5. Selos vizinhos que precisam entrar na conferência

| Selo | Risco no passo 1 |
|---|---|
| `app/chamados/tests/test_e4b_c12_selo.py:23-36,121-155` | Exige nove sítios nominais e vigia migrations de estado. |
| `app/chamados/tests/e4b_c12_ast.py:18-29` | Identidade inclui linhas literais até 1865. Campo em 1887+ evita deslocá-las. Import anterior deslocaria todas. |
| `app/chamados/tests/e4b_c12_verificar.py:85-98,144-163` | Confere texto e ordinal das chamadas de fecho. Preservar ambos. |
| `app/core/tests/test_contract_escritores_estado.py:14-35,200-241` | Censo por campo. Regex atual não detecta `create(**campos)`. O tripwire específico da porta precisa cobrir essa escrita. |
| `app/chamados/tests/test_porta_nota_do_fio.py:44-77,115-136` | Sela a porta única. Quatro chamadas DP de teste precisam da origem explícita, conservando asserções de dedup. |
| `app/core/tests/test_selo_performance.py:351-369,406-417,512-554` | Tetos de consultas do placar, painel, modal e navbar. Classificação deve custar zero consulta adicional. |
| `app/chamados/tests/test_resolver_lista.py:395-425` | Custo constante para 1/50/51 casos e ausência de escrita no enriquecimento. |
| `app/chamados/tests/test_resolver_lista_autoridades.py:823-831,854-881,914-942` | Tetos por carga e leitura em memória. |
| `app/chamados/tests/test_contract_deus_objeto.py:18-27` | Veda novas funções de módulo em models.py. |
| `app/core/tests/test_contract_portas.py:20-51` | Confere inventário de portas. Nenhuma nova necessária. |
| `app/chamados/tests/test_pergunta_chegou_e_viu.py:484-503` | Censo nominal da projeção de chegada/exibição. Preservar suas portas. |

**Selos dos passos posteriores:** `test_chamado_interno_fatia2.py:149-169,197` exige hoje carimbar antigos e arquivados no GET. Essa expectativa será emendada pelo B, preservando a exclusão dos seis internos. `test_chamado_interno_colab.py:380-392` exige duas consultas da janela. Ambos em `app/chamados/tests/`.

Também adaptar, no passo 4, fixtures que pressupõem que todo `dp_rh` conta. `app/chamados/tests/test_e3_app_orm.py:66`, `app/chamados/tests/test_meu_atendimento_caracterizacao.py:87`, `app/core/tests/test_dashboard_badge.py:90`, `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:162,184`

## 6. Lei

**Zero perguntas de lei.** O B resolve autoria, alcance e leitura. A emenda da bolinha preserva fonte única e prioridade das perguntas. O corte da tabela pronta resolve a ordem. `app/docs/CORTES.md:2279,2287-2293,2592`

A migration, a divisão em passos e a supressão de apresentação são decisões técnicas. `CLAUDE.md:203-208`, `.claude/skills/paradas-e-avais/SKILL.md:40-48`

Leitura concluída sem alteração de arquivos. Suíte, produção, aparelhos e confirmação independente do hash da cópia arquivada [nao verificado]. [nao verificado]

## 27/12 16:08 · sessao 691111cc4edb · - · - · origem=Ronald (tmux)

- `app/chamados/tests/test_e4b_c12_selo.py:23-36` exige todos os sítios e nove entradas nominais. `app/chamados/tests/e4b_c12_ast.py:18-29` inclui linhas literais até 1865. Import ou edição anterior desloca a identidade. Acrescentar o campo em `models.py:1887` evita esse deslocamento. A migration exclusivamente `AddField` nullable preserva o selo de migrations de estado em `test_e4b_c12_selo.py:121-155`.
- `app/core/tests/test_contract_escritores_estado.py:14-35,200-241` exige dono declarado dos campos enumerados. Seu regex não detecta `create(**campos)`. Declarar a nova autoria exige prova própria dessa forma de escrita, sem cadastrar os chamadores como escritores.
- `app/chamados/tests/test_porta_nota_do_fio.py:24-77` já vigia escritor único e declaração explícita de `tipo`. Lugar natural para o RED da autoria. As quatro chamadas DP em `:115,125,127,135` exigem atualização explícita, preservando deduplicação.
- `app/core/tests/test_selo_performance.py:351-369,406-417,512-554` mede consultas do painel, placar, modal e navbar. Tetos atuais 54, 36 e 92 em `:145,118,153`. Classificação na escrita existente deve acrescentar zero consultas.
- `app/chamados/tests/test_resolver_lista.py:395-425` exige custo constante para 1/50/51 casos, uma consulta dos donos e ausência de escrita. `test_resolver_lista_autoridades.py:823-831,854-881,914-928,940-942` prende consultas da Lista.
- `app/chamados/tests/test_chamado_interno_colab.py:380-392` exige duas consultas da janela. `test_chamado_interno_fatia2.py:149-169,197` prende carimbos e contadores antigos. Nos próximos passos, atualizar o comportamento deliberadamente emendado pelo B, preservando a cobertura de sigilo.
- `app/chamados/tests/test_contract_deus_objeto.py:18-27` proíbe nova função de módulo em `models.py`. `app/core/tests/test_contract_portas.py:20-22,32-51` vigia o censo das portas.
- `app/chamados/tests/test_pergunta_chegou_e_viu.py:484-503` vigia nominalmente leitores e escritores da tabela do aparelho e portas de chegada/exibição.

Execução dos testes [nao verificado]. [nao verificado]

## 27/12 16:08 · sessao 8458f4951cb6 · - · - · origem=Ronald (tmux)

- A1/A2 já integradas. Universo seguro `app/chamados/services/janela_colab.py:49-53`, lista `:56-76`. Contador ainda exige `VIVOS`, `app/chamados/services/pergunta_no_app.py:146-150`.
- Fotografia nova compartilhada pelo GET em `app/chamados/services/janela_colab.py:89-102`, porém carimbo global ao titular permanece em `app/api/views.py:1032`, antes da serialização `:1113-1127`. Resposta ainda sem número `:1173-1176`.
- Gaveta segura ainda exclui lista corrente e corta por datas e 50 `app/chamados/views_arquivar.py:207-221`. Link local fixo `app/templates/chamados/partials/_meus_arquivados.html:29`. Risco de colisão ticket/PK local provado `app/chamados/views.py:252-262`, carregamento exclusivo dos followups GLPI `:271-274`, detalhe local exige ticket nulo `:390-393`.
- Portas de carimbo unitário/lote seguras, ainda por chamado `app/chamados/views.py:1233-1257`. `chamLidos` ainda autoridade local `app/templates/chamados/meu_atendimento.html:164-177`.
- Resolver trouxe portas administrativas `app/chamados/urls.py:31-34`, guarda `app/chamados/views_resolver.py:40-43`, lista `:242`, gaveta `:304`, escrita encaminhada ao fio `:393-415`. Novo leitor administrativo de followups `app/chamados/services/resolver_caso.py:345,349,353`. Tabela `app/chamados/models.py:5625,5695`, escrita própria `app/chamados/services/lista_resolver_lavrada.py:188-204`, sem conexão com contagem do colaborador.
- Gaveta de postos `app/colaboradores/views.py:707-719`, consulta equipe, escala e semana `app/colaboradores/services/gaveta_posto.py:39,53`.
- Ponte autenticada comprovada `app/api/views.py:2997-3023`, consumo com TTL/login/redirect `app/core/views.py:1241-1276`; acionamento e percurso efetivo em app34/iPhone [nao verificado].
- Lei reindexada `app/docs/CORTES.md:1899,1905-1912`; emenda A2 bolinha única `:2287-2293`; emenda mais recente dispensa esperar fatia 1 de velocidade para B, espera apenas Lista `:2592`.

## 27/12 16:08 · sessao 12a46a36616a · HE-GAVETA-CABECALHO-LEGIVEL · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutante e suite | onde: app/templates/chamados/partials/_he_da_central.html:9

- **D-1:** quebra de linha habilitada no título “Dias sem decisão”, localmente. `app/templates/chamados/partials/_he_da_central.html:9`
- **D-2:** textos, ordem, números, links e `data-fixed` preservados. `app/templates/chamados/partials/_he_da_central.html:7-22`

**RED esperado:** na BASE, `white-space: nowrap` impede a quebra. A sonda mede a largura de cada linha dos quatro títulos na gaveta de 500 px e verifica a ausência de rolagem horizontal. `app/static/css/hasner-ponto.css:419-428`, `app/chamados/tests/test_atalho_he_na_central.py:605-621`

**Mutante a plantar** (`app/templates/chamados/partials/_he_da_central.html:9`)

Antes:
```html
<th data-fixed class="text-center" style="white-space:normal;">Dias sem decisão</th>
```

Depois:
```html
<th data-fixed class="text-center">Dias sem decisão</th>
```

**Diff dentro do teto**

- Produto: +1 −1 = **2 linhas**.
- Teste: +15 −1 = **16 linhas**. [nao verificado]

**[nao verificado]:** resultado visual a 500 px, execução do RED, morte do mutante e suite. `app/chamados/tests/test_atalho_he_na_central.py:634-641`

LEI-AKITA: origem=app/templates/chamados/partials/_he_da_central.html:9, testemunha=app/static/css/hasner-ponto.css:419-428, RED=app/chamados/tests/test_atalho_he_na_central.py:579, quem-mais-le=app/chamados/views.py:869, juizes novos=0, padrao=Architectural Invariants + Fitness Functions (app/docs/GLOSSARIO.md:14).

## 27/12 16:07 · sessao bad573098196 · - · - · origem=Ronald (tmux)

**18 escritores confirmados na árvore, sem novos sítios de gravação DP/RH encontrados.**

| Escritor | Origem | Referência atual |
|---|---|---|
| Mensagem rápida | Pessoa | app/chamados/views.py:1091 |
| Resposta DP | Pessoa | app/chamados/services/fio.py:1118 |
| Resposta livre | Pessoa se gestor | app/chamados/services/acoes_chamado.py:351 |
| Benefício | Pessoa se resposta digitada | app/colaboradores/views.py:2360-2375 |
| Arquivamento | Sistema | app/chamados/views_arquivar.py:47-50 |
| Resgate | Sistema | app/chamados/views_arquivar.py:101 |
| Questionário reaberto | Sistema | app/chamados/views.py:1576 |
| Exceção aprovada | Sistema | app/chamados/services/acoes_chamado.py:113 |
| Geofence autorizado | Sistema | app/chamados/services/acoes_chamado.py:274-276 |
| Geofence recusado | Sistema | app/chamados/services/acoes_chamado.py:331-333 |
| Horário corrigido | Sistema | app/chamados/services/acoes_disputa.py:458-461 |
| Resposta recusada | Sistema | app/chamados/services/validacao.py:1092-1094 |
| Recobrança | Sistema | app/chamados/services/disputa_emissao.py:2018-2021 |
| Cobrança | Sistema | app/chamados/services/cobranca.py:181-185 |
| Cobrança push | Sistema | app/chamados/views_cobrar.py:63-64 |
| Cobrança push massa | Sistema | app/chamados/views_cobrar.py:146-147 |
| Arquivo sem dia | Sistema | app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:102-103 |
| Arquivo competência | Sistema | app/chamados/management/commands/arquivar_competencia_encerrada.py:297-299 |

- Porta de escrita única `nota.anexar_ocorrencia`, `app/chamados/services/nota.py:75-111`, declarada em `app/core/portas.py:244`.
- Próxima migration `0064_origem_mensagem_dp.py`, dependente de `0063_lista_resolver`, campo no modelo de `app/chamados/models.py:1887-1928`.
- RED da migration: legado permanece NULL, carimbos intactos. Plantar preenchimento histórico.
- RED da porta: DP/RH exige origem válida explícita. Plantar valor padrão humano ou inferência pela assinatura/texto. Conferir gravação pelas 18 portas, ambos os ramos de benefício e de resposta livre.
- Preservar deduplicação automática mesmo quando há autor DP. `app/chamados/services/nota.py:91-109`.
- Vizinho `test_porta_nota_do_fio.py:44-77` sela a porta e a declaração de tipo. Chamadas diretas de teste em :115, :125-128 e :135-136 precisam da classificação explícita, preservadas as asserções de deduplicação. [nao verificado]
- A mistura de workers durante pouso já está documentada em `app/chamados/services/nota.py:68-72`; o número deve entrar após todos os escritores classificados.

Execução dos testes e verificação independente de produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

_7581 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
