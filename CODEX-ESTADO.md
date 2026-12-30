# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 14:16** · publicado em **30/12/2026 14:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 14:16 · sessao 8661b8c6ab32 · - · - · origem=Ronald (tmux)

**B5 — Medida de pouso, zero linhas adicionais.** O caminho de importação tardia já existia (`app/ponto/services/fechamento.py:1812,1832`; `app/chamados/management/commands/encerrar_por_competencia_trancada.py:21`). A incompatibilidade com o modelo novo é desta peça (`app/chamados/services/competencia_trancada.py:37`). O degrau 1 precisa estar carregado nas três cascas e a rota mensal disponível antes da publicação do template (`app/chamados/urls.py:44`; `app/templates/chamados/partials/_busca_arquivados.html:9`). Avulsos sobrevivem ao HUP (`bin/deploy.sh:302-307`). O recibo que comprova o aquecimento e saída dos avulsos está [nao verificado]. A prova do deploy em shell novo (`bin/deploy.sh:375-381`) não basta para atestar a memória de todos os workers.

**Fila 3 — Cai por leitura estática.** O seletor `dias_trancados` passou a executar `_marcos_do_periodo`, inclusive o SQL UNION (`app/chamados/juizes.py:1227,1249-1257`). A diferença exigida de uma chamada ao antigo `periodo_trancado` fica zero (`app/chamados/tests/test_e4b_c4_orm.py:135-138`). Execução [nao verificado].

Trocas mínimas em `test_e4b_c4_orm.py`, seis linhas que entram:

- 48 e 158: `from ponto.services import fechamento` → `from chamados import juizes`
- 57 e 174: `periodo_real = fechamento.periodo_trancado` → `periodo_real = juizes._marcos_do_periodo`
- 95 e 187: `mock.patch.object(fechamento, 'periodo_trancado', side_effect=periodo)` → `mock.patch.object(juizes, '_marcos_do_periodo', side_effect=periodo)`

Conservam-se as asserções de contagem e SQL. Espionar `tranca_viva` seria inadequado, pois ela retorna um QuerySet e o SQL ocorre posteriormente (`app/ponto/services/fechamento.py:1855-1859`).

## 30/12 14:14 · sessao aa3f2e421ac9 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir a volta dos tres consertos | onde: CLAUDE.md:277 [nao verificado]

O aumento do teto e a volta adicional estão expressamente autorizados. A regra de APETITE fica atendida (x_1_aval.txt:1, anexo; CLAUDE.md:277–281).

Os três consertos respeitam a origem, o juiz único e o escritor único (CLAUDE.md:11–28; app/docs/CORTES.md:4024–4029).

**Observações**

1. Os anexos foram lidos pelo texto fornecido. Registro do novo aval na cópia: [nao verificado].
2. A previsão de 165/218 cabe no novo teto. Contagem efetiva após construção: [nao verificado].
3. Registrar a conferência verde pelo rito vigente (CLAUDE.md:239–241). [nao verificado]
4. Preservar o PRONTO original, a sonda do caso de origem e o censo proporcional dos escritores (CLAUDE.md:46–49,176–178; app/docs/CORTES.md:4030).
5. Antes da suite do c58, cumprir a conferência de importação tardia e os censos de cada elo (app/docs/CORTES.md:4061).
6. O estoque permanece para depois do deploy, primeiro sem gravar, com as recusas contabilizadas (app/docs/CORTES.md:4018).

Nenhuma nova pergunta de lei identificada (CLAUDE.md:203–209).

## 30/12 14:14 · sessao c12881d33c24 · FOLHA-GESTAO-ETAPA-4 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: registrar aval e abrir RED | onde: app/docs/CORTES.md:3785

O teto emendado pelo anexo x_1_aval.txt:1 respeita o apetite da obra e mantém uma volta. CLAUDE.md:277.

O rito previsto respeita a mão única, inclusive a leitura final após a suíte certificada. CLAUDE.md:175; .claude/skills/cura-e-selos/SKILL.md:50.

**Observações**

1. Corrigir no dossiê e no RED a proposta de filtro por motivo. Prevalece a abertura sem filtro do anexo x_1_aval.txt:1.
2. As estimativas de 192 linhas de produto, 275 de teste e 498 movimentadas ainda precisam de confirmação no diff. [nao verificado] [nao verificado]
3. Preservar a guarda `pode_abrir_resolver` e o direito existente à ficha. app/colaboradores/mixins.py:368; app/templates/folha/_gestao_lista.html:34.
4. A medida de pessoas com zero caso continua devida, sem barrar a fatia. app/docs/CORTES.md:3781. Resultado [nao verificado].
5. Incluir na montagem do comboio os testes de importação tardia e os censos já existentes. app/docs/CORTES.md:4061.
6. Anexos conferidos pelo texto fornecido. Registro da emenda de 30/12, hash da cópia e pré-requisitos no ar [nao verificado].



## 30/12 14:07 · sessao a07486acee99 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir os cinco achados e repetir a pista | onde: app/chamados/services/competencia_trancada.py:338

**1. Cura anterior**

- B1 fechou no percurso original. O encerramento consulta o dia guardado antes do silêncio. `app/chamados/juizes.py:2703`, `app/chamados/models.py:1886`.
- B2 fechou. A devolução relê o motivo da disputa sob trava e reabre pelo C6. `app/chamados/services/competencia_trancada.py:419`.
- B3 fechou na porta pedida, com a frase literal “Este chamado saiu com o mês inteiro. Devolva o mês.” `app/chamados/views_arquivar.py:82`.
- Fila 1 fechou para o chamado transferido. A devolução usa o PK guardado, independentemente da empresa atual. `app/chamados/services/competencia_trancada.py:399`.
- B4 permanece aberto, conforme o item 6.

**2. Alcance**

- Arquivar novamente soma os registros. Devolver desativa o instante. Novo arquivamento substitui o alcance anterior. `app/chamados/services/competencia_trancada.py:279`.
- Nascimentos ordinários encontram a guarda do arquivo. `app/chamados/models.py:1019`, `:1257`, `:3595`.
- **Bloqueio 1.** Após transferência, a pergunta guardada pode voltar a viver antes da devolução. O C20 usa a empresa atual e ignora o argumento `perguntas`. A consulta do app volta a apresentá-la. `app/chamados/juizes.py:1153`, `:1224`, `app/chamados/services/pergunta_no_app.py:70`.
- **Bloqueio 2.** Entre calar novembro e encerrar seus chamados, arquivar outubro pode capturar o mesmo chamado. A listagem recalcula sua competência após calar novembro. O chamado fica preso a dois arquivos. `app/chamados/services/competencia_trancada.py:197`, `:204`, `app/chamados/juizes.py:2703`.
- **Bloqueio 3.** [nome] ainda consegue devolver um chamado individual pelo seletor de status do detalhe. A transição consulta a recusa de reabertura somente para desligados. `app/templates/chamados/detalhe_local.html:393`, `app/chamados/services/acoes_chamado.py:381`, `app/chamados/models.py:167`, `app/chamados/catalogo/motor.py:151`.

**3. Corridas**

- Processo de geração antiga recusa pelo instante, inclusive sob a trava do chamado e da disputa. `app/chamados/services/competencia_trancada.py:212`, `app/chamados/models.py:1886`, `:2300`.
- Dois administradores serializam o estado pela trava da empresa. A janela entre confirmação e encerramento permanece, conforme bloqueio 2. `app/chamados/services/competencia_trancada.py:243`, `:290`.
- Resposta ordinária relê o C6 sob trava e recusa após o silêncio. `app/chamados/services/disputa_emissao.py:1663`, `:1694`.
- Batida pode resolver o chamado nesse intervalo. O encerramento relê o status e confere as perguntas vivas. `app/ponto/signals.py:246`, `app/chamados/models.py:1881`, `:1892`.
- **Fila 1.** A declaração de horário pode reutilizar pergunta calada sem carimbo e aceitar resposta que ficará escondida até a devolução. `app/chamados/services/declaracao_texto.py:268`, `:460`, `app/chamados/juizes.py:1737`.

**4. Consultas**

- `periodo_trancado` preserva o filtro financeiro. `dias_trancados` conserva uma consulta por empresa e competência, mediante UNION. `app/ponto/services/fechamento.py:1849`, `app/chamados/juizes.py:1249`.
- `carga_da_vida` conserva a tranca dos fatos e corrige a conversa que compartilha seu dia civil. `app/chamados/services/carga_pergunta_viva.py:146`.
- **Fila 2.** A Central ganha um EXISTS correlacionado por pergunta. Consultas adicionais por linha na tela [nao verificado]. `app/chamados/services/raiox.py:168`.

**5. Dinheiro**

- **Bloqueio 4.** Arquivar fecha disputa e dispara, após o commit, a retomada de regularização externa confirmada. A porta pode gravar batidas mesmo em competência trancada, recompor turnos e disparar recálculo financeiro. `app/chamados/services/competencia_trancada.py:338`, `app/chamados/signals.py:135`, `app/chamados/services/regularizacao_ext.py:67`, `:228`, `app/ponto/nucleo.py:62`, `app/ponto/registro_batida.py:282`. Alteração efetiva de exportação [nao verificado].

**6. Subida**

- **Bloqueio 5 (B4).** Worker antigo da UI pode importar tarde `competencia_trancada`, cujo topo exige `CompetenciaArquivada` ausente da memória antiga. Aprovar ou reabrir período engole o erro e informa sucesso, deixando a fila sem tratamento. `app/chamados/services/competencia_trancada.py:37`, `app/ponto/services/fechamento.py:1812`, `:1832`, `app/ponto/views.py:1402`, `:1596`.
- O processo avulso também importa esse módulo dentro de `handle`. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:21`.
- A gaveta nova com resolvedor antigo produz `NoReverseMatch` e exibe HTTP 500. `app/templates/chamados/partials/_busca_arquivados.html:9`, `app/chamados/urls.py:44`, `app/templates/core/_drawer_generico.html:29`.
- `raiox` já carrega no início das três cascas, pela cadeia de signals. Outra queda específica do core ou cron periódico [nao verificado]. `app/chamados/apps.py:8`, `app/chamados/signals.py:16`, `app/chamados/services/lista_resolver_lavrada.py:23`, `app/chamados/services/resolver.py:20`.

**7. Testes** [nao verificado]

- Os cinco dublês citados preservam as verificações de comportamento ou contagem. `app/chamados/tests/test_e1_v9.py:428`, `test_n1_perguntas_do_app.py:68`, `test_f5_v3_guarda_sob_trava.py:348`, `test_e4b_c4_tranca_memoria.py:42`, `app/ponto/tests/test_resolver_passa_na_frente.py:151`.
- **Fila 3.** O ORM ainda espiona `periodo_trancado` em duas portas desviadas para `_marcos_do_periodo`. A asserção de diferença de uma consulta tende a falhar. `app/chamados/tests/test_e4b_c4_orm.py:95`, `:136`, `:187`. Execução [nao verificado].

**8. Frases**

- **Fila 4.** A prévia promete devolução mesmo sob tranca financeira. A busca continua rotulando o arquivo mensal como “Historico”. `app/chamados/views_arquivar.py:275`, `app/chamados/services/competencia_trancada.py:385`, `app/templates/chamados/partials/_busca_arquivados.html:58`.

Resultado da pista, sete mutantes e reprodução executada dos achados [nao verificado].

## 30/12 13:59 · sessao 372d1d735e75 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: rodar suíte de medida | onde: CLAUDE.md:176 [nao verificado]

1. **Bloqueio fechado por leitura.** `tranca_viva` foi injetada e importa o `ponto.models` do ambiente isolado. `app/chamados/tests/test_e4b_c4v14_memoria.py:76,108`, `app/ponto/services/fechamento.py:1855`.
   - `Linhas` implementa `.filter()` e `.first()`. Falta `.none()`, mas o juiz descarta antecipadamente colaboradores sem empresa. `app/chamados/tests/test_e4b_classe_e_memoria.py:167,171,201`, `app/chamados/juizes.py:1174`.

2. **Destaque correto por leitura.** O DOM simulado agora representa o elemento criado pelo HTML real. A atualização da lista preserva o fio. `app/folha/tests/test_os6_botao_do_dia_c6.py:237`, `app/templates/chamados/painel_gestao.html:419,499,508`.
   - Uma nova abertura invalida legitimamente a anterior. Um POST HTMX atrasado também poderia retirar o elemento durante a espera. Essa corrida permanece [nao verificado]. `app/templates/chamados/partials/modal_fio.html:50`.

3. **MAPA correto.** A redução vem da retirada do pendente sobre o aviso de não lido em `app/core/juizes.py:823`. O registro de `app/core/selo_js.py:37` é independente. Os números 105 e 34 conferem. `app/docs/MAPA.md:229,230,241`.

4. Nenhum outro caso de nome novo ausente identificado. A extração de `cobrarMassa` já fornece `atualizarListaCentral`. A de `atualizar_posto` não entra no ramo Exigente. `app/chamados/tests/test_e5b_cobrar_massa.py:95,104`, `app/ponto/tests/test_cadastro_futuro_c3.py:192`, `app/colaboradores/services/estrutura.py:164`.

5. O anexo x_6 altera somente dois testes e o MAPA. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/folha/tests/test_os6_botao_do_dia_c6.py:237`, `app/docs/MAPA.md:103`. Comparação independente com o Git [nao verificado].

Execução dos testes, regeneração do MAPA e suíte completa [nao verificado]. [nao verificado]

## 30/12 13:54 · sessao cc593498ada1 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/folha/tests/test_os6_botao_do_dia_c6.py:237

- **T-1.** `fio-carregando` recebe `isConnected: true`. `app/folha/tests/test_os6_botao_do_dia_c6.py:237`
- **T-2.** `tranca_viva` é extraída pelo corpo real. O módulo isolado atende ao import e `Linhas` suporta `.filter().first()`. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/chamados/tests/test_e4b_classe_e_memoria.py:163,171,201`.
- **T-3.** Esperados preservados nos dois testes. [nao verificado]
- **T-4.** Nenhuma outra extração incompatível encontrada na busca textual.

**Mutantes para o Code**

- Remover a atribuição de `alvo.style.boxShadow`. `app/templates/chamados/painel_gestao.html:519`
- Remover o filtro `reaberto_em__isnull=True`. `app/ponto/services/fechamento.py:1859`

**Diff entregue:** duas linhas substituídas, saldo zero, zero linhas de produto. `git diff --check` sem erros.

Suíte e mutantes [nao verificado]. [nao verificado]

## 30/12 13:54 · sessao d1c38bb6161d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/chamados/models.py:5653

Diff pronto na cópia, sem commit. [nao verificado]

- **I-1.** `CompetenciaArquivada` subiu ao topo. `tranca_viva` permanece tardio pela A16. `app/chamados/juizes.py:14,1250`.
- **I-2.** Os dois nomes entraram no rodapé existente. Removidos os quatro imports acusados. `app/chamados/models.py:5653`.
- **I-3.** Os cinco modelos subiram ao topo do serviço. Nenhuma substituição de classe incompatível encontrada nos testes examinados. `app/chamados/services/competencia_trancada.py:37`.
- **I-4.** Imports da view elevados. O serviço não importa a view. `app/chamados/views_arquivar.py:19,21`.
- **I-5.** Dublês ajustados, com as asserções dos quatro testes preservadas por comparação AST. [nao verificado]

| Teste | Local | [nao verificado]
|---|---|
| E4B memória | `test_e4b_c4_tranca_memoria.py:42,51` |
| E1 | `test_e1_v9.py:428` |
| N1 | `test_n1_perguntas_do_app.py:68` |
| F5 | `test_f5_v3_guarda_sob_trava.py:348` |

O teste da carga antecipada passou a interceptar o nome importado pela view. Enxuguei oito linhas da prova do arquivo mensal, preservando suas 122 asserções. `app/chamados/tests/test_arquivo_competencia.py:311`.

**I-6 — Ordem de carga**

- `models` primeiro. Define as classes, chega ao rodapé e carrega `juizes`, que encontra os modelos definidos. `app/chamados/models.py:41,4889,5653` e `app/chamados/juizes.py:14`.
- `juizes` primeiro, com ambos os módulos frios. Seu import carrega `models`, cujo rodapé tenta consumir `juizes` ainda parcialmente inicializado. Esse ciclo de carga a frio já existia na BASE. A inicialização normal do Django carrega os modelos pelo registro de apps. `app/config/settings/base.py:22`. Execução efetiva [nao verificado].

**Imports tardios restantes do x_2**

| Nome | Local |
|---|---|
| `tranca_viva` | `app/chamados/juizes.py:1250` |
| `VIA_COMPETENCIA_ARQUIVO` | `app/chamados/services/disputa_emissao.py:2191,2268` |
| `VIA_COMPETENCIA_ARQUIVO` | `app/ponto/services/cluster_espurio.py:104` |

Ambos os nomes existem em `ab9ef19b23ed17b8feff3d2af0ca140cfd3fdf5f`.

**Teto contra ab9ef19b**, medido por `git diff --numstat`, excluindo `app/docs/`.

| Categoria | Antes | Agora | Teto |
|---|---:|---:|---:|
| Produto com migration | 392 | 385 | 392 |
| Testes | 499 | 500 | 500 | [nao verificado]

**RED e mutantes para o Code**

- Reintroduzir o import tardio de `CompetenciaArquivada` em `_marcos_do_periodo`. O selo deverá acusá-lo contra o degrau 1. `app/chamados/juizes.py:1249`.
- Substituir o corpo de `_marcos_do_periodo` por `return None`. A asserção de tranca do E1 e as contagens de E4B, N1 e F5 deverão falhar nos locais indicados acima.

Execução dos RED, mutantes, selo e suíte [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0.

## 30/12 13:50 · sessao 8a0769cf78ec · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir dublê da tranca e verificar suíte | onde: app/chamados/tests/test_e4b_c4v14_memoria.py:76

**Elo 1 — Gestão de Campo**

- Pode subir antes de Uniformes. Usa cadastro, vínculos, contas e situação exibida, sem dependência identificada dos modelos novos. `app/core/views_supervisao_campo.py:43,55,204,238`.
- O campo opcional `peca` só entra no filtro quando declarado pelo leitor. `app/core/filtro.py:70,182`.

**Elo 2 — Central limpa**

- **Saldo 1.** Correta a classificação da diferença de negrito no histórico. O leitor por pessoa considera a cobrança viva e o leitor por chamado considera suas mensagens. A diferença é visual, sem perda de mensagens ou gravação. `app/chamados/services/painel.py:238,318,383,515`. `CLAUDE.md:166`.
- **Saldo 2.** A página própria do fio já deixava as mensagens sem carimbo pelo DP, inclusive por contrato explícito de teste. O detalhe carimba somente a leitura pelo colaborador. É comportamento anterior à volta. `app/chamados/tests/test_paridade_fio_modal_f8.py:73,79`, `app/chamados/views.py:263,784`.
- **Fila de implantação.** Sim, um processo com modelo antigo carregado que importar o painel novo pode receber `FieldError` ao consultar `abertura_lida_dp`, antes da gravação do placar. `app/core/management/commands/lavrar_badge_navbar.py:24,40,93`, `app/chamados/services/painel.py:240`.
- Comando `lavrar_badge_navbar --apply`, orçamento de 210 segundos, disparo a cada 300 segundos. `app/config/crons_duracao.json:37`, `app/config/crons.py:436`.
- O envelope registra a saída, abre aviso de cron quebrado e encerra com o código do erro. Uma corrida posterior bem-sucedida encerra o aviso. `bin/cron_run.sh:11,27,38`. Ocorrência efetiva no merge [nao verificado].

**Elo 3 — Arquivo por mês**

- Em produção, com empresa, conserva filtro e `.first()`. Sem empresa, `.none().first()` devolve `None`, como antes. `app/ponto/services/fechamento.py:1849,1855`.
- **Bloqueia 1.** O teste extrai isoladamente `periodo_trancado`, que agora precisa de `tranca_viva` ausente do ambiente. A execução desse corpo dará `NameError`. `app/chamados/tests/test_e4b_c4v14_memoria.py:76`, `app/chamados/tests/e4_apoio.py:14,19`. A suíte verde é obrigatória pelo `CLAUDE.md:176`. Execução [nao verificado].
- `VIA_COMPETENCIA_ARQUIVO` não tem consumidor identificado e está fora de `VIAS_ENCERRAMENTO`. Portanto, sua declaração não altera lista, contagem ou vigia. `app/chamados/catalogo/motor.py:93,94`.

**Elo 4 — Uniformes**

- Lista, histórico e gaveta usam a leitura de Uniformes. A prioridade Exigente pertence a esse elo. `app/colaboradores/views_uniformes.py:42,108`, `app/colaboradores/services/uniformes.py:141,162`.

**GPS retirado**

- Os testes da Central ainda usam casos GPS existentes. `app/chamados/tests/test_central_rapida.py:56,86,139`, `app/chamados/tests/test_smoke_central_limpa.py:96`.
- Permanecem textos e chamadas da implementação anterior de GPS. `app/chamados/services/resolver_caso.py:194,443`, `app/ponto/signals.py:331`. Não identifiquei dependência das alterações retiradas nos quatro diffs fornecidos.
- Mensagens de commits, hash Git, suíte executada e produção [nao verificado]. [nao verificado]

## 30/12 13:43 · sessao 3e417eeacbf1 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | degraus 2 | linhas do degrau 1 8 P e 0 T | proximo: separar tranca_viva e VIA_COMPETENCIA_ARQUIVO | onde: app/ponto/services/fechamento.py:1852

**1. Os 16 sítios, por nome novo**

| Nome | Sítios acusados no x_1 |
|---|---|
| `tranca_viva` | chamados/juizes.py:1250 |
| `CompetenciaArquivada` | chamados/juizes.py:1251,2702; chamados/services/competencia_trancada.py:193,210,236,375; chamados/views_arquivar.py:245 |
| `chamado_em_mes_arquivado` | chamados/models.py:1019,1258,1466,1887 |
| `VIA_COMPETENCIA_ARQUIVO` | chamados/services/disputa_emissao.py:2191,2268; ponto/services/cluster_espurio.py:104 |
| `chamados_por_mes` e `operar_arquivo` | chamados/views_arquivar.py:246 |

Cadeia de dependências:

- `tranca_viva` + `CompetenciaArquivada` → `_marcos_do_periodo` → `dias_trancados`. app/chamados/juizes.py:1227,1249-1258.
- `dias_trancados` + `CompetenciaArquivada` → `chamado_em_mes_arquivado` e `chamados_por_mes`. app/chamados/juizes.py:2700-2711; app/chamados/services/competencia_trancada.py:188-206.
- `chamados_por_mes` → `medir_arquivo` → `operar_arquivo`, que também precisa do disparador ampliado. app/chamados/services/competencia_trancada.py:208,216,257,292.
- A constante da via é independente dessa cadeia. app/chamados/catalogo/motor.py:93.

**2. Degrau 1 e ordem de carga**

O mínimo estrito para o selo é um nome, `tranca_viva`. Recomendo dois para preservar os testes que executam isoladamente os corpos de `disputa_emissao`. Mover a constante ao topo exigiria adaptar esses testes, com o teto já cheio. app/chamados/tests/test_e4b_classe_e_memoria.py:370-390; app/chamados/tests/test_os6_relogio_memoria.py:58-62.

Degrau 1:

- `tranca_viva` e a delegação de `periodo_trancado`. app/ponto/services/fechamento.py:1849-1859.
- Somente a atribuição de `VIA_COMPETENCIA_ARQUIVO`. app/chamados/catalogo/motor.py:93.

O único import tardio do primeiro degrau é `PeriodoFechado`, que o corpo anterior já importava. Zero acusações previsto contra o dado x_1. Execução efetiva do selo [nao verificado].

No degrau 2, subir ao escopo de módulo:

- `CompetenciaArquivada` em `juizes.py`, na lista que já importa os modelos. app/chamados/juizes.py:14-17.
- `chamado_em_mes_arquivado` e `competencia_do_chamado` no **rodapé existente** de `models.py`. As classes já estão definidas quando esse import carrega os juízes. app/chamados/models.py:5657-5659; app/chamados/juizes.py:14-17.
- Os modelos usados por `competencia_trancada.py`. Seu topo depende de `fecho_runtime`, cujo topo tem apenas biblioteca padrão. app/chamados/services/competencia_trancada.py:36-41; app/chamados/services/fecho_runtime.py:7-9.
- `CompetenciaArquivada`, `chamados_por_mes` e `operar_arquivo` no topo da view, depois do import dos modelos. O serviço não importa a view no topo. app/chamados/views_arquivar.py:19-25; app/chamados/services/competencia_trancada.py:36-41.

Isso é mudança real da ordem de carga, expressamente autorizada em app/docs/CORTES.md:2421.

`tranca_viva` precisa permanecer tardio em chamados, pela A16. app/core/tests/test_contract_direcao_a16.py:112-122.

**3. Efeito do degrau 1 sozinho e contratos**

- `tranca_viva` já terá leitor, `periodo_trancado`. Conserva filtro e `.first()`. Sem empresa continua retornando `None` pelo leitor. app/ponto/services/fechamento.py:1849-1859.
- A constante fica disponível, sem ampliar as vias aceitas. Nenhum fechamento novo é habilitado. app/chamados/catalogo/motor.py:93-95; app/chamados/models.py:283.
- A tabela fica para o degrau 2. Modelo, migration e registros de família e porta devem subir juntos. app/chamados/models.py:41-48; app/chamados/migrations/0066_competencia_arquivada.py:1-22; app/core/portas.py:59,252.
- `VIAS_ENCERRAMENTO`, rótulos do vigia e seu teste ficam juntos no degrau 2. Os testes comparam conjuntos exatos. app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:211,236-250,355-367.
- CHECK de vias não consta na declaração do modelo. O campo é `CharField` e o motor valida a via. app/chamados/models.py:78,127-138,283. Schema efetivo de produção [nao verificado].
- Choices e portas de exceção da disputa acompanham a migration e suas guardas no degrau 2. app/chamados/models.py:2065-2074,2089-2092,2242.
- Juízes C14, C20 e K7 já estão registrados. A extração de `tranca_viva` conserva K7. app/core/juizes.py:309,315,354; app/chamados/tests/test_contract_juiz_chamado.py:24-46.
- Modelos e portas são conferidos por app/core/tests/test_censo_escritas.py:312,354 e app/chamados/tests/test_chokepoint_chamado_gate.py:374-416.
- O codinome RBAC já existe na prova da peça. app/chamados/tests/test_arquivo_competencia.py:32; app/core/tests/test_contract_intake.py:47-55.
- Os campos da tabela nova não casam com o padrão nominal do inventário pessoal. app/chamados/models.py:41-48; bin/sombra_regras_pessoais.py:193-196; bin/tests/test_inventario_pessoal_no_commit.sh:46.

**4. Corte e teto**

- D1: hunk `@@ -1849,10 +1849,14` de fechamento, 7 adições, mais a constante do motor, 1 adição. **8 P e 0 T**.
- D2: todo o restante de x_2, incluindo a ampliação do motor, a migration inteira, os escritores, as telas e a troca do sinal. app/chamados/catalogo/motor.py:94-95; app/colaboradores/models.py:6; app/ponto/apps.py:9-10.
- Pelo teto informado de 400 P, sobram 392 P antes das realocações. Os imports descritos acima economizam linhas. Nenhuma linha do D1 precisa ser adicionada novamente no D2.

**5. Testes** [nao verificado]

D1 executa os testes já existentes da tranca e do contrato de vias. app/ponto/tests/test_marco_da_competencia.py:41-51,120-128; app/chamados/tests/test_contract_status_nucleo.py:49-61.

Os testes novos da peça pertencem ao D2, inclusive a rota, o vigia e a consulta unificada. app/chamados/tests/test_arquivo_competencia.py:64-81,292-297.

**Achei três incompatibilidades ainda presentes na prova do D2:**

- O teste em memória extrai `dias_trancados` sem fornecer `_marcos_do_periodo`. app/chamados/tests/test_e4b_c4_tranca_memoria.py:40-50.
- Dois testes ainda simulam ou contam `periodo_trancado`, que deixa de ser chamado pelo juiz ampliado. app/chamados/tests/test_e1_v9.py:425-430; app/chamados/tests/test_n1_perguntas_do_app.py:67-72.

O teto final de 500 T, após esses acertos, permanece [nao verificado].

**6. Volta atrás**

- Reverter D1 com D2 no ar quebra a referência à constante e o import de `tranca_viva`. app/chamados/catalogo/motor.py:95; app/chamados/juizes.py:1250.
- Reverter D2 primeiro preserva os dois nomes do D1. Se já houve arquivamento, o revert não devolve os chamados encerrados. A devolução precisa ser tratada enquanto a porta existe e pode ser impedida pela tranca financeira. app/chamados/services/competencia_trancada.py:285-292,388-389.
- O revert de código tampouco desfaz automaticamente a migration. bin/deploy.sh:295.

**7. L-111**

A lei trata da função que perdeu seu último chamador. `tranca_viva` já nasce com chamador real. A constante aguarda seu consumidor. app/docs/LEIS.md:139; app/ponto/services/fechamento.py:1852.

A publicação em duas etapas está prevista no Expand-Contract e tem precedente explícito no próprio comboio anterior. app/docs/PLANO-PADROES.md:88-95; app/docs/RELATO.md:27535,27546.

**8. Número mínimo**

Um degrau de nomes e outro com o restante, portanto **dois comboios**. O import tardio de `tranca_viva` impede um comboio único pela A16 e pela comparação com o ar anterior. bin/import_tardio_contra_o_ar.py:168-200; app/core/tests/test_contract_direcao_a16.py:112-122.

**9. PERGUNTAS DE LEI: 0.** app/docs/CORTES.md:2421; app/docs/PLANO-PADROES.md:88-95.

## 30/12 13:43 · sessao 864d203f0e36 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | bloqueia 3 | saldo 2 | cabe nao | proximo: retirar a peça do comboio | onde: CLAUDE.md:277

### 2 — SALDO

- **Herdado.** O leitor já descartava a raiz quando havia lista. O diff começa a mudar a reavaliação na linha 436. `app/ponto/services/geofence.py:409–414`
- O produtor atual nasce com a raiz dentro da lista. As batidas seguintes são agregadas. `app/ponto/services/geofence.py:345–401`
- Dos 237 chamados medidos, nenhum apresenta o legado defeituoso. Outros esquemas [nao verificado]. `x_1_saida.txt:3–5`
- O eventual fechamento indevido deixaria nota e auditoria. Reabertura efetiva [nao verificado]. `app/ponto/services/geofence.py:458–467`
- Aplica-se a regra de reprodução sem produtor demonstrado nas portas pertinentes. `CLAUDE.md:169–170`

### 3 — BLOQUEIA

- **Herdado, com exposição nova.** Antes, o julgamento acontecia nas linhas 444–445 e o fechamento nas linhas 451–454. O diff acrescenta a troca automática de posto. `app/ponto/services/geofence.py:450–460`, `app/ponto/signals.py:337–350`
- Uma batida pelo aplicativo pode gerar alerta fora e agregar a ocorrência ao mesmo chamado vivo durante esse intervalo. `app/api/views_core.py:773–780`, `app/ponto/services/geofence.py:319–367`
- `retratar_com_motivo` toma a trava e relê `justificativa_relacionada`. O julgamento GPS permanece o anterior. `app/chamados/reconciliador.py:578–599`
- A exposição aumenta. O cron atual das 07:24 apenas alarma. O evento novo fecha chamados após cada troca efetiva de posto. Frequência real da corrida [nao verificado]. `app/config/crons.py:554`, `app/ponto/management/commands/reconciliar_geofence.py:38–44`
- Estrago possível, chamado resolvido apesar de ainda sustentado por uma batida, com nota e auditoria incorretas. Volta efetiva [nao verificado]. `app/chamados/reconciliador.py:654–669`
- Bloqueia por **bug provado no caminho da fatia** e pelo requisito de preservar chamados com batida ainda acusando. `CLAUDE.md:167–169`, `x_4_GPS-POSTO-DA-PESSOA-3012-0900.txt:18`
- Conserto de origem, travar cada candidato, refrescar o chamado e consultar novamente o mesmo juiz antes do fechamento.
- Conta proposta **+14 produto e +15 teste**. Inclui teste intercalando o produtor real `verificar_geofence` entre julgamento e fechamento. `app/ponto/services/geofence.py:452–467`, `app/ponto/tests/test_reconciliar_geofence.py:169`
- Isoladamente, 159/205. Cortes equivalentes preservando comportamento e testes [nao verificado]. [nao verificado]

### 4 — BLOQUEIA

- **Herdado, com consequência nova.** A edição já carregava o cadastro antes da trava e podia devolver o posto antigo. A peça acrescenta o evento que reage a essa devolução. `app/colaboradores/views.py:1520,1634`, `app/colaboradores/services/colaborador.py:163–177`, `app/colaboradores/models.py:448–453`
- Produtor real, edição cadastral concorrente com transferência de posto. Frequência [nao verificado]. `app/colaboradores/views.py:1634,1694`
- A transferência deixa histórico, mas o cadastro pode devolver silenciosamente o posto anterior e provocar fechamento pelo posto errado. `app/colaboradores/views.py:1698–1706`, `app/ponto/signals.py:337–350`
- Bloqueia por **misturar dado em silêncio**. `CLAUDE.md:166–168`
- Conserto de **+1 produto**, antes da releitura dos reservados, `reservados.update({'posto'} - OPERACOES[operacao])`. Somente a operação de posto possui esse campo. `app/colaboradores/services/colaborador.py:35–48,169`
- **+5 teste**, carregar cadastro antigo, transferir, salvar o cadastro antigo e conferir posto preservado e evento único. `app/ponto/tests/test_reconciliar_geofence.py:158–167`
- Compensa uma linha de produto ligando diretamente o consumidor do sinal, com `**kwargs` na assinatura existente. `app/ponto/apps.py:10–11`, `app/ponto/signals.py:337`

### 5 — SALDO

- **Herdado.** Antes do diff, ambos os botões Aceitar já eram oferecidos incondicionalmente no ramo GPS. `app/chamados/services/resolver_caso.py:212–229` (antes, hunk `-185,18`).
- Existem dois chamados reais com todas as batidas retiradas. A gaveta antiga oferece Aceitar se eles chegam ao ramo GPS sem pergunta aberta. A presença dessas perguntas nos dois casos [nao verificado]. `x_1_saida.txt:3`, `app/chamados/services/resolver_caso.py:460–465`
- Autorizar grava nota, fechamento e, conforme a escolha, advertência. A marca retirada permanece retirada. `app/chamados/services/acoes_chamado.py:223–286`
- O aval preserva Aceitar e manda contar apenas as batidas não retiradas. Não prescreve o caso zero. `x_4_GPS-POSTO-DA-PESSOA-3012-0900.txt:10`
- O dado não demonstra aceite efetivamente errado nem regressão de gravação. Segue ao saldo pelo PRINCÍPIO. `CLAUDE.md:166–170`

### 6 — BLOQUEIA

- **Novo na promessa da decisão.** A confirmação antiga cobre o JSON. A peça passa a anunciar somente as batidas de pé e registrar quantas foram aceitas. `app/chamados/services/acoes_chamado.py:35–38,347–361`, `app/chamados/services/resolver_caso.py:212–227`
- Produtor real, retirar ou restaurar batida pelo Espelho enquanto a gaveta está aberta. O JSON GPS permanece igual. Frequência [nao verificado]. `app/ponto/views.py:3530–3549`, `app/ponto/services/retratar_humano.py:185–220`
- A confirmação pode fechar sobre conjunto diferente do apresentado, inclusive quando a quantidade continua igual. A nota registra a quantidade vigente. `app/chamados/services/fio.py:977–990`, `app/chamados/services/acoes_chamado.py:347–361`
- Bloqueia por **regressão criada pela volta**. `CLAUDE.md:167–169`
- Conserto de **+7 produto**, token GPS incluindo os IDs de pé efetivamente apresentados, conferido sob a trava existente. **+10 teste**, incluindo troca de IDs com mesma quantidade e ajuste dos consumidores do token. `app/chamados/services/acoes_chamado.py:304`, `app/chamados/services/resolver_caso.py:215`, `app/chamados/services/fio.py:986`
- Compensa uma entrada eliminando a variável intermediária `rotulo`. `app/chamados/services/resolver_caso.py:224–225`

### Teto e decisão

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Teto ocupado | 145 | 190 |
| Correções propostas | +22 | +30 |
| Cortes identificados | −2 | −2 |
| Total | **165** | **218** |

Os dois cortes de teste agrupam as verificações repetidas de textos e a verificação de tipo, notas e estado. `app/chamados/tests/test_resolver_atos.py:247–251,260–262`

Contagem dos desenhos, sem execução. Redução adicional suficiente preservando comportamento e testes [nao verificado]. [nao verificado]

**A peça sai deste comboio.** A ENTRADA-DE-OBRA item (5) manda reduzir ao que cabe ou encerrar pela saída do item (3), sujeito ao PRINCÍPIO. `CLAUDE.md:269–271,277–281`

**PERGUNTAS DE LEI: 0.** `CLAUDE.md:166–170,277–281`

## 30/12 13:42 · sessao 63ae19d4d4bf · - · - · origem=Ronald (tmux)

- **B2 — SALDO.** Defeito herdado. O leitor de ocorrências, `app/ponto/services/geofence.py:409–414`, permanece igual ao anterior. O produtor atual nasce com raiz e lista contendo a mesma batida, `app/ponto/services/geofence.py:383–401`. A sonda não encontrou o legado necessário entre 237 chamados vivos. Outros esquemas [nao verificado]. Aplica-se `CLAUDE.md:169–170`.
- **B3 — BLOQUEIA.** Corrida herdada, com exposição nova pelo evento após troca do posto, `app/ponto/signals.py:337–350`. O cron atual usa `--alarme`, sem gravar, `app/config/crons.py:554`, `app/ponto/management/commands/reconciliar_geofence.py:26,38–44`. A batida pelo Core pode agregar ocorrência concorrente, `app/api/views_core.py:777`, `app/ponto/services/geofence.py:357–367`. O fechamento trava e relê justificativa e estado, sem rejulgar GPS, `app/chamados/reconciliador.py:578–599`, `app/chamados/models.py:789–809`. Fica encerrado indevidamente com trilha, `app/ponto/services/geofence.py:458–467`. Reabertura operacional desse caso e frequência real [nao verificado]. Aplica-se `CLAUDE.md:167–169`.
- Corrigir B3 em `app/ponto/services/geofence.py:452–467`, travando e relendo cada candidato antes de confirmar pelo mesmo juiz. Desenho de 14 linhas de produto e RED de 15 linhas de teste, incluindo confirmação da ocorrência agregada pelo produtor real. Total isolado 159/205. O único corte equivalente identificado economiza seis linhas de produto no helper `app/chamados/services/acoes_chamado.py:304–310`, sujeito à solução do B6. Execução dos testes [nao verificado].

## 30/12 13:40 · sessao b8330a1f35ad · - · - · origem=Ronald (tmux)

**4 — BLOQUEIA.** O cadastro já devolvia o posto antigo antes da peça. O produtor é a edição de cadastro concorrente com transferência, pois a instância é carregada antes da trava e `salvar_inteiro` relê apenas os campos reservados. A peça acrescenta o evento que pode encerrar chamados imediatamente pelo posto devolvido. `app/colaboradores/views.py:1520,1634,1692`; `app/colaboradores/services/colaborador.py:163,167,176`; `app/colaboradores/models.py:448–453`; `app/ponto/signals.py:337–350`.

A transferência deixa histórico, enquanto a edição devolve silenciosamente o posto anterior. Frequência real [nao verificado]. Aplica-se “corrompe ou mistura dado em silêncio”, `CLAUDE.md:166–170`.

Correção de origem com uma entrada antes de `app/colaboradores/services/colaborador.py:169`:

```python
reservados.update({'posto'} - OPERACOES[operacao])
```

Somente a operação `posto` possui esse campo (`:35–48`), e somente as portas de transferência a utilizam (`app/colaboradores/views.py:443,1694`).

Teste adicional de cinco linhas no teste existente de evento (`app/ponto/tests/test_reconciliar_geofence.py:158–167`), conforme enviado ao coordenador, preservando as verificações atuais. Cortes equivalentes de produto e teste identificados e comunicados. Cabe isoladamente em 145/190 [nao verificado por execução].

## 30/12 13:40 · sessao fc6f00386bf9 · - · - · origem=Ronald (tmux)

- Mínimo teórico de dois comboios, primeiro apenas `tranca_viva` (7 adições brutas, saldo +4). O próprio `periodo_trancado` passa a chamá-la, mantendo o filtro e `.first()`. `PeriodoFechado` já existia no ar segundo x_2. `app/ponto/services/fechamento.py:1849–1860`.
- No segundo, é possível mover imports de `CompetenciaArquivada`, das vias e dos serviços aos topos efetivos. O import dos juízes de modelos deve entrar no rodapé existente, depois das definições que os juízes importam. `app/chamados/models.py:5657`, `app/chamados/juizes.py:14–17`.
- Esse movimento tem autorização expressa e preserva o selo. `app/docs/CORTES.md:2421`. `tranca_viva` deve permanecer tardio pela A16. `app/core/tests/test_contract_direcao_a16.py:112–122`.
- Contudo, mover as vias altera dependências dos testes que extraem funções isoladas. Preservar esses imports tardios exige incluir `VIA_COMPETENCIA_ARQUIVO` no primeiro comboio. `app/chamados/tests/test_e4b_classe_e_memoria.py:370–390`, `app/chamados/tests/test_os6_relogio_memoria.py:58–62`.
- A peça ainda contém testes que simulam a antiga `periodo_trancado` e não a nova `_marcos_do_periodo`, exigindo conferência no segundo comboio. `app/chamados/tests/test_e4b_c4_tranca_memoria.py:40–50`, `app/chamados/tests/test_e1_v9.py:425–430`, `app/chamados/tests/test_n1_perguntas_do_app.py:67–72`.
- L-111 trata de função que perdeu o último chamador. O primeiro degrau de `tranca_viva` já tem chamador real. `app/docs/LEIS.md:139`, `app/ponto/services/fechamento.py:1852`.

## 30/12 13:40 · sessao 321fef77a913 · - · - · origem=Ronald (tmux)

- Degrau 1 deve levar `CompetenciaArquivada`, migration 0066 inteira, choices correspondentes e os dois registros em `core/portas.py:59,252`. Contratos `test_censo_escritas.py:312,354` e `test_chokepoint_chamado_gate.py:382,394`.
- Levar somente a constante `VIA_COMPETENCIA_ARQUIVO`, mantendo a extensão de `VIAS_ENCERRAMENTO` para o degrau 2, junto à rotulação do vigia e seu teste. `motor.py:93-95`, `test_o169_cluster_encerrado_sem_lastro.py:211-250,355-367`. [nao verificado]
- Há validação das vias no motor, sem CHECK correspondente na declaração do modelo. `models.py:78,127-138,283`. Choices de fechamento precisam acompanhar a migration, mas a nova porta de exceção espera suas guardas no degrau 2. `models.py:2065-2074,2089-2092,2240-2244`.
- A L-111 trata de função que perdeu seu leitor. A expansão com nome antes do leitor tem precedente explícito no comboio anterior e no Parallel Change. `LEIS.md:139,150`, `PLANO-PADROES.md:88-95`, `RELATO.md:27533-27535`.
- Os testes novos do arquivo mensal dependem da funcionalidade seguinte. `test_arquivo_competencia.py:64-81,292-297`. Degrau 1 pode ter zero linhas de teste novas e executar os contratos existentes, incluindo `test_marco_da_competencia.py:48,51,125`. [nao verificado]
- A fase intermediária disponibiliza símbolos que ainda dependem de assinaturas do degrau seguinte, portanto uma chamada manual nessa janela pode falhar. `competencia_trancada.py:200,253,290`, `juizes.py:2709`. Resultados em produção [nao verificado].

## 30/12 13:40 · sessao 7e594734742b · - · - · origem=Ronald (tmux)

- L-111 incide sobre função que **perdeu** seu último chamador. O degrau temporário segue L-127, Expand-Contract, que exige conservar a fonte dos leitores durante expansão. Há precedente explícito para publicar primeiro o nome e depois seu leitor. `app/docs/LEIS.md:139`, `app/docs/PLANO-PADROES.md:88–94`, `app/docs/RELATO.md:27535,27546,27550`.
- Testes existentes que preservam a tranca no D1: `app/ponto/tests/test_marco_da_competencia.py:41–51,119–126`. Os casos novos de vigia, rota e consulta unificada exigem os consumidores correspondentes no ar. `app/chamados/tests/test_arquivo_competencia.py:64–81,292–297`.
- Se o D1 incluir os corpos dos seis nomes, `chamado_em_mes_arquivado` e `chamados_por_mes` dependem do novo argumento `so_arquivo`, e `operar_arquivo` depende do argumento `arquivo` do disparador. São dependências funcionais além do selo. `app/chamados/juizes.py:2709`, `app/chamados/services/competencia_trancada.py:199,292`.
- Alternativa para manter esses dois serviços no D2: importá-los no topo de `views_arquivar`, cuja cadeia atual já importa modelos e serviços. A direção inversa no topo não aparece em `competencia_trancada.py:36–41` nem `fecho_runtime.py:7–9`. `app/chamados/views_arquivar.py:19–25`.
- Reverter D2 antes de D1. O revert de código não desfaz arquivamentos já gravados nem migrações. O deploy executa `migrate_schemas` sem alvo antes do reload. A devolução precisa ocorrer enquanto a porta existe e pode devolver zero sob tranca financeira. `bin/deploy.sh:290–302`, `app/chamados/services/competencia_trancada.py:285–292,388–389`.
- Perguntas de lei: 0 para a ordem de publicação. A confirmação do selo e da suíte no recorte exato permanece [nao verificado]. [nao verificado]

## 30/12 13:35 · sessao 3d7e8e658693 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: corrigir e verificar novamente | onde: app/ponto/services/geofence.py:409

**Elo 1 — Central**

- **Bloqueia 1.** No histórico, uma mensagem não lida pode deixar o chamado em negrito e a mesma pessoa sem destaque. Os dois leitores usam universos diferentes. `app/chamados/services/painel.py:238,383,516`.
- O placar periódico também atualiza a pílula sem atualizar os negritos da lista. `app/templates/chamados/painel_gestao.html:336,374`.
- A abertura pelo site nasce falsa quando tem texto. A abertura pela equipe fica nula. App e benefício registram a abertura como nota. `app/chamados/services/abertura.py:53,182`, `app/api/views.py:2149`, `app/colaboradores/views.py:2352`.
- **Fila 1.** Modal e recibo do Resolver marcam a abertura como lida. A página independente do fio e o detalhe continuam sem esse carimbo pelo DP. Confirmar o alcance desejado. `app/chamados/views.py:263,784,1045`, `app/chamados/services/resolver_caso.py:330`.

**Elo 2 — Troca de posto**

- **Bloqueia 2.** Chamado legado com batida original fora recebe uma ocorrência nova dentro. A reavaliação passa a considerar somente a lista agregada, esquecendo a original. Pode encerrar indevidamente. `app/ponto/services/geofence.py:366,409`, `app/chamados/services/contexto.py:146`.
- **Bloqueia 3.** A reavaliação decide antes de tomar a trava. Outra batida fora pode entrar no chamado nesse intervalo. A porta de fechamento relê o estado, sem rejulgar as ocorrências. `app/ponto/services/geofence.py:450,457`, `app/chamados/reconciliador.py:578`, `app/chamados/models.py:789`.
- **Bloqueia 4.** Uma edição concorrente do cadastro pode devolver o posto antigo: a gravação integral preserva o posto da instância anterior à trava. O sinal novo então reavalia pelo posto devolvido indevidamente. `app/colaboradores/views.py:1520,1634`, `app/colaboradores/services/colaborador.py:156,176`, `app/colaboradores/models.py:454`.
- As portas examinadas de troca passam pelo save. A escrita em lote recusa posto. `app/colaboradores/views.py:443,849,883,1694`, `app/colaboradores/services/colaborador.py:181`.
- O consumidor é registrado uma vez e agenda a reavaliação após o commit. Duas trocas efetivas na mesma transação podem agendar duas reavaliações. `app/ponto/apps.py:10`, `app/ponto/signals.py:337`.
- A cerca de competência entregue protege escritas de perguntas. O fechamento isolado de um chamado GPS sem pergunta não tem esse veto pelo dia da batida. `app/chamados/reconciliador.py:562`, `app/chamados/services/fio.py:2036`.

**Elo 3 — Gaveta GPS**

- **Bloqueia 5.** Com todas as batidas retiradas, a gaveta ainda oferece “Aceitar a batida” e “Aceitar com advertência”. A porta permite registrar essa aceitação. `app/chamados/services/resolver_caso.py:216`, `app/chamados/services/acoes_chamado.py:223`.
- **Bloqueia 6.** A confirmação protege somente o JSON do chamado. Se outra batida for retirada ou restaurada entre a abertura e a decisão, o conjunto aceito pode divergir do anunciado. `app/chamados/services/acoes_chamado.py:35,346`, `app/chamados/services/fio.py:986`.
- A seleção da linha atualiza o mapa, o rótulo e o ID enviado à recusa. `app/templates/chamados/partials/_js_resolver.html:848`.
- Sem posto ou coordenadas, o raio tem valor padrão e o mapa fica oculto. A gaveta identifica a pessoa sem posto. `app/ponto/services/geofence.py:199`, `app/static/js/geo-colab-map.js:119`, `app/templates/chamados/partials/_resolver_pessoa.html:20`.

**Elo 4 — Uniformes**

- Lista, histórico, PDF e gaveta usam `ler_pedidos`. O prazo do encerrado termina no dia do último passo. `app/colaboradores/views_uniformes.py:42,64,109`, `app/colaboradores/services/uniformes.py:155`.
- Não encontrei dependência da pílula retirada no painel da Central. [nao verificado]

**Elo 5 — Gestão de campo**

- A seleção automática de supervisor muda o estado visual. As gravações examinadas exigem clique ou arrasto e conferem o dono observado sob trava. `app/templates/core/partials/_supervisores_script.html:31,331,528`, `app/colaboradores/services/estrutura.py:304,332`.

**Recarga e comprovação**

- **Fila 2.** Conferir processos avulsos e cron antigos. O painel novo consulta `abertura_lida_dp`, que o modelo antigo desconhece. O cron importa o serviço durante a execução. `app/chamados/services/painel.py:240`, `app/core/management/commands/lavrar_badge_navbar.py:24`.
- O caminho de batida do core usa o serviço de geofence. A execução durante a recarga e a ordem das migrações permanecem [nao verificado]. `app/api/views_core.py:777`.
- Mensagens dos commits, hash Git, testes executados e estado efetivo de produção [nao verificado]. [nao verificado]

## 30/12 13:34 · sessao a33a44b33a41 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar x_1 | onde: app/ponto/apps.py:2

Diff pronto na cópia, sem commit. [nao verificado]

- **H-1** — Aviso próprio com `Signal()` e comentário explicativo. `app/colaboradores/sinais.py:1`.
- **H-2** — Import no topo, emissão preservada. `app/colaboradores/models.py:5` e `:452`.
- **H-3** — Import no topo e conexão preservada com `weak=False`, `**kwargs` e mesmo `dispatch_uid`. `app/ponto/apps.py:2` e `:10`.
- **H-4** — Somente os três arquivos autorizados foram alterados, conforme `git status --short`.

**Teto de produto** — 80 + 2 = **82/82 linhas** contra `cd3ee990ee07d21a6084d3eaf6159917408fb6d5`, incluindo o arquivo novo `app/colaboradores/sinais.py:1`. Zero linhas de teste adicionadas.

**RED e mutante** — O anexo x_1 comprova o vermelho na BASE. O mutante restaura o import tardio de `colaboradores.models` dentro de `ready`. Espera-se que o selo volte a acusá-lo (`bin/tests/test_import_tardio_contra_o_ar.sh:25`).

Resultado do selo após a cura [nao verificado]. Certificação a cargo do Code.

## 30/12 13:31 · sessao 1b40197fb47d · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suíte e RED | onde: app/chamados/tests/test_central_rapida.py:154

- **N-1.** Dois avisos inseridos antes do primeiro `self.get()`, ambos com `lido_dp_em=None`. Conferências preservadas. `app/chamados/tests/test_central_rapida.py:154-157`
- **N-2.** Antes: 222 linhas. Depois: 222 linhas. `app/chamados/tests/test_central_rapida.py:222`
- **N-3.** Diff restrito ao teste indicado, sem alterações no produto. `app/chamados/tests/test_central_rapida.py:154-155`

**RED esperado:** retirar `autor_tipo='colaborador'` em `app/chamados/services/painel.py:240` faz a contagem subir de 1 para 2. [nao verificado]

Diff pronto, sem commit. Suíte e RED pendentes de certificação. [nao verificado]

## 30/12 13:30 · sessao 403cba6e7940 · FOLHA-GESTAO-ETAPA-4 · leitura · origem=Code

RESUMO: achado | cabe nao | produto ~690 | teste ~275 | proximo: fechar teto da extracao e escrever RED | onde: app/templates/chamados/partials/_js_resolver.html:24

O `x_1_aval.txt` não está na cópia. As referências a ele usam as linhas do anexo fornecido. O hash e a contagem efetiva do futuro diff estão [nao verificado].

## 1. Já faz?

- Na Folha, clicar no nome abre `painel_colaborador`, com mês e ano escolhidos. A seta abre os detalhes do fechamento. Isso vale também em colunas. `app/templates/folha/_gestao_lista.html:27-43`, `app/templates/folha/_gestao_colunas.html:10-17`.
- A Resolver já tem gaveta, decisões, conversa, calendário, troca de plantão, GPS, mensagens de recusa e releitura após gravar. Tudo pode ser reaproveitado. `app/templates/chamados/partials/_js_resolver.html:513-725,786-995`.
- A gaveta genérica já oferece largura adaptável, descarte de respostas atrasadas e fechamento por Esc. Falta devolver o foco ao nome que a abriu. `app/templates/core/_drawer_generico.html:13-52,86-102`.

## 2. Quanto afeta e quem usa

- Impacto autorizado de **0 colaboradores, 0 minutos, nenhuma competência alterada pelo pouso**. As decisões continuam gravando pelas portas existentes. `x_1_aval.txt:3,15`, `app/chamados/views_resolver.py:638-690`.
- Folha exige `ver_folha`. A ficha atual exige `ver_cadastro`. Resolver exige gestor e `ver_saude_sistema`. `app/folha/views_gestao.py:31-34,341`, `app/colaboradores/mixins.py:348-371`.
- Gestor é staff ou membro dos grupos `dp_rh`, `gestor`, `admin_ti`. Na semeadura padrão, DP tem Folha e TI tem ambas as permissões. Direitos efetivamente concedidos em produção [nao verificado]. `app/chamados/views.py:40,51-54`, `app/colaboradores/mixins.py:393-425`.

## 3. A peça própria

A divisão proposta preserva uma única implementação dos gestos da gaveta.

| Parte | Destino e referência atual |
|---|---|
| POST, mensagens, travas, reenvio incerto, releitura | Peça compartilhada. `_js_resolver.html:261-289,513-725` |
| Espelho, popovers, troca, GPS | Peça compartilhada. `_js_resolver.html:786-819,847-900,914-995` |
| Filtros, histórico, atualização da lista | Coordenador exclusivo da Resolver. `_js_resolver.html:24-258` |
| Próxima pessoa, antecipação, remoção de linha, diferenças de contadores | Coordenador da Resolver. `_js_resolver.html:291-511` |
| Cobrança e validação em massa | Coordenador da Resolver. `_js_resolver.html:727-784` |

Referências da tabela relativas a `app/templates/chamados/partials/`.

- As dependências da lista incluem `#tela-resolver`, `data-pessoa`, `data-contados`, `data-abrir-pessoa`, `atualizarLista`, `avancar`, `antecipar`, `listaMudou` e `atualizarListaCompleta`. `app/templates/chamados/partials/_js_resolver.html:24-258,291-555`.
- A Folha fornece sua abertura e sua reação à decisão. A Resolver conserva seu coordenador, incluindo as proteções contra concorrência entre POST, navegação e releitura. `app/templates/chamados/partials/_js_resolver.html:637-674`.
- A peça nova deve ter `<script>` completo ou ser JS próprio, para continuar coberta pelo selo de fonte. `app/core/selo_js.py:46-59`.

## 4. Sem caso

Hoje `pessoa` devolve HTML com zero casos, `espelho_url` vazio, a mensagem de ausência de casos e o botão Próxima pessoa. Na abertura normal da Resolver, o JS avança quando confirma zero. `app/chamados/views_resolver.py:519-585`, `app/templates/chamados/partials/_resolver_pessoa.html:9-24,66-69,234-244`, `app/templates/chamados/partials/_js_resolver.html:353-378`.

Proposta para a Folha:

- Reutilizar a rota e o partial atuais. Em zero caso, carregar `calendario_ponto` com `modo=competencia`, mantendo a gaveta aberta. Ocultar Próxima pessoa e Atualizar a lista. `x_1_aval.txt:15`, `app/chamados/views_resolver.py:555-566`.
- Gerar no servidor um envelope assinado com usuário, tenant, pessoa, mês, ano e motivo escolhido. Validá-lo junto das permissões. Há precedente de assinatura em `app/chamados/views_resolver.py:322-324,363-365`.
- Propagar o envelope em `busca`, usado pelos endereços internos e pelas releituras. `app/templates/chamados/partials/_resolver_pessoa.html:9-15,48,58,75`.
- Respeitar também o direito existente de abrir o calendário. `app/colaboradores/views.py:2263-2267`.

## 5. Período e motivo

O servidor usa `janela_fechamento(mes, ano, colab.empresa)` e entrega `de_data` e `ate_data` em ISO ao leitor da Resolver. Inclusive em Todas as empresas, vale o corte da pessoa. `app/ponto/janelas.py:22-34,66-69`, `app/chamados/views_resolver.py:119-145`.

Com bloco escolhido, proponho passar seu rótulo ao filtro existente. Batida, Escala, Ausência e HE coincidem. Cadastro e Sem causa caem no filtro padrão pelo sanitizador existente. Sem bloco escolhido, a gaveta abre sem filtro de motivo. `app/folha/retrato_folha.py:1036-1043`, `app/chamados/catalogo/modulos.py:204-214`, `app/chamados/views_resolver.py:127`.

## 6. Resolvido agora e direito

- Após decisão confirmada e releitura com zero casos no recorte, marcar a linha **Resolvido agora**. A abertura inicial com zero casos, a cobrança, a conversa e o POST incerto não disparam essa marca. `app/templates/chamados/partials/_js_resolver.html:520-555,648-725`.
- Guardar a marca em memória da página, por pessoa, competência e motivo, reaplicando-a após trocas HTMX da lista. Ao recarregar o documento, vale a foto. `x_1_aval.txt:15`, `app/templates/folha/gestao.html:58-95`.
- Perguntar `pode_abrir_resolver` no servidor da Folha, inclusive na resposta parcial de colunas. Na tela, usar a resposta para escolher o link. A rota Resolver já repete a guarda. `app/folha/views_gestao.py:229-235,330-343`, `app/chamados/views_resolver.py:47-50,511`.
- Oferecer o botão **Ficha**, pelo endereço atual do painel e com `ver_cadastro`. Quem não abre Resolver conserva o comportamento atual do nome. `app/templates/folha/_gestao_lista.html:34`, `app/templates/folha/_gestao_colunas.html:17`.

## 7. Menor diff e apetite

Estimativa de construção [nao verificado]:

| Produto | Linhas funcionais |
|---|---:|
| Separação, abertura e coordenação do JS | 78 |
| Origem assinada, período e zero caso no servidor | 55 |
| Folha, dois modos, Ficha e marca temporária | 43 |
| Ajustes no partial da gaveta | 16 |
| **Total funcional** | **192/200** |
| Testes de servidor, navegador e contratos | **275/300** | [nao verificado]

A separação física movimenta aproximadamente outras 498 linhas da lista. São cerca de **690 entradas no diff**, antes de contar as saídas. `app/templates/chamados/partials/_js_resolver.html:24-258,291-346,380-511,727-784,820-826,903-912`.

O aval não concede expressamente exclusão das linhas movimentadas. Adoto a contagem conservadora. `x_1_aval.txt:20`, `app/docs/CORTES.md:2873,2881`.

**Uma volta.** Primeiro ficam fora as limpezas adicionais do JS, do mapa e dos demais componentes. A extração requerida continua acima do teto textual estimado. Se o movimento contar, devolver o diff previsto ao Ronald antes de ultrapassar o apetite. `CLAUDE.md:277-289`.

## 8. RED — resposta do aval antes do código

| Caso | Resposta esperada |
|---|---|
| Com caso | Mesma gaveta, mesma decisão e mesma porta. |
| Sem caso | Zero caso, espelho da competência, gaveta aberta. |
| Competência passada | Datas do corte da empresa naquela competência. |
| Motivo escolhido | Filtro existente aplicado conforme o item 5. | [nao verificado]
| Sem direito | Ficha atual ou nome simples. GET Resolver recusado. |
| Decidiu | Último caso resolvido confirma a marca temporária na linha. Pilulas conservam os números da foto. |
| Recarregou | Marca temporária desaparece. |
| Celular estreito | Gaveta utilizável, comandos e calendário acessíveis. |
| Esc | Fecha e devolve o foco ao nome. |
| Resolver | Fluxo, avanço, contadores, GPS, troca e recusas iguais aos atuais. |

Fonte do resultado esperado `x_1_aval.txt:15,17,20,22`. Acrescentar mutantes de origem adulterada, perda da permissão e resposta atrasada após fechar a gaveta. `CLAUDE.md:11-32,41-49`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:102-104,156-163`.

## 9. Sonda do item (10)

**RELATO:** quantidade de pessoas do Admin com zero caso, por motivo e empresa, [nao verificado]. O anexo traz somente os totais do exemplo de origem.

Não chamar `_recorte_da_barra`, pois pode gravar preferência de empresa. Usar os próprios leitores que ela chama. `app/folha/views_retrato.py:155-167,199-209,240`.

A sessão preenche o tenant e a conta autorizada. A sonda mede tanto a abertura padrão quanto a abertura pelo bloco do motivo. `app/folha/retrato_folha.py:135-145,751-779,1062-1065`, `app/chamados/services/resolver.py:302-335`.

```bash
SCHEMA=... USUARIO_ID=... MES=12 ANO=2026 python manage.py shell <<'PY'
import os
from collections import Counter
from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.mixins import pode_abrir_resolver, tem_acao
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from folha.models import RetratoFolha
from folha.retrato_folha import linhas_do_retrato, recortar, motivo_da_gestao
from ponto.janelas import janela_fechamento
from chamados.views import _pendencia_de_he
from chamados.views_resolver import _leitura_get
from chamados.services import resolver
with schema_context(os.environ['SCHEMA']), transaction.atomic():
    with connection.cursor() as c:
        c.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    u = get_user_model().objects.get(pk=int(os.environ['USUARIO_ID']))
    assert pode_abrir_resolver(u) and tem_acao(u, 'ver_folha')
    mes, ano = int(os.environ['MES']), int(os.environ['ANO'])
    agora = timezone.now()
    emps = list(empresas_visiveis())
    he = _pendencia_de_he(u)
    total, padrao, bloco, ausente = (Counter() for _ in range(4))
    for foto in RetratoFolha.objects.filter(empresa__in=emps, mes=mes, ano=ano):
        linhas = recortar(linhas_do_retrato(foto), {'f':['bloqueado'], 'dono':['admin']}, hoje=timezone.localdate(agora))
        pessoas = Colaborador.objects.select_related('empresa','posto__praca').in_bulk([l['colab'] for l in linhas])
        for l in linhas:
            k = (foto.empresa_id, motivo_da_gestao(l))
            total[k] += 1
            p = pessoas.get(l['colab'])
            if p is None:
                ausente[k] += 1
                continue
            ini, fim = janela_fechamento(mes, ano, p.empresa)
            for m, contador in (('', padrao), (k[1], bloco)):
                leitura, *_ = _leitura_get(dict(empresa=str(p.empresa_id), de_data=ini.isoformat(), ate_data=fim.isoformat(), motivo=m), agora=agora, empresas=emps)
                casos, _, _ = resolver.da_pessoa(p, he, agora, **leitura, user=u, julgadas={}, dias_batidas={})
                contador[k] += int(not casos)
    print('empresa_id motivo total zero_padrao zero_bloco cadastro_ausente')
    for k in sorted(total):
        print(*k, total[k], padrao[k], bloco[k], ausente[k])
PY
```

Sonda proposta, execução [nao verificado]. Zero significa zero casos exibidos pela gaveta, cujo leitor exclui casos de folha paga e aplica o lado Resolver. `app/chamados/services/resolver.py:314-335`. A medida não segura a fatia. `x_1_aval.txt:16`.

## 10. Leitores, escritores e selos vizinhos

- Foto tem escritor único `lavrar_retrato_folha --apply`. Seus leitores permanecem `linhas_do_retrato`, `recortar`, `quadros_da_gestao`. `app/folha/models.py:389-410`, `app/folha/management/commands/lavrar_retrato_folha.py:65-77`.
- A decisão continua em `processar_post_fio` e nas portas da HE e do espelho. Nenhuma migration ou rota nova é necessária. `app/chamados/views_resolver.py:638-690`, `app/chamados/urls.py:36-39`.
- **Fonte JS:** adaptar o teste que lê o arquivo cru; preservar os testes de gaveta sem lista. `app/chamados/tests/test_resolver_decide.py:1306-1311,1478-1514,1598-1635`.
- **Posição e lápide:** seletores por nome, comentários de template válidos. `app/core/tests/test_selo_js_por_posicao.py:15-27`, `app/holerite/tests/test_contract_lapide_nao_vaza.py:65-92,167-183`.
- **Consultas:** não acrescentar consultas por pessoa à abertura da Folha. Preservar os tetos existentes. `app/folha/tests/test_gestao_folha.py:461-490`, `app/chamados/tests/test_resolver_lista.py:395-428`, `app/chamados/tests/test_resolver_gaveta.py:68-85`.
- **Mapa:** engine única em `app/static/js/geo-colab-map.js:112-152`, já carregada nas duas cascas. `app/colaboradores/tests/test_geo_painel.py:20-42`.
- **Vizinhos:** `app/folha/tests/test_gestao_folha.py:327-335`, `app/folha/tests/test_smoke_gestao_folha.py:682-724`, `app/core/tests/test_smoke_resolver_portas.py:427,468,1019`.

**Padrão:** Single Source of Truth, Single Writer, CQRS e Policy Enforcement Point. `app/docs/GLOSSARIO.md:11-15,25-26,33`.

**Perguntas de lei: 0.** O achado é de tamanho da extração, com o teto expresso no aval. `x_1_aval.txt:20`.

## 30/12 13:30 · sessao 81be6b665e09 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar pista e mutantes | onde: app/chamados/tests/test_n1_perguntas_do_app.py:70

**E-1 a E-4 entregues na cópia, sem commit.** [nao verificado]

| Decisão | Implementação |
|---|---|
| E-1 | `tranca_viva` e `periodo_trancado` restaurado. `app/ponto/services/fechamento.py:1849` |
| E-2 | União em uma consulta, com import local. `app/chamados/juizes.py:1249` |
| E-3 | Memo financeiro sob trava, seleção e leitura separada do arquivo. `app/chamados/services/competencia_trancada.py:253` e `app/chamados/juizes.py:2754` |
| E-4 | Dublê corrigido, dezembro no chamado próprio, resposta `17:00` e montagem consolidada. `app/ponto/tests/test_resolver_passa_na_frente.py:151` e `app/chamados/tests/test_arquivo_competencia.py:153` |

**Teto**, medido por `git diff --numstat 700c4a2ca1365a372f717dfe747ce18a5e57a088`, contando somente inserções.

- Produto **400/400**.
- Testes **500/500**. [nao verificado]

Sintaxe dos cinco arquivos conferida por AST. Suíte e mutantes [nao verificado]. [nao verificado]

### C-1 a C-8

| Decisão | Onde está |
|---|---|
| C-1 | `app/chamados/models.py:46`, `app/chamados/migrations/0066_competencia_arquivada.py:12` |
| C-2 | `app/chamados/services/competencia_trancada.py:243` e `:283` |
| C-3 | `app/chamados/services/competencia_trancada.py:298`, `app/chamados/models.py:1887` |
| C-4 | `app/chamados/services/competencia_trancada.py:388`, `:401` e `:422` |
| C-5 | `app/chamados/services/competencia_trancada.py:213` e `:446` |
| C-6 | `app/chamados/juizes.py:2700` e `:1230`, `app/chamados/views_arquivar.py:81` |
| C-7 | `app/ponto/services/fechamento.py:1849`, `app/chamados/juizes.py:1249` |
| C-8 | `app/chamados/juizes.py:1153`, `app/ponto/services/fechamento.py:1849` |

### Seis mutantes propostos

1. `app/chamados/juizes.py:2705` — substituir a atribuição completa de `estados` por `estados = []`. Deve cair `test_RED_mes_do_chamado_guardado_antes_do_silencio` (`test_arquivo_competencia.py:107`).

2. `app/chamados/services/competencia_trancada.py:423` — trocar `d.motivo_fechamento not in ('admin_encerra', 'desligamento')` por `d.motivo_fechamento == 'competencia_arquivo'`. Deve cair o teste da disputa mista (`test_arquivo_competencia.py:146`).

3. `app/chamados/services/competencia_trancada.py:402` — acrescentar `colaborador__empresa_id=empresa_id` ao `Q(pk__in=alcance.get('chamados', {}), via_encerramento='competencia_arquivo')`. Deve cair o teste da transferência (`test_arquivo_competencia.py:167`).

4. `app/chamados/management/commands/encerrar_por_competencia_trancada.py:30` — na chamada `r = encerrar(o['empresa'], mes, ano, aplicar=o['apply'], autor=autor, arquivo=o['arquivo'])`, substituir o instante recebido pelo `arquivado_em.isoformat()` do arquivo atualmente ativo. Deve cair o teste da geração anterior (`test_arquivo_competencia.py:179`).

5. `app/chamados/services/competencia_trancada.py:422` — apagar `d.refresh_from_db()` imediatamente após a trava. Deve cair o teste da reconferência do motivo (`test_arquivo_competencia.py:198`).

6. `app/chamados/views_arquivar.py:81` — retirar o bloco `if ch.via_encerramento == motor.VIA_COMPETENCIA_ARQUIVO:` e incluir essa via em `_pela_tranca`. Deve cair a asserção da recusa do resgate individual (`test_arquivo_competencia.py:219`).

Morte efetiva dos seis mutantes [nao verificado].

### Achado fora de E-5

Há selos antigos que ainda dublam ou contam chamadas a `periodo_trancado`, agora desviadas para `_marcos_do_periodo` no C20. `app/chamados/tests/test_n1_perguntas_do_app.py:70`, `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:349` e `app/chamados/tests/test_e4b_c4v14_memoria.py:76`.

Quedas efetivas [nao verificado].

_8812 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
