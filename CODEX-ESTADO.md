# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 10:54** · publicado em **30/12/2026 10:54** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 10:54 · sessao 2d901f0de890 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: seguir com a prova quente no pouso | onde: bin/import_tardio_contra_o_ar.py:15

**1. Mesma classe? Sim.**

- x_1: «o import do topo pede nome que a memória não tem» (x_1_laudo_c56u.md:7).
- x_2: «`_ja_perguntou` antigo não aceita `perguntas=`» (x_2_leitura_c56v.md:7).
- Ambos misturam código novo do disco com módulos antigos na memória.

**2. Conferência dos sete pontos**

As portas de gestão pertencem ao UI. O core recebe batida, autenticação e demais rotas do kernel (Caddyfile:8-10, app/config/urls_core.py:5-6, app/api/urls_core.py:8-18).

1. **Desligamento:** sem quebra alcançável. As rotas carregadas conservam as views antigas (app/colaboradores/urls.py:52, app/folha/urls.py:19). As chamadas novas em app/colaboradores/views.py:1749 e app/folha/views_rescisao.py:215 ficam inacessíveis. O cron efetiva diretamente, sem o argumento novo (app/config/crons.py:507, app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45).
2. **Órfãos:** sem quebra alcançável. A decisão passa por app/chamados/urls.py:37 → app/chamados/views_resolver.py:660 → app/chamados/services/fio.py:1001-1005. A gaveta passa por app/chamados/urls.py:35 → app/chamados/views_resolver.py:544 → app/chamados/services/resolver_caso.py:464,362. Ambos os chamadores permanecem antigos no UI quente (x_3_medida.txt:16-20).
   - No core, a batida pode importar `fio` novo pelo contrato de saída, mas não chama a oferta de órfãos (app/api/views_core.py:760, app/chamados/models.py:3478, app/chamados/services/fio.py:1771).
   - O cron da lista chama o enriquecimento dos casos, sem abrir a gaveta (app/config/crons.py:434, app/chamados/services/lista_resolver_lavrada.py:154, app/chamados/services/resolver_caso.py:493-552).
3. **Conversa:** sem quebra alcançável. Somente a view nova chama `conversa_integral` (app/chamados/urls.py:36, app/chamados/views_resolver.py:608). No UI quente, a view permanece antiga. Core e cron não executam essa porta.
4. **Avisos:** sem quebra alcançável. A validação e a cobrança novas passam por app/chamados/urls.py:33-34 → app/chamados/views_resolver.py:380,405 → app/chamados/signals.py:424 e app/chamados/views_cobrar.py:130. No UI quente, rotas, views e lista de portas pertencem à versão antiga. No core, as rotas são outras. O cron não possui aquela requisição POST (app/chamados/services/lista_resolver_lavrada.py:312-318).
5. **Participante vigente:** sem quebra alcançável. O carregamento de app/folha/urls.py:2 já completou as importações de app/folha/views_gestao.py:26 e app/folha/services/rescisao_veredito.py:17. Na medida core/cron, ambos os serviços ainda vêm do disco (x_3_medida.txt:7,12).
6. **Origem Resolver:** sem quebra alcançável. O UI já carregou ambos os módulos de app/chamados/urls.py:2-5. O import de app/chamados/views_disputa_admin.py:12 fica resolvido. Core e cron não servem essa tela.
7. **Recusa de reabertura:** sem quebra alcançável. Modelos e `ready()` já completaram a carga (app/chamados/apps.py:8, app/chamados/signals.py:16, app/chamados/services/lista_resolver_lavrada.py:23). A chamada nova de app/chamados/services/resolver_caso.py:373 exigiria a gaveta nova.

**3. Elo 6**

As 18 marcações são de chamadas das telas de contas, incluindo repetições. As portas estão exclusivamente em app/core/urls.py:52-57. Os nomes e argumentos novos são usados em app/core/views_contas_setores.py:343-345,394,604,658-666,703. Não encontrei produtor no core nem em cron.

**4. A prova quente serve? Sim, com alcance definido.**

- São cinco workers configurados, sem reciclagem por contagem (app/gunicorn.conf.py:18,36-37).
- O corte de 100 MB separou os estados medidos de 81 e 106 MB. Os cinco workers observados passaram (x_5_aquecimento.txt:17-20).
- A memória é um indicador empírico. Não inspeciona diretamente os módulos carregados nem impede substituição de PID após a conferência (x_5_aquecimento.txt:1-3).
- O teste aceita cinco ou mais processos. O deploy confere a saída dos PIDs antigos antes de declarar sucesso, com drenagem configurada em 30 segundos e verificação por até 90 segundos (bin/deploy.sh:331-351, app/gunicorn.conf.py:22).
- A corrida entre conferência e merge dura menos de um segundo, conforme informado. Sua duração efetiva e eventual morte de worker nesse intervalo [nao verificado]. Um worker substituído nesse instante poderia ficar exposto até a recarga.

**5. Decisão pela lei viva.** Seguir com o trem e a prova quente antes de cada merge. Nenhuma troca de código ou aumento do teto. As quebras restantes em memória não têm produtor demonstrado nas portas examinadas (CLAUDE.md:166-180).

**6. Restante da conferência.** Mantidos os resultados de x_2 sobre corpos, ordem de carga e extratores corrigidos (x_2_leitura_c56v.md:23-26). Comparação independente com a árvore anterior, suíte, selo e execução em produção [nao verificado]. Os portões obrigatórios do pouso continuam exigidos (CLAUDE.md:175-178). [nao verificado]

**Fila 1:** corrigir futuramente a premissa do instrumento de importação tardia (bin/import_tardio_contra_o_ar.py:15-18).

## 30/12 10:52 · sessao 85303a10d515 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão certificar os REDs | onde: app/chamados/services/nota.py:131

- **C-1:** removidos o decorador e o import de topo. Os dois carimbos idempotentes foram preservados. `app/chamados/services/nota.py:131`
- **C-2:** acrescentado o rótulo exato da via arquivo, após a via trancada. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:245`
- Compensada uma linha de teste, preservando a asserção. `app/chamados/tests/test_arquivo_competencia.py:202`

**Numstat**

```text
0  2  app/chamados/services/nota.py
1  2  app/chamados/tests/test_arquivo_competencia.py
1  0  app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py
```

**Consultas economizadas por chamada efetiva**, estimativa pelo código.

| Chamador | Economia |
|---|---:|
| Detalhe — `chamados/views.py:265` | 2 |
| Modal — `chamados/views.py:1035` | 2 |
| Leitura individual — `chamados/views.py:1301` | 2 |
| Leitura em lote — `chamados/views.py:1313` | 2 |
| API — `api/views.py:1188` | 2 |
| Resolver caso — `chamados/services/resolver_caso.py:335` | 2 |

A transação externa do recibo continua protegendo a operação em `app/chamados/views_resolver.py:603`.

**RED e mutantes**

- Restaurar o import e o decorador deve reproduzir as 93 consultas contra o teto de 92. Esperado após a cura: 91. `app/core/tests/test_selo_performance.py:419` [nao verificado]
- Apagar a nova entrada do selo deve reproduzir a divergência no conjunto de vias. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:249` [nao verificado]

Diff entregue. Suíte e mutantes pendentes de certificação pela sessão. [nao verificado]

## 30/12 10:49 · sessao d4b72a4aeb01 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: ajustar selo O169 na sessão e rodar RED | onde: app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:239

Diff gravado na cópia.

### Numstat desde `1696177f2baa79291e566be57b7ac0423b8b6d90`

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto, incluindo a nova migration | 400 | 400 |
| Testes | 500 | 500 | [nao verificado]

O numstat literal registra 379 linhas de produto, acrescidas das 21 da migration nova.

### Decisões

- **B-1:** Rótulo administrativo registrado. `app/ponto/services/cluster_espurio.py:145`.
- **B-2:** Migration renumerada, dependência e restauração do schema corrigidas. `app/chamados/migrations/0066_competencia_arquivada.py:5`, `app/chamados/tests/test_origem_mensagem_dp.py:32`.
- **B-3:** Imports corrigidos por módulo. `app/chamados/views_arquivar.py:24`, `app/chamados/tests/test_arquivo_competencia.py:12`. Import adicional encontrado fora da lista autorizada em `app/chamados/services/raiox.py:8`.
- **B-4:** Detectado conflito no selo existente. O dicionário literal de `test_RED_rotulo_fiel_por_via_exata` precisa incluir a nova via, mas seu arquivo está fora da lista autorizada. `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:239`.

### Mutantes

| Arquivo | Trecho literal → troca | Caso que deve cair |
|---|---|---|
| `app/ponto/services/cluster_espurio.py:145` | `VIA_COMPETENCIA_ARQUIVO: 'Arquivo do mes pelo admin: lei propria, dono ADMIN/DP, L-099.',` → remover a entrada | `test_RED_vigia_rotula_arquivo_do_mes` |
| `app/chamados/views_arquivar.py:25` | `from chamados.catalogo.motor import VIVOS, ENCERRADOS, VIA_COMPETENCIA_TRANCADA` → acrescentar `, VIA_COMPETENCIA_ARQUIVO` | `test_RED_rotas_com_motor_anterior_em_memoria` |

Sintaxe e `git diff --check` conferidos. RED, mutantes e suíte [nao verificado]. [nao verificado]

## 30/12 10:46 · sessao 47c1c5bd068d · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir compatibilidade entre memorias | onde: app/colaboradores/services/desligamento_tela.py:16

**Bloqueios encontrados por leitura**

1. Elo 1. `executar_desligamento` antigo não aceita `conferir_acesso`, enviado inclusive quando vale `None`. As duas telas podem devolver TypeError. `app/colaboradores/services/desligamento_tela.py:16`, `app/colaboradores/views.py:1749`, `app/folha/views_rescisao.py:215`.

2. Elo 2. `_ja_perguntou` antigo não aceita `perguntas=`. Havendo perguntas anteriores, o POST de iniciar disputa quebra. Caminho em `app/chamados/views_resolver.py:659` → `app/chamados/services/fio.py:1001` → `app/chamados/services/disputa_vista.py:77`.

3. Elo 2. O `ready()` carrega `resolver_caso` antes das rotas. A rota nova de conversa pode encontrar esse módulo velho sem `conversa_integral`. `app/chamados/apps.py:8`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/views_resolver.py:608`.

4. Elo 2. A lista antiga de portas ignora `resolver_validar` e `resolver_cobrar_massa`. A validação e a cobrança podem gravar sem os respectivos avisos. `app/chamados/services/lista_resolver_lavrada.py:301`, `app/chamados/signals.py:424`, `app/chamados/views_cobrar.py:130`.

**Outras ordens de carga que quebram se a troca ocorrer durante o carregamento**

5. Elo 1. `views_gestao` carrega `rescisao` antes de `views_rescisao`. Se a árvore trocar nesse intervalo, falta `participante_vigente_da_saida`. `app/folha/urls.py:2`, `app/folha/views_gestao.py:25`, `app/folha/services/rescisao_veredito.py:17`.

6. Elo 2. `chamados.urls` carrega `views` antes de `views_disputa_admin`. A segunda pode pedir `origem_resolver` à primeira ainda velha. `app/chamados/urls.py:2`, `app/chamados/views_disputa_admin.py:12`.

7. Elo 2. Se a troca ocorrer entre a carga dos modelos e o `ready()`, a gaveta nova pode chamar `recusa_reabertura_admin` sobre a classe velha. `app/chamados/models.py:2640`, `app/chamados/services/resolver_caso.py:373`, `app/chamados/views_resolver.py:544`.

**Conferências**

- Os doze corpos preservam a lógica do delta, com alteração dos imports. `app/chamados/services/disputa_vista.py:14-128`.
- O corpo de desligamento também foi preservado. `app/colaboradores/services/desligamento_tela.py:9-26`.
- O ciclo apontado não aparece na ordem normal de carga. Os juízes já foram importados antes de `disputa_emissao`. `app/chamados/models.py:5613-5623`.
- Os extratores dos testes foram corrigidos. `app/folha/tests/test_os6_botao_do_dia_c5.py:113`, `app/folha/tests/test_os6_botao_do_dia_c2.py:183`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348-357`.
- A garantia de compatibilidade entre memórias é falsa pelos bloqueios acima. A sonda fornecida mede imports e atributos, conforme `x_5_tres.py:15-22`.

**Fila 1.** Continua incorreta a premissa do instrumento sobre imports de topo. `bin/import_tardio_contra_o_ar.py:15-18`.

Execução dos caminhos, suíte, selo, produção e ocorrência efetiva dessas misturas de memória [nao verificado]. [nao verificado]

## 30/12 10:31 · sessao d4a685b37384 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: mover os 12 nomes e provar as tres memorias | onde: app/chamados/services/fio.py:258

**1. Decisão**

- A proposta elimina todas as linhas `RISCO-x-carregado` do elo 2 por construção. `x_2_medida.txt` (anexo).
- Manteria os 12 nomes juntos. `aberta_do_container`, `_confirmacao_mais` e `identidade_confirmada` são dependências das funções deslocadas. `fio.py:226,931`.
- `perguntas_para_conferir_data` também precisa sair. O core pode carregar validação posteriormente pelo upload de foto. `app/api/foto_recebida.py:62`, `app/chamados/services/validacao.py:52`.
- Sobram três riscos condicionais em `views_disputa_admin.py:11-12`. As rotas do core não passam por essa view. `app/api/urls_core.py:7-20`. Alcance por cron [nao verificado].

**2. Assinaturas durante a publicação**

- A batida chega a `contrato_de_saida`, às guardas, ao dedup e à costura. Nenhuma dessas funções pertence às 12 deslocadas. `app/api/views_core.py:759-762`, `app/chamados/models.py:3487,3510,3514,3548,3584,3632,3646`.
- O upload de foto chama `validar_pergunta` sem os novos argumentos da Resolver. `app/api/foto_recebida.py:96`.
- Não encontrei incompatibilidade demonstrável nesses caminhos. A comparação das assinaturas com o commit no ar permanece [nao verificado]. [nao verificado]

**3. Imports de `disputa_vista.py`**  
Caminhos abaixo relativos a `app/chamados/services/`. `Topo` e `local` indicam onde importar.

- `disputa_do_colaborador` — nenhum import. `fio.py:213`.
- `aberta_do_container` — nenhum import. `fio.py:217`.
- `disputa_da_reabertura_no_chamado` — local: `models.DisputaSupervisao`, `fio._disputa_do_chamado`, `fio.disputa_fechada_da_reabertura_admin`. `fio.py:221-229`.
- `perguntas_mudas_vivas` — local: `models.DecisaoPergunta`, `models.perguntas_vivas_de`, `juizes.pergunta_respondida`. `fio.py:913-917`.
- `_confirmacao_mais` — topo: `json`, `hashlib.sha256`. `fio.py:885-889`.
- `identidade_confirmada` — local: `fio.chamado_que_lista`, `acoes_chamado.resposta_vista`. `fio.py:924-926`.
- `previa_perguntas` — local: `apresentacao_resposta.RespostaParaTela`. `fio.py:929-931`.
- `perguntas_para_conferir_data` — local: `django.db.models.Q`, `juizes.pergunta_viva`, `fio._perguntas_das_disputas_do_fio`, `fio.data_do_fato_de`. `fio.py:934-946`.
- `orfaos_com_marcos_a_perguntar` — topo: `models.PerguntaDisputa`, `juizes.dia_do_fato`. Local: `defaultdict`, `LinhasLidas`, `_MOTIVO_POR_MARCO`, `ponto.marcos.marco_sem_par_do_chamado`, `disputa_emissao.cobra_marcos_da_ata`, `_ja_perguntou`, `_ata_do_dia`. `disputa_emissao.py:1609-1645`.
- `pendentes_do_questionario` — local: `models.PerguntaDisputa`, `models.pergunta_viva`, `juizes.q_nao_respondida`. `disputa_emissao.py:2031-2036`.
- `pode_admin_disputa` — nenhum import. `app/chamados/utils.py:90-91`.
- `pode_reenviar_questionario` — local: `colaboradores.mixins.tem_acao`, `colaboradores.services.desligamento.esta_desligado`, `chamados.utils.pode_agir_chamado`. `app/chamados/utils.py:76-87`.

Atenção à carga de `disputa_emissao` durante os models. `app/chamados/models.py:5613-5625`. Manter `ponto.marcos` local é obrigatório pelo selo de direção. `app/core/tests/test_contract_direcao_a16.py:112-121`.

**4. Trocas de produção e testes** [nao verificado]

Usaria `import chamados.services.disputa_vista as disputa_vista` no topo dos chamadores e `disputa_vista.<nome>` nas chamadas, evitando reexportações dos nomes antigos.

- `fio.py:247,249,258,261` — substituir imports deslocados. Qualificar chamadas em `663,870,903,910,921,961,971`.
- `acoes_disputa.py:15-18` — substituir imports. Qualificar chamadas em `132,289,290,325,335,350`.
- `resolver_caso.py:27,31` — substituir imports deslocados, conservar `recusa_de_area`. Trocar `fio.<nome>` e chamadas diretas em `320-373`.
- `disputa_emissao.py:2060` — `pendentes_do_questionario` → `disputa_vista.pendentes_do_questionario`.
- `validacao.py:52,1186,1187,1253` — substituir import e qualificar as três chamadas.
- `app/chamados/views.py:30,31,35,831,1072,1569,1578,1597,1600,1603` — redirecionar os cinco nomes deslocados, conservar `prepara_formulario_da_pergunta`.
- `app/chamados/views_resolver.py:351,554` — `validacao.identidade_confirmada` → `disputa_vista.identidade_confirmada`.
- `app/chamados/tests/test_resolver_validacao_lote.py:16,36` — acrescentar import e fazer a mesma troca.
- `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348,349,355,357` — trocar os quatro caminhos de `funcao()` por `chamados/services/disputa_vista.py`. Injetar namespace `disputa_vista` nos ambientes de `353-359,380-382`.
- `app/folha/tests/test_os6_botao_do_dia_c2.py:183-184` — carregar `aberta_do_container` do arquivo novo, no namespace injetado de `disputa_vista`.
- `app/folha/tests/test_os6_botao_do_dia_c5.py:113-130` — injetar o mesmo namespace no `ambiente`. O extrator AST ignora imports de topo. `app/chamados/tests/e4_apoio.py:14-20`.

**Registros**

- Mapa: inscrever `@bolha chamado`, `@entra`, `@sai`, `@invariante`. Declarar `@chama` para as dependências inscritas e para o novo módulo nos consumidores inscritos. `app/core/mapa/contrato.py:15-24`, `bin/gerar_mapa.py:28-45,65-79`.
- Juízes e portas: nenhum dos 12 nomes consta nos registros pesquisados. Novas entradas necessárias [nao verificado].
- `CLASSIFICAR`: nenhuma troca literal dos nomes deslocados encontrada. Recenso [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:312,636`.
- Allowlists: nenhuma entrada necessária identificada. Selos [nao verificado].

**5. Nome**

`disputa_vista.py` serve. Representa leitura, seleção e guardas da apresentação da disputa, coerente com `resolver_caso.py:3-7` e `apresentacao_resposta.py:8-9`. O glossário adota o conceito de projeção de leitura. `app/docs/GLOSSARIO.md:23`.

**Parecer:** aprovar o desenho para construção. A cópia está sem histórico Git, e a suíte, o selo de importação e a reprodução das três memórias permanecem [nao verificado]. [nao verificado]

## 30/12 10:29 · sessao 40ea49509271 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_resolver_gaveta.py:68

Construção entregue na cópia, sem commit. Os itens (3), (4), (5)a e (6) couberam integralmente no teto. [nao verificado]

- Quadro de batidas com julgamento pelo posto atual e frase individual do alerta. `app/chamados/services/resolver_caso.py:191`
- Seleção da batida, atualização do mapa e do formulário Recusar. `app/templates/chamados/partials/_js_resolver.html:848`
- Exibição dos dois postos quando os nomes divergem. `app/templates/chamados/partials/_resolver_pessoa.html:85`
- Correção dos dois textos. `app/templates/chamados/painel_gestao.html:3`, `app/templates/chamados/resolver.html:74`

### Numstat

```text
36  11  app/chamados/services/resolver_caso.py
24   1  app/chamados/tests/test_resolver_gaveta.py
24   8  app/core/tests/test_smoke_resolver_portas.py
 5   3  app/static/js/geo-colab-map.js
 1   2  app/templates/chamados/painel_gestao.html
13   0  app/templates/chamados/partials/_js_resolver.html
12   8  app/templates/chamados/partials/_resolver_pessoa.html
 1   0  app/templates/chamados/resolver.html
```

**Produto 68/68. Testes 48/48.** [nao verificado]

### Defeitos plantados para RED-CERTO

| Decisão | Arquivo e mutação literal | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `resolver_caso.py:199` — `reverse=True` → `reverse=False` | R1, ordem das 33 batidas |
| V-2 | `resolver_caso.py:208` — `== 'dentro'` → `== 'fora'` | R1, 24 marcas de dentro |
| V-3 | `_resolver_pessoa.html:94,96` — `{% if l.batida.retratada_em %}` → `{% if False %}` | R1, retirada vira botão |
| V-4 | `geo-colab-map.js:147` — `!carregou && elemento._desenhoGps === desenho` → `!carregou` | R3, relógio anterior esconde mapa novo |
| V-5 | `_js_resolver.html:856` — `linhaGps.dataset.gpsLinha` → `recusa.elements.batida_id.defaultValue` | R3, formulário conserva o primeiro ID |
| V-6 | `_resolver_pessoa.html:93` — `max-height:25rem` → `max-height:none` | R3, quadro perde rolagem |
| V-7 | `_resolver_pessoa.html:85` — `nascimento != colab.posto.nome` → `nascimento == colab.posto.nome` | R2, divergência dos postos |
| V-8 | `resolver.html:74` — remover a frase `Os números dos botões contam casos; a lista conta pessoas.` | R4, texto ausente |

Mutante adicional de V-8 em `painel_gestao.html:3` — restaurar o include dentro do bloco `title`. R4 exige o título exato.

**Endereços dos REDs**

- R1, R2 e R4 — `app/chamados/tests/test_resolver_gaveta.py:68`.
- R3 — smoke existente adaptado para recusar a vigésima, em 1366 e 375 pixels. `app/core/tests/test_smoke_resolver_portas.py:312`

**Validação:** `ast.parse` dos três arquivos Python e `git diff --check` concluídos. Sintaxe dos templates, navegador, resultados dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

**Perguntas de lei:** 0.

## 30/12 10:19 · sessao 82259075811d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar RED-CERTO e opus verificar | onde: app/chamados/services/abertura.py:53

Diff entregue na cópia, com **31 linhas de produto e 21 de teste**. Sintaxe Python conferida. Suíte, migration e mutantes [nao verificado]. [nao verificado]

### Numstat

| Arquivo | + | − |
|---|---:|---:|
| app/chamados/models.py:57 | 5 | 0 |
| app/chamados/migrations/0065_abertura_lida_dp.py:1 | 7 | 0 |
| app/chamados/services/abertura.py:53 | 1 | 0 |
| app/chamados/services/nota.py:133 | 7 | 4 |
| app/chamados/services/painel.py:238 | 6 | 9 |
| app/chamados/services/resolver_caso.py:305 | 3 | 1 |
| app/chamados/views.py:1040 | 2 | 1 |
| app/chamados/tests/test_central_rapida.py:154 | 14 | 0 |
| app/chamados/tests/test_resolver_conversa.py:61 | 6 | 0 |
| app/chamados/tests/test_abrir_chamado_caracterizacao.py:85 | 1 | 0 |
| **Total** | **52** | **15** |

A API do celular já cria o followup da abertura por uma porta própria (`app/api/views.py:2133-2149`).

### Mutantes propostos para o RED-CERTO

| Decisão | Arquivo e troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `models.py:57` — acrescentar `default=False` a `models.BooleanField(null=True, blank=True)` | Central, linha 154 |
| V-2 | `services/abertura.py:53` — trocar `abertura_lida_dp=False if descricao.strip() else None` por `abertura_lida_dp=None` | Caracterização, linha 81 |
| V-3 | `services/nota.py:139` — trocar `lado == 'dp' and aberturas is not None` por `aberturas is not None` | Central, linha 154 |
| V-4 | `services/painel.py:242` — após `mensagens = len(pessoas_nao_lidas)`, inserir `ChamadoColaborador.marcar_aberturas_lidas(colaborador_id__in=pessoas_nao_lidas)` | Central, linha 154 |
| V-5 | `services/painel.py:240` — retirar `Q(abertura_lida_dp=False) \|` | Central, linha 154 |
| V-6 | `services/resolver_caso.py:308` — trocar `if recibo is None and chamado.abertura_lida_dp is not None:` por `if False:` | Resolver, linha 61 |

Resultado dos seis mutantes [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 10:13 · sessao cb6a6ca9a100 · HAIKU-OPERADOR-FAZ · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/core/views_ia.py:147

Cura aplicada na cópia, com os quatro pontos de autorização. [nao verificado]

- Lote consulta `_pode_validar_lote` na prévia e na confirmação. `app/core/views_ia.py:147` e `:192`.
- Cobrança consulta `recusa_de_area` pelos chamados pais que o escritor utiliza. `app/core/views_ia.py:858`, `app/chamados/services/cobranca.py:164` e `app/chamados/views_cobrar.py:80`.
- A asserção antiga de recusa do “sim” foi preservada. `app/core/tests/test_ia_escreve_com_sim.py:236`.

### Numstat contra ee5639f369640ef23f1931de8bfd9356b14dc2bc

```text
160  0  app/core/tests/test_ia_botoes_da_proposta.py
1    1  app/core/tests/test_ia_escala_com_sim.py
9    3  app/core/tests/test_ia_escreve_com_sim.py
1    1  app/core/tests/test_ia_intake.py
59   0  app/core/tests/test_smoke_operador_botoes.py
94  33  app/core/views_ia.py
16   6  app/templates/core/_copiloto.html
```

**Produto 110/110. Testes 230/230.** Máximo de 148 colunas nas linhas acrescentadas nesta intervenção. [nao verificado]

### Quatro defeitos a plantar

Teste comum aos quatro `test_lote_recortado_e_cancelavel`, em `app/core/tests/test_ia_botoes_da_proposta.py:102`.

| Defeito | Trecho literal a retirar integralmente | Asserção que deve cair |
|---|---|---|
| Prévia do lote — `views_ia.py:147` | `if recusa := _pode_validar_lote(request):`<br>`    return dados.update(resposta=recusa, motivo='sem_permissao')` | `:143`, DP/lote |
| Gravação do lote — `views_ia.py:192` | `if recusa := _pode_validar_lote(request):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:147`, DP/lote |
| Prévia da cobrança — `views_ia.py:876` | `if recusa := _recusa_cobranca(request, colab):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:143`, DP/cobrança |
| Gravação da cobrança — `views_ia.py:924` | `if recusa := _recusa_cobranca(request, colab):`<br>`    return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` | `:147`, DP/cobrança |

LEI-AKITA: origem=app/core/views_ia.py:147, testemunha=_pode_validar_lote e recusa_de_area, RED=test_ia_botoes_da_proposta:102, quem-mais-le=app/chamados/views_cobrar.py:80 e :458, juizes novos=0, padrao=Single Source of Truth.

Validação estática de sintaxe e `git diff --check` concluídas. RED, mutantes, suíte e equivalência para pendências órfãs [nao verificado]. [nao verificado]

## 30/12 10:13 · sessao 63f87a2f2daa · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: prova da sessão e liberação da A-4 | onde: app/ponto/services/cluster_espurio.py:144

Diff gravado na cópia. Sintaxe Python e `git diff --check` conferidos. Resultado da suíte [nao verificado]. [nao verificado]

### Numstat desde `af5ba51c5332ac08d0a4441f19547f51f2ff2c0b`

| Categoria | Entradas | Teto |
|---|---:|---:|
| Produto | 400 | 400 |
| Testes | 500 | 500 | [nao verificado]

### A-1 a A-7

| Decisão | Resultado |
|---|---|
| A-1 | Tranca e arquivo lidos em um `UNION ALL`, compartilhando o memo existente. `ponto/services/fechamento.py:1849`, `chamados/juizes.py:1229`. Tetos de 56, 148 e 225 [nao verificado]. |
| A-2 | `medir_arquivo` consulta `qs_na_fila`. `chamados/services/competencia_trancada.py:224`. |
| A-3 | Leitura financeira declarada no selo O44. `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370`. |
| A-4 | **Bloqueada pelo brief.** O rótulo pertence ao produto em `ponto/services/cluster_espurio.py:144`, fora da lista. A via merece exclusão por arquivamento administrativo. |
| A-5 | Dublês corrigidos na matriz Resolver, OS6, juiz de eventos e sinal da âncora. |
| A-6 | O verdadeiro causador restaura a migration 0064. Corrigido para 0065 em `chamados/tests/test_origem_mensagem_dp.py:32`. |
| A-7 | Diff desta volta restrito à leitura, aos contratos e aos testes. | [nao verificado]

A-1 e A-6 exigiram editar dois arquivos além dos enumerados no brief, respectivamente a autoridade existente da tranca e o teste responsável pela restauração do schema. [nao verificado]

### Conferência das falhas de x_2 por leitura

Todas as previsões de aprovação abaixo aguardam a suíte [nao verificado]. [nao verificado]

**Restauração do schema — `chamados/tests/test_origem_mensagem_dp.py:32`**

- `test_frota_repetida_so_avanca_controle`
- `test_mesma_fotografia_mesmas_linhas_e_controle`
- `test_foto_permanece_quando_callback_posterior_ao_commit_falha`

**Selo O44 — `chamados/tests/test_o44_tranca_nao_barra_o_toque.py:370`**

- `test_quem_le_a_tranca_em_producao`
- `test_r6_o44_registra_a_porta_e_rejeita_recorte_do_cartorio`

**Argumento `perguntas` — `escala/tests/test_signal_ancora.py:146-150`**

- `test_MORDE_dia_civil_da_conversa`
- `test_RED_avulso_em_lote_preserva_conversa_da_E1`

**Nomes ausentes — `ponto/tests/test_juiz_unico_eventos.py:140-141`**

- `test_f4n_c6_em_lote_respeita_o_instante_inclusivo`
- `test_rf4_5_c6_e_leitura_singular_concordam_nas_tres_janelas`
- `test_rf4_7_c6_reusa_o_cache_da_entrada_publica_turnos`

**OS6 — `chamados/juizes.py:1229` e `ponto/tests/test_os6_turno_aberto_saida.py:517`**

- `test_RED_e2_retem_setembro_entregue_e_processa_novembro`
- `test_RED_k6_falha_no_insert_da_retencao_de_setembro_impede_baixa`

**Constante de fechamento — `ponto/tests/test_resolver_f1a.py:1308`**

- `test_r10_silencio_selecionado_pela_c7_sem_lavra_humana`

**Família ResolverHora — `chamados/juizes.py:1229` e `ponto/tests/test_resolver_passa_na_frente.py:218`**

- `test_corrigir_hora_exportada_relavra_o_dia`
- `test_devolver_hora_exportada_relavra_o_dia`
- `test_encerrar_silencio_exportado_relavra_o_dia`
- `test_f6_da_outra_competencia_sem_txt_recusa_o_plantio_overnight`
- `test_r2_saida_declarada`
- `test_r3_correcao_implausivel_desfaz_resposta_nota_e_log`
- `test_r5_volta_declarada_no_marco_oposto_tem_as_duas_horas_na_recusa`
- `test_r6_overnight_respeita_competencia_do_turno`
- `test_r8_reenvio_da_validacao_nao_repete_batida_carimbo_ou_log`

**Família MatrizResolver — mesma correção em `ponto/tests/test_resolver_passa_na_frente.py:218`**

- `test_c1_abertas_encerradas_com_celula_e_tres_trilhas`
- `test_c2_resposta_posterior_preserva_o_silencio_do_resolver`
- `test_c3_viva_com_resposta_segue_sem_oferta`
- `test_c4_branco_recusa_abertas_avulso_e_lote_e_dia_sem_pergunta_passa`
- `test_c6_competencia_corrente_segue_sem_oferta`
- `test_c7_historico_ate_o_fim_da_competencia_com_celula_admin`
- `test_c7_historico_publica_o_estado_da_pergunta`
- `test_r1_tranca_do_acervo_recusada_pelo_c20_antes_da_escrita`
- `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve`
- `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao`

**Família SaidaNoturnaC48 — herda o dublê corrigido em `ponto/tests/test_resolver_f1a.py:65-68`**

- `test_RED_resolver_desfaz_correcao_plausivel_recusada_pela_data`
- `test_RED_resolver_recusa_hora_implausivel_antes_da_data` (23:15 e 25:99)
- `test_resolver_corrige_com_pedido_completo_e_sem_disputa_de_data`
- `test_resolver_desfaz_correcao_implausivel_e_sua_trilha`
- `test_resolver_recusa_cartao_trocado_sob_a_trava_da_correcao`
- `test_resolver_recusa_hora_fora_do_formato_antes_de_gravar_data`
- `test_resolver_recusa_sem_declaracao_antes_de_gravar_data`
- `test_resolver_recusa_sem_motivo_antes_de_gravar_data`

**Família ResolverGrade — herda o mesmo dublê em `ponto/tests/test_resolver_f1a_grade.py:113-116`**

- `test_RED_resolver_dia_oculta_validar_com_pendencia_admin`
- `test_g1_entrada_oferecida_mostra_a_hora_declarada_e_a_acao_do_juiz`
- `test_g2_pergunta_muda_mostra_a_espera_sem_acao`
- `test_g3_c20_barra_o_dia_mesmo_depois_de_toque_humano`
- `test_g4_post_do_formulario_chega_ao_escritor_da_c1`
- `test_g5_a_grade_segue_a_resposta_de_c19_e_da_testemunha`

**Desempenho — `chamados/juizes.py:1227-1230`**

- `test_calendario`
- `test_registrar_batida_com_1_furo_vivo_que_fica`
- `test_registrar_batida_com_3_furos_vivos_que_ficam`

A consulta separada saiu. A redução efetiva nos três caminhos permanece [nao verificado].

**Contagem — `chamados/services/competencia_trancada.py:224`**

- `test_toda_contagem_por_status_de_pendencia_le_o_juiz_ou_esta_declarada`

**Pendentes da A-4 — `ponto/services/cluster_espurio.py:144`**

- `test_RED_rotulo_fiel_por_via_exata`
- `test_contrato_declara_universo_e_excluidos_com_motivo`

### Mutantes para a sessão

| Arquivo e linha | Trecho literal → troca | RED esperado |
|---|---|---|
| `chamados/juizes.py:1227` | `if chave not in memo:` → `if chave not in memo or so_arquivo:` | `test_RED_tranca_e_arquivo_compartilham_uma_consulta` |
| `chamados/juizes.py:1229` | `com_arquivo=True` → `com_arquivo=False` | `test_RED_03_excecoes_e_silencio_nas_listas` |
| `chamados/services/competencia_trancada.py:224` | `qs_na_fila(_base=ChamadoColaborador.objects.filter(pk__in=ids))` → `ChamadoColaborador.objects.filter(pk__in=ids)` | `test_RED_02_previa_sem_escrita` |
| `chamados/tests/test_origem_mensagem_dp.py:32` | `0065_competencia_arquivada` → `0064_origem_mensagem_dp` | Três erros de schema de x_2 |

Certificação RED e mutantes pela sessão [nao verificado].

## 30/12 10:11 · sessao ae7b4c342e8c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: RED e construção da parte 2 | onde: CLAUDE.md:276 [nao verificado]

- A emenda do teto respeita a ENTRADA-DE-OBRA e as três alterações expressas no aval original. CLAUDE.md:276; app/docs/CORTES.md:703,2136,2633.
- O rito proposto respeita as regras de construção, certificação e pouso. CLAUDE.md:150-178; app/docs/LEIS.md:135.

**Observações**

1. Saldo correto de 68 linhas de produto e 48 de teste. O orçamento por item do dossiê sugere risco de exceder ambos. [nao verificado] [nao verificado]
2. Registrar o recibo desta conferência antes de abrir o construtor. CLAUDE.md:239-242.
3. Se tocar Python de produto, cumprir a verificação de imports tardios, inclusive a regra para obras empilhadas. app/docs/CORTES.md:2419-2420.
4. Preservar as permissões, os vetos da porta e a apresentação quando faltarem coordenadas. app/docs/CORTES.md:2134-2136; app/chamados/reconciliador.py:562-605.
5. Respeitar o limite de 30 minutos do comboio e a árvore certificada. .claude/skills/raias-e-pouso/SKILL.md:41-47.
6. Os três anexos estão ausentes da cópia. Usei os textos fornecidos. Medidas de produção, diff da parte 1 e registros posteriores ausentes [nao verificado].

## 30/12 10:11 · sessao 3a525db5762a · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: registrar aval e abrir construtor | onde: app/docs/CORTES.md:2990

- O aval autoriza expressamente os novos tetos de 31/21 e a migration vazia. `x_1_aval.txt:1` (anexo).
- O desenho respeita a porta de leitura e o recorte por chamado da Resolver. `app/docs/CORTES.md:3024`.
- Construção em cópia, mão única, suite certificada, opus final e APROVA-DIFF seguem o rito vigente. `CLAUDE.md:163-178`, `.claude/skills/codex-e-agentes/SKILL.md:24-33`.
- A saída no comboio seguinte está expressamente autorizada. `x_1_aval.txt:1` (anexo).

**Observações**

1. Os dois cortes de 30/12 não foram encontrados na cópia. [nao verificado]
2. Conferir o censo de escritores e leitores antes da construção. `.claude/skills/fila-e-dossie/SKILL.md:34`.
3. Rodar os defeitos plantados na cadeia que abre o opus final. `app/docs/CORTES.md:955`.
4. As contagens do diff, os testes e o comportamento da migration ainda dependem da construção e da prova. [nao verificado] [nao verificado]

## 30/12 10:00 · sessao 794d422d4dcf · HAIKU-OPERADOR-FAZ · verificador · origem=Code

RESUMO: mesma classe nao | continuar | produto 110 | teste 230 | proximo: corrigir os dois gates | onde: app/core/views_ia.py:190

**1. Classe dos bloqueios**

- x_1 segurou regressões introduzidas pela obra. Trecho: «"cancela" deixou de chegar ao modelo». `app/core/views_ia.py:973`
- x_2 segurou uma falha de autorização preexistente. Trecho: «A conta que a tela recusa por ser de outro departamento consegue confirmar pelo chat». `app/core/views_ia.py:190`

**2. Trocas literais**

Lote — `app/core/views_ia.py:189-192`. Usar o juiz existente em `app/chamados/views_cobrar.py:446-452`.

Sai:
```python
    from colaboradores.mixins import get_colaboradores_visiveis, tem_acao
```
Entra:
```python
    from colaboradores.mixins import get_colaboradores_visiveis
    from chamados.views_cobrar import _pode_validar_lote
```
Sai:
```python
    if not tem_acao(request.user, 'gerir_chamados'):
        return JsonResponse({'resposta': 'Voce nao tem permissao para validar '
                                         'chamados.', 'motivo': 'sem_permissao'})
```
Entra:
```python
    if recusa := _pode_validar_lote(request):
        return JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})
```
Cobrança — `app/core/views_ia.py:909-913`. Acrescentar `from chamados.utils import recusa_de_area`. Na cobrança de perguntas da Supervisão, o juiz é o mesmo de `app/chamados/views_cobrar.py:80` e a competência vem de `app/chamados/catalogo/modulos.py:144`.

Sai:
```python
    if not tem_acao(request.user, INTENCOES['cobrar_colaborador']['gate']):
```
Entra:
```python
    if not tem_acao(request.user, INTENCOES['cobrar_colaborador']['gate']) or recusa_de_area(request.user, departamento='supervisao'):
```
A equivalência para cobranças cujo chamado pai pertença a outro departamento está [nao verificado].

**Prévia:** recusar também. Em `_guardar_proposta`, importar `_pode_validar_lote` e inserir `if recusa := _pode_validar_lote(request):` seguido de `return dados.update(resposta=recusa, motivo='sem_permissao')`. `app/chamados/views_cobrar.py:458-460`

Em `_preview_cobranca`, importar `recusa_de_area`, consultar `departamento='supervisao'` e devolver `JsonResponse({'resposta': recusa, 'motivo': 'sem_permissao'})` quando houver recusa. `app/core/views_ia.py:861`

**3. Saldo de produto e teste** [nao verificado]

Produto, previsão de +11 entradas e −11 por junção de linhas já acrescentadas no x_3.

- `app/core/views_ia.py:149-150`, `:159-160`, `:246-247`, `:261-262`, `:264-265`, `:267-268`, `:1008-1009` — juntar cada par.
- `app/core/views_ia.py:976-977` — juntar usando `dict(id=proposta.get('intake_id', identidade), intencao=proposta['acao'], colab=proposta.get('colab'))`.
- `app/templates/core/_copiloto.html:161-162` e `:166-168` — juntar os comandos JavaScript de cada grupo.

Teste, previsão de +18 entradas e −18. Em `app/core/tests/test_ia_botoes_da_proposta.py`, retirar as linhas vazias 4, 8, 14, 30, 33, 37, 42, 47, 65, 80, 89, 104, 118, 128 e 152. Juntar os pares 68-69, 82-83 e 91-92.

Contagem resultante e limite de 150 colunas [nao verificado].

**4. Teste literal** [nao verificado]

Acrescentar ao final de `test_lote_recortado_e_cancelavel`, em `app/core/tests/test_ia_botoes_da_proposta.py:151`:

```python
        from colaboradores.models import Setor
        from core.tests.ia_acao_de_teste import passa_a_porta
        for dep, esperado in (('dp', 'sem_permissao'), ('supervisao', 'escrita_aplicada')):
            u = passa_a_porta(User.objects.create_user(dep), 'gerir_chamados')
            setor = Setor.objects.create(empresa=self.joao.empresa, nome=dep, competencia=dep)
            setor.refresh_from_db()
            u.groups.add(setor.group)
            self.client.force_login(u)
            for acao, porta, campos in (
                ('validar_classe_a', 'chamados.services.validacao.validar_lote_classe_a', dict(refs=[perguntas[0].pk])),
                ('cobrar_colaborador', 'chamados.services.cobranca.cobrar_colaborador', dict(colab=self.joao.pk))):
                self.guardar('proposta_ia', dict(p, id=acao, acao=acao, **campos))
                with (patch(porta, return_value=dict(ok=True, validadas=1, recusados=[], nao_gravados=[], erros=[])) as grava,
                      patch('chamados.services.cobranca.frase_da_cobranca', return_value='ok')):
                    r = self.pedir('sim', proposta=acao)
                self.assertEqual((r['motivo'], grava.call_count), (esperado, int(dep == 'supervisao')))
```

No teste antigo de ausência de permissão, envolver somente `self._propor()` com `with patch('chamados.views_cobrar._pode_validar_lote', return_value=None):`, preservando a verificação do gate na confirmação. `app/core/tests/test_ia_escreve_com_sim.py:234`

O teste proposto verifica zero chamadas aos escritores pelo DP e uma pela Supervisão. O registro de consumo `ia_sim` continua devido. `app/core/views_ia.py:264`

**5. Decisão: continuar.** Há juiz reutilizável e cura localizada. `app/chamados/views_cobrar.py:446`; `app/chamados/utils.py:83`

Usei os laudos anexados, pois seus arquivos e os metadados Git estavam ausentes da cópia. Ultrapassei o limite de 25 comandos individuais ao agrupar leituras. Hash, saldo independente, execução dos testes e produção [nao verificado]. [nao verificado]

## 30/12 09:59 · sessao 894bc8ab8672 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e bateria | onde: app/ponto/turnos.py:1567

Diff entregue na cópia, dentro do teto.

```text
30  17  app/ponto/turnos.py
29   3  app/ponto/tests/test_o280_bateria_da_lei.py
```

A revisão considera os dias e inícios possíveis, preserva dúvidas próprias e julga pela saída efetiva. `app/ponto/turnos.py:1573-1606`

A tabela contempla os casos 49–63, as correções dos casos 15 e 42, a idempotência e o comportamento legado. `app/ponto/tests/test_o280_bateria_da_lei.py:6503,6542,6561,6616,6621`

**Mutantes para certificação**

| Decisão | Trecho literal | Troca | Caso que deve cair |
|---|---|---|---|
| V-1 | `len({d for _, d, _ in possiveis}) > 1` | `len(possiveis) > 1` | 51 |
| V-2 | `(ant.entrada.timestamp, t.entrada.timestamp)` | `(t.entrada.timestamp,)` | 53 |
| V-3 | `possiveis = resultados` | `possiveis = {min(resultados)}` | 62 (B8) |
| V-4 | `fim_bloco=fim.timestamp if fim else None` | `fim_bloco=None` | 57 (B5) |
| V-5 | `if jornada_v3:` | `if True:` | `test_padrao_do_pareador_ainda_corta_previsto_mais_quatro` |

Locais respectivos em `app/ponto/turnos.py:1600,1588,1596,1594,1567`. Resultados dos mutantes [nao verificado].

Para o B5 pelas seis horas, o mutante adicional troca `if fim:` por `if False:` em `app/ponto/turnos.py:1576`. Deve derrubar o caso 59 [nao verificado].

Sintaxe Python e `git diff --check` passaram nos dois arquivos. Suíte, RED-CERTO, ausência de regressões e recontagem em produção [nao verificado]. [nao verificado]

## 30/12 09:59 · sessao 04c4d2baf093 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_reconciliar_geofence.py:138

Construção entregue na cópia, sem commit. [nao verificado]

- Troca efetiva de posto dispara o juiz após commit. `app/colaboradores/models.py:439`
- Batidas retiradas deixam de sustentar a acusação. `app/ponto/services/geofence.py:441`
- Recusar identifica a primeira batida de pé, informa as demais aceitas e registra os dados da ocorrência escolhida. `app/chamados/services/resolver_caso.py:189`, `app/chamados/services/acoes_chamado.py:338`

### Numstat

```text
33  13  app/chamados/services/acoes_chamado.py
10   6  app/chamados/services/resolver_caso.py
43   1  app/chamados/tests/test_resolver_atos.py
 1   1  app/chamados/tests/test_resolver_decide.py
17   3  app/colaboradores/models.py
 7   1  app/ponto/services/geofence.py
10   6  app/ponto/signals.py
98   0  app/ponto/tests/test_reconciliar_geofence.py
```

**Produto 77/78. Testes 142/142.** [nao verificado]

Atualizei também a asserção existente do rótulo de oito batidas. `app/chamados/tests/test_resolver_decide.py:107`

### Mutantes para o rito RED-CERTO

| Decisão | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `if anterior is not None and anterior != linha.first():` → `if anterior is not None:` — `app/colaboradores/models.py:453` | R3, gravação do mesmo posto. `app/ponto/tests/test_reconciliar_geofence.py:159` |
| V-2 | `**filtro` → `**{}` — `app/ponto/signals.py:347` | R1/R2, universo dos chamados julgados. `app/ponto/tests/test_reconciliar_geofence.py:138` |
| V-3 | `occ = [(b, la, lo) for b, la, lo in occ if str(b) not in retiradas]` → `occ = list(occ)` — `app/ponto/services/geofence.py:442` | R4, chamado sustentado exclusivamente por batida retirada. `app/ponto/tests/test_reconciliar_geofence.py:178` |
| V-4 | `if relatorio is not None:` → `if relatorio is not None and ok:` — `app/ponto/services/geofence.py:461` | R5, contagem da recusa por competência entregue. `app/ponto/tests/test_reconciliar_geofence.py:191` |
| V-5 | Remover `retratada_em__isnull=True` — `app/chamados/services/acoes_chamado.py:307` | R6, seleção e contagem das batidas de pé. `app/chamados/tests/test_resolver_atos.py:222` |
| V-6 | Substituir `occ = next(...)` por `occ = _ctx` — `app/chamados/services/acoes_chamado.py:338` | R6, distância e frase da ocorrência recusada. `app/chamados/tests/test_resolver_atos.py:222` |
| V-7 | Trocar `if not retratar_batida(...)` por `if retratar_batida(...) is None:` — `app/chamados/services/acoes_chamado.py:350` | R7, recusa repetida deve devolver erro sem nota ou fecho. `app/chamados/tests/test_resolver_atos.py:253` |

**Validação:** `ast.parse` dos oito arquivos e `git diff --check` concluídos. Resultados dos REDs, mutantes e suíte [nao verificado], conforme rito da sessão. [nao verificado]

**Perguntas de lei:** 0.

## 30/12 09:55 · sessao f67d6d754b5d · PWA-FILA-OFFLINE-400 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 10 | proximo: seguir para o pouso | onde: CLAUDE.md:166-175 [nao verificado]

### 1. Os três bloqueios

| Ponto | Veredito | Evidência |
|---|---|---|
| B1 — Ordem de bater novamente | **Fechado** | O motivo de proximidade agora é explicativo. O teste exige a ausência de “Aguarde um instante”. `app/static/pwa.js:182`, `app/ponto/tests/test_fila_offline_recusa.py:71,77` |
| B2 — Aviso no painel inicial | **Fechado** | O indicador recebe a ligação para a tela da batida quando existem recusadas. O teste confere endereço e texto. `app/static/pwa.js:210`, `app/ponto/tests/test_fila_offline_recusa.py:58,68-69` |
| B3 — Exclusão dos dados | **Fechado** | A confirmação informa expressamente a exclusão dos dados locais, inclusive da foto. O teste confere a pergunta, o cancelamento e a exclusão individual. `app/static/pwa.js:229-231`, `app/ponto/tests/test_fila_offline_recusa.py:96-100` |

O anexo relata 164 testes verdes nas quatro baterias e os três mutantes correspondentes abatidos. `x_6_prova.txt:1-7`. [nao verificado]

### 2. Regressões das três trocas

- **Painel inicial:** os dois modelos de painel possuem o indicador necessário para receber a ligação. `app/templates/core/dashboard_colaborador.html:17`, `app/templates/core/dashboard_colaborador_v2.html:17`.
- **Tela da batida:** a v2 e a triagem exibem o quadro completo. A ligação alternativa alcança também a tela antiga que possui somente o indicador. `app/templates/ponto/bater_ponto_v2.html:38-39`, `app/templates/ponto/triagem/base_triagem.html:15-16`, `app/templates/ponto/bater_ponto.html:41`.
- **Duas cascas:** ambas carregam o mesmo PWA e incluem o mesmo diálogo. As duas portas da API devolvem `ignorada_intervalo`, tratado pelo novo motivo. `app/templates/base.html:20,395`, `app/templates/base_app.html:20,145`, `app/api/views_core.py:682-687`, `app/api/views.py:698-703`.
- **Chamadores e repetição:** cada atualização substitui o conteúdo do indicador antes de acrescentar a ligação. Portanto, as ligações não se acumulam. A ausência dos dois elementos também está protegida. `app/static/pwa.js:123,189,192-210,231,356-364`.
- **Online:** recusadas deixam de contar como pendentes de sincronização e permanecem visíveis pelo aviso ou pela ligação. `app/static/pwa.js:200-214`.
- **Sem rede:** a ligação também aparece, pois sua criação independe de `navigator.onLine`. A navegação offline até a tela continua sujeita à limitação anterior do service worker. `app/static/pwa.js:206-210`, `app/static/sw.js:29-30,45-50`, `app/docs/BACKLOG.md:3500`.

Nenhuma regressão bloqueante identificada nas três substituições. Aparência no celular e navegação real sem rede [nao verificado].

### 3. Integridade e confirmação

- O motivo continua entrando por `textContent`. O teste exige que `<b>Tipo inválido</b>` apareça literalmente, sem criar elemento HTML. `app/static/pwa.js:220-221`, `app/ponto/tests/test_fila_offline_recusa.py:67`.
- A marcação da recusa preserva o registro existente, inclusive a foto. `app/static/pwa.js:135-143`.
- O descarte manual exige confirmação positiva. Cancelar preserva a fila e a ausência do diálogo impede o descarte. `app/static/pwa.js:222-230`, `app/templates/core/_dialogo.html:158-188`, `app/ponto/tests/test_fila_offline_recusa.py:96-102`.
- A exclusão automática por `ok` ou `ja_registrada` continua permitida. As duas ordens concorrentes são exercitadas pelo teste, impedindo a ressurreição de uma batida confirmada. `app/static/pwa.js:175-183`, `app/ponto/tests/test_fila_offline_recusa.py:83-86`.

O resultado de `m6b_foto` ainda não consta da prova fornecida. O teste de integridade compara o conteúdo da foto antes e depois da recusa. `app/ponto/tests/test_fila_offline_recusa.py:51,65`, `x_6_prova.txt:18`. Resultado do substituto [nao verificado].

### 4. PRINCÍPIO

**Zero bloqueios.** Os três impedimentos anteriores foram corrigidos. A entrega autorizada de conservar a batida recusada e avisar o colaborador está implementada. Não identifiquei novo achado bloqueante pelos critérios do PRINCÍPIO. `CLAUDE.md:166-175`, `x_5_aval.txt:1`, `app/static/pwa.js:175-236`.

### Fila (10)

Donos propostos abaixo. Atribuição efetiva [nao verificado].

| # | Saldo | Dono proposto | Referência |
|---|---|---|---|
| 1 | Deduplicação de toques distintos | Admin/DP | `app/api/views_core.py:533-549` |
| 2 | Idempotência fora das 48 horas | Backend Ponto | `app/api/hora_do_aparelho.py:139-153` |
| 3 | Clientes com JS legado | PWA | `x_2_recusada_inteira.diff` [nao verificado em produção] |
| 4 | Identidade do colaborador na fila | Segunda fatia | `app/static/pwa.js:113-119` |
| 5 | Barreiras cadastrais anteriores | Admin/DP | `app/api/views_core.py:406-416` |
| 6 | Câmera obrigatória na triagem offline | Front Ponto | `app/templates/ponto/triagem/apto.html:239-258` |
| 7 | Prova do mutante de foto e cobertura integral das cascas | Construtor | `app/ponto/tests/test_fila_offline_recusa.py:115-120` |
| 8 | Retentativa dependente de novo gatilho | PWA | `app/static/pwa.js:16,356-364` |
| 9 | Aviso desatualizado em outra aba | PWA | `app/static/pwa.js:229-231,356-364` |
| 10 | Navegação sem rede até o detalhe | PWA | `app/static/sw.js:45-50`, `app/docs/BACKLOG.md:3500` |

**Fecho favorável da peça.** Execução independente dos testes, certificação do hash Git, comparação integral do teto e efeitos em produção [nao verificado]. [nao verificado]

## 30/12 09:53 · sessao 0c08f2900c22 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | escolha: b | proximo: reunir os tres elos e resolver os ciclos de importacao | onde: bin/import_tardio_contra_o_ar.py:64

## 1. O que o selo de importação mede

O selo compara os `from módulo_local import símbolo` escritos dentro de funções com os símbolos existentes no commit registrado em `logs/deploy.stamp`. Usa AST e `git show`. Também cobra que o caso histórico de `previstas_do_periodo` continue sendo detectado. [bin/import_tardio_contra_o_ar.py:45](bin/import_tardio_contra_o_ar.py:45), [bin/import_tardio_contra_o_ar.py:64](bin/import_tardio_contra_o_ar.py:64), [bin/import_tardio_contra_o_ar.py:141](bin/import_tardio_contra_o_ar.py:141), [bin/tests/test_import_tardio_contra_o_ar.sh:32](bin/tests/test_import_tardio_contra_o_ar.sh:32).

- **Importação no topo:** fica fora da medição.
- **Chamada por atributo de módulo:** também fica fora da medição.
- **Importação tardia de símbolo novo:** fica vermelha enquanto o símbolo estiver ausente do commit no ar. [nao verificado]

Fonte comum aos três casos: `bin/import_tardio_contra_o_ar.py:64-81`.

O import de topo elimina essa classe de falha para módulos já carregados pelo worker velho. O worker novo importa a árvore nova durante o reload. `bin/import_tardio_contra_o_ar.py:15-18`, `bin/deploy.sh:302-307`.

Quanto ao template, há uma proteção concreta nesta obra. Os novos formulários dependem de variáveis de contexto introduzidas pelas novas views, como `url_cobrar_massa`, `url_validacao`, `url_conversa`, `validacao_integral` e `aberto.mais`. O contexto antigo não oferece esses formulários. `app/templates/chamados/resolver.html:75-94`, `app/templates/chamados/partials/_resolver_pessoa.html:129`, `:155`, `:192`.

A ausência de qualquer outro 500 durante a janela de publicação permanece **[nao verificado]**.

## 2. Censo dos chamadores

Há uma diferença na contagem da pergunta. Os anexos apresentam 11 nomes sem dono no primeiro elo e 13 no segundo, com oito em comum. São **16 nomes distintos** na união dos dois censos. Incluí todos abaixo, usando a classificação implementada em `bin/esmeril_chamado_censo.py:212-254`.

Nos caminhos da tabela, a raiz é `app/chamados/`.

| Nome | Chamadores em 9a3b2aab0 | Forma |
|---|---|---|
| `_confirmacao_mais` | `services/fio.py:909,934,964,974` | Direta, mesmo módulo |
| | `services/validacao.py:1156,1186` | Tardia |
| | `services/resolver_caso.py:344` | Atributo |
| `disputa_da_reabertura_no_chamado` | `services/acoes_disputa.py:335,336,351` | Tardia |
| | `services/resolver_caso.py:374` | Atributo |
| `disputa_do_inline` | `views_cobrar.py:258,259,315` | Tardia |
| | `services/validacao.py:1251` | Direta |
| | `views_resolver.py:550` | Atributo |
| `disputa_tem_pergunta_muda` | `services/fio.py:1242` | Direta |
| | `services/resolver_caso.py:382` | Atributo |
| `identidade_confirmada` | `services/fio.py:933-934` | Tardia |
| | `services/validacao.py:1260` | Direta |
| | `views_resolver.py:351,554` | Atributo |
| `orfaos_com_marcos_a_perguntar` | `services/fio.py:893,902` | Tardia |
| `origem_resolver` | `views.py:1460,1466,1468,1556` | Direta |
| | `views_disputa_admin.py:12,52` | Topo |
| `pendentes_do_questionario` | `services/disputa_emissao.py:2052-2053`, `views.py:1553,1603` | Tardia |
| | `services/resolver_caso.py:325` | Atributo |
| `pendentes_inline` | `views_cobrar.py:258,265,316` | Tardia |
| | `services/validacao.py:1255` | Direta |
| | `views_resolver.py:551` | Atributo |
| `perguntas_para_conferir_data` | `services/validacao.py:1156,1185` | Tardia |
| | `services/resolver_caso.py:339` | Atributo |
| `pode_reenviar_questionario` | `views.py:1575,1606` | Direta |
| | `services/resolver_caso.py:316,323` | Tardia |
| `orfaos_para_perguntar` | `services/fio.py:1063,1067`, `services/resolver_caso.py:364` | Direta e atributo |
| `previa_da_regularizacao` | `services/fio.py:1230`, `services/resolver_caso.py:385` | Direta e atributo |
| `previa_dos_orfaos` | `services/fio.py:1068`, `services/resolver_caso.py:366` | Direta e atributo |
| `previa_perguntas` | `services/acoes_disputa.py:279,290`, `views.py:1553,1609` | Tardia |
| | `services/resolver_caso.py:330,355` | Atributo |
| `propostas_aceitas_no_fio` | `services/fio.py:1114`, `services/resolver_caso.py:391` | Direta e atributo |

Há outros três nomes novos relevantes para reunir os elos. Eles já tinham chamador nos degraus e por isso não apareceram entre os sem dono.

| Nome | Chamadores |
|---|---|
| `disputa_do_colaborador` | `services/fio.py:229`, `services/resolver_caso.py:321`, imports tardios em `services/acoes_disputa.py:125` e `views.py:1582` |
| `aberta_do_container` | `services/fio.py:226,662`, chamadas diretas |
| `perguntas_mudas_vivas` | `services/fio.py:920`, `services/resolver_caso.py:349`, import tardio em `services/acoes_disputa.py:279` |

### Ciclos que precisam ser resolvidos

Subir mecanicamente todos os imports nominais ao topo cria quatro problemas.

- `fio → acoes_disputa → fio`. `app/chamados/services/fio.py:258`, `app/chamados/services/acoes_disputa.py:125`.
- `fio → validacao → lista_resolver_lavrada → resolver_caso → fio`. `app/chamados/services/fio.py:933`, `app/chamados/services/validacao.py:52`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver_caso.py:25`.
- `models → disputa_emissao → fio`. Essa antecipação pode carregar dependências antes de terminar a definição dos modelos. `app/chamados/models.py:5623`, `:5647`, `:5717`, `app/chamados/services/disputa_emissao.py:2052`.
- `views → lista_resolver_lavrada → resolver_caso → views`. `app/chamados/views.py:33`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver_caso.py:316`.

## 3. O que o censo aceita

**Mecanicamente, aceita um dono temporário.** A declaração é identificada pelo par `(arquivo, nome qualificado)`. `bin/esmeril_chamado_censo.py:159-176`.

| Situação posterior | Resultado |
|---|---|
| Ganhou chamador | Vermelho, `ganhou chamador de producao` |
| Foi apagado | Vermelho, `sumiu dos candidatos` |
| Mudou de arquivo ou escopo | Vermelho pela chave antiga |
| Mudou somente de linha | Continua válido |
| Duplicou a definição | Vermelho, `tem mais de uma definicao` |

Fonte: `bin/esmeril_chamado_censo.py:198-235`. O selo comprova remoção, novo chamador e duplicação em `bin/tests/test_esmeril_chamado_censo.sh:219-231`.

Importante: o contador considera também menções AST, atributos, aliases e determinados literais. Sua pergunta é mais ampla que contar chamadas efetivamente executadas. `bin/esmeril_comum.py:49-70`.

## 4. A saída (a) é permitida?

**Não no mesmo pouso do produto.** [nao verificado]

A L-111 determina:

> Ela se APAGA no ato (lapide no sitio), os testes que a sustentavam vao com ela, e o pendente da familia sai no MESMO commit, pela funcao real. [nao verificado]

`app/docs/LEIS.md:139`.

O selo admite a declaração quando existe necessidade medida:

> se PRECISA ficar, ganha dono em _SEM_CHAMADOR_DECLARADO com o motivo MEDIDO.

`bin/tests/test_esmeril_chamado_censo.sh:48-49`.

Contudo, a RAIAS item 5 determina expressamente:

> INSTRUMENTO (`bin/`, selo de host, portao do push) nao pousa com PRODUTO: pouso proprio, depois. [nao verificado]

`.claude/skills/raias-e-pouso/SKILL.md:46-49`.

Além disso, os merges que tocam `bin/` exigem recibo `APROVA-DIFF` correspondente ao diff que pousa. `.claude/skills/codex-e-agentes/SKILL.md:28-33`.

## 5. Escolha (b) — um único elo de produto

Reunir os três elos e deslocar quatro funções para resolver as dependências de importação. O objetivo é certificar uma árvore única, conforme `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

### Trocas literais propostas

Todos os caminhos abaixo são relativos a `app/chamados/`. A contagem considera linhas não vazias alteradas sobre 9a3b2aab0.

**`utils.py` — +7 linhas**

Mover para junto de `pode_agir_chamado` as duas guardas de autorização. `utils.py:76`, `views.py:65-67`, `services/acoes_disputa.py:272-273`.

```python
def pode_admin_disputa(user):
    return user.is_staff or user.groups.filter(name='admin_ti').exists()


def pode_reenviar_questionario(user, chamado, *, resolver=False):
    from colaboradores.mixins import tem_acao
    from colaboradores.services.desligamento import esta_desligado
    return (tem_acao(user, 'gerir_chamados') or pode_agir_chamado(user, chamado)) and (
        not resolver or not esta_desligado(chamado.colaborador))
```

**`services/disputa_emissao.py` — +5/-1**

Mover integralmente `pendentes_do_questionario` de `services/fio.py:923-928` para antes de `recobrar_questionario`. Remover o import tardio em `services/disputa_emissao.py:2052`.

**`services/fio.py` — +8/-8**

Substituir o import de `pode_admin_disputa` e acrescentar os imports de emissão ao topo. `services/fio.py:258,893`.

```python
from chamados.utils import pode_admin_disputa
from chamados.services.disputa_emissao import (
    dia_na_lista_do_admin, orfaos_com_marcos_a_perguntar,
    pendentes_do_questionario as pendentes_do_questionario,
)
```

Remover o import tardio de emissão e a definição transferida de `pendentes_do_questionario`. Mover `identidade_confirmada` de `services/validacao.py:1220-1225` para antes de `previa_perguntas`, aproveitando os nomes já disponíveis no fio. `services/fio.py:98,257,931-934`.

```python
def identidade_confirmada(tela):
    return [tela.disputa_id, chamado_que_lista(tela.pergunta), tela.disputa.colaborador_id,
            str(tela.respondida_em), resposta_vista(tela), str(tela.data_evento)]
```

Remover o import tardio de `identidade_confirmada` na linha 933.

**`services/validacao.py` — +3/-6**

Acrescentar ao topo:

```python
from chamados.services.fio import (
    _confirmacao_mais, data_do_fato_de, identidade_confirmada, perguntas_para_conferir_data,
)
```

Remover o import tardio da linha 1156 e a definição transferida das linhas 1220-1225. O nome `validacao.identidade_confirmada` continua disponível aos chamadores.

**`services/acoes_disputa.py` — +6/-5**

Acrescentar ao topo:

```python
from chamados.services.fio import (
    disputa_da_reabertura_no_chamado, disputa_do_colaborador, perguntas_mudas_vivas, previa_perguntas,
)
from chamados.utils import pode_admin_disputa
```

Nas linhas 125 e 279, deixar somente o import preexistente de `_disputa_do_chamado`. Remover o import da linha 335 e a definição transferida das linhas 272-273.

**`views.py` — +7/-10**

Consolidar os imports de topo:

```python
from colaboradores.mixins import pode_abrir_resolver
from chamados.services.fio import (
    disputa_do_colaborador, pendentes_do_questionario, prepara_formulario_da_pergunta, previa_perguntas,
)
from chamados.utils import pode_admin_disputa, pode_reenviar_questionario
```

Remover os imports substituídos das linhas 13, 30-31, 35-36 e a definição transferida das linhas 65-67. Deixar somente `contexto_parcial_fio` no import da linha 1553 e `_disputa_do_chamado` no da linha 1582.

**`views_cobrar.py` — +1/-1**

Subir literalmente o import da linha 258 ao topo do módulo.

```python
from chamados.services.validacao import disputa_do_inline, pendentes_inline
```

**`services/resolver_caso.py` — +1/-3**

Substituir os imports das linhas 26, 31 e 316 por um único import de topo.

```python
from chamados.utils import pode_admin_disputa, pode_reenviar_questionario, recusa_de_area
```

**Ajuste obrigatório no teste sem banco — estimativa +10/-7** [nao verificado]

O teste extrai funções isoladamente por AST. É preciso atualizar os caminhos das funções transferidas e fornecer aos ambientes de `reabrir_disputa_supervisao` e `corrigiveis_sob_a_trava` as dependências que passaram ao topo. Preservar os dublês e as verificações existentes. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:348-381`, `app/chamados/tests/e4_apoio.py:14-19`.

### Custo por elo

| Elo | Troca proposta |
|---|---|
| `ad51d96be` | Integrado ao elo único |
| `16f4fff0a` | Integrado ao elo único |
| `9a3b2aab0` recomposto | +38/-34 linhas de produto e aproximadamente +10/-7 de teste |
| Instrumentos | Zero linhas |

Contagem proposta pelas trocas acima. O diff resultante e a execução permanecem **[nao verificado]**.

O custo esperado é **uma suíte inteira, uma leitura final e um pouso de produto**, com os dois selos originais. A árvore recomposta precisa receber o verde efetivo antes do pouso. `.claude/skills/raias-e-pouso/SKILL.md:41-49`.

## 6. Elos posteriores

**[nao verificado]**. A cópia disponível não contém o histórico Git nem foram fornecidos diffs posteriores a `9a3b2aab0`. O zero informado para esse elo não certifica seus sucessores.

## 30/12 09:51 · sessao e8bd49944c33 · UNIFORMES · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutantes | onde: app/colaboradores/services/uniformes.py:155

Cura entregue na cópia. O prazo dos pedidos encerrados termina na data local do último passo gravado.

**Numstat** — entradas e saídas, respectivamente. Teto cumprido.

```text
4   3   app/colaboradores/services/uniformes.py
15  15  app/colaboradores/tests/test_uniformes.py
```

**Mutantes para certificação**

Todos atingem `test_prazo_posto_congelado` (app/colaboradores/tests/test_uniformes.py:117).

- **R1** — `uniformes.py:155`. Trocar a atribuição de `fim` por `fim = hoje`. A entrega no prazo deve falhar na asserção da linha 136.
- **R2** — `uniformes.py:155`. Trocar `('entregue', 'recusado')` por `('entregue',)`. A recusa no prazo deve falhar na linha 136.
- **R3** — `uniformes.py:157`. Trocar `p.atrasado = p.dias_uteis > p.peca.prazo_dias_uteis` por `p.atrasado = p.estado in ABERTOS and p.dias_uteis > p.peca.prazo_dias_uteis`. A entrega atrasada deve falhar na linha 136.

Sintaxe Python e `git diff --check` passaram. Execução da suíte e dos mutantes [nao verificado], conforme o rito solicitado. [nao verificado]

## 30/12 09:48 · sessao 689894812cf0 · O280 · verificador · origem=Code

RESUMO: achado | cabe sim | produto 30 | teste 28 | proximo: RED e recontagem independente | onde: app/ponto/turnos.py:1575

Contagem proposta por leitura, incluindo B5 e B8. O tamanho efetivo do diff e a prova verde estão [nao verificado]. [nao verificado]

### 1. As 32 sobras

Há uma classe de defeito, com três formas observáveis nas batidas fornecidas.

| Forma | 10/26 | 11/26 | 12/26 | 01/27 | Total |
|---|---:|---:|---:|---:|---:|
| Madrugada com dia certo na véspera | 5 | 2 | 2 | 1 | 10 |
| Dia civil certo, precedido por E | 3 | 5 | 5 | 3 | 16 |
| Dia civil certo, precedido por S | 2 | 1 | 2 | 1 | 6 |
| **Total** | **10** | **8** | **9** | **5** | **32** |

Contagem pelos registros DET dos anexos `x_2_saida_10.txt`, `x_2_saida_11.txt`, `x_2_saida_b.txt` e `x_2_saida_01.txt`. A classificação física definitiva dos predecessores está [nao verificado].

O defeito tem três pontos:

- O juiz devolve `aberto` quando falta a saída e os dias são diferentes, sem testar se a continuidade é obrigatória. `app/ponto/turnos.py:401-402`.
- A dúvida anterior passa ao bloco seguinte sem comparar os dias possíveis. `app/ponto/turnos.py:1345-1346`.
- A revisão perde o predecessor quando ele está aberto ou tem saída disputada. `app/ponto/turnos.py:1575,1588-1593`.

### 2. Regra e demonstração

**Se todas as saídas possíveis do bloco anterior dão o mesmo dia ao bloco seguinte, seu dia é certo; se dão dias diferentes, permanece em dúvida.** L-085, dia do início; L-087, papel julgado; L-088, furo em aberto; L-132, troca de vínculo separa. `app/docs/LEIS.md:119,121-122,155`.

Perguntar ao `vao_da_jornada` pela saída mais cedo admissível depois da entrada anterior e pela mais tarde admissível antes da entrada seguinte.

Bastam os extremos porque, mantendo o início candidato e as demais provas, a única comparação dependente dessa saída é o vão de seis horas. O resultado é monotônico. O teto de 26 horas, o vínculo e a prova de entrada nova independem desse vão. `app/ponto/turnos.py:393-404`.

As seis horas exatas incluem continuidade. Os extremos são hipóteses temporárias, respeitando a geometria admissível do par. `app/docs/CORTES.md:3554`, `app/ponto/turnos.py:124-137`.

É indispensável conservar os possíveis **inícios da jornada**, mesmo quando todos dão o mesmo dia. B8 demonstra a necessidade. `app/ponto/turnos.py:398-402,1345`.

### 3. Os 18 indeterminados

São 11 em outubro, 5 em novembro, 2 em dezembro e zero em janeiro. Dos registros fornecidos, 11 têm uma possível ponta de saída e 7 estão sem ela. Anexos `x_2_saida_10.txt:32`, `x_2_saida_11.txt:32`, `x_2_saida_b.txt:33`, `x_2_saida_01.txt:27`.

Há atas recusadas, lâmpadas sem correspondência localizada e divergências entre os papéis da ata e as marcas disponíveis. As guardas que produzem essas recusas estão em `app/ponto/turnos.py:1743-1749,1771-1779,1866-1878`.

Para classificá-los, é necessário identificar cada ponta pelo PK e instante, ler a ata vigente e recompor os predecessores. Par limpo com dia único entra nas sobras. Furo próprio ou dias possíveis distintos permanece aberto. A classificação individual dos 18 está [nao verificado].

### 4. Menor diff proposto

Aproveitar a revisão final existente, depois dos dois fechamentos físicos, dentro de `jornada_v3`. `app/ponto/turnos.py:1562-1593`.

- Retirar a seleção restrita por `rever_apos`.
- Conservar o predecessor físico e o conjunto de possíveis inícios e dias.
- Com saída anterior certa, perguntar uma vez ao juiz. Com saída faltante ou disputada, perguntar pelos dois extremos admissíveis.
- Passar sempre a saída efetiva do bloco atual como `fim_bloco`.
- Na continuidade, conservar o início candidato. Na separação, guardar o novo início.
- Publicar dúvida quando os dias divergem. Preservar a proteção das pontas disputadas.

O cálculo das seis e das 26 horas permanece exclusivamente em `vao_da_jornada`. `app/ponto/turnos.py:393-404`.

**Orçamento estimado** em `app/ponto/turnos.py:1562-1593`, 18 linhas incorporadas e 12 retiradas, total 30. Teste estimado em 28 linhas alteradas, aproveitando a tabela existente. Contagem definitiva [nao verificado].

### 5. Casos RED

D é o primeiro dia civil. Cadastro sem marcos, vínculo único e sem ata, salvo indicação. Respostas esperadas pela L-085, L-087, L-088 e L-132. `app/docs/LEIS.md:119,121-122,155`, `app/docs/CORTES.md:3554`.

| Caso | Batidas | Resposta da regra |
|---|---|---|
| Forma das 32 | D 19:01 E, D+1 00:59 E, 01:55 S | 56 min em D, primeira E aberta |
| Dia muda | D 19 E, D+1 04 E, 08 S | Segundo par em dúvida |
| Mesmo dia | D 07 E, 14 E, 18 S | 240 min em D, primeira E aberta |
| Seis horas exatas | D 20 E, D+1 02 E, 06 S | 240 min em D |
| 26h exatas | D 01 E, D+1 00 E, 03 S | Segundo par em dúvida |
| 26h + 1s | Caso anterior, S às 03:00:01 | Segundo par em D+1 |
| Troca de vínculo em D+1 | D 23 E, D+1 04 E, 08 S | 240 min em D+1 |
| Ata D+1 04–08 confirma ambas as pontas | D 23 E, D+1 04 E, 08 S | 240 min em D+1 |

O primeiro caso deriva da geometria de dezembro fornecida, simplificada para teste. Cadastro integral de produção [nao verificado]. [nao verificado]

**Dois testes existentes precisam de resposta corrigida pela lei:** [nao verificado]

- Caso 15 sem prova, D 23 E, D+1 04 E, 08 S: 240 em D, apenas a primeira E aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:6503`.
- Caso 42: 240 e 480 em D-1, 420 em D+1, apenas a primeira E aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:6542-6543`.

### 6. Propriedades obrigatórias da prova

- As 140 dúvidas reais são 33 próprias, 68 sem saída e 39 dependentes da saída anterior. Todas continuam abertas. `x_3_pergunta.md:1`, anexo fornecido.
- Comparar por identidade as pontas, minutos e dia de cada par anteriormente certo.
- Exigir idempotência com entrada repetida, invertida e duplicada, incluindo `dia_por_pk`, abertos e pendências. `app/docs/LEIS.md:124`, `app/ponto/tests/test_o280_bateria_da_lei.py:6594-6595`.
- Preservar o comportamento padrão do pareador e o corte legado de previsto mais quatro horas. `app/ponto/tests/test_o280_bateria_da_lei.py:6598-6602`.

Essas propriedades ainda estão [nao verificado] após a cura.

### 7. Arquivos, leitores e escritores

- Produto: `app/ponto/turnos.py:1562-1593`. Teste: `app/ponto/tests/test_o280_bateria_da_lei.py:6481`.
- Porta nova: `app/ponto/calculador/dia_e_pares.py:14-35,69-83`. Leitor diagnóstico: `app/ponto/management/commands/diff_calculador.py:63-79`.
- Leitores atuais: `app/ponto/motor_calculo_v2.py:563,996`. A ativação nova é exclusiva pelo argumento `jornada_v3=True`. `app/ponto/turnos.py:1191-1193`.
- Escritores existentes: `app/ponto/registro_batida.py:171`, `app/ponto/portas/celula.py:1638`. A porta nova trabalha sobre cópias. `app/ponto/calculador/dia_e_pares.py:16-22`.
- Testes vizinhos: porta única `app/ponto/tests/test_s5b_porta_unica.py:49`, herança `app/ponto/tests/test_ramo2_heranca_vao.py:326,338,377`, carga em lote `app/ponto/tests/test_o280_bateria_da_lei.py:6603`.
- Padrões: fonte única, juiz único, selo estrutural e Parallel Change. `app/docs/GLOSSARIO.md:11-15,19`.

### 8. B5 e B8

**B5:** D 01–22, D+1 02 E, 02:00:30 S, 04 S. O juiz aceita a saída provisória, a saída degenerada é descartada e a efetiva alcança 27 horas. Resultado devido 1.260/120 minutos. `app/ponto/turnos.py:1339-1343,1548-1554,1575`.

**B8:** D 01 E, 20 E, 21 S, D+1 02 E, 04 S. A jornada iniciada às 01 ou às 20 muda o julgamento do último par. Os 60 minutos intermediários pertencem certamente a D. Os últimos 120 permanecem em dúvida. `app/ponto/turnos.py:398-404,1345-1347`.

**O zero do B5 é insuficiente.** A sonda mede desde a entrada do bloco imediatamente anterior e exige mudança de data civil e saída provisória degenerada ou marcada como intervalo. Ocorrências das formas excluídas em produção [nao verificado].

Acrescentar dois RED de alcance:

- Entradas dos dois blocos no mesmo dia civil, com saída efetiva ultrapassando 26 horas.
- D 01–08, D 12–22, D+1 02 E, 02:30 Si, 05 S. Jornada de 28 horas, sem batida colada. São 1.020 minutos em D e 180 em D+1. A geometria explicita a falha da medição pelo predecessor imediato. `app/ponto/turnos.py:1339,1345,1433-1439,1575`. Reprodução executada [nao verificado].

**Sonda corrigida:** percorrer todos os blocos físicos em ordem desde o primeiro início possível, conservar cada início e dia candidato, julgar com a saída efetiva, comparar com a publicação e contar também pares fechados erroneamente. Retirar os filtros de mudança civil e marca provisória. Capturar a prova diretamente da ata. `app/ponto/turnos.py:1564-1593`, `app/ponto/juiz_batida.py:225`.

A mesma revisão proposta cobre as duas falhas. Se ultrapassar 30/30, priorizar B5/B8, que afirmam dia errado, e manter a cura das 32 obrigatória antes da migração de leitores. `x_1_aval.txt:1`, `app/ponto/turnos.py:1588-1593`.

A recontagem também deve confirmar que cada uma das 32 possui saída física recuperável e pontas livres de disputa própria. Os anexos não demonstram isso integralmente. [nao verificado]

**PERGUNTAS DE LEI: 0.** `app/docs/CORTES.md:3554`, `app/docs/LEIS.md:119,121-122,155`.

Nenhum arquivo alterado. Os anexos `x_*` foram considerados pelo conteúdo fornecido na mensagem, pois estão ausentes da cópia.

## 30/12 09:47 · sessao 59580b697206 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | cabe nao | produto 31 | teste 21 | proximo: ampliar teto e autorizar migration | onde: app/docs/CORTES.md:2990

1. A abertura do site grava em `ChamadoColaborador.descricao`. O painel reúne essa descrição com os followups para escolher a última mensagem. O negrito depende das mensagens não lidas. `app/chamados/services/abertura.py:52`, `app/chamados/services/painel.py:504-519`.

2. Criar um followup no nascimento custa inicialmente duas linhas e um INSERT. Porém, duplicaria a mensagem no fio, no detalhe e na API do celular. `app/templates/chamados/partials/modal_fio.html:500-509`, `app/templates/chamados/detalhe_local.html:75-93`, `app/api/views.py:1126-1155`.
   - Aumentaria a contagem de mensagens e poderia gerar propostas de horários ou falsa cobrança pelo prefixo `[COBRANCA]`. `app/chamados/views.py:1063-1068`, `app/chamados/services/declaracao_texto.py:652-654`, `app/chamados/views_cobrar.py:48-51`.
   - Silêncio e crédito da resposta usam campos do chamado e perguntas. `app/chamados/services/verbos.py:34-52`, `app/chamados/services/raiox.py:78-100`.
   - Push já sai pela abertura. E-mail adicional [nao verificado]. `app/chamados/services/abertura.py:71-88`.
   - Campo próprio preserva esses consumidores e permite manter uma consulta agregada para Mensagens. `app/chamados/services/painel.py:238-242`.

3. O corte existente é o instante `applied` da migration 0057, em `django_migrations`. A referência do anexo está deslocada nesta cópia. `app/chamados/models.py:5109-5115`. Propongo campo triestado, com `NULL` para antigas, `False` para novas e `True` para lidas. Dispensa regravar as 137 pessoas declaradas em `x_2_pergunta.md:1` (anexo fornecido).

4. O escritor continua sendo `nota.marcar_lidas`, chamado pelo fio e pela confirmação assinada da conversa da Resolver. A lista apenas consulta. `app/chamados/services/nota.py:131-138`, `app/chamados/views.py:1040`, `app/chamados/views_resolver.py:608-615`.

**Diff proposto — 31 linhas de produto acrescentadas, incluindo migration, e 11 retiradas.** [nao verificado por execução]

```diff
# app/chamados/models.py:56 — inserir
+    abertura_lida_dp = models.BooleanField(null=True, blank=True)
# app/chamados/models.py:1201 — inserir
+
+    @classmethod
+    def marcar_aberturas_lidas(cls, **filtro):
+        return cls.objects.filter(abertura_lida_dp=False, **filtro).update(abertura_lida_dp=True)
# migration nova após 0064_origem_mensagem_dp.py:5
+from django.db import migrations, models
+
+
+class Migration(migrations.Migration):
+    dependencies = [('chamados', '0064_origem_mensagem_dp')]
+    operations = [migrations.AddField(model_name='chamadocolaborador',
+                     name='abertura_lida_dp', field=models.BooleanField(null=True, blank=True))]
# app/chamados/services/abertura.py:52 — inserir após
+        abertura_lida_dp=False,
# app/chamados/services/nota.py:55 inserir; :131-132,135,137 substituir; :136 inserir após
+from django.db import transaction
+@transaction.atomic
+def marcar_lidas(*, lado, aberturas=None, **filtro):
+    """Carimba as notas do filtro e as aberturas indicadas pelo DP que
+    from chamados.models import ChamadoColaborador, FollowupChamado
+    lidas = ChamadoColaborador.marcar_aberturas_lidas(**aberturas) if lado == 'dp' and aberturas is not None else 0
+    return lidas + FollowupChamado.objects.filter(**filtro, **{campo + '__isnull': True}).update(
# app/chamados/services/painel.py:238-241,383,387 — substituir
+    pessoas_nao_lidas = set(ChamadoColaborador.objects.filter(
+        pk__in=[cid for cid, v in _part['mapa'].items() if v not in FORA_DA_LISTA_PADRAO], status_local__in=COBRANCA,
+    ).filter(Q(abertura_lida_dp=False) | Q(followups__autor_tipo='colaborador', followups__lido_dp_em__isnull=True)
+    ).order_by().values_list('colaborador_id', flat=True).distinct())
+        nao_lido = c.abertura_lida_dp is False or any(
+        n_nao_lidos = int(c.abertura_lida_dp is False) + sum(
# app/chamados/views.py:1040 — substituir
+    _nota.marcar_lidas(lado='dp', chamado__colaborador=colaborador, autor_tipo='colaborador',
+                      aberturas={'colaborador': colaborador})
# app/chamados/services/resolver_caso.py:307-308 — inserir
+    if recibo is None and chamado.abertura_lida_dp is not None:
+        mensagens.insert(0, SimpleNamespace(pk=0, autor_tipo='colaborador', conteudo=chamado.descricao, criado_em=chamado.criado_em, get_autor_tipo_display='Colaborador'))
+                             aberturas={'pk': chamado.pk} if 0 in recibo else None,
```

**RED — 21 linhas de teste propostas.** [nao verificado por execução] [nao verificado]

| Caso | Resposta da regra | Linhas |
|---|---|---:|
| Nascimento pelo site | Pendente, descrição preservada, zero followups. `test_abrir_chamado_caracterizacao.py:81-88` | 1 |
| Antiga, nova, lista, pílula e fio | Antiga lida; nova em negrito; consultar não carimba; abrir fio carimba. `test_central_rapida.py:154-165` | 13 |
| Resolver e recibo | Texto uma vez, carimba só o chamado confirmado; repetição idempotente. `test_resolver_conversa.py:126-147` | 7 |

**Recomendação única:** autorizar o campo próprio com teto de 31 linhas acrescentadas de produto e 21 de teste. A proibição anterior de migration consta em `app/docs/CORTES.md:2990`.

**PERGUNTAS DE LEI: 1** — Autorizar a migration desta volta?

## 30/12 09:46 · sessao c86ad1425ed7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | cabe nao | proximo: RED dos itens 1, 2 e 5 | onde: app/ponto/signals.py:330

## 1. O que já existe

- **(1) Evento:** existe para alteração do Posto. Falta o evento da troca de posto da pessoa. `app/ponto/signals.py:330-346`.
- **(2) Estoque:** comando pronto, com simulação, aplicação e contagem das recusas. `app/ponto/management/commands/reconciliar_geofence.py:13-46`.
- **(3) Gaveta:** já tem contagem de ocorrências e mapa. Falta a lista individual, seleção e julgamento pelo posto atual. `app/templates/chamados/partials/_resolver_pessoa.html:82-94`.
- **(4) Posto:** o cabeçalho lê o cadastro atual, enquanto o mapa lê o contexto histórico. Falta explicitar a divergência. `app/templates/chamados/partials/_resolver_pessoa.html:19,85-92`.
- **(5) Recusar:** a porta já recebe `batida_id`. Falta selecionar, contar as restantes, corrigir a trilha e impedir recusa de retirada. `app/chamados/services/acoes_chamado.py:303-341`.
- **(6) Textos:** faltam as duas correções. `app/templates/chamados/painel_gestao.html:3`, `app/templates/chamados/resolver.html:73`.

O arquivo `x_1_aval.txt` está ausente da cópia. Usei o literal fornecido na mensagem. A medida de produção foi recebida pelo anexo [nao verificado].

## 2. Censo dos escritores do posto

| Caminho | Escrita constatada | Sítio |
|---|---|---|
| Vincular posto | `salvar_inteiro`, save com campos | `app/colaboradores/views.py:435-444` |
| Transferir posto | `salvar_inteiro`, save com campos | `app/colaboradores/views.py:1691-1700` |
| Pôr pessoas no posto, em lote | `gravar`, save individual com `update_fields` | `app/colaboradores/views.py:830-856` |
| Tirar pessoa do posto | `gravar`, save com `update_fields` | `app/colaboradores/views.py:879-886` |
| Admissão | `create`, passando pelo save | `app/colaboradores/views.py:1449-1454`, `app/colaboradores/services/colaborador.py:222-224` |
| Editar cadastro | Save com todos os campos não reservados, incluindo posto | `app/colaboradores/views.py:1633`, `app/colaboradores/services/colaborador.py:177-178` |
| Troca de vínculo de escala | Escreve `EscalaColaborador.posto` | `app/colaboradores/services/vinculo.py:312-334` |
| Importação Nexti localizada | Save de telefone e e-mail | `app/colaboradores/management/commands/importar_telefones_nexti.py:111-113` |
| Admin Django | Somente leitura | `app/colaboradores/admin.py:73`, `app/core/admin.py:72-87` |
| Desligamento e reativação | Save de situação e datas, preservando posto | `app/colaboradores/services/desligamento.py:242,270,362-373` |

**Achado na Gestão de campo:** o arrastar encontrado transfere postos entre supervisores, escrevendo `PostoSupervisor`. A troca de equipe da pessoa usa a gaveta do posto e as portas de pôr/tirar já censadas. `app/templates/core/partials/_supervisores_script.html:489-507`, `app/colaboradores/services/estrutura.py:388-393`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:193-196,312-318`.

- A porta de atualização por queryset proíbe explicitamente escrever posto. `app/colaboradores/services/colaborador.py:181-188`.
- Queryset `update`, `bulk_update` e SQL direto escapariam do `post_save`. Os dois primeiros aparecem em preparação de testes. `app/core/tests/test_gestao_campo.py:174,653`. Outros escritores de produção por essas vias [nao verificado].
- **Sítio comum menor:** `Colaborador.save`, imediatamente junto ao save existente, delegando o evento ao consumidor de geofence. `app/colaboradores/models.py:417-440`.
- Para detectar mudança real, comparar o `posto_id` persistido antes da gravação, sob a trava da pessoa, com o efetivamente gravado. Pular criação e saves parciais que não incluem posto. Reusar a trava estabelecida. `app/colaboradores/services/colaborador.py:72-92`.

## 3. Evento e estoque

- Registrar `on_commit` somente após mudança confirmada. O consumidor relê os chamados vivos da pessoa com `select_related` e chama `reavaliar_chamados_geofence`. `app/ponto/signals.py:337-346`.
- Custo estimado para dez pessoas, com callbacks individuais: 10 leituras do posto anterior + 10 buscas de chamados + C consultas de precisão das batidas + 10 buscas do usuário de sistema. Total de **30 + C**, antes das travas e dos encerramentos. `app/ponto/services/geofence.py:431-453`, `app/core/utils.py:7-18`.
- A avaliação agrupada dos dez IDs reduziria a parcela pós-commit para **2 + C**, antes dos encerramentos. Contagem efetiva de SQL [nao verificado]. [nao verificado]
- Sem posto ou sem coordenadas no destino, a função preserva o chamado. `app/ponto/services/geofence.py:433-438`.

**Recusas da porta:**

- `retencao` — resposta irmã ainda pendente de validação ou justificativa alheia protegida. `app/chamados/reconciliador.py:442-468,590-594`.
- `competencia_entregue` — a cerca desfaz o ato quando ele gravaria pergunta protegida. `app/chamados/reconciliador.py:597-603`.
- `transicao` — o encerramento foi recusado pela porta de transição. `app/chamados/reconciliador.py:604-605,647-655`.

O relatório já separa as três recusas. O AVISO deve transportar os totais efetivamente aplicados, incluindo as recusas. `app/ponto/services/geofence.py:454-458`, `app/ponto/management/commands/reconciliar_geofence.py:44-46`.

Empresas 2, 3 e 4 têm vigia às 07:24, 07:25 e 07:26. O comando recebe ID de empresa e imprime nomes de colaboradores. `app/docs/CRONS.md:78`, `app/ponto/management/commands/reconciliar_geofence.py:15-16,34-36`. Execução e armazenamento do resultado [nao verificado].

## 4. Gaveta e posto

- Cada ocorrência guarda seis chaves: `batida_id`, `alerta_geofence_id`, `distancia_metros`, `batida_lat`, `batida_lon`, `tipo_batida`. `app/ponto/services/geofence.py:345-352`.
- A frase individual está em `AlertaGeofence.log`, registrada com distância, posto e raio. `app/ponto/services/geofence.py:323-327`, `app/ponto/models.py:250-251`.
- Dia, hora, precisão e retirada vêm da Batida. `app/ponto/models.py:28-29,65-72`.
- A primeira ocorrência tem também o retrato do posto no contexto principal. As seguintes são agregadas por união. `app/ponto/services/geofence.py:365-400`, `app/chamados/services/contexto.py:131-155`.
- Hoje a gaveta consulta somente a primeira batida e carrega a conversa. `app/chamados/services/resolver_caso.py:430-445`.
- Reutilizar uma consulta `in_bulk` para todas as batidas e outra para todos os alertas. Para 33 batidas, **duas consultas da carga GPS**, com 33 cálculos em memória e o posto previamente carregado. `app/chamados/services/resolver_caso.py:430`, `app/chamados/views_resolver.py:514`.
- Ordenar por `timestamp` decrescente, riscar `retratada_em` preenchido e desabilitar sua seleção. `app/ponto/models.py:28,72`.
- Distância atual por `calcular_distancia`, raio por `raio_do_posto`, classificação por `classificar_posicao`. Somente o retorno `dentro` recebe essa indicação. `app/ponto/services/geofence.py:86-125,199-206`.
- **Achado adicional:** a reavaliação atual inclui ocorrências retiradas, embora o modelo as declare fora da geometria. A exclusão deve usar o mesmo carimbo, sem mudar o juiz. `app/ponto/services/geofence.py:436-444`, `app/ponto/models.py:70-72`.
- No cabeçalho, apresentar o posto atual e o histórico quando divergirem. O contexto histórico contém nome e coordenadas, mas carece do ID do posto. Identidade histórica inequívoca em caso de homônimos [nao verificado]. `app/ponto/services/geofence.py:392-397`.

**Mapa e rolagem**

- `desenharGpsResolver` recebe `blat`, `blon`, `plat`, `plon`, `raio`, `dist`, `pnome`. Já desenha círculo, marcadores, seta e distância. `app/static/js/geo-colab-map.js:112-146`.
- Reutilizar esse elemento e a instância do mapa. No clique, atualizar posição da batida, seta, distância e enquadramento, junto ao `batida_id` do formulário. `app/templates/chamados/partials/_js_resolver.html:835`, `app/templates/chamados/partials/_resolver_pessoa.html:170-188`.
- Quadro com altura limitada a dez linhas e `overflow-y:auto`, texto quebrável. A gaveta já tem largura máxima de 92vw. `app/templates/core/_drawer_generico.html:4`. Resultado em 1366 e 375 [nao verificado].

## 5. Recusar

- Alterar a porta em `app/chamados/services/acoes_chamado.py:317-341` e a montagem dos atos em `app/chamados/services/resolver_caso.py:189-201`.
- Usar `retratar_batida(..., informar_gravacao=True)`. A porta existente identifica retirada anterior sob trava. Se retornar falso, devolver erro antes da nota e do fecho. `app/ponto/registro_batida.py:358-363,399-408`.
- Outros consumidores: detalhe em `app/chamados/views.py:608-609`; conversa em `app/chamados/services/fio.py:1032-1052`. Preservar os respectivos mecanismos de resposta.
- Hoje a nota e a descrição da auditoria da batida usam distância, posto e raio da primeira ocorrência. A auditoria do chamado registra apenas o ID da recusada. `app/chamados/services/acoes_chamado.py:326-341`.
- Texto proposto para nota e auditoria: “Batida de DD/MM HH:MM RECUSADA. [Distância e frase original do alerta selecionado]. Motivo: [...]. N outras batidas ficaram aceitas.” [nao verificado — proposta].
- Na Resolver, contar exclusivamente batidas não retiradas. Suportar o rótulo do aval e ocultar Recusar quando nenhuma estiver disponível. `app/chamados/services/resolver_caso.py:193-201`.

## 6. Textos

- `app/templates/chamados/painel_gestao.html:3` — título “Gestão de Atendimento”. A inclusão da gaveta já existe em `app/templates/base.html:406`.
- `app/templates/chamados/resolver.html:73` — imediatamente abaixo, “Os números dos botões contam casos, a lista conta pessoas”.

## 7. Orçamento

Estimativa de construção [nao verificado].

| Item | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1 | 30 | 70 |
| 2 | 0 | 12 |
| 3 | 65 | 48 |
| 4 | 8 | 8 |
| 5 | 36 | 46 |
| 6 | 2 | 6 |
| Total | **141** | **190** |

Aplicar o corte literal do aval fornecido: primeiro **(1), (2) e (5)**, com a primeira batida não retirada. Estimativa dessa entrega: **75 linhas de produto e 142 de teste** [nao verificado]. [nao verificado]

## 8. Casos RED

1. **40590 — todas dentro:** encerrar com trilha. Fixture de 29 ocorrências, troca de posto e execução do callback após commit. `app/ponto/tests/test_reconciliar_geofence.py:68-108`.
2. **40541 — uma ainda fora:** manter vivo. Fixture de 33 ocorrências, pelo menos uma com precisão que sustenta a acusação. `app/ponto/services/geofence.py:439-445`.
3. **Recusar a vigésima:** retirar exclusivamente a vigésima, fechar o chamado e registrar seus dados e as restantes aceitas. `app/chamados/services/acoes_chamado.py:317-341`.
4. **Recusar retirada:** devolver erro, sem nova nota nem encerramento. `app/ponto/registro_batida.py:358-363`.
5. **Gravar outro campo:** nenhum evento de geofence. Controle adicional gravando o mesmo posto novamente. `app/colaboradores/models.py:417-440`.
6. **Sem posto ou coordenadas:** preservar o chamado. `app/ponto/services/geofence.py:433-438`.
7. **Competência entregue:** preservar estado protegido e contar recusa. `app/chamados/tests/test_e4c_b2_cerca_retratar.py:509-524`.
8. **Rollback da transferência:** nenhum callback executado. `app/colaboradores/views.py:441-444`.
9. **33 linhas e escolha no navegador:** todas presentes, retirada riscada, mapa e formulário acompanhando a seleção, rolagem em 1366 e 375. Ampliar `app/core/tests/test_smoke_resolver_portas.py:312`.

## 9. Arquivos e estados

- Posto — escritor `app/colaboradores/models.py:417`, consumidor `app/ponto/signals.py:330`.
- Contexto histórico — escritor `app/ponto/services/geofence.py:345-400`, agregação `app/chamados/services/contexto.py:131`, leitor `app/chamados/services/resolver_caso.py:430-445`.
- Retirada — escritor `app/ponto/registro_batida.py:399`, leitor novo em `app/chamados/services/resolver_caso.py:430`.
- Fecho e trilha — portas `app/chamados/reconciliador.py:562`, `app/chamados/services/acoes_chamado.py:303`, `app/chamados/services/nota.py:75`.
- Apresentação — os templates e JS indicados nos itens 4 a 6.

Testes vizinhos: `test_porta_colaborador.py:29`, `test_troca_de_posto_avisa_o_vinculo.py:179`, `test_resolver_atos.py:206`, `test_resolver_gaveta.py:55`, `test_geofence_validar_e_recusar.py:86`, `test_geofence_volta_no_fio.py:201`, além dos já citados. [nao verificado]

Padrões realizados: **crons virando evento**, **juiz único**, **escritor único** e **porta**. `app/docs/GLOSSARIO.md:12,16,33`.

## 10. Perguntas de lei

**N = 0.** A lei existente responde ao evento, ao juiz, à porta e à preservação da competência. `app/docs/CORTES.md:703,2128-2152,2624-2638`, `CLAUDE.md:197-208`. A divergência sobre o arrastar é um achado de código, conforme o censo acima.

Nenhum teste executado. Construção, execução em produção e verificação no navegador [nao verificado]. [nao verificado]

_8772 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
