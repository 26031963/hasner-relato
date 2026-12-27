# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 07:51** · publicado em **27/12/2026 07:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 07:51 · sessao d1413df81a67 · - · - · origem=Ronald (tmux)

### Interface atual

- Página única com aviso estável, barra, três quadros e os controladores instalados uma vez. Os quadros são Supervisores, Postos do supervisor escolhido e Postos. (`app/templates/core/painel_campo.html:6-30`, `app/templates/core/partials/_supervisores_quadros.html:21-87`)
- Nome escolhe supervisor, última atividade abre o dia a dia, conta exige confirmação e Excluir na linha manda postos para Sem supervisor. (`app/templates/core/partials/_supervisores_linha.html:2-16`, `app/templates/core/partials/_supervisores_script.html:369-407`)
- A página guarda lado, praça, Com gente, marcações e expansões. Refaz os postos preservando foco, restringe marcações ao universo visível e agrega a equipe de cada praça. (`app/templates/core/partials/_supervisores_script.html:8-105`)
- O aviso preserva Desfazer e distingue recusa, resultado incerto e gravação concluída cuja releitura falhou. Excluir usa o universo integral de postos, inclusive quando existe filtro. (`app/templates/core/partials/_supervisores_script.html:140-218,342-359`)
- O arrastar aceita atualmente linha, quadro escolhido e retorno a Postos. (`app/templates/core/partials/_supervisores_script.html:442-492`)
- A gaveta comum invalida abertura anterior por número de geração, conserva largura limitada à janela e trata Esc. A troca de dia atual substitui seu corpo inteiro. (`app/templates/core/_drawer_generico.html:4,12-55,88-101`, `app/templates/core/partials/_painel_campo_dia.html:8-12`)

### Decisões propostas

- Extrair os moldes de posto e praça para um partial compartilhado, reutilizar renderização de listas e soma dos dados de equipe já lidos. F2 deverá preservar as duas partições da página independentemente da gaveta. (`app/templates/core/partials/_supervisores_quadros.html:80-87`, `app/templates/core/partials/_supervisores_script.html:20-105`)
- Na gaveta, aplicar estado por supervisor e geração. Na gravação, conservar fotografia PK/dono, refazer as duas leituras e devolver o foco ao aviso. No 409, retirar apenas as marcas dos postos inativos ou cujo dono mudou. Trocar dia deve substituir somente a seção correspondente. (`app/templates/core/partials/_supervisores_script.html:140-218,342-359`, `app/templates/core/_drawer_generico.html:12-55`, `app/templates/core/partials/_painel_campo_dia.html:3-35`)
- A volta do posto exige contexto opcional, com botão restaurado nos caminhos que substituem o corpo após gravação, recusa ou Desfazer. Voltar precisa descarregar a atualização pendente da página sem depender do evento de fechamento. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:23-29,141-237,240-265`)
- O nome do posto continua condicionado às duas permissões da gaveta. (`app/core/tests/test_painel_campo_postos.py:189-197`)

### Censo L-111

Saem estado `escolhido`, `escolhida`, `escolher`, partição `dele`, título e controles do quadro extinto, destino da página, CSS `tr.escolhido` e caminhos do arrastar destinados aos quadros extintos. Seus consumidores estão restritos ao template, seu script e aos testes da tela. (`app/templates/core/partials/_supervisores_quadros.html:16,54-62`, `app/templates/core/partials/_supervisores_script.html:8-62,108-136,223-258,369-407,452-466`, `app/core/tests/test_smoke_supervisao_campo.py:67-68,193-245,273-379,689,723-724,989-1052,1090-1098,1205`)

Permanecem busca de pessoas e `_supervisores_pessoas.html`, pois atendem + Supervisor. Permanecem o CSS `solta-aqui`, moldes, diálogo, lista de supervisores e script da gaveta cadastral. (`app/templates/core/partials/_supervisores_quadros.html:15,29-45`, `app/core/views_supervisao_campo.py:153`, `app/templates/core/partials/_supervisores_script.html:325-337,469-492`, `app/templates/colaboradores/partials/painel_posto.html:10-12`, `app/templates/colaboradores/postos.html:61`)

O ramo `data-tabela-postos="refaz"` já está ausente. O ramo atual que verifica `data-tabela-postos` tem consumidor cadastral e a alternativa emite o evento consumido pela Gestão de campo. (`app/templates/colaboradores/partials/_gaveta_posto_script.html:240-265`, `app/templates/colaboradores/partials/_postos_tabela.html:12-14`, `app/templates/core/partials/_supervisores_script.html:494-503`)

### Estimativas

Tamanho final [nao verificado].

| Arquivo | Adições/remoções propostas |
|---|---:|
| `app/templates/core/painel_campo.html:11-22` | +5/−2 |
| `app/templates/core/partials/_supervisores_quadros.html:16-87` | +14/−29 |
| `app/templates/core/partials/_supervisores_linha.html:2-3` | +2/−2 |
| Novo `_supervisores_moldes_postos.html`, extraído de `_supervisores_quadros.html:80-87` | +8 |
| Novo `_supervisor_gaveta.html`, apoiado em `_supervisores_quadros.html:54-87` | +45 a 65 |
| `app/templates/core/partials/_painel_campo_dia.html:3-14` | +5/−2 |
| `app/templates/core/partials/_supervisores_script.html:8-520` | +230 a 270/−100 a 140 |
| `app/templates/colaboradores/partials/_gaveta_posto_script.html:23-29,141-265` | +20 a 35/−3 a 8 |
| `app/core/tests/test_smoke_supervisao_campo.py:539-1286` | +220/−180 a 220 |
| `app/core/tests/test_smoke_painel_campo.py:103-109` | +10/−6 |
| `app/core/tests/test_smoke_gaveta_do_posto.py:100-101,227-276` | +15/−4 |
| `app/core/tests/test_painel_campo_postos.py:189-239` | +10/−4 |

O teste Chromium existente executa HTML e JavaScript reais com respostas provenientes das views e verifica a sequência de pedidos. A prova literal apenas com mouse e apenas com teclado exige atenção adicional, pois hoje os roteiros usam `.click()` e eventos sintéticos. O driver CDP existente pode receber uma extensão optativa ou os percursos podem ser executados em navegador real pelo construtor. (`app/core/tests/test_smoke_supervisao_campo.py:466-525,807-839,979-1052`, `app/core/tests/test_smoke_chromium.py:131-182`)

O teste de ponto usa a página apenas como casca, portanto há caminho para preservá-lo sem alteração. (`app/ponto/tests/test_o10d_troca_no_navegador.py:235`)

## 27/12 07:50 · sessao f2a98c6e61cb · - · - · origem=Ronald (tmux)

**Provas e consumidores**

- Os dois testes obrigatórios já leem `str` e `Paragraph` com `getPlainText`, identificando a tabela pelo cabeçalho. Podem permanecer intactos. `app/folha/tests/test_retrato_pdf_pacote.py:102-119,175-181`, `app/folha/tests/test_retrato_por_que_por_dia.py:157-162,278-294`.
- Há dois testes adicionais que exigem adaptação da leitura para `Paragraph`, conservando as comparações exatas de nomes, recortes e quantidades. `app/folha/tests/test_retrato_pdf.py:382-400`, `app/folha/tests/test_gestao_folha.py:719-744`.
- A célula Depende de permanece texto simples, inclusive pelo contrato já testado com dois donos. `app/folha/tests/test_retrato_porta_pelo_motivo.py:445-467`.
- A base já tem consumidores de PDF real com `pdfplumber` e inspeção de caracteres, permitindo prova dimensional sem instalar pacote. `app/requirements.txt:22-23`, `app/ponto/tests/test_glifo_saida.py:70-73`.
- Para medir o desenho, instrumentar as chamadas reais de desenho da célula e registrar a caixa interna fornecida ao renderizador, associando cada trecho desenhado à sua célula de origem. Comparar os limites reais dos caracteres com a caixa interna, em ambas as passagens auditáveis. As APIs de instrumentação específicas precisam de confirmação na versão instalada. [nao verificado]
- É necessário também provar integridade textual, particularmente em férias e HE, cujos cortes atuais podem ocultar o defeito dimensional. `app/relatorios/services.py:343-356`, `app/ponto/views.py:858-872`.

**Caso de origem**

Usar `SOMBRA_ARVORE=<copia>/app bin/sombra.sh --rodar <script.py>`, pela porta que obtém a trava, seleciona o banco sombra e executa no tenant `juliani`. `bin/sombra.sh:182-193,612-628`. O banco e host estão fixados e o e-mail desativado. `app/config/settings/sombra.py:47-60`.

Criar o request para `folha.views_retrato.retrato_pdf`, com ator autorizado, empresa, mês, ano e `f=entram`. Identificar o posto no resultado de `_recorte_da_barra`, usando o posto efetivo que `_cadastro` entrega. Selecionar o maior nome de posto desse mesmo grupo quando necessário. Gerar o papel pela função real. `app/folha/views_retrato.py:96-123,132-255,375-519`, `app/folha/retrato_folha.py:704-708,716-742`.

A competência concreta e a presença do posto são [nao verificado].

Converter os bytes pela biblioteca `pdfplumber`, declarada com Pillow no projeto. A operação sugerida é `page.to_image(resolution=150).save(...)`, cuja execução no ambiente permanece [nao verificado]. `app/requirements.txt:20-23`.

Conservar a máscara `COLABORADOR %05d`; posto e empresa são estabelecimentos/PJ isentos. Conferir também o username do emissor antes de publicar a imagem, pois o rodapé o imprime e outros usuários da sombra conservam seu username. `bin/sombra_mascara.py:65-78`, `bin/sombra_regras_pessoais.py:191-198`, `app/relatorios/pdf_base.py:151-156`, `CLAUDE.md:159`.

**Riscos**

- A emissão cria novo registro com SHA-256 da primeira passagem e imprime o hash na segunda. O hash é único e o histórico usa seu prefixo no nome do arquivo. `app/relatorios/pdf_base.py:159-186`, `app/relatorios/models.py:33-37`, `app/relatorios/views.py:1017-1019`.
- A porta pública consulta o hash inteiro ou seu prefixo. `app/chamados/views.py:1290-1327`.
- Conservar os selos de férias, HE, histórico e retrato, inclusive contagem, filtros, competência, carimbos, IDs e registro. `app/relatorios/test_pdf_ferias.py:21-31`, `app/ponto/tests/test_tela_gestao_he_filtros.py:273-304`, `app/ponto/tests/test_k8_tela_abre_na_competencia.py:141-148`, `app/ponto/tests/test_tela_gestao_he.py:132-159`, `app/relatorios/tests_pdf_chamados.py:45-94`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:64-69,83,97`, `app/folha/tests/test_retrato_pdf.py:93-169`.
- Envio automático dos cinco PDFs por e-mail e consumidores externos [nao verificado]. 

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste, banco ou emissão foi executado. [nao verificado]

## 27/12 07:50 · sessao 593c2e44f8e8 · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs e mutantes | onde: app/core/tests/test_selo_smoke_processo.py:2553

## Decisões entregues

- **E-1** — O122 mantém o nó pendente até `registra`, preservando a recarga, pedidos inesperados e a espera de 50 ms. `app/escala/tests/test_o122_etapa2_clique.py:31,61,115,128`.
- **E-2** — Folga publica um JSON após a última etapa agendada e preserva as assinaturas de `clica` e `repete`. `app/escala/tests/test_smoke_clique_folga_calendario.py:53,97,210,232`.
- **E-3** — Wizard aguarda o preview inicial e, nos gestos que geram outro preview, o envio subsequente do HTMX. `app/escala/tests/test_smoke_clique_wizard_preview.py:58,66,71`.
- **E-4** — Observação de 500 ms nos cenários de ausência de envio e zero nos demais. `app/escala/tests/test_o122_etapa2_clique.py:187`, `app/escala/tests/test_smoke_clique_folga_calendario.py:215`, `app/escala/tests/test_smoke_clique_wizard_preview.py:132`.
- **E-5** — O selo resolve a chamada ao helper e o executável do comando, incluindo atribuições e apelidos. `app/core/tests/test_selo_smoke_processo.py:472,479,1362`.
- **E-6** — A acusação orienta o uso de `abre_por_veredito`. `app/core/tests/test_selo_smoke_processo.py:2556`.
- **E-7** — O limite da fiscalização de JavaScript está documentado. `app/core/tests/test_selo_smoke_processo.py:2`.

## Composição do resultado da folga

| Campo | Conteúdo |
|---|---|
| `post` | POST serializado ou marcador de ausência |
| `modal` | Primeiro modal, incluindo texto, linhas e botões, ou `null` |
| `modal2` | Texto do segundo modal ou `null` |
| `visiveis` | Lista dos tamanhos das grades visíveis |

A composição ocorre em `app/escala/tests/test_smoke_clique_folga_calendario.py:53` e a conversão para a tupla original em `:219`.

## REDs

| RED | Motivo esperado na BASE |
|---|---|
| R1 | O helper admite o comando próprio com `--dump-dom`. A nova asserção exige acusação na linha 3. `app/core/tests/test_selo_smoke_processo.py:2558`. |
| R2 | A BASE admite as quatro variantes. O teste exige acusações nas linhas 4, 6, 7 e 8. `app/core/tests/test_selo_smoke_processo.py:2566`. |
| R3 | Contraprovas esperadas verdes para driver, dublês e Node sem navegador. `app/core/tests/test_selo_smoke_processo.py:2579`. |
| R4 | O censo novo da cópia devolveu `[]`. `app/core/tests/test_selo_smoke_processo.py:1584`. |

A leitura AST de cada fonte antiga pelo selo novo produziu estas acusações:

- `app/escala/tests/test_o122_etapa2_clique.py:183` (BASE).
- `app/escala/tests/test_smoke_clique_folga_calendario.py:197` (BASE).
- `app/escala/tests/test_smoke_clique_wizard_preview.py:114` (BASE).

O teste adicional da folga exige a captura do envio tardio dentro da observação e a medição do segundo modal. Na BASE, o orçamento virtual permite capturar também o envio posterior à janela, contrariando a asserção. `app/escala/tests/test_smoke_clique_folga_calendario.py:408-421` [nao verificado].

## Mutantes para o Code

**M1 — Selo fiscaliza somente `--dump-dom`.** `app/core/tests/test_selo_smoke_processo.py:1366`.

Antes

```python
if _chromium_proprio(comando, escopos, exportacoes):
```

Depois

```python
if _chromium_proprio(comando, escopos, exportacoes) and any(
    isinstance(no, ast.Constant) and no.value == '--dump-dom'
    for no in ast.walk(_destino_do_comando(comando, escopos)[0])
):
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M2 — Ignora comando em variável.** `app/core/tests/test_selo_smoke_processo.py:480`.

Antes

```python
comando, escopos = _destino_do_comando(comando, escopos)
```

Depois

```python
comando = comando
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M3 — Ignora apelidos do helper.** `app/core/tests/test_selo_smoke_processo.py:1362`.

Antes

```python
if PORTA_CHROMIUM in _origens(api, exportacoes):
```

Depois

```python
if PORTA_CHROMIUM in _origens(api, exportacoes) and isinstance(chamada.func, ast.Name) and chamada.func.id == 'executa_com_prazo':
```

Teste esperado — `test_acusa_chromium_sem_dump_por_variavel_e_apelido`, linha 2566. [nao verificado]

**M4 — Folga encerra no primeiro envio.** `app/escala/tests/test_smoke_clique_folga_calendario.py:66`.

Antes

```javascript
if (!v.hasAttribute('data-smoke-pendente')) fim();
```

Depois

```javascript
fim();
```

Teste esperado — `test_MORDE_sonda_observa_post_tardio_apos_segundo_modal`, linha 408. [nao verificado]

**M5 — Wizard encerra no envio inicial.** `app/escala/tests/test_smoke_clique_wizard_preview.py:64`.

Antes

```javascript
if (e.target.id !== 'wizard-preview') return;
```

Depois

```javascript
if (e.target.id !== 'wizard-preview') return;
v.removeAttribute('data-smoke-pendente');
```

Teste esperado — `test_o_clique_na_folga_de_quarta_posta_o_preview_com_a_folga`, linha 192. [nao verificado]

**M6 — O122 publica antes da recarga.** `app/escala/tests/test_o122_etapa2_clique.py:120`.

Antes

```javascript
location.reload();
```

Depois

```javascript
registra({antes: JSON.parse(window.name)});
setTimeout(() => location.reload(), 1000);
```

Teste esperado — `test_recarregar_reabre_o_grupo_guardado`, linha 219. [nao verificado]

**M7 — Observação da ausência vira zero.** `app/escala/tests/test_smoke_clique_folga_calendario.py:215`.

Antes

```python
observacao_ms=500 if resposta == NAO or depois or preenche == PREENCHE_SEM_NOME else 0)
```

Depois

```python
observacao_ms=0)
```

Teste esperado — `test_MORDE_sonda_observa_post_tardio_apos_segundo_modal`, linha 408. [nao verificado]

## Conferência

| Arquivo | Inserções | Remoções |
|---|---:|---:|
| `test_selo_smoke_processo.py` | 71 | 4 |
| `test_o122_etapa2_clique.py` | 12 | 12 |
| `test_smoke_clique_folga_calendario.py` | 56 | 46 |
| `test_smoke_clique_wizard_preview.py` | 37 | 22 |
| **Total** | **176** | **84** |

**260 linhas de diff**, dentro do teto. Os quatro arquivos passaram pela leitura AST e `git diff --check`.

Suíte, navegador, execução dos REDs e queda dos sete mutantes permanecem [nao verificado]. A certificação cabe ao Code e ao Opus verificador. [nao verificado]

LEI-AKITA: padrao=Single Source of Truth | porta comum em `app/core/tests/test_smoke_chromium.py:144`

## 27/12 07:50 · sessao b32b41eb8336 · - · - · origem=Ronald (tmux)

**Leitura das regras sem divergência nova.** O corte F2 autoriza a nova gaveta, a eventual rota exclusivamente de leitura e a remoção dos ramos órfãos. O contrato deve preservar os escritores, o juiz das contas e a permissão existente. `CLAUDE.md:11-36`, `app/docs/CORTES.md:2217-2218`, anexo x_1.

- Entrada aprovada pelo pedido explícito de produto. A dimensão fornecida é 216 postos, 211 sem supervisor. Contas livres por perfil [nao verificado]. `CLAUDE.md:255-289`, `app/docs/BACKLOG.md:3060`.
- Um pouso e duas voltas somadas. Blocos de aproximadamente 500 linhas são recortes cumulativos, cada qual com volta intermediária. A inteira certifica a árvore que pousará. `CLAUDE.md:151-154,277-285`, `.claude/skills/raias-e-pouso/SKILL.md:40-49`.
- Remover ramos órfãos, com lápide, testes exclusivos e pendente correspondente. Se houver exclusão integral de arquivo produtivo, aplicar a PARADA 2 e conferir a classificação de mão única. `app/docs/LEIS.md:139`, `.claude/skills/cura-e-selos/SKILL.md:14,25`, `CLAUDE.md:193-196`, `bin/mao_unica.py:225,254-286`.
- Teste de ponto usa a página apenas como casca do teste de troca. Preservá-lo e executar como regressão. `app/ponto/tests/test_o10d_troca_no_navegador.py:232-263`.
- Registrar F2 após a mãe, com ID próprio no BACKLOG, brief e rito de construção. `app/docs/BACKLOG.md:3063`, `.claude/skills/fila-e-dossie/SKILL.md:16-34`.

**Cruzamento de arquivos**

| Obra | Cruzamento |
|---|---|
| LISTA | `app/templates/core/painel_campo.html`, largura já emendada. `app/docs/CORTES.md:2445-2449`. Leitura de `app/colaboradores/services/estrutura.py:148`. Gaveta via `app/templates/chamados/partials/_js_resolver.html:122,496` e cascas `app/templates/base.html:416`, `app/templates/base_app.html:154`. |
| GAVETA-CARREGA-UMA-VEZ-SO | Contrato [nao verificado]. O componente compartilhado a preservar é `app/templates/core/_drawer_generico.html`. Teste existente de atraso em `app/core/tests/test_smoke_drawer_resposta_atrasada.py:145-163`. |
| PILHA | Conflito anterior da mãe em `app/colaboradores/services/estrutura.py`, documentado em `app/docs/RELATO.md:24301`. F2 deve consumir os serviços sem editar seus escritores. Ordem `app/docs/CORTES.md:2216,2218`. |
| ESCOPO-POR-BASE | Compartilha dados de supervisão e políticas em `app/colaboradores/mixins.py:193-253,315-344`. Contrato prevê mudanças em portas de escala e IA. `app/docs/CORTES.md:2374-2386,2416`. |

Os quatro briefs não estão disponíveis na cópia [nao verificado]. Os cruzamentos definitivos de escrita devem ser conferidos com a lista fechada de cada obra antes de abrir construtor. `.claude/skills/raias-e-pouso/SKILL.md:33-40`.

**Perguntas de lei: 0.** As decisões de foco, identidade da abertura, preservação da marcação e reutilização da gaveta cabem no encaixe técnico. `.claude/skills/paradas-e-avais/SKILL.md:41-47`. A liberação da gestão pelo celular continua registrada para depois. `app/docs/BACKLOG.md:3061`.

## 27/12 07:50 · sessao 1b9637484ea4 · - · - · origem=Ronald (tmux)

Censo concluído: 14 arquivos de produção com 27 instâncias de `Table`. As tabelas fora da fatia, suas dimensões, portas, fontes, cortes, comportamento e referências foram encaminhadas ao agente principal.

A rota antiga de propostas LIMBO redireciona para Cadastro × Realidade, embora seu gerador continue presente e testado. `app/escala/views.py:663-672` · `app/escala/tests/test_detector_proposta.py:143-181`

O espelho informacional possui tabelas de 280 mm em folha com 273 mm úteis nominais. Esse achado pertence ao BACKLOG. `app/relatorios/pdf_espelho.py:405,427,709-715,795-797`

A busca complementar identificou desenho manual apenas no rodapé e nos glifos de marcações do espelho. `app/relatorios/pdf_base.py:65-89` · `app/relatorios/pdf_espelho.py:81-170` · `app/folha/pdf_export.py:196`

Renderizações, contagens de produção e defaults internos da biblioteca não foram executados. [nao verificado]

## 27/12 07:49 · sessao d7a0fff6bfc8 · - · - · origem=Ronald (tmux)

Leitura concluída, sem alterações.

- A rota nova de leitura é justificável. As existentes devolvem somente o dia a dia, o PDF, destinos elegíveis ou candidatos ao cadastro. A gaveta completa precisa reutilizar `postos_com_equipe`, `supervisores` e `ultima_atividade`, com sessão, `gerir_usuarios` e `never_cache. app/core/views_supervisao_campo.py:23-153; app/core/views_painel_campo.py:106-186.
- A prévia deve reutilizar o redutor de carga extraído da soma das praças, sobre postos únicos por ID e valores de equipe fornecidos pelo servidor, excluindo os postos já pertencentes ao destinatário. A linha hoje soma equipes de cada posto. Uma pessoa ocupa somente um posto cadastral pela FK. app/templates/core/partials/_supervisores_script.html:96; app/core/views_supervisao_campo.py:69-78; app/colaboradores/models.py:322; app/colaboradores/services/gaveta_posto.py:28-36.
- A nova leitura de carga custa, por inspeção estática, aproximadamente 11–12 SELECTs, além das consultas de dia a dia e infraestrutura [nao verificado]. Os tetos existentes são 16 para a leitura da página, 18 para a gaveta do posto e 9 na fixture do histórico parcial. app/core/tests/test_supervisao_campo.py:476-516; app/core/tests/test_selo_performance.py:159; app/core/tests/test_painel_campo.py:756-773.
- Os escritores existentes preservam integralidade, trava ordenada, verificação de donos e trilha por posto alterado. Os testes comparam 3 versus 12 postos pela rota e 1 versus 60 pelo serviço, descontando trilha e savepoints. app/core/views_supervisao_campo.py:249-262; app/colaboradores/services/estrutura.py:194-318; app/core/tests/test_supervisao_campo.py:691-702; app/colaboradores/tests/test_porta_posto_supervisor.py:362-372.
- A busca de pessoas e a lista de supervisores continuam com consumidores no cadastro de supervisor e na gaveta do posto, respectivamente. app/templates/core/partials/_supervisores_quadros.html:21-43; app/templates/colaboradores/partials/painel_posto.html:10-11.

Detalhes das rotas, estimativas e testes enviados ao agente principal. Nenhum teste foi executado. [nao verificado]

## 27/12 07:49 · sessao 06475c84162f · - · - · origem=Ronald (tmux)

Censo dos cinco PDFs conferido e entregue ao agente principal, com as larguras atuais e propostas, portas, truncamentos, estilos e referências.

Achados adicionais:

- `app/folha/tests/test_retrato_pdf.py:378-388` e `app/folha/tests/test_gestao_folha.py:733-739` comparam diretamente células de texto. Precisarão extrair o conteúdo dos novos `Paragraph`, preservando integralmente suas verificações.
- `app/folha/tests/test_retrato_pdf_pacote.py:102-116` e `app/folha/tests/test_retrato_por_que_por_dia.py:157-160` já normalizam esses dois formatos. Não precisam afrouxar asserções.
- A HE não possui larguras fixas na base. Suas dimensões efetivas dependem dos dados do recorte. `app/ponto/views.py:855-872`
- Nenhuma medição em produção ou execução de testes foi realizada. [nao verificado] [nao verificado]

## 27/12 07:48 · sessao 98c10a765bcc · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: censo Codex | onde: .claude/skills/fila-e-dossie/SKILL.md:34
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | prova verde | vez verde [nao verificado]

### DIVERGENCIA

Nenhuma encontrada. O aval respeita o escopo literal e o rito de mão única. `CLAUDE.md:28-30,163-178`

**D1 resolvida.** O novo Proibido preserva expressamente o registro auditável, como exige `app/folha/tests/test_retrato_pdf.py:105`.

- Retrato, férias, HE e histórico de chamados chamam `gerar_pdf_auditavel`. `app/folha/views_retrato.py:499` · `app/relatorios/services.py:369` · `app/ponto/views.py:884` · `app/relatorios/pdf_chamados.py:169`
- A porta efetivamente grava `RegistroPDFAuditavel.objects.create`. `app/relatorios/pdf_base.py:95,164`
- Inteligência gera diretamente o documento em memória e devolve a resposta HTTP. Não grava registro PDF auditável. `app/inteligencia/views.py:549-553,640-645`

### OBSERVACAO

As 12 observações anteriores, pela mesma numeração:

1. **Reabertura — resolvida no aval.** Registrar o 0730 como SUBSTITUÍDO INTEGRALMENTE pelo 0745, preservando seu texto e conferência. Registrar o V2 pelo `CORTES.json`, fonte do CORTES.md. Reabrir a mesma linha da obra no BACKLOG, preservar o pouso histórico e atualizar PROXIMO.md, PROMPTS e DESPACHO. `app/docs/CORTES.md:3-7,935-936` · `app/docs/BACKLOG.md:2213` · `CLAUDE.md:322-327`

2. **Largura — permanece para o construtor.** A4 paisagem, 297 − 16 = 281 mm nominais. A tabela soma 264 mm. Há 17 mm de folga nominal para ampliar Depende de, atualmente com 26 mm. Usar primeiro essa folga, descontado o padding interno. Se insuficiente, redistribuir larguras. Ambas as soluções preservam posição e tamanho da letra. `app/relatorios/pdf_base.py:153-156` · `app/folha/views_retrato.py:488-491`

3. **Dois donos — resolvida no texto.** A quebra explícita por `\n` já vem do juiz. Medir o maior segmento com sua contagem, preservando texto simples, cor e vocabulário vigente. A hora segue na obra própria. `app/folha/retrato_folha.py:640-646,679-680` · `app/docs/BACKLOG.md:1713`

4. **Férias e HE — resolvida no texto.** Férias já carrega o posto por `select_related`; `.nome` elimina a empresa acrescentada por `__str__`. Preservar fontes de 7,5 e 6,5 pontos, respectivamente, cores vermelho/âmbar e negrito do TOTAL, inclusive se convertido em Paragraph. Larguras fixas são compatíveis com os testes existentes. `app/colaboradores/models.py:276-277` · `app/relatorios/services.py:314,343-365` · `app/ponto/views.py:858-872`
   - Os testes da HE cobram PDF válido, nome canônico, filtros, contagem auditada, competência e carimbos de lavratura. Nenhum desses contratos exige largura automática. `app/ponto/tests/test_tela_gestao_he_filtros.py:271-304` · `app/ponto/tests/test_tela_gestao_he.py:140-159` · `app/ponto/tests/test_k8_tela_abre_na_competencia.py:141-147`

5. **Inteligência — resolvida no texto.** As três listas entram, preservando os limites de 10, 10 e 15 registros. A tabela superior de KPIs, com 210 mm para 180 mm nominais disponíveis, fica registrada no BACKLOG. `app/inteligencia/views.py:541-553,593,614-632`

6. **Censo e Pronto — escopo resolvido.** Os cinco PDFs estão identificados sem ambiguidade:
   - Retrato, férias e Gestão de HE. `app/folha/views_retrato.py:487` · `app/relatorios/services.py:356` · `app/ponto/views.py:865`
   - Inteligência e histórico de chamados, este nas duas tabelas superiores. `app/inteligencia/views.py:577` · `app/relatorios/pdf_chamados.py:72,91`
   - Só BACKLOG: assunto, descrição e mensagens dos chamados, espelho, holerite, PDF do TXT, KPIs e demais PDFs encontrados. `app/relatorios/pdf_chamados.py:118-148` · `app/folha/pdf_export.py:219` · `app/holerite/views.py:1038`
   - Censar também os consumidores do gerador compartilhado, inclusive Gestão de Campo. `app/core/relatorio_pdf.py:86` · `app/core/views_painel_campo.py:159`

7. **Reuso — permanece.** Existem moldes de Paragraph com escape dos caracteres especiais. O padrão deve ser nomeado no dossiê e no commit, conforme a L-123. `app/relatorios/views.py:1456-1460` · `app/core/relatorio_pdf.py:80` · `app/docs/PLANO-PADROES.md:61-68`

8. **Sombra — resolvida no texto.** Nome e CPF são mascarados por PK; posto é expressamente isento como estabelecimento. A imagem atende à regra desde que também preserve a máscara no laudo, inclusive eventual identificação pessoal do emissor no rodapé. `bin/sombra_mascara.py:65-76` · `bin/sombra_regras_pessoais.py:191-194` · `app/relatorios/pdf_base.py:73-79,151` · `CLAUDE.md:159`

9. **Caso de origem e PROVA — resolvida no aval.** A substituição pelo posto mais comprido de Entram está expressamente autorizada pelo Ronald. Completar o caso no PRONTO com pessoa mascarada, competência e dia inaplicável. Repetir esse caso nas voltas exigidas. O RED dimensional, palavra sem espaços, cabeçalhos e margens internas permanecem obrigatórios. Os testes anteriores admitem Paragraph nas células. `CLAUDE.md:22-23,46-49` · `app/folha/tests/test_retrato_pdf_pacote.py:102-105,210-222` · `app/folha/tests/test_retrato_por_que_por_dia.py:279-292`

10. **Auditoria — resolvida.** A nova apresentação produz novo hash canônico na emissão e novo registro, preservando a trilha anterior. `app/relatorios/pdf_base.py:95,159-186`

11. **Dinheiro e Proibido — compatíveis.** O pedido visual preserva as autoridades, filtros, números e universo. A contagem antes/depois prova a preservação do conteúdo. POUSO-REGRAVA incide sobre mudança de conta de folha. A dispensa expressa do limiar de impacto é válida pelo corte. `CLAUDE.md:15-16,28-29,262-268` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-34` · `app/docs/LEIS-UI.md:12-24`

12. **VEZ e TETO — compatíveis.** Vaga livre, dossiê fechado, construção encadeada por arquivo comum e teto de dois retornos. Comboio somente com árvore certificada comum, sem conflito, respeitando os 30 minutos e pouso imediato pelo deploy. `bin/codex_vagas.conf:1` · `.claude/skills/fila-e-dossie/SKILL.md:16-35` · `.claude/skills/raias-e-pouso/SKILL.md:36-49` · `CLAUDE.md:277-281`
   - Refazer a cópia sobre a main exige nova certificação se a árvore já certificada mudar. Antes da certificação, basta provar integralmente a nova composição. `app/docs/CORTES.md:2519-2520` · `.claude/skills/raias-e-pouso/SKILL.md:42-45`
   - Permanecem RED, mutantes, volta do meio, verificador, inteira certificada, bateria de host e opus final. `CLAUDE.md:175-178` · `.claude/skills/suite-e-pistas/SKILL.md:18-23` · `.claude/skills/cura-e-selos/SKILL.md:38-57`

### NAO VERIFICADO

- Avais das 07:20 e 07:15 de 27/12, commit local `4c39d3590`, conteúdo efetivo da parte A e estado atual das vagas. [nao verificado]
- Presença do posto original em Entram, competência, contagens do censo, largura interna efetivamente disponível, imagem mascarada, impacto zero e resultados dos testes. [nao verificado] [nao verificado]

## 27/12 07:48 · sessao 4179410711fa · SMOKE-NAVEGADOR-NAO-FECHA · construtor · origem=Code

RESUMO: achado | proximo: verificar o teto do diff e certificar os REDs pelo Code | onde: app/core/tests/test_smoke_chromium.py:62

## Decisões

- **D-1:** `OBSERVACAO_CLIQUE_MS = 500`. O debounce de busca encontrado é de 250 ms. `app/core/tests/test_smoke_chromium.py:62`, `app/templates/core/_copiloto.html:530`.
- **D-2:** 23 sítios passaram a usar a constante.
- **D-3:** as sondas com listas de envios atualizam o resultado durante a observação. `app/pautas/tests/test_smoke_clique_pauta_lida.py:108`.
- **D-4:** leitor e observador compartilham a condição de conclusão do documento. `app/core/tests/smoke_feriado_chromium.js:75,327`.
- **D-5:** R10 exige o texto final do documento carregado. `app/core/tests/test_smoke_veredito_encerra.py:230`.
- **D-6:** cada grupo exige todos os trechos no mesmo erro. A perda da resposta exige a rota no erro de rede. `app/core/tests/test_smoke_chromium.py:190`, `app/core/tests/test_smoke_resolver_portas.py:1218`.
- **D-7:** a exceção do processo precede a conferência das respostas retidas. `app/core/tests/navegador_com_portas.py:177`.
- **D-8:** os prazos externos foram preservados. Comportamento integral e quantidade efetiva de aberturas [nao verificado].

## Censo x_3

Caminhos relativos a `app/`.

| Arquivo e linha | Observação | Motivo |
|---|---:|---|
| chamados/tests/test_smoke_clique_regularizacao_add_item.py:83 | 500 | Required e lote fechado |
| chamados/tests/test_smoke_clique_regularizacao_criar.py:76 | 500 | Motivo obrigatório |
| chamados/tests/test_smoke_clique_regularizacao_del_item.py:73 | 500 | Lote confirmado |
| core/tests/test_selo_popover_acao.py:163 | 0 | Geometria |
| core/tests/test_smoke_clique_comunicado_confirmar.py:71 | 0 | POST positivo e retorno |
| core/tests/test_smoke_clique_comunicado_criar.py:70 | 500 | Título vazio |
| core/tests/test_smoke_clique_comunicado_encerrar.py:71 | 500 | Comunicado encerrado |
| core/tests/test_smoke_clique_console_sininho.py:74 | 500 | Título vazio |
| core/tests/test_smoke_clique_criar_setor_ad.py:75 | 500 | Nome vazio |
| core/tests/test_smoke_clique_criar_usuario_ad.py:76 | 500 | Perfil proibido |
| core/tests/test_smoke_clique_excluir_feriado.py:82 | 500 | Cancelamento |
| core/tests/test_smoke_clique_feriado_form.py:74 | 500 | Base legal vazia |
| core/tests/test_smoke_clique_ficha_setor_acao.py:96 | 500 | Cancelamento |
| core/tests/test_smoke_clique_ficha_usuario_acao.py:96 | 500 | Cancelamento |
| core/tests/test_smoke_clique_grupo_criar.py:77 | 500 | Nome vazio |
| core/tests/test_smoke_clique_grupo_salvar.py:84 | 0 | POST positivo com membros |
| core/tests/test_smoke_clique_ia_perguntar.py:166 | 500 | Pergunta vazia e duplicidade |
| core/tests/test_smoke_clique_quadro_setores_api.py:88 | 500 | Setor inativo |
| core/tests/test_smoke_clique_sindicato_p5h.py:86 | 0 | Conteúdo do POST |
| core/tests/test_smoke_clique_vincular_setor_usuario.py:70 | 500 | Vínculo impedido |
| core/tests/test_smoke_retratar_1366.py:100 | 0 | Geometria e scroll |
| core/tests/test_tela_do_colab_navegador_chromium.py:29 | 500 | Submissões duplicadas |
| core/tests/test_volta_ao_contexto_chromium.py:74 | 500 | Quantidade exata de envelopes |
| pautas/tests/test_smoke_clique_pauta_cancelar.py:101 | 500 | Pauta já feita |
| pautas/tests/test_smoke_clique_pauta_escrever.py:121 | 500 | Ausência de achado |
| pautas/tests/test_smoke_clique_pauta_feita.py:105 | 500 | Ação proibida |
| pautas/tests/test_smoke_clique_pauta_lida.py:134 | 500 | Clique sem POST |
| ponto/tests/test_smoke_clique_tipo_ausencia.py:105 | 500 | Nome obrigatório |

## RED-CERTO

Quedas previstas pela leitura do código. Execução e certificação [nao verificado].

| RED | Teste | Motivo previsto da queda na BASE | [nao verificado]
|---|---|---|
| R1 | app/core/tests/test_smoke_clique_excluir_feriado.py:90 | Devolve `SEM-POST` antes do envio de 100 ms. |
| R2 | app/pautas/tests/test_smoke_clique_pauta_lida.py:145 | Devolve a lista vazia. |
| R3 | app/core/tests/test_smoke_veredito_encerra.py:230 | Devolve `NOVO` provisório. |
| R4 | app/core/tests/test_smoke_veredito_encerra.py:240 | Devolve o nó ainda pendente. |
| R5 | app/core/tests/test_smoke_chromium.py:211 | A comparação antiga não aceita o grupo de trechos. |
| R6 | app/core/tests/test_smoke_resolver_portas.py:94 | A resposta retida encobre a exceção do processo. |

## Mutantes para o Code

**1. Observação zerada — R1 e R2.** `app/core/tests/test_smoke_chromium.py:62`

```python
OBSERVACAO_CLIQUE_MS = 500
```

Mutante

```python
OBSERVACAO_CLIQUE_MS = 0
```

**2. Lista congelada — R2.** `app/pautas/tests/test_smoke_clique_pauta_lida.py:107`

```javascript
const rotulo = r.textContent;
window.__medePostados = () => termina(JSON.stringify({rotulo, postado: window.__postado}));
window.__medePostados();
```

Mutante

```javascript
termina(JSON.stringify({rotulo: r.textContent, postado: window.__postado}));
```

**3. Nó pendente ignorado — R4.** `app/core/tests/smoke_feriado_chromium.js:331`

```javascript
no.hasAttribute('data-smoke-pendente') || no.textContent === 'PENDENTE'
```

Mutante

```javascript
false
```

**4. Documento carregando ignorado — R3.** `app/core/tests/smoke_feriado_chromium.js:330`

```javascript
document.readyState !== 'complete' ||
```

Mutante: remover esse trecho.

**5. Grupo aceita qualquer trecho — R5.** `app/core/tests/test_smoke_chromium.py:195`

```python
for trecho in trechos:
    teste.assertIn(trecho, erro, f'Erro de console: {erro!r}; esperado {trecho!r}\n{resumo}') [nao verificado]
```

Mutante

```python
teste.assertTrue(any(trecho in erro for trecho in trechos), 'Erro de console') [nao verificado]
```

**6. Ordem invertida — R6.** `app/core/tests/navegador_com_portas.py:177`

```python
veredito = resultado.result()
self.teste.assertFalse([p.resumo() for p, _ in self.retidos], 'Resposta do POST nunca liberada') [nao verificado]
return veredito
```

Mutante

```python
self.teste.assertFalse([p.resumo() for p, _ in self.retidos], 'Resposta do POST nunca liberada') [nao verificado]
veredito = resultado.result()
return veredito
```

## Contagem e pendências

- Diff com 28 arquivos, 149 inserções e 82 exclusões. **Ultrapassei o teto de 120 linhas de diff.** Contagem obtida por `git diff --shortstat`.
- AST dos 27 arquivos Python alterados e `git diff --check` passaram.
- Suíte, navegador, mutantes e sintaxe executável do JavaScript [nao verificado]. Não havia `node` disponível. [nao verificado]

LEI-AKITA padrao=Single Source of Truth — `app/core/tests/test_smoke_chromium.py:62`, `app/core/tests/smoke_feriado_chromium.js:327`.

## 27/12 07:47 · sessao 94d21976fe7f · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: contrato sobre daa3a2ab7 | onde: app/docs/BACKLOG.md:3063
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | 6 verde | 7 verde | prova verde | vez verde [nao verificado]

**DIVERGENCIA**

Nenhuma contradição com regra viva não expressamente emendada ou dispensada foi identificada na cópia examinada.

**OBSERVACAO**

1. **Item (1).** A lista condicionada à seleção respeita L4, «Sem acao, sem botao». Ocultar também Dar quando N=0 para o destinatário escolhido. Tirar continua disponível independentemente de existir destinatário elegível. L1 exige contagem sobre o universo efetivamente alcançado. `app/docs/LEIS-UI.md:12,39`.

2. **Item (2).** Reutilizar `abrirDrawer`, o dia a dia e o PDF existentes. O motivo da conta inválida deve vir do mesmo juiz da linha, incluindo a situação do colaborador, conforme o corte TARDE-TRES-ITENS, item (3). `app/core/views_painel_campo.py:140-154`, `app/docs/CORTES.md:2219`.

3. **Itens (3) e (6).** A previsão de carga precisa descontar postos já pertencentes ao destinatário. Preservar os donos vistos no pedido, a recusa integral e a trilha. Na releitura, comparar a fotografia anterior com a atual antes de restaurar marcações. A recusa existente retorna HTTP 409. `app/core/views_supervisao_campo.py:116-145,201-210`, `app/colaboradores/services/estrutura.py:207-222`.
   - Se gravou e falhou somente a releitura, permanece a obrigação de informar que gravou, do x_3 (7). Exclusão continua atômica e sem Desfazer, pelo x_2 (4). `app/docs/CORTES.md:2007,2218`.

4. **Itens (4) e (5), gaveta e teclado.** A gaveta da casa já possui um único corpo, proteção contra resposta atrasada, Esc e largura limitada à janela. A troca de conteúdo solicitada é compatível. `app/templates/core/_drawer_generico.html:3-55,88-103`.
   - Foco ao abrir, restaurar ao voltar/fechar, Tab e acionamento das caixas precisam entrar na prova de teclado. A skill e LEIS-UI examinadas não estabelecem uma regra específica de gerenciamento de foco da gaveta. `app/docs/LEIS-UI.md:12-200`, `.claude/skills/front-ui/SKILL.md:11-17`.
   - Preservar as duas cascas, o diálogo da casa e os botões equivalentes ao arrastar, inclusive no toque. A prova em largura de celular não autoriza liberar a gestão pelo celular. `app/docs/LEIS-UI.md:87`, `app/docs/CORTES.md:2005,2008`, `app/docs/BACKLOG.md:3061`.

5. **Emendas.** Os itens citados são os pertinentes. O x_2 (4) diz literalmente que a lista de destino do quadro de baixo «continua». O x_1 (1) transfere-a expressamente para a gaveta. É a principal entrega de F1 que F2 desfaz deliberadamente. `app/docs/CORTES.md:2218`.
   - O x_3 Pronto ainda fala na soma «Sem supervisor mais os do escolhido mais Com outro». Sua prova deve passar a considerar os dois lados da página e, na gaveta, a partição referente ao supervisor. O invariante continua válido, com a adaptação de testes já autorizada pelo próprio Pronto. `app/docs/CORTES.md:2011`.

6. **Item (7), uma conta só.** Reutilizar `postos_e_donos`, `supervisores`, `equipes`, `dia_a_dia` e `ultima_atividade`. Nenhuma nova autoridade é necessária para a projeção da gaveta. `app/core/views_supervisao_campo.py:25-53`, `app/colaboradores/services/gaveta_posto.py:28-39`, `app/core/atos_de_gestao.py:642`, `app/docs/LEIS.md:60`.

7. **Rota nova.** Se necessária, registrar em `app/core/urls.py`, exigir sessão, `gerir_usuarios`, leitura sem efeito e provar acesso permitido/negado, inclusive anônimo. Seguir `never_cache` das leituras atuais. `app/core/urls.py:45-50`, `app/core/views_painel_campo.py:140-154`, `app/core/tests/test_rota_pede_sessao.py:255,307`, `app/core/tests/test_painel_campo.py:612-616`.
   - Não requer cadastro como rota pública, nem entrada no censo de portas de escrita, desde que exclusivamente leitura. `app/core/tests/test_rota_pede_sessao.py:318`, `app/core/portas_da_tela.py:130-143`.

8. **L-111.** Candidatos a sair são os ramos do quadro escolhido, `repartir`, `escolher`, destino e arrastar para os quadros extintos. Conferir os chamadores após F1. `app/templates/core/partials/_supervisores_script.html:17-54,121-145,312-341`.
   - `_supervisores_pessoas.html`, `quem_pode_ser` e a busca antiga precisam ser recenseados, pois F1 já transforma o cadastro de supervisor. `app/core/views_supervisao_campo.py:80-104`, `app/docs/CORTES.md:2218`.
   - **Usados por outra tela:** preservar `supervisao_campo_lista`, consumida por `painel_posto.html:10`, e o script compartilhado pela página cadastral `app/templates/colaboradores/postos.html:61`. O ramo `data-tabela-postos="refaz"` é candidato a sair, preservando a atualização das células do cadastro. `app/templates/colaboradores/partials/_gaveta_posto_script.html:240-263`.
   - Órfão comprovado sai com lápide, testes exclusivos e pendente correspondente. `app/docs/LEIS.md:139`.

9. **QUEM E COMO.** Mão dupla é plausível para alterações nas views, templates e testes core/colaboradores. O juiz também considera exclusão de arquivo usado em produção, autoridades registradas, migrations e pétrea. Qualquer exclusão integral de arquivo produtivo exige conferir o `!` da PARADA 2 e reclassificar. `bin/mao_unica.py:224-291`, `CLAUDE.md:193-196`.
   - O teste `app/ponto/tests/test_o10d_troca_no_navegador.py:145` abre a Gestão de campo. Se precisar ser alterado, será mão única. A concorrência exige mutante, censo, revisão Codex e opus final mesmo em mão dupla. `CLAUDE.md:163-177`.

10. **VEZ e teto.** A construção em cópia dependente, seguida do pouso após F1, está autorizada pelo corte. Não disputar arquivo com construtor vivo. Conferir a junção sobre a árvore efetivamente pousada antes da prova. Limite vigente na cópia de duas vagas, sem Codex durante bateria de host. `app/docs/CORTES.md:2514-2520`, `bin/codex_vagas.conf:1`.
    - Um pouso e duas voltas constituem apetite válido. A regra não impõe subdivisão automática. O contrato deve avaliar a viabilidade e registrar as perguntas restantes da ENTRADA-DE-OBRA. `CLAUDE.md:255-285`. [nao verificado]

11. **PROVA, Proibido e Pronto.** Comparar números sob o mesmo filtro, instante e universo, com a gaveta relida. Medir consultas de leitura por variação de postos e supervisores, mantendo a exceção da trilha por posto na gravação. `app/core/tests/test_supervisao_campo.py:193-208,327-338`.
    - Endereços antigos: `/gestao-de-campo/?aba=postos|supervisores|historico`, incluindo `q`, `praca`, `estado`, `posto`, `dia` e casca. `/configuracoes/supervisao-campo/?app=1` redireciona para Supervisores. Preservar também `gestao-de-campo/<tipo>/<pk>/` e seu `/pdf/`. `app/core/views_painel_campo.py:24-44,89-113`, `app/core/views_supervisao_campo.py:58-61`, `app/core/urls.py:45-48`.
    - Nesta cópia, o supervisor escolhido é estado do JavaScript, sem endereço próprio identificado. `app/templates/core/partials/_supervisores_script.html:141-145`. O smoke de Ronald está expressamente dispensado como portão pelo aval.

12. **Registro.** Inserir `GESTAO-DE-CAMPO-PAGINA-UNICA-F2` após a mãe, linha 3063, com seis campos conforme as linhas vizinhas: ID, escopo, estado/dependências/teto, aval, nota e data. O cabeçalho geral desse bloco declara cinco campos, divergência cadastral preexistente. `app/docs/BACKLOG.md:1375,3060-3063`.
    - O ID próprio autorizado permite voltas, LAÇO e B3 próprios. Usar consistentemente o ID completo no wrapper, laudos, triagem e `OBRA:`. O B3 só segura merges de mão única. `bin/disjuntor.py:761-764`, `CLAUDE.md:216-235`, `.claude/skills/paradas-e-avais/SKILL.md:21-28`. Registrar o aval pelo rito da casa e o contrato antes de construir.

**NAO VERIFICADO**

- Conteúdo de `daa3a2ab7`, órfãos efetivos após F1, resultado do verificador, tamanho final do diff e necessidade de tocar testes de `ponto/`. [nao verificado]
- Estado atual das vagas, dos três avais de 27/12 à frente e dos demais documentos posteriores ausentes desta cópia. [nao verificado]
- Produção além dos números fornecidos de 216 postos e 211 sem supervisor, contas livres por perfil e medidas de navegador/desempenho. [nao verificado]

## 27/12 07:40 · sessao 8365f3110503 · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes e suite | onde: app/chamados/tests/test_creditos_perguntas_recorte.py:111

### Decisões

- **C-1.** Consulta única com duas condições `ANY(ARRAY(...))`. `app/chamados/services/raiox.py:78`
- **C-2.** Recorte recebido utilizado nas duas subconsultas. `app/chamados/services/raiox.py:78`
- **C-3.** Expressão centralizada em `_qualquer`, com justificativa sobre índices e compilação. `app/chamados/services/raiox.py:66`
- **C-4.** Preservados os dois instantes de leitura, os filtros externos, as cinco colunas e os juízes. `app/chamados/services/raiox.py:82,98,159,173`

### REDs

- **R1.** Para todos os vivos, a união da BASE examina perguntas em ambas as pernas e na consulta externa, excedendo o tamanho da tabela. `app/chamados/tests/test_creditos_perguntas_recorte.py:111` — execução [nao verificado].
- **R2.** Preservado o teto de 200 linhas e duas consultas para uma pessoa. `app/chamados/tests/test_creditos_perguntas_recorte.py:102` — execução [nao verificado].
- **B-R2 a B-R5.** Corpos dos testes preservados. `app/chamados/tests/test_creditos_perguntas_recorte.py:119` — execução [nao verificado].

### Mutantes para o Code plantar individualmente

**1. Restaurar a união.** R1 deve cair. `app/chamados/services/raiox.py:78`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _por_destino = PerguntaDisputa.objects.filter(chamado_destino__in=vivo).order_by().values('pk')
    _por_pai = PerguntaDisputa.objects.filter(disputa__chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(pk__in=_por_destino.union(_por_pai))
```

**2. Restaurar o OU por IN.** R2 deve cair. `app/chamados/services/raiox.py:80`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        Q(chamado_destino__in=vivo) | Q(disputa__chamado__in=vivo)
```

**3. Retirar a segunda condição.** B-R2 deve cair pela ausência do crédito via pai. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('chamado_destino_id', vivo.values('pk'))
```

**4. Retirar a primeira condição.** B-R2 deve cair pela ausência do crédito via destino. `app/chamados/tests/test_creditos_perguntas_recorte.py:119`

Antes:

```python
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
```

Depois:

```python
        _qualquer('disputa_id', _disputas)
```

**5. Perder o corte.** B-R3 deve cair pela ampliação da página. `app/chamados/tests/test_creditos_perguntas_recorte.py:174`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

Depois:

```python
    _recorte = vivo.all()
    _recorte.query.clear_limits()
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_recorte).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _recorte.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

**6. Congelar a primeira leitura.** B-R5 deve cair pela ausência dos chamados admitidos no segundo instante. `app/chamados/tests/test_creditos_perguntas_recorte.py:244,258`

Antes:

```python
    _disputas = DisputaSupervisao.objects.filter(chamado__in=vivo).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', vivo.values('pk')) | _qualquer('disputa_id', _disputas)
    )
    _vivo_ids = set(vivo.values_list('id', flat=True))
```

Depois:

```python
    _vivo_ids = set(vivo.values_list('id', flat=True))
    _congelados = vivo.model.objects.filter(pk__in=_vivo_ids)
    _disputas = DisputaSupervisao.objects.filter(chamado__in=_congelados).order_by().values('pk')
    _pq = PerguntaDisputa.objects.filter(
        _qualquer('chamado_destino_id', _congelados.values('pk')) | _qualquer('disputa_id', _disputas)
    )
```

### Diff e conferência

| Arquivo | Adições | Remoções | Teto |
|---|---:|---:|---:|
| `raiox.py:5,66` | 14 | 6 | 20 |
| `test_creditos_perguntas_recorte.py:53,111` | 21 | 4 | 40 |

Sintaxe AST e `git diff --check` conferidos nos dois arquivos. RED, GREEN, mutantes, planos e desempenho efetivo [nao verificado]. Certificação reservada ao Code e ao opus verificador.

LEI-AKITA: origem=app/chamados/services/raiox.py:72, testemunha=app/chamados/models.py:4239, RED=app/chamados/tests/test_creditos_perguntas_recorte.py:111, quem-mais-le=verbos.py:34 fio.py:756 medir_passivo_slot_celula.py:206, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:39 · sessao 32cfc28a40fa · CENTRAL-DE-ACAO-LISTA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/services/gestao_he.py:428-435

### Decisões

- **A-1:** recorte antecipado em cópia rasa do retrato. `app/ponto/services/gestao_he.py:429-432`
- **A-2:** normalização e igualdade textual preservadas, incluindo cadastro ausente. `app/ponto/services/gestao_he.py:429-435`
- **A-3:** metadados, janela e dias preservados. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:191-208`
- **A-4:** leitura das decisões, lavratura e cobertura restrita à seleção. `app/ponto/services/gestao_he.py:267-279,431-432`
- **A-5:** ordenação estável, minutos e repetições preservados. `app/ponto/services/gestao_he.py:379,433-435`
- **A-6:** representação reserva avaliada somente quando falta o atributo `nome`. `app/ponto/services/gestao_he.py:291-293`
- **A-7:** opções e filtros de `enriquecer` preservados. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:237-296`
- **A-8:** cura com seis linhas adicionadas e cinco retiradas. Ganho efetivo [nao verificado].

### REDs e caracterizações

| Selo | Falha esperada na BASE, por inspeção |
|---|---|
| A-R1 | SQL de cadastro recebe também o ID alheio. Testa crescimento de 2 para 22 pessoas e seis consultas com escopo individual. `test_selo_gestao_he_leitura_individual.py:93-136` |
| A-R2 | `getattr` avalia antecipadamente `str` das relações. Testa nomes normais, vazios, nulos e atributos ausentes. `test_selo_gestao_he_leitura_individual.py:138-164` |
| A-R3 | Caracterização com listas literais, entradas de seleção, busca, limite, empate e repetição. `test_selo_gestao_he_leitura_individual.py:166-189` |
| A-R4 | O teste de recorte acusa o retrato inteiro entregue a `enriquecer`. O teste direto caracteriza campos, opções, calendário, decisões, totais e filtros. `test_selo_gestao_he_leitura_individual.py:191-296` | [nao verificado]

Execução dos REDs e caracterizações [nao verificado].

### Mutantes para o Code plantar

**1. Devolver o retrato inteiro ao enriquecimento.** `gestao_he.py:429-435`

Antes:

```python
    _so = str(colab or '').strip()
    if _so and _ret:
        _ret = dict(_ret, colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
    _vis = enriquecer(_ret, limite=limite, busca=(busca or '').strip())
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)]
```

Depois:

```python
    _so = str(colab or '').strip()
    _vis = enriquecer(_ret, limite=limite, busca=(busca or '').strip())
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)
            and (not _so or str(c['colab']) == _so)]
```

Queda esperada em A-R1 e A-R4. `test_selo_gestao_he_leitura_individual.py:124,191`

**2. Restaurar a avaliação antecipada do nome reserva.** `gestao_he.py:291-293`

Antes:

```python
            pracas[_pr.pk] = _pr.nome if hasattr(_pr, 'nome') else str(_pr)
            postos[_po.pk] = _po.nome if hasattr(_po, 'nome') else str(_po)
```

Depois:

```python
            pracas[_pr.pk] = getattr(_pr, 'nome', str(_pr))
            postos[_po.pk] = getattr(_po, 'nome', str(_po))
```

Queda esperada em A-R2. `test_selo_gestao_he_leitura_individual.py:138`

**3. Normalizar o filtro como inteiro.** `gestao_he.py:429`

Antes:

```python
    _so = str(colab or '').strip()
```

Depois:

```python
    _so = str(colab or '').strip()
    if _so.isdigit():
        _so = str(int(_so))
```

Queda esperada em A-R3, seleção com zero à esquerda. `test_selo_gestao_he_leitura_individual.py:166`

**4. Reduzir a janela ou modificar o retrato original.** `gestao_he.py:431`

Trecho antes:

```python
        _ret = dict(_ret, colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
```

Mutante da janela:

```python
        _ret = dict(_ret, data_ref=_ret['data_ini'],
                    colabs=[c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so])
```

Mutante da foto:

```python
        _ret['colabs'] = [c for c in (_ret.get('colabs') or []) if str(c['colab']) == _so]
```

Queda esperada em A-R4, pela conferência dos metadados e da integridade da foto compartilhada. `test_selo_gestao_he_leitura_individual.py:191-208`

**5. Deduplicar ocorrências.** `gestao_he.py:433-435`

Antes:

```python
    return ['%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
            for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
            and (d.get('acima') or not so_acima)]
```

Depois:

```python
    return list(dict.fromkeys('%s:%s:%s' % (c['colab'], d['data'], d['minutos'])
                              for c in _vis['colabs'] for d in c['dias'] if d.get('estado') == 'sem_decisao'
                              and (d.get('acima') or not so_acima)))
```

Queda esperada em A-R3 pela perda da ocorrência repetida. `test_selo_gestao_he_leitura_individual.py:166-189`

**6. Inverter a ordem das pessoas.** `gestao_he.py:379`

Antes:

```python
    saida.sort(key=lambda x: (-x['maior'], x['nome']))
```

Depois:

```python
    saida.sort(key=lambda x: (-x['maior'], x['nome']), reverse=True)
```

Queda esperada em A-R3 e A-R4. `test_selo_gestao_he_leitura_individual.py:166,237`

**7. Excluir cadastro ausente.** `gestao_he.py:287`

Antes:

```python
        obj = cad.get(c['colab'])
```

Depois:

```python
        obj = cad.get(c['colab'])
        if obj is None:
            continue
```

Queda esperada em A-R3. `test_selo_gestao_he_leitura_individual.py:166`

**8. Cortar dentro de `enriquecer`, antes das opções.** `gestao_he.py:286`

Antes:

```python
    for c in colabs:
```

Depois:

```python
    for c in colabs:
        if _colab and str(c['colab']) != _colab:
            continue
```

Queda esperada em A-R4 pela perda das opções das outras pessoas. `test_selo_gestao_he_leitura_individual.py:285-286`

**9. Substituir nomes vazios ou nulos pela reserva.** `gestao_he.py:291-293`

Antes:

```python
            pracas[_pr.pk] = _pr.nome if hasattr(_pr, 'nome') else str(_pr)
            postos[_po.pk] = _po.nome if hasattr(_po, 'nome') else str(_po)
```

Depois:

```python
            pracas[_pr.pk] = getattr(_pr, 'nome', None) or str(_pr)
            postos[_po.pk] = getattr(_po, 'nome', None) or str(_po)
```

Queda esperada em A-R2. `test_selo_gestao_he_leitura_individual.py:138-164`

### Entrega e pendências

- Produção: +6/-5 linhas. `app/ponto/services/gestao_he.py:291-293,428-435`
- Testes: cinco testes novos, 296 linhas. `app/ponto/tests/test_selo_gestao_he_leitura_individual.py:1-296`
- Diff total: +302/-5, dois arquivos.
- Sintaxe AST e espaços conferidos nos dois arquivos.
- RED executado, mutantes mortos, suíte, desempenho em produção e entrega da competência 12/2026 [nao verificado]. Essas certificações ficam com os responsáveis indicados no brief. [nao verificado]

LEI-AKITA: origem=app/ponto/services/gestao_he.py:291-293,428-435, testemunha=app/ponto/services/he_pendente_lavrado.py:313-319 e app/ponto/services/dia_pago.py:836-914, RED=app/ponto/tests/test_selo_gestao_he_leitura_individual.py:124,138, quem-mais-le=app/chamados/services/resolver.py:68 e app/chamados/services/resolver_he.py:32 e app/ponto/views.py:600,671,817,966, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:39 · sessao 03c2cdf82f5a · RETRATO-PDF-CORTA-POR-QUE · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 12 | proximo: corrigir Proibido no chat; seguir censo | onde: app/relatorios/pdf_base.py:164
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | prova vermelho | vez verde [nao verificado]

### DIVERGENCIA

- **D1 — Proibido × PROVA.** «Gravar qualquer dado» impede literalmente a emissão auditável exigida pelos testes. A porta grava `RegistroPDFAuditavel` em toda emissão, inclusive na sombra. O PRINCIPIO bloqueia regressões. Correção mínima: «Proibido gravar dados de negócio; preservar o registro auditável normal da emissão». `app/relatorios/pdf_base.py:95` · `app/folha/tests/test_retrato_pdf.py:105` · `CLAUDE.md:167`

### OBSERVACAO

1. **Reabertura.** A obra está arquivada como FEITA. O aval autoriza reabertura, BACKLOG aberto e PROXIMO.md. Registrar também o corte, o prompt e o DESPACHO no RELATO, preservando a história anterior. `app/docs/BACKLOG.md:2213` · `app/docs/CORTES.md:936` · `CLAUDE.md:322-327`

2. **Item 1 — largura.** A4 paisagem, 297 mm menos duas margens de 8 mm = 281 mm nominais. A tabela atual soma 264 mm. Sobram 17 mm antes dos paddings da área interna. Pode-se ampliar Depende de usando essa folga. Se insuficiente, redistribuir as demais larguras, cuja escolha ficou para o construtor. `app/relatorios/pdf_base.py:153-155` · `app/folha/views_retrato.py:488` · anexo `x_3`, linha 494.

3. **Dois donos.** O juiz já fornece rótulos com contagem separados por `\n`. A string simples aceita essa quebra explícita, preservando a cor do LED. Medir o maior segmento individual, inclusive com o vocabulário da Gestão. A hora permanece na obra própria. `app/folha/retrato_folha.py:640-646` · `app/folha/retrato_folha.py:679-680` · `app/docs/BACKLOG.md:1713`

4. **Item 2.** Férias já carrega `colaborador__posto` por `select_related`. Usar `posto.nome` evita a empresa acrescentada por `Posto.__str__`. As cores das linhas vivem em `row_styles`, vermelho `#c0392b` e âmbar `#b9770e`. Na HE, TOTAL recebe Helvetica-Bold pela última linha do `TableStyle`. `app/relatorios/services.py:314,343-353` · `app/colaboradores/models.py:276-277` · `app/ponto/views.py:862-872`

5. **Item 3.** Três chamadas a `tabela`: Top Faltosos, Melhores Scores e Férias Vencidas. Todas recebem nome e empresa inteiros, sem truncamento prévio. O limite de registros das consultas deve permanecer. A tabela de KPIs é independente e soma 210 mm para uma página com 180 mm nominais úteis. `app/inteligencia/views.py:541-553,593,614-632`

6. **Item 4 — inventário estático.** Encontrei 14 arquivos de produção que instanciam `Table`, distribuídos conforme o aval abaixo. A conferência dimensional de cada célula fica para o censo. `app/relatorios/views.py:1465` · `app/core/relatorio_pdf.py:86`

   - **Cinco PDFs da fatia:** retrato (`app/folha/views_retrato.py:487`), férias (`app/relatorios/services.py:356`), HE (`app/ponto/views.py:865`), inteligência (`app/inteligencia/views.py:577`) e histórico de chamados, suas duas tabelas superiores (`app/relatorios/pdf_chamados.py:72,91`). Os cortes de assunto, descrição e mensagem deste último ficam no BACKLOG. `app/relatorios/pdf_chamados.py:118-148`
   - **Somente BACKLOG:** espelho (`app/relatorios/pdf_espelho.py:427,715`), PDF do TXT (`app/folha/pdf_export.py:219,246,266`) e seleção de holerites, que delega ao gerador compartilhado (`app/holerite/views.py:1038` · `app/core/relatorio_pdf.py:86`).
   - **Não citados:** propostas de escala (`app/escala/proposta_pdf.py:139`), cadastro × realidade (`app/escala/services/cadastro_realidade.py:1502`), validação do export (`app/folha/validacao_pdf.py:121`), retidos (`app/folha/retidos_pdf.py:106`), furos (`app/relatorios/furos_pdf.py:70,114`) e relatório de colaboradores (`app/relatorios/views.py:1465`).
   - O gerador compartilhado do holerite também atende Gestão de Campo. Censar esse consumidor; eventual cura adicional exige destino conforme o escopo literal. `app/core/views_painel_campo.py:159` · `CLAUDE.md:28-29`

7. **Reuso.** Já existem `_p_txt` e `_p`, locais a `_pdf_colaboradores`, com escape de `&`, `<`, `>` e retorno de `Paragraph`. O gerador comum também usa `Paragraph(escape(...))`. Duas implementações seriam duplicação de apresentação; a regra de autoridade incide sobre derivação de negócio. O aval pede expressamente reutilização. `app/relatorios/views.py:1456-1460` · `app/core/relatorio_pdf.py:80` · `app/docs/GLOSSARIO.md:26`

8. **Sombra.** Nome e CPF do colaborador são mascarados por PK. O nome do posto está expressamente isento como estabelecimento. A imagem pode mostrar o posto verdadeiro com a pessoa mascarada. O laudo também deve preservar a máscara e omitir dados pessoais identificáveis. `bin/sombra_mascara.py:65-69` · `bin/sombra_regras_pessoais.py:193-198` · `CLAUDE.md:159`

9. **Caso de origem e prova.** Completar o identificador mascarado e a competência no PRONTO antes da construção, indicando dia inaplicável ao caso de lista. O RED dimensional, os contraexemplos e a imagem devem integrar o laudo. `CLAUDE.md:21-22,46-49` · `app/docs/CORTES.md:891`

10. **Auditoria.** A mudança visual altera os bytes canônicos e consequentemente o SHA-256 da nova emissão, registrado e impresso no rodapé. A emissão cria registro novo. Os anteriores não são reescritos por essa porta. `app/relatorios/pdf_base.py:159-186`

11. **Dinheiro e exportada.** Nenhuma relavratura ou regeneração de retidos, espelho, holerite ou TXT decorre dessa cura visual. O PDF de retidos é gerado pela porta própria sob demanda, e o PDF do TXT lê o conteúdo gravado. `app/folha/views.py:860-902` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-33` · `app/docs/LEIS.md:144`

12. **VEZ e rito.** A ordem expressa é compatível com construção encadeada, vaga livre e pouso em comboio certificado. Reabrir somente após encerrar a construção que toca o mesmo arquivo. Comboio segue os limites de 30 minutos, certificação da mesma árvore e deploy imediato. Mão única dispara por `app/folha/views_retrato.py` e `app/ponto/views.py`; o restante do rito permanece devido, inclusive padrão nomeado, censo, mutantes e opus final. `.claude/skills/raias-e-pouso/SKILL.md:36-49` · `bin/mao_unica.py:26-27,233-248` · `CLAUDE.md:65-69,176-178`

### NAO VERIFICADO

- Identidade raspada, competência e presença efetiva do caso de origem na sombra. Quantidade de nomes/postos excedentes e confirmação de que o posto cabe em duas linhas. [nao verificado]
- Commit da parte A `7c6f90bd4`, coincidência integral com o anexo, estado das vagas e avais TABELA-PRONTA-JA e RESOLVER-ESPERA-VISIVEL de 27/12. [nao verificado]
- Execução dos testes, renderização, impacto efetivo zero e publicações anteriores. [nao verificado] [nao verificado]

## 27/12 07:37 · sessao ade995d6fe9f · CENTRAL-DE-ACAO-LISTA-F2 · leitura · origem=Code

RESUMO: achado | proximo: abrir o construtor B1 da CENTRAL-DE-ACAO-LISTA-F2 sobre a arvore da lista | onde: app/chamados/services/resolver.py:139

O censo encontrou três ajustes importantes para a construção: conservar os casos entregues antes da contagem, obter as referências das perguntas escolhidas pelos leitores atuais e impedir que os ramos de frase com texto livre sejam materializados. `app/chamados/services/resolver.py:139-145,177-205`, `app/chamados/services/resolver_caso.py:151-169,414-433`.

A cópia fornecida foi examinada somente em leitura. A identificação de HEAD e a limpeza pelo Git estão [nao verificado], pois a cópia veio sem metadados Git.

# PARTE A — Censo refeito

## A1. O que mudou no dossiê

| Assunto | Situação na árvore atual |
|---|---|
| Universo | `chamados_por_lado` continua dependendo de `qs_vivos` e `particionar_verbos`, mas devolve somente o lado. Para guardar o verbo original será necessário expor o resultado da mesma partição. `app/chamados/services/resolver.py:41-44` |
| `fila` | Passou da linha 99 para 119. Recorta localização e pessoa antes do juiz do dia, depois recorta por data e consulta folha paga. Recebe os mapas `julgadas` e `dias_batidas`. `app/chamados/services/resolver.py:119-145` |
| Entregues | A perda de identidade continua. As linhas dos chamados pagos existem até 140 e viram contador na 141. A extração deve ocorrer nesse ponto. `app/chamados/services/resolver.py:139-143` |
| Posto e praça | Um posto ou praça existente permanece selecionado mesmo depois de sair seu último caso. ID inválido é retirado do filtro. `app/chamados/services/resolver.py:104-116,126-133` |
| Dia | `dia_do_fato` e dia apresentado passaram a existir separadamente. Pedido apresenta a abertura. O histórico das batidas é compartilhado pelo mapa da consulta. `app/chamados/services/resolver.py:82-89`, `app/chamados/juizes.py:179-215` |
| Competência HE | `casos_de_he` já fornece `competencia_he=(mes, ano)`. A chave usada pela gaveta continua sendo `he` mais a data. `app/chamados/services/resolver.py:61-79` |
| Enriquecimento | `enriquecer_casos` passou para 381. Julga primeiro as perguntas que podem aparecer na linha, reaproveita julgamentos positivos e negativos, e completa a competência em separado. `app/chamados/services/resolver_caso.py:365-433` |
| C14 | `perguntas_da_competencia_da_pagina` decide quais perguntas adicionais precisam ser julgadas para responder mês e ano. A otimização pode dispensar fatos posteriores da mesma competência. Guardar mês e ano é suficiente para a coluna Folha. `app/chamados/juizes.py:2742-2790` |
| C6 | Cargas por mês, tarefa reduzida aos insumos da vida da pergunta e histórico de turnos seletivo. `app/chamados/juizes.py:2717-2731,2865-2887`, `app/chamados/services/tarefa_do_dia.py:1284-1297`, `app/chamados/services/carga_pergunta_viva.py:163` |
| Última resposta | `com_resposta` usa `DecisaoPergunta.composta` no instante recebido, confirma o juiz da resposta válida e escolhe por `(respondida_em, pk)`. Já devolve a data, mas ainda perde a PK vencedora. `app/chamados/services/resolver.py:177-205` |
| Apresentação | A página agora chama efetivamente o enriquecedor e `apresentar_linhas`. A gaveta também enriquece seu primeiro caso para atualizar a linha da lista após o ato. `app/chamados/views_resolver.py:110-115,268-270,317-320` |
| Período | A abertura começa no menor início da competência anterior entre as empresas visíveis. Filtro explícito prevalece. Ver todos inclui antigos e sem dia. O dia interno da gaveta tem finalidade própria. `app/chamados/views_resolver.py:65-80` |
| Paginação | Conjunto de PKs em mapa de bits assinado, com salt próprio. Próxima seleciona os inéditos e Anterior desempilha os últimos vistos pela ordem atual. `app/chamados/views_resolver.py:83-107,253-267` |
| HE não medida | Há tratamento por empresa e período para `medida`, `mista`, `ausente`, `sem_recorte` e `sem_permissao`. Zero casos sozinho não responde essa informação. `app/chamados/views_resolver.py:140-171,202-214` |
| Fotografia da tela | A página assina as chaves, lados e motivos de todos os casos das pessoas mostradas. A gaveta devolve diferenças e os dados do primeiro caso atualizado. `app/chamados/views_resolver.py:124-137,280-286,360-365`, `app/templates/chamados/partials/_resolver_pessoa.html:4-9` |

**Estimativas do dossiê envelhecidas.** Os custos antigos de julgamento por pessoa e pergunta não servem como medida da reconstrução sobre esta árvore, que já contém as cargas compartilhadas. Os 25,0 s e 15,5 s são os números informados em x_1 e x_5. A duração atual da reconstrução permanece [nao verificado]. `app/chamados/juizes.py:179-215,2717-2731,2865-2887`.

## A2. Colunas definitivas dos casos

Nome proposto `CasoResolverLavrado`. Uma linha por caso, incluindo chamado de folha entregue. A tabela da tela permanece agrupada por pessoa. `app/chamados/services/resolver.py:139-164`.

| Coluna | Fonte e unidade | Leitor atual |
|---|---|---|
| `id` | PK técnica, inteiro | Identificação física da projeção proposta. |
| `tipo` | Código fechado `chamado/he` | Distinção das duas fontes. `app/chamados/services/resolver.py:53-79` |
| `chamado_id` | PK original, nulo para HE | Chave e abertura da gaveta. `app/chamados/services/resolver.py:57,150`, `app/templates/chamados/resolver.html:63` |
| `colaborador_id` | PK da pessoa | Agrupamento, ordem, busca e paginação. `app/chamados/services/resolver.py:153-164`, `app/chamados/views_resolver.py:255-266` |
| `empresa_id` | PK da empresa atual no chamado e do recorte na HE | Filtro e chave HE. `app/chamados/services/resolver.py:58,78,94-96` |
| `posto_id`, `praca_id` | PKs cadastrais anuláveis | Filtros e duas colunas da tela. `app/chamados/services/resolver.py:47-50,126-133`, `app/templates/chamados/resolver.html:64-65` |
| `verbo` | Código original da partição, nulo para HE | Autoridade da classificação. `app/chamados/services/verbos.py:30-62` |
| `lado` | Código `resolver/cobrar` | Pílulas e agrupamento. `app/chamados/services/resolver.py:31,99-101`, `app/chamados/views_resolver.py:224-233` |
| `motivo` | Código do catálogo | Coluna e pílulas de motivo. `app/chamados/catalogo/modulos.py:219`, `app/chamados/services/resolver.py:167-169`, `app/templates/chamados/resolver.html:67` |
| `dia_fato` | Data do juiz, anulável | Distinção do fato, inclusive no Pedido. `app/chamados/services/resolver.py:82-89` |
| `dia` | Data apresentada, anulável | Período, ordem e coluna Dia. `app/chamados/services/resolver.py:92-96,148-155`, `app/templates/chamados/resolver.html:70` |
| `abertura` | Data local da criação ou dia da HE | Desempate, indicação de caso sem dia e idade. `app/chamados/services/resolver.py:57-58,77,150,216-220` |
| `competencia_mes`, `competencia_ano` | Inteiros, ambos nulos quando C14 não tem fato | Folha. `app/chamados/services/resolver_caso.py:399-403,418-427`, `app/chamados/services/resolver.py:221-222` |
| `folha_paga` | Booleano K10 para chamado | Contador Folha já entregue. `app/chamados/services/resolver.py:139-143`, `app/chamados/views_resolver.py:231-233` |
| `minutos_he` | Minutos inteiros, nulo para chamado | Frase da HE. `app/ponto/services/gestao_he.py:428-434`, `app/chamados/services/resolver_caso.py:154-155` |
| `estado_he` | Código `sem_decisao`, nulo para chamado | Testemunha do universo selecionado. `app/ponto/services/gestao_he.py:431-434` |
| `resposta_pergunta_id` | PK da pergunta vencedora, anulável | Leitura em lote da Resposta. `app/chamados/services/resolver.py:182-198` |
| `resposta_em` | Instante da resposta composta vencedora | Esperando há e eleição da resposta. `app/chamados/services/resolver.py:187-198,216-220` |
| `pergunta_exibida_id` | PK da pergunta padrão escolhida, anulável | Chegou e viu. `app/chamados/services/resolver_caso.py:66-73,407-432` |
| `frase_calculada` | Frase derivada exclusivamente de fatos estruturados seguros, anulável | O que falta. `app/chamados/services/resolver_caso.py:83-93,151-169`, `app/templates/chamados/resolver.html:68` |
| `frase_origem` | Código fechado do ramo que exige leitura da origem | Assunto/título, ausência ou contexto de exceção. `app/chamados/services/resolver_caso.py:151-169` |
| `frase_ausencia_id` | PK da ausência validada pelo apresentador, anulável | Rótulo da ausência lido na origem. `app/chamados/services/resolver_caso.py:136-159` |
| `versao_lista` | Código da versão das autoridades | Compatibilidade da projeção. `app/docs/PLANO-PADROES.md:11,28-34` |
| `lista_lavrada_em` | Instante da fotografia | Frescor e diagnóstico. `app/folha/models.py:375-403` |

### Ajustes à proposta do x_2

- `verbo` e `estado_he` têm utilização estrutural, sem leitor visual independente. O primeiro deve ser colhido da partição original, pois Resolver agrega Validar e Decidir. O segundo conserva a condição de entrada da HE. `app/chamados/services/resolver.py:31,41-44`, `app/ponto/services/gestao_he.py:431-434`.
- A coluna Resposta apresenta `resposta_lista`. Pedido e HE mostram traço nessa coluna. A gaveta usa ainda `resposta`, com apresentação diferente. `app/chamados/services/resolver.py:195-204`, `app/templates/chamados/resolver.html:69`, `app/templates/chamados/partials/_resolver_pessoa.html:43`.
- `abertura` em data local é suficiente para reproduzir a idade em dias e a apresentação atual. A idade muda com o relógio da leitura. `app/chamados/services/resolver.py:208-225`.
- **Achado novo de sigilo:** além do residual assunto/título, a frase de exceção interpola `hora_tentativa`, proveniente inclusive de POST. O cadastro de ausência também admite nomes e códigos introduzidos administrativamente. Esses ramos exigem referência à origem. `app/chamados/services/resolver_caso.py:157-169`, `app/ponto/services/triagem_batida.py:330,364,376`, `app/ponto/models.py:567-585`.
- A medição de HE por recorte, inclusive ausência de retrato, permanece na autoridade atual. Escolha técnica para a F4: obter essa informação em separado pela fonte vigente, pois um recorte sem casos pode estar medido ou ausente. `app/chamados/views_resolver.py:140-171`, `app/ponto/services/gestao_he.py:477-509`.

Nome, CPF, posto, praça, supervisor, texto da resposta, texto residual, Chegou e viu e idade da espera são resolvidos na leitura. Pílulas, total de pessoas e outros casos são agregações das linhas do recorte. `app/core/filtro.py:159-205`, `app/chamados/services/resolver.py:158-169,208-225`, `app/chamados/services/pergunta_no_aparelho.py:59-87`.

**Chaves idempotentes propostas**

- Chamado: `chamado_id`.
- HE: `empresa_id + competencia_ano + competencia_mes + colaborador_id + dia`.

A primeira preserva chamados distintos do mesmo dia. A segunda preserva a empresa e a competência de cada fotografia, mesmo quando o cadastro da pessoa mudou. `app/chamados/services/resolver.py:53-79`, `app/chamados/tests/test_resolver.py:461-470`.

## A3. Escritores e leitores

### Escritores das fontes

O inventário nominal está consolidado pelos 41 itens de A5, que incluem as portas de chamado, disputa, pergunta, batida, célula, HE, ausência, cadastro, escala e folha. A declaração estrutural correspondente encontra-se em `app/core/portas.py:198-246,401-408,451-517`.

Complementos de escrita que precisam entrar no censo da F3:

| Fonte | Escritores e testemunhas |
|---|---|
| Estado do chamado, contexto e texto | `app/chamados/models.py:143,505,866,929,1157,1468,1830,1848`, `app/chamados/services/contexto.py:62-131`, `app/chamados/services/texto.py:21`, `app/chamados/tests/test_porta_contexto.py:220,227,290,294` |
| Estado e decisão da pergunta | `app/chamados/models.py:3731,3751,3809,3957,4003,4074,5303`, `app/chamados/services/disputa_emissao.py:1636,1801,1896,1944,1987`, `app/chamados/services/fio.py:1268,1467,1982,2008`, `app/chamados/veredito_lavrado.py:263`, `app/chamados/services/relavra_via.py:106,142,188` |
| HE | `app/ponto/services/he_pendente_lavrado.py:238-311`, `app/ponto/portas/he.py:66,84,178,317,443,461` |
| Batida e célula | `app/ponto/tests/test_chokepoint_batida_gate.py:42,72`, `app/ponto/tests/test_chokepoint_celula_gate.py:50,59,70`, `app/ponto/tests/test_porta_batida.py:90`, `app/ponto/tests/test_porta_retratar_batida.py:112` |
| Cadastro, escala e ausência | `app/colaboradores/tests/test_porta_colaborador.py:28,40`, `app/colaboradores/tests/test_porta_cadastro.py:26`, `app/escala/tests/test_porta_escala.py:43,52,58,69,95,105`, `app/ponto/tests/test_porta_ausencia_ferias.py:85,106,144` |
| Folha | `app/folha/tests/test_porta_folha.py:33,49,74,81` |
| Nota e aparelho | `app/chamados/tests/test_porta_nota_do_fio.py:44,49,65`, `app/chamados/tests/test_pergunta_chegou_e_viu.py:145,412,492` |

O censo das escritas ORM é cobrado em `app/core/tests/test_censo_escritas.py:298-358` e `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418`. Cobertura das chamadas dinâmicas e execução efetiva dos selos [nao verificado].

### Leitores das funções tocadas pela F2

| Função | Chamadores atuais |
|---|---|
| `chamados_por_lado`, `casos_de_chamado`, `casos_de_he`, `_com_dia` | `app/chamados/services/resolver.py:124-142,234-243` |
| `fila`, `por_pessoa`, `do_quadro` | `app/chamados/views_resolver.py:251-253` |
| `locais_selecionados` | `app/chamados/services/resolver.py:129`, `app/chamados/views_resolver.py:314` |
| `por_motivo` | `app/chamados/views_resolver.py:218` |
| `com_resposta` | `app/chamados/views_resolver.py:268`, `app/chamados/services/resolver.py:253` |
| `apresentar_linhas`, `enriquecer_casos` | `app/chamados/views_resolver.py:110-115,269,320` |
| `da_pessoa`, `no_recorte` | `app/chamados/views_resolver.py:317,330` |
| `diferenca` | `app/chamados/views_resolver.py:137` |
| `frase_do_caso` | `app/chamados/services/resolver_caso.py:328,420,425`, `app/chamados/services/resolver_he.py:70` |

Testes que chamam, interceptam ou enumeram essas funções: [nao verificado]

- `app/chamados/tests/test_resolver_decide.py:335-355,1102` — montagem única, custo e contrato do mapa de lados.
- `app/chamados/tests/test_resolver_lista.py:345-412` — enriquecimento somente dos principais, supervisor em lote, leitura sem escrita.
- `app/chamados/tests/test_resolver_lista_autoridades.py:39-59,204-209,284-326,348-352,402-404,526,606-610,633-637,652-673,730-755,789-799,821-833` — chamadas diretas às autoridades da montagem e da frase.
- `app/core/tests/test_medida_turno_do_par.py:347,355` — enumeração da abertura do chamado e da view da gaveta.
- `app/chamados/tests/test_resolver.py:154-379,384-613` — comportamento integrado.
- `app/chamados/tests/test_resolver_lista.py:102-320,412-462` — período, resposta, fotografia, HE e paginação.
- `app/core/tests/test_smoke_resolver_lista.py:66,170,228,265,355,445` — contrato no navegador.

### Autoridades compartilhadas consumidas pela F2

| Autoridade | Outros leitores |
|---|---|
| Universo e partição | `app/chamados/services/painel.py:188,230`, `app/chamados/services/fila.py:55,117`, `app/chamados/services/na_fila.py:19`, `app/chamados/services/verbos.py:205`, `app/chamados/juizes.py:1837`, `app/chamados/views_arquivar.py:137`, `app/chamados/views_cobrar.py:85`, `app/api/views_mensageria.py:406-408,465-466,1057,1167-1168`, `app/core/context_processors.py:90`, `app/colaboradores/services/ficha.py:154-155`, `app/colaboradores/services/feriado_do_posto.py:254` |
| Créditos | `app/chamados/services/verbos.py:34`, `app/chamados/management/commands/medir_passivo_slot_celula.py:206` |
| Dia do fato | `app/chamados/services/juizes_do_dia.py:95`, `app/chamados/services/fila_por_causa.py:162,319,367`, `app/escala/services/propositor.py:633`, `app/colaboradores/services/feriado_do_posto.py:255`, `app/chamados/juizes.py:2775` |
| C6 e C14 em lote | `app/chamados/juizes.py:2777-2780,2860`, `app/chamados/services/resolver_caso.py:53,361,372-376,395-403` |
| K10 | `app/chamados/juizes.py:2821`, `app/chamados/services/cobranca_folha.py:78`, `app/ponto/services/fechamento.py:1920`, `app/folha/services/competencia_paga.py:30` |
| Resposta válida | `app/chamados/services/resolver.py:182,298`, `app/chamados/services/verbos.py:345`, `app/chamados/services/materializacao.py:2456`, `app/chamados/juizes.py:1989,1997`, `app/chamados/models.py:4268` |
| HE | `app/ponto/views.py:600,671`, `app/chamados/views.py:858`, `app/relatorios/views.py:52`, `app/chamados/services/resolver_he.py:121-122,152-153`, `app/folha/export.py:1137`, `app/folha/porta_export.py:720` |
| Supervisor | `app/core/views_supervisao_campo.py:29,184`, `app/escala/services/furos_diarios.py:144`, `app/colaboradores/views.py:718`, `app/colaboradores/services/estrutura.py:214,286` |
| Aparelho | `app/chamados/services/resolver_caso.py:429`, `app/chamados/services/fio.py:713`, `app/chamados/services/acoes_chamado.py:422`, `app/chamados/views.py:429` |

Comandos adicionais que dependem dessas autoridades:

- Universo: `app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:58`, `arquivar_competencia_encerrada.py:100`, `arquivar_prescritos.py:50`.
- Dia: `app/chamados/management/commands/nomear_marco_por_lampada.py:51`, `arquivar_competencia_encerrada.py:102`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:142`, `app/ponto/management/commands/curar_residuo_bug115.py:77`.
- Resposta: `app/chamados/management/commands/bug_par_103.py:73`, `auditar_invariantes_chamados.py:1605`, `app/ponto/management/commands/reconciliar_grade.py:460`.

Nos dois últimos grupos, os caminhos abreviados pertencem ao diretório explicitado imediatamente antes.

**Cuidado do escritor individual:** o crédito depende do universo vivo entregue à função. A âncora do fio prefere o destino quando existe; o crédito prefere o destino quando está vivo. O escritor deve obter a partição global e depois recortar a pessoa, conservando pai e destinos atingidos. `app/chamados/services/raiox.py:65-82`, `app/chamados/services/fio.py:98-118`, `app/chamados/services/resolver.py:41-44`.

## A4. Selos das duas tabelas

| Selo | Exigência |
|---|---|
| `app/core/tests/test_contract_escritores_estado.py:15-39,179-219` | Campos de estado e carimbo com escritores declarados e existentes. Campos dormentes do aviso têm censo vazio até F3. |
| `app/core/portas.py:40-100,123` | Cadastrar os dois modelos e a porta canônica em `FAMILIA_DE` e `PORTAS`. |
| `app/core/tests/test_censo_escritas.py:298-358` | Entidades registradas, portas reais e censo das escritas. |
| `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418` | Zero escritores fora da porta, teto e allowlist vazios. |
| `app/core/contratos_estruturais.py:501-506` | Célula verde de escritor único, incluindo prova real de idempotência. |
| `app/core/tests/test_selo_contratos_estruturais.py:67-105,133-168` | Testes existentes, exceções vazias e prova de idempotência. |
| `app/chamados/tests/test_porta_chamado_e3.py:42-91` | Integrar a prova dos novos modelos à idempotência da família. |
| `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:69-76,141-213` | Coerência dos carimbos nas operações individuais e em lote. |
| `app/chamados/tests/test_contract_left_join.py:12-36` | Respeitar a regra das consultas por relações reversas. |
| `app/chamados/tests/test_e4b_c12_selo.py:121-169` | Conservar inventário de migrations que escrevem estado de chamado. |
| `app/chamados/tests/test_contract_crons.py:229-255` | Declarar o novo comando manual em `FORA_DE_PIPELINE`. A declaração cabe à sessão. `app/config/crons.py:843`, `CLAUDE.md:331-334` |
| `bin/sombra_regras_pessoais.py:82-99,162-180,234-239` | Inventariar colunas novas e justificar isenções de códigos, referências e carimbos. |
| `bin/inventario_pessoal_dos_modelos.py:46-93`, `bin/tests/test_inventario_pessoal_no_commit.sh:43-65` | Conferência dos modelos e colunas efetivamente existentes. |
| `bin/sombra_selo_pessoal.py:23-36`, `bin/sombra.sh:396-439` | Conferência do banco efetivamente mascarado. |
| `bin/deploy.sh:166-187,287-295`, `bin/tests/test_deploy_portoes_antes_do_migrate.sh:19-25,115-119` | Plano da migration e portões anteriores à execução. |

A

[truncado em 20000 de 55962 caracteres]

## 27/12 07:37 · sessao 128fd9208bb3 · FOLHA-GESTAO-ETAPA-2 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO dos cinco mutantes | onde: app/folha/tests/test_gestao_txt.py:251

- **T-1 — a22_m03:** substituir `empresas_visiveis()` por `Empresa.objects` faz cair `porta.assert_not_called()`. `app/folha/tests/test_gestao_txt.py:251`.
- **T-2 — a22_m05:** remover a guarda do caminho permite vazar `pagina=3`, quebrando a igualdade dos parâmetros. `app/folha/tests/test_gestao_txt.py:468`.
- **T-3 — a22_m06:** remover a filtragem dos campos permite vazar `estranho=1`, quebrando a igualdade da volta canônica. `app/folha/tests/test_gestao_txt.py:473`.
- **T-4 — a22_m09:** apagar o cabeçalho faz a asserção receber `None` em vez de `he`. `app/folha/tests/test_gestao_txt.py:490`.
- **T-5:** alterações restritas aos dois arquivos de teste autorizados. [nao verificado]
- **T-6 — a22_m16:** acrescentar o `count()` em `_atalhos` quebra a igualdade das consultas mensais. O teste confirma acesso ao atalho e exclui especificamente a consulta legítima de frescor. `app/folha/tests/test_gestao_folha.py:1017`, `app/folha/tests/test_gestao_folha.py:1041`, `app/folha/retrato_folha.py:1646`.

**Diff:** 24 linhas (21 inserções e 3 remoções), dentro do teto de 32. AST e `git diff --check` aprovados.

**[nao verificado]** Resultado da suite e execução individual dos cinco mutantes, reservados ao Code. [nao verificado]

LEI-AKITA: origem=folha/views.py:135 e folha/views_gestao.py:127, testemunha=respostas HTTP e SQL capturado, RED=cinco mutantes descritos, quem-mais-le=templates/folha/gestao.html:81, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:36 · sessao 70c26206ae5e · SMOKE-NAVEGADOR-NAO-FECHA · verificador · origem=Code

RESUMO: bloqueia 8 | fila 5 | commit 61525a7e546786f4b8bcd44e893abce6aa8c42c2 | proximo: corrigir os bloqueios e certificar os novos REDs | onde: app/escala/tests/test_o122_etapa2_clique.py:183

## Bloqueios

### B1 — Três portas ficaram fora da cura

O lote 2D continua por construir. Os três testes ainda esperam a saída do Chromium com `--dump-dom` e `--virtual-time-budget=4000`. [nao verificado]

- O122 — `app/escala/tests/test_o122_etapa2_clique.py:183-192`.
- Folga calendário — `app/escala/tests/test_smoke_clique_folga_calendario.py:192-205`.
- Wizard preview — `app/escala/tests/test_smoke_clique_wizard_preview.py:114-117`.

**Bloqueia:** permanecem 24 aberturas sujeitas ao caso de origem, conforme o censo x_2.

**Menor correção:** entregar 2D preservando a recarga do O122, os quatro resultados da folga e o último POST do wizard, respectivamente cobrados nas linhas `221`, `389-392` e `167` dos arquivos citados.

### B2 — O selo do lote 2G não foi entregue

O selo reconhece `executa_com_prazo` para selecionar arquivos do censo, mas fiscaliza somente as APIs de lançamento direto. Qualquer argv de Chromium entregue ao helper antigo continua permitido.

- `app/core/tests/test_selo_smoke_processo.py:18,95,1345-1351,1483-1496`.
- A asserção final ainda manda usar `executa_com_prazo`. `app/core/tests/test_selo_smoke_processo.py:2520-2523`.

**Bloqueia:** a própria permanência das três portas de escala demonstra a brecha.

**Menor correção:** fiscalizar a chamada resolvida ao helper, incluindo aliases, argv em variável e comandos sem flags de dump. Preservar os chamadores legítimos do driver CDP.

### B3 — O primeiro sinal autoriza devolver documento ainda incompleto

O observador exige documento completo, texto presente e ausência de marca pendente. A leitura final ignora essas três condições. `app/core/tests/smoke_feriado_chromium.js:73-80,315-328`.

Dois caminhos problemáticos:

- Uma página publica `OK`, navega e a nova página apresenta texto provisório. O driver devolve esse texto como veredito concluído. O próprio R10 exige aceitar um documento ainda em estado `interactive`. `app/core/tests/test_smoke_veredito_encerra.py:100-102,224-228`.
- Qualquer contexto da sessão pode chamar diretamente `smokeRegistra`. O receptor aceita o binding sem conferir o contexto principal. Um iframe pode iniciar o encerramento enquanto a página principal continua pendente. `app/core/tests/smoke_feriado_chromium.js:226-229,295`.

**Bloqueia:** o leitor pode receber uma medição incompleta como conclusão válida.

**Menor correção:** autenticar o contexto do binding e exigir conclusão do documento final. Preservar explicitamente o caso legítimo de navegação sem nó, cobrado em `app/core/tests/test_smoke_chromium_fio_geofence.py:187-194`.

### B4 — Pedido necessário sem resposta ou com erro pode ficar verde [nao verificado]

O modo DOM geralmente nem habilita `Network`. A conclusão depende do nó publicado, sem acompanhar pedidos necessários pendentes ou seus códigos HTTP. `app/core/tests/smoke_feriado_chromium.js:120-126,297-303`.

O R7 simula ausência da resposta ao comando CDP `Page.navigate`. Ele não simula um fetch necessário da aplicação que fica pendente depois da publicação. `app/core/tests/test_smoke_veredito_encerra.py:132,213-215`.

Há caminhos concretos adicionais.

- A busca de pautas transforma HTTP malsucedido em lista vazia. A sonda aceita a limpeza do datalist como conclusão e o teste negativo aceita nenhum POST. `app/templates/core/_copiloto.html:513-525`; `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-105,183-187`.
- Cancelar pauta aceita `SEM-BOTAO` quando a lista apresenta mensagem de falha da carga. `app/templates/core/_copiloto.html:360-364`; `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86,158-165`.
- Erros de conexão externa classificados como bloqueios são retirados de `errosConsole`, e o leitor Python descarta `recursosBloqueados`. A classificação independe da necessidade daquele recurso. `app/core/tests/smoke_feriado_chromium.js:102-112,194-198`; `app/core/tests/test_smoke_chromium.py:181`.
- A resposta artificial de `/hora/` confere apenas a URL, podendo devolver sucesso inclusive a um POST incorreto. `app/core/tests/test_smoke_chromium.py:109-120`.

**Bloqueia:** a garantia expressa do contrato sobre pedidos necessários não está implementada integralmente.

**Menor correção:** distinguir pedidos necessários, respostas intencionalmente retidas e recursos acessórios. Acrescentar RED de pedido real pendente e de 4xx/5xx com veredito aparentemente positivo.

### B5 — A observação abreviada enfraquece provas de ausência de ação

Os leitores continuam cobrando os mesmos valores, porém várias sondas terminam imediatamente depois do clique. Antes, o valor do nó podia continuar mudando até o fim do orçamento virtual.

Exemplo determinante: uma regressão que agenda um POST indevido 100 ms depois de Cancelar pode escapar da nova leitura. O checkpoint atual é um timer de zero, seguido de observação zero. `app/core/tests/test_smoke_clique_excluir_feriado.py:64-67,80-83,130`.

O mesmo vale para o campo proibido ou vazio nos testes que escrevem `SEM-POST` e encerram imediatamente. O resultado efetivo desse mutante permanece [nao verificado]. [nao verificado]

**Bloqueia:** perde-se a capacidade anterior de observar uma postagem tardia indevida.

**Menor correção:** conservar o checkpoint necessário nos caminhos negativos e plantar mutante de POST atrasado. Nos positivos, concluir a captura de todos os pedidos que a asserção pretende contar.

O censo individual está abaixo.

### B6 — Os observadores de pautas confundem primeira mutação com carga concluída

Cancelar e Feita desligam o observador na primeira alteração de filhos da lista. Uma renderização intermediária pode fazê-los concluir antes da lista definitiva.

- `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:73-86`.
- `app/pautas/tests/test_smoke_clique_pauta_feita.py:75-90`.

No Cancelar, uma lista provisória sem botão satisfaz precisamente o MORDE da pauta já feita. `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:158-165`.

Feita possui uma defesa adicional, exigindo que o botão `cancelar` tenha sido desenhado. `app/pautas/tests/test_smoke_clique_pauta_feita.py:169-175`.

**Bloqueia:** a nova conclusão pode antecipar a medição negativa.

**Menor correção:** observar evidência da aplicação da resposta íntegra e preservar a identidade da pauta medida.

### B7 — Os erros esperados têm quantidade exata e identidade parcial

`confere_erros_console` exige quantidade, ordem, trechos distintos e não vazios. A comparação efetiva é `assertIn`. `app/core/tests/test_smoke_chromium.py:184-192`.

- Supervisores declara os erros HTTP 500 e 502 que efetivamente provoca. `app/core/tests/test_smoke_supervisao_campo.py:466-484`.
- Gaveta do posto provoca o HTTP 500 declarado. `app/core/tests/test_smoke_supervisao_campo.py:525-541`.
- Perda da resposta da troca provoca fechamento do socket, mas aceita qualquer `htmx:afterRequest`, `htmx:sendError` e `ERR_EMPTY_RESPONSE` na sequência prevista, independentemente da rota. `app/core/tests/test_smoke_resolver_portas.py:1155-1158,1208-1212`.

Nenhuma declaração comprovadamente inventada foi encontrada nesses três sítios. A correspondência individual entre evento, pedido e endereço permanece [nao verificado].

**Bloqueia:** outro erro com o mesmo trecho pode substituir aquele provocado pelo cenário e satisfazer a comparação.

**Menor correção:** comparar origem, mensagem e localização, incluindo método e rota nos erros de transporte. Acrescentar mutante de erro correto no endereço errado.

### B8 — O chamador pode sair antes do recolhimento

Quando a construção do processo excede o prazo, o chamador lança a exceção imediatamente. A thread daemon continua responsável por eventual filho tardio. `app/core/tests/smoke_processo.py:23-34,130-148`.

O teste existente exige precisamente que a chamada termine enquanto o construtor ainda está bloqueado. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:25-54`.

Agora o perfil temporário pertence ao contexto do chamador e pode ser removido antes de o lançamento tardio ocorrer. `app/core/tests/test_smoke_chromium.py:167-175`. A ocorrência real de perfil recriado ou processo remanescente permanece [nao verificado].

Além disso, se `NavegadorComPortas` tiver resposta retida, sua asserção pode encobrir a falha original antes de consultar o resultado do processo. `app/core/tests/navegador_com_portas.py:177-178`.

**Bloqueia:** não existe garantia de recolhimento concluído em todos os caminhos de saída.

**Menor correção:** vincular a duração do perfil à thread proprietária do processo e tratar explicitamente o lançamento tardio. Preservar a exceção original ao diagnosticar respostas retidas.

## Conferência dos oito caminhos de término

| Caminho | Resultado pela leitura |
|---|---|
| Página nunca escreve | Vermelho pelo prazo externo. `app/core/tests/smoke_feriado_chromium.js:320-321`; `app/core/tests/smoke_processo.py:73-77`. |
| Publica e depois ocorre erro JS | O evento é coletado enquanto a sessão está aberta. Depois do encerramento é descartado. Os leitores precisam cobrar a lista. `app/core/tests/smoke_feriado_chromium.js:163-198`; `app/core/tests/test_smoke_chromium.py:181`. B5. |
| Veredito de erro | `motivo` e `pronto=false` derrubam a porta. O texto `ERRO: ...` é entregue ao leitor. `app/core/tests/test_smoke_chromium.py:179-181`; `app/core/tests/test_smoke_veredito_encerra.py:201-204`. |
| Pedido necessário sem resposta ou 4xx/5xx | B4. |
| Página navega | Pode devolver `None`, texto novo ou texto provisório. `app/core/tests/smoke_feriado_chromium.js:73-80`. B3. |
| Processo sai antes | Vermelho pelo evento `exit` ou retorno inválido. `app/core/tests/smoke_feriado_chromium.js:159-162`; `app/core/tests/test_smoke_chromium.py:176-180`. |
| Saída parcial | Saída vazia causa `AssertionError`. JSON incompleto causa erro de decodificação. `app/core/tests/test_smoke_chromium.py:176-178`. |
| Resultado de rodada anterior | Perfil, processo e stdout próprios por chamada. Não encontrei caminho de reutilização entre chamadas independentes. `app/core/tests/test_smoke_chromium.py:167-181`. Documento anterior na mesma chamada é B3. |

## Censo individual do x_5

As alterações de x_5 preservam as asserções Python de negócio dos 28 lançadores migrados. As perdas identificadas estão principalmente no momento da medição, conforme B5 e B6. Execução dos contraexemplos adicionais [nao verificado].

| Teste | Cobrança preservada e diferença | [nao verificado]
|---|---|
| `app/core/tests/test_smoke_clique_comunicado_confirmar.py:71,119-147` | POST, ciência, `app=1`, retorno. Termina após captura síncrona. |
| `app/core/tests/test_smoke_clique_comunicado_criar.py:70,111-113` | Publicação e título vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_comunicado_encerrar.py:71,97-117` | Encerra somente o escolhido e ausência de botão. Leitura antecipada. |
| `app/core/tests/test_smoke_clique_console_sininho.py:74,107-126` | Texto, retorno e bloqueio por título vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_criar_setor_ad.py:75,120-134` | Empresa, competência, auditoria e nome vazio. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_criar_usuario_ad.py:76,118-146` | Perfil, grupo, senha e impedimentos. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_feriado_form.py:74,116-137` | Criação, edição e base legal. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_grupo_criar.py:77,116-129` | Nome e membro. Janela negativa reduzida. |
| `app/core/tests/test_smoke_clique_grupo_salvar.py:84,137-148` | Membros alterados e preexistentes. Captura síncrona preservada. |
| `app/core/tests/test_smoke_clique_sindicato_p5h.py:86,134-177` | Checkbox e trilha. Captura síncrona preservada. |
| `app/core/tests/test_smoke_clique_vincular_setor_usuario.py:70,116-122` | Vínculo e impedimentos. Janela negativa reduzida. |
| `app/core/tests/test_selo_popover_acao.py:162-192` | Visibilidade e geometria. Presença cobrada; evento de medição preservado. |
| `app/core/tests/test_smoke_clique_excluir_feriado.py:67,130-135` | Escolha, confirmação e cancelamento. B5. |
| `app/core/tests/test_smoke_clique_ficha_setor_acao.py:71-80,152-177` | Renomear, ativo, excluir e cancelar. B5. |
| `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:71-80,151-172` | Dados, senha e ativo. B5. |
| `app/core/tests/test_smoke_clique_ia_perguntar.py:47-55,99-100,137-141,230-239` | Bolhas, trava e segundo Enter. A conclusão passa a depender da primeira reabilitação do botão. B5. |
| `app/core/tests/test_smoke_clique_quadro_setores_api.py:62-70,140-145` | Concessão, revogação e ausência de setor inativo. Mede a primeira tabela encontrada; possível leitura intermediária. |
| `app/core/tests/test_smoke_retratar_1366.py:55-85,166-181` | Painéis, ações, bordas e scroll. Mede no `toggle`, anteriormente após 30 ms. |
| `app/core/tests/test_tela_do_colab_navegador_chromium.py:28-32,201-213,397-410` | Submissão única, recuperação e onboarding. Escritores e asserções preservados. |
| `app/core/tests/test_volta_ao_contexto_chromium.py:70-87` | Scroll e três envelopes. Escritor e asserções preservados. |
| `app/chamados/tests/test_smoke_clique_regularizacao_add_item.py:83,120-141` | Inclusão, required e lote fechado. Janela negativa reduzida. |
| `app/chamados/tests/test_smoke_clique_regularizacao_criar.py:76,109-125` | Criação e motivo obrigatório. Janela negativa reduzida. |
| `app/chamados/tests/test_smoke_clique_regularizacao_del_item.py:73,125-136` | Remoção exclusiva do dia e lote fechado. Leitura antecipada. |
| `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:77-86,158-165` | POST e proibição de cancelar pauta feita. B4–B6. |
| `app/pautas/tests/test_smoke_clique_pauta_escrever.py:87-105,169-187` | Âncora e ausência de POST. B4–B5. |
| `app/pautas/tests/test_smoke_clique_pauta_feita.py:79-90,152-178` | Destinatária e ausência da ação da remetente. B6. |
| `app/pautas/tests/test_smoke_clique_pauta_lida.py:101-112,238-265` | Rótulo, POST e clique no texto sem POST. Janela negativa reduzida. |
| `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63-73,136-163` | Criação, edição e nome obrigatório. Janela negativa reduzida. |
| As três portas de escala | Continuam antigas. B1. |

Demais alterações do x_5:

- Geofence, círculo de bater e raiz da disputa ganharam marca pendente. `app/core/tests/test_smoke_chromium_fio_geofence.py:58-93`; `app/core/tests/test_circulo_de_bater_geometria.py:73-81`; `app/folha/tests/test_raiz_disputa_col476.py:41-96`.
- Vínculo/calendário ganhou cobrança do pedido e fragmento da fase. `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:417-445`.
- Resolver ganhou barreiras para as respostas concorrentes. `app/core/tests/test_smoke_resolver_portas.py:959-981,1086-1110`.
- Troca de plantão ganhou verificações de trava e recusa. `app/ponto/tests/test_o10d_troca_no_navegador.py:98-165`.
- Drawer atrasado preserva asserções e utiliza o montador comum. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:14,115,140`.

## Protocolo e encerramento

- `renderiza` prepara arquivo, relógio e sonda. `app/core/tests/test_smoke_chromium.py:101-128`.
- `abre` encaminha para a porta comum. Esta recebe arquivo, URI ou HTTP e cria perfil exclusivo. `app/core/tests/test_smoke_chromium.py:131-175`.
- No modo DOM, a página publica pelo observador e o driver lê `innerHTML` do documento principal. A divergência entre condição de publicação e leitura final é B3. `app/core/tests/smoke_feriado_chromium.js:73-80,315-328`.
- A página servida injeta a sonda nas respostas HTML e atende pedidos pelo Client. `app/core/tests/navegador_com_portas.py:111-137`.
- O modo CDP antigo publica o objeto enviado diretamente pelo binding, com prazo interno de 30 s. `app/core/tests/smoke_feriado_chromium.js:128-134,226-229,332-337`.
- No caminho normal, Python cria sessão própria, sinaliza o grupo com SIGKILL e consulta `/proc` até a morte dos membros vivos. `app/core/tests/smoke_processo.py:43-65,79-127`; `app/core/processo_grupo.py:7-9`.
- Chamadas simultâneas recebem perfis e grupos distintos. O servidor HTTP escolhe porta livre e fecha servidor e executor em `finally`. `app/core/tests/test_smoke_chromium.py:167`; `app/core/tests/smoke_processo.py:53`; `app/core/tests/navegador_com_portas.py:141-147,179-193`.
- Processos que tenham saído do grupo, concorrência real e limpeza física de todas as pastas e portas permanecem [nao verificado].

## Fila

### F1 — Prazos curtos remanescentes

Supervisores ainda possui 200 tentativas de 10 ms, vínculo/calendário aproximadamente 2 s, tipo de ausência aproximadamente 1 s e os três cliques de confirmação 50 ms.

`app/core/tests/test_smoke_supervisao_campo.py:46-52`; `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:345-352`; `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:63-65`; `app/core/tests/test_smoke_clique_excluir_feriado.py:61-68`; `app/core/tests/test_smoke_clique_ficha_setor_acao.py:74-81`; `app/core/tests/test_smoke_clique_ficha_usuario_acao.py:74-81`.

**Destino:** construtor dos respectivos testes, distinguindo espera comportamental de prazo de infraestrutura. [nao verificado]

Os 120 s e os dois prazos de 60 s foram preservados. Não há reabertura automática na porta comum. `app/core/tests/smoke_processo.py:14-16`; `app/core/tests/test_smoke_chromium.py:172-175`; `app/core/tests/test_tela_do_colab_navegador_chromium.py:29`; `app/core/tests/test_volta_ao_contexto_chromium.py:72`.

### F2 — Selo não fiscaliza JavaScript

Uma chamada direta a `child_process.spawn` em outro arquivo JS permanece fora do censo, restrito a `.py`. `app/core/tests/test_selo_smoke_processo.py:1443-1448`.

Essa pendência está explicitamente registrada em x_2, na seção **Tempo, ordem e limites do censo**.

**Destino:** extensão do selo existente para JavaScript.

### F3 — Troca de plantão: falta provar respostas invertidas e acessibilidade

O fieldset permanece fora do alvo substituído. A contagem de pedidos do HTMX trava seus controles e remove a trava em `onload`, `onerror`, `onabort` e `ontimeout`. `app/templates/ponto/partials/_troca_de_plantao.html:24,28,35,43`; `app/core/tests/vendor/htmx-1.9.10.min.js:1`.

Os campos de pessoa, data e arquivos ficam fora do alvo. A recusa preserva o formulário e o sucesso substitui deliberadamente a gaveta inteira. `app/templates/ponto/partials/_troca_de_plantao.html:26-43`; `app/ponto/views_troca_de_plantao.py:134-148`.

O teste libera as duas conferências na ordem de chegada. Falta inverter a entrega. Uma resposta antiga entregue por último pode substituir as frases recentes. O servidor protege a gravação comparando `conferida` novamente. `app/ponto/tests/test_o10d_troca_no_navegador.py:121-137`; `app/ponto/views_troca_de_plantao.py:98-100`.

O botão continua nativo, dentro do fieldset, e as recusas conservam `role="alert"`. A navegação efetiva pelo teclado e leitor de tela permanece [nao verificado]. `app/templates/ponto/partials/_troca_de_plantao_conferencia.html:2-8`.

**Destino:** bateria da troca, com resposta invertida, erro de rede na gaveta ainda aberta e teste de foco. Não foi demonstrada regressão nova no template. [nao verificado]

### F4 — Consumidores e comentários antigos

Os consumidores encontrados de `#troca-conferencia`, `#troca-trava`, botão e frases estão no próprio template, na parcial de conferência e nos testes abaixo. [nao verificado]

- `app/templates/ponto/partials/_troca_de_plantao.html:12-43`.
- `app/templates/ponto/partials/_troca_de_plantao_conferencia.html:5-8`.
- `app/ponto/tests/test_o10d_troca_no_navegador.py:99-158`.
- `app/core/tests/test_smoke_resolver_portas.py:1128-1191`.
- `app/ponto/tests/test_o10d_troca_na_tela.py:192,248,273,280,305,326`.

Nenhum consumidor adicional desses seletores foi localizado em `app/static` na busca efet

[truncado em 20000 de 21273 caracteres]

## 27/12 07:34 · sessao 452e5699c388 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar REDs e mutantes | onde: bin/atomicidade_da_porta.py:97

**Selo medido:** total=70 sob_atomic=70 arquivos=28 VIOLACAO=0.

### Decisões

- S-1. Recusa explícita antes da leitura e trava sob `atomic(savepoint=False)`. `app/colaboradores/services/estrutura.py:378`
- S-2. Preservados retorno vazio, ordem das travas, releitura e texto da recusa. `app/colaboradores/services/estrutura.py:376`
- S-3. Docstring declara a duração da trava. `app/colaboradores/services/estrutura.py:371`

### REDs

- R1. Na BASE, espera-se `TransactionManagementError` em vez do `RuntimeError` exigido. `app/colaboradores/tests/test_ligacao_conta.py:248` [nao verificado]
- R2. Verifica a recusa `55P03` durante a transação externa e o sucesso após seu término. Na BASE, a asserção da chamada explícita ao `atomic(savepoint=False)` falha. `app/colaboradores/tests/test_ligacao_conta.py:253` [nao verificado]

### Mutantes para o Code

**M1 — retirar a recusa.** R1 deve capturá-lo. `app/colaboradores/services/estrutura.py:378`

Antes:

```python
    if not transaction.get_connection().in_atomic_block:
        raise RuntimeError('A trava das ligações exige uma transação aberta.')
    linhas = LigacaoConta.objects.filter(colaborador_id__in=pessoas_ids)
```

Depois:

```python
    linhas = LigacaoConta.objects.filter(colaborador_id__in=pessoas_ids)
```

**M2 — retirar o atomic.** R2 deve capturá-lo. `app/colaboradores/services/estrutura.py:384`

Antes:

```python
        with transaction.atomic(savepoint=False):
            travadas.update(ligacoes_vivas(pendentes.select_for_update(of=('self',), no_key=True))
                            .order_by('pk').values_list('pk', flat=True))
            vivas = list(ligacoes_vivas(linhas).order_by('pk'))
```

Depois:

```python
        travadas.update(ligacoes_vivas(pendentes.select_for_update(of=('self',), no_key=True))
                        .order_by('pk').values_list('pk', flat=True))
        vivas = list(ligacoes_vivas(linhas).order_by('pk'))
```

### Diff

- Código +7/−3 linhas. `app/colaboradores/services/estrutura.py:369`
- Testes +25/−1 linhas. `app/colaboradores/tests/test_ligacao_conta.py:9`
- Pendentes de certificação pelo Code: execução dos REDs, mutantes, suite e número de consultas. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:369, testemunha=app/ponto/services/ausencia.py:128, RED=app/colaboradores/tests/test_ligacao_conta.py:248, quem-mais-le=estrutura.py:219 e :438; app/core/views_supervisao_campo.py:235, juizes novos=0, padrao=Single Source of Truth.

## 27/12 07:32 · sessao 3c3f092b266a · - · - · origem=Ronald (tmux)

A3 e A6 enviados ao agente principal, incluindo chamadas diretas, testes, autoridades compartilhadas e choques de arquivos. [nao verificado]

Achado crítico para B2: a fotografia em `REPEATABLE READ` não cobre automaticamente o cache de 60 segundos do catálogo de ausências. O comando deve usar processo dedicado, invalidar o cache pela porta existente após iniciar a fotografia e conservar o mesmo relógio nas leituras. `app/ponto/catalogo/ausencias.py:263-289`, `app/ponto/turnos.py:2678-2696`, `app/escala/servico_jornada.py:348-354`.

A extração exige ajustes pequenos em `resolver.py::fila`, `com_resposta`, `resolver_caso.py::enriquecer_casos` e no apresentador compartilhado. `raiox.py` e `gestao_he.py` podem ser somente consumidos. `app/chamados/services/resolver.py:119-146,177-205`, `app/chamados/services/resolver_caso.py:151-169,381-433`.

Execução dos testes e estado das obras paralelas [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 27/12 07:31 · sessao 1fc1e0e67582 · RELATO-ENXUTO-1212-1305 · construtor · origem=Code

RESUMO: verde | proximo: integrar 1D e certificar RED-CERTO pelo Code | onde: bin/disjuntor.py:1289

**Decisões**

- I-0. DESPACHO preservado integralmente. `bin/disjuntor.py:4153-4166`
- I-1. Restaurados os cinco trechos da main e retirado `_historico_b3_relato`. `bin/disjuntor.py:1228-1406`
- I-2. Registrada a dependência da rotação de conservar a resposta vigente. `bin/disjuntor.py:1289`
- I-3. Adaptado o selo, conservando as cobranças de fotografia, consumo, reprovação posterior, APROVA independente e topo ilegível. `bin/tests/test_b3_solta_sozinho.sh:411-493,2357-2358`

## RED-CERTO

Os motivos e as mortes abaixo são previsões por leitura estática. Execução e certificação pelo Code [nao verificado].

| RED | Caso | Motivo da queda na BASE |
|---|---|---|
| R1 | `c_disparo_alarme` | A escrita intercalada invalida o histórico e deixa `respondidas_no_disparo=None`. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:426-432` |
| R2 | `c_consulta_alarme` | O veto histórico mantém PARADA uma obra com resposta e APROVA elegíveis. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:425,434-437` |
| R3 | `c_resposta_diario` | A resposta presente exclusivamente no diário é reconhecida e libera a obra. Cai no passo 2. `bin/tests/test_b3_solta_sozinho.sh:438-444` |

### Mutantes a plantar pelo Code

Para os três mutantes, restaurar esta costura comum da BASE em `bin/disjuntor.py:1314,1352`. As linhas de contexto são o trecho anterior e as adições constituem o trecho mutado.

```diff
     inteiro = None
+    historico = None
+
+
+def _historico_b3_relato(cam, dados, stat_vivo, chave):
+    """Resposta arquivada so vale em duas leituras iguais, ligadas aos bytes do topo vivo.
+    Fatia 2: resposta retirada do topo vai para o bloco do topo do diario do dia em que saiu.
+    Cada diario conserva a data do nome e o recorte unico do topo."""
+    import io
+    import hook_stop_fila1 as H
+    try:
+        ler = _no_relato().ler_relato
+        f1, f2 = ler(cam), ler(cam)
+    except (OSError, UnicodeError) as erro:
+        print('B3: historico do RELATO: %s' % erro, file=sys.stderr)
+        return None
+    foto = lambda fontes: [(p, linhas, chave(st)) for p, linhas, st in fontes]
+    if (foto(f1) != foto(f2) or chave(f1[0][2]) != chave(stat_vivo)
+            or ''.join(f1[0][1]).encode('utf-8') != dados):
+        print('B3: historico do RELATO instavel: %s' % cam, file=sys.stderr)
+        return None
+    return [(datetime.date.fromisoformat(p.stem), H.bloco_do_topo(io.StringIO(''.join(linhas), newline=None)))
+            for p, linhas, _ in f1[1:]]
```

```diff
+        if b is not None:
+            b.historico = _historico_b3_relato(H.RELATO, d1, s2, chave)
         return (None, None) if b is None else (b, s2.st_mtime_ns / 1e9)
```

**R1 — reintroduzir a exigência histórica na fotografia.** `bin/disjuntor.py:1388-1390`

```diff
-    inteiros = [getattr(o[0], 'inteiro', None) for o in (obs1, obs2)]
-    resp = (lambda ob: sorted({sha for i in inteiros for sha, _a in _resposta_b3(ob, i)[0]})
-            if all(i is not None for i in inteiros) else None)
+    inteiros = [(getattr(o[0], 'inteiro', None), getattr(o[0], 'historico', None)) for o in (obs1, obs2)]
+    resp = (lambda ob: sorted({sha for i, h in inteiros for sha, _a in _resposta_b3(ob, i)[0]})
+            if all(i is not None and h is not None for i, h in inteiros) else None)
```

Morte esperada na cobrança da fotografia vazia `[]`. `bin/tests/test_b3_solta_sozinho.sh:426`

**R2 — reintroduzir o veto histórico na consulta.** `bin/disjuntor.py:1290-1293`

```diff
     inteiro = getattr(topo, 'inteiro', None)
+    historico = getattr(topo, 'historico', None)
     foto = r.get('respondidas_no_disparo')
-    if inteiro is None or not isinstance(foto, list):
+    if inteiro is None or historico is None or not isinstance(foto, list):
         return None
```

Morte esperada na cobrança de LIVRE. `bin/tests/test_b3_solta_sozinho.sh:425,436`

**R3 — reincorporar os diários ao reconhecimento da resposta.** `bin/disjuntor.py:1294`

```diff
     resp, aberta = _resposta_b3(obra, inteiro)
+    dia = datetime.datetime.fromtimestamp(float(r.get('disparado_em') or 0)).date()
+    for d, bloco in getattr(topo, 'historico', None) or ():
+        if d >= dia:
+            resp.extend(_resposta_b3(obra, bloco)[0])
```

Morte esperada na cobrança de PARADA com resposta exclusivamente arquivada. `bin/tests/test_b3_solta_sozinho.sh:443-444`

## Diferença restante contra a main

Conferida contra `442d1ab8ed296112d676beeaeb94643c8ef562e7`, em `bin/disjuntor.py`.

| Linha | Diferença | Motivo para conservar |
|---|---|---|
| 1289 | Comentário da fatia 2 | I-2 |
| 4156 | Recusa de link simbólico | I-0, proteção do leitor |
| 4158 | `try:` | I-0, leitura comum |
| 4159 | `_no_relato().ler_relato(cam)` | I-0, DESPACHO histórico |
| 4160 | Tratamento de erro de leitura | I-0 |
| 4161 | Registro do erro | I-0 |
| 4162 | `return False` | I-0 |
| 4163 | União dos textos das fontes | I-0 |

Foram substituídas as três linhas antigas da main referentes à validação e leitura do DESPACHO. Total restante contra a main: **+8/−3**. `bin/disjuntor.py:1289,4156-4163`

## Inventário e diff

- 84 casos, 84 controles, 102 mutantes e 26 autoprovas.
- Partes com 27, 30 e 27 casos reais.
- Inventário, autoprovas de agregação e registro dos casos atualizados. `bin/tests/test_b3_solta_sozinho.sh:44,202-209,1646,1931-1955`
- Retirados os dois mutantes exclusivos da funcionalidade histórica extinta. Conservado o mutante de consumo, que continua cobrando o passo 4. `bin/tests/test_b3_solta_sozinho.sh:457-458,2357`

| Arquivo | Adições | Remoções |
|---|---:|---:|
| `bin/disjuntor.py` | 21 | 48 |
| `bin/tests/test_b3_solta_sozinho.sh` | 45 | 33 |
| **Total** | **66** | **81** |

Teto desta volta respeitado, conforme `CLAUDE.md:277-281`. Saldo global de adições da fatia [nao verificado].

## Saldo para a fatia 2

- Conservar a resposta vigente até liberação ou consumo pelo B3. `bin/disjuntor.py:1289,1990`
- Resolver a identidade temporal dos avais antes de retirar respostas do topo. `bin/disjuntor.py:1248-1280`
- Permanecem os demais itens da fila do laudo x_2, inclusive proveniência dos RCs, estabilidade dos diários, higiene pública, PROVA e retenção. Aceite da rotação e leitores externos [nao verificado].

## Conferência

HEAD confirmado em `5adb8b016a1083314b12211232faa32c0790643f`. Diff limpo de erros de whitespace, sintaxe Bash e AST conferidas. Alterações restritas aos dois arquivos autorizados.

Execução dos REDs, mutantes, selo, suíte, integração 1D e aceite final [nao verificado]. [nao verificado]

LEI-AKITA: padrao=n/a (instrumento). `bin/disjuntor.py:1282-1300`

## 27/12 07:30 · sessao 895f935721f8 · - · - · origem=Ronald (tmux)

**A4 — selos e portões.**

- `app/core/tests/test_contract_escritores_estado.py:15-39,179-219` — declarar carimbos e estados exclusivos em `ESCRITORES`, usando nomes específicos da projeção. O varredor cobra escritor efetivamente existente e ausência de terceiros.
- `app/core/portas.py:40-100,123` — cadastrar ambas as entidades em `FAMILIA_DE` e `PORTAS`.
- `app/core/tests/test_censo_escritas.py:298-358` — modelos registrados no Django, portas existentes no disco e censo real.
- `app/chamados/tests/test_chokepoint_chamado_gate.py:350-418` — zero escritas fora da porta, teto e allowlist vazios.
- `app/core/contratos_estruturais.py:501-506` — conservar a célula verde de escritor único da família chamado, incorporando provas novas à idempotência existente de `app/chamados/tests/test_porta_chamado_e3.py:42-91`. `app/core/tests/test_selo_contratos_estruturais.py:67-105,133-168` cobra testes existentes, exceções vazias e prova de idempotência.
- `app/ponto/tests/test_carimbo_acompanha_a_escrita.py:69-76,141-213` — coerência de carimbos nas escritas em lote.
- `app/chamados/tests/test_contract_left_join.py:12-36` — consultas respeitam o contrato de relações reversas.
- `app/chamados/tests/test_e4b_c12_selo.py:121-169` — inventário nominal das migrations que escrevem estado do chamado. Migration puramente aditiva conserva esse inventário.
- `app/chamados/migrations/0062_pergunta_no_aparelho.py:5-20` — precedente de tabela nova sem restrição FK na origem. Próxima migration proposta `0063_lista_resolver`, com as duas tabelas e seus próprios índices.
- `app/chamados/tests/test_contract_crons.py:229-255` — comando manual declarado no `FORA_DE_PIPELINE`, em `app/config/crons.py:843`, pela sessão, conforme `CLAUDE.md:331-334`.
- `bin/sombra_regras_pessoais.py:162-180,234-239` — nomes contendo motivo, resposta ou pergunta entram no inventário. Isenção documentada somente para códigos, referências e carimbos. Texto livre e erro arbitrário exigem máscara, conforme linhas 82-99,123-129.
- `bin/inventario_pessoal_dos_modelos.py:46-93`, `bin/tests/test_inventario_pessoal_no_commit.sh:43-65`, `bin/sombra_selo_pessoal.py:23-36`, `bin/sombra.sh:396-439` — cobertura estrutural e efetiva da máscara.
- `app/chamados/services/foto_e4b.py:18-29,281,320`, `app/chamados/tests/test_e4b_c4v7_memoria.py:434-441` — incluir avisos na fotografia fechada quando a fatia 3 ligar escritores reais.

**Molde da reconstrução.** Trava advisory de sessão por schema, com chave própria, obtida antes da fotografia e liberada em `finally`, conforme `app/chamados/reconciliador.py:1548-1577`. Fotografia por transação durável e `REPEATABLE READ`, seca com `READ ONLY`, seguindo `app/chamados/management/commands/medir_ramo_slot_celula.py:264-279`. Aplicação e publicação única na mesma transação. `app/ponto/services/he_pendente_lavrado.py:238-311` oferece o molde da substituição individual, retirada e serialização. `app/folha/management/commands/lavrar_retrato_folha.py:33-81` fornece o molde da simulação padrão e aplicação explícita.

O escritor deve ler os retratos da HE, porque `apurar_lote` pode revogar decisões pelas portas originais. `app/ponto/services/he_pendente_lavrado.py:186-214`. O relógio precisa chegar inclusive à HE, pois `app/chamados/views.py:846-860` hoje usa `localdate()` próprio. A autoridade aceita `hoje` externo em `app/ponto/services/gestao_he.py:459-493`.

**Concorrência.** `TransactionTestCase`, conexão própria e sincronização por eventos, conforme `app/ponto/tests/test_o10d_troca_duas_conexoes.py:28-86`; prova de trava real com `NOWAIT`, conforme `app/ponto/tests/test_o273_recusa_do_sistema_envelhece.py:399-438`. Verificação da fotografia seca e ausência de DML em `app/chamados/tests/test_medir_ramo_slot_celula.py:94-105`.

**Perguntas de lei: zero.**

1. Autoridade e versão respondidas pela L-121, L-123 e O-PROJECOES. `app/docs/LEIS.md:144,146`, `app/docs/PLANO-PADROES.md:11,28-34`.
2. Caso entregue permanece identidade de leitura, conforme o aval anexado e as regras sobre folha. `app/docs/LEIS.md:127,160-161`.
3. Permissão de HE já definida. `app/chamados/views.py:846-860`, `app/chamados/views_resolver.py:40-43`.
4. Última resposta obedece à L-130, com referência e instante. `app/docs/LEIS.md:153`, `app/docs/PLANO-PADROES.md:44-50`, `app/docs/CORTES.md:2504`.
5. Falha de aviso e preservação do fato respondidas pela L-030 e pelo aval. `app/docs/LEIS.md:78`, `app/docs/PLANO-PADROES.md:10`, `app/docs/CORTES.md:2481`.
6. Limites de dados, escopo e atos definidos pelo estudo e pela emenda. `app/docs/CORTES.md:2498-2507`.
7. Ordem dada em x_1, compatível com o rito de mão única e dossiê. `CLAUDE.md:163-177,203-207,331-334`, `.claude/skills/fila-e-dossie/SKILL.md:34`, `.claude/skills/raias-e-pouso/SKILL.md:36-39`.

**Produção.** Conferir tamanho lógico e físico, duração da reconstrução, planos da migration, travas nas tabelas existentes e reversibilidade, sem dados individuais. Os números reais permanecem [nao verificado]. Reversão pelo deploy de código anterior com tabelas novas isoladas, preservando a possibilidade de reconstrução. Reversão física da migration apenas após cessar seus leitores e escritores, com ensaio em sombra. Precedentes `CLAUDE.md:170-177`, `bin/deploy.sh:166-187,287-295`.

_7426 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
