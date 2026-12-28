# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 22:18** · publicado em **27/12/2026 22:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 22:18 · sessao fe078bac0aac · CHAMADOS-NAO-LIDO-FORA-DA-TELA · construtor · origem=Code

RESUMO: A e B entregues na cópia | próximo: RED-CERTO, mutantes e verificação pela sessão | onde: app/api/views.py:1180

## A — Confirmação de leitura

**A1.** O GET grava os carimbos da fotografia, consulta a quantidade restante e renderiza a resposta dentro da mesma transação. Uma exceção durante a montagem provoca rollback. `app/api/views.py:1180-1193`

**A2.** As confirmações unitária e em lote constroem o JSON dentro de `transaction.atomic()`. O lote conserva o número efetivamente atualizado pelo escritor. `app/chamados/views.py:1253-1268`

**A3.** Os detalhes local e GLPI continuam utilizando o confirmador existente após a renderização. `app/chamados/views.py:249-254,307,587`

### REDs A

Todos os resultados de execução abaixo estão [nao verificado]. As quedas são previstas por inspeção.

| RED | Queda esperada na BASE | Mutante a plantar |
|---|---|---|
| A-R1 | M1 permanece carimbada após falha do renderizador. `test_chamado_interno_fatia2.py:235` | Trocar `with transaction.atomic():` por `if True:` no GET. `app/api/views.py:1180` |
| A-R2 | A fotografia já era protegida na BASE. O teste combinado com B-R4 falha pela ausência do número posterior. `test_chamado_interno_fatia2.py:248` | Retirar `pk__in=followup_ids` do escritor. Em mutação separada, retirar `**{campo + '__isnull': True}` do escritor canônico. `app/api/views.py:1182`, `app/chamados/services/nota.py:138` |
| A-R3 | A mensagem fica carimbada quando `JsonResponse` lança exceção. `test_chamado_interno_fatia2.py:283` | Trocar `with transaction.atomic():` por `if True:` na unitária. `app/chamados/views.py:1253` |
| A-R4 | A falha do JSON deixa o lote carimbado. `test_chamado_interno_fatia2.py:291` | Trocar `with transaction.atomic():` por `if True:` no lote. `app/chamados/views.py:1265` |

O teste de A-R2 também exige uma única chamada ao escritor, uma única renderização e preservação do primeiro carimbo após a repetição. `app/chamados/tests/test_chamado_interno_fatia2.py:248-281`

## B — Seleção, gaveta e número

- **B1.** O predicado compartilhado exige autoria DP/RH humana e carimbo nulo. A seleção parte do universo autorizado e conta chamados distintos, independentemente do estado. `app/chamados/services/pergunta_no_app.py:134-160`
- **B2.** Os cartões e as abas utilizam as mensagens previamente carregadas, avaliadas pelo mesmo predicado. `app/chamados/services/fio.py:621-625`, `app/chamados/views.py:696,739-740`
- **B3 e B4.** A gaveta apresenta primeiro todos os marcados. O histórico recebe os filtros de data, o limite de 50 e os chamados correntes com notas legadas. Ambos utilizam o destino local ou GLPI. `app/chamados/views_arquivar.py:209-224`, `app/templates/chamados/partials/_meus_arquivados.html:8-42`
- **B5.** O GET conserva a novidade da fotografia entregue e inclui `chamados_nao_lidos` calculado após o carimbo. `app/api/views.py:1117-1132,1180-1193`
- **B6 e B7.** Android 35 e PWA recebem a quantidade verdadeira. Os dois kernels entregam zero na chave legada e preservam o badge de perguntas. A projeção mantém a prioridade consumida pelo painel do colaborador. `app/api/painel_do_app.py:49-50`, `app/core/views.py:253-273`, `app/api/views.py:329-387`, `app/api/views_core.py:311-367`, `app/chamados/services/pergunta_no_app.py:160-171`

### REDs B

| RED | Queda esperada na BASE e teste | Mutante literal proposto | [nao verificado]
|---|---|---|
| B-R1 | Número diferente de 4. `app/chamados/tests/test_chamado_interno_fatia2.py:358` | Substituir a contagem de chamados pela contagem dos followups elegíveis. Separadamente, acrescentar `status_local__in=VIVOS`, substituir `chamados_do_colab(colab)` por `ChamadoColaborador.objects.all()` ou retirar `origem_mensagem_dp='pessoa'`. `app/chamados/services/pergunta_no_app.py:136-160` |
| B-R2 | Seção de marcados ausente. `app/chamados/tests/test_c3_meus_arquivados.py:73` | Aplicar os filtros `criado_em__date__gte` e `criado_em__date__lte` aos marcados, acrescentar `[:50]` à seleção superior ou retirar `.exclude(pk__in=[c.pk for c in marcados])` do histórico. `app/chamados/views_arquivar.py:209-224` |
| B-R3 | Número inicial e seção superior ausentes. `app/chamados/tests/test_chamado_interno_fatia2.py:372` | Trocar o seletor de destino da seção superior por `{% url 'chamados:detalhe_local' c.pk as detalhe %}`. Separadamente, acrescentar uma exclusão de `ENCERRADOS` à confirmação de leitura do detalhe. `app/templates/chamados/partials/_meus_arquivados.html:11`, `app/chamados/views.py:249-254` |
| B-R4 | `chamados_nao_lidos` ausente da resposta. `app/chamados/tests/test_chamado_interno_fatia2.py:248` | Mover a expressão `chamados_nao_lidos_do_colab(colab).count()` para antes do escritor ou retirar `pk__in=followup_ids`. Outra mutação consiste em atribuir o número a `resposta.data` após `resposta.render()`. `app/api/views.py:1180-1193` |
| B-R5 | O renderizador deixa de receber o número posterior esperado. `app/chamados/tests/test_chamado_interno_fatia2.py:301` | Trocar `with transaction.atomic():` por `if True:`. `app/api/views.py:1180` |
| B-R6 | Mensagens automáticas ou legadas recebem marcador. `app/chamados/tests/test_meu_atendimento_caracterizacao.py:94` | Trocar `fu.novo_colaborador` por `fu.autor_tipo == 'dp_rh' and not fu.lido_colaborador_em`. Separadamente, restaurar a supressão persistente por `chamLidos` após o primeiro POST bem-sucedido. `app/templates/chamados/partials/_card_atendimento.html:61`, `app/templates/chamados/meu_atendimento.html:170-191` |
| B-R7 | Ícone Chamados recebe zero e chaves legadas apresentam a conta anterior. `app/core/tests/test_dashboard_badge.py:83` | Trocar `numero=chamados` por `numero=avisos` ou `numero=0`. Restaurar `'chamados_nao_lidos': chamados_nao_lidos` nos kernels. `app/api/painel_do_app.py:50`, `app/api/views.py:372`, `app/api/views_core.py:354` |
| B-R8 | A autoria indeterminada entra na conta antiga. `app/core/tests/test_dashboard_badge.py:83` | Retirar `origem_mensagem_dp='pessoa'` do predicado ou substituir `chamados_nao_lidos_do_colab(colab).count()` por `0` na projeção. `app/chamados/services/pergunta_no_app.py:136,160` |

Execução dos REDs e morte dos mutantes [nao verificado].

### Controles

Os testes abrangem os seis módulos internos, titular alheio, titular gestor, consulta administrativa, pergunta vinculada a interno, repetição da leitura e preservação de carimbos antigos. `app/chamados/tests/test_chamado_interno_fatia2.py:167-202,248-281,358-444`

A gaveta tem uma comparação de quantidade de consultas com um e 53 chamados marcados. O custo efetivo está [nao verificado]. `app/chamados/tests/test_c3_meus_arquivados.py:85-108`

## Testes vizinhos alterados de propósito [nao verificado]

| Arquivo | Alteração autorizada pelo aval |
|---|---|
| `app/chamados/tests/test_chamado_interno_fatia2.py:77,235-445` | Autoria humana, confirmação transacional, alcance e supressão legada. “O carimbo do GET do app valer so para o que ele entregou.” |
| `app/chamados/tests/test_c3_meus_arquivados.py:73` | Marcados visíveis independentemente das datas e do limite do histórico. “Mostra em cima, marcados [...] de qualquer data.” |
| `app/chamados/tests/test_meu_atendimento_caracterizacao.py:86-117` | Segunda mensagem humana volta a marcar. “Mensagem nova em chamado ja visto na lista tambem marca.” |
| `app/chamados/tests/test_e3_app_orm.py:28-78` | Encerrados incluídos, conta verdadeira e apresentação legada suprimida. “O numero [...] e so o que a pessoa consegue achar e zerar.” |
| `app/core/tests/test_dashboard_badge.py:42-138` | Chamados e Avisos apresentam suas quantidades, com dois chamados e três perguntas. “O numero volta ao icone Chamados no app e na PWA.” |
| `app/core/tests/test_tela_do_colab_navegador_chromium.py:59-85,274` | Fotografia dos dublês com autoria humana, registros automáticos e legados. “Texto que o sistema escreve sozinho [...] nao conta.” |
| `app/api/tests/test_painel_do_app.py:145-158` | Número verdadeiro no painel 35 e supressão legada. “O numero volta ao icone Chamados no app.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74-110,141-188` | Extração AST da seleção compartilhada e equivalência dos kernels. “O numero conta as escritas depois do pouso.” |
| `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py:115-191` | Painel com quantidade verdadeira e contratos legados revistos. Mesmo aval do número alcançável. |
| `app/colaboradores/tests/ui_painel_fontes.py:31-35` | Atualização dos alvos literais dos mutantes de precedência, acompanhando as chaves legadas. |
| `app/core/tests/test_tripwire_contagem_de_pendencia.py:81,141,371-377` | Declaração de contagem por estado retirada e teto reduzido de 24 para 23, conforme a inclusão de encerrados e a regra do próprio selo. |

O alvo de autoria da E3 continua situado dentro de uma definição de função, compatível com seu instrumento de mutação. `app/chamados/services/pergunta_no_app.py:134-136`, `app/chamados/tests/e3_mutantes.py:89-90,181-192`

## Apetite

Contagem por `git diff --numstat`, com registro de A antes da construção de B.

| Parte | Produção entram | Produção saem | Testes entram | Testes saem | [nao verificado]
|---|---:|---:|---:|---:|
| A | 22/45 | 12 | 35/100 | 1 |
| B | 78/200 | 47 | 256/350 | 68 |
| Total | 100 | 59 | 291 | 69 |

## Conferência e entrega

- Análise sintática dos arquivos Python alterados, equivalência AST dos dois `api_me` e `git diff --check` conferidos por inspeção estática.
- A instalação local do DRF não estava disponível ao interpretador. O projeto declara a versão 3.17.1. A integração efetiva da renderização está [nao verificado]. `app/requirements.txt:14`
- Caso de origem em produção, consultas efetivas, RED antecedente, mutantes, navegador e suíte inteira [nao verificado]. [nao verificado]

**LEI-AKITA.** Origem em `app/chamados/services/pergunta_no_app.py:134-160`, testemunha em `app/chamados/services/janela_colab.py:49-53`, escritor em `app/chamados/services/nota.py:132-139`. Juízes novos = 0.

Próximo portão da sessão conforme `CLAUDE.md:150-177` e `app/docs/CORTES.md:2279-2281`.

## 27/12 22:18 · sessao 8e278cd6a88f · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED 54 e 71, mutante e suite | onde: app/chamados/services/resolver.py:82

- **D1.** `folha_paga=False` nasce em `casos_de_he`. Removido o laço de `montar_casos`. Um escritor para a marca da HE. (`resolver.py:80-82,168-169`)
- **D2.** Conferidos todos os campos consumidos por `_linha`. Nenhum outro campo obrigatório ausente. (`lista_resolver_lavrada.py:153-176`)
- **D3.** Procurei comparações do dicionário inteiro nos testes de Resolver, gaveta, lavra e reconstrução. Encontrei comparações de campos selecionados, sem necessidade de ajuste. (`test_resolver.py:279-281`, `test_resolver_lavrado.py:31-41`, `test_resolver_lista_autoridades.py:936-952`, `test_lista_resolver_lavrada.py:65-109`) [nao verificado]

**D2 — campos conferidos**

| Campo | Origem |
|---|---|
| `colab`, `posto`, `praca`, `chamado` | `_caso`, resolver.py:50-53 |
| `lado`, `motivo`, `dia`, `abertura` | `casos_de_he`, resolver.py:80 |
| `empresa_id`, `minutos`, `competencia_he` | `casos_de_he`, resolver.py:81 |
| `folha_paga` | `casos_de_he`, resolver.py:82 |
| `resposta_pergunta_id`, `resposta_em` | `preencher_resposta`, resolver.py:256-258 |
| `competencia` | `enriquecer_casos`, resolver_caso.py:433 |
| `pergunta_exibida_id` | `enriquecer_casos`, resolver_caso.py:430 |
| `frase_calculada`, `frase_origem`, `frase_ausencia_id` | `frase_do_caso`, resolver_caso.py:157-158 |
| `verbo`, `dia_do_fato` | Opcionais na HE, lidos por `.get`, lista_resolver_lavrada.py:161-162 |

**RED**

- 54 — queda na BASE demonstrada pelo anexo x_2 em `test_resolver_lavrado.py:311`.
- 71 — escrito com relógio congelado, retrato anterior à publicação e entrada da competência na virada local do dia. Exige os 35 minutos e a indicação de tabela atualizada. (`test_resolver_lavrado.py:653-663`)

**Defeito a plantar**

Antes, `resolver.py:81-82`:

```python
competencia_he=(recorte['mes'], recorte['ano']),
folha_paga=False)
```

Depois:

```python
competencia_he=(recorte['mes'], recorte['ano']))
```

Falha esperada nos testes 54 e 71: `KeyError: 'folha_paga'` em `lista_resolver_lavrada.py:165`. [nao verificado]

**Teto**

- Produção — 2/6 linhas inseridas.
- Teste — 12/12 linhas inseridas. [nao verificado]
- `git diff --check` sem erros.

RED 71, GREEN, mutante, suite e comportamento em produção [nao verificado]. Certificação pelo Code e opus. [nao verificado]

LEI-AKITA: origem=resolver.py:64-83, testemunha=lista_resolver_lavrada.py:165, RED=test_resolver_lavrado.py:302,653, quem-mais-le=resolver.py:182-184,296-298 e resolver_lavrado.py:98-99, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:15 · sessao 669a8bdb4363 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, verificador e opus final | onde: app/chamados/views.py:855

### Entrega na cópia

- Predicado de acesso compartilhado entre Central e Resolver. `app/chamados/views.py:53`, `app/chamados/views_resolver.py:42`.
- Pílula Resolver sem número, com empresa selecionada, lado correspondente e espera visível, junto ao Raio-X. `app/templates/chamados/painel_gestao.html:252,393`.
- Retorno integral pelos filtros efetivos dos parciais HTMX. O envelope acompanha motivo, lado, filtros e paginação, preservando a assinatura do recorte. `app/chamados/views_resolver.py:271,305,314`, `app/templates/chamados/resolver.html:40,109`.

### Matriz RED e mutantes

| RED | Teste e queda esperada na BASE | Mutante a plantar | [nao verificado]
|---|---|---|
| L1 | Pílula ausente para gestor autorizado. `app/chamados/tests/test_resolver.py:155` | Em `views.py:53`, substituir o predicado por `return _is_gestor(user)`. |
| L2 | Link ausente para os três verbos. `app/core/tests/test_setas_voltar_origem.py:143` | Em `painel_gestao.html:401`, substituir o mapeamento de lado por `lado: 'resolver'`. |
| L3 | Retorno pelos filtros do parcial ausente. `app/core/tests/test_setas_voltar_origem.py:156` | Em `painel_gestao.html:396`, substituir a leitura de `efetivos` por `location.search.slice(1)`. |
| L4 | Envelope perdido na troca de motivo. `app/chamados/tests/test_resolver.py:187` | Em `views_resolver.py:314`, substituir `{**filtros, **origem}` por `filtros`. |
| L5 | Envelope perdido após a troca de lado. `app/chamados/tests/test_resolver.py:210` | Em `core/respostas.py:89`, substituir `permitida = _destino_permitido(request, origem)` por `permitida = bool(origem)`. |
| L6 | Pílula ausente. `app/chamados/tests/test_resolver.py:166` | Em `views.py:855`, importar `resolver` no topo e acrescentar `resolver.fila({}, '', None, timezone.now(), user=request.user)` para obter uma contagem global. |

Execução dos REDs, mutantes e suíte inteira reservada ao Code e ao verificador, conforme `app/docs/CORTES.md:2939`. Resultados [nao verificado].

### Apetite

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 66 | 120 |
| Testes | 137 | 150 | [nao verificado]

Contagem por `git diff --numstat` dos seis arquivos alterados.

### Imports novos

Todos no topo dos módulos.

- `tem_acao`, `reverse` — `app/chamados/views.py:13,19`.
- `_pode_abrir_resolver`, `contexto_volta` — `app/chamados/views_resolver.py:25,31`.
- `patch`, auxiliares de URL e `Pagina` — `app/chamados/tests/test_resolver.py:3,24`.
- `ChamadoColaborador` — `app/core/tests/test_setas_voltar_origem.py:19`.

### Conferência

A, B e C preservados pelo envelope da casa, com validação do destino em `app/core/respostas.py:80-121`. Sintaxe Python conferida por AST e `git diff --check` sem achados. Navegador e sintaxe JavaScript por Node [nao verificado], executáveis indisponíveis na cópia.

LEI-AKITA: origem=app/templates/chamados/partials/_lista_chamados.html:2, testemunha=app/core/respostas.py:80, RED=L1-L6, quem-mais-le=Central/Resolver, juizes novos=0, padrao=Single Source of Truth

## 27/12 22:09 · sessao a1a3f169e917 · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | proximo: despachar E1 e, depois, E2 com a guarda integral da prévia e do episódio efetivo | onde: app/folha/services/rescisao_veredito.py:109-149

A entrada travada do B1d existe. O escritor pode reutilizá-la. Há três encaixes que precisam constar dos pedidos: o cadastro da data de início, a repetição de um clique cujo veredito já passou a `ja_gerada` e a identificação de dois desligamentos efetivos com a mesma data civil. `app/colaboradores/models.py:40-175`, `app/folha/services/rescisao_veredito.py:72-76,109-149`, `app/colaboradores/services/desligamento.py:57-101,315-339`.

A cópia foi examinada pelo caminho fornecido. Ela não contém `.git`. A identidade do HEAD e o conteúdo da main `952cabf7b` estão [nao verificado].

## 1. E1 — Cadastro da data de início

| Pergunta | Resposta |
|---|---|
| Onde mora? | Em `Empresa`. Proponho `data_inicio_rescisao`, `DateField(null=True, blank=True)`. O campo ainda inexiste. `app/colaboradores/models.py:40-175`. |
| Quem vê o cadastro? | Usuário autenticado com `ver_cadastro`. `app/colaboradores/views.py:588-595`. |
| Quem edita? | Usuário com `editar_cadastro`, pela tela de inclusão e edição de empresa. `app/colaboradores/views.py:595-654`, `app/colaboradores/mixins.py:315-325`. |
| Qual tela? | `app/templates/colaboradores/empresa_form.html:12-59`. |
| Quem grava? | `criar_empresa` e `atualizar_empresa`, da porta de estrutura. `app/colaboradores/services/estrutura.py:17-32`, `app/core/portas.py:455-461`. |
| Qual trilha existe? | Esses dois escritores atualmente não registram autoria, antes e depois. A trilha do campo novo deve usar `evento`, com ator e modo estrito, na mesma transação. `app/colaboradores/services/estrutura.py:17-26`, `app/core/observ.py:94-155`. |
| Empresa sem data | Campo vazio no cadastro. Na rescisão, recusa `sem_data_inicio`. `app/folha/services/rescisao_veredito.py:68-83`. |
| Quem lê a data? | O veredito B1d exige a data explícita e a entrada travada exige um leitor aplicado à empresa relida. `app/folha/services/rescisao_veredito.py:55-57,135-149`. |

O dia de entrada da tela no ar será uma data civil cadastrada. A migration deve admitir nulo e preservar os cadastros existentes. O dia efetivo desse pouso está [nao verificado]. A ausência de data já tem resposta própria no veredito. `app/folha/services/rescisao_veredito.py:68-83`.

### Os dois cuidados do cadastro

**Sobrescrita concorrente.** `atualizar_empresa` faz `save()` da instância inteira. Um chamador com objeto antigo pode escrever por cima da data nova mesmo sem tê-la recebido como argumento. É necessário preservar campos omitidos e obter o valor anterior verdadeiro para a trilha. `app/colaboradores/services/estrutura.py:22-26`, `app/colaboradores/views.py:619-635`.

**Segunda porta pelo admin.** `EmpresaAdmin` deixa os campos editáveis por padrão, com exceção declarada para `regime_trabalhista`. O campo novo precisa ficar somente para leitura nessa porta. A gravação dos demais campos pelo admin também precisa preservar a data quando omitida. `app/colaboradores/admin.py:7-19`.

### Teto de tempo

O novo campo interfere exclusivamente na elegibilidade da rescisão individual, inclusive na competência anterior e na correção. A comparação é com a data da saída. `app/folha/services/rescisao_veredito.py:58-83`.

| Outros leitores do cadastro | Resposta que deve ser preservada |
|---|---|
| `app/ponto/janelas.py:48-84` | Corte e janela da competência. |
| `app/core/regua_cct.py:404-425` | Escolha entre piso legal e CCT. |
| `app/ponto/motor_calculo_v2.py:1622-1638` | Vigência e parâmetros da janela de HE. |
| `app/folha/export.py:1130-1158` | Retenção por HE no mensal. |
| `app/colaboradores/queries.py:78-87` | Universo de empresas visíveis e ativas. |
| `app/folha/export.py:57-63` | Destino mensal ou rescisório, H12. |

O censo de configuração enumera os campos atuais da empresa. O novo campo precisa entrar como `CONSUMIDO`, com seu leitor declarado e uma prova causal pelo veredito. `app/core/configuracao_efeito.py:201-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:93-123,230-263`.

## 2. E2 — A transação inteira

| Ordem | Ato | Porta existente ou trabalho necessário |
|---:|---|---|
| 1 | Abrir a transação | `transaction.atomic`, pelo escritor E2. Precedente em `app/folha/services/competencia_paga.py:93-113`. |
| 2 | Enumerar todas as empresas por PK | `_empresas`. `app/folha/services/rescisao_veredito.py:131-132`. |
| 3 | Travar todas, inclusive inativas e antigas | `travar_entrega`, já chamada pela entrada B1d. `app/folha/services/rescisao_veredito.py:137-143`, `app/folha/export.py:604-624`. |
| 4 | Travar a pessoa | `PerguntaDisputa.trava_na_ordem`. `app/folha/services/rescisao_veredito.py:144`, `app/chamados/models.py:3246-3256`. |
| 5 | Reler pessoa, empresa e catálogo | Entrada B1d, com rollback se o catálogo mudar durante a aquisição. `app/folha/services/rescisao_veredito.py:145-148`. |
| 6 | Reler permissão e escopo | Falta encaixar nessa entrada, antes do veredito: ator fresco, `tem_acao` e `get_colaboradores_visiveis`. `app/colaboradores/mixins.py:231-259,315-326`. |
| 7 | Reler data de início | Leitor E1, obrigatório na entrada travada. `app/folha/services/rescisao_veredito.py:149`. |
| 8 | Reler episódio, histórico, mensal, marca e veredito | `veredito_rescisao`. `app/folha/services/rescisao_veredito.py:55-128`. |
| 9 | Montar as linhas e exclusões | `montar_rescisao_txt`. `app/folha/services/rescisao_txt.py:44-125`. |
| 10 | Comparar a prévia mostrada | Falta P-7. O precedente de comparação sob transação está em `app/ponto/services/autorizacao_he_periodo.py:330-357`. |
| 11 | Gravar arquivo e participação | Modelos B1a disponíveis. Falta o escritor. `app/folha/models.py:261-289`. |
| 12 | Gravar trilha | `core.observ.evento`, estrito. `app/core/observ.py:94-155`. |
| 13 | Fechar a transação | Saída do mesmo `atomic`, depois da trilha. Precedente em `app/folha/services/competencia_paga.py:93-113`. |

A permissão precisa ser relida sobre uma instância nova do usuário. Há cache no objeto usado para determinar as competências do perfil, além da leitura de permissões nativas. `app/colaboradores/mixins.py:123-174,315-326`.

Os escritores concorrentes já conhecidos são o mensal da tela, o comando de regeração, a marca de paga fora e a edição cadastral da pessoa. `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,123-136`, `app/folha/services/competencia_paga.py:93-137`, `app/colaboradores/services/colaborador.py:152-162`.

O E2 chama uma vez a entrada travada do B1d. A ordem de aquisição fica naquela função. O novo escritor mantém o `atomic` aberto até terminar a gravação. `app/folha/services/rescisao_veredito.py:135-149`.

## 3. O episódio

| Ato | Como a casa registra |
|---|---|
| Agendamento | Guarda data e motivo, conserva a situação anterior e registra histórico com `MARCA_AGENDAMENTO`. `app/colaboradores/services/desligamento.py:191-205`. |
| Somente data registrada | `com_estado_do_desligamento` distingue essa situação do agendamento e da efetivação. `app/colaboradores/services/desligamento.py:104-121`. |
| Efetivação | Grava situação desligada, fecha vínculo e cria histórico efetivo, cujo PK entra na trilha. `app/colaboradores/services/desligamento.py:230-232,260-266`. |
| Reativação | Limpa a data e o motivo, volta a ativo, registra histórico de reativação. `app/colaboradores/services/desligamento.py:315-339`. |

Hoje o B1a guarda `colaborador_id` e `data_demissao`, e o B1d usa esse par para encontrar a rescisão vigente. `app/folha/models.py:273-289`, `app/folha/services/rescisao_veredito.py:72-76`.

**Achado H1.** A porta permite uma nova demissão com a mesma data depois de reativar a pessoa. A unicidade atual e o critério de leitura confundiriam os dois episódios. A ocorrência desse caso em produção está [nao verificado]. `app/colaboradores/services/desligamento.py:57-101,315-339`, `app/folha/models.py:285-289`.

A solução técnica proposta é guardar também o PK do histórico efetivo, excluindo os agendamentos e respeitando a sequência de reativação. Há campo `criado_em` nesse histórico e o escritor da efetivação já fornece seu PK. `app/colaboradores/models.py:570-589`, `app/colaboradores/services/desligamento.py:24,260-266`.

Para registros antigos sem histórico efetivo identificável, preservar a identidade disponível por pessoa e data. A compatibilidade desse caso com o acervo real está [nao verificado].

## 4. Repetição e correção

O B1a já oferece conteúdo integral, autoria, data, quantidade de linhas, empresa, código, HE excluída, índices das linhas, motivo e vínculo de substituição. `app/folha/models.py:261-289`.

A sequência de troca está escrita no teste do B1a: [nao verificado]

1. Criar o novo participante com `substituido_por=antigo`.
2. Alterar o antigo para `substituido_por=novo`.
3. Limpar `substituido_por` do novo.
4. Confirmar a transação.

A restrição condicional impede dois vigentes em qualquer passo. O desenho comporta um intervalo interno sem vigente. O rollback restaura o anterior. `app/folha/tests/test_rescisao_esquema.py:82-96`, `app/folha/models.py:285-289`.

O mesmo desenho deve aplicar-se à identidade efetiva do episódio, com compatibilidade para os registros anteriores à nova coluna. A execução da prova de banco está [nao verificado].

## 5. Prévia que mudou — P-7

O clique deve transportar uma representação canônica da prévia mostrada, contendo:

- Pessoa, empresa, episódio, competência, código usado e recorte. `app/folha/services/rescisao_veredito.py:61-65,77-81`, `app/folha/services/rescisao_txt.py:50-60`.
- Linhas em ordem, HE excluída por dia, minutos e motivo, dias sem decisão, avisos e recusas. `app/folha/services/rescisao_txt.py:22-41,54-58,106-125`.
- Momento, possibilidade de gerar, motivos, exigência de confirmação e referências mensais pertinentes. `app/folha/services/rescisao_veredito.py:85-128`.
- Identificador da participação vigente mostrada, quando for correção. `app/folha/services/rescisao_veredito.py:72-76`.

A comparação deve ocorrer dentro de H2. Para o conteúdo literal, a casa dispõe de `conteudo_do_txt` e `hash_do_txt`. A comparação integral também precisa das exclusões e da situação. `app/folha/export.py:556-584`, `app/ponto/services/autorizacao_he_periodo.py:330-357`.

**Achado da repetição.** Ao encontrar vigente, o B1d devolve `ja_gerada` antes da montagem. Comparar literalmente esse retorno com a prévia final do primeiro clique faria o segundo clique idêntico ser recusado. `app/folha/services/rescisao_veredito.py:109-118`.

Além disso, o esquema atual guarda a HE excluída e os índices das linhas, porém não possui uma fotografia completa da situação e das exclusões mostradas. `app/folha/models.py:270-289`.

E2 deve guardar a representação canônica da emissão e a versão apresentada no clique. Assim, pode reconhecer uma repetição da mesma solicitação, recompor pela mesma autoridade sob trava e devolver o arquivo guardado quando a entrada continua equivalente. Se as linhas, exclusões ou situação mudarem, retorna a prévia atual com indicação de mudança, sem nova gravação. Essa é a implementação proposta de P-7 sobre `app/folha/services/rescisao_veredito.py:104-128,135-149`.

Se a permissão deixou de existir, a resposta é de acesso recusado. `app/colaboradores/mixins.py:315-340`.

## 6. O que fica para B1f

| B1f | E2 deixa pronto |
|---|---|
| Exibir parcial, final e já gerada | Veredito, montagem e fotografia guardada. `app/folha/services/rescisao_veredito.py:55-128`. |
| Gerar pela rota | Serviço que verifica permissão, P-7 e todas as recusas, inclusive chamada direta. `app/folha/views_rescisao.py:27-57`, `app/folha/urls.py:13-19`. |
| Download e segunda via | Conteúdo literal guardado, nome, autoria, data e participação vigente. `app/folha/models.py:261-289`. |
| Mostrar correção ao lado do anterior e aviso de retirada na Domínio | Cadeia de substituição e identificação do episódio. `app/folha/models.py:281-289`. |
| Tradução das linhas | Conteúdo e índices da pessoa, empresa usada. O tradutor atual precisa receber a pessoa identificada pelo cadastro. `app/folha/pdf_export.py:69-149`. |
| Decidir HE na gaveta | Exclusões por dia e minutos. B1f usa a porta existente. `app/folha/services/rescisao_txt.py:22-41`, `app/ponto/portas/he.py:178`. |
| Renomear atalho e título | Alteração reservada ao pouso do botão, no ponto atual `app/folha/views_gestao.py:127-133`, com navegador em `app/folha/tests/test_smoke_gestao_folha.py:548-551`. |

A remissão específica ao corte da rescisão, exigida pelo contrato para o fechamento da fatia 1, ainda está pendente ao lado do DINHEIRO item 3. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2215-2216`.

---

# 7. PEDIDOS PRONTOS

## E1 — Data de início da rescisão no cadastro

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1e, E1.

APETITE: uma passada, até 180 linhas de produção e 180 de teste, total máximo de 360 inclusões. Contar somente linhas que entram. Teto proposto nesta leitura [nao verificado]. A fatia inteira conserva suas duas voltas de correção, conforme x_1. [nao verificado]

BASE: @H@ (B1d aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1: contrato aprovado, que manda.  
x_2: pedido anterior B1e.  
x_3: emenda da prévia.  
x_4: decisões da sessão, especialmente decisão 3.  
x_5: entrega B1d, leitor obrigatório da data.  
x_6: modelo de forma.

CASO-DE-ORIGEM: competências 10 e 11 anteriores à data de início cadastrada → rescisão recusada pela data, sem gravar marca de paga; empresa sem data também recusa. `app/folha/services/rescisao_veredito.py:68-83`, `app/docs/LEIS.md:763`.

ARQUIVOS:

- `app/colaboradores/models.py:40-175`.
- `app/colaboradores/migrations/0060_empresa_data_inicio_rescisao.py` (nova, número proposto).
- `app/colaboradores/views.py:595-654`.
- `app/templates/colaboradores/empresa_form.html:12-59`.
- `app/colaboradores/services/estrutura.py:17-32`.
- `app/colaboradores/admin.py:7-19`.
- `app/folha/services/rescisao_veredito.py:55-57,135-149`.
- `app/core/configuracao_efeito.py:201-236`.
- `app/core/tests/test_contract_configuracao_nao_mente.py:230-263`.
- `app/colaboradores/tests/test_empresa_data_inicio_rescisao.py` (novo).

leitores:
- `app/folha/services/rescisao_veredito.py:55-83,135-149` — condição inicial e entrada travada que recebe o leitor obrigatório.
- `app/colaboradores/views.py:588-654` — cadastro pela tela.
- `app/ponto/janelas.py:48-84` — leitor da janela da competência.
- `app/core/regua_cct.py:404-425` — leitor da régua por empresa.
- `app/ponto/motor_calculo_v2.py:1622-1638`, `app/folha/export.py:1130-1158` — parâmetros próprios de HE.
- `app/colaboradores/queries.py:78-87` — universo das empresas.

escritores:
- `app/colaboradores/services/estrutura.py:17-32` — escritor único da empresa.
- `app/core/portas.py:455-461` — inscrição existente desse escritor.
- `app/colaboradores/views.py:631-653` — chamadores da criação e edição.
- `app/core/observ.py:94-155` — escritor único da trilha, com `estrito=True`.
- `app/colaboradores/admin.py:7-19` — porta administrativa que precisa impedir edição direta do novo campo.

decisoes:
- E1-1. Criar `Empresa.data_inicio_rescisao`, `DateField(null=True, blank=True)`, por migration própria em colaboradores. Preservar as empresas existentes. A data de pouso será cadastrada explicitamente. `app/colaboradores/models.py:40-175`, `app/colaboradores/migrations/0030_empresa_dia_inicio_competencia.py:8-17`, `app/docs/LEIS.md:64`.
- E1-2. Na tela da empresa, fornecer campo de data com a explicação de que, vazio, a empresa não gera TXT de rescisão. Exigir a permissão de edição cadastral existente. `app/colaboradores/views.py:595-654`, `app/templates/colaboradores/empresa_form.html:12-59`.
- E1-3. Data inválida recusa a gravação e reexibe o formulário. Chave omitida preserva o valor cadastrado. Vazio explícito grava nulo. Aceitar data civil válida. `app/colaboradores/views.py:619-629`, `app/core/tests/test_contract_form_nao_descarta.py:59-90`.
- E1-4. Gravar pela porta de estrutura, com ator autenticado na mudança do campo. Reler o anterior sob a trava existente da empresa, escrever apenas os campos recebidos, conservar a normalização cadastral e registrar antes/depois em ISO ou nulo. Trilha estrita na mesma transação. `app/colaboradores/services/estrutura.py:17-32`, `app/colaboradores/models.py:172-175`, `app/folha/export.py:604-624`, `app/core/observ.py:94-155`.
- E1-5. Preservar a assinatura dos chamadores anteriores da porta. Proteger o campo no admin e impedir sobrescrita por uma instância antiga que esteja editando outros campos. `app/colaboradores/admin.py:7-19`, `app/colaboradores/services/estrutura.py:22-26`, `app/ponto/management/commands/aplicar_janela_he_total.py:119`.
- E1-6. Disponibilizar `ler_data_inicio_rescisao(empresa)` para a entrada B1d, aplicado à empresa realmente relida. A leitura pública continua sem gravação e a travada continua exigindo leitor. `app/folha/services/rescisao_veredito.py:55-57,135-149`.
- E1-7. Data nula ou posterior à saída recusa antes dos demais critérios. Igual à saída satisfaz essa condição. Mesma regra para competência anterior e correção. `app/folha/services/rescisao_veredito.py:66-83`.
- E1-8. Declarar o campo como `CONSUMIDO`, família `folha/export`, com leitor real da rescisão. Atualizar os contadores literais de 45 para 46 consumidos e de 72 para 73 declarações. Provar causalmente o efeito pelo veredito. `app/core/configuracao_efeito.py:215-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:239-263`.

RED

Os esperados abaixo vêm do contrato x_1 e da decisão 3 de x_4.

| Teste | Esperado pela regra | Defeito a plantar | [nao verificado]
|---|---|---|
| `test_inicio_nulo_e_anterior_ao_corte` | Nulo recusa. Saída 26/12 com início 27/12 recusa. Saída 27/12 satisfaz a condição inicial. `app/folha/services/rescisao_veredito.py:68-83`. | Aceitar nulo ou trocar `>` por `>=`. |
| `test_inicio_precede_anterior_e_correcao` | O corte inicial recusa também nesses dois atos. `app/folha/services/rescisao_veredito.py:77-83`. | Aplicar o corte apenas à primeira geração da competência atual. |
| `test_cadastro_valida_e_preserva_ausente` | Data válida persiste, inválida recusa, POST antigo conserva, vazio explícito limpa. `app/colaboradores/views.py:619-654`. | Usar o dia corrente como default ou converter chave ausente em nulo. |
| `test_empresa_inicio_permissao_e_trilha` | Sem `editar_cadastro`, nenhuma alteração. Com permissão, ator e valores exatos antes/depois. `app/colaboradores/mixins.py:315-340`, `app/core/observ.py:94-155`. | Retirar a guarda ou a trilha. |
| `test_falha_da_trilha_desfaz_data` | Falha na auditoria conserva a data anterior. `app/core/observ.py:94-110`. | Engolir a falha ou gravar fora do `atomic`. |
| `test_cadastro_antigo_nao_sobrescreve_inicio` | Objeto carregado antes de nova data, ao editar outro campo, conserva a data nova. `app/colaboradores/services/estrutura.py:22-26`. | Restaurar `save()` integral da instância antiga. |
| `test_admin_nao_edita_inicio` | Campo novo somente para leitura no admin e gravado pela tela própria. `app/colaboradores/admin.py:7-19`. | Retirar o campo do `readonly_fields`. |
| `test_leitor_real_sob_trava` | Data cadastrada, alterada antes da aquisição, é a data que decide. `app/folha/services/rescisao_veredito.py:135-149`. | Ler o objeto antigo antes da trava. |
| `test_inicio_nao_altera_mensal_e_regua` | Mesma janela, mesma régua, mesma seleção, mesmas linhas e hash mensais ao variar somente a data inicial. `app/ponto/janelas.py:48-84`, `app/folha/tests/test_lista_do_mensal.py:212-225,250-271`. | Usar a data rescisória para filtrar o mensal. |

GUARDA: configuração, formulário, admin, porta cadastral, B1d R8 e leitores indicados na seção 8. Datas e instantes explicitamente fixados.

JUNÇÃO: na cópia, a última migration de colaboradores é `0059_ligacao_conta`, logo `0060` é a numeração proposta. Conferir a ponta real 

[truncado em 20000 de 43973 caracteres]

## 27/12 22:06 · sessao 5f061d24be0b · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e suite | onde: app/chamados/tests/test_resolver_lavrado.py:285

- **D1.** Permissão criada na fixture do teste 52. Conferi os demais testes, que usam o superusuário de `test_resolver.py:48`, os motivos declarativos de `catalogo/modulos.py:206` e o catálogo de ausências em `ponto/catalogo/ausencias.py:269`. (`test_resolver_lavrado.py:290`)
- **D2.** Pílula identificada pelo rótulo HE, com expectativas `não medida` e `0`. (`test_resolver_lavrado.py:306,319`)
- **D3.** Ana e Bia distinguem os dois cenários concorrentes. Asserções preservadas. (`test_resolver_lavrado.py:471`)
- **D4.** A função de contagem mediu **77 na BASE**. São 72 anteriores, três do aviso na foto e dois da reversão por aviso de terceiro. Registrado 77. (`test_e4c_f5_duble_conforme.py:35`, `test_e4b_c4v7_memoria.py:441,510,511,524,525`)
- **D5.** As duas mudanças de `CLASSIFICAR` conferem com o censo real executado na BASE. (`core/tests/test_medida_turno_do_par.py:350,359`)

**Teto:** 0/0 linhas de produção e 14/30 linhas de teste, distribuídas em 10 + 2 + 2 nos três arquivos autorizados. [nao verificado]

**Mutantes a conferir:**

- 52 — trocar `return chamados` por `return linhas`. (`resolver_lavrado.py:74`)
- 53 — medir HE somente quando houver casos de HE. (`views_resolver.py:299`)
- 56 — retirar `agora=` da chamada a `DecisaoPergunta.composta`. (`resolver_lavrado.py:138`)

AST dos três arquivos e `git diff --check` conferidos. Suite e execução dos mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=resolver_lavrado.py:69, testemunha=views_resolver.py:140, RED=test_resolver_lavrado.py:285, quem-mais-le=core/tests/test_medida_turno_do_par.py:631, juizes novos=0, padrao=Single Source of Truth.

## 27/12 22:05 · sessao 3d4b60cf005d · - · - · origem=Ronald (tmux)

Achados para os pedidos:

- **E1:** o novo campo exige declaração de efeito pelo leitor da rescisão, incluindo os contadores de campos consumidos (45→46) e declarados (72→73). `app/core/configuracao_efeito.py:181-235`, `app/core/tests/test_contract_configuracao_nao_mente.py:39-97,239-261`.
- O escritor cadastral salva a instância inteira, permitindo sobrescrita por objeto antigo. Preservar a data quando omitida pelos demais chamadores. O Django admin precisa manter o campo somente para leitura. `app/colaboradores/services/estrutura.py:22-26`, `app/colaboradores/admin.py:7-19`.
- **E2:** declarar ambos os modelos rescisórios na família `folha/export` e estender o teste do escritor único. Novo módulo declarado precisa de inscrição de bolha. `app/core/portas.py:505-520`, `app/folha/tests/test_chokepoint_folha_gate.py:32-79`, `app/core/tests/test_selo_mapa_contrato.py:41-58`.
- A sequência segura de substituição está provada no teste existente, criando o sucessor provisoriamente substituído pelo anterior, invertendo o apontamento do anterior e liberando a vigência do sucessor. `app/folha/tests/test_rescisao_esquema.py:82-96`.
- Uma coluna adicional para guardar a prévia exige ajuste no teste de esquema e no teste que aplica e desfaz manualmente a migration 0015. `app/folha/tests/test_rescisao_esquema.py:56-80,137-200`.
- Precedente real de concorrência com conexões separadas e sincronização por evento. `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:16-24,34-59`.
- Os testes AST de formulário, desligamento e censo usam posições calculadas da fonte. Nenhuma âncora física rígida dos arquivos candidatos foi identificada na busca. `app/core/tests/test_contract_form_nao_descarta.py:59-90`, `app/core/tests/test_selo_leitores_de_desligamento.py:183-216`, `app/core/tests/test_censo_escritas.py:268,275`. Outras âncoras permanecem [nao verificado].

Execução, suíte, banco e produção [nao verificado]. Nenhum arquivo foi gravado. [nao verificado]

## 27/12 22:05 · sessao e8721d2f3bbc · - · - · origem=Ronald (tmux)

E2 está preparado para aproveitar `veredito_rescisao_travado`, com quatro encaixes técnicos a resolver. `app/folha/services/rescisao_veredito.py:135-149`.

- **Transação e permissão.** O escritor abre `transaction.atomic`, chama a entrada travada existente e confere a permissão sobre uma instância nova do usuário e o escopo da pessoa, depois da aquisição e releitura cadastral. A trilha usa `evento(..., estrito=True)` antes do commit. `app/folha/export.py:604-624`, `app/colaboradores/mixins.py:231-259,315-326`, `app/core/observ.py:94-155`.
- **P-7 e repetição.** A resposta `ja_gerada` atualmente termina sem montagem. Acrescentar à mesma autoridade a possibilidade de recompor a entrada original sob trava, preservando os vetos respectivos. Guardar a representação canônica da prévia e a versão que o clique pretende substituir, permitindo distinguir repetição idêntica de correção sobre versão vencida. `app/folha/services/rescisao_veredito.py:63-65,104-128`, `app/folha/models.py:261-289`.
- **Episódio.** O esquema atual usa pessoa e `data_demissao`. A porta permite nova demissão com a mesma data depois de reativar, deixando uma possível colisão dessa identidade. O histórico efetivo tem PK próprio, distingue o marcador de agendamento e registra a reativação. A ocorrência desse caso em produção está [nao verificado]. `app/folha/models.py:273-289`, `app/colaboradores/services/desligamento.py:57-121,191-205,230-232,260-266,315-339`.
- **Correção atômica.** Criar a nova participação inicialmente apontada para a antiga, mudar a antiga para apontar à nova e retirar o apontamento da nova. O banco mantém a restrição durante toda a troca. Esse procedimento já está provado no desenho do teste B1a, cuja execução não foi feita nesta leitura. `app/folha/tests/test_rescisao_esquema.py:82-96`.

Arquivos adicionais necessários para a guarda P-7 são o modelo, a migration aditiva correspondente e o teste que declara exatamente os campos. Registrar os dois novos escritores nas famílias e nas portas. `app/folha/models.py:261-289`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:23-69,109-139`, `app/folha/tests/test_rescisao_esquema.py:56-79,137-178`, `app/core/portas.py:73-79,505-520`.

Reaproveitar o precedente de duas conexões PostgreSQL sincronizadas por evento, presente em `app/colaboradores/tests/test_desligamento_liquida_fio_corrida.py:17-59`.

Leitura feita sem gravação ou execução de testes. Resultados dos REDs, concorrência real, migrations em produção e código da main 952cabf7b [nao verificado].

## 27/12 22:04 · sessao a07ca3ecb1b3 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: resolver choque de fixtures e executar RED-CERTO pelo Code | onde: app/core/tests/test_painel_campo.py:55-63

## Entrega parcial — A CHAVE

Diff construído sobre a BASE `e83d56de4a6b8f0b07adcf6a75888f40e2f456f4`.

**Ap​​etite respeitado.** Entraram 391 linhas de produto e 720 de testes, dos limites respectivos de 400 e 800. O selo principal está em `app/core/tests/test_chave_contas.py:1`.

### Decisões tomadas

- Escritas de privilégio exigem `tem_acao(ator)` sem argumentos. Leitura mantém a autorização vigente. `app/core/views_usuarios.py:215`, `app/core/views_quadro.py:22`.
- Credenciais de conta superusuária são protegidas no escritor compartilhado, com releitura sob transação. `app/core/credenciais.py:53-68`.
- Cadastro ordinário preserva perfil, usuário associado e exigência de troca de senha vigentes. `app/colaboradores/services/colaborador.py:163-166`.
- User e Group receberam administradores próprios, com proteção por operação e campo. `app/core/admin.py:113-210`.
- O censo passou a identificar escritas explícitas de privilégios, inclusive M2M, flags e relações through. `app/core/censo_escritas.py:849-901`.

## Bloqueios

1. **Fixtures fora dos arquivos autorizados.** `app/core/tests/test_painel_campo.py:55-63` promove duas contas a superusuário e prepara a ligação usando o ator comum definido em `app/colaboradores/tests/test_ligacao_conta.py:39,58`. Há também POSTs de escrita reservada com esse ator em `app/core/tests/test_smoke_supervisao_campo.py:1561,1563,1567`. A incompatibilidade com a nova guarda é identificável no código. Falhas efetivas da suíte [nao verificado].

2. **RED 56 incompleto na tela de supervisores.** O contexto da tela é produzido por `app/core/views_painel_campo.py:108-116` e a gaveta oferece exclusão em `app/templates/core/partials/_supervisor_gaveta.html:42`. Ambos estão fora da lista autorizada. A proteção no servidor foi implementada em `app/colaboradores/services/estrutura.py:397-447`.

3. **Certificação pendente.** RED na BASE, mutantes executados, suíte inteira, comportamento efetivo do Django Admin, verificador e APROVA-DIFF [nao verificado]. [nao verificado]

4. **Caso JSP06.** Fixture sintética de Supervisão e DP com comparação das 33 ações escrita em `app/core/tests/test_chave_contas.py:636`. Igualdade dos 891 booleanos em produção [nao verificado].

## Mutantes a plantar pelo Code

Os trechos abaixo são as substituições propostas sobre a cura. Sua execução e mordida [nao verificado].

| RED | Sítio | Antes → depois |
|---|---|---|
| 01 | `views_usuarios.py:215` | `if not tem_acao(request.user):` → `if not tem_acao(request.user) and request.POST.get('acao') != 'add':` |
| 02 | Mesmo sítio | Substituir `'add'` por `'remove'` no mutante anterior. |
| 03 | `views_quadro.py:22` | `if not tem_acao(request.user):` → `if not tem_acao(request.user) and request.POST.get('valor') != '1':` |
| 04 | Mesmo sítio | Substituir `'1'` por `'0'`. |
| 05 | `views_usuarios.py:266` | `if not tem_acao(request.user):` → `if False:` |
| 06–08 | `views_usuarios.py:386` | A mesma guarda → `if not tem_acao(request.user) and request.POST.get('acao') != 'renomear':`, respectivamente `'toggle_ativo'` e `'excluir'`. |
| 09–10 | `views_usuarios.py:287,87` | `if not tem_acao(request.user):` → `if False:` em cada porta. |
| 11 | `views_usuarios.py:359` | `user = credenciais._travar_alvo(user.pk, request.user)` → `user = User.objects.select_for_update().get(pk=user.pk)` |
| 12–13 | `credenciais.py:229,242` | `user = _travar_alvo(user.pk, getattr(request, 'user', None))` → `user = User.objects.select_for_update().get(pk=user.pk)` |
| 14 | `credenciais.py:168` | `if not tem_acao(getattr(request, 'user', None)):` → `if False:` |
| 15 | `colaboradores/views.py:1601` | `if _cpf_trocou:` → `if False:` |
| 16–18 | `credenciais.py:84,102,120` | `u = _travar_alvo_colaborador(colaborador, request)` → `u = colaborador.usuario` |
| 19 | `credenciais.py:196` | `_travar_alvo_colaborador(colaborador, request)` → `pass` |
| 20–21 | `colaboradores/views.py:1818,1844` | Retirar a respectiva chamada a `_travar_alvo_colaborador`, substituindo por `pass`. |
| 22 | `services/desligamento.py:173` | `credenciais._travar_alvo_colaborador(dono, request)` → `pass`. O selo observa também a primeira escrita. |
| 23 | `services/desligamento.py:323` e `credenciais.py:142` | Retirar a conferência prévia e substituir `u = _travar_alvo_colaborador(colaborador, request)` por `u = colaborador.usuario` em `definir_acesso`. |
| 24 | `services/estrutura.py:414` | `_conferir_conta_protegida(usuario_id, ator)` → `pass` |
| 25, 27 | `services/estrutura.py:446` | `(usuario_id, substituta)` → `(substituta,)` |
| 26 | `services/estrutura.py:446,414` | `(usuario_id, substituta)` → `(usuario_id,)` e retirar a conferência da substituta em `ligar_conta`. |
| 28 | `views_supervisao_campo.py:231` | `estrutura._conferir_conta_protegida(conta, ator)` → `pass`. O teste observa também se o movimento de postos chegou a ser chamado. | [nao verificado]
| 29 | `admin.py:117` | `return tem_acao(request.user) and super().has_add_permission(request)` → `return super().has_add_permission(request)` |
| 30–33 | `admin.py:114,143-150` | Retirar, individualmente, `'groups'`, `'user_permissions'`, `'is_staff'` ou `'is_superuser'` de `campos_privilegio` e da respectiva conferência em `_privilegios_alterados`. |
| 34, 36 | `admin.py:120,126` | Retirar `(obj is None or not obj.is_superuser or tem_acao(request.user)) and` e substituir `if obj is not None and obj.is_superuser:` por `if False:`. |
| 35 | `admin.py:120` | Retirar a condição sobre a conta superusuária de `has_change_permission`. |
| 37–38 | `admin.py:132` | `if obj.is_superuser or obj.is_staff or obj.groups.exists() or obj.user_permissions.exists():` → `if False:` |
| 39–41 | `admin.py:188-203` | Retirar `tem_acao(request.user) and` da permissão correspondente. Para edição, retirar também a restrição de campos e, para exclusão em massa, a guarda do POST na listagem. |
| 42 | `admin.py:208` | `admin.site.register(User, ContasAdmin)` → `admin.site.register(User, UserAdmin)` |
| 52 | `views_usuarios.py:215` | `if not tem_acao(request.user):` → `if not _requer_admin(request):` |
| 53 | `services/colaborador.py:163-166` | Restaurar o `colab.save()` completo da BASE. |
| 54 | `credenciais.py:229` | `user = _travar_alvo(user.pk, getattr(request, 'user', None))` → `user = user` |
| 55 | `censo_escritas.py:771` | Retirar o `v.achados.extend(...)` das escritas de privilégio. |
| 56 | `templates/core/config/_ficha_setor.html:40` | `{% if not pode_escrever_privilegios %}disabled{% endif %}` → trecho vazio. Nas demais fichas, substituir individualmente a condição de autoridade pela condição `{% if request.user.is_authenticated %}`. |

### Mutantes de preservação

| RED | Substituição proposta |
|---|---|
| 57–58 | Exigir `tem_acao(request.user)` nos GETs de Contas, setores, quadro e gestão de usuários. `views_usuarios.py:107,163,236`, `views_quadro.py:14`, `colaboradores/views.py:1735`. |
| 59–60 | `if not _requer_admin(request):` → `if not tem_acao(request.user):` em `views_usuarios.py:349`. |
| 61–63, 66, 68–69 | `if usuario.is_superuser and not tem_acao(ator):` → `if not tem_acao(ator):` em `credenciais.py:57`. |
| 64–65 | Retirar `'editar_cadastro'` da chamada a `tem_acao` nas respectivas portas de admissão e edição. `colaboradores/views.py:1338,1492`. |
| 70 | Antes de `user.set_password(senha_nova)`, inserir `if not tem_acao(user): raise ContaProtegida('Recusado')`. `credenciais.py:267`. |
| 71 | `if conta is not None and conta.is_superuser and not tem_acao(ator):` → `if conta is not None and not tem_acao(ator):`. `services/estrutura.py:399`. |
| 72 | `not tem_acao(quem, 'gerir_usuarios')` → `not tem_acao(quem)`. `core/services/carga_semanal.py:27`. |
| 73 | `if not user or not user.is_authenticated or not user.is_active:` → `if not user or not user.is_authenticated:`. `colaboradores/mixins.py:320`. |
| 78 | `permitidas = alvo & user.get_all_permissions()` → `permitidas = set()`. `colaboradores/mixins.py:325`. |

## Linhas que entram por arquivo

Contagem de adições do diff local.

| Produto | Linhas |
|---|---:|
| `app/colaboradores/services/colaborador.py` | 9 |
| `app/colaboradores/services/desligamento.py` | 6 |
| `app/colaboradores/services/estrutura.py` | 10 |
| `app/colaboradores/views.py` | 43 |
| `app/core/admin.py` | 108 |
| `app/core/censo_escritas.py` | 63 |
| `app/core/credenciais.py` | 53 |
| `app/core/portas.py` | 22 |
| `app/core/views_quadro.py` | 3 |
| `app/core/views_supervisao_campo.py` | 2 |
| `app/core/views_usuarios.py` | 36 |
| `app/templates/colaboradores/editar.html` | 5 |
| `app/templates/colaboradores/gestao_usuarios.html` | 4 |
| `app/templates/core/config/_ficha_setor.html` | 9 |
| `app/templates/core/config/_ficha_usuario.html` | 10 |
| `app/templates/core/config/usuarios_ad.html` | 8 |
| **Total** | **391** |

| Testes | Linhas | [nao verificado]
|---|---:|
| `app/core/tests/test_chave_contas.py` | 681 |
| `app/core/tests/test_f2_setores_cutover.py` | 3 |
| `app/core/tests/test_novo_usuario_admin.py` | 7 |
| `app/core/tests/test_quadro_setores.py` | 3 |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py` | 9 |
| `app/core/tests/test_supervisao_campo.py` | 6 |
| `app/core/tests/test_u3b_vinculos.py` | 5 |
| `app/core/tests/test_u4bc_grupo_super.py` | 3 |
| `app/core/tests/test_u5_criar_usuario_ad.py` | 3 |
| **Total** | **720** |

## Conferência realizada

- Análise sintática AST dos arquivos Python alterados concluída.
- Censo estático de privilégios retornou zero escritas explícitas fora do registro. `app/core/censo_escritas.py:886-901`, `app/core/portas.py:548`.
- `git diff --check` concluído sem apontamentos.

Essas verificações são estáticas. A cura permanece pendente de homologação pelo Code e pelo opus, conforme `.claude/skills/cura-e-selos/SKILL.md:34-54`.

## 27/12 22:04 · sessao 6b5df9e71959 · - · - · origem=Ronald (tmux)

E1 exige o campo persistido, tela, escritor com trilha, proteção do admin, declaração no censo e leitor real do B1d. O nome proposto é `Empresa.data_inicio_rescisao`, `DateField(null=True, blank=True)`, sem preenchimento automático. `app/colaboradores/models.py:40-175`, `app/folha/services/rescisao_veredito.py:55,135-149`.

Achados relevantes:

- O escritor existente atualiza a empresa usando `save()` sem trilha. Deve preservar o novo campo quando ausente no pedido e registrar autoria, antes/depois e rollback da gravação quando a trilha falhar. `app/colaboradores/services/estrutura.py:17-32`, `app/core/observ.py:94-140`.
- O admin deixaria o novo campo editável. Acrescentar o campo ao `readonly_fields` e conservar a porta existente de cadastro. `app/colaboradores/admin.py:7-19`.
- O censo exige declarar a chave como `CONSUMIDO`, com a autoridade real da rescisão. A contagem literal deverá passar de 45 para 46 campos consumidos e de 72 para 73 declarações. `app/core/configuracao_efeito.py:201-236`, `app/core/tests/test_contract_configuracao_nao_mente.py:93-123,230-263`.
- A migration própria seria `0060` na cópia. A de folha existente é `0015`, dependente da `0059` de colaboradores. Os números do lado `952cabf7b` estão [nao verificado]. `app/colaboradores/migrations/0059_ligacao_conta.py:7-15`, `app/folha/migrations/0015_rescisao_e_quem_saiu_no_mensal.py:73-77`.

Leitura realizada sem gravações ou testes. [nao verificado]

## 27/12 22:03 · sessao 0336d9b9dc34 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · leitura · origem=Code

RESUMO: achado | proximo: corrigir passo 3, volta 2 de 2, e construir passo 4 de 4 | onde: app/api/views.py:1182

A cópia contém o código descrito em x_4 e x_5. A identidade Git do commit está [nao verificado], pois a cópia não contém o repositório Git. [nao verificado]

## 1. O LAÇO

**mesma classe? nao**

- **x_6, primeiro bloqueio:** “a condição `not gestor` impede o carimbo”. Era a exclusão indevida de um titular autorizado.
- **x_6, segundo bloqueio:** “redireciona para o detalhe local, que exige ticket nulo e responde 404”. Era um erro no destino da abertura.
- **x_5, bloqueio atual:** “Se essa renderização falhar, as mensagens estarão carimbadas sem entrega”. É um erro na ordem da confirmação de leitura.

Os dois primeiros bloqueios foram corrigidos. O terceiro exige completar a entrega do passo 3. O gatilho por classe, portanto, não dispara. Cabe a última volta autorizada pelo contrato. `app/chamados/views.py:220,248-306,583-586`, `app/api/views.py:1178-1184`, `CLAUDE.md:216-233`, `app/docs/CORTES.md:2279`

### Existe conteúdo produzido pelo GET que não pode virar JSON?

Não encontrei produtor de valor de tipo incompatível com JSON no caminho de produção examinado.

| Conteúdo da resposta | Tipo e origem |
|---|---|
| Identificadores, quantidades, reaberturas | Inteiros ou `None`. `app/api/views.py:1133,1143,1173-1174` |
| Assunto, descrição, estado, urgência | Strings de campos do modelo ou rótulos. `app/chamados/models.py:54-90`, `app/api/views.py:63-67,1134-1139` |
| Mensagens | Strings, booleano `novo` e data formatada como string. `app/chamados/models.py:1895-1904`, `app/api/views.py:1125-1131` |
| Datas do chamado e perguntas | Strings produzidas por `strftime` ou `isoformat`, ou `None`. `app/api/views.py:1140-1142,1157-1158,1166` |
| Opções e resposta da pergunta | `JSONField`, texto e rótulo obtido das opções, nome do posto ou escala. `app/chamados/models.py:3056-3063,4488-4512` |
| Marcos projetados | Dicionários de strings, booleanos e `None`. A hora do marco já nasce como string. `app/chamados/services/declaracao_texto.py:130-141,497-508`, `app/api/views.py:1087-1095` |
| Anexo pendente e permissões | Dicionário de inteiro e strings, `None`, booleanos. `app/api/views.py:1053-1058,1144-1145,1175` |

O `contexto_json` inteiro, objetos de modelo, datas cruas, querysets e arquivos não entram nesse corpo. `app/api/views.py:1040-1058,1125-1181`

**Conclusão:** falha efetiva de serialização causada por um valor produzido nessas portas [nao verificado]. A ordem incorreta do carimbo está demonstrada pelo código. O RED do renderizador prova a garantia de entrega exigida pelo contrato, mesmo sem um caso real de JSON inválido identificado. `app/api/views.py:1178-1184`, `app/chamados/tests/test_chamado_interno_fatia2.py:230-250`

## 2. COMO É HOJE

### A. Portas de leitura

| Porta | Quem abre, o que entrega e quando carimba |
|---|---|
| GET `/api/chamados/v2/` | Titular autenticado. Entrega a janela autorizada, com followups pré-carregados. Recolhe IDs DP/RH efetivamente serializados. Constrói `Response`, carimba e retorna para renderização. `app/api/views.py:962-975,1009-1010,1117-1131,1178-1184` |
| Gaveta Arquivados | Titular, inclusive gestor na própria tela. Entrega links para os chamados fora da lista. Abrir a gaveta não carimba. `app/chamados/views_arquivar.py:200-222` |
| Detalhe local | Materializa mensagens, renderiza HTML e chama o escritor posteriormente, sob guarda de GET, resposta 200 e titularidade. `app/chamados/views.py:248-253,583-586` |
| Detalhe GLPI | Resolve o ticket, incorpora mensagens locais do titular autorizado, renderiza e chama o mesmo confirmador. `app/chamados/views.py:257-306` |
| Unitária | POST autenticado, chamado do titular e `followup_ids`. Carimba antes de construir `JsonResponse`. `app/chamados/views.py:1242-1257` |
| Lote | POST, colaborador vinculado, filtro pelo universo autorizado e pelos IDs apresentados. Carimba e depois monta JSON com a quantidade atualizada `n`. `app/chamados/views.py:1260-1268` |

O detalhe já segue a ordem correta. Unitária e lote têm a mesma vulnerabilidade de ordenação do GET, embora seus corpos JSON sejam compostos apenas de strings e, no lote, um inteiro. A entrega das mensagens web antecede o POST confirmador. `app/chamados/views.py:248-253,1255-1268`, `app/templates/chamados/meu_atendimento.html:170-191`

### B. Número e gaveta

Há **dois cálculos concorrentes da quantidade de chamados não lidos**.

| Leitor | Cálculo atual |
|---|---|
| Meu Atendimento e suas abas | Chamados da janela com qualquer followup `dp_rh` sem carimbo. Soma separadamente Pendências e Solicitações. `app/chamados/views.py:684,695-707,735-742` |
| Projeção comum dos dois `/api/me/` e painel do colaborador | Chamados distintos do universo autorizado, somente `VIVOS`, com qualquer followup `dp_rh` sem carimbo. Perguntas pendentes têm prioridade no badge. `app/chamados/services/pergunta_no_app.py:131-162` |

Os demais leitores estão assim.

- **Gaveta:** complemento da lista corrente, seguido dos filtros de data, total e limite de 50. Nenhuma seção marcada. `app/chamados/views_arquivar.py:209-222`
- **Cartão web:** qualquer nota DP/RH sem carimbo recebe destaque e publica `data-followup-id`. A aba aberta confirma seus IDs pelo lote. `app/templates/chamados/partials/_card_atendimento.html:53-66`, `app/templates/chamados/meu_atendimento.html:156-191`
- **Cartão nativo:** `novo` e `nao_lidos` contam mensagens DP/RH da fotografia anterior ao carimbo. Falta o número geral posterior ao carimbo. `app/api/views.py:1117-1131,1143,1178-1184`
- **App 35:** `painel` fornece número para Avisos. Chamados recebe zero pelo default de `_icone`. `app/api/painel_do_app.py:23-27,41-50`
- **PWA:** a view fornece o número de perguntas. Somente Avisos exibe número. `app/core/views.py:237-255,265-274`, `app/templates/core/dashboard_colaborador_v2.html:74-83`
- **Painel do colaborador:** consome a projeção e renderiza seu badge com a prioridade existente. `app/colaboradores/views.py:1169-1170`, `app/templates/colaboradores/partials/painel_colaborador.html:195-196`
- **Android 34 e iPhone:** o servidor entrega as chaves antigas `chamados_nao_lidos` e `chamados_badge` com a conta atual. A existência de navegação utilizável até Arquivados nos binários instalados está [nao verificado]. `app/api/views.py:325-329,370-372`, `app/api/views_core.py:309-313,354-356`, `app/docs/CORTES.md:1812,1906-1908`

## 3. O MENOR CAMINHO

### A. Corrigir a confirmação

No GET DRF, registrar a chamada de `nota.marcar_lidas` como callback posterior à renderização da própria resposta, por `add_post_render_callback`. A interface da biblioteca instalada está [nao verificado]. O construtor deve comprová-la pelo RED da porta real. O ponto de encaixe é `app/api/views.py:1178-1184`.

Para a parte B, há uma particularidade: o número precisa nascer **depois do carimbo** e aparecer no corpo efetivamente enviado. O callback deve executar, numa transação:

1. O escritor existente, uma vez, sobre a fotografia entregue.
2. A leitura da conta canônica posterior ao carimbo.
3. A atualização de `response.data` e dos bytes renderizados da resposta.

Uma falha na renderização final deve desfazer a transação. Alterar somente `.data` depois da renderização deixaria o corpo entregue desatualizado. Esse encaixe técnico precisa de RED próprio. `app/api/views.py:1178-1184`, `app/chamados/services/nota.py:132-139`

Na unitária, construir antecipadamente o `JsonResponse` de sucesso. No lote, envolver a escrita e a construção do JSON que contém `n` em `transaction.atomic`, para que eventual falha desfaça a leitura. O escritor canônico já devolve a quantidade efetivamente atualizada. `app/chamados/views.py:1255-1268`, `app/chamados/services/nota.py:132-139`

### B. Corrigir na origem

A autoridade permanece em `pergunta_no_app.py`, usando `chamados_do_colab` e o campo de autoria já entregue pelo passo 1. `app/chamados/services/pergunta_no_app.py:131-150`, `app/chamados/services/janela_colab.py:49-53`, `app/chamados/models.py:1897-1903`

Extrair a seleção existente para servir aos leitores, com um único predicado:

- `autor_tipo='dp_rh'`;
- `origem_mensagem_dp='pessoa'`;
- `lido_colaborador_em IS NULL`;
- chamado pertencente ao universo autorizado do titular.

A unidade de contagem é o chamado distinto. Retirar `VIVOS`. Reutilizar o predicado na carga dos followups para os marcadores e fotografias das abas, sem consulta por cartão ou mensagem. A projeção conta a seleção de chamados e os demais leitores consomem seus resultados. `app/chamados/services/pergunta_no_app.py:146-150`, `app/chamados/services/fio.py:588-594`, `app/api/views.py:1009-1010,1120-1122`

Na gaveta, a seção marcada vem primeiro, inclusive para chamados da lista corrente. O histórico recebe o complemento da lista e os chamados correntes com notas DP/RH legadas. Excluir os destacados do histórico antes de aplicar datas e limite de 50. Reutilizar `url_detalhe_chamado` e `next_para`. `app/chamados/views_arquivar.py:209-222`, `app/templates/chamados/partials/_meus_arquivados.html:29-30`, `app/chamados/utils.py:4-7`

Nos dois kernels, passar a quantidade verdadeira ao `painel` do app 35. Nas chaves de apresentação legadas, entregar zero e somente o badge de perguntas quando existir. A PWA e o painel do colaborador leem a quantidade verdadeira da projeção. `app/api/views.py:325-329,370-385`, `app/api/views_core.py:309-313,354-367`, `app/core/views.py:253-255`, `app/colaboradores/views.py:1169-1170`

## 4. PEDIDO INTEGRAL DO CONSTRUTOR

PAPEL: construir

OBRA: CHAMADOS-NAO-LIDO-FORA-DA-TELA, correção do passo 3 na volta 2 de 2, seguida do passo 4 de 4.

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

**APETITE**

| Parte | Produção, linhas que entram | Testes, linhas que entram | [nao verificado]
|---|---:|---:|
| A — confirmação após renderização | 45 | 100 |
| B — seleção, gaveta e número | 200 | 350 |

Tetos propostos por inspeção. Cabimento efetivo [nao verificado]. Registrar também as linhas retiradas, conforme a forma de entrega de x_4. Teto da obra continua sendo duas voltas. `app/docs/CORTES.md:2279-2281`, `CLAUDE.md:231-233`

CASO-DE-ORIGEM: chamado comum antigo do grupo de 173 da sonda fornecida, com nova mensagem humana após o pouso → aparece marcado em Arquivados mesmo fora da busca por datas, número 1, abre a conversa, número 0; ID do chamado e quantidade efetiva de mensagens humanas em produção [nao verificado]. `app/docs/CORTES.md:2279`, `app/chamados/services/janela_colab.py:49-53`

**ARQUIVOS**

A — produção

- `app/api/views.py`
- `app/chamados/views.py`

A — testes [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py`

B — produção

- `app/chamados/services/pergunta_no_app.py`
- `app/chamados/services/fio.py`
- `app/chamados/views.py`
- `app/chamados/views_arquivar.py`
- `app/api/views.py`
- `app/api/views_core.py`
- `app/api/painel_do_app.py`
- `app/core/views.py`
- `app/templates/chamados/partials/_meus_arquivados.html`
- `app/templates/chamados/partials/_card_atendimento.html`
- `app/templates/core/dashboard_colaborador_v2.html`

B — testes e respectivos instrumentos de mutação existentes [nao verificado]

- `app/chamados/tests/test_chamado_interno_fatia2.py`
- `app/chamados/tests/test_c3_meus_arquivados.py`
- `app/chamados/tests/test_meu_atendimento_caracterizacao.py`
- `app/chamados/tests/test_e3_app_orm.py`
- `app/core/tests/test_dashboard_badge.py`
- `app/core/tests/test_tela_do_colab_navegador_chromium.py`
- `app/api/tests/test_painel_do_app.py`
- `app/colaboradores/tests/test_ui_painel_mostra_o_app.py`
- `app/colaboradores/tests/test_ui_painel_mostra_o_app_orm.py`
- `app/colaboradores/tests/ui_painel_fontes.py`
- `app/core/tests/test_tripwire_contagem_de_pendencia.py`

Conjunto proposto pelos sítios citados abaixo. Necessidade de alteração adicional [nao verificado].

leitores:

- Universo autorizado do titular e janela corrente. `app/chamados/services/janela_colab.py:30-76`
- Projeção do app e prioridade das perguntas. `app/chamados/services/pergunta_no_app.py:131-162`
- API nativa, fotografia e resposta. `app/api/views.py:1009-1010,1117-1184`
- Os dois `/api/me/` e o painel do app 35. `app/api/views.py:325-385`, `app/api/views_core.py:309-367`, `app/api/painel_do_app.py:41-50`
- PWA e painel do colaborador. `app/core/views.py:253-274`, `app/templates/core/dashboard_colaborador_v2.html:74-83`, `app/colaboradores/views.py:1169-1170`
- Gaveta, detalhes, abas, cartões e confirmação web. `app/chamados/views_arquivar.py:209-222`, `app/chamados/views.py:248-253,695-742,1242-1268`, `app/templates/chamados/meu_atendimento.html:156-191`

escritores:

- Escritor único de `lido_colaborador_em`, com atualização restrita a campo nulo. `app/chamados/services/nota.py:132-139`
- GET nativo, unitária, lote e detalhes chamam esse escritor. `app/api/views.py:1182`, `app/chamados/views.py:250-252,1255-1268`
- A autoria humana ou automática já nasce explicitamente na porta de mensagens. `app/chamados/services/nota.py:75-101`, `app/chamados/models.py:1897-1903`

decisoes:

- A1. Transferir o carimbo do GET para depois da renderização bem-sucedida. Preservar IDs da fotografia, autoria DP/RH e universo autorizado. `app/api/views.py:1117-1131,1178-1184`
- A2. Construir previamente o JSON unitário. Garantir atomicidade entre atualização e JSON de confirmação do lote, preservando `n` real e idempotência. `app/chamados/views.py:1242-1268`
- A3. Reutilizar detalhes local e GLPI, que já renderizam antes de chamar o confirmador. A gaveta entrega links. `app/chamados/views.py:248-306,583-586`, `app/chamados/views_arquivar.py:219-222`
- B1. Centralizar a seleção de mensagens humanas pós-pouso ainda não lidas na autoridade existente. Contar chamados distintos do universo A1, incluindo encerrados, antigos e arquivados. `app/chamados/services/pergunta_no_app.py:146-150`
- B2. Alimentar as abas e marcadores com a mesma seleção, aproveitando a pré-carga dos followups. Mensagens automáticas e legadas continuam disponíveis na conversa. `app/chamados/services/fio.py:588-594`, `app/chamados/views.py:695-742`, `app/templates/chamados/partials/_card_atendimento.html:53-66`
- B3. Separar na gaveta todos os marcados, sem recorte temporal ou limite. Histórico com datas, limite de 50 e chamados correntes que tenham notas legadas, sem duplicação da seção superior. `app/chamados/views_arquivar.py:209-222`
- B4. Reutilizar destino local/GLPI e origem de retorno já corrigidos. `app/chamados/utils.py:4-7`, `app/templates/chamados/partials/_meus_arquivados.html:29-30`
- B5. No GET nativo, preservar `novo` e `nao_lidos` da fotografia humana entregue. Carimbar somente IDs efetivamente serializados, inclusive as notas DP/RH de consulta entregues. Acrescentar `chamados_nao_lidos` após a escrita, garantindo rollback caso a montagem final falhe. `app/api/views.py:1117-1184`
- B6. Entregar o número real ao ícone Chamados do Android 35 e da PWA. `app/api/painel_do_app.py:49-50`, `app/core/views.py:253-274`, `app/templates/core/dashboard_colaborador_v2.html:82`
- B7. Suprimir a quantidade de mensagens nas chaves legadas dos dois kernels, mantendo a prioridade de perguntas. A projeção comum conserva a conta verdadeira para o painel do colaborador. `app/api/views.py:325-329,370-385`, `app/api/views_core.py:309-313,354-367`, `app/chamados/services/pergunta_no_app.py:151-162`

**RED — parte A**

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| A-R1. GET com M1, falha em `JSONRenderer.render` | M1 continua nula | Mover o escritor para antes da renderização. `app/api/views.py:1178-1184` |
| A-R2. GET bem-sucedido, chegada de M2 após a fotografia, repetição | Uma chamada ao escritor na primeira resposta; M1 lida, M2 nula; carimbo anterior preservado | Retirar o filtro pelos IDs ou escrever novamente sobre carimbo não nulo. `app/api/views.py:1182-1183`, `app/chamados/services/nota.py:138-139` |
| A-R3. Unitária, falha de construção do JSON | M1 nula | Construir JSON depois da atualização sem rollback. `app/chamados/views.py:1255-1257` |
| A-R4. Lote, falha de construção do JSON; lote seguinte válido e repetido | Falha mantém nulos; lote válido retorna `n=1`; repetição retorna `n=0` | Retirar a transação que protege a atualização. `app/chamados/views.py:1266-1268` |

**RED — parte B**

| RED pela porta real | Esperado pela regra | Defeito a plantar |
|---|---|---|
| B-R1. Duas mensagens humanas no mesmo chamado, mais um encerrado, um antigo e um arquivado, controles automático, legado, lido, interno e alheio | Número **4**. Avisos conserva sua conta própria | Contar mensagens, restaurar `VIVOS`, retirar guarda do titular ou aceitar autoria legada/automática. `app/chamados/services/pergunta_no_app.py:146-162` |
| B-R2. Gaveta com marcado antigo, marcado corrente e 51 históricos recentes; busca exclui as datas dos marcados | Ambos marcados acima da busca, histórico limitado a 50, sem duplicação | Aplicar datas, limite ou complemento da lista aos marcados. `app/chamados/views_arquivar.py:209-222` |
| B-R3. Gaveta → detalhe local e GLPI, inclusive encerrado e colisão PK/ticket → PWA e `/api/me/` | Dois chamados marcados, número 2 → 1 → 0; detalhe 200 e conteúdo correto | Reintroduzir link local para ticket ou impedir leitura do encerrado. `app/chamados/views.py:257-306,583-586`, `app/chamados/utils.py:4-7` |
| B-R4. GET entrega M1; M2 chega após a fotografia; outro chamado antigo ficou fora | Cartão entrega `novo=True`, `nao_lidos=1`; número geral posterior=2, M1 lida e M2/antigo nulos | Contar antes do carimbo, carimbar chamado inteiro ou atualizar somente `.data`. `app/api/views.py:1117-1184` |
| B-R5. Falha na renderização final, depois da leitura dentro da transação | M1 nula após a falha | Retirar a proteção transacional da atualização e renderização final. `app/api/views.py:1178-1184` |
| B-R6. Abas com chamado que recebe segunda mensagem humana após primeira leitura, além de nota automática e legada | Nova mensagem volta a marcar; notas automática e legada somam zero | Restaurar `chamLidos`, usar predicado antigo ou marcar antes da confirmação | `app/chamados/views.py:695-742`, `app/templates/chamados/partials/_card_atendimento.html:53-66`, `app/templates/chamados/meu_atendimento.html:170-191` |
| B-R7. Dois kernels, PWA e painel do colaborador, com duas conversas não lidas e três perguntas | Chamados=2 no `painel` do 35 e PWA; Avisos=3; legado `chamados_nao_lidos=0`, badge de perguntas=3; painel do colaborador mantém prioridade=3 | Usar badge de perguntas como quantidade de Chamados, manter zero no 35 ou devolver mensagens nas chaves legadas. `app/api/painel_do_app.py:49-50`, `app/chamados/services/pergunta_no_app.py:151-162`, `app/core/views.py:253-255` |
| B-R8. Legado sem perguntas; uma conversa humana e histórico de autoria indeterminada | Chaves antigas com zero e `None`; número verdadeiro=1 na projeção, PWA e painel 35; legado consultável | Promover histórico a humano ou suprimir a conta canônica inteira. `app/chamados/models.py:1897-1903`, `app/api/views.py:370-385`, `app/api/views_core.py:354-367` |

Controles obrigatórios nos REDs pertinentes: seis módulos internos, outro titular, titular gestor, consulta administrativa, pergunta de Avisos vinculada a interno, repetição da leitura e preservação de carimbos antigos. `app/chamados/services/janela_colab.py:30-53`, `app/chamados/views.py:248-260`, `app/docs/CORTES.md:2275-2276`

perguntas de lei: 0

**PROIBIDO:** segundo escritor, segundo juiz, segunda lista de internos, reescrita histórica, mudança da janela corrente, redução de cobertura dos testes, mudança de poderes administrativos, motor, `ponto/`, `folha/`, migration adicional, arquivos fora de ARQUIVOS, rodar suíte ou navegador pelo construtor, criar `__pycache__`, commit ou tocar produção. `app/docs/CORTES.md:2276,2280`, `CLAUDE.md:193-196`, `app/docs/LEIS.md:59-65`

**ENTREGA:** `r.md` com RESUMO na primeira linha, A e B em ordem, decisões e REDs com arquivo:l

[truncado em 20000 de 28317 caracteres]

## 27/12 22:01 · sessao f37fb1e427c1 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs, mutantes e suíte | onde: app/chamados/services/lista_resolver_lavrada.py:90

Construção concluída sobre a BASE `4426388bf9ba493d0d44f7a168b5d585d8c47449`, dentro dos dois tetos. O verde refere-se à conferência estática.

## Decisões

- **D1.** Segunda pergunta criada para `self.bia`, preservando as asserções. `app/chamados/tests/test_resolver_decide.py:298`
- **D2.** Releitura da pergunta antes do hash. `app/chamados/tests/test_avisos_resolver.py:114`
- **D3.** Motivo próprio e ativo por cenário da matriz. `app/chamados/tests/test_avisos_resolver.py:224`
- **D4.** FK sintética corrigida, delta exato exigido e prova de rollback preservada. `app/chamados/tests/test_e4b_c4v7_memoria.py:465,510,513`
- **D5.** Duas dependências acrescentadas ao carregador compartilhado. `app/ponto/tests/test_resolver_passa_na_frente.py:174–178`
- **D6.** As três consultas de vínculos operam sobre a união dos alcances a cada rodada. `app/chamados/services/lista_resolver_lavrada.py:90–132`
- **D7.** Cada pessoa conserva seu alcance, incluindo os chamados citados nos próprios avisos. `app/chamados/services/resolver_lavrado.py:45–54`
- **D8.** A regravação individual usa a mesma função de alcance. `app/chamados/services/lista_resolver_lavrada.py:424`

## REDs e mutantes a plantar

Execução experimental de todos os REDs e mutantes abaixo **[nao verificado]**.

| RED | Queda esperada sobre a BASE | Trecho vigente → mutante |
|---|---|---|
| 68 | `self.assertEqual(custos, [custos[0]] * 3)` | `alcances = lavra._alcances(referencias)` → `alcances = {pk: lavra._alcances({pk: ids})[pk] for pk, ids in referencias.items()}`. `app/chamados/services/resolver_lavrado.py:49`, `app/chamados/tests/test_resolver_lavrado.py:612` |
| 69 | `buscar.assert_called_once()` | Substituir ambos os `alcances[int(pk)]` por `alcance` na comparação de `restantes`. A igualdade do marcador da sessão deve cair. `app/chamados/services/resolver_lavrado.py:54`, `app/chamados/tests/test_resolver_lavrado.py:627–628` |
| 70 | `buscar.assert_called_once()` | `if aviso.chamado_id:` → `if False:`. A igualdade do alcance contendo as três pessoas deve cair. `app/chamados/services/resolver_lavrado.py:47`, `app/chamados/tests/test_resolver_lavrado.py:641–644` |
| 19 | Colisão da identidade da pergunta antes da asserção | `caso = self.chamado(self.bia, 'turno_aberto', DIA, contexto={` → `caso = self.chamado(self.ana, 'turno_aberto', DIA, contexto={`. `app/chamados/tests/test_resolver_decide.py:298` |
| 17 | Asserção de retorno `'sucesso'` | Remover `p.refresh_from_db()`. `app/chamados/tests/test_avisos_resolver.py:114,124–126` |
| 31 | Consulta do motivo antes do POST | `motivo = MotivoRetratacao.objects.create(nome=f'Motivo do teste {minuto}', ativo=True)` → `motivo = MotivoRetratacao.objects.get(nome='Espuria / engano')`. `app/chamados/tests/test_avisos_resolver.py:224` |
| 36 | Igualdade do conjunto do delta | `chamado_destino_id=12)` seguido de `p.disputa = d` → `chamado_destino_id=12, disputa=d)`. `app/chamados/tests/test_e4b_c4v7_memoria.py:465–466,510` |
| 55 quedas | Importação de `validacao.py`, antes das asserções de negócio | Retirar `AvisoResolver=NS(TipoAto=NS(DECIDIR_PERGUNTA=12)),` e, independentemente, retirar o módulo sintético `chamados.services.lista_resolver_lavrada`. `app/ponto/tests/test_resolver_passa_na_frente.py:174–178` |

Os REDs 69 e 70 também verificam a chamada única ao resolvedor de alcances. Suas asserções semânticas protegem o comportamento existente contra os mutantes de D7. `app/chamados/tests/test_resolver_lavrado.py:627–644`

### Mutantes adicionais do bloco 2

| RED | Trecho vigente → mutante | Prova que deve cair |
|---|---|---|
| 19 | `avisar_ato_resolver(request, ato, instance.colaborador_id, pergunta_id=instance.pk)` → `return`. `app/chamados/signals.py:438` | Existência do aviso 12. `app/chamados/tests/test_resolver_decide.py:306` |
| 17 | `if campos & {'validada_em', 'data_conferida_em'}:` → `if campos & {'data_conferida_em'}:`. `app/chamados/signals.py:434` | Existência do aviso dentro do atomic. `app/chamados/tests/test_avisos_resolver.py:120–121` |
| 31 | `agora=agora, **referencias):` → `agora=agora, chave_evento=UUID(int=colaborador_id), **referencias):`. `app/chamados/services/lista_resolver_lavrada.py:324` | Identidades distintas dos atos. `app/chamados/tests/test_avisos_resolver.py:235–236` |
| 36 | `if not linha['aviso_do_colaborador']:` → `if False:`. `app/chamados/services/foto_e4b.py:158` | Recusa do aviso de terceiro e rollback. `app/chamados/tests/test_e4b_c4v7_memoria.py:511,526` |
| 36 | `if not alcances:` → `if not alcances and not chave.startswith('avisos_resolver:'):`. `app/chamados/services/foto_e4b.py:189` | Recusa do aviso sem fato. `app/chamados/tests/test_e4b_c4v7_memoria.py:511` |

## Apetite

Contagem pelo `git diff --numstat`.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 37 | 40 |
| Testes | 41 | 45 | [nao verificado]

AST dos sete arquivos alterados e `git diff --check` passaram.

**Pendências:** suíte, motivo experimental dos REDs, mordida dos mutantes, igualdade efetiva das consultas em 1, 5 e 20 pessoas, custo da regravação individual e desempenho em produção **[nao verificado]**. A certificação cabe ao Code e ao opus verificador, conforme `.claude/skills/codex-e-agentes/SKILL.md:22–23`.

**LEI-AKITA:** origem=app/chamados/services/lista_resolver_lavrada.py:90, testemunha=app/chamados/services/resolver_lavrado.py:49, RED=17,19,31,36,55 quedas,68,69,70, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:424, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:56 · sessao a948a5bcedc6 · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: vermelho | produto 62 de 62 | teste 108 | proximo: sessao resolver pendencias e medir na pista | onde: app/core/tests/test_contract_direcao_a16.py:123

Código guardado na cópia. O limite de produto foi atingido.

## Construção

| Decisão | Alteração |
|---|---|
| D1 | Emissores transferidos para `app/chamados/services/avisos_resolver.py:7`. Receptor síncrono em `app/chamados/signals.py:19`. |
| D2 | Relógio próprio da emissão e conservação do carimbo disponível. `app/ponto/portas/celula.py:406,1725,1807`. |
| D3 | Três travas anteriores aos saves. `app/chamados/models.py:2448,2619,2639`. |
| D4 | Duas consultas eliminadas por vivo. `app/chamados/services/feriado_reavaliar.py:21`, `app/chamados/signals.py:208`. |
| D5 | Reuso das autoridades de vigência, incluindo vínculo desativado sem fim. `app/chamados/services/lista_resolver_lavrada.py:433`. |
| D6 | Captura anterior em memória e consulta preservada nos demais chamadores. `app/chamados/models.py:3637,3681`, `app/chamados/services/fio.py:1257`. |
| D7–D9 | Dublês, cobranças SQL e selos ajustados. Aprovação [nao verificado]. |

## SQL

Cada aviso tem uma tripla de SAVEPOINT, INSERT e RELEASE. O selo confere também a identidade do savepoint. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`.

| Cenário | Teto original | Avisos previstos | Teto mais avisos |
|---|---:|---:|---:|
| Um furo fecha | 254 | 6 | 272 |
| Três furos fecham | 318 | 8 | 342 |
| Um furo fica | 148 | 5 | 163 |
| Três furos ficam | 225 | 10 | 255 |
| Estado sem pergunta | 30 | 1 | 33 |
| Gate fecha | 62 | 1 | 65 |
| Fronteira | 10 | 1 | 13 |

Referências `app/ponto/tests/test_selo_chokepoint_escrita.py:454,487,522,557,609`. Os quatro números de batida são estimativas estáticas cuja decomposição integral permanece [nao verificado].

- **E2:** 340 − (20 × 2) = 300 consultas adicionais previstas. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. [nao verificado]
- **Vinculação:** 9 − 1 = 8 consultas, com delta diferido de 2. `app/chamados/tests/test_porta_vinculos.py:81,381`. [nao verificado]
- **C20:** 2 SQL originais + 3 do aviso = delta 5 quando fecha. `app/chamados/tests/test_c20_juiz3_outbox.py:194`. [nao verificado]

## REDs e mutantes

| Prova | Mutante a plantar |
|---|---|
| Transporte síncrono | Desligar receptor, duplicar receptor ou emitir em `on_commit`. `app/chamados/tests/test_avisos_resolver_chamados.py:402`. |
| Falha da emissão | Falhar INSERT inicial e depois ambos os INSERTs. `app/chamados/tests/test_avisos_resolver.py:78,86`. |
| Vigência | Remover o ramo sem vigência declarada ou restaurar o predicado duplicado. `app/chamados/tests/test_avisos_resolver.py:381`. |
| Status obsoleto | Retirar a guarda ou permitir que ela alcance save de status. `app/chamados/tests/test_porta_vinculos.py:381`. |
| E2 | Restaurar isoladamente cada SELECT eliminado. `app/chamados/tests/test_e2_celula_regenerada_reavalia.py:257`. |
| Reuso | Consultar novamente o alcance anterior, perder o destino anterior ou antecipar o evento. `app/chamados/tests/test_e4_expand.py:391`. |
| Reversão | Retirar o evento, antecipá-lo ao UPDATE ou deslocá-lo para fora do atomic. `app/chamados/tests/test_e4_expand.py:335`. |
| SQL | Duplicar aviso, trocar identificador do RELEASE ou acrescentar SELECT. `app/ponto/tests/test_selo_chokepoint_escrita.py:322`. |
| P3 e P4 | Retirar separadamente o atomic exterior. `app/chamados/tests/test_e1_v15g_portas.py:123,200`. |
| Disputa | Retirar separadamente cada uma das três travas. `app/chamados/models.py:2448,2619,2639`. |
| Catraca do relógio | Restaurar separadamente cada leitura interior. `app/ponto/tests/test_cadastro_futuro_c5e.py:373`. |

Execução dos REDs, mutantes e vizinhos [nao verificado].

## Import tardio e carga

A inspeção AST dos 37 arquivos alterados encontrou zero imports tardios dos emissores. O transporte depende somente de `Signal`, UUID e relógio durante a carga dos modelos. O escritor é conectado no `ready` existente, após essa carga. `app/chamados/services/avisos_resolver.py:1-5`, `app/chamados/apps.py:8-10`, `app/chamados/signals.py:18-19`.

## pendencias:

1. **Bloqueio A16.** O novo serviço inerte precisa entrar na lista reconhecida pela catraca. O arquivo está fora do escopo autorizado. `app/core/tests/test_contract_direcao_a16.py:39-44,123-137`.
2. Confirmar na pista as quantidades individuais de avisos nos quatro cenários de batida e a mordida do SELECT excedente. `app/ponto/tests/test_selo_chokepoint_escrita.py:522,557`. [nao verificado]
3. Certificar REDs, mutantes, vizinhos e abrir leitura do verificador conforme o rito. [nao verificado]

**RELATO:** excedente de nove inclusões de teste sobre as 99 previstas. Produto no limite de 62 linhas. [nao verificado na pista] [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:1887 (BASE), testemunha=app/chamados/services/lista_resolver_lavrada.py:371, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:53 · sessao 4e85cb5386de · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | contas julgadas supervisor de posto: 0 | proximo: parada ao Ronald | onde: app/colaboradores/mixins.py:192

```text
CONTAS ATIVAS 745 DA EQUIPE 27
JULGADAS SUPERVISOR DE POSTO 0 DA EQUIPE 0
SUPERVISOR COM editar_escalas 0 COM ver_escalas 0
SUPERVISOR QUE AGE NO DEPARTAMENTO DO CHAMADO 0
SUPERVISOR COM add/change_tipoescala NO ADMIN 0
EQUIPE SEM SUPERUSER COM add/change_tipoescala 0
CADASTRO COM PERFIL supervisor_posto 0
VINCULOS POSTO-SUPERVISOR 37
EXISTE rbac_ver_escala False
PROVA DO FILTRO: perfis das contas da equipe ['admin_ti', 'dp', 'dp_rh', 'supervisao']
```

- **Quem pode atribuir:** superusuário ativo ou conta com `rbac_gerir_usuarios`, concedida por padrão aos setores DP e TI. `app/colaboradores/mixins.py:315–325,357–367`
- **Tela:** Gestão de Usuários, em `/colaboradores/usuarios/`. `app/colaboradores/urls.py:56–57`, `app/templates/colaboradores/gestao_usuarios.html:33–38`
- **Efeito:** grava `supervisor_posto` e concede `is_staff`, sem conceder permissões de escala. `app/core/credenciais.py:126–147`
- Setores administrativos têm precedência sobre o perfil pessoal. `app/colaboradores/mixins.py:159–168`

Quantidade de contas autorizadas a atribuir o perfil e execução independente da sonda [nao verificado]. Utilizada a saída raspada fornecida.

## 27/12 21:52 · sessao 89e1f792eb1a · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: vermelho | saída da sonda sem contagem [nao verificado] | proximo: obter saída completa da sonda | onde: bin/sonda_leitura.sh:221–240

```text
sonda_leitura: sonda.py [92e7f7338c44e5e6] no cpuset 4-7, lendo saas_hasner como leitor (LEITURA)
```

- **Quem pode atribuir:** superusuários e contas ativas com `rbac_gerir_usuarios`, semeada por padrão nos setores DP e TI. `app/colaboradores/mixins.py:320–325,357–367`
- **Tela:** Gestão de Usuários, `/colaboradores/usuarios/`, seletor Perfil → Supervisor de Posto → OK. `app/colaboradores/urls.py:56–57`, `app/templates/colaboradores/gestao_usuarios.html:33–41`
- **Permissões de escala:** nenhuma concedida automaticamente. A alteração grava o perfil e ativa `is_staff`. `app/core/credenciais.py:126–147`
- **Perfil efetivo:** superusuário e competência de setor ativo têm precedência sobre o perfil pessoal. `app/colaboradores/mixins.py:145–172`
- **Quantidade atual em produção e eventual erro da sonda:** [nao verificado].

## 27/12 21:51 · sessao 35727d981192 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda | onde: app/chamados/views_cobrar.py:421-424

```python
def main():
    import logging
    import signal
    from collections import defaultdict
    from datetime import date, timedelta
    from unittest.mock import patch

    from django.db import connection, transaction
    from django.db.models import Q
    from django.utils import timezone

    agora = timezone.now()
    hoje = timezone.localdate(agora)
    janelas = {60: agora - timedelta(days=60),
               90: agora - timedelta(days=90)}

    from colaboradores.models import Empresa
    from colaboradores.services.desligamento import esta_desligado
    from core.models import LogAuditoria
    from chamados.models import (
        ChamadoColaborador, DecisaoPergunta, DisputaSupervisao,
        FollowupChamado, PerguntaDisputa, RegularizacaoExterna,
    )
    from chamados.catalogo.motor import VIVOS
    from chamados.catalogo.modulos import (
        MOTIVOS, MOTIVOS_APOSENTADOS, CALADOS_POR_ISENCAO,
    )
    from chamados.juizes import (
        dias_do_fato, _dia_de_turno_da_pergunta,
        perguntas_vivas_em_lote, perguntas_corrigiveis,
        pergunta_respondida, q_respondida_com_texto,
        q_nao_respondida, tranca_da_consulta,
        motivo_implausivel_validacao,
    )
    from chamados.services.validacao import (
        fila_validar_classificada, LOTE_A,
    )
    from chamados.services.fio import (
        disputas_do_chamado_em_lote,
        disputa_fechada_da_reabertura_admin,
        data_do_fato_de,
    )
    from chamados.services.disputa_emissao import motivo_fora_da_fabrica
    from chamados.services.materializacao import perguntas_prontas_da_disputa
    from chamados.services.declaracao_texto import propostas_do_chamado
    from chamados.services.verbos import particionar_verbos
    from chamados.services.cobranca_folha import (
        dia_do_chamado, muda_a_folha,
    )
    from folha.services.competencia_paga import competencias_ja_pagas
    from ponto.janelas import janela_atual

    motivos = set(dict(DisputaSupervisao.MOTIVOS_CHOICES))
    modulos = set(MOTIVOS) | set(MOTIVOS_APOSENTADOS)
    causas_externas = set(dict(RegularizacaoExterna.MOTIVO_CATEGORIA_CHOICES))
    empresas = {}
    secao = 'INICIO'

    def causa_pergunta(p):
        return p.motivo if p.motivo in motivos else 'outro_motivo'

    def causa_chamado(m):
        return m if m in modulos else 'outro_modulo'

    def competencia(emp, dia):
        if emp not in empresas or dia is None:
            return 'indeterminada'
        fim = janela_atual(dia, empresas[emp])[1]
        return '%04d-%02d' % (fim.year, fim.month)

    def acumulador():
        return defaultdict(lambda: [set() for _ in range(8)])

    def contar(t, periodo, ato, causa, ref, pessoa=None, dia=None,
               emp=None, incompleta=False, excluida=False,
               autor=None, materializada=False):
        comp = competencia(emp, dia)
        incompleta = incompleta or pessoa is None or comp == 'indeterminada'

        for chave in (
            (periodo, ato, causa, comp),
            (periodo, ato, 'TOTAL', 'TOTAL'),
        ):
            atos, pessoas, dias, pares, faltas, exclusoes, autores, mats = t[chave]
            atos.add(ref)
            if pessoa is not None:
                pessoas.add(pessoa)
            if dia is not None:
                dias.add(dia)
                if pessoa is not None:
                    pares.add((pessoa, dia))
            if incompleta:
                faltas.add(ref)
            if excluida:
                exclusoes.add(ref)
            if autor is not None:
                autores.add(autor)
            if materializada:
                mats.add(ref)

    def contar_pergunta(t, ato, ref, p, causa=None, excluida=False):
        contar(
            t, 'atual', ato, causa or causa_pergunta(p), ref,
            p.disputa.colaborador_id, _dia_de_turno_da_pergunta(p),
            p.disputa.colaborador.empresa_id, excluida=excluida,
        )

    def imprimir(t):
        linhas = [
            '== ' + secao,
            'periodo|ato|causa|competencia|atos|pessoas|dias|pares|'
            'refs_incompletas|exclusoes|autores|materializacoes',
        ]
        for chave, grupos in sorted(t.items()):
            linhas.append('|'.join(
                list(chave) + [str(len(grupo)) for grupo in grupos]
            ))
        if not t:
            linhas.append('TOTAL|0|0|0|0|0|0|0|0')
        print('\n'.join(linhas), flush=True)

    def periodos(instante):
        return [str(n) + 'd' for n, inicio in janelas.items()
                if inicio <= instante <= agora]

    def data_iso(valor):
        try:
            return date.fromisoformat(valor) if isinstance(valor, str) else None
        except ValueError:
            return None

    def perguntas_com_relacoes(qs):
        return qs.select_related(
            'disputa__colaborador__empresa',
            'disputa__chamado__celula',
            'chamado_destino__celula',
            'celula',
        ).prefetch_related('decisoes')

    class LimiteDaSonda(BaseException):
        pass

    def limite(signum, frame):
        raise LimiteDaSonda()

    # Limite de tempo e supressao de avisos com identificadores.
    # Apenas configuracao em memoria deste processo.
    log_anterior = logging.root.manager.disable
    sinal_anterior = signal.signal(signal.SIGALRM, limite)
    logging.disable(logging.CRITICAL)
    signal.setitimer(signal.ITIMER_REAL, 58)

    try:
        with patch.object(timezone, 'now', return_value=agora):
            with transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute(
                        'SET TRANSACTION ISOLATION LEVEL '
                        'REPEATABLE READ, READ ONLY'
                    )
                    cursor.execute("SET LOCAL statement_timeout = '55s'")

                empresas = Empresa.objects.in_bulk()

                # 1. Notas de cobranca. Dia do envio.
                # views_cobrar.py:63,137-155
                secao = 'COBRANCA HISTORICA'
                t = acumulador()

                prefixes = {
                    'cobrar_todos_notas':
                        '[COBRANCA] Push de cobranca (em massa) enviado por ', [nao verificado]
                    'cobrar_um_notas':
                        '[COBRANCA] Push de cobranca enviado por ', [nao verificado]
                }

                for ato, prefixo in prefixes.items():
                    notas = FollowupChamado.objects.filter(
                        criado_em__range=(janelas[90], agora),
                        autor_tipo='dp_rh',
                        conteudo__startswith=prefixo,
                    ).order_by().values_list(
                        'pk', 'chamado__colaborador_id',
                        'chamado__colaborador__empresa_id',
                        'chamado__modulo_origem',
                        'criado_em', 'autor_user_id',
                    )
                    for ref, pessoa, emp, modulo, quando, autor in notas:
                        for periodo in periodos(quando):
                            contar(
                                t, periodo, ato, causa_chamado(modulo),
                                ref, pessoa, timezone.localdate(quando), emp,
                                incompleta=autor is None, autor=autor,
                            )
                imprimir(t)

                # 2. Lotes externos criados nos periodos.
                # models.py:5472-5534
                secao = 'REGULARIZACAO EXTERNA HISTORICA'
                t = acumulador()

                linhas = RegularizacaoExterna.objects.filter(
                    criada_em__range=(janelas[90], agora),
                ).order_by().values_list(
                    'pk', 'colaborador_id', 'colaborador__empresa_id',
                    'criada_por_id', 'motivo_categoria', 'criada_em',
                    'materializada_em', 'itens__data',
                )

                for ref, pessoa, emp, autor, causa, quando, mat, dia in linhas:
                    causa = causa if causa in causas_externas else 'sem_causa_tipificada'
                    for periodo in periodos(quando):
                        contar(
                            t, periodo, 'regularizar_batidas', causa,
                            ref, pessoa, dia, emp,
                            incompleta=autor is None, autor=autor,
                            materializada=bool(mat and mat <= agora),
                        )
                imprimir(t)

                # 3. Auditoria humana.
                secao = 'ATOS HUMANOS HISTORICOS'
                t = acumulador()

                acoes = {
                    ('validou_lote_tela', 'PerguntaDisputa'):
                        'validar_lote_clique',
                    ('val_perg_disp', 'PerguntaDisputa'):
                        'validacao_individual_trilha',
                    ('recobrar_questionario', 'DisputaSupervisao'):
                        'reenviar_questionario',
                    ('reabrir_disputa', 'DisputaSupervisao'):
                        'reabrir_supervisao',
                    ('reabrir_disputa_admin', 'DisputaSupervisao'):
                        'reabrir_TI',
                    ('regularizar_disputa_granular', 'DisputaSupervisao'):
                        'regularizar_disputa',
                    ('iniciar_disputa_orfaos', 'DisputaSupervisao'):
                        'perguntar_orfaos',
                    ('pedir_conf_ancora', 'ChamadoColaborador'):
                        'perguntar_ancora',
                    ('conferir_data', 'PerguntaDisputa'):
                        'conferir_data',
                    ('encerrar_disputa_admin', 'DisputaSupervisao'):
                        'encerrar_disputa_TI',
                    ('pergunta_encerrada_pelo_admin', 'PerguntaDisputa'):
                        'encerramento_item_TI_trilha',
                }

                logs = list(LogAuditoria.objects.filter(
                    usuario__isnull=False,
                    criado_em__range=(janelas[90], agora),
                    acao__in={acao for acao, modelo in acoes},
                ).order_by().values_list(
                    'pk', 'acao', 'modelo', 'objeto_id',
                    'criado_em', 'usuario_id', 'valor_depois',
                ))

                logs = [l for l in logs if (l[1], l[2]) in acoes]

                ids_p = {l[3] for l in logs
                         if l[2] == 'PerguntaDisputa' and l[3]}
                ids_d = {l[3] for l in logs
                         if l[2] == 'DisputaSupervisao' and l[3]}
                ids_c = {l[3] for l in logs
                         if l[2] == 'ChamadoColaborador' and l[3]}

                pd_hist = {}
                por_disputa = defaultdict(list)

                for p in PerguntaDisputa.objects.filter(
                    Q(pk__in=ids_p) | Q(disputa_id__in=ids_d)
                ).select_related('disputa__colaborador'):
                    pd_hist[p.pk] = p
                    por_disputa[p.disputa_id].append(p)

                ds_hist = DisputaSupervisao.objects.select_related(
                    'colaborador'
                ).in_bulk(ids_d)

                ch_hist = ChamadoColaborador.objects.select_related(
                    'colaborador', 'celula'
                ).in_bulk(ids_c)

                dias_hist = dias_do_fato(ch_hist.values())

                for ref, acao, modelo, objeto, quando, autor, depois in logs:
                    ato = acoes[(acao, modelo)]
                    depois = depois if isinstance(depois, dict) else {}

                    for periodo in periodos(quando):
                        if acao == 'validou_lote_tela':
                            contar(
                                t, periodo, ato, 'lote_sem_refs_individuais',
                                ref, incompleta=True, autor=autor,
                            )
                            continue

                        if modelo == 'PerguntaDisputa':
                            p = pd_hist.get(objeto)
                            if p is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            dia = (
                                data_iso(depois.get('data_evento'))
                                if acao == 'conferir_data'
                                else _dia_de_turno_da_pergunta(p)
                            )
                            contar(
                                t, periodo, ato, causa_pergunta(p), ref,
                                p.disputa.colaborador_id, dia,
                                p.disputa.colaborador.empresa_id,
                                incompleta=acao != 'conferir_data',
                                autor=autor,
                            )

                        elif modelo == 'ChamadoColaborador':
                            ch = ch_hist.get(objeto)
                            if ch is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            contar(
                                t, periodo, ato, causa_chamado(ch.modulo_origem),
                                ref, ch.colaborador_id, dias_hist[ch.pk],
                                ch.colaborador.empresa_id,
                                incompleta=True, autor=autor,
                            )

                        else:
                            d = ds_hist.get(objeto)
                            if d is None:
                                contar(t, periodo, ato, 'referencia_ausente',
                                       ref, incompleta=True, autor=autor)
                                continue

                            ps = por_disputa[d.pk]
                            if acao == 'encerrar_disputa_admin':
                                ids = depois.get('perguntas_encerradas')
                                if isinstance(ids, list):
                                    ps = [p for p in ps if p.pk in ids]
                                else:
                                    ps = []

                            if not ps:
                                contar(
                                    t, periodo, ato, 'sem_perguntas_referidas',
                                    ref, d.colaborador_id,
                                    emp=d.colaborador.empresa_id,
                                    incompleta=True, autor=autor,
                                )

                            for p in ps:
                                contar(
                                    t, periodo, ato,
                                    'ref_atual/' + causa_pergunta(p), ref,
                                    d.colaborador_id,
                                    _dia_de_turno_da_pergunta(p),
                                    d.colaborador.empresa_id,
                                    incompleta=True, autor=autor,
                                )
                imprimir(t)

                # Universo atual: chamados vivos, sem filtro de operador.
                qs = ChamadoColaborador.objects.filter(status_local__in=VIVOS)
                chamados = list(qs.select_related(
                    'colaborador__empresa', 'celula',
                ).order_by('criado_em', 'pk'))
                ids_ch = {ch.pk for ch in chamados}

                # 4. Cobrar todos: universo global antes da guarda de area.
                # views_cobrar.py:69-131
                secao = 'COBRAR TODOS ATUAL'
                t = acumulador()

                mapa_verbos = particionar_verbos(qs, agora=agora)['mapa']
                cobrar = [ch for ch in chamados
                          if mapa_verbos.get(ch.pk) == 'cobrar']

                datas = {ch.pk: dia_do_chamado(ch) for ch in cobrar}
                triplas = set()
                for ch in cobrar:
                    dia = datas[ch.pk]
                    emp = ch.colaborador.empresa_id
                    if dia is not None:
                        fim = janela_atual(dia, empresas.get(emp))[1]
                        triplas.add((emp, fim.month, fim.year))

                pagamentos = competencias_ja_pagas(triplas, fontes=True)
                por_pessoa = {}

                for ch in cobrar:
                    dia = datas[ch.pk]
                    emp = ch.colaborador.empresa_id
                    recusas = {}

                    if not muda_a_folha(ch, contador=recusas, cache=pagamentos):
                        causa = next(
                            (c for c in ('exportada', 'paga_fora', 'sem_data')
                             if recusas.get(c)), 'recusa'
                        )
                        contar(
                            t, 'atual', 'cobrar_todos_exclusoes',
                            causa + '/' + causa_chamado(ch.modulo_origem),
                            ch.pk, ch.colaborador_id, dia, emp, excluida=True,
                        )
                        continue

                    por_pessoa.setdefault(ch.colaborador_id, ch)

                ja_cobrados = set(FollowupChamado.objects.filter(
                    chamado__colaborador_id__in=por_pessoa,
                    criado_em__date=hoje,
                    conteudo__startswith='[COBRANCA]',
                ).order_by().values_list('chamado__colaborador_id', flat=True))

                for pessoa, ch in por_pessoa.items():
                    causa = (
                        'ja_cobrado' if pessoa in ja_cobrados else
                        'sem_app' if not ch.colaborador.fcm_token else
                        'a_enviar'
                    )
                    contar(
                        t, 'atual', 'cobrar_todos_previa',
                        causa + '/' + causa_chamado(ch.modulo_origem),
                        pessoa, pessoa, datas[ch.pk],
                        ch.colaborador.empresa_id,
                        excluida=causa != 'a_enviar',
                    )
                imprimir(t)

                # 5. Divergencia efetiva de datas.
                secao = 'CONFERIR DATA ATUAL'
                t = acumulador()

                candidatas = perguntas_com_relacoes(
                    PerguntaDisputa.objects.filter(
                        Q(chamado_destino_id__in=ids_ch) |
                        Q(disputa__chamado_id__in=ids_ch),
                        data_conferida_em__isnull=True,
                    )
                )

                for p in candidatas:
                    if p.encerrada_no_desligamento():
                        continue
                    ev, diverge, turno = data_do_fato_de(p)
                    if diverge:
                        contar(
                            t, 'atual', 'conferir_data', causa_pergunta(p),
                            p.pk, p.disputa.colaborador_id, ev,
                            p.disputa.colaborador.empresa_id,
                        )
                imprimir(t)

                # 6. C6 em lote, reutilizado pelos atos subsequentes.
                secao = 'DISPUTAS ATUAIS'
                t = acumulador()

                eleicao = disputas_do_chamado_em_lote(ids_ch)
                eleitas = {
                    ch.pk: eleicao[ch.pk] for ch in chamados
                    if ch.pk in eleicao
                    and eleicao[ch.pk].colaborador_id == ch.colaborador_id
                }
                disputas = {d.pk: d for d in eleitas.values()}

                qs_vivas = PerguntaDisputa.objects.filter(
                    PerguntaDisputa.q_vivas()
                )
                vivas = perguntas

[truncado em 20000 de 33245 caracteres]

## 27/12 21:51 · sessao 0e1c8e57f332 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | commit 40f45fbd2cfdbd963d7042f8b29b159d863112cc | proximo: corrigir passo 3, volta 2 | onde: app/api/views.py:1182

**Bloqueio — B-R2**

O GET constrói `Response`, grava os carimbos e retorna para o DRF renderizar a resposta. Se essa renderização falhar, as mensagens estarão carimbadas sem entrega. O teste existente injeta falha somente no construtor de `Response`. A garantia de entrega obrigatória permanece incompleta. (app/api/views.py:1178-1184; app/chamados/tests/test_chamado_interno_fatia2.py:230-236; CLAUDE.md:167-171)

RED que falharia: pela mesma porta GET, provocar falha em `JSONRenderer.render` e conferir que M1 permanece com carimbo nulo. Execução e ocorrência em produção [nao verificado].

**Demais verificações**

1. **Dois bloqueios anteriores fechados na origem.** O titular gestor recebe e carimba suas mensagens nas duas rotas. A abertura escolhe o detalhe pelo ticket efetivamente vinculado, inclusive quando coincide com outro PK local. Ambas as gavetas usam essa escolha. (app/chamados/views.py:220,248-305,583-587; app/chamados/utils.py:4-7)

2. **Fotografia do GET.** A carga prévia dos followups delimita os IDs carimbados. Chegada concorrente posterior à carga e chamado ausente da janela permanecem não lidos. `novo` e `nao_lidos` conservam o estado anterior ao carimbo. (app/api/views.py:1009-1010,1117-1131,1182-1184)

3. **Portas unitária e lote.** Ambas exigem POST, restringem titularidade, IDs e autoria DP/RH. Internos ficam excluídos e carimbos antigos são preservados. A chave legada `ids` produz zero escritas, inclusive na coincidência de PKs. (app/chamados/views.py:1242-1268; app/chamados/services/janela_colab.py:49-53; app/chamados/services/nota.py:132-139)

4. **Compatibilidade.** A estrutura JSON nativa foi conservada. A página antiga perde temporariamente a confirmação pela chave legada até recarregar. Comportamento efetivo dos binários instalados [nao verificado]. (app/api/views.py:1125-1184; app/chamados/views.py:1242-1268)

5. **Tela.** Abre a aba antes de coletar seus IDs. As caixas ficam disponíveis para nova tentativa após falha HTTP, transporte, JSON ou recusa. Mensagens da aba fechada ficam fora do POST. Visualização física de cada mensagem [nao verificado]. (app/templates/chamados/meu_atendimento.html:156-191; app/templates/chamados/partials/_card_atendimento.html:61-66)

6. **Sigilo.** Lista, gaveta, GET nativo, contador e push continuam respeitando o universo autorizado. Poderes administrativos permanecem disponíveis. (app/chamados/services/janela_colab.py:49-76; app/chamados/views_arquivar.py:207; app/chamados/services/pergunta_no_app.py:146; app/chamados/services/acoes_chamado.py:362; app/chamados/views.py:260,399)

**REDs e escopo**

Por inspeção, as quedas na base correspondem aos defeitos pedidos: gestor, rota GLPI, carimbo global, GET unitário, chave legada e deduplicação por chamado. (app/chamados/tests/test_chamado_interno_colab.py:282,405,448; app/chamados/tests/test_abrir_chamado_caracterizacao.py:118; app/chamados/tests/test_chamado_interno_fatia2.py:162-250; app/core/tests/test_tela_do_colab_navegador_chromium.py:266)

A fila anterior da gaveta administrativa foi resolvida. A alteração em folha limita-se à fixture do serializador. (app/templates/chamados/partials/_busca_arquivados.html:42-44; app/folha/tests/test_os6_botao_do_dia_c6.py:313-326)

Execução independente dos 22 defeitos e identidade Git da cópia [nao verificado].

## 27/12 21:51 · sessao 7ea3726d7ff7 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: registrar o encerramento e conferir o quadro | onde: app/docs/BACKLOG.md:3029
ITENS: (1) verde | (2) verde | (3) verde | (4) verde — x_1_aval.txt:5-9 [nao verificado]

**DIVERGENCIA**
- Nenhuma regra viva contrariada pelos quatro itens.

**OBSERVACAO**
- Item (1): encerramento autorizado após o segundo bloqueio. Registrar como ENCERRADA SEM POUSO respeita o INSTRUMENTO-SO-COM-EFEITO-0312-1515. app/docs/CORTES.md:2253; .claude/skills/raias-e-pouso/SKILL.md:68-72.
- Item (2): permanecem os 7 dias, 20 voltas e a saída por reprovação. A semana perde expressamente o papel de portão do orquestrador. app/docs/CORTES.md:2252; x_1_aval.txt:6-9.
- Item (3): registro de desenho futuro autorizado, sem abertura de construtor. O contrato de instrumento será exigível se houver retomada. .claude/skills/fila-e-dossie/SKILL.md:36.
- Item (4): as seis etapas, a atualização pela sessão, as provas e a contagem pelo painel são compatíveis com o corte vigente. app/docs/CORTES.md:2915-2921.
- O1. **DIAL-CODEX-2-1812-1805** fica com condição pendurada: voltar a quatro vagas somente após o orquestrador no ar e novo corte Ronald. Permanecem duas vagas até nova decisão. app/docs/CORTES.md:957; bin/codex_vagas.conf:1.
- O2. **ESTOQUE-PARADO-1812-1700**, itens (1) e (3): ficam pendurados o destino dos saldos na etapa 3 e a condição temporal do cron. O novo aval determina a permanência do cron. app/docs/CORTES.md:954; x_1_aval.txt:11.
- O3. As demais referências estão absorvidas ou cumpridas: a medida do ESMERIL-REGISTRO-FECHA-2612-1500 item (8) foi guardada, e a precedência do Haiku era condicional à construção. app/docs/RELATO.md:24489; app/docs/CORTES.md:2319.
- O4. BACKLOG: somente ESMERIL-DA-FABRICA e ACORDA-FATIA2-0612 mencionam literalmente os portões pesquisados. Ambas estão contempladas pelo aval. Nenhuma outra obra fica presa por esses termos. app/docs/BACKLOG.md:2438,3029.
- O5. O item (3) tem 510 caracteres, excluída a numeração. Cabe inteiro na coluna **obra**, reservando a coluna **portao** para o estado de até 300 caracteres. app/docs/BACKLOG.md:1378; app/docs/LEIS.md:137; bin/backlog_estado.py:51-58.
- Estado sugerido: `SEMANA EM CURSO (7 dias/20 voltas); registro no ar em 35f123573; orquestrador encerrado sem pouso em 27/12, guardado em 6beac8929; desenho futuro registrado na coluna obra.` Assim se preserva a atividade da semana. bin/hook_stop_fila1.py:176-188.
- Publicação documental no próximo marco conforme L-106. app/docs/LEIS.md:134.

**NAO VERIFICADO**
- Parada efetivamente respondida, ausência de lançadores/jobs armados, existência efetiva da ref guardada e apresentação do quadro no painel. São conferências da sessão executora [nao verificado].

## 27/12 21:49 · sessao 5166721dab05 · CENTRAL-DE-ACAO-LISTA-F4 · leitura · origem=Code

RESUMO: achado | produto 0 | testes 59 | proximo: construir o conserto sobre o bloco 4 | onde: app/ponto/tests/test_resolver_passa_na_frente.py:173

São cinco causas para as 59 quedas informadas. A execução depois dos consertos permanece [nao verificado].

## 1. Os quatro vermelhos de x_1

**RED 19 — `test_corrigir_hora_avisa_a_pergunta_confirmada` — TESTE** [nao verificado]

- O `setUp` já cria uma pergunta para `self.ana`, DIA e motivo `saida_sem_entrada`. O teste cria outra com a mesma identidade. `app/chamados/tests/test_resolver_decide.py:261–265,297–301`
- O auxiliar sempre executa `objects.create`. O modelo deriva a identidade do colaborador e do marco. A restrição `pergunta_unica_por_marco` independe do chamado e da disputa. `app/chamados/tests/test_resolver.py:73–78`, `app/chamados/models.py:4351–4354,4385–4407,4443–4447`
- O menor conserto é trocar `self.ana` por `self.bia` na criação do segundo chamado. Conserva-se a correção real do horário e a verificação do aviso. `app/chamados/tests/test_resolver_decide.py:298–306`

**RED 17 — `test_validacao_avisa_na_transacao_real` — TESTE** [nao verificado]

- A fixture cria a pergunta com `respondida_em=hora(8)`, que possui fuso UTC−03. Calcula `resposta_vista` sobre essa mesma instância. `app/chamados/tests/test_resolver.py:30–31,76–78`, `app/chamados/tests/test_avisos_resolver.py:112–125`
- A leitura composta conserva o instante da projeção, e o hash inclui literalmente `str(tela.respondida_em)`. Assim, `08:00:00-03:00` e `11:00:00+00:00` representam o mesmo instante, mas produzem entradas diferentes para o hash. `app/chamados/models.py:4974–5002,5031–5064,5157–5171`, `app/chamados/services/acoes_chamado.py:40–44`, `app/config/settings/base.py:94–96`
- A Resolver chama o fio com `estado_primeiro=True`. Sob a trava, o fio relê a pergunta e compara o hash. A guarda de `fio.py:1009` devolve `erro`, com a mensagem **“A resposta mudou. Abra a gaveta de novo.”**, antes de chamar `acao_validar_pergunta`. `app/chamados/views_resolver.py:429–437`, `app/chamados/services/fio.py:1004–1011`
- A causa demonstrada pela leitura é a guarda da resposta vista. A mensagem efetivamente retornada naquela execução está [nao verificado].
- A validação de horário implausível admite confirmação acompanhada de motivo. Há um teste irmão com os mesmos horários, que exige sucesso, materialização e aviso após informar o motivo. `app/chamados/services/validacao.py:805–819`, `app/chamados/tests/test_resolver_decide.py:569–592`
- Conserto mínimo: `p.refresh_from_db()` antes de calcular `resposta_vista`, seguindo a releitura já praticada pelo auxiliar dos demais testes. `app/chamados/tests/test_avisos_resolver.py:112–125`, `app/chamados/tests/test_resolver_decide.py:44–48`

**RED 31 — `test_flip_retratar_e_desfazer_com_identidades_distintas` — TESTE** [nao verificado]

- O `TransactionTestCase` prepara sua cena a cada `setUp`, porém depende de um motivo cadastrado pela migration. A consulta `.get(nome='Espuria / engano')` cai antes do primeiro POST. `app/chamados/tests/test_avisos_resolver.py:30–43,204–220`, `app/ponto/migrations/0066_semente_motivos_retratacao.py:10–22`
- A porta exige um motivo existente e ativo. A causa temporal da ausência da semente está [nao verificado]. `app/ponto/services/retratar_humano.py:175–180`
- Conserto mínimo: criar um motivo próprio e ativo na fixture, substituindo o `.get()`. Preservar as verificações do fato e de todas as identidades distintas. `app/chamados/tests/test_avisos_resolver.py:208–220`

**RED 36 — `test_RED_aviso_precisa_de_fato_e_do_dono_na_foto` — TESTE** [nao verificado]

- O double coloca `disputa=d` entre os campos concretos da pergunta. Cada fotografia recria `d._meta`, incluindo novas funções lambda. Isso produz uma diferença artificial em `perguntas:30`, mesmo quando `evento=False`. `app/chamados/tests/test_e4b_c4v7_memoria.py:457–465`
- A fotografia real lê os `attname` dos campos concretos. Para essa FK, o campo é `disputa_id`. A comparação do delta usa os valores fotografados. `app/chamados/models.py:3022–3026`, `app/chamados/services/foto_e4b.py:126–132,283–288`
- O aviso sem referência específica procura fatos no delta. Encontra a pergunta artificialmente alterada, herda seu alcance e passa pela cerca. `app/chamados/services/foto_e4b.py:155–198,308–309`
- Portanto, essa queda não demonstra furo na cerca do produto. O próprio teste já registra o problema dos objetos nos campos do double. `app/chamados/tests/test_e4b_c4v7_memoria.py:546`
- Conserto mínimo: retirar `disputa=d` dos argumentos de `objeto(...)` e atribuir `p.disputa = d` depois. Exigir também o conjunto exato de chaves do delta: aviso e, somente quando solicitado, evento. `app/chamados/tests/test_e4b_c4v7_memoria.py:464–465,502–510`

## 2. Os 55 vermelhos de x_2

Os 43 testes de `ResolverHoraTest` e os 12 de `SaidaNoturnaC48Test` chegam à mesma carga integral de `validacao.py`. O primeiro import novo encontra um `chamados.models` sintético sem `AvisoResolver`. `app/ponto/tests/test_resolver_f1a.py:62–66,186`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:16–20`, `app/chamados/services/validacao.py:51`

Existe uma segunda dependência dessa carga. A linha seguinte importa o produtor de avisos, cujo módulo integral requer `connection` e `CasoResolverLavrado`, ausentes do ambiente sintético compartilhado. A queda nessa segunda dependência ainda está [nao verificado]. `app/chamados/services/validacao.py:52`, `app/chamados/services/lista_resolver_lavrada.py:16–23`, `app/ponto/tests/test_resolver_passa_na_frente.py:168–182`

### Inventário dos carregadores integrais

| Consumidor | Carregamento |
|---|---|
| `test_resolver_f1a.py` | `app/ponto/tests/test_resolver_f1a.py:63–66,186` |
| `test_saida_noturna_c48_sem_banco.py` | `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:17–20` |
| `test_resolver_f1a_grade.py` | `app/ponto/tests/test_resolver_f1a_grade.py:113–117` |
| `test_fio_k6_sem_banco.py` | `app/chamados/tests/test_fio_k6_sem_banco.py:14–20` |

Todos convergem para `_carregar` e o mapa de módulos sintéticos de `MatrizResolverTest`. O conserto compartilhado fica em **um único arquivo**. `app/ponto/tests/test_resolver_passa_na_frente.py:108–117,168–182,222`

### Outros módulos com os imports

- `app/chamados/services/resolver_he.py:12–15`
- `app/chamados/services/limbo_folgas.py:14–16`
- `app/chamados/signals.py:15–16,410`
- `app/chamados/views.py:22,29`

Na busca da cópia, somente a carga integral de `validacao.py` foi encontrada executando esses imports com `chamados.models` falso. A confirmação experimental da completude permanece [nao verificado].

### Extratores de declarações também examinados

Esses carregadores compilam funções selecionadas, dispensando os imports de topo. `app/chamados/tests/e4_apoio.py:8–19,52–75`

| Fonte | Extratores encontrados |
|---|---|
| `validacao.py` | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:97–108,177–178`, `app/chamados/tests/test_e4_expand.py:153–180`, `app/chamados/tests/test_fila_validar_lote.py:28,187–200`, `app/chamados/tests/test_bug_par_sem_banco.py:139–147`, `app/chamados/tests/test_bug_par_c2_sem_banco.py:93–109`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:59–60` |
| `signals.py` | `app/chamados/tests/test_e4b_c4v7_memoria.py:112–117`, `app/chamados/tests/test_e4b_c6_memoria.py:280–284`, `app/chamados/tests/test_e4_backfill_porta_c3.py:563–565`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1781–1790`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:558–576` |
| `views.py` | `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:346,365`, `app/chamados/tests/test_e3_r3_c14_sem_banco.py:150–151`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:248–253`, `app/folha/tests/test_os6_botao_do_dia_c2.py:78,115–117` |

O extrator C48 de `detalhe_chamado_local` executa `corrigir_resposta`, fora do novo ramo de atos de escala. `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:208,248–253`, `app/chamados/views.py:459–484,562–575`

O conserto compartilhado deve acrescentar ao mapa `AvisoResolver.TipoAto.DECIDIR_PERGUNTA=12` e o módulo sintético `chamados.services.lista_resolver_lavrada`, com `requisicao_resolver` retornando `None` e emissor que acuse eventual chamada indevida. São ensaios isolados da porta de negócio. `app/ponto/tests/test_resolver_passa_na_frente.py:173–182`, `app/chamados/models.py:5715`, `app/chamados/services/lista_resolver_lavrada.py:291–318`, `app/chamados/services/validacao.py:1092–1094`

## 3. PEDIDO DE CONSTRUÇÃO

PAPEL: construir

OBRA: CENTRAL-DE-ACAO-LISTA-F4 — conserto dos vermelhos do bloco 2, após o bloco 4.

APETITE: 1 passada. Teto de 0 linhas de produto e 20 linhas de teste que entram. Contagem efetiva [nao verificado]. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

CASO-DE-ORIGEM: Decisão real confirma o fato e emite seu aviso na transação correspondente. As fixtures e os carregadores devem permitir que as provas existentes alcancem esse caminho. `app/chamados/views_resolver.py:429–437`, `app/chamados/signals.py:423–438`

ARQUIVOS:

- `app/chamados/tests/test_resolver_decide.py`
- `app/chamados/tests/test_avisos_resolver.py`
- `app/chamados/tests/test_e4b_c4v7_memoria.py`
- `app/ponto/tests/test_resolver_passa_na_frente.py`

leitores:

- `app/chamados/services/fio.py:1004–1011` — guarda da resposta vista.
- `app/chamados/services/foto_e4b.py:126–198` — delta e cerca.
- `app/ponto/tests/test_resolver_f1a.py:186` — consumidor da carga compartilhada.

escritores:

- `app/chamados/models.py:4351–4354,4443–4447` — identidade da pergunta.
- `app/chamados/services/validacao.py:168–183` — carimbo real.
- `app/chamados/signals.py:423–438` — aviso síncrono.
- `app/chamados/services/lista_resolver_lavrada.py:307–336` — emissão e identidade do aviso.

decisoes:

- D1. Usar outra pessoa na segunda fixture do RED 19, preservando tipo, marco, horário e asserções. `app/chamados/tests/test_resolver_decide.py:298–306`
- D2. Reler a pergunta gravada antes de produzir o hash do RED 17. `app/chamados/tests/test_avisos_resolver.py:112–129`
- D3. Cadastrar motivo próprio ativo para a matriz do RED 31, conservando a ampliação feita pelo bloco 4. `app/chamados/tests/test_avisos_resolver.py:204–220`
- D4. Corrigir a FK sintética e exigir delta exato nos três subcasos do RED 36. Conservar também a prova de rollback acrescentada pelo bloco 4. `app/chamados/tests/test_e4b_c4v7_memoria.py:457–465,502–510`
- D5. Completar as duas dependências no mapa compartilhado, uma única vez. Manter todos os chamadores e suas asserções. `app/ponto/tests/test_resolver_passa_na_frente.py:173–182,222`

RED:

- **19 / D1.** Restaurar `self.ana` no segundo chamado reproduz a colisão de identidade. Retirar a emissão da correção deve derrubar a existência do aviso. `app/chamados/tests/test_resolver_decide.py:298–306`
- **17 / D2.** Retirar a releitura reproduz a divergência do hash. Mutar `if campos & {'validada_em', 'data_conferida_em'}:` para `if campos & {'data_conferida_em'}:` deve derrubar a verificação do aviso 12 dentro do atomic. `app/chamados/services/fio.py:1009`, `app/chamados/signals.py:434`, `app/chamados/tests/test_avisos_resolver.py:119–129`
- **31 / D3.** Restaurar a dependência do motivo semeado reproduz a queda informada. Acrescentar `chave_evento=UUID(int=colaborador_id)` à chamada do produtor deve derrubar a prova das identidades distintas. `app/chamados/tests/test_avisos_resolver.py:208–220`, `app/chamados/services/lista_resolver_lavrada.py:309–310`
- **36 / D4.** Reintroduzir `disputa=d` nos campos concretos deve derrubar a igualdade exata do delta. Mutar `if not linha['aviso_do_colaborador']:` para `if False:` deve derrubar o caso de terceiro. Mutar `if not alcances:` para `if not alcances and not chave.startswith('avisos_resolver:'):` deve derrubar o caso sem fato. `app/chamados/tests/test_e4b_c4v7_memoria.py:464–465,505–510`, `app/chamados/services/foto_e4b.py:158,189`
- **55 quedas / D5.** Retirar `AvisoResolver` do dublê deve reproduzir os erros de carga. Os quatro consumidores devem conservar suas provas de negócio após a correção. `app/ponto/tests/test_resolver_passa_na_frente.py:173`, `app/ponto/tests/test_resolver_f1a.py:186`

perguntas de lei: 0

PROIBIDO: arquivo fora de ARQUIVOS, mudança em produto, fallback, import tardio para satisfazer teste, except que engula erro, afrouxar, apagar ou pular teste, reduzir a matriz do bloco 4, py_compile, criar __pycache__, rodar suite ou migrate, commit. [nao verificado]

ENTREGA: relatório com decisões e referências atualizadas à BASE do bloco 4, cada RED e mutante literal correspondente, linhas que entram contra o teto e pendências [nao verificado]. LEI-AKITA: origem=app/chamados/views_resolver.py:435, testemunha=app/chamados/signals.py:438, quem-mais-le=app/chamados/services/lista_resolver_lavrada.py:329, juizes novos=0, padrao=Single Source of Truth.

## 27/12 21:48 · sessao d3c2f5398a5e · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | commit 81f8c12dff39a233f0d28aba3e865ee1d94799 | proximo: decisão do Ronald | onde: app/chamados/views.py:457

## BLOQUEIOS

**B11 — Escrita pelo chamado contorna a recusa central.** Supervisor de posto staff, sem setor administrativo, pode enviar POST `/chamados/local/<id>/` com `aceitar_folga_limbo`, `corroborar_regua` ou `realocar_regua`. O controle departamental admite conta sem setor. `app/chamados/views.py:42,382,447–478`, `app/chamados/utils.py:61–72`
- Com chamado LIMBO válido, grava a folga semanal do template compartilhado. Com régua válida, altera o escore ou realoca o vínculo. `app/chamados/services/limbo_folgas.py:66–84`, `app/escala/regua_defesa.py:283–310,648–670`
- RED: repetir `app/chamados/tests/test_limbo_folgas.py:106` com supervisor staff e exigir retrato intacto. Acrescentar os dois POSTs da régua. Brecha anterior à volta, proteção obrigatória pendente. `CLAUDE.md:166–172`

**B12 — Admin possui escritor independente do RBAC.** Supervisor staff com permissão nativa `escala.add_tipoescala` pode cadastrar tipo pelo admin; com `change_tipoescala`, pode editá-lo. `app/config/urls.py:24`, `app/escala/admin.py:19–28`
- RED: repetir o POST válido de `app/escala/tests/test_intervalo_piso_art71_cadastro.py:578` com supervisor recortado e permissão nativa individual. Exigir recusa e ausência do tipo. Brecha anterior à volta.

**B13 — A interface oferece edição recusada pelo servidor.** GET dos tipos e calendários com `ver_escalas` mostra criação, edição e cópia, mesmo sem `editar_escalas`. A troca apresenta botão mediante permissões nativas, embora o juiz agora recuse. Viola L4. `app/escala/views.py:427–438`, `app/templates/escala/_tipos_resultado.html:16,28,38,52–54`, `app/templates/escala/folga_calendarios_lista.html:8,16,28`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`, `app/docs/LEIS-UI.md:39–53`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:142,179` e `app/ponto/tests/test_o10d_troca_na_tela.py:568` para exigir ausência dos controles. A divergência com permissão individual nasceu nesta volta.

**B14 — Calendário de tipo oculto pode aparecer como livre.** DP cria calendário e o define como padrão de um tipo exclusivo de outro posto, cujos vínculos já possuem outro calendário. Supervisor abre `/escala/folgas/` e vê o nome do novo calendário: o recorte considera somente a FK direta dos vínculos. `app/escala/models.py:145,1146`, `app/escala/services/cadastro_tipo.py:197–208,389–445`, `app/escala/escopo.py:18–25`, `app/escala/views.py:625–649`
- RED: ampliar `app/escala/tests/test_escopo_do_supervisor.py:179` com calendário associado exclusivamente pelo padrão do tipo oculto. Proteção incompleta desde a primeira construção.

## FILA

1. Fatia 2 — precedência dos setores sobre o perfil pessoal e permissões do futuro perfil limitado. `app/colaboradores/mixins.py:145–172`
2. EC141/ESMERIL — ciclo preexistente tipo/Empresa na edição ampla. `app/escala/services/cadastro_tipo.py:396,467`, `app/colaboradores/services/vinculo.py:324,365`
3. ESMERIL — leitores vizinhos de cadastro e fase autorizados por outra ação. `app/colaboradores/views_fase.py:37–47`
4. ESCOPO-POR-BASE — conferir a existência em produção da permissão singular `ver_escala`, que abre Cadastro x Realidade sem recorte. `app/escala/views.py:25,864–866`, existência [nao verificado].
5. ESMERIL — retirar os dois stubs sem consumidores do teste sem banco. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:103–104`

## RESPOSTAS

**1.** Não. Censo dos escritores encontrados:
- Tipos, cópia, exclusão, remoção, calendário, wizard, toggle e lote passam pelo juiz central. Vincular escala, vincular folga e transformar feriado em trabalho também. `app/escala/views.py:472,487,595,656,716`, `app/escala/views_wizard.py:81,121,168,243`, `app/escala/views_plano_folgas.py:32,150,197`, `app/colaboradores/views.py:242,494`, `app/ponto/views.py:3711`
- Troca e desfazimento exigem ambas as ações. Proposta pelo fio e IA também possuem guarda. `app/ponto/services/troca_de_plantao.py:32–35`, `app/ponto/portas/celula.py:893,1299,1432`, `app/chamados/services/proposta_no_fio.py:136,168`, `app/core/views_ia.py:885–886`
- Sem `tem_acao('editar_escalas')`: chamados e admin (B11/B12), validação de folga contestada e recusa pessoal de mudança de escala, que reverte o vínculo. `app/chamados/views.py:490,513–526`, `app/chamados/services/validacao.py:598`, `app/chamados/services/acoes_chamado.py:189–199`
- API de escala é leitura pessoal. Mensageria usa token próprio. Comandos de foto, régua, vigência e encerramento escrevem pela autoridade operacional. `app/api/views.py:895–910`, `app/api/views_mensageria.py:33–38`, `app/escala/management/commands/lavrar_foto_folgas.py:144`, `app/escala/management/commands/termometro_regua.py:22`, `app/escala/management/commands/corrigir_vinculo_vigencia.py:45`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:28`. Censo exaustivo das escritas indiretas da API [nao verificado].

**2.** As três portas laterais recusam inclusive staff recortado, antes de buscar o objeto. `app/escala/views.py:788–790,797–812,830–832`

**3.** Outros consumidores incluem vínculo, drawer, feriado, troca, IA, proposta no fio, resolução de caso e censo das portas. A ação composta preserva as demais permissões. Para os perfis amplos, o veredito de `tem_acao` permanece igual. `app/colaboradores/views.py:386,1137,2237`, `app/colaboradores/services/drawer.py:176`, `app/chamados/services/resolver_caso.py:279`, `app/core/portas_da_tela.py:186`, `app/colaboradores/mixins.py:322–335`
- Custo adicional por chamada que encontra `editar_escalas`: DP e supervisão por setor +1 SELECT; gerência pessoal +1 e até +1 para carregar colaborador; superuser +0. O perfil não usa o cache de competências. Total por pedido concreto [nao verificado]. `app/colaboradores/mixins.py:110–172,329–335`

**4.** Sim, B13. A linha 53 dos tipos fica dentro do quadro condicionado ao DP. Os controles gerais representam o problema mais imediato. `app/templates/escala/tipos_lista.html:29,53`, `app/escala/views.py:439–448`

**5.** As onze portas restauradas correspondem a x_7, inclusive `_travar_correcao`; a decisão ampla continua passando pelos juízes originais. `app/escala/views.py:473,488,596,657,717`, `app/escala/views_wizard.py:82,122,172,244`, `app/escala/views_plano_folgas.py:132,152,199`

**6.** Plano, lista, JSON por tipo, busca e contagens de vínculos diretos aplicam o recorte. Endereços forjados do Plano são recusados. Ressalvas B14 e fila 4. `app/escala/views_plano_folgas.py:50–71`, `app/escala/views.py:214–229,355–360,455–465,544,569–585,625–649`

**7.** Sim, para fotografia completa do mês: ambos os caminhos perguntam pela existência de qualquer folga daquele vínculo naquele mês. Os demais chamadores conservam a consulta original. `app/escala/models.py:1508–1520`, `app/escala/alimentacao.py:83–103`, `app/escala/folgas.py:371,380`, `app/ponto/supra_juiz.py:250`, `app/folha/portas_retencao.py:355`

**8.** B7, B9 e B10 desapareceram das portas restauradas pela retirada da escrita recortada. B8 recebeu a cura específica com folgas carregadas, coberta pelo RED 6x1. `app/escala/escopo.py:8–25`, `app/escala/views_plano_folgas.py:125,132,150,197`, `app/colaboradores/mixins.py:333–335`, `app/escala/tests/test_escopo_do_supervisor.py:401–434`

**9.** R4 é preservação e deve passar na base. R1, R2, R3 e R5 possuem cobranças dependentes da mudança. Os stubs residuais estão na fila 5. `app/escala/tests/test_escopo_do_supervisor.py:126,200,273,289,401,479`

**10.** O import local elimina a dependência de `estrutura` durante a carga de `mixins`; o corpo da trava voltou ao anterior. Ordem de carga normal coerente estaticamente, todas as ordens possíveis [nao verificado]. `app/colaboradores/mixins.py:204–207`, `app/colaboradores/services/estrutura.py:14,369–394`
- P04 preserva as recusas cruzadas com outro ator e acrescenta a recusa integral ao supervisor, incluindo cartas, fotos e trilha. O contrato vizinho E01 ainda omite o supervisor recortado e permanece vulnerável à divergência B13. `app/ponto/tests/test_o10d_troca_na_tela.py:499–538,568–577`

## NAO VERIFICADO

Hash por Git, execução independente dos REDs, 19 defeitos, suíte, navegador HTTP real, resultados da sombra e impacto efetivo nas contas atuais [nao verificado]. A classificação acima decorre exclusivamente da cópia e dos anexos fornecidos, conforme `CLAUDE.md:166–172`. [nao verificado]

## 27/12 21:48 · sessao 2c0ffa8bff67 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit 8aaab57f11f39b72b79bbc39024f01fb9a7dc7a0 | proximo: devolver ao Ronald pelo x_1 | onde: app/templates/core/partials/_supervisores_script.html:633

## BLOQUEIOS

**B8 — Duas gravações podem deixar o Dia a dia desatualizado**, pelo princípio de `CLAUDE.md:166-174`.

- Pela porta: iniciar transferência de Norte pela gaveta do posto, abrir Ana pela última atividade, escolher ontem e, depois da resposta, escolher hoje. Liberar a transferência e prender a releitura automática de hoje. `_gaveta_posto_script.html:171-188`; `_supervisores_script.html:750-767`.
- Ainda na gaveta de Ana, dar outro posto disponível e esperar a gravação. A releitura completa pede ontem, preserva a seção pendente e permite que a resposta anterior à segunda gravação entre. `_supervisores_script.html:567,613-635,660-663,723-737`.
- O dia escolhido permanece correto, mas falta a atividade da segunda gravação da própria Ana. `atos_de_gestao.py:365,599-624`; `views_supervisao_campo.py:189-193`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, prendendo essa releitura e exigindo os dois atos. `test_smoke_supervisao_campo.py:1056-1168`. Execução [nao verificado].
- Defeito anterior à volta: a preservação da seção já existia em `_supervisores_script.html:633-635`, fora das alterações de x_6.

## FILA

1. Aviso recuperado pelo retorno e omissão dos nomes mudados. `_supervisores_script.html:221,574,597-598`.
2. Perda do Desfazer válido na falha isolada da releitura. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1. B7.** A nova linha cura a escolha do dia nas releituras parciais. `_supervisores_script.html:723-767`.

- Escolha pendente ou respondida: usa o valor escolhido; escolha que falhou: usa o valor restaurado. `_supervisores_script.html:737-767`.
- Campo vazio: usa o último dia apresentado. Dia futuro: o servidor limita a hoje. `_supervisores_script.html:767`; `views_painel_campo.py:27-33`.
- Duas releituras parciais consecutivas ou nova escolha durante a releitura: vence a última pelo contador. A combinação com a gravação da própria gaveta tem B8. `_supervisores_script.html:723-737,613-635`.

**2. Histórico.** O envio do filtro abre nova leitura, invalida a anterior e registra a releitura pendente. A digitação ainda não enviada é preservada. `_painel_campo_historico.html:2-13`; `_drawer_generico.html:14-45`; `_supervisores_script.html:730-733,763-775`.

**3.** A classe de concorrência de B3 permanece em B8. As proteções de identidade, trava, Desfazer, foco e reconciliação permanecem. `_supervisores_script.html:162-233,265,580-585,616-643,726`. Definições originais de B1/B2 [nao verificado].

**4.** Os dois modos novos conferem. `outro_dia` rejeita o pedido pelo dia anterior do campo; `dia_vazio` rejeita `?dia=` no mutante sem fallback. Os seis modos antigos conservam as cobranças e a comparação integral de pedidos. `test_smoke_supervisao_campo.py:31-44,577,1103-1168`.

**5.** Pelos anexos x_4 e x_6, produto **18/40**, testes **100/160**. O acerto x_7 já integra as duas linhas de produto de x_6. Diff acumulado independente [nao verificado]. [nao verificado]

**6.** Os dois itens anteriores seguem fila, sem agravamento identificado. `_supervisores_script.html:140-148,221,574,597-598,785-790`.

**7. ACERTO.** Com duas seções ou seção aninhada, o seletor encontra a seção pedida independentemente da posição. As portas reais retornam os parciais individualmente. `_supervisores_script.html:727-737`; `views_painel_campo.py:97,182`; `_painel_campo_historico.html:1`; `_painel_campo_dia.html:3`.
- Login redirecionado e HTTP 500 continuam recusados; corpo vazio continua dando aviso. Nenhuma gravação muda. `_supervisores_script.html:152-156,722-745`.
- Nenhuma outra ocorrência dos padrões posicionais encontrada nos templates da fatia. `selo_js.py:13-25`; `test_selo_js_por_posicao.py:14-22`. Outros contratos de fonte [nao verificado].

## NAO VERIFICADO

HEAD independente, execução do RED de B8, mutantes, pista, demais selos e produção [nao verificado].

_7705 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
