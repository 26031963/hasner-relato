# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 01:07** · publicado em **30/12/2026 01:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 01:07 · sessao 50909a99e59b · GESTAO-DE-CAMPO-PAGINA-UNICA-F3 · construtor · origem=Code

RESUMO: achado | proximo: executar RED, mutantes e suite pelo Code | onde: app/core/views_supervisao_campo.py:223

Servidor construído na cópia, com criação atômica da conta e vínculo, reativação, busca e situação dos supervisores. `app/colaboradores/services/contas_setores.py:407,437`, `app/core/views_supervisao_campo.py:73,204,223`.

### Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| colaboradores/services/contas_setores.py | 48 | 6 |
| core/views_supervisao_campo.py | 61 | 5 |
| core/urls.py | 1 | 0 |
| colaboradores/tests/test_contas_setores_escritor.py | 11 | 0 |
| core/tests/test_supervisao_campo.py | 149 | 1 |
| **Produto** | **110/110** | 11 |
| **Testes** | **160/160** | 1 | [nao verificado]

### RED-CERTO — mutantes propostos

| RED | Trecho literal e troca do mutante | Teste que deve pegar | [nao verificado]
|---|---|---|
| R1 | Trocar `_codigo` por `_consumir_codigo` em `codigo_previsto`. `app/colaboradores/services/contas_setores.py:137` | `app/core/tests/test_supervisao_campo.py:718` |
| R2 | Retirar `_definir_pessoa(...)` do corpo decorado por `@_ato` e executá-la numa transação posterior à criação. `app/colaboradores/services/contas_setores.py:425` | `app/colaboradores/tests/test_contas_setores_escritor.py:71` |
| R3 | Trocar `tem_acao(request.user)` por `tem_acao(request.user, 'editar_gestao_de_campo')`. `app/core/views_supervisao_campo.py:224` | `app/core/tests/test_supervisao_campo.py:740` |
| R4 | Remover `linha.revisao != revisao` ou trocar `esperado=esperado or ''` por `esperado=None`, em mutantes separados. `app/colaboradores/services/contas_setores.py:218,445` | `app/core/tests/test_supervisao_campo.py:747` |
| R5 | Trocar `if viva is None:` por `if True:`, forçando a criação. `app/colaboradores/services/contas_setores.py:444` | `app/core/tests/test_supervisao_campo.py:756` |
| R6 | Trocar `situacao_exibida.palavra(pessoa, dia=timezone.localdate(agora))` por `pessoa.situacao`. `app/colaboradores/services/contas_setores.py:431` | `app/core/tests/test_supervisao_campo.py:769` |
| R7 | Acrescentar `cpf` ao `values_list` e ao dicionário devolvido. `app/core/views_supervisao_campo.py:216` | `app/core/tests/test_supervisao_campo.py:781` |
| R8 | Sobrescrever `carga['motivo']` com `carga['situacao']` quando preenchida. `app/core/views_supervisao_campo.py:75-80` | `app/core/tests/test_supervisao_campo.py:791` |
| R9 | Retirar `afastados=afastados` da chamada a `palavra`, provocando consulta individual. `app/core/views_supervisao_campo.py:77` | `app/core/tests/test_supervisao_campo.py:806` |
| R10 | Remover a comparação da revisão e, em mutante separado, a recusa explícita da conta ativa. `app/colaboradores/services/contas_setores.py:218,449` | `app/core/tests/test_supervisao_campo.py:822` |

### Conferência e saldo

- A consulta acrescentada à página é `afastados_hoje`, coletiva. A lista de destinos dispensa essa consulta. O teto de 16 permanece no teste. `app/core/views_supervisao_campo.py:73,109`, `app/core/tests/test_supervisao_campo.py:441`.
- Contrato escolhido para a tela seguinte: `supervisor` no POST é o PK da pessoa. `app/core/views_supervisao_campo.py:243`.
- **Achado fora da lista:** o classificador estático de portas ainda precisa reconhecer `tem_acao(request.user)` sem argumentos como guarda de superusuário. `app/core/portas_da_tela.py:85`.
- Asserções dos testes antigos preservadas. Os dez RED foram acrescentados nos dois arquivos autorizados. `app/core/tests/test_supervisao_campo.py:686`, `app/colaboradores/tests/test_contas_setores_escritor.py:71`.

AST dos cinco arquivos e `git diff --check` conferidos. Execução dos RED, mutantes, contagem real de consultas e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

Tela, templates e interação dos três quadros ficam para as passadas seguintes.

PERGUNTAS DE LEI: 0

## 30/12 01:00 · sessao 5c98e60480bc · UNIFORMES · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar RED e suíte | onde: app/templates/colaboradores/uniformes/lista.html:7

Cura aplicada. `hx-push-url="true"` → `hx-replace-url="true"`. [nao verificado]

**Numstat**

```text
7  7  app/colaboradores/tests/test_smoke_uniformes.py
1  1  app/templates/colaboradores/uniformes/lista.html
```

Teto respeitado. Saldo de linhas de teste zero. [nao verificado]

**Mutantes RED**

- **R1** — Trocar `hx-replace-url="true"` por `hx-push-url="true"` em `lista.html:7`. Teste acusa `Filtro empilhou histórico` (`test_smoke_uniformes.py:166`). [nao verificado]
- **R2** — Remover `hx-replace-url="true"` de `lista.html:7`. Teste acusa `Endereço sem a peça` (`test_smoke_uniformes.py:167`). [nao verificado]

O teste também confere histórico e endereço após limpar (`test_smoke_uniformes.py:170`). [nao verificado]

Sintaxe Python e `git diff --check` conferidos. Execução da suíte e dos mutantes [nao verificado], reservada à sessão. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:58 · sessao 15eb51bafc19 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | proximo: aprovar contrato reduzido | onde: app/chamados/reconciliador.py:1025

## 1. Conferência de x_2

| Item | Veredito | Conferência |
|---|---|---|
| 1. Silêncio da tranca | **Certo** | A pergunta morre por leitura, o chamado encerra por via própria e a disputa fecha pela porta existente. `app/chamados/juizes.py:1632`, `app/chamados/services/competencia_trancada.py:204` |
| 2. Guarda do mês | **Parcial** | A independência da tranca é necessária. A necessidade de uma tabela própria ainda precisa ser justificada. `app/ponto/services/fechamento.py:1849` |
| 3. Leitores | **Parcial** | A fila e o aplicativo têm fontes reaproveitáveis. A necessidade de modificar todos os leitores enumerados ficou [nao verificado]. `app/chamados/services/painel.py:158`, `app/chamados/services/pergunta_no_app.py:49` |
| 4. Causa dos 166 | **Incompleto** | Faltou encontrar a proteção acrescentada ao reconciliador em 23/10, expressamente motivada pelo lote de 22/10. `app/chamados/reconciliador.py:1025` |
| 5. Cura | **Excessiva** | A guarda geral proposta desconsidera a decisão anterior de substituir a tranca pelo horizonte de emissão automática. `app/ponto/services/cartorio.py:328` |
| 6. Seis regras | **Correto no desenho** | A separação financeira, o calendário por empresa e a trilha têm fundamento. A implementação e os testes propostos permanecem [nao verificado]. `app/ponto/janelas.py:72`, `app/core/models.py:349` |
| 7. Riscos | **Procedentes** | As portas já trabalham sob travas e conferem o dono. A concorrência do novo arquivo permanece [nao verificado]. `app/chamados/models.py:997`, `:2258` |
| 8. Teto | **Reduzível** | A repetição da cura da emissão de outubro deve sair. `app/chamados/reconciliador.py:1056` |
| 9. Recomendação | **Reformular** | Separar a limpeza dos 166 da construção do arquivo mensal. O comando de limpeza já existe. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:19` |

### Amostra das referências conferidas

| Referência de x_2 | Resultado |
|---|---|
| `app/ponto/services/fechamento.py:1785` | Confere. Escritor da tranca. |
| `app/ponto/services/fechamento.py:1835` | Confere. Retira a aprovação. |
| `app/ponto/services/fechamento.py:1849` | Confere. Consulta a tranca vigente. |
| `app/chamados/services/competencia_trancada.py:101` | Confere. Empresa atual e chamados vivos. |
| `app/chamados/services/competencia_trancada.py:112` | Confere. Exceções. |
| `app/chamados/services/competencia_trancada.py:188` | Confere. Mede antes de aplicar. |
| `app/chamados/services/competencia_trancada.py:247` | Confere. Pauta existente impede nova inclusão. |
| `app/chamados/juizes.py:1153` | Confere. Juiz da tranca em lote. |
| `app/chamados/juizes.py:1632` | Confere. Pergunta calada por leitura. |
| `app/chamados/juizes.py:2678` | Confere. Competência pelo fato mais recente. |
| `app/chamados/models.py:1111` | Confere. Guarda do renascimento. |
| `app/chamados/models.py:1068` | Confere. Recusa pela régua, sem consulta geral à tranca. |
| `app/chamados/views_arquivar.py:90` | Confere. Devolução individual. |
| `app/chamados/views_arquivar.py:170` | Confere. Gaveta de arquivados. |
| `app/chamados/services/painel.py:158` | Confere. Fonte da fila efetiva. |

A relação completa de consumidores e chamadas indiretas de x_2 permanece [nao verificado].

## 2. A causa dos 166

**O principal achado está em `app/chamados/reconciliador.py:1025`.** O próprio código registra que o reconciliador emitia chamados abaixo do horizonte permitido e identifica o lote de 22/10. A correção de 23/10 passou a consultar o horizonte antes de nascer ou renascer. A recusa está em `app/chamados/reconciliador.py:1056`.

A medida 2 de x_3 é compatível com essa explicação.

- 164 nascimentos na manhã de 22/10.
- Um nascimento em 12/10.
- Um nascimento em 26/12, pela porta `abrir`, com autoria humana.

A identificação individual dos emissores dos 165 primeiros permanece [nao verificado].

**Existe proteção da emissão automática antiga.** O horizonte começa em 09/2026, e a varredura respeita esse limite, com exceção do toque humano. `app/ponto/services/cartorio.py:328`, `:2072`.

**A porta geral ainda permite nascimento em competência trancada.** `abrir` e `criar` verificam desligamento, célula e régua. A consulta explícita à tranca existe no renascimento. `app/chamados/models.py:1003`, `:1060`, `:1111`, `:1165`, `:1177`.

Portanto, houve uma correção real para a causa principal. A guarda universal imaginada em x_2 também alteraria a política de emissão aprovada no O44. Cortaria a fatia de 180 linhas de produto e 240 de teste como obra independente. Sobraria conferir a proteção automática e aplicar ao arquivo mensal a guarda exigida pelo novo aval. `app/ponto/services/cartorio.py:328`, `app/chamados/reconciliador.py:1056`.

### Limpeza dos 166

Sim. O comando existente alcança, pela medida 1 de x_3, os 164 da empresa 2 em 08/2026 e os dois da empresa 3 em 07/2026.

- Primeiro mede sem escrever. A aplicação exige autorização expressa. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:13`
- Encerra os chamados pela via da tranca, registra estado anterior, nota, autor e competência. `app/chamados/services/competencia_trancada.py:208`
- Pode fechar também a disputa indicada na medida e encaminhar as quatro respostas sem veredito à Pauta do DP. A existência de Pauta anterior pode impedir nova inclusão. `app/chamados/services/competencia_trancada.py:221`, `:241`
- A devolução individual existe. A devolução coletiva atual acompanha a reabertura da competência financeira. Nenhuma delas garante restaurar literalmente todos os estados anteriores ou desfazer todas as consequências da operação. `app/chamados/views_arquivar.py:60`, `app/chamados/services/competencia_trancada.py:264`

São **167 ações previstas**, conforme x_3, medida 1. O resultado de uma aplicação atual permanece [nao verificado].

## 3. Menor desenho que cumpre o aval

| Situação | Mês guardado como estado | Encerramento apenas dos vivos do momento |
|---|---|---|
| Chamado que nasce depois | A guarda impede a emissão automática. | Pode entrar novamente. |
| Pergunta do colaborador | O C6 consulta o arquivo e a cala. | Uma pergunta posterior pode ficar viva. |
| Mexer em um dia | O toque posterior libera aquele dia. | A emissão pode voltar sem distinguir o motivo do encerramento coletivo. |
| Pílulas | Os encerrados saem pela classificação existente. | Os encerrados saem, mas novas emissões voltam a contar. |

Fundamento da comparação: `app/chamados/models.py:1060`, `:1848`, `app/chamados/juizes.py:1228`, `:1632`, `app/chamados/services/painel.py:158`.

**Escolho guardar o mês como estado.** A frase do dono que exige impedir nascimento futuro torna insuficiente o encerramento isolado em lote.

Uma tabela própria é dispensável em tese, pois a trilha existente pode registrar o último ato por competência. A garantia de retenção e o custo dessa leitura como fonte permanente permanecem [nao verificado]. `app/core/models.py:349`.

Para o contrato, manteria uma tabela mínima com empresa, competência e instante do arquivo vigente. A autoria e os ciclos anteriores ficam na trilha existente. Um serviço escreve esse estado e reutiliza o núcleo de encerramento, com motivo próprio do arquivo mensal. `app/core/observ.py:94`, `app/chamados/models.py:233`.

| Regra | Menor solução |
|---|---|
| (a) | Validar a competência atual e anterior pela janela da empresa, na tela e no servidor. `app/ponto/janelas.py:72` |
| (b) | Encerrar atendimento com o cartório calado, preservando a escrita financeira. `app/ponto/services/cartorio.py:122` |
| (c) | Prévia e confirmação usam o mesmo seletor, com nova conferência no ato. `app/chamados/services/competencia_trancada.py:188` |
| (d) | Reutilizar as exceções de cadastro e rescisão e a competência do fato mais recente. `app/chamados/catalogo/modulos.py:290`, `app/chamados/juizes.py:2678` |
| (e) | Devolver pelo serviço de atendimento e pela trilha do arquivo. `app/chamados/views_arquivar.py:60` |
| (f) | Usar a trilha existente, com gravação obrigatória na transação. `app/core/observ.py:94` |

Dois cuidados indispensáveis nesse desenho:

- O resgate individual atual também é considerado toque do dia. O arquivo mensal precisa distinguir devolver um chamado de liberar todo aquele dia. `app/chamados/juizes.py:1528`, `app/chamados/views_arquivar.py:93`
- A consulta financeira à tranca deve conservar seu significado. O silêncio adicional entra na leitura de atendimento, inclusive na forma em lote do C6. `app/chamados/juizes.py:1133`, `:1632`, `app/chamados/services/carga_pergunta_viva.py:145`

A conta das pílulas continua pela classificação existente. `app/chamados/services/verbos.py:30`, `app/core/models.py:494`.

## 4. Teto revisado

Estimativa de contrato [nao verificado].

| Fatia | Produto | Teste | Entrega independente | [nao verificado]
|---|---:|---:|---|
| Limpeza do passivo | 0 | 0 | Uso do comando existente, mediante aval. |
| Arquivo mensal no servidor | 260 | 320 | Arquivar, devolver, silêncio, exceções e trilha. |
| Gaveta e prévia | 140 | 180 | Botões, Ver, informação de impacto e integração com as pílulas. |
| **Total** | **400** | **500** | |

Fundamento do reaproveitamento: `app/chamados/services/competencia_trancada.py:188`, `app/chamados/views_arquivar.py:170`, `app/chamados/models.py:233`.

Se ultrapassar o teto, cortar primeiro a ampliação geral da cura da tranca, a reforma da Pauta do DP e alterações individuais de leitores que já consultam as fontes existentes. `app/chamados/reconciliador.py:1056`, `app/chamados/services/competencia_trancada.py:241`, `app/chamados/services/pergunta_no_app.py:49`.

## 5. Números do aviso

Somente x_3, medida 2.

| Competência | Sairiam | Pessoas no mês | Chamados com mensagem não lida | Com resposta sem decisão |
|---|---:|---:|---:|---:|
| 07/2026 | 4 | 3 | 0 | 0 |
| 08/2026 | 164 | 40 | 3 | 0 |
| 09/2026 | 646 | 178 | 1 | 0 |
| 10/2026 | 923 | 232 | 10 | 6 |
| 11/2026 | 1.428 | 342 | 34 | 19 |
| **Soma** | **3.165** | **795** | **48** | **25** |

As 795 ocorrências de pessoas podem repetir a mesma pessoa em meses diferentes. O total de pessoas distintas e a quantidade individual de mensagens permanecem [nao verificado].

Dos 3.165 chamados, 561 estão registrados. Assim, a redução exata das pílulas de ação permanece [nao verificado], pois a fila efetiva exclui os registrados e considera o silêncio vigente. `app/chamados/services/painel.py:158`.

### AVISO AO RONALD

> Arquivar até novembro de 2026 alcançaria 3.165 chamados.  
> São 795 pessoas somadas mês a mês, com possíveis repetições.  
> Há 48 chamados com mensagem que ninguém leu.  
> Há 25 chamados com resposta sem decisão.  
> Permanecem 4.403 chamados vivos, incluindo os 323 sem dia, que ficam de fora do arquivo.  
> Dezembro, janeiro, cadastro, rescisão e casos com dia mais novo ficam preservados.  
> Os 166 antigos da tranca já têm caminho de limpeza.  
> Teto de construção: 400 linhas de produto e 500 de teste.   [nao verificado]
> Aprova o arquivo mensal permanente, com devolução por mês, chamado ou dia?

## 6. As duas perguntas de lei

1. **DECIDIDO PELA LEI L-050, L-113 e regras (b) e (e) de x_1: preservar a tranca.** Devolver o arquivo remove o silêncio criado pelo arquivamento. A reabertura financeira é o ato que retira a aprovação da folha. `app/docs/LEIS.md:93`, `:160`, `app/ponto/services/fechamento.py:1817`

2. **DECIDIDO PELA LEI L-099 e pelo alcance de x_1: usar a empresa atual.** O juiz calcula a competência pela empresa atual do colaborador, e `medir` seleciona pela mesma empresa. O novo aval não altera esse critério. Uma regra de propriedade histórica exigiria outro corte do dono. `app/docs/LEIS.md:124`, `app/chamados/juizes.py:2698`, `app/chamados/services/competencia_trancada.py:101`

PERGUNTAS DE LEI: 0

## 30/12 00:56 · sessao b68f68cf4bc7 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/core/tests/test_smoke_chromium.py:236

**Entrega na cópia, sem commit.** As duas cascas carregam o htmx local, na ordem original. O SHA-256 permaneceu idêntico ao do brief. `app/templates/base.html:19`, `app/templates/base_app.html:19`, `app/static/js/htmx-1.9.10.min.js:1`.

### Teto

| Arquivo | Entram | Saem |
|---|---:|---:|
| `templates/base.html:19` | 1 | 1 |
| `templates/base_app.html:19` | 1 | 1 |
| `core/tests/test_smoke_chromium.py:59` | 52 | 8 |
| `core/tests/navegador_com_portas.py:130` | 2 | 2 |
| `core/tests/test_smoke_clique_ausencia_efeito.py:187` | 2 | 2 |
| `ponto/tests/test_aviso_abono_portas_f2.py:686` | 2 | 2 |
| Biblioteca, rename 100% | 0 | 0 |

**Produto 2/20. Testes 58/60.** Numstat contra a BASE obtido com índice Git temporário na área gravável. [nao verificado]

### Mutantes para o Code

| RED | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|
| R1 | Acrescentar um byte `0x0A` ao final de `app/static/js/htmx-1.9.10.min.js:1`. | `test_sha256_do_htmx_servido`, linha 236 |
| R2 | Em `app/templates/base_app.html:19`, substituir a linha local por `<script src="https://unpkg.com/htmx.org@1.9.10"></script>`. | `test_sem_url_externa_nas_duas_cascas`, linha 307 |
| R3 | Mover integralmente a linha `app/templates/base.html:19` para antes de `</body>`, linha 417. | `test_htmx_unico_e_primeiro_nas_duas_cascas`, linha 313 |
| R4 | Em `app/templates/base_app.html:19`, substituir o endereço por `src="/static/js/htmx-inexistente.js"`. | `test_htmx_versao_e_clique_nas_duas_cascas_sem_rede`, linha 322 |

Os quatro testes estão em `app/core/tests/test_smoke_chromium.py`. O R4 exige também a troca de conteúdo após o clique.

**Achado fora da lista:** `bin/node_check.sh:30` passará a incluir o htmx na seleção de JavaScript, apesar da exclusão declarada de bibliotecas de terceiros.

Sintaxe Python e `git diff --check` conferidos. Execução da suíte, RED e mutantes **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## 30/12 00:54 · sessao aa2cbed130c2 · UNIFORMES · verificador · origem=Code

RESUMO: achado | bloqueia 2 | lista 2 | proximo: devolver para conserto | onde: app/colaboradores/services/uniformes.py:33

**Conferência do aval**

- (1) **CUMPRE.** Oito peças semeadas com os tamanhos aprovados e prazo 3. Peça utilizada protegida contra exclusão e passível de desativação. `app/colaboradores/migrations/0065_uniformes.py:6-36`
- (2) **CUMPRE.** Posto do vínculo do dia, fallback pelo cadastro e aceitação sem posto. Validação de pessoa, peça, tamanho e motivo. `app/colaboradores/services/uniformes.py:37-66`
- (2) **CUMPRE.** Transições ordenadas, recusa com motivo obrigatório, registro individual de autor e horário e porta única de escrita. `app/colaboradores/services/uniformes.py:70-103`, `app/core/portas.py:486-488`
- (2) **CUMPRE.** Travas transacionais e restrições de unicidade impedem duplicação. A resposta identifica o autor original e abre o pedido repetido. `app/colaboradores/services/uniformes.py:40-85`, `app/colaboradores/models.py:1190-1204`, `app/colaboradores/views_uniformes.py:122-125`
- (3) **CUMPRE.** Barra, filtro de peça, CPF com ou sem pontuação, limpar, botão do próximo passo e PDF da seleção. Ressalva no item 11. `app/colaboradores/views_uniformes.py:42-102`, `app/core/filtro.py:189-219`, `app/templates/colaboradores/uniformes/lista.html:6-30`
- (3) **CUMPRE.** Gaveta da casa com passos e última entrega anterior da mesma peça. `app/colaboradores/views_uniformes.py:108-113`, `app/templates/colaboradores/uniformes/_gaveta.html:5-25`
- (3) **CUMPRE.** Contadores e lista compartilham o universo consultado. Exigentes primeiro, espera mais antiga depois. Encerrados no Histórico. `app/colaboradores/services/uniformes.py:131-160`, `app/colaboradores/views_uniformes.py:44-73`
- (4) **CUMPRE.** Dias úteis desde o dia seguinte, com o calendário compartilhado e feriados nacionais quando não há município. `app/colaboradores/services/uniformes.py:125-144`, `app/core/feriados.py:57-83`
- (5) **CUMPRE.** Marca Exigente no cadastro do posto, inicialmente falsa, com trilha de alteração. `app/colaboradores/models.py:269`, `app/templates/colaboradores/posto_form.html:123-126`, `app/colaboradores/services/estrutura.py:164-171`
- (6) **CUMPRE** quanto aos direitos por ação, à recusa da conta de campo e à ocultação dos botões. `app/colaboradores/services/uniformes.py:22-28,89-108`, `app/templates/colaboradores/uniformes/_gaveta.html:11-25`
- (6) **DIFERE — BLOQUEIO 1.** O recorte de pedidos de postos inativos passa a considerar somente a visibilidade atual da pessoa. Isso admite pedidos vinculados a postos fora do recorte original, inclusive na gaveta, no ato, no PDF e no Histórico. `app/colaboradores/services/uniformes.py:31-35,71-73,131-136`, `app/colaboradores/mixins.py:203-268`
- (7) **CUMPRE.** Pílula de Pedidos, vermelha quando há atraso, e menu após Benefícios, condicionados ao direito existente. `app/colaboradores/services/uniformes.py:154-160`, `app/colaboradores/views.py:2903,3075-3080`, `app/templates/base.html:246`, `app/core/context_processors.py:48-54`
- (8) **CUMPRE** na ida e na preservação das estruturas preexistentes. Migration aditiva, semente em lote, padrão no banco e espera de trava de 4 segundos em ambas as direções. Ressalva na LISTA. `app/colaboradores/migrations/0065_uniformes.py:6-54`
- (9) **CUMPRE** quanto ao número fixo de consultas por pedido. Relacionamentos e feriados carregados em lote. A prova de 500 pedidos existe no teste. `app/colaboradores/services/uniformes.py:131-160`, `app/colaboradores/tests/test_uniformes.py:229-244`
- (10) **CUMPRE** no diff fornecido. Não encontrei funcionalidade proibida nem alteração nos quatro diretórios vedados. A trava importada de Chamados apenas serializa a operação sobre o colaborador. `app/chamados/models.py:3311-3320`. Integralidade do diff perante a base [nao verificado].
- (11) **DIFERE — BLOQUEIO 2.** HX-Reselect corrige a seleção do fragmento, mas o histórico do HTMX serializa o HTML, enquanto os filtros são alterados pelo valor dos controles. Ao voltar, pode restaurar filtros visuais divergentes da lista e dos chips. O smoke cobre a troca e o limpar, sem exercitar o voltar. `app/colaboradores/views_uniformes.py:102`, `app/templates/colaboradores/uniformes/lista.html:7-12`, `app/templates/core/_filtro_universal.html:30-35`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`, `app/colaboradores/tests/test_smoke_uniformes.py:164-169`
- (12) **CUMPRE.** Menu protegido por variável de contexto, formulário de posto protegido por `exigente_disponivel` e painel integrado pelo Python. Nenhuma rota nova é resolvida diretamente pelos templates antigos alterados. Dois elos dispensáveis pela leitura estática. `app/templates/base.html:246`, `app/core/context_processors.py:48-54`, `app/templates/colaboradores/posto_form.html:118-126`, `app/colaboradores/views.py:3075-3080`
- (13) **CUMPRE.** `motivo_recusa` consta no inventário de textos pessoais da sombra. `bin/sombra_regras_pessoais.py:92`

**LISTA (2)**

1. Mesmo sem `ver_postos`, o painel passa pela consulta de identificação da conta de campo. O custo efetivo em produção está [nao verificado]. `app/colaboradores/services/uniformes.py:22-28`, `app/colaboradores/mixins.py:340-345`
2. A reversão da migration após utilização elimina as novas tabelas e suas trilhas. Registrar essa limitação da volta antes do pouso. `app/colaboradores/migrations/0065_uniformes.py:22-54`

**PROVA:** o placar fornecido da última rodada informa 54 testes da obra e 199 da casa verdes, com os defeitos plantados detectados após a correção, inclusive u05 e u29. Execução independente, fotos e comportamento em produção [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:54 · sessao e41b8ab61bc8 · O280 · construtor · origem=Code

RESUMO: achado | proximo: RED-CERTO pelo Code e APROVA-DIFF | onde: app/ponto/turnos.py:1333

**Diff entregue na cópia.** O pareador consulta `vao_da_jornada` antes do carimbo e conserva o início original entre os blocos. A porta recebe o dia julgado. `app/ponto/turnos.py:1333`, `app/ponto/calculador/dia_e_pares.py:41`

**Teto acumulado:** produto **220/220** e testes **160/160**, conferidos pelo `git diff --numstat` contra `67e3ea0f44ff08a0d84239beccbd2398be19fb62`.

### Casos novos

| Caso | Minutos dia 20/21 | Pares fechados | Referência |
|---|---:|---:|---|
| 34 — vínculo com carimbo | 240/240 | 2 | `app/ponto/tests/test_o280_bateria_da_lei.py:6526` |
| 35 — teto com carimbo | 1320/180 | 2 | `app/ponto/tests/test_o280_bateria_da_lei.py:6527` |
| 36 — teto desde o início | 1140/120 | 3 | `app/ponto/tests/test_o280_bateria_da_lei.py:6528` |

Os três casos conferem também os instantes exatos de cada par. `app/ponto/tests/test_o280_bateria_da_lei.py:6549`

### Defeitos a plantar

| Arquivo e linha | Trecho literal → mutação | Caso que deve cair |
|---|---|---|
| `app/ponto/turnos.py:1337` | `borda_ata, _pa_b = True, ...` → `pass` | 34 e 35 |
| `app/ponto/turnos.py:398` | Remover `or vinculo_anterior != vinculo_novo` | 31 e 34 |
| `app/ponto/turnos.py:399` | Remover `or (fim_bloco or entrada).timestamp() - inicio.timestamp() > ENVELOPE_FECHO_SEGUNDOS` | 32 e 35 |
| `app/ponto/turnos.py:1333` | `vao_da_jornada(inicio,` → `vao_da_jornada(anterior.entrada.timestamp,` | 36 |
| `app/ponto/turnos.py:1328` | Remover `or papel_por_minuto.entrada_por_marco(novo, volta.timestamp)` | 09 marco sem ata |
| `app/ponto/turnos.py:398` | Remover `and not pausa_ata` | 12 plantão |
| `app/ponto/turnos.py:1558` | Remover `or motivo == 'aberto'` | 15 aberto sem prova |
| `app/ponto/turnos.py:1561` | `dia=dia` → `dia=t.data_turno` | 05 e 06 |

Quedas dos mutantes, caso de origem de 654 minutos, demais casos e censo final **[nao verificado]**. Suíte e compilador ficaram reservados à sessão, conforme solicitado. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 30/12 00:48 · sessao 792a2b33f160 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/templates/chamados/painel_gestao.html:17

Fatia 1 construída na cópia, sem commit. O botão mostra `Validar em lote` e conserva o clique, o `title` e o `data-lote-botao`. [nao verificado]

### Numstat contra a base

| Arquivo | Entram | Saem |
|---|---:|---:|
| [painel_gestao.html](templates/chamados/painel_gestao.html) | 1 | 1 |
| [views_cobrar.py](chamados/views_cobrar.py) | 1 | 13 |
| [urls.py](chamados/urls.py) | 0 | 1 |
| [test_fila_validar_lote.py](chamados/tests/test_fila_validar_lote.py) | 22 | 4 |

**Teto cumprido:** produto 2/15, testes 22/30. [nao verificado]

### REDs e mutantes

| RED | Defeito a plantar | Teste que deve cair | [nao verificado]
|---|---|---|
| R1 | Em `painel_gestao.html:17`, trocar `Validar em lote` por `Validar em lote as <span hx-get="/chamados/validar-lote/contagem/" hx-trigger="load" hx-swap="innerHTML">…</span> coerentes`. | `test_MORDE_a_central_abre_com_botao_sem_contagem`, linha 423. |
| R2 | Em `urls.py:46`, inserir `path("validar-lote/contagem/", views_cobrar.lote_preview, name="lote_contagem"),`. | `test_MORDE_a_rota_de_contagem_do_lote_nao_existe`, linha 433. |
| R3 | Em `views_cobrar.py:468`, trocar `'rotulo_lote': f['rotulo_lote']` por `'rotulo_lote': ''`. | `test_a_previa_da_central_lista_so_a_e_conta_o_resto`, linha 389. |
| R4 | Em `painel_gestao.html:17`, trocar `Validar em lote` por `Validar em lote coerentes`. | `test_o_botao_esta_na_central`, linha 415. |

A fixture do R3 vincula explicitamente a pergunta a um chamado para exigir `1 pergunta em 1 chamado` (`test_fila_validar_lote.py:390`).

LEI-AKITA: origem=app/templates/chamados/painel_gestao.html:17, testemunha=fila_validar_classificada, RED=test_fila_validar_lote, quem-mais-le=lote_preview (views_cobrar.py:465) e views_ia.py:151, juizes novos=0, padrao=Single Source of Truth.

**Conferência:** sintaxe Python e `git diff --check` passaram. REDs, mutantes, suíte e acesso em produção [nao verificado], conforme o rito de entrega. [nao verificado]

Perguntas de lei: 0.

## 30/12 00:46 · sessao 18cf84070204 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | proximo: aprovar o contrato do arquivo e a cura das portas de emissão | onde: app/chamados/models.py:1068

**AVISO AO RONALD — CENTRAL-DE-ACAO-LISTA-F5 — contrato da fatia 4**

## 1. O que hoje cala o dia de mês trancado

| Peça | O que acontece hoje | Aproveitamento para o arquivo mensal |
|---|---|---|
| Tranca | `trancar_periodo` grava um `PeriodoFechado` por empresa e competência. | **Não serve.** O arquivo precisa de estado independente. `app/ponto/services/fechamento.py:1785` |
| Disparo | Mede os chamados e encerra os alcançados. Acima de 100 ações, dispara processo próprio. | **Serve com mudança.** O encerramento precisa de proteção permanente contra novas emissões. `app/chamados/services/competencia_trancada.py:44`, `:305` |
| Competência do chamado | Escolhe o fato mais recente, incluindo ausência e perguntas vivas. | **Serve como está.** `app/chamados/juizes.py:2678` |
| Exceções | Preserva cadastro, rescisão, resgatados e chamados com pergunta viva fora do alcance. | **Serve com mudança.** O resgate deve considerar a data do arquivamento. `app/chamados/services/competencia_trancada.py:112`, `:160` |
| Pergunta | C20 consulta a tranca e os toques humanos posteriores. C6 declara a pergunta morta por leitura. | **Serve com mudança.** Acrescentar o arquivo ao silêncio da pergunta. `app/chamados/juizes.py:1153`, `:1632` |
| Chamado | Encerra com via própria, nota, trilha e cartório calado. | **Serve com mudança.** Acrescentar via própria do arquivo mensal. `app/chamados/services/competencia_trancada.py:204` |
| Disputa | Fecha quando o juiz permite, conferindo novamente sob trava. | **Serve com mudança.** A autorização precisa reconhecer o arquivo mensal. `app/chamados/services/competencia_trancada.py:221` |
| Colaborador | O atendimento e o aplicativo consultam as perguntas consideradas vivas pelo C6. | **Serve como está quanto à consulta.** Receberá o novo alcance pelo mesmo juiz. `app/chamados/services/pergunta_no_app.py:49`, `app/chamados/views.py:666`, `app/api/views.py:2504` |
| Resgate | A porta devolve o chamado, escreve a trilha e permite ressuscitar perguntas. | **Serve com mudança.** Reconhecer o arquivo mensal e respeitar o alcance individual. `app/chamados/views_arquivar.py:60` |

O comando antigo `arquivar_competencia_encerrada` silencia chamados individualmente, por prazo longo. Ele não estabelece uma guarda permanente de emissão por competência. `app/chamados/management/commands/arquivar_competencia_encerrada.py:100`, `:269`

## 2. Onde guardar o mês arquivado

| Opção | Avaliação |
|---|---|
| Campo em `PeriodoFechado` | Inadequada. A existência da linha, com `reaberto_em` nulo, já significa tranca financeira para os leitores. `app/ponto/services/fechamento.py:1849` |
| Tabela própria em `chamados` | **Escolhida.** Permite arquivar inclusive competências que nunca tiveram tranca. A referência atual da tranca fica em `app/ponto/models.py:961`. |

**Migration proposta**

- Criar `CompetenciaArquivada`, com empresa, mês, ano, autor e instante do arquivamento, autor e instante da devolução.
- Unicidade por empresa, mês e ano, com trilha também dos ciclos anteriores.
- Acrescentar uma via de encerramento específica ao catálogo de chamados.
- Migration inicialmente vazia quanto aos arquivos mensais. Nenhuma competência será arquivada automaticamente.

Fundamento para o desenho e os campos de referência — `app/ponto/models.py:967`, `app/chamados/catalogo/motor.py:92`, `app/core/models.py:349`.

**Escritor único proposto:** serviço de arquivo mensal, chamado pelos botões Arquivar e Devolver e responsável pelas exceções individuais. O serviço reutiliza as portas de estado existentes. `app/chamados/models.py:1468`, `:1848`, `app/chamados/services/arquivo.py:141`, `:177`.

As regras (b) e (e) exigem independência. Reabrir a tranca hoje transforma fechamentos aprovados em abertos e retira os respectivos carimbos de aprovação. Devolver o arquivo deve afetar somente o atendimento. `app/ponto/services/fechamento.py:1817`, `:1835`.

## 3. Quem mais lê

### Censo dos leitores de atendimento

| Leitor | O que deverá perguntar |
|---|---|
| Central, lista detalhada e contagens | A fila efetiva, pela fonte existente. `app/chamados/services/painel.py:135`, `:158`, `:230` |
| Classificação Validar, Cobrar e Decidir | A mesma partição, considerando o arquivo mensal. `app/chamados/services/verbos.py:30`, `app/chamados/services/raiox.py:72` |
| Resolver, tarefa e ação do dia | Se ainda existe pergunta ou chamado acionável naquele dia. `app/chamados/services/resolver.py:44`, `app/chamados/services/resolver_caso.py:386`, `app/chamados/services/tarefa_do_dia.py:551` |
| Atendimento e avisos do colaborador | C6 com o silêncio do arquivo. `app/chamados/views.py:650`, `:691`, `app/chamados/services/aviso_pendencia.py:7` |
| Aplicativo de batida | A projeção do aplicativo e suas perguntas pendentes. `app/api/views.py:334`, `:2485`, `app/api/views_core.py:315` |
| Calendário e ficha individual | Separar o acervo financeiro da existência de tarefa de atendimento. `app/colaboradores/services/calendario.py:233`, `:321`, `app/colaboradores/services/ficha.py:154` |
| Conversa | As perguntas vivas continuam no atendimento e as anteriores permanecem consultáveis. `app/chamados/services/fio.py:440`, `:1001`, `:2822` |
| Recebimento de resposta pelo colaborador | Reconsultar C6 sob trava antes de aceitar a resposta. `app/chamados/services/disputa_emissao.py:1688`, `app/chamados/views.py:1418`, `app/api/views.py:2628` |
| Cobrança individual e coletiva | A existência de pendência acionável no momento da cobrança. `app/chamados/services/cobranca.py:45`, `:140`, `app/chamados/views_cobrar.py:150` |
| Cobrar este dia | O toque humano libera exclusivamente o dia solicitado. **Pode provocar emissão.** `app/chamados/services/cobrar_dia.py:16`, `:45` |
| Validar em lote, prévia e proposta | Excluir perguntas arquivadas da fila de validação. `app/chamados/services/validacao.py:437`, `:1470`, `app/chamados/views_cobrar.py:398`, `:477` |
| Barra superior e placar lavrado | A mesma partição da Central, atualizada depois de arquivar e devolver. `app/core/context_processors.py:96`, `:156`, `:193`, `app/core/management/commands/lavrar_badge_navbar.py:63`, `:91` |
| Gestão de campo, painel operacional e emergências | A fila efetiva. `app/core/views_gestao_campo.py:175`, `app/core/services/painel_op.py:110`, `app/core/views.py:212`, `:1190` |
| API de mensageria, indicadores e SLA | A fila efetiva. `app/api/views_mensageria.py:406`, `:465`, `:1057`, `:1167`, `app/chamados/services/fila.py:55`, `:92`, `:150`, `app/chamados/services/sla.py:62` |
| Gaveta Arquivados | Incluir o arquivo mensal e permitir seu resgate. `app/chamados/views_arquivar.py:170` |

### Emissões e rotinas

| Porta ou rotina | Nasce ou renasce? | Mudança proposta |
|---|---|---|
| `ChamadoColaborador.abrir` e `criar` | Sim, chamado | Consultar o silêncio antes da inserção. `app/chamados/models.py:929`, `:1068`, `:1157` |
| `recusa_da_reabertura` | Sim, reabertura | Aplicar a guarda comum de silêncio automático. `app/chamados/models.py:1419` |
| `PerguntaDisputa._nascer` | Sim, pergunta | Consultar o silêncio depois de determinar o dia do turno, sob trava. `app/chamados/models.py:3487` |
| Emissão de disputa | Sim, chamado e pergunta | Herdar a guarda das portas anteriores. `app/chamados/services/disputa_emissao.py:471`, `:622`, `:1254` |
| Fábrica da célula e consumidor de eventos | Sim, perguntas e chamados associados | Continuar julgando a célula e respeitar o silêncio na emissão. `app/chamados/services/fabrica_da_celula.py:160`, `:180`, `app/config/crons.py:454` |
| Detector de ausências | Sim, chamado | A porta comum recusa o nascimento indevido. `app/ponto/management/commands/detectar_ausencias.py:705`, `app/config/crons.py:420` |
| Reconciliador e reatamento de perguntas | Podem emitir e reabrir | Consultar a guarda nas portas comuns. `app/chamados/reconciliador.py:1038`, `app/chamados/services/disputa_emissao.py:2165`, `:2375` |
| Rotina da manhã, `reconciliar_grade`, `disparar_perguntas_competencia` | Atualmente registrados como vigias | Medir o residual pela mesma regra. `app/config/crons.py:529`, `:1688`, `:2336` |
| Passivo da tranca | Encerra chamados e disputas | Reaproveitar a seleção e a conferência para os dois silêncios. `app/chamados/services/competencia_trancada.py:188`, `:335` |

**Leitores da folha que conservam sua pergunta financeira:** exportação, fechamento, planejamento de escala, materialização, apuração, declaração de dia, justificativa e hora extra. Exemplos exatos em `app/folha/export.py:724`, `app/ponto/services/fechamento.py:1849`, `app/escala/services/previsto_cego.py:142`, `app/chamados/services/materializacao.py:885`, `app/ponto/services/declarar_dia.py:116`, `app/ponto/services/justificativa.py:341`, `app/ponto/services/gestao_he.py:517`.

**Limite do censo:** os leitores nomeados foram localizados na cópia. O fechamento integral de chamadas indiretas, aliases e consultas por estados literais permanece [nao verificado]. A primeira fatia de construção deve completar esse censo antes de alterar as portas.

## 4. Por que sobraram chamados vivos

### Fechamento da medida x_2

| Empresa | Competência | Vivos | Mandados encerrar | Exceções de módulo | Resgatados |
|---|---|---:|---:|---:|---:|
| 2 | 05/2026 | 1 | 0 | 1 | 0 |
| 2 | 07/2026 | 3 | 0 | 3 | 0 |
| 2 | 08/2026 | 232 | 164 | 68 | 0 |
| 3 | 06/2026 | 1 | 0 | 1 | 0 |
| 3 | 07/2026 | 8 | 2 | 6 | 0 |
| 3 | 08/2026 | 7 | 0 | 7 | 0 |
| 4 | 07/2026 | 2 | 0 | 0 | 2 |
| 4 | 08/2026 | 4 | 0 | 4 | 0 |
| **Total** | | **258** | **166** | **90** | **2** |

Fonte: x_2 fornecido. As listas correspondem à classificação de `app/chamados/services/competencia_trancada.py:101`, `:112`, `:160`.

### Causas, sem dupla contagem

| Causa | Chamados | Explicação |
|---|---:|---|
| A regra deixa de propósito | 90 | 47 `sem_previsao_escala`, 39 `desligamento_revisao`, 2 `regua_degenerada` e 2 `ancora_limbo`. `app/chamados/catalogo/modulos.py:126`, `:287` |
| Guardados e devolvidos deliberadamente | 2 | Empresa 4, julho. Ambos nasceram antes da tranca e foram resgatados depois dela. `app/chamados/views_arquivar.py:90`, `app/chamados/services/competencia_trancada.py:161` |
| Nascidos depois da tranca, indevidamente vivos | 166 | 165 `batida_ausente` e 1 `disputa_supervisao`. As portas de nascimento têm guardas de célula e de régua, mas falta a consulta geral da tranca. `app/chamados/models.py:1068`, `:1177` |
| Vivos anteriores à tranca que deveriam sair e permaneceram vivos | 0 | Nenhum dos 166 pertence a essa classe segundo x_2. Critério em `app/chamados/services/competencia_trancada.py:160`. |
| **Total** | **258** | |

Dos 166 indevidos, **100% nasceram depois da tranca**, segundo x_2.

A raiz encontrada na cópia é a assimetria das portas. `_renascer_por_premissa_viva` consulta a tranca, mas o nascimento novo tem outro conjunto de guardas. A reabertura direta também tem suas próprias recusas. `app/chamados/models.py:1111`, `:1135`, `:1419`.

### O que a trilha prova e o que falta

- Há **70 eventos** `encerrar_por_competencia_trancada` nas trilhas agregadas dos vivos de x_2. Quantos chamados distintos foram encerrados e voltaram dentro dos 90 excepcionados permanece [nao verificado]. A contagem necessária é por ID de chamado, cruzando encerramento com a primeira reabertura posterior.
- O emissor exato dos 164 chamados da empresa 2 permanece [nao verificado]. Há caminhos de emissão em `app/ponto/management/commands/detectar_ausencias.py:705` e `app/chamados/reconciliador.py:1038`. A contagem faltante é por chamado, ator e origem do nascimento.
- Os **323 sem dia** ficam fora da classificação por competência. A contagem é global por empresa e se repete nas linhas do anexo. `app/chamados/services/competencia_trancada.py:105`.
- Há **17.222 perguntas lidas como trancadas**, quatro respostas sem veredito destinadas à decisão do DP e zero perguntas vivas residuais na medida apresentada. `app/chamados/services/competencia_trancada.py:136`, `:151`.
- Há ainda **uma disputa** a fechar. Portanto, são 166 chamados e 167 ações de encerramento na medida. `app/chamados/services/competencia_trancada.py:185`.

## 5. A cura, num lugar só

Proponho ampliar a autoridade do C20 para responder pelo silêncio de atendimento, com os dois motivos, tranca e arquivo mensal. A mesma resposta será consultada nas portas de nascimento, renascimento, reabertura e vitalidade da pergunta. O juiz financeiro K7 continua respondendo pela tranca. `app/core/juizes.py:315`, `:354`.

| Teste vermelho exigido | Onde a cura entra | [nao verificado]
|---|---|
| Nasce chamado novo depois da tranca | `app/chamados/models.py:1068`, `:1177` |
| Renasce chamado encerrado automaticamente | `app/chamados/models.py:1111`, `:1419` |
| Nasce pergunta em dia silenciado | `app/chamados/models.py:3487` |
| Cadastro e rescisão permanecem na fila | `app/chamados/catalogo/modulos.py:290` |
| Chamado com pergunta viva em competência mais nova permanece | `app/chamados/juizes.py:2678` |
| Dia tocado volta, os vizinhos continuam calados | `app/chamados/juizes.py:1405` |
| Resposta sem veredito chega à lista do DP | `app/chamados/services/competencia_trancada.py:241` |

A cura proposta mantém os motivos cadastrais no catálogo existente e as decisões pendentes na Pauta do DP. A Pauta precisa garantir a inclusão de novas respostas sem repetir as já registradas. Atualmente a existente provoca retorno antecipado. `app/chamados/catalogo/modulos.py:287`, `app/chamados/services/competencia_trancada.py:247`.

O pronto será zero residual pela medida atual da tranca e pela medida equivalente do arquivo mensal, incluindo uma segunda passagem após as rotinas automáticas. `app/chamados/services/competencia_trancada.py:335`.

## 6. As seis regras do Ronald

| Regra | Tela proposta | Servidor proposto | Caso de teste | [nao verificado]
|---|---|---|---|
| **(a)** | Desabilitar Arquivar nos dois meses protegidos. | Calcular `janela_atual` e `janela_anterior` pela empresa e data local. | Cortes diferentes entre empresas e virada de dezembro para janeiro. `app/ponto/janelas.py:48`, `:72`, `:78` |
| **(b)** | Botão dentro de Arquivados. | Escrever somente no domínio de chamados, usando cartório calado. | Comparar batidas, células, espelho e folha antes e depois. Corrigir, aprovar e exportar continuam disponíveis conforme as regras financeiras vigentes. `app/chamados/services/competencia_trancada.py:204`, `app/ponto/services/fechamento.py:1817` |
| **(c)** | Prévia com chamados, pessoas, pessoas que responderam sem leitura e botão Ver. | Uma única seleção gera prévia e aplicação, com reconferência ao confirmar. | Três chamados de duas pessoas, uma resposta não lida. Os números e o Ver fecham. `app/chamados/services/painel.py:359`, `:449` |
| **(d)** | Mostrar o que fica na fila. | Usar catálogo de exceções e competência do fato mais recente. | Cadastro, rescisão, chamado misto e chamado exclusivamente antigo. `app/chamados/catalogo/modulos.py:290`, `app/chamados/juizes.py:2678` |
| **(e)** | Devolver mês na gaveta. | Devolver pelo novo escritor, preservando as aprovações. | Arquivar e devolver um mês aprovado, conferindo os carimbos de aprovação. `app/ponto/services/fechamento.py:1835` |
| **(f)** | Exibir quem arquivou ou devolveu e quando. | Gravar cada ato e sua trilha na mesma transação. | Arquivar, devolver e arquivar novamente, preservando os três atos. `app/core/models.py:349`, `app/core/observ.py:94` |

A competência corrente vem do campo `Empresa.dia_inicio_competencia`. Janeiro de 2027 e dezembro de 2026 são resultados do calendário, conforme x_1. `app/colaboradores/models.py:46`, `app/ponto/janelas.py:36`.

Para **“eu mexer num dia, traz só aquilo”**, o juiz `_admin_tocou_os_dias_depois` já identifica a pessoa, o dia e o instante posterior ao silêncio. O resgate individual precisa de alcance próprio por chamado, pois hoje o desarquivamento também é reconhecido como toque do dia. `app/chamados/juizes.py:1405`, `:1443`, `app/chamados/views_arquivar.py:96`.

## 7. O que pode dar errado

| Risco | Tratamento proposto |
|---|---|
| Duas pessoas arquivam simultaneamente | Serializar a competência, conferir seu estado novamente e registrar um único arquivamento efetivo. Referência de unicidade em `app/ponto/models.py:990` |
| Arquivar enquanto a rotina cria chamado | A guarda deve ser conferida sob trava, na mesma transação da emissão. Coordenar a ordem de travas com as portas atuais. `app/chamados/models.py:997`, `:3487` |
| Devolver chamado e depois o mês | Operações idempotentes, preservando estado e trilha do chamado já devolvido. `app/chamados/views_arquivar.py:90`, `app/chamados/models.py:1468` |
| Colaborador responde simultaneamente | Se a resposta entra primeiro, preservá-la na seleção e na trilha. Se o arquivo entra primeiro, a porta consulta novamente C6 e informa que a pergunta saiu. `app/chamados/services/disputa_emissao.py:1688` |
| Empresa sem competência fechada | Aplicar a idade pelo calendário da empresa. A tabela independente permite arquivá-la. `app/ponto/janelas.py:72`, `app/ponto/services/fechamento.py:1849` |
| Colaborador mudou de empresa | A medição e o juiz atuais usam a empresa atual. Há risco de transferir indevidamente o alcance do arquivo. A regra do dono histórico precisa de definição. `app/chamados/services/competencia_trancada.py:101`, `app/chamados/juizes.py:2694` |

A ordem completa das travas da nova competência e o custo de uma operação mensal em concorrência permanecem [nao verificado].

## 8. Fatias e teto proposto

Teto estimado para construção futura [nao verificado].

| Ordem | Fatia | Produto | Testes | Entrega independente | [nao verificado]
|---|---|---:|---:|---|
| 1 | Guarda comum da tranca e cura das emissões | 180 | 240 | Os novos chamados e perguntas respeitam a tranca. `app/chamados/models.py:1068`, `:3487` |
| 2 | Tabela, escritor mensal, devoluções e consumidores | 330 | 420 | Arquivo mensal funcional pelo servidor, com trilha e proteção contra concorrência. `app/chamados/services/competencia_trancada.py:188`, `app/chamados/services/painel.py:158` |
| 3 | Gaveta, prévia, Ver, contagens e integração com a Central | 200 | 260 | As seis regras acessíveis pela interface. `app/chamados/views_arquivar.py:170`, `app/chamados/services/painel.py:230` |
| **Total** | | **710** | **920** | |

## Entrada de obra

1. **Já faz ou é produção?** A tranca e o resgate individual existem. Arquivo mensal independente é construção de produto. `app/chamados/services/competencia_trancada.py:188`, `app/chamados/views_arquivar.py:60`.
2. **Quanto afeta?** A medida comprova 166 chamados indevidos vivos em competências trancadas. Somando as competências até 11/2026 de x_2, há 3.444 chamados vivos brutos. O número efetivamente arquivável, as pessoas distintas e as mensagens sem leitura permanecem [nao verificado]. O seletor atual está em `app/chamados/services/competencia_trancada.py:101`.
3. **Cabe em saída que já existe?** Sim, na gaveta Arquivados e na porta de Devolver, ampliadas para o mês. `app/chamados/views_arquivar.py:60`, `:170`.
4. **Depende de juiz em obra?** Reutiliza C6, C20 e o juiz de competência existente. A necessidade de esperar outra obra permanece [nao verificado]. `app/core/juizes.py:301`, `:315`, `app/chamados/juizes.py:2678`.

## 9. Recomendação única

**SIM ao arquivo mensal em tabela própria, depois de curar as portas que permitem os 166 nascimentos indevidos.**  
Autorizar as três fatias com o teto acima, condicionando a construção às duas decisões de alcance abaixo. `app/chamados/models.py:1068`, `app/ponto/models.py:961`.

## Perguntas de lei

1. Se uma competência estiver simultaneamente trancada e arquivada, Devolver o mês deve liberar o atendimento apesar da tranca financeira ainda vigente? Proponho preservar o silêncio da tranca. `app/chamados/juizes.py:1228`.
2. Quando o colaborador muda de empresa, vale para o arquivo

[truncado em 20000 de 20181 caracteres]

## 30/12 00:45 · sessao 70d744d8728f · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e conferir praça inativa | onde: app/colaboradores/services/contas_setores.py:148

Passada 3 construída na cópia, com a gaveta em sete blocos, atos de alias, Desfazer compartilhado e busca de Atividades por alias. (`app/templates/core/config/_contas_setores_conta.html:52`, `app/core/views_contas_setores.py:394`, `:668`, `:703`)

## Numstat contra `58cf6250e8b4252af6f2220743776a6936fa31fc`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `core/views_contas_setores.py` | 45 | 23 |
| `_contas_setores_conta.html` | 64 | 49 |
| `_contas_setores_modulo.html` | 0 | 1 |
| `_contas_setores_setores.html` | 1 | 2 |
| `contas_setores.html` | 29 | 6 |
| **Produto** | **139/150** | **81** |
| `test_contas_setores_tela.py` | 85 | 6 |
| `test_contas_setores_sombra.py` | 6 | 6 |
| `test_contas_setores_atividades.py` | 16 | 0 |
| `test_smoke_contas_setores.py` | 33 | 9 |
| **Testes** | **140/140** | **21** | [nao verificado]

## REDs e mutantes para o Code

Todos os mutantes abaixo estão descritos para execução pela sessão. Resultado dos REDs, mutantes e suíte **[nao verificado]**. [nao verificado]

| RED | Trecho e troca a plantar | Teste que deve pegar | [nao verificado]
|---|---|---|
| R1 | Em `services/contas_setores.py:439`, acrescentar `usuario.is_active = False` e persistir ao tirar alias. | `test_contas_setores_tela.py:298` |
| R2 | Em `_contas_setores_conta.html:32`, trocar `value="{{ alias_digitado }}"` por `value=""`. | `test_contas_setores_tela.py:298` |
| R3 | Em `views_contas_setores.py:641`, transformar `pracas` vazia em `None` antes de chamar o escritor. | `test_contas_setores_tela.py:298` |
| R4 | Em `views_contas_setores.py:513`, deixar `alias_tirar` passar por `if admissao['atos'][acao]`, mesmo impedido. | `test_contas_setores_tela.py:331` |
| R5 | No mesmo trecho, deixar `alias_dar` passar para Campo. | `test_contas_setores_tela.py:331` |
| R6 | Em `views_contas_setores.py:703`, trocar a condição de reversibilidade por `reversivel = ultimo.pk if ultimo else None`. | `test_contas_setores_tela.py:345` |
| R7 | Mover o elemento `data-segredo` de `_contas_setores_conta.html:49` para dentro de Senha. | `test_contas_setores_tela.py:345` |
| R8 | Em `views_contas_setores.py:321`, trocar `'' if m.emprestavel` por `'Só deste setor' if m.emprestavel`. | `test_contas_setores_tela.py:366` |
| R9 | Em `views_contas_setores.py:394`, substituir `aliases_das_contas(equipe)` por uma consulta individual dentro do laço. | `test_contas_setores_atividades.py:189` |
| R10 | Em `contas_setores.html:221`, fixar a largura mínima da gaveta em 520 px. | `test_smoke_contas_setores.py:302` |
| R11 | Em `contas-setores.js:49`, trocar a guarda de destinos por `if (!alvo) return;`. | `test_smoke_contas_setores.py:233` |

## Testes antigos ajustados [nao verificado]

- `test_contas_setores_tela.py:57` — Oficial, alias e pessoa no novo formato.
- `test_contas_setores_tela.py:153` — conjunto de praças no lugar da frase retirada.
- `test_contas_setores_tela.py:520` — ausência da cobertura encerrada.
- `test_contas_setores_tela.py:559` — retirada da frase de configuração.
- `test_contas_setores_sombra.py:160` — novos rótulos de Acesso.
- `test_contas_setores_sombra.py:431` — aviso integral abreviado.
- `test_contas_setores_sombra.py:453` — ausência de Só deste setor.
- `test_smoke_contas_setores.py:128` — abertura de Acesso durante a recarga.
- `test_smoke_contas_setores.py:140` — comparação dentro do bloco recolhível.
- `test_smoke_contas_setores.py:302` — percurso de alias, praça, pessoa, arraste e Desfazer nas duas cascas e três larguras.
- `test_smoke_contas_setores.py:468` — retirada de praça pelo x.
- `test_smoke_contas_setores.py:471` — mesmo percurso no aplicativo.

## Achado e pendências

A praça inativa aparece com nome e indicação de inatividade. Entretanto, o escritor existente recusa conjuntos que contenham identificadores inativos. Isso impede conservar outra praça inativa durante uma alteração e pode impedir restaurá-la por Desfazer. A correção desse comportamento depende do serviço cuja edição foi vedada nesta passada. (`app/templates/core/config/_contas_setores_conta.html:21`, `app/colaboradores/services/contas_setores.py:148`)

Checagens locais de sintaxe Python, estrutura dos templates e `git diff --check` concluídas. Renderização Django, navegador, mutantes, suíte e produção **[nao verificado]**. [nao verificado]

Diff entregue na cópia, dentro dos tetos, com certificação reservada ao Code e ao opus verificador.

## 30/12 00:43 · sessao 86ff47b26bb2 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 2 | proximo: leitura final | onde: app/folha/tests/test_gestao_situacao.py:189

1. **Testes preservados dentro do aval.** [nao verificado]
   - A leitura mensal excedente agora é proibida. Permanecem as guardas e a conferência da pessoa aberta. `app/folha/tests/test_gestao_folha.py:1170`
   - R1_12 mantém as três verificações de ausência de chamadas e exige uma leitura nas colunas. `app/folha/tests/test_gestao_situacao.py:189`
   - A contagem SQL usa os limites da captura original, preservando a comparação entre 1 e 30 pessoas. `app/folha/tests/test_gestao_situacao.py:248`
   - As duas verificações da hora local permanecem. `app/folha/tests/test_k6_competencia_entregue.py:123`
2. **Espera limitada.** O Chromium tem prazo de 120 segundos, com falha explícita. O encerramento do servidor libera a espera e o teste exige o conteúdo exato do TXT. `app/core/tests/smoke_processo.py:14`, `app/folha/tests/test_smoke_gestao_folha.py:1407`
3. **Teto respeitado.** Diff consolidado, contando linhas adicionadas: 10/15 de produto e 30/30 de teste. `x_3_volta.txt:1`, `x_2_diff.txt:1` [nao verificado]
4. **Somente testes em x_2.** Os quatro arquivos alterados pertencem a `app/folha/tests/`. `x_2_diff.txt:1` [nao verificado]

Prova fornecida: 484 testes verdes e os dois defeitos plantados detectados. `x_4_placar.txt:1` [nao verificado]

LISTA
- A guarda SQL específica de escala saiu. A regressão desta volta permanece coberta pelo R1_12. `app/folha/tests/test_gestao_situacao.py:189`, `app/folha/tests/test_gestao_situacao.py:405`
- A cópia está sem metadados Git. Hash e diff integral do HEAD [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:30 · sessao 360035a1a549 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: abrir construtor da fatia 1 | onde: app/chamados/views_cobrar.py:458

### ENTRADA-DE-OBRA

- (a) Faz parcialmente. A Central já agrupa 25 pessoas, mas recalcula a partição e busca a contagem do lote. O arquivo mensal pedido é distinto do atual. `app/chamados/services/painel.py:230,498; app/chamados/views_arquivar.py:170`.
- (b) As fatias autorizadas preservam os números de folha, ponto e batida. A comprovação do impacto zero fica para os testes. [nao verificado]. [nao verificado]
- (c) Nenhuma saída alternativa existente satisfaz o pedido de mudança da tela. `app/chamados/views.py:834`.
- (d) Nenhuma dependência nova de juiz foi identificada. Preservar a partição existente e a propriedade da lista da Resolver. `app/chamados/services/verbos.py:30; app/docs/BACKLOG.md:3073`.
- (e) Tetos presentes no anexo x_1, inclusive o limite da leitura da fatia 4. A construção do item 5 continua fechada. `CLAUDE.md:277`.

### DIVERGENCIA

Nenhuma regra viva contrariada pelo aval sem emenda identificada. As alterações expressamente autorizadas prevalecem. `app/docs/LEIS.md:140`.

### OBSERVACAO

1. **Item 1:** retirar toda a contagem automática, mantendo a classificação e os dois números na prévia. `app/chamados/services/validacao.py:1495; app/templates/chamados/partials/_lote_preview.html:14,27`.
2. **Item 2:** servir biblioteca local tem precedentes na casa, com Leaflet e PDF.js. `app/templates/ponto/bater_ponto_v2.html:136; app/templates/holerite/ver.html:62`.
3. **Item 3a:** Inconsistências por posto tem somente o link da Central localizado. Sua retirada foi expressamente autorizada. Preservar a página e sua porta até o item 5. `app/templates/chamados/painel_gestao.html:17; app/colaboradores/urls.py:84`.
4. **Item 3a:** a emenda alcança a manchete da Central. O balão e seus dois números permanecem protegidos. Ajustar `app/core/tests/test_ui12_nenhum_numero_sem_rotulo.py:39,51` e `app/chamados/tests/test_badge_topo_coerente.py:78,92`, preservando `app/templates/base.html:162-165`.
5. **Item 3b:** preservar o acesso atual ao Painel Situacional. Colunas precisa de guarda no JS quando ausente. `app/templates/colaboradores/partials/botao_painel_situacional.html:2; app/templates/chamados/painel_gestao.html:506`.
6. **Itens 3c–3d:** a mensagem humana do DP já tem discriminador próprio. Mensagens deve contar pessoas distintas do universo da lista, antes da paginação. `app/chamados/services/nota.py:77-95; app/chamados/models.py:1902; app/docs/LEIS-UI.md:13`.
7. **Item 3e:** a busca atual inclui silenciados e encerrados pela tranca. A pílula parte dos vivos. Conferir igualdade entre número e universo da gaveta, preservando as recusas de Devolver. `app/chamados/views_arquivar.py:60-95,175-195; app/chamados/services/painel.py:230`.
8. **Item 3f:** existe a abertura automática da primeira linha. O modal marca mensagens como lidas. Preservar também o teste da entrada direta pelo fio. `app/templates/chamados/painel_gestao.html:497-506; app/chamados/views.py:1001-1004; app/folha/tests/test_os6_botao_do_dia_c6.py:206`.
9. **Item 3g:** PlacarNavbar aceita atraso de cinco minutos e serve o universo inteiro. A Central filtrada recalcula. O novo contrato exige atualização imediata e igualdade sob filtros, usando o mesmo juiz. `app/core/models.py:517-521; app/chamados/views.py:960-983; app/docs/LEIS-UI.md:13-26`.
10. **Item 4:** L-050 e L-113 estão expressamente emendadas. Preservar L-051, histórico, correções do dia e a proteção do gravado. Usar a competência por empresa, conforme `app/docs/LEIS.md:93-94,160-161; app/ponto/janelas.py:66-78`. O arquivo mensal deverá ter identidade própria.
11. **Item 5:** manter os controles de decisão até os substitutos e permissões estarem no ar. A preparação inclui verificar contas que perderiam Equipe, propostas sem caso e confirmação pelo assistente, conforme x_2/x_4. `app/docs/CORTES.md:2114-2118,2291; app/colaboradores/mixins.py:368`.
12. **Rito:** a fatia 2 exige smoke de clique nas duas cascas. O mapa e censo devem anteceder também as fatias curtas, proporcionais à mudança. `.claude/skills/front-ui/SKILL.md:15; .claude/skills/fila-e-dossie/SKILL.md:34`.

### CONFERÊNCIA DO PLANO

- Passos 1 e 2 — conformes ao aval, com as dependências abaixo. `app/chamados/urls.py:46; app/templates/base.html:19`.
- Passo 3 — contrato apenas. Separar chamados residuais de perguntas legitimamente resgatadas, tocadas ou aguardando decisão. `app/chamados/services/competencia_trancada.py:335-358`.
- Passo 4 — ordem conforme x_1. O plano de leitura deve incluir filtros, escritores, concorrência, casos vermelhos e permissões. `.claude/skills/fila-e-dossie/SKILL.md:34`.
- Passo 5 — somente preparação, com teto e nova autorização para retirada. `app/docs/CORTES.md:2117-2118`.
- Passo 6 — registro correto no MODAL-LOTE, sem antecipar construção. `app/docs/TICKETS.md:1163`.
- Passo 7 — rito compatível. Incluir os smokes e as três fotos exigidas pelo aval. `.claude/skills/front-ui/SKILL.md:15; app/docs/LEIS.md:126`.

### 4. FATIA 1 — arquivos que mudam juntos

- `app/templates/chamados/painel_gestao.html:17` — rótulo, span HTMX e atributo `data-lote-botao`, sem outro consumidor literal encontrado.
- `app/chamados/urls.py:46` e `app/chamados/views_cobrar.py:458-464` — retirar rota e função.
- `app/chamados/tests/test_fila_validar_lote.py:398,414-417` — substituir a consulta retirada por prova da contagem na prévia e do novo botão.
- Preservar `lote_preview`, `validar_lote_tela` e a classificação compartilhada. `app/chamados/views_cobrar.py:468,489; app/chamados/services/validacao.py:1470`.
- Catraca percorre as rotas dinamicamente. Nenhuma entrada literal adicional encontrada no mapa ou inventário de portas de escrita. `app/core/tests/test_rota_pede_sessao.py:121,238; app/core/portas_da_tela.py:130-146; app/core/juizes.py:1086-1097`.

### 5. FATIA 2 — arquivos que mudam juntos

- `app/templates/base.html:19; app/templates/base_app.html:19` — endereço local.
- `app/core/tests/vendor/htmx-1.9.10.min.js:1` — cópia existente, SHA-256 `b3bdcf5c741897a53648b1207fff0469a0d61901429ba1f6e88f98ebd84e669e`.
- `app/core/tests/test_smoke_chromium.py:59,105-107`, `app/core/tests/navegador_com_portas.py:90,130`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:187` e `app/ponto/tests/test_aviso_abono_portas_f2.py:686` — substituições e fornecimento local.
- Preservar provas de bloqueio da rede em `app/core/tests/test_smoke_chromium.py:390,417; app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:621,639`.
- CSP dos testes usa recursos locais. Não exige mudança identificada. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:38-42`.
- Worker já cacheia `/static/` por demanda. Precache não contém HTMX. `app/static/sw.js:3-8,52-63`.
- Preservar mapa externo em `app/templates/chamados/fio_colaborador.html:303-304`.

### 6. PROIBIDO

Compatível. As exceções de testes em ponto e folha cobrem os dois arquivos identificados. Nenhum arquivo fechado ao construtor é necessário nas fatias curtas. Se a fatia 3 exigir cron ou migration, reavaliar antes de construir. `bin/codex_pergunta.sh:345-358; .claude/skills/codex-e-agentes/SKILL.md:27`.

### 7. O QUE SEGURA O POUSO [nao verificado]

- F1 — nome simples, prévia correta, ausência da chamada em produção. `app/chamados/views_cobrar.py:458-479`.
- F2 — integridade dos bytes, duas cascas funcionando com unpkg bloqueado, smoke e mapa preservado. `.claude/skills/front-ui/SKILL.md:15`.
- F3 — 6.000 chamados, números iguais às listas, atualização imediata, permissões, três fotos e tempos de 0,5/1 segundo. `app/docs/LEIS-UI.md:13-26; app/chamados/services/painel.py:498`.
- F4 — contrato, explicação medida dos 166, teto e uma recomendação, conforme x_1. `app/chamados/services/competencia_trancada.py:66,335`.
- Item 5 — nova porta, substitutos no ar, condições do Raio-X e palavra expressa para retirada. `app/docs/CORTES.md:2291,2980-2988`.

### NAO VERIFICADO

Identidade byte a byte com a distribuição original, CSP da infraestrutura de produção, medidas e uso efetivos, causa dos 166, contas de Equipe, cortes posteriores ausentes da cópia e cumprimento real da ordem da fila. [nao verificado].

## 30/12 00:24 · sessao c0390af35571 · O280 · verificador · origem=Code

RESUMO: achado | mesma classe: sim | decisao: continuar | onde: app/ponto/turnos.py:1356

**A. Mesma classe**

- Sim, ponto 1. Antes, “absorve o vão de 2 h como intervalo antes de consultar o juiz do vínculo”. Agora, B1: “mesmo após o juiz mandar separar, `is_intervalo` absorve ambas as marcas”. `x_2_leitura_anterior.md:5`, `x_3_leitura_de_agora.md:12`.
- Sim, ponto 2. Antes, “teto de 26 h aplicado tarde”. Agora, B1 repete a falha com carimbo e B2 “absorve a segunda pausa contando desde 12:00”. `x_2_leitura_anterior.md:6`, `x_3_leitura_de_agora.md:13-14`. [nao verificado]
- Não, ponto 3. A dependência dos 180 minutos do v2 pertence ao cadastro. `x_2_leitura_anterior.md:7`, `x_3_leitura_de_agora.md:7`.
- Não, ponto 4. A dependência da competência consultada pertence ao fato encerrado. `x_2_leitura_anterior.md:8`, `x_3_leitura_de_agora.md:8`.

**B. Os dois bloqueios são reais**

A jornada pertence ao dia inicial. Marco ou ata que prove entrada nova separa. Troca de vínculo separa. Dúvida fica em aberto. Seis horas exatas permitem continuidade, respeitado o teto de 26 h. `app/docs/LEIS.md:119,121-122,155`, `app/docs/CORTES.md:3554,956`.

- **B1, vínculo.** Dia 20, 22:00–02:00 = 240 min. Dia 21, 04:00–08:00 = 240 min. O vão de 2 h separa pela L-132.
- O juiz devolve `separa` em `turnos.py:401-403`. O ramo de duração respeita a resposta em `turnos.py:1358-1359`.
- O carimbo reabre a absorção em `turnos.py:1360`. As marcas entram no mesmo turno em `turnos.py:1407-1411`.
- A porta recebe um único bloco e extrai ambos os pares no dia 20. Resultado atual **480/0**, esperado **240/240**. `app/ponto/calculador/dia_e_pares.py:43-65,78-87`.

- **B1, teto.** Dia 20, 01:00–23:00 = 1.320 min. Dia 21, 01:00–04:00 = 180 min. A extensão chegaria a 27 h, portanto separa. `app/docs/CORTES.md:956`.
- O juiz veta em `turnos.py:402-403`, mas o carimbo absorve as duas marcas internas em `turnos.py:1360,1407-1411`.
- A saída final excede o teto e vira órfã. Sobram 1.320 min fechados no dia 20 e o par iniciado às 01:00 em aberto. `turnos.py:1483-1493`, `app/ponto/calculador/dia_e_pares.py:74-87`.

- **B2.** Dia 20, 01:00–08:00 = 420 min, 12:00–00:00 = 720 min. Dia 21, 02:00–04:00 = 120 min. Os primeiros blocos pertencem à jornada inicial. O último elevaria sua extensão a 27 h. Esperado **1.140/120**. `app/docs/CORTES.md:3554,956`.
- O primeiro vão de 4 h excede o separador de duração de 3 h. O primeiro bloco fecha. `turnos.py:389,1348-1349,1528-1530`.
- O segundo vão, de 2 h, é julgado desde 12:00. O juiz enxerga somente 16 h e permite absorção. `turnos.py:1356-1359`.
- O juiz posterior recebe o bloco já reunido, percebe as 27 h e devolve `separa`, mas a entrada desse bloco pertence ao próprio dia 20. A separação interna foi perdida. Resultado **1.260/0**. `app/ponto/calculador/dia_e_pares.py:51-65,78-87`.

Nos casos B1, o carimbo não torna o vão um intervalo legal. A troca de vínculo e o teto prevalecem. `app/docs/LEIS.md:155`, `app/docs/CORTES.md:956`.

**C. Impacto**

- Hoje, **0 colaboradores, 0 minutos pagos alterados, nenhuma competência**, conforme o aval. A porta nova apenas consulta e imprime. `x_1_aval.txt:3,14`, `app/ponto/management/commands/diff_calculador.py:63-79`.
- Quantidade de pessoas que apresentariam B1 ou B2 na troca futura: [nao verificado].
- O corte específico da O280 registra impacto zero e autoriza expressamente a construção. O limite de dez não barra esta fatia. A prova pela regra exige corrigir os casos antes de aprová-la. `x_1_aval.txt:14`, `CLAUDE.md:250-268`, `app/docs/LEIS.md:138`.

**D. Desenho para a volta 2**

- A decisão mora no pareador, imediatamente antes dos carimbos e da absorção, sob `jornada_v3`. `app/ponto/turnos.py:1327-1363`.
- Manter o início, dia e vínculo da jornada inteira entre blocos. Levar ao juiz as pontas candidatas, a saída final e a prova existente de entrada nova. A mesma resposta governa duração e carimbo. Se separar, ambas as marcas seguem como bordas. Se houver dúvida, segue aberta. `app/ponto/turnos.py:393-404`, `app/ponto/calculador/dia_e_pares.py:51-65`.
- Preservar o separador por classe e a pausa provada pela ata, inclusive o plantão de 7 h de pausa do caso 12. O teto de 26 h permanece. `app/docs/PROMPTS.md:2852`, `app/ponto/tests/test_o280_bateria_da_lei.py:6502`.
- Retirar a consulta tardia e o estado duplicado de `dia_e_pares.py:39,41,46-65`, transferindo a prova existente para o pareador. Substituir o ramo particular de `turnos.py:1353-1359` pela decisão comum. A porta consome o dia já julgado.
- RED B1 vínculo: caso 31 com `Si/Ei`, **240/240**, dois pares fechados. RED B1 teto: caso 32 com `Si/Ei`, **1320/180**, dois pares fechados. RED B2: seis marcas acima, **1140/120**, três pares fechados. `app/ponto/tests/test_o280_bateria_da_lei.py:6527-6528,6548-6550`.
- Manter os casos originais. Recuperar espaço no resumo repetido de `test_o280_bateria_da_lei.py:6482-6486` e ajustar o selo existente em `test_s5b_porta_unica.py:55-56` para o novo local da chamada.
- Teto obrigatório de 220/160. O saldo final do redesenho ainda está [nao verificado]. Preservar integralmente o ramo `jornada_v3=False`. Igualdade financeira nas quatro competências [nao verificado]. `x_1_aval.txt:9,16`, `app/ponto/turnos.py:1193`.

**E. Decisão**

DECIDIDO PELA LEI L-085, L-087, L-088, L-110 e L-132 — **continuar com a volta 2**, dentro do teto. Os dois defeitos pertencem ao dia e aos pares, entrega obrigatória desta fatia. `CLAUDE.md:223-233,277-280`, `x_1_aval.txt:5,16`.

B3 cumprido pelo documento vivo fornecido, com migração na fatia 13. A cópia conserva o texto anterior. `x_5_linha_da_divida.txt:1`, `app/docs/BACKLOG.md:2443`. Commit [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:23 · sessao f1d8052f043a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | mesma classe: sim | decisao: seguir | onde: CLAUDE.md:231 [nao verificado]

**A. MESMA CLASSE — sim.**

- x_2: “passa a ser recusado em `/login/`, embora ninguém tenha retirado seu alias”. (x_2_leitura_anterior.md:6)
- x_3: “Após o reload, [...] é recusado, embora ninguém tenha retirado o alias”. (x_3_leitura_de_agora.md:9)
- Ambos tratam da perda involuntária de entrada durante a transição entre versões. (app/core/signals.py:108)

**B. PRODUÇÃO**

- O contraexemplo é possível pelo admin antigo, que permitia usar uma reserva da própria conta. (x_4_diff.patch, app/colaboradores/services/contas_setores.py:56)
- A medição fornecida de 29/12 às 23:23 indica zero contas com nome em formato de código. Nenhum caso já reúne a condição inicial de x_3. Ocorrência efetiva [nao verificado].
- Uma classificação isolada durante a subida é atendida pelo `NULL`. Uma renomeação isolada para o código preserva a entrada pelo código. Identifiquei zero variantes de um único ato que produzam a regressão descrita. (app/colaboradores/migrations/0065_alias_da_conta.py:29, app/core/signals.py:108)

**C. IMPACTO**

- Universo de 32 contas, 27 ativas, conforme dado fornecido. Zero casos identificados na medição. Impacto efetivo [nao verificado].
- Cada ocorrência retira a entrada pelo nome anterior de uma conta. O código continua aceito. (app/core/signals.py:108)
- Impacto na folha de 0 colaboradores, 0 minutos, nenhuma competência. (x_1_aval.txt:3)

**D. DECISÃO — seguir.**

- DECIDIDO PELA LEI ENTRADA-DE-OBRA (3) e (5). Reduzir o tratamento do caso residual ao aviso simples e à sonda já prevista no aval. (CLAUDE.md:270, CLAUDE.md:277, app/docs/CORTES.md:1122, app/docs/LEIS.md:593)
- Avisar para evitar renomeações durante a subida. Se necessário, a porta `dar_alias` permite reativar a reserva anterior válida. (app/colaboradores/services/contas_setores.py:349)
- A sonda deve confirmar zero perdas involuntárias de entrada, conforme o critério de pouso do aval. (x_1_aval.txt:24) [nao verificado]

**E. SONDA ANTES E DEPOIS**

- Identidade estável por conta anonimizada, `is_active`, `is_staff`, `is_superuser`, setor e código. (app/api/login_helpers.py:95, app/core/admin.py:145)
- Comparar o `username` anterior e o vigente, a dona da reserva, `nome_normalizado`, `tipo` e `alias_ativo`, distinguindo `NULL`, `True` e `False`. (app/core/signals.py:101)
- Para cada identificador anteriormente aceito, conferir se ainda resolve para a mesma conta. Conferir também o identificador vigente após a recarga. (app/core/signals.py:108)
- Comparar a validade da credencial, `_em_preparacao` e cada um dos 33 direitos. Publicar somente identificadores anonimizados e resultados das comparações. (app/core/credenciais.py:313, app/core/views_contas_setores.py:192)
- Zero diferenças ainda precisa ser confirmado [nao verificado].

PERGUNTAS DE LEI: 0

## 30/12 00:19 · sessao 4d7a10b02285 · O280 · verificador · origem=Code

RESUMO: verde | proximo: rodar na sombra | onde: app/ponto/services/fechamento.py:654

Verde para encaminhar o roteiro. A igualdade do dinheiro e os tempos ainda precisam ser medidos. [nao verificado] [nao verificado]

## 1. As quatro peças

| Peça | Porta real | Como colher |
|---|---|---|
| Conta que paga | `recalcular_fechamento_mes` → `apurar_por_fatia` → `DiaPago` com `versao='motor'` | `somente_leitura=True`, `retornar_objeto=True` e captura em memória da lavratura. `app/ponto/services/fechamento.py:654`, `app/ponto/services/fechamento.py:1470` |
| Fechamento gravado | `FechamentoMensal` | Ler todos os campos pela consulta de `ler_fechamentos_export`. `app/folha/export.py:858` |
| Espelho | `_coletar_dados_espelho_mes` | Colher os dias, totais, marcações e anomalias que alimentam o PDF. `app/relatorios/pdf_espelho.py:314`, `app/relatorios/pdf_espelho.py:831` |
| TXT | `classificar_export` → `montar_linhas_export` → `conteudo_do_txt` | Usar os mesmos objetos apurados que a porta de emissão usa. `app/folha/views.py:262`, `app/folha/views.py:271`, `app/folha/views.py:314`, `app/folha/views.py:339` |

Dois cuidados importantes:

- O retorno simples da apuração perde campos. É necessário pedir `retornar_objeto=True`. `app/ponto/services/fechamento.py:663-669`
- Colher somente o `FechamentoMensal` deixaria escapar uma mudança na distribuição do dinheiro por dia. A lavratura diária tem campos próprios e distingue `motor` de `oraculo`. `app/ponto/models.py:286-402`

As três funções compartilhadas pela fatia 2 continuam tendo leitores no motor atual e nas autoridades de turno. Isso justifica medir todas as quatro peças. `app/ponto/motor_calculo_v2.py:560-563`, `app/ponto/turnos.py:1955-2018`, `app/ponto/turnos.py:2364-2370`

## 2. Roteiro Python

Proposta para a sessão salvar como `logs/sombra/o280_prova.py`. A porta da sombra monta esse diretório em `/sombra`. `bin/sombra.sh:190`, `bin/sombra.sh:618-627`

O roteiro usa a função real de lavratura até a fronteira de persistência, recolhendo as linhas que seriam inseridas. A transação PostgreSQL fica em modo somente leitura durante toda a prova monetária. A fronteira interceptada corresponde a `app/ponto/services/dia_pago.py:381-383`.

O mesmo arquivo contém o comparador, o defeito plantado e a medição de tempo. Sua execução ainda precisa ser validada pela sessão. [nao verificado]

```python
import copy
import datetime as dt
import hashlib
import hmac
import json
import math
import os
import statistics
import sys
import time
import uuid
from collections import Counter, defaultdict
from dataclasses import fields, is_dataclass
from decimal import Decimal
from unittest.mock import patch

PREFIXO = "O280 "
PECAS = ("conta", "fechamento", "espelho", "txt")


def json_canonico(valor):
    return json.dumps(
        valor, ensure_ascii=True, sort_keys=True,
        separators=(",", ":"), allow_nan=False
    )


def codigo(valor):
    return hmac.new(
        os.environ["O280_CHAVE"].encode(),
        json_canonico(valor).encode(),
        hashlib.sha256,
    ).hexdigest()


def emitir(tipo, **dados):
    print(PREFIXO + json_canonico({"tipo": tipo, **dados}), flush=True)


def ler_env():
    # bin/sombra.sh:182-191 não encaminha variáveis arbitrárias.
    # A sessão transporta somente as variáveis O280 pelo arquivo auxiliar.
    if os.path.isfile("/sombra/o280_env.json"):
        with open("/sombra/o280_env.json", encoding="utf-8") as f:
            os.environ.update(json.load(f))


def campos_modelo(objeto):
    return {
        f.attname: getattr(objeto, f.attname)
        for f in objeto._meta.concrete_fields
    }


def normalizar(x):
    from django.db.models import Model
    from django.db.models.fields.files import FieldFile

    if x is None or isinstance(x, (str, bool, int)):
        return x
    if isinstance(x, Decimal):
        return {"decimal": str(x)}
    if isinstance(x, float):
        return {"float": x.hex()}
    if isinstance(x, (dt.date, dt.time, dt.datetime)):
        return {type(x).__name__: x.isoformat()}
    if isinstance(x, dt.timedelta):
        return {"micros": x // dt.timedelta(microseconds=1)}
    if isinstance(x, uuid.UUID):
        return {"uuid": str(x)}
    if isinstance(x, bytes):
        return {"bytes": x.hex()}
    if isinstance(x, FieldFile):
        return {"arquivo": x.name}
    if isinstance(x, Model):
        dados = campos_modelo(x)
        # app/ponto/services/espelho.py:777-782
        for atributo in ("procedencia", "orfa", "razao_orfa"):
            if atributo in vars(x):
                dados[atributo] = getattr(x, atributo)
        return normalizar(dados)
    if hasattr(x, "_asdict"):
        return normalizar(x._asdict())
    if is_dataclass(x):
        return normalizar({
            f.name: getattr(x, f.name) for f in fields(x)
        })
    if isinstance(x, dict):
        return {
            k if isinstance(k, str) else "@" + codigo(normalizar(k)):
            normalizar(v)
            for k, v in x.items()
        }
    if isinstance(x, (list, tuple)):
        return [normalizar(v) for v in x]
    if isinstance(x, (set, frozenset)):
        return sorted(
            (normalizar(v) for v in x), key=json_canonico
        )
    raise TypeError(type(x).__name__)


def mapa_de_campos(valor, permitidos, caminho="$"):
    """Cada folha recebe um código próprio; contêiner vazio também."""
    plano = {}

    def visitar(x, p):
        if isinstance(x, dict) and x:
            for k, v in sorted(x.items()):
                chave = k if k in permitidos else "@" + codigo(k)
                visitar(v, p + "/" + chave)
        elif isinstance(x, list) and x:
            for indice, v in enumerate(x):
                visitar(v, p + "/" + str(indice))
        else:
            plano[p] = codigo(x)

    visitar(normalizar(valor), caminho)
    return dict(sorted(plano.items()))


def diferencas(a, b):
    resultado = []
    for cid in sorted(set(a) | set(b)):
        if cid not in a:
            resultado.append((cid, "PESSOA_A_MAIS"))
            continue
        if cid not in b:
            resultado.append((cid, "PESSOA_A_MENOS"))
            continue

        for peca in sorted(set(a[cid]) | set(b[cid])):
            antes = a[cid].get(peca, {})
            depois = b[cid].get(peca, {})
            for campo in sorted(set(antes) | set(depois)):
                if antes.get(campo) != depois.get(campo):
                    resultado.append((cid, peca, campo))
    return resultado


def morde(valor, permitidos):
    # Usa um campo em minutos realmente devolvido pela apuração.
    original = copy.deepcopy(valor)
    alterado = copy.deepcopy(valor)
    alterado["mensal"]["minutos_previstos"] += 1

    a = {1: {"conta": mapa_de_campos(original, permitidos)}}
    b = {1: {"conta": mapa_de_campos(alterado, permitidos)}}

    esperado = [(1, "conta", "$/mensal/minutos_previstos")]
    if diferencas(a, b) != esperado:
        raise RuntimeError("comparador_nao_morde")

    assert diferencas(a, {}) == [(1, "PESSOA_A_MENOS")]
    assert diferencas({}, a) == [(1, "PESSOA_A_MAIS")]


def comparar(arq_a, arq_b):
    def carregar(arquivo):
        pessoas = {}
        meta = None
        fim = 0

        with open(arquivo, encoding="utf-8") as f:
            for linha in f:
                if not linha.startswith(PREFIXO):
                    continue
                r = json.loads(linha[len(PREFIXO):])
                if r["tipo"] == "META":
                    assert meta is None
                    meta = r
                elif r["tipo"] == "PESSOA":
                    cid = r["id"]
                    assert cid not in pessoas
                    assert set(r["pecas"]) == set(PECAS)
                    pessoas[cid] = {}
                    for p, d in r["pecas"].items():
                        pessoas[cid][p] = d["campos"]
                elif r["tipo"] == "FIM":
                    fim += 1

        assert fim == 1 and meta is not None
        assert meta["pessoas"] == len(pessoas)
        assert meta["campos"] == sum(
            len(campos)
            for pecas in pessoas.values()
            for campos in pecas.values()
        )
        assert meta["rollback_ok"] and meta["morde"]
        return meta, pessoas

    ma, a = carregar(arq_a)
    mb, b = carregar(arq_b)

    for campo in (
        "empresa", "competencia", "hora", "banco_entrada",
        "universo", "chave_verificacao"
    ):
        if ma[campo] != mb[campo]:
            print("VERMELHO BASE_DIFERENTE", campo)
            return 1

    diffs = diferencas(a, b)
    for d in diffs:
        print(*d)

    iguais = (
        not diffs
        and ma["txt_global"] == mb["txt_global"]
        and ma["erros"] == mb["erros"]
        and not ma["erros"]
    )

    print("PESSOAS", len(a), len(b))
    print("DIFERENCAS", len(diffs))
    print("TXT_GLOBAL_IGUAL", ma["txt_global"] == mb["txt_global"])
    print("ERROS_ANTES", ma["erros"])
    print("ERROS_DEPOIS", mb["erros"])
    print("VERDE" if iguais else "VERMELHO") [nao verificado]
    return 0 if iguais else 1


def fotografia_banco(connection):
    """
    Contagem e impressão do conteúdo das tabelas.
    Somente hashes e contagens saem da consulta.

    A impressão de entrada normaliza exclusivamente o carimbo
    calculado_em dos dois snapshots que sombra.sh repõe.
    bin/sombra.sh:151-164
    app/inteligencia/models.py:81-103
    """
    exata = {}
    entrada = {}

    with connection.cursor() as c:
        c.execute("""
            SELECT schemaname, tablename
            FROM pg_tables
            WHERE schemaname IN ('juliani', 'public')
            ORDER BY 1, 2
        """)
        tabelas = c.fetchall()

        for schema, tabela in tabelas:
            q = ".".join(
                connection.ops.quote_name(n) for n in (schema, tabela)
            )

            expr = "to_jsonb(t)"
            if schema == "juliani" and tabela == "inteligencia_metricasnapshot":
                expr = """
                    CASE WHEN t.chave IN
                        ('esmeril_espelho', 'esmeril_lavra_de_prod')
                    THEN to_jsonb(t) - 'calculado_em'
                    ELSE to_jsonb(t) END
                """

            c.execute(f"""
                SELECT count(*),
                       md5(coalesce(string_agg(a, '' ORDER BY a), '')),
                       md5(coalesce(string_agg(b, '' ORDER BY b), ''))
                FROM (
                    SELECT md5(to_jsonb(t)::text) a,
                           md5(({expr})::text) b
                    FROM {q} t
                ) s
            """)
            n, exato, normalizado = c.fetchone()
            nome = schema + "." + tabela
            exata[nome] = [n, exato]
            entrada[nome] = [n, normalizado]

    return exata, entrada


def medir_tempo(empresa, mes, ano, agora):
    from colaboradores.models import Colaborador
    from django.db import transaction
    from folha.export import competencia_fechada_para_celula
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.models import Batida
    from ponto.registro_batida import registrar_batida, canal_da_batida
    from ponto.services.fechamento import (
        competencia_trancada, recalcular_fechamento_mes
    )
    from django.utils import timezone

    cid = int(os.environ["O280_PESSOA_TEMPO"])
    colab = Colaborador.objects.get(pk=cid, empresa=empresa)

    dia = timezone.localdate(agora)
    assert janela_atual(dia, empresa) == janela_fechamento(
        mes, ano, empresa
    )
    assert not competencia_fechada_para_celula(
        empresa.pk, mes, ano, cid
    )
    assert not competencia_trancada(empresa.pk, mes, ano)

    ini, fim = janela_fechamento(mes, ano, empresa)
    assert ini + dt.timedelta(days=3) <= dia
    assert dia <= fim - dt.timedelta(days=3)
    assert not Batida.objects.filter(
        colaborador_id=cid,
        timestamp__gte=agora - dt.timedelta(minutes=6)
    ).exists()

    def batida():
        registro, conflito = registrar_batida(
            Colaborador.objects.get(pk=cid),
            agora, "E", "app", canal=canal_da_batida(None)
        )
        assert registro is not None and not conflito
        assert registro.criada_neste_toque

    def recalculo():
        n = recalcular_fechamento_mes(
            mes, ano, empresa_id=empresa.pk,
            colaborador_ids=[cid], propagar_falha=True,
            agora=agora
        )
        assert n == 1

    tempos = defaultdict(list)
    funcoes = {"batida": batida, "recalculo": recalculo}

    for repeticao in range(12):
        ordem = (
            ("batida", "recalculo") if repeticao % 2 == 0
            else ("recalculo", "batida")
        )
        for nome in ordem:
            with transaction.atomic():
                inicio = time.clock_gettime(time.CLOCK_MONOTONIC)
                funcoes[nome]()
                duracao = time.clock_gettime(time.CLOCK_MONOTONIC) - inicio
                assert duracao > 0
                transaction.set_rollback(True)
            if repeticao >= 2:
                tempos[nome].append(duracao * 1000)

    for nome, valores in tempos.items():
        emitir("TEMPO", porta=nome, id=cid, ms=valores,
               mediana=statistics.median(valores),
               p95=sorted(valores)[math.ceil(.95 * len(valores)) - 1])


def rodar():
    ler_env()

    import logging
    from django.apps import apps
    from django.conf import settings
    from django.db import connection, transaction
    from django.db.models import QuerySet
    from freezegun import freeze_time
    from colaboradores.models import Colaborador, Empresa
    from folha.export import (
        classificar_export, competencia_entregue,
        conteudo_do_txt, ler_fechamentos_export,
        montar_linhas_export, partes_da_linha, validar_layout_dominio
    )
    from ponto.models import DiaPago, FechamentoMensal
    from ponto.services.fechamento import (
        GUARDA_COMPETENCIA, recalcular_fechamento_mes,
        universo_da_competencia
    )
    from relatorios.pdf_espelho import _coletar_dados_espelho_mes

    assert settings.SETTINGS_MODULE == "config.settings.sombra"
    assert connection.schema_name == "juliani"

    with connection.cursor() as c:
        c.execute("SELECT current_database()")
        assert c.fetchone()[0] == "sombra"

    ano, mes = map(int, os.environ["O280_COMP"].split("-"))
    eid = int(os.environ["O280_EMPRESA"])
    hora = os.environ["O280_HORA"]
    assert (ano, mes) in (
        (2026, 10), (2026, 11), (2026, 12), (2027, 1)
    )
    assert os.environ["O280_CHAVE"]

    erros = Counter()
    permitidos = {
        "mensal", "motor", "oraculo", "universo", "furos",
        "gravado", "resumo", "dias", "tipo_escala", "escala",
        "anomalias_mes", "entradas_turno_aberto", "carimbo_convencao",
        "veredito", "linhas", "partes", "linha", "entra",
        "status", "motivo", "detalhe", "travas_aprovacao",
        "reg", "rubrica", "valor", "competencia", "decimal", "float",
        "data", "batidas", "turnos", "rubricas", "pago_h",
        "minutos_realizados", "he_fora_da_janela",
        "precedencia", "orfa", "razao_orfa", "procedencia"
    }
    for modelo in apps.get_models():
        permitidos.update(f.attname for f in modelo._meta.concrete_fields)

    # Registra erros por tipo, sem publicar conteúdo das mensagens.
    class ContadorLog(logging.Handler):
        def emit(self, record):
            if record.levelno >= logging.ERROR:
                if record.exc_info:
                    tipo = record.exc_info[0].__name__
                elif isinstance(record.msg, str) and record.msg.startswith(
                    "dia_pago oraculo:"
                ):
                    tipo = "lavra_oraculo"
                elif isinstance(record.msg, str) and record.msg.startswith(
                    "dia_pago:"
                ):
                    tipo = "lavra_motor"
                else:
                    tipo = "erro_registrado"
                erros[tipo] += 1

    raiz = logging.getLogger()
    raiz.handlers[:] = [ContadorLog()]
    for logger in logging.Logger.manager.loggerDict.values():
        if isinstance(logger, logging.Logger):
            logger.handlers[:] = []
            logger.propagate = True

    with freeze_time(hora):
        from django.utils import timezone
        agora = timezone.now()
        empresa = Empresa.objects.get(pk=eid)
        antes, entrada = fotografia_banco(connection)

        if os.environ.get("O280_MODO") == "tempo":
            medir_tempo(empresa, mes, ano, agora)
            depois, _ = fotografia_banco(connection)
            assert antes == depois
            emitir("FIM")
            return

        pessoas = {}
        lavras = defaultdict(lambda: defaultdict(list))
        furos = {}
        mordeu = False

        with transaction.atomic():
            with connection.cursor() as c:
                c.execute(
                    "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
                )

            entregue = competencia_entregue(eid, mes, ano)
            universo = set(universo_da_competencia(
                mes, ano, eid
            ).values_list("pk", flat=True))

            gravados = {
                f.colaborador_id: campos_modelo(f)
                for f in ler_fechamentos_export(empresa, mes, ano)
            }

            # Porta efetivamente usada pelo TXT.
            lidos = recalcular_fechamento_mes(
                mes, ano, empresa_id=eid,
                somente_leitura=True, retornar_objeto=True,
                coletar_furos=furos, agora=agora,
                propagar_falha=True
            )

            # A guarda desta cópia só enumera 09/2026.
            # app/ponto/services/fechamento.py:39-40
            assert (mes, ano) not in GUARDA_COMPETENCIA

            # Captura SOMENTE a última fronteira de escrita do DiaPago.
            # app/ponto/services/dia_pago.py:381-383
            def capturar_delete(qs):
                if qs.model is not DiaPago:
                    raise RuntimeError("delete_inesperado")
                return 0, {}

            def capturar_insert(qs, objetos, *args, **kwargs):
                if qs.model is not DiaPago:
                    raise RuntimeError("insert_inesperado")
                objetos = list(objetos)
                for obj in objetos:
                    assert obj.colaborador_id in universo
                    assert (obj.mes, obj.ano) == (mes, ano)
                    assert obj.versao in ("motor", "oraculo")

                    dados = campos_modelo(obj)
                    dados["lavrado_em"] = agora
                    gaveta = lavras[obj.colaborador_id][obj.versao]
                    gaveta.append(dados)
                return objetos

            with patch.object(QuerySet, "delete", capturar_delete):
                with patch.object(QuerySet, "bulk_create", capturar_insert):
                    apurados = recalcular_fechamento_mes(
                        mes, ano, empresa_id=eid,
                        somente_leitura=True, retornar_objeto=True,
                        lavrar_dias_pagos=True, agora=agora,
                        propagar_falha=False
                    )

            if set(lidos) != universo:
                erros["universo_leitura"] += len(set(lidos) ^ universo)

            if set(apurados) != universo:
                erros["universo_lavra"] += len(set(apurados) ^ universo)

            # TXT: reproduz as entradas da porta de emissão.
            # app/folha/views.py:262-314
            abertos = {
                cid: f["turnos_abertos"] for cid, f in gravados.items()
            }
            objetos = list(lidos.values())
            itens = classificar_export(
                empresa, mes, ano, fechamentos=objetos,
                abertos_gravados=abertos
            )
            vereditos = {item["colaborador_id"]: item for item in itens}
            diag

[truncado em 20000 de 32646 caracteres]

## 30/12 00:18 · sessao 7ecddcccb1e8 · ESCOPO-POR-BASE · construtor · origem=Code

**ESCOPO-POR-BASE — Peça B, passada 2 de 3.** Diff escrito na cópia, sem commit, dentro dos dois tetos. [nao verificado]

### Numstat contra a base `8b06afe5fd1e17320988da8f02dcde7dbf221f6d`

| Arquivo | Entram | Saem |
|---|---:|---:|
| `app/colaboradores/services/contas_setores.py` | 6 | 1 |
| `app/core/views_contas_setores.py` | 98 | 52 |
| `app/static/js/contas-setores.js` | 70 | 17 |
| `app/templates/core/config/_contas_setores_contas.html` | 34 | 43 |
| `app/templates/core/config/contas_setores.html` | 12 | 12 |
| **Produto** | **220/220** | **125** |
| `app/core/tests/test_contas_setores_sombra.py` | 58 | 70 |
| `app/core/tests/test_contas_setores_tela.py` | 71 | 20 |
| `app/core/tests/test_smoke_contas_setores.py` | 41 | 32 |
| **Testes** | **170/170** | **122** | [nao verificado]

### Cura construída

- Fotografia compartilhada pelo alto, faixa e quadros, com aliases em lote. `app/core/views_contas_setores.py:331`, `app/colaboradores/services/contas_setores.py:173`.
- Cinco pílulas, busca e praça, compatibilidade dos endereços antigos. `app/core/views_contas_setores.py:34`, `:411`.
- Conversão coletiva, previsão e classificação com `esperado`, inclusive por arraste. `app/core/views_contas_setores.py:590`, `:642`, `app/static/js/contas-setores.js:150`.
- Cinco quadros, criação pelo +, Vincular na linha e aviso com Desfazer conforme a trilha. `app/templates/core/config/_contas_setores_contas.html:5`, `:25`, `:29`, `app/core/views_contas_setores.py:674`.

### REDs e mutantes para a sessão

Todos os resultados de execução permanecem **[nao verificado]**.

| RED | Teste e defeito a plantar | [nao verificado]
|---|---|
| R1 | `test_contas_setores_tela.py:58` — converter criando outro User, perdendo a identidade original. |
| R2 | `test_contas_setores_sombra.py:360` — duplicar a conta ligada a duas praças. |
| R3 | `test_contas_setores_tela.py:184` — incluir conta em preparação nas Bloqueadas. |
| R4 | `test_contas_setores_sombra.py:184` — substituir a leitura em lote por consultas individuais de alias. |
| R5 | `test_contas_setores_tela.py:244` — suprimir o motivo das contas impedidas. |
| R6 | `test_contas_setores_tela.py:244` — deixar de repassar `esperado` ao escritor. |
| R7 | `test_contas_setores_tela.py:275` — aumentar o limite da busca para 50. |
| R8 | `test_contas_setores_tela.py:58`, `:275` — oferecer Desfazer sempre, inclusive depois do inverso ou do encerramento de cobertura. |
| R9 | `test_contas_setores_sombra.py:160`, `:360` e `test_smoke_contas_setores.py:139`, `:278` — perder `app=1` nos endereços. |
| R10 | `test_contas_setores_tela.py:128` — retirar a guarda de superusuário. |
| R11 | `test_smoke_contas_setores.py:278` — ultrapassar a largura disponível em 375 px. O roteiro cobre as duas cascas nas três larguras e o clique duplo. |

### Testes antigos ajustados [nao verificado]

**`app/core/tests/test_contas_setores_tela.py`**

- R1_R40 (`:58`) — conversão coletiva, identidade, alias e direitos.
- R4_R5_R28_R29_R30_R31_R32_R37 (`:154`) — novos filtros e contadores.
- R33_R34_R35_R36 (`:184`) — Paradas, Bloqueadas e preparação.
- R38 (`:224`) — comparação na gaveta.
- R41_R44 (`:244`) — motivos das recusas e previsão do código.

**`app/core/tests/test_contas_setores_sombra.py`**

- R2 (`:122`) — identidade na linha e último acesso na gaveta.
- R5_R6 (`:160`) — destino Campo e compatibilidade dos filtros.
- R6 (`:184`) — consultas reais com 3 e 30 contas adicionais completas.
- U1 (`:307`) — código e comparação na gaveta.
- U2 (`:330`) — fechamento dos módulos.
- U3 (`:360`) — cinco pílulas, partição e unicidade das contas.
- U4 (`:394`) — código definitivo e alias.
- U5 (`:420`) — comparação Em parte na gaveta.
- U6 (`:433`) — apresentação de integrais e indefinidas.
- U7 (`:449`) — ganhos e perdas conferidos na gaveta.

**`app/core/tests/test_smoke_contas_setores.py`**

- R9_U9 (`:139`) — quadros, gaveta e três larguras.
- R41_R45 desktop e aplicativo (`:278`) — reunidos no percurso das duas cascas em 1920, 1366 e 375 px.
- `test_desktop` (`:444`) — novo seletor da abertura da gaveta.
- `test_app_mobile` (`:447`) — novo seletor da abertura da gaveta.

### O que ficou de fora

- **RED específico do arraste da faixa no navegador.** O gesto compartilhado está construído, mas faltou esse percurso adicional dentro das 170 linhas de testes. `app/static/js/contas-setores.js:7`, `:178`.
- Gaveta e limpezas do item 10 reservadas à passada 3. A gaveta atual ainda atualiza a lista por GET depois dos seus atos. `app/templates/core/config/contas_setores.html:100`.

### Para a passada 3

| Ponto de continuidade | Onde |
|---|---|
| Fotografia e contexto da listagem | `app/core/views_contas_setores.py:331`, `:411` |
| Gaveta atual | `app/core/views_contas_setores.py:484` |
| Porta única e resposta inline | `app/core/views_contas_setores.py:615`, `:674` |
| Aviso com Desfazer | `app/templates/core/config/_contas_setores_contas.html:6` |
| Quadro e linha Vincular | `app/templates/core/config/_contas_setores_contas.html:25`, `:29` |
| Gesto compartilhado | `app/static/js/contas-setores.js:7` |

A análise sintática Python passou nos cinco arquivos Python alterados e `git diff --check` passou. Sem suíte, navegador ou mutantes executados. Sintaxe JavaScript e renderização Django **[nao verificado]**, por indisponibilidade dos respectivos executáveis no ambiente de construção. [nao verificado]

**Entregue ao Code para RED-CERTO e verificação.**

## 30/12 00:16 · sessao 0bff29c55bdb · O280 · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 4 | proximo: segunda volta do construtor | onde: app/ponto/turnos.py:1359

**1. Os quatro pontos anteriores**

- **31 — vínculo:** fechado no caso original. O vão de 2 h chega ao juiz, que encontra vínculos diferentes. Resultam 240 min em cada dia. `app/ponto/turnos.py:1356,401`
- **32 — teto:** fechado no caso original. De 01:00 do dia 20 até 04:00 do dia 21 são 27 h. O juiz separa antes da absorção. Resultam 1.320 e 180 min. `app/ponto/turnos.py:1357,402`
- **Cadastro:** permanece a leitura dos 180 minutos. No caso 14, os desvios externos são de 1 minuto cada, preservando os papéis da ata e os pares de 359 e 60 min. `app/ponto/turnos.py:1753`, `app/ponto/tests/test_o280_bateria_da_lei.py:6504`
- **33 — competência:** fechado nesse caso. A última batida global no dia 24 confirma a saída das 10:00 do dia 20, mesmo consultando até dia 20. Ambas as consultas dão 540 min naquele dia. `app/ponto/calculador/dia_e_pares.py:108`, `app/ponto/turnos.py:1172`

**Bloqueios remanescentes**

- **B1 — O280.** Repetir o caso 31 com `Si` às 02:00 e `Ei` às 04:00. Mesmo após o juiz mandar separar, `is_intervalo` absorve ambas as marcas. Saem 480 min no dia 20, contra 240/240. `app/ponto/turnos.py:1359-1363,1406-1411`
- O mesmo defeito no caso 32, marcando a saída das 23:00 e a volta das 01:00 como intervalo, deixa o segundo par aberto. `app/ponto/turnos.py:1486-1492`
- **B2 — O280.** Sem marcos, dia 20 `01:00 E, 08:00 S, 12:00 E`; dia 21 `00:00 S, 02:00 E, 04:00 S`. A regra dá 1.140/120 min. O pareador absorve a segunda pausa contando desde 12:00. O juiz posterior recebe o bloco inteiro e atribui seus 840 min ao dia 20, totalizando 1.260/0. `app/ponto/turnos.py:1356`, `app/ponto/calculador/dia_e_pares.py:59-87`
- **B3 — entrega obrigatória.** A linha da dívida ainda conserva a espera anterior, sem registrar a migração dos leitores para a fatia 13, exigida pelo aval. `app/docs/BACKLOG.md:2443`, `x_3_aval.txt:5`

**2. Dependência dos 180 minutos**

O aval exige independência da conta do v2 e reserva o cadastro à fatia 4. A leitura da constante pode esperar essa fatia. A decisão específica da sessão consta do relato fornecido. `x_3_aval.txt:5-7`

**3. Leitores atuais**

- `cont_max_s` preserva o argumento recebido quando `jornada_v3=False`. `app/ponto/turnos.py:1219`
- O prazo mantém a entrada mais 26 h e as mesmas comparações. A atribuição encadeada marca os dois objetos igualmente. `app/ponto/turnos.py:1351-1359`
- Com `separadores_v3=None`, cada iteração conserva o `intra_max_s` recebido, inclusive zero. `app/ponto/turnos.py:1788`
- Os leitores antigos conservam o caminho padrão por leitura do código. `app/ponto/turnos.py:1467,1537-1540,1915`

**4. Mapas**

A porta preenche todos os minutos das batidas e todos os dias das células e marcas, inclusive dias sem vínculo, cujo dono é `None`. `app/ponto/turnos.py:1866,1894-1896`, `app/ponto/calculador/dia_e_pares.py:26-35`

Entrada real que provoque chave ausente [nao verificado]. Uma alimentação incompleta desses mapas provocaria exceção e interromperia o lote inteiro antes da impressão. `app/ponto/turnos.py:1354-1356`, `app/ponto/calculador/dia_e_pares.py:109`, `app/ponto/management/commands/diff_calculador.py:74`

**5. Invariantes**

- Repetição idêntica por PK e embaralhamento são neutralizados pela deduplicação e ordenação. `app/ponto/calculador/dia_e_pares.py:18-23`
- A recuperação de saída remove o turno consumido e o pareador de pausas reserva as marcas utilizadas. `app/ponto/turnos.py:1097-1101,795-884`
- A soma entre recortes com alimentação idêntica decorre do filtro pelo dia julgado. Invariância geral com históricos diferentes [nao verificado]. `app/ponto/calculador/dia_e_pares.py:66-87`

**6. Prova e fila**

- Os 14 mutantes caíram com `certo=sim`. O subcaso exato de cada queda está [nao verificado]. `x_5_prova.txt:4-17`
- F1 — O280, fatia 4. Retirar a dependência indireta do cadastro do v2. `app/ponto/turnos.py:1753`
- F2 — O280. Cobrir a consulta adicional por geradoras ausentes. `app/escala/alimentacao.py:164-168`
- F3 — O280. Conferir pontas exatas e ausência de pendências indevidas. O teste atual aceita qualquer pendência quando a esperada é vazia. `app/ponto/tests/test_o280_bateria_da_lei.py:6548-6550`
- F4 — Sessão. Suíte final, RED-CERTO, dinheiro na sombra e desempenho [nao verificado]. [nao verificado]

A porta nova consulta e imprime, sem caminho de gravação identificado. `app/ponto/management/commands/diff_calculador.py:63-79`  
Hash, ordem dos commits e teto acumulado [nao verificado]. A cópia não contém metadados Git [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:16 · sessao 1285d55842cf · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 1 | lista 7 | proximo: resolver a renomeação durante a subida | onde: app/core/signals.py:108

**1. O bloqueio anterior fechou na classificação, mas permanece na renomeação.**

- Classificar pelo programa antigo após a migration grava `NULL`. Após o reload, código e nome anterior autenticam na mesma conta. app/colaboradores/migrations/0065_alias_da_conta.py:29, app/core/signals.py:108
- Vincular com classificação usa o mesmo escritor. Vincular conta já classificada não grava reserva. app/colaboradores/services/contas_setores.py:393, app/colaboradores/services/contas_setores.py:434
- **Contraexemplo bloqueante:** antes da migration, classificar JSP04 e renomear para SUP04 pelo admin antigo. A reserva própria permite essa mudança, conforme o lado anterior de x_3. app/core/admin.py:120, app/colaboradores/services/contas_setores.py:62
- A migration encontra SUP04 como código vigente e deixa JSP04 com `False`. app/colaboradores/migrations/0065_alias_da_conta.py:13
- Antes do reload, o admin antigo permite voltar para JSP04. A entrada antiga funciona. Após o reload, JSP04 é recusado, embora ninguém tenha retirado o alias. app/core/admin.py:120, bin/deploy.sh:295, app/core/signals.py:108
- Ocorrência em produção [nao verificado].

**2.** As linhas anteriores à migration recebem `False`. Somente a reserva não oficial correspondente ao username vigente de conta legada fora do Campo recebe `True`. Códigos, nomes históricos desatualizados, reservas órfãs e contas de campo permanecem `False`. app/colaboradores/migrations/0065_alias_da_conta.py:5, app/colaboradores/migrations/0065_alias_da_conta.py:29

**3.** O banco admite um alias `True` e outro `NULL`. A entrada aceita ambos, enquanto a projeção para a tela devolve apenas o primeiro. O escritor recusa adicionar outro alias enquanto qualquer um vigorar. Caminho regular que produza essa duplicidade [nao verificado]. app/colaboradores/models.py:780, app/core/signals.py:108, app/colaboradores/services/contas_setores.py:155, app/colaboradores/services/contas_setores.py:234

**4.** Tirar desativa ambos em uma atualização. No programa novo, a reativação da reserva existente exige `dar_alias`. O backend antigo ainda aceita o username original durante a coexistência ou após reversão do programa. app/colaboradores/services/contas_setores.py:368, app/colaboradores/services/contas_setores.py:379, app/core/signals.py:115

**5.** A autenticação segue a dona da reserva e sua senha. A atribuição de nome já reservado por outra conta é recusada, mesmo após retirada. A troca de titular conserva a identidade da conta. app/core/signals.py:104, app/colaboradores/services/contas_setores.py:56, app/colaboradores/services/contas_setores.py:401

**6.** Reverter somente o programa conserva a entrada pelo username real, mas perde a entrada pelos códigos e aliases distintos dele. O nome anterior retirado pode voltar a autenticar. app/core/signals.py:101, app/colaboradores/services/contas_setores.py:310, app/colaboradores/services/contas_setores.py:379

**7.** O teste da volta usa `/login/` real, com o INSERT antigo imitado. A migration é testada separadamente. O contraexemplo da renomeação passaria despercebido, assim como uma falha exclusiva da coexistência pelo admin ou API. app/api/tests/test_login_campos.py:165, app/colaboradores/tests/test_contas_setores_escritor.py:31, app/colaboradores/tests/test_contas_setores_escritor.py:794

**Lista da obra — 7 itens**

- 1. Alias legado com onze algarismos e restauração de nomes fora do formato. app/core/signals.py:102, app/colaboradores/services/contas_setores.py:351
- 2. Edição de CPF ainda pode alterar username de conta classificada com associação pessoal direta. app/colaboradores/views.py:1633
- 3. Reversão perde os novos nomes. Migration aborta diante de username vigente sem reserva própria. Estado das 32 contas [nao verificado]. app/colaboradores/migrations/0065_alias_da_conta.py:15
- 4. Prova integrada da migration, programa antigo e reload pelas três portas ainda falta. app/api/tests/test_login_campos.py:165
- 5. Hash, resultados da suíte e mutantes desta volta [nao verificado]. [nao verificado]
- 6. Equivalência do tempo de recusa [nao verificado]. app/core/signals.py:122
- 7. Restrição do banco não abrange alias `NULL` vigente. app/colaboradores/models.py:780

PERGUNTAS DE LEI: 0

## 30/12 00:10 · sessao a135f91529fb · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | respondidas pela lei 2 | sobem 0 | onde: CLAUDE.md:270 [nao verificado]

**1. Marca guardada sem dono**

- L-030 — «A BATIDA DE CHAO NUNCA E BARRADA EM RUNTIME». Exige preservar o fato e usar o escritor único. Não concede autoria por presunção. app/docs/LEIS.md:78.
- L-007 — «acao critica grava usuario, antes/depois e motivo». Fundamenta a regularização humana com trilha. app/docs/LEIS.md:65.
- L-080 — disciplina a chave de identificação e os horários. Não comprova quem realizou o toque. app/docs/LEIS.md:109.
- L-099 — «CADASTRO e BATIDA sao lista de admin, nao codigo». Responde pelo encaminhamento ao DP. app/docs/LEIS.md:124.
- Corte PWA — «fila offline com identidade dentro da mesma obra». app/docs/PROMPTS.md:1876.
- ENTRADA-DE-OBRA (3) — «CABE EM SAIDA QUE JA EXISTE? Lista ao DP, porta do admin [...] aviso simples». CLAUDE.md:270–272.
- Contrato aprovado — «Pendência antiga sem dono comprovado permanece para identificação segura». x_2_contrato_0800.md:36.

**DECIDIDO PELA LEI L-099 e ENTRADA-DE-OBRA (3) | contestável.** O DP trata o ponto faltante pelos mecanismos existentes. A pendência original permanece guardada, com orientação para procurar o DP. x_2_contrato_0800.md:36; CLAUDE.md:270–272.

- Porta existente — **Regularizar batidas — registro manual**, `colab_regularizar`, com permissão `regularizar_batida`, causa obrigatória, data e horários. app/colaboradores/urls.py:87; app/colaboradores/views.py:3329–3369.
- Serve mediante identificação da pessoa e confirmação do colaborador. A materialização passa pelo escritor único e conserva a justificativa. app/chamados/services/regularizacao_ext.py:37–75.
- Existe também **Resolver dia**, para fatos conhecidos pelo DP, dentro das condições próprias dessa porta. app/ponto/views.py:3600–3664; app/ponto/services/veredito_celula.py:618–621.
- Nenhuma dessas portas associa retroativamente o item anônimo do IndexedDB. Essa operação fica fora do contrato aprovado. x_2_contrato_0800.md:36.
- **RED R06 ampliado:** A nunca retorna ao aparelho, B entra, sincroniza e recarrega. Marca anônima permanece, aviso visível, nenhuma atribuição automática a B. app/static/pwa.js:113–175. Execução [nao verificado].

**2. Página antiga aberta com sessão trocada**

- L-030 e CLAUDE.md:124–125 determinam a admissão da batida de chão pela porta única. app/docs/LEIS.md:78.
- L-007 fundamenta a trilha da ausência de identidade. app/docs/LEIS.md:65.
- Corte PWA e contrato exigem conferir a identidade da fila, inclusive no servidor. app/docs/PROMPTS.md:1876; x_2_contrato_0800.md:36–37.

**DECIDIDO PELA LEI L-030 | contestável.** A hipótese procede para o toque direto cuja requisição seja autenticada e admitida. A API utiliza o colaborador da sessão vigente. A ausência da identidade deve entrar na trilha proposta. app/api/views_core.py:392–394,662–675; app/docs/LEIS.md:65.

A fila legada pode ser distinguida pelo marcador de liveness enviado pelo sincronizador, inclusive quando faltar o timestamp. Deve receber 409 e permanecer guardada enquanto a autoria estiver sem comprovação. app/static/pwa.js:143–175; x_2_contrato_0800.md:36–37.

**Comportamento da página v2 antiga:**

- 200 `ok` mostra sucesso. `ja_registrada` mostra aviso. `ignorada_intervalo` informa que o toque não foi registrado. app/templates/ponto/bater_ponto_v2.html:172–184.
- 400, 401, 403, 409 e 5xx mostram erro e liberam o botão, sem enfileirar. app/templates/ponto/bater_ponto_v2.html:397–400.
- Exceção de rede enfileira. Redirect abre o destino. JSON inesperado em 2xx mostra confirmação inconclusiva. app/templates/ponto/bater_ponto_v2.html:172–184,395–412.
- O sincronizador antigo apaga diante de 2xx com JSON ou 400. Conserva diante de 409, demais erros HTTP e falha de rede. app/static/pwa.js:158–179.
- Ressalva: a página antiga também contém token CSRF. A aceitação após troca de sessão efetiva é [nao verificado]. app/templates/ponto/bater_ponto_v2.html:102–103; app/config/settings/base.py:34–40.
- **RED R16 ampliado:** página antiga com sessão B, testar toque direto admitido com trilha de identidade ausente, fila legada retida por 409, recarga e proteção da página nova. app/api/views_core.py:392–394; app/static/pwa.js:143–179. Execução [nao verificado].

O contrato permite esse encaixe de transição. A página antiga ainda carregada tem as limitações acima. A quantidade de pessoas que efetivamente trocaram de sessão no mesmo aparelho é [nao verificado]. O risco potencial é de 55 pessoas, app/docs/BACKLOG.md:2835.

PERGUNTAS DE LEI: 0

## 30/12 00:09 · sessao 0ff3c7b20f36 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | lista 1 | proximo: suíte inteira | onde: app/folha/views_gestao.py:286

1. **Hora — OK.** Faixa e lista apresentam a hora local do mesmo TXT. À 01:00 UTC de 26/09, ambas mostram 25/09 às 22:00. `app/folha/views.py:480`, `app/templates/folha/_gestao_txts.html:11`, `app/config/settings/base.py:95`.

2. **Tela normal — OK.** Eliminada a leitura descartada. Números, filtros e PDF continuam saindo do recorte do retrato. Permanecem as leituras necessárias ao frescor e ao detalhe da pessoa aberta. Nenhuma variável exclusiva das colunas é usada indevidamente. `app/folha/views_gestao.py:110`, `:137`, `:286`, `:302`, `:313`, `app/folha/retrato_folha.py:1655`.

3. **Colunas — OK.** Universo, situação, filtro, ordenação, total e abertura individual preservados. `app/folha/services/gestao_fechamento.py:53`, `:94`, `app/folha/views_gestao.py:178`, `:194`, `:215`.

4. **Leitores — OK.** Nenhum leitor restante dos elementos removidos encontrado, inclusive em comandos e templates. Permanece apenas o contador `universo`. `app/folha/views_gestao.py:215`, `:287`, `:306`.
   - A retirada de `situacao` da projeção inicial não introduz consulta por pessoa. O universo continua filtrado no SQL e `montar_resumos` carrega os cadastros completos. `app/folha/services/gestao_fechamento.py:62`, `app/ponto/services/fechamento.py:569`, `app/ponto/services/fechamento_lista.py:75`.

5. **Testes — OK com ressalva na lista.** Preservadas as perguntas funcionais pelos filtros e totais. O teste da abertura ficou mais forte, exigindo zero chamadas ao serviço. O teste do horário exige concordância na virada do dia. `app/folha/tests/test_gestao_situacao.py:85`, `:134`, `:189`, `:243`, `:406`, `app/folha/tests/test_k6_competencia_entregue.py:123`.

6. **Gravação — OK.** Nenhuma alteração de escrita ou do juiz da competência entregue. `app/folha/views.py:471`, `:480`, `app/folha/views_gestao.py:286`, `app/folha/services/gestao_fechamento.py:53`.

**LISTA (1)**

- R1_14 passou da conferência da partição calculada à conferência dos estados cadastrais. Perdeu a prova da antiga derivação, agora removida do produto. Sem impacto funcional. `app/folha/tests/test_gestao_situacao.py:308`.

**Limite da prova:** `git show --stat HEAD` indisponível porque a cópia não contém repositório Git. Hash, execução dos testes, mutantes e equivalência visual [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 00:06 · sessao ca9b66a0a796 · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: verde | perguntas de lei 2 | proximo: RED da fatia 1, depois das contas | onde: app/docs/BACKLOG.md:2835

### 1. MAPA CURTO — comportamento atual

**Entrada comum**

- Os dois dashboards apontam para `/ponto/bater-v2/`. A rota `/ponto/bater/` usa a triagem. Não encontrei chamada de produção que renderize diretamente `bater_ponto.html`. `app/templates/core/dashboard_colaborador.html:39`, `app/templates/core/dashboard_colaborador_v2.html:31`, `app/ponto/urls.py:12-13`, `app/ponto/views.py:376-378`.
- As três telas herdam `base.html`, a triagem por intermédio de `base_triagem.html`. Ambas as cascas carregam `pwa.js`. `app/templates/ponto/bater_ponto_v2.html:1`, `app/templates/ponto/bater_ponto.html:1`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/templates/base.html:20`, `app/templates/base_app.html:20`.
- A API existe em dois kernels. A construção precisa cobrir ambos, inclusive porque a configuração de teste usa `api.urls`. `app/api/urls_core.py:14`, `app/api/urls.py:67`, `app/config/urls_ci.py:18`.

| Tela | Situação | Destino e resultado visível hoje |
|---|---|---|
| V2 | Rede | API → `registrar_batida` → banco. Mostra mensagem do servidor. `app/templates/ponto/bater_ponto_v2.html:391-397`, `app/api/views_core.py:662-669` |
| V2 | Sem rede | IndexedDB, após obter selfie. Mostra salva no celular. `app/templates/ponto/bater_ponto_v2.html:415-422` |
| V2 | 400/500 | Toast de erro, botão liberado, nenhuma pendência criada. `app/templates/ponto/bater_ponto_v2.html:397-400` |
| V2 | Sessão trocada | API usa colaborador autenticado no envio. A autoria original não acompanha o toque. `app/api/views_core.py:392-395` |
| V2 | Sem câmera | `garantirRequisitos` interrompe o fluxo e pede selfie. `app/templates/ponto/bater_ponto_v2.html:332-337` |
| Antiga | Rede | POST para formulário, via fetch, chegando ao ramo web de registro. `app/templates/ponto/bater_ponto.html:529-538`, `app/ponto/views.py:369-375` |
| Antiga | Sem rede | Abre câmera offline, confirmação guarda no IndexedDB. `app/templates/ponto/bater_ponto.html:565-604` |
| Antiga | 400/500 | Falha HTTP entra na fila, com feedback local. `app/templates/ponto/bater_ponto.html:539-554` |
| Antiga | Sessão trocada | Formulário e fila usam identidade da sessão receptora. `app/ponto/views.py:266-269`, `app/static/pwa.js:140-155` |
| Antiga | Sem câmera | Mostra câmera indisponível. A confirmação ainda depende de `canvas.toBlob`. `app/templates/ponto/bater_ponto.html:571-597` |
| Triagem | Rede | `form.submit()` → `ramo_registrar_es` → porta única, usando hora do servidor. `app/templates/ponto/triagem/apto.html:213-235`, `app/ponto/services/triagem_batida.py:645,721-734` |
| Triagem | Sem rede | Confirmação da foto → IndexedDB → mensagem local → dashboard após três segundos. `app/templates/ponto/triagem/apto.html:282-298` |
| Triagem | 400/500 | Navegação recebe a resposta HTTP, sem recuperação pela fila. `app/templates/ponto/triagem/apto.html:235` |
| Triagem | Sessão trocada | POST resolve o colaborador atual. `app/ponto/views.py:266-289` |
| Triagem | Sem câmera | Online libera a batida. Offline esconde a confirmação. `app/templates/ponto/triagem/apto.html:161-164,252-256` |

- Nas três telas, o sincronizador apaga a marca ao receber 2xx com JSON ou 400. A interface mostra quantidade pendente e estado da conexão. `app/static/pwa.js:158-201`.
- O risco informado é de 55 pessoas, com 46 usuários do navegador do iPhone. O desfecho do 500 observado e perdas efetivas são [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 2. CENSO FECHADO na cópia

| Recurso | Leitores e escritores encontrados |
|---|---|
| IndexedDB | `abrirDB`, banco `juliani-offline`, versão 2, stores `batidas_pendentes` e `config`. `app/static/pwa.js:48-60` |
| Escrita da fila | Somente `registrarBatidaOffline`. Cinco chamadas distribuídas pelas três telas. `app/static/pwa.js:107-124`, `app/templates/ponto/bater_ponto_v2.html:402,415`, `app/templates/ponto/bater_ponto.html:543,597`, `app/templates/ponto/triagem/apto.html:282` |
| Leitura | `sincronizarBatidas` faz `getAll`; `atualizarIndicadorOffline` faz `count`. `app/static/pwa.js:126-136,185-194` |
| Exclusão | Duas chamadas `delete(b.id)`, nos ramos 2xx e 400. `app/static/pwa.js:158-175` |
| Gatilhos | Inicialização, evento `online`, mensagem do SW. `app/static/pwa.js:16,320-328` |
| SW sync | Delega às páginas abertas ou emite notificação. Nenhum agendamento de `sync-batidas` encontrado na cópia. `app/static/sw.js:112-132` |
| Cache | Instalação preenche quatro estáticos. Ativação elimina caches de versão diferente. `app/static/sw.js:1-24` |
| Exclusões HTTP | POST, PUT, PATCH, DELETE passam direto. Login, logout, admin e onboarding usam rede. `app/static/sw.js:33-43` |
| Navegações GET | Rede primeiro, fallback sem escrita no cache. `app/static/sw.js:45-51` |
| Outros GET | `/static/` cache-first. `/` e `/ponto/bater/` network-first com escrita quando não são navegações. Demais GET usam fallback sem escrita. `app/static/sw.js:54-85` |
| Registro do SW | Produção em `pwa.js`. Registro adicional no teste Chromium. `app/static/pwa.js:14`, `app/core/tests/test_smoke_chromium.py:307` |
| Versão | Hash dos arquivos governados, TTL de 30 segundos, ETag. `app/core/views.py:538-595` |

**Identificador atual.** O `id` autoincremental do IndexedDB fica no aparelho. O servidor não o recebe. A deduplicação usa colaborador, tipo e janela temporal, seguida da chave única colaborador/timestamp. `app/static/pwa.js:54,140-162`, `app/api/views_core.py:532-548`, `app/ponto/registro_batida.py:188-205`, `app/ponto/models.py:111`.

### 3. IDENTIDADE NA FILA — proposta

- Gravar o identificador opaco e estável da origem autenticada, assinado pelo servidor, mais UUID do toque, instante original, gap, tipo, foto opcional e GPS. Reaproveitar a store existente. `app/static/pwa.js:50-58,107-124`, `app/docs/PROMPTS.md:1876`.
- O servidor confere assinatura e correspondência com o colaborador autenticado antes de qualquer dedup ou escrita. A identidade continua válida após novo login da mesma pessoa. Acrescentar a conferência aos dois kernels. `app/api/views_core.py:392-395`, `app/api/views.py:413`.
- A pendência de A permanece quando B entra. B recebe aviso genérico de pendência de outra conta, sem acesso à foto, hora ou identidade de A. `app/static/pwa.js:126-155`, `app/docs/BACKLOG.md:2125`.
- Marca antiga sem dono fica retida para identificação comprovada. A sessão atual jamais preenche o dono retroativamente. `app/static/pwa.js:113-119`, `app/docs/PROMPTS.md:1876`.
- Se A nunca voltar, a marca permanece retida e a situação fica visível. A autoridade para encerrar esse caso exige a pergunta de lei 1. `app/docs/BACKLOG.md:2125`, `CLAUDE.md:124-125`.
- Persistência absoluta contra limpeza do navegador ou descarte pelo iOS é [nao verificado]. O pedido de armazenamento durável atual é best-effort. `app/static/pwa.js:420-430`.

### 4. CASCA SEM REDE

- Guardar documento neutro, JS, CSS e dependências locais necessárias ao toque. Dados do posto, histórico, nome e HTML autenticado vêm da rede ou ficam ausentes. `app/docs/PROMPTS.md:1876`, `app/static/sw.js:1-8`.
- Instalar a casca neutra previamente. Usar nos fallbacks das navegações `/`, `/ponto/bater-v2/` e `/ponto/bater/`, preservando o botão e os endereços das telas. `app/static/sw.js:45-79`, `app/ponto/urls.py:12-13`.
- Eliminar a recarga destrutiva sem rede nos três gatilhos: cinco minutos, `pageshow` e `controllerchange`. `app/templates/ponto/bater_ponto_v2.html:368-373`, `app/static/pwa.js:32-45,418`.
- O achado documentado de 12/11 foi C1: a navegação retorna antes de guardar o documento. Já existia antes da v6. `app/docs/RELATO-ARQUIVO.md:46621`.
- `redirected=true` integra os casos investigados no iPhone. Sua responsabilidade específica pelo travamento é [nao verificado]. `app/docs/PROMPTS.md:2148`.
- RED com navegação redirecionada e sessão expirada. Servir o fallback neutro como resposta própria, impedindo o armazenamento de resposta pessoal ou redirecionada. `app/static/sw.js:45-79`.
- Usar a chave versionada `juliani-<build>`, incluindo os novos recursos em `STATIC_CACHE` e `GOVERNADOS_PELO_SW`. Eliminar as cópias legadas de HTML e testar a migração. `app/static/sw.js:1-24`, `app/core/views.py:542-575`, `app/core/tests/test_sw_casca_versao.py:43-44`.

### 5. DESFECHO — contrato proposto

Persistir o toque confirmado antes do primeiro envio, preservando o UUID e o instante em todos os retries. Só anunciar registro local após sucesso da transação IndexedDB. `app/static/pwa.js:107-124`, `CLAUDE.md:124-125`.

| Resposta | Destino da marca | Frase proposta |
|---|---|---|
| 200 `ok`, recibo correspondente | Sai | Registro confirmado. |
| 200 `ja_registrada`, recibo correspondente | Sai | Este registro já foi confirmado. |
| 200 `ignorada_intervalo` | Fica, requer revisão | Este toque não foi registrado. Aguarda revisão. |
| 400 | Fica, com motivo | Batida guardada. O servidor recusou o envio. |
| 401 | Fica | Entre novamente na sua conta para enviar. |
| 403 | Fica | Batida guardada. Envio recusado. |
| 409 | Fica | Batida guardada. Aguarda identificação ou revisão. |
| 5xx | Fica | Batida guardada. Tentaremos enviar novamente. |
| Tempo esgotado | Fica | Batida guardada. Confirmação pendente. |
| JSON inválido, redirect ou resposta inesperada | Fica | Batida guardada. Confirmação pendente. |

Fundamento da matriz: `app/static/pwa.js:158-179`, `app/api/views_core.py:404-426,539-548,678-690,805-816`, `app/templates/ponto/bater_ponto_v2.html:192-205`, `app/docs/BACKLOG.md:2677`.

**Idempotência.** Proposta de recibo persistente com chave única `(colaborador, UUID do toque)`, associado à batida efetivamente registrada ou reutilizada. Conferência anterior à deduplicação temporal e à autoridade de tipo, sob transação serializada. O recibo e a escrita da batida precisam sobreviver juntos à perda da resposta. `app/api/views_core.py:511-605`, `app/ponto/registro_batida.py:171-235`.

O recibo também cobre uma batida reutilizada pela deduplicação existente. Isso evita reapuração de um mesmo pedido em outro dia. Nenhum modelo de recibo dessa espécie foi identificado na cópia. `app/ponto/models.py:12-111`, `app/ponto/services/resposta_batida.py` [nao verificado].

### 6. CHAVE QUE DESLIGA

- Proposta de chave em settings, seguindo o mecanismo existente de configuração. `app/config/settings/base.py:160-167`.
- `service_worker` incorpora seu estado à versão servida. O SW desativa a nova navegação offline. A página conserva sincronização, recibos, conferência de autoria e IndexedDB. `app/core/views.py:551-595`.
- Ensaiar ligado → desligado → ligado, com pendências em cada passagem e confirmação posterior pelo dono. `app/static/pwa.js:107-179`, `app/docs/RELATO-ARQUIVO.md:46629`.
- Uma mudança no servidor só chega ao aparelho isolado quando ele reconectar. `app/static/pwa.js:17-26`.

### 7. TESTE SEM REDE — risco maior [nao verificado]

**Dá para construir a prova na pista, pela arquitetura da cópia. A execução efetiva na pista é [nao verificado].**

- A imagem declara Node e Chromium. A pista executa a suíte Django dentro do contêiner ligado à `pista_net`. `app/Dockerfile:21-33`, `bin/pista_roda.sh:83-91`.
- Já existe HTTP local real com porta efêmera em `127.0.0.1`, usando `NavegadorComPortas`. O teste encaminha as requisições ao Django. `app/core/tests/navegador_com_portas.py:97-116,141-147`.
- O instrumento atual injeta `SEM_SERVICE_WORKER`, desativando justamente o recurso em questão. O teste de fallback roda o SW real em Node com rede e cache simulados. `app/core/tests/navegador_com_portas.py:124-129`, `app/core/tests/test_smoke_chromium.py:60`, `app/core/tests/test_sw_offline_fallback.py:11-14,33-44`.
- Adaptar o instrumento para permitir SW ativo, sessão real do navegador e atendimento HTTP pela porta de teste. O helper atual omite o cabeçalho Cookie do navegador. `app/core/tests/navegador_com_portas.py:101-105,124-147`.
- Cortar as conexões HTTP da origem de teste sem simular a resposta do SW. Esperar `controller` ativo, tocar, recarregar, verificar IndexedDB, restaurar rede e contar batidas no banco de teste. Reutilizar o driver Chromium. `app/core/tests/smoke_feriado_chromium.js:338-367`, `app/core/tests/navegador_com_portas.py:46-77`.
- Prova inicial obrigatória: clique morto e recarga branca reproduzidos no Chromium. Aceite final adicional em iPhone, modo avião, nas duas cascas, pois Chromium não comprova comportamento Safari. `app/docs/RELATO-ARQUIVO.md:46621`, `app/docs/LEIS.md:101`.
- Não há necessidade demonstrada de publicar porta externa nem mudar a infraestrutura da pista. A permissão efetiva de abrir socket no executor remoto é [nao verificado]. `bin/pista_roda.sh:83-91`, `app/core/tests/navegador_com_portas.py:141`.

### 8. MATRIZ RED — antes da cura

| RED | Resposta exigida | Testemunha |
|---|---|---|
| R01 — Marca sem rede | Permanece atribuída à origem | `app/static/pwa.js:113-119` |
| R02 — HTTP 400 | Permanece com motivo visível | `app/static/pwa.js:166-175` |
| R03 — HTTP 500 antes da escrita | Permanece e reenvia | `app/templates/ponto/bater_ponto_v2.html:397-400` |
| R04 — Câmera negada, ausente ou sem resposta | Marca guardada, foto ausente | `app/api/views_core.py:436-452` |
| R05 — A sai, B entra | Nenhuma escrita para B | `app/api/views_core.py:392-395` |
| R06 — Pendência antiga sem dono | Retida, sem atribuição automática | `app/static/pwa.js:113-119` |
| R07 — Duplo envio concorrente | Uma batida e o mesmo recibo | `app/ponto/models.py:111` |
| R08 — 500 depois da escrita | Retry devolve recibo sem nova batida | `app/ponto/registro_batida.py:188-205` |
| R09 — Virada do dia | Instante do toque e jornada correspondente | `app/api/views_core.py:552-557` |
| R10 — Relógio errado | Guardar original e aplicar autoridade de hora com trilha | `app/api/hora_do_aparelho.py:124-154` |
| R11 — 200 ignorada | Marca retida e desfecho explícito | `app/api/views_core.py:678-690` |
| R12 — Clique offline e reload | Documento neutro utilizável | `app/static/sw.js:45-51` |
| R13 — Cache pessoal legado | Nenhum HTML de A apresentado a B | `app/static/sw.js:67-79` |
| R14 — Volta atrás | Casca desligada, fila preservada, autoria protegida | `app/docs/RELATO-ARQUIVO.md:46629` |
| R15 — 401/403/409, timeout e resposta torta | Pendência conservada, estado explícito | `app/static/pwa.js:158-179` |
| R16 — Versão antiga reconecta | Pendência legada protegida e atualização recebida | `app/static/pwa.js:17-26,158-175` |

### 9. TRÊS FATIAS — estimativa proposta

| Fatia | Arquivos previstos | Produto/teste/volta | Prova independente | [nao verificado]
|---|---|---:|---|
| F1 identidade e RED real | `app/static/pwa.js`, `app/api/views{,_core}.py`, porta `app/ponto/registro_batida.py`, modelo/recibo e migration, helper de navegador e testes | 160/230/1 | Autoria, legado, retry concorrente e RED da navegação |
| F2 casca | `app/static/sw.js`, `app/core/views.py`, estático neutro, v2, dashboards e testes de versão/fallback | 200/220/1 | Abrir offline, reload, privacidade, atualização e desligamento |
| F3 desfecho e câmera | `app/static/pwa.js`, três templates de ponto, testes de API e navegador | 140/200/1 | Matriz HTTP, ausência de câmera e confirmação após reconexão |
| **Total** | | **500/650/3** | **Pouso conjunto** | [nao verificado]

Estimativa baseada nos pontos de intervenção. Contagem real após implementação [nao verificado]. `app/docs/BACKLOG.md:2835`, anexo x_2.

- **MÃO ÚNICA:** F1, pela migration, modelo e porta de escrita, além da dependência entre os kernels. `.claude/skills/codex-e-agentes/SKILL.md:24-29`, `CLAUDE.md:124-125`.
- Fora do teto ficam novos painéis administrativos, associação presumida de pendências antigas, alterações no motor, aplicativo e política de deduplicação temporal existente. `app/docs/BACKLOG.md:2835`, anexo x_3, item 5.
- Se exceder o teto, preservar os quatro furos, autoria, casca e prova real. Solicitar novo corte para o excedente. `app/docs/BACKLOG.md:2835`, anexo x_2.

### 10. PASSO DE SUBIDA

- Preparar schema e proteção de autoria compatíveis com a versão anterior. Uma fila antiga recusada precisa receber 409, pois versões antigas apagam ao receber 400 ou 2xx. `app/static/pwa.js:158-179`.
- Publicar templates e estáticos, executar `collectstatic`, conferir a versão servida e então fazer HUP gracioso, pela sequência existente. `bin/deploy.sh:248-268,303-338`.
- O novo build chega pelo update inicial, foco, reconexão ou intervalo de quinze minutos. `app/static/pwa.js:14-26`, `app/core/views.py:551-595`.
- A página antiga pode continuar mostrando apenas “Sincronizando...” ou erro. Seu JS já carregado não ganha retroativamente as garantias da nova fila. Esta lacuna de transição exige a pergunta de lei 2. `app/static/pwa.js:158-201`, `app/templates/ponto/bater_ponto_v2.html:397-400`.

### 11. ARQUIVOS EM COMUM

- **Contas e setores:** cascas, sessão e instrumento HTTP de teste. Coordenar principalmente `app/templates/base.html`, `app/templates/base_app.html`, `app/core/tests/navegador_com_portas.py`. O uso desse helper pelas contas está comprovado. `app/core/tests/test_smoke_contas_setores.py:12,133`, `app/docs/BACKLOG.md:2957`.
- **Senha e login:** `app/core/views.py` contém login/logout e serviço do SW. A outra obra tem construção pendente de aval no registro da cópia. `app/core/views.py:49,85,578`, `app/docs/BACKLOG.md:2958`.
- **Uniformes:** arquivos em comum e estado da obra [nao verificado].
- **Gestão de campo:** a cobertura planejada usa o instante da batida. A sobreposição potencial está nos kernels e na porta de registro. Diff da obra viva [nao verificado]. `app/docs/BACKLOG.md:3063`, `app/api/views_core.py:662-675`.

### 12. LEIS HERDADAS E PERGUNTAS DE LEI

- L-030: batida de chão sempre admitida, escritor único, nenhuma fabricação. `CLAUDE.md:124-125`, `app/docs/LEIS.md:78`.
- UTC no banco, UTC-3 na apresentação. `CLAUDE.md:127`, `app/docs/LEIS.md:109`.
- RED primeiro, prova adversarial e classe A para o front que grava. `CLAUDE.md:22`, `app/docs/CORTES.md:788-790`.
- Smoke de clique nas duas cascas, incluindo iPhone em modo avião para esta obra. `app/docs/LEIS.md:101`, `app/docs/BACKLOG.md:2125`.
- Casca neutra e identidade na mesma obra. `app/docs/PROMPTS.md:1876`.
- Prova HTTP somente com dados de ensaio. `app/docs/LEIS.md:106`, `app/ponto/registro_batida.py:480-493`.
- Preservar o botão e a pergunta da batida repetida. `app/docs/LEIS.md:745`, `app/docs/PROMPTS.md:4388`, anexo x_3.

**Perguntas de lei**

1. Quem pode reconhecer a autoria e dar desfecho definitivo à pendência sem dono comprovado, inclusive quando a conta de origem nunca mais entra naquele aparelho? A L-030 exige preservar o fato e o contrato determina retenção, mas não define autoridade nem prova suficiente para esse ato. `app/docs/LEIS.md:78`, `app/docs/PROMPTS.md:1876`.
2. Na transição, qual desfecho é autorizado para o toque de uma página antiga, ainda aberta, sem prova de autoria, diante de sessão trocada? A retenção por 409 protege a fila legada, mas a página v2 antiga descarta o toque imediato diante de falha HTTP. A L-030 e a exigência de autoria não definem esse caso. `app/docs/LEIS.md:78`, `app/templates/ponto/bater_ponto_v2.html:391-400`, `app/static/pwa.js:158-179`.

O anexo x_4 não veio separado no dado fornecido. A causa C1 e a reversão foram conferidas pelo registro escrito da cópia. A reprodução específica no iPhone permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46621,46629`.

PERGUNTAS DE LEI: 2

_8623 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
