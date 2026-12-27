# CODEX-ESTADO

> Ultima resposta processada: **27/12/2026 19:20** · publicado em **27/12/2026 19:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 27/12 19:20 · sessao 6ac1c8de7dd4 · CHAMADOS-NAO-LIDO-FORA-DA-TELA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | commit 18015247e5ecd22d23f2297ad891266997065820 | proximo: corrigir passo 2 | onde: app/chamados/views.py:248

**Bloqueios**

1. O titular que também é gestor consegue abrir seus próprios Arquivados, mas a condição `not gestor` impede o carimbo. A conversa permanece não lida. Viola a entrega obrigatória pelo PRINCIPIO (CLAUDE.md:167; app/chamados/views_arquivar.py:205; app/chamados/views.py:248).
   - RED necessário: titular gestor abre uma mensagem humana pelo link de sua própria gaveta e o carimbo continua nulo. Ampliar app/chamados/tests/test_chamado_interno_colab.py:437.

2. A abertura de uma solicitação com sucesso no GLPI redireciona para o detalhe local, que exige ticket nulo e responde 404. Bug preexistente no caminho da fatia (CLAUDE.md:167; app/chamados/services/abertura.py:117; app/chamados/views.py:220,395).
   - RED necessário: seguir o redirecionamento em `test_glpi_ok_carimba_ticket` e exigir detalhe 200 com a conversa correta (app/chamados/tests/test_abrir_chamado_caracterizacao.py:115).

**Demais verificações**

- Titular comum: detalhe local e GLPI, inclusive encerrados, carimbam somente IDs materializados após renderização bem-sucedida. Mensagem concorrente permanece não lida (app/chamados/views.py:248,289,576).
- Outro titular recebe 404. Gestor e admin conservam a consulta administrativa sem carimbo novo (app/chamados/views.py:260,269,395).
- Casca e notificação conduzem à lista de atendimento. A abertura efetiva nos binários antigos e a exibição física da resposta estão [nao verificado]. (app/api/painel_do_app.py:50; app/chamados/services/acoes_chamado.py:366).
- Colisão PK/ticket: links da gaveta distinguem as rotas, e formulário e retorno do comentário usam o ticket correto (app/templates/chamados/partials/_meus_arquivados.html:29; app/templates/chamados/detalhe.html:131; app/chamados/views.py:338).
- Gaveta e contador compartilham o universo autorizado. Ainda existem `VIVOS`, contagem própria das abas e marcadores pelo predicado antigo (app/chamados/views_arquivar.py:207; app/chamados/services/pergunta_no_app.py:146; app/chamados/views.py:691).
- GET nativo ainda carimba mensagens ausentes da resposta. A porta unitária também aceita GET, e `chamLidos` permanece ativo. Pendências dos passos seguintes (app/api/views.py:1032,1114; app/chamados/views.py:1239; app/templates/chamados/meu_atendimento.html:164).

**RED**

Por inspeção, os novos testes falhariam no código anterior pelos motivos esperados: link incorreto, precedência do PK, action incorreta, ausência de mensagens locais e ausência de carimbo (app/chamados/tests/test_chamado_interno_colab.py:282,303,323,344,361,398). Execução independente [nao verificado].

**Fila 1 — ESMERIL**

- Arquivados administrativo conserva link local para chamados com ticket, sujeito ao mesmo 404 preexistente (app/templates/chamados/partials/_busca_arquivados.html:43; app/chamados/views.py:395).

Identidade Git da cópia e efeitos em produção [nao verificado].

## 27/12 19:20 · sessao 073bf9bacca7 · SMOKE-NAVEGADOR-NAO-FECHA-SALDO · leitura · origem=Code

RESUMO: achado | proximo: corrigir o transporte do vermelho no runner | onde: app/core/runner_quarentena.py:104

## 1. ENTRADA-DE-OBRA — ABRE

1. **Já faz?** Não. O runner delega a execução ao Django e as três falhas raspadas interromperam o transporte do resultado. É defeito da ferramenta de teste. `app/core/runner_quarentena.py:101-107`
2. **Quanto custa?** 13m24s + 12m39s + 13m00s = **39m03s perdidos**, além das repetições na pista3. Duração destas e impacto em produção [nao verificado]. `x_1_quedas.txt`, trechos c7, c9 e inteira_reg9.
3. **Cabe em saída existente?** Sim, no relatório normal do runner e nas portas de espera e encerramento existentes. A classificação de teste vermelho já existe. `bin/suite.sh:799-805`
4. **Depende de obra viva?** As três obras são consumidoras da ferramenta. A cura pode ficar no runner, no driver comum e na sonda da gaveta. Não há dependência de juiz de negócio identificada. Sobreposição efetiva dos arquivos nas cópias em construção [nao verificado]. `app/docs/BACKLOG.md:3062,3075,3081`
5. **Teto proposto:** um pouso, duas voltas, três curas delimitadas aos itens 2, 3 e 4. `CLAUDE.md:277-283` [nao verificado]

## 2. O resultado que não se envia

**O MagicMock nasce no próprio teste.** `CenaDaDecisao.setUp()` guarda `self.push = self.enterContext(patch(PUSH))`. A sonda herda essa classe e executa `self.subTest(casca=casca)`. O subteste transporta a referência ao teste que contém o mock. `app/chamados/tests/test_resolver_decide.py:33-37` e `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68,86`

A porta apenas recebe o teste. O traceback já tem tratamento próprio por `tblib`. `app/core/tests/navegador_com_portas.py:44-51` e `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`

### Alcance da mesma combinação de mock e subTest

| Arquivo | Métodos candidatos |
|---|---:|
| `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:86,125,172,204,271` | 4 |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py:127,145,156,163` | 3 |
| `app/core/tests/test_smoke_resolver_portas.py:840,926,932` | 3 |
| `app/core/tests/test_smoke_resolver_lista.py:333,385` | 2 |
| `app/chamados/tests/test_resolver_decide.py:109,172,237,338,459,572,896,1015,1120,1135,1179,1205,1218` | 13 |
| `app/chamados/tests/test_resolver_lista.py:112,172,193,218` | 4 |
| `app/chamados/tests/test_resolver_atos.py:80,214,230,254,487,520,534,587` | 8 |
| `app/chamados/tests/test_resolver_lista_autoridades.py:93,268` | 2 |
| **Total** | **39** |

São 39 candidatos da mesma família, sendo 12 smokes. O total de outras famílias vulneráveis e a ocorrência efetiva de falhas nesses 39 métodos são [nao verificado].

**O runner pode preservar o vermelho.** A proposta é transportar a falha por índice do teste, descrição do subteste e informação serializável da exceção. Assim a saída pode concluir com `FAIL/ERROR`, `Ran`, `FAILED` e rc 1, que a pista já reconhece. A implementação interna do resultado remoto do Django está [nao verificado]. `app/core/runner_quarentena.py:101-107` e `bin/suite.sh:799-805`

## 3. Os três segundos

A sonda aguarda uma **nova seção da mesma pessoa e do mesmo caso, com o aviso visível “Dia resolvido”**. Em seguida, exige calendário novo e ausência de pedidos HTMX pendentes. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:153-168`

Nesse intervalo:

- O servidor executa o veredito, reconcilia o dia e responde 204. `app/ponto/views.py:3633-3673`
- A Resolver relê os casos, o dia e a escala, renderizando a gaveta. `app/chamados/views_resolver.py:304-369`
- A nova seção dispara `contexto-volta:conteudo`, apresenta o aviso e carrega o calendário por HTMX. `app/templates/chamados/partials/_js_resolver.html:466-501` e `app/templates/chamados/partials/_resolver_pessoa.html:157-161`

**O sinal de conclusão já existe.** A identidade da nova seção e o aviso visível encerram a etapa. A casa já possui espera por predicado semântico com orçamento global de 110s, dentro dos 120s do processo, incluindo testes de resposta após quatro segundos e etapa que nunca termina. `app/core/tests/test_smoke_resolver_portas.py:51-61,85-94,119-143`

Os dois anexos mostram POST 204 e GETs 200 posteriores. O tempo individual das requisições e o instante da atualização do DOM são [nao verificado].

### Censo — sete sondas com teto curto de 10 ms por volta

- 300 — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:44`
- 300 — `app/core/tests/test_smoke_resolver.py:128`
- 200 — `app/core/tests/test_smoke_gaveta_do_posto.py:60`
- 200 — `app/core/tests/test_smoke_supervisao_campo.py:69`
- 150 — `app/core/tests/test_smoke_painel_campo.py:43`
- 200 — `app/chamados/tests/test_atalho_he_na_central.py:605`
- 200, recursivo — `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:344`

Duas variantes de 50 × 20 ms aparecem em `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:64` e `app/escala/tests/test_smoke_clique_wizard_preview.py:89`.

## 4. O zumbi

O driver publica o veredito, manda SIGTERM ao Chromium e encerra o Node sem aguardar a saída do navegador. O Python aplica SIGKILL ao grupo e espera até cinco segundos pelo encerramento. `app/core/tests/smoke_feriado_chromium.js:56-71` e `app/core/tests/smoke_processo.py:16,65-127`

A terceira queda demonstra que a leitura encontrou um líder em Z com mais de uma thread, condição explícita para incluí-lo entre os vivos. `app/core/tests/smoke_processo.py:92-110`

O mecanismo possível é o líder morrer antes das demais threads, com alguma delas ainda terminando ou retida em espera não interrompível no kernel. Qual dessas situações ocorreu e por que excedeu cinco segundos [nao verificado].

A distinção exige observar os estados e o progresso das threads individuais. A guarda atual descarta o zumbi solitário e mantém vermelho o líder Z com outra thread viva, deliberadamente. `app/core/tests/test_smoke_processo_prazo.py:245-284`

## 5. CURA — em ordem

1. **Transporte:** corrigir o resultado remoto para associar a falha serializável ao teste e ao subteste. `app/core/runner_quarentena.py:104`
2. **RED:** mock em atributo do teste, subteste deliberadamente falho e vizinho verde, exigindo execução paralela completa, identificação da falha e rc 1. `app/core/tests/test_contract_tblib_no_paralelo.py:35-49`
3. **Espera:** reutilizar o orçamento global e o predicado de conclusão da gaveta. `app/core/tests/test_smoke_resolver_portas.py:51-94`
4. **RED:** relógio controlado, resposta retida além de três segundos e liberada com DOM correto. Uma resposta nunca liberada deve vencer o prazo em vermelho. `app/core/tests/navegador_com_portas.py:139-176`
5. **Encerramento:** aguardar a confirmação de saída do Chromium no driver, dentro do orçamento existente, preservando a limpeza forçada do grupo. `app/core/tests/smoke_feriado_chromium.js:56-71`
6. **RED:** controlar o evento `exit` do filho e exigir que o Node o aguarde. Preservar o vermelho para descendente resistente e Z multithread persistente. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:511-543` e `app/core/tests/test_smoke_processo_prazo.py:272-284`
7. **Guarda comum:** preservar os vermelhos de tela travada, resposta incorreta, carga duplicada, erro de console e grupo ainda vivo. `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:98-113` e `app/core/tests/smoke_processo.py:113-127`

Os REDs propostos ainda não foram executados. Resultado [nao verificado].

## 27/12 19:19 · sessao 552966365b5f · - · - · origem=Ronald (tmux)

A trava cabe na ordem existente. Para a emissão ou correção, no `atomic` do chamador:

1. Enumerar todas as empresas do grupo, inclusive inativas, e chamar `travar_entrega` por PK crescente. A participação mensal atravessa empresas e seus escritores já usam essa trava. `app/folha/export.py:601-621`, `app/folha/views.py:214-218`, `app/folha/management/commands/regerar_txt_dominio.py:66-70`, `app/folha/services/competencia_paga.py:93-137`.
2. Chamar `PerguntaDisputa.trava_na_ordem(colaborador_id)`, travando somente o colaborador. Todas as empresas precedem o primeiro colaborador. `app/chamados/models.py:3246-3256,3300-3313`, `app/folha/export.py:632-667`.
3. Reler cadastro, listas, vigência, marca externa, episódio, momento e montagem. A edição cadastral e a transferência formal usam a trava do colaborador pela porta `salvar_inteiro`. `app/colaboradores/views.py:1553-1584,1632-1652`, `app/colaboradores/services/colaborador.py:72-90,152-162`.
4. Se o conjunto de empresas cresceu ou alguma desapareceu, recusar e repetir a transação inteira. A criação de empresa não usa trava global de catálogo. Há precedente de recusa quando aparece empresa sem trava depois da aquisição do colaborador. `app/colaboradores/services/estrutura.py:17-26`, `app/chamados/management/commands/backfill_fio_morto_e4b.py:175-183,467-478`.
5. O veredito da tela usa leitura simples. O B1d entrega a função de trava reutilizável pelo escritor B1e, mantendo a releitura e futura persistência na mesma transação. `app/folha/models.py:270-289`, `app/folha/export.py:601-621`, x_1 e x_3.

A ordenação deve ser testada com duas empresas, inclusive uma inativa, e o colaborador. Plantar aquisição apenas da empresa atual, inversão Empresa/Colaborador e veredito calculado antes das travas. Os precedentes de concorrência e ordem estão em `app/chamados/tests/test_e4c_f5_c4_red.py:1104-1202` e `app/folha/tests/test_competencia_ja_paga.py:394-411`. A catraca AST de trava única está em `app/chamados/tests/test_e1_v7_catracas.py:387-396`.

`ExportacaoDominio.invalidar` não adquire a trava por si. O chamador de produção localizado é o comando de regeneração que já tem a empresa travada. `app/folha/models.py:182-201`, `app/folha/management/commands/regerar_txt_dominio.py:66-70,136`. Escritores fora dos caminhos normais [nao verificado].

A lei escrita responde. A exceção específica da rescisão ao DINHEIRO item 3 está em `app/docs/CORTES.md:2215-2216`, enquanto a regra geral está em `.claude/skills/dinheiro-e-exportacao/SKILL.md:43-48`. A identidade e o fuso são L-080, o juiz único L-002 e a proteção do gravado L-113. `app/docs/LEIS.md:109,60,160-161`. `CLAUDE.md:194-207` estabelece que a definição técnica de encaixe não é pergunta de lei.

Nenhuma alteração, execução de teste ou concorrência real conferida. [nao verificado] [nao verificado]

## 27/12 19:19 · sessao ae780e0a5a08 · - · - · origem=Ronald (tmux)

### Autoridades existentes

- Mensal vigente: `competencia_entregue(..., registro=True)` (K6) devolve o registro válido. A eleição por `anotar_vigencia` e `so_vigentes` resolve empate por `(gerado_em, pk)` e não reativa o anterior se o último foi invalidado. `app/folha/export.py:670-708`, `app/folha/models.py:293-330`.
- Participação histórica: `ExportacaoDominioParticipante` guarda a identidade pelo cadastro, incluindo quem entrou sem linhas. O serviço novo consulta todas as empresas da competência, por `colaborador_id`. `app/folha/models.py:233-258`.
- Legado: `lista_participantes_em` nulo significa lista desconhecida. Carimbo preenchido, inclusive lista vazia, permite afirmar ausência naquela versão. Regenerar resolve a participação comprovada no vigente, preservando a dúvida relativa aos outros arquivos legados. `app/folha/models.py:134-142,233-245`, `app/folha/tests/test_rescisao_esquema.py:117-134`.
- Marca externa: consultar `CompetenciaPagaForaDoSistema` ativa diretamente, pois K10 escolhe a fonte TXT antes da marca externa. Primeira geração barrada, correção própria permitida salvo participação vigente. `app/folha/services/competencia_paga.py:23-63`, `app/folha/models.py:78-103`, `app/docs/LEIS.md:763`.
- Transferência: `HistoricoVinculo`, no intervalo aplicável, com `motivo='transferencia'` e o marcador existente `[CNPJ mudou: ...]`. Uma transferência entre postos da mesma empresa também grava esse motivo, portanto somente o motivo não prova mudança de empresa. `app/colaboradores/models.py:548-589`, `app/colaboradores/views.py:1632-1652`, `app/colaboradores/services/historico_vinculo.py:20-27`, `app/colaboradores/tests/test_colab_views_s109.py:152-188`.
- Competência anterior: `janela_anterior` (K5) e `sai_pela_rescisao` (H12). Ausência permite a via mensal, participação vigente identifica o arquivo e marca externa informa pagamento. A data de início continua sendo comparada à data da saída. `app/ponto/janelas.py:78-85`, `app/folha/export.py:54-60,988-1006`, `app/docs/LEIS.md:763`.
- Rescisão prévia própria: `ExportacaoRescisaoParticipante` pelo par `(colaborador, data_demissao)`, vigente quando `substituido_por` é nulo, com o arquivo guardado e autoria acessíveis pela FK. Histórico de PDF é outro acervo. `app/folha/models.py:261-289`, `app/folha/services/rescisao.py:56-70`.

### Achado da data de início

O campo aprovado para o cadastro da empresa ainda não existe na classe `Empresa`. O único `DateField` dela é `janela_he_desde`. `app/colaboradores/models.py:40-175`. A integração do Domínio também não contém essa data. `app/folha/models.py:336-347`.

Com `app/colaboradores/` fora do lote, a proposta é o B1d receber explicitamente a data do cadastro como parâmetro, sem valor padrão, recusar nulo ou posterior à demissão antes das demais regras e deixar sua integração ao campo persistido como dependência para o B1e. A integração ao cadastro está [nao verificado]. A lei de cadastro exige que esse campo seja efetivamente criado, com nome e leitor. `app/docs/LEIS.md:64`.

O contrato resolve as perguntas de lei. L-002 preserva fonte única, L-006 exige cadastro, L-080 preserva identidade por pessoa, L-095 dá a autoridade do dinheiro lavrado, L-097 rege HE, L-110 exige esperado pela regra e L-117 reserva lei nova ao corte literal. `app/docs/LEIS.md:60,64,109,115,117,138,140,762-764`. Nenhum juiz novo é necessário. `app/core/juizes.py:339-367`.

## 27/12 19:19 · sessao 02aedd5d52cd · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | commit fd04bd56efcac591da8713e0a381a5a25ce97cde | proximo: devolver ao Ronald pelo x_1 | onde: app/templates/core/partials/_supervisores_script.html:767

## BLOQUEIOS

**B7 — A nova releitura pode desmanchar a escolha do dia.** Regressão desta volta, bloqueante pelo `CLAUDE.md:166-174`.

- Pela porta real: transferir um posto → fechar enquanto o POST demora → abrir pela última atividade → escolher ontem → terminar a transferência enquanto a leitura de ontem está pendente. `_gaveta_posto_script.html:171-188`; `_supervisores_script.html:414-416,750-767`.
- A releitura automática pede o dia anterior do campo (`defaultValue`), incrementa `serieAtividade` e invalida a escolha do usuário. A resposta substitui a seção e o endereço do PDF. `_supervisores_script.html:722-737,767`; `_painel_campo_dia.html:8-13`.
- RED proposto: ampliar `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, prendendo a leitura de ontem e cobrando sua permanência após liberar a transferência. Falharia nesta versão pela sequência acima, execução [nao verificado]. `test_smoke_supervisao_campo.py:1056-1154`.
- Mesma classe de B3, duas releituras concorrentes disputando o conteúdo vigente. `_supervisores_script.html:723-737,762-767`.

## FILA

1. Permanecem o aviso de falha recuperado pelo retorno e a omissão dos nomes dos postos mudados. `_supervisores_script.html:221,574,597-598`.
2. Permanece a perda do Desfazer válido quando falha uma releitura isolada da página. `_supervisores_script.html:140-148,785-790`.

## RESPOSTAS

**1.** A cura alcança a abertura pela última atividade, inclusive durante o carregamento. O comportamento depende da origem registrada. `_supervisores_script.html:607-610,758-775`.

| Origem | Transferência termina antes | Durante a abertura | Depois da abertura |
|---|---|---|---|
| Nome ou carga da linha | GET novo | Pode conservar fotografia antiga | Só página relida |
| Dia a dia | GET novo | Releitura parcial pendente | Releitura parcial, com B7 |
| Nome em Postos | GET novo | Pode conservar fotografia antiga | Só página relida |
| Retorno pelo posto | GET novo | Depende da origem conservada | Depende da origem conservada |
| Histórico ou seu detalhe | GET novo | Releitura pendente | Releitura parcial |

`_supervisores_script.html:412-416,593-610,668-674,758-791`; `_gaveta_posto_script.html:13-23,188,289-295`.
As fotografias antigas das demais origens permanecem no caso raro aceito em x_3. A atividade também pode ficar antiga nelas. `_supervisor_gaveta.html:30-33`; `_supervisores_script.html:762`.

**2.** `guardarFoco` produz o seletor da linha pelo primeiro atributo `data-*`; `ondeEstaOFoco` produz os seletores dos postos. Apenas o botão da última atividade termina em ` [data-dia-a-dia]`. O foco é explicitamente colocado no gatilho. `_supervisores_script.html:78-87,314-335,607-609`; `_supervisores_linha.html:14`.

**3.** B3 retorna na concorrência descrita em B7. Permanecem as proteções de identidade, trava, Desfazer vencido, foco e nomes mudados relativas às leituras anteriores. `_supervisores_script.html:197-233,265,580-585,616-637,726`. Definição original de B1 e B2 [nao verificado].

**4.** As expectativas corrigidas conferem: dois quadros, três postos com supervisor e rota parcial da atividade. As demais cobranças e a comparação integral dos pedidos permanecem. `test_supervisao_campo.py:261-298`; `test_smoke_supervisao_campo.py:523-525,577,1145-1154,1763-1785`. Enter/Espaço e a espera limitada por animações corrigem o acionamento real. A espera ainda exige alvo atingível e resultado funcional. `test_smoke_supervisao_campo.py:71-77,124,892-945`. A prova instrumental fornecida em x_7 sustenta essa correção, sem certificação independente [nao verificado].

**5.** Confere pelos anexos x_3 e x_6: produto 15 + 1 = **16/40**, testes 73 + 6 = **79/160**. Diff acumulado independente [nao verificado]. [nao verificado]

**6.** Os dois itens seguem fila, sem agravamento identificado nesta volta. `_supervisores_script.html:140-148,221,574,597-598,785-790`.

## NAO VERIFICADO

Execução do RED de B7, certificação dos mutantes, HEAD independente, logs da pista e ocorrência em produção [nao verificado].

## 27/12 19:19 · sessao 04a91d34ab31 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 11 | proximo: registrar corte e abrir ultima volta na vez | onde: app/docs/CORTES.md:2393

**DIVERGENCIA**

Nenhuma. A emenda literal prevalece nos limites do corte Ronald (CLAUDE.md:29-30,212-215).

**OBSERVACAO**

1. A opção (a) responde exatamente à pergunta das 16:58 e emenda a gravação prevista na fatia 1 (x_1_aval.txt:1; x_6_pergunta_do_topo.txt:1; app/docs/CORTES.md:2393).
2. “Bloqueio na leitura volta a mim” é decisão literal do Ronald. Dispensa novo LAÇO nesta volta, respeita o teto de duas voltas e mantém os portões de pouso (CLAUDE.md:212-235,277-281). [nao verificado]
3. O impacto zero admite a obra pela exceção expressa do SOLTA-O-QUE-SO-A-ORDEM-SEGURA, que exige proteção antes de conceder a tela (app/docs/CORTES.md:2375-2378).
4. `tem_acao` é o juiz existente de permissão. Cabe nele a recusa de `editar_escalas`, sem corte de juiz novo, preservando a precedência dos perfis e das demais ações (app/docs/JUIZES.md:56; app/colaboradores/mixins.py:145-170,315-325).
5. A recusa deve anteceder consultas ao objeto e travas. As três portas laterais de régua e proposta exigem prova própria, pois consultam `_is_gestor`, que aceita staff (app/escala/views.py:753-821; app/chamados/views.py:42-45).
6. B8 está confirmado estaticamente. A consulta por vínculo pertence a `defeito_folga_nao_definida`; a alimentação mensal em lote já existe. Preservar a resposta dos demais consumidores (app/escala/models.py:1508-1517; app/escala/alimentacao.py:83-103).
7. “O teto conta só as linhas que entram” está autorizado pelo novo corte e coincide com o critério registrado no TRES-RESPOSTAS. Permanece o teto de duas voltas (app/docs/PROMPTS.md:4502; app/docs/CORTES.md:2393).
8. A fatia 2 segue integralmente aprovada pelo QUATRO-RESPOSTAS-2612-2140, item (4), somente leitura, 42 portas fechadas, perfil e permissão concedidos pelo Ronald após ambas no ar. Bases permanecem como fatia 3 registrada (app/docs/CORTES.md:2431-2434,2396).
9. Os dois pré-requisitos originais constam resolvidos. A fila e a janela do registro continuam regidas pelos cortes vigentes (app/docs/BACKLOG.md:3074,3087; app/docs/CORTES.md:2397,2787-2790).
10. O rito anunciado é compatível. Manter RED primeiro, mutantes na cadeia final, caso de origem no navegador, inteira certificada, bateria, opus e merge/deploy (CLAUDE.md:23-24,150-154; app/docs/CORTES.md:897,2398-2400; .claude/skills/raias-e-pouso/SKILL.md:41-49).
11. Nenhuma outra emenda necessária. Permanece obrigatório o IMPORT-TARDIO-ANTES-DA-VM-2612-1815 antes da reserva da VM, além do registro e recibo da conferência (app/docs/CORTES.md:2361-2365; CLAUDE.md:239-242).

**NAO VERIFICADO**

- Registro literal do novo aval e texto integral do TRES-RESPOSTAS no CORTES.md de 27/12 [nao verificado].
- Árvore guardada f4e2cc526, contagem final do diff e encerramento efetivo da janela do registro [nao verificado].
- Igualdade das operações das contas atuais, ausência de gravação pelo perfil recortado e quantidade de consultas após a cura. São provas devidas na última volta [nao verificado].

## 27/12 19:19 · sessao 35bb90e6614f · - · - · origem=Ronald (tmux)

**Item 3.** A espera termina quando a gaveta nova contém a mesma pessoa, o mesmo caso e o aviso visível “Dia resolvido”. Depois exige calendário novo e HTMX sem pendências (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:153–168`).

O servidor executa o veredito e reconcilia o restante do trecho (`app/ponto/views.py:3633–3673`), responde 204 com `HX-Trigger` (`app/core/respostas.py:177–181`), relê os casos e renderiza a gaveta (`app/chamados/views_resolver.py:304–369`). A página substitui a seção, emite `contexto-volta:conteudo` e exibe o aviso (`app/templates/chamados/partials/_js_resolver.html:466–501`). O calendário é carregado pelo `hx-trigger="load"` (`app/templates/chamados/partials/_resolver_pessoa.html:157–161`). Os tempos individuais das requisições e a causa da demora observada são [nao verificado].

Já existe espera pelo predicado semântico com orçamento global monotônico e folga para emitir o veredito (`app/core/tests/test_smoke_resolver_portas.py:51–61,85–94`). Os REDs existentes cobrem uma etapa pronta após quatro segundos e uma etapa que nunca termina (`:119–143`). Reutilizar esse contrato e os sinais da própria página.

**Sete sondas com teto curto e intervalo de 10 ms:**

- 300 — `app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:44`
- 300 — `app/core/tests/test_smoke_resolver.py:128`
- 200 — `app/core/tests/test_smoke_gaveta_do_posto.py:60`
- 200 — `app/core/tests/test_smoke_supervisao_campo.py:69`
- 150 — `app/core/tests/test_smoke_painel_campo.py:43`
- 200 — `app/chamados/tests/test_atalho_he_na_central.py:605`
- 200, recursivo — `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:344–350`

Há também duas variantes de 50×20 ms (`app/ponto/tests/test_smoke_clique_tipo_ausencia.py:64`, `app/escala/tests/test_smoke_clique_wizard_preview.py:89`).

**RED proposto:** controlar a entrega HTTP, atravessar o antigo teto com relógio controlado, liberar a resposta e exigir o novo DOM. Separadamente, reter a resposta até o prazo global e exigir erro da etapa. A infraestrutura de retenção já existe (`app/core/tests/navegador_com_portas.py:139–176`).

## 27/12 19:19 · sessao 178b6aaabc83 · - · - · origem=Ronald (tmux)

**Origem.** O mock reside no próprio teste, em `self.push = self.enterContext(patch(PUSH))`, herdado de `CenaDaDecisao` (`app/chamados/tests/test_resolver_decide.py:33-37`). A gaveta usa `subTest` (`app/core/tests/test_smoke_gaveta_carrega_uma_vez.py:68,86`), cujo evento transporta o teste com seu atributo `MagicMock`, conforme o `addSubTest` observado em x_1. A porta simplesmente recebe a referência ao teste (`app/core/tests/navegador_com_portas.py:44-51`).

**Alcance.** 39 métodos compartilham a fixture e executam subtestes, 12 deles smokes. São candidatos à falha de serialização quando o subteste fica vermelho. As três ocorrências observadas pertencem a um método. Total global de candidatos e outras ocorrências [nao verificado].

**Runner.** A implementação atual delega `run_suite` ao Django (`app/core/runner_quarentena.py:101-107`). A cura deve transportar os dados serializáveis da falha, associando-os ao teste pelo índice e preservando diagnóstico, identificação do subteste e resultado vermelho. O contrato existente trata a serialização de traceback com tblib (`app/core/tests/test_contract_tblib_no_paralelo.py:4-7,35-49`). A implementação interna do resultado remoto Django [nao verificado].

**RED proposto.** Caso sintético com atributo `MagicMock`, subteste deliberadamente falho e outro teste verde, passando pelo transporte paralelo. Exigir `Ran` completo, `FAIL/ERROR` com ID e descrição do subteste e `FAILED` com retorno diferente de zero. Antes da cura, deve reproduzir o erro de transporte de x_1. Após ela, deve reportar o vermelho nominalmente. [nao verificado]

## 27/12 19:18 · sessao fe7f29b6ef07 · - · - · origem=Ronald (tmux)

- **Mecanismo comprovado:** o driver publica o veredito, envia SIGTERM ao Chromium e encerra o Node sem aguardar a saída do navegador. O Python então força o encerramento do grupo por SIGKILL e espera até 5 segundos. `app/core/tests/smoke_feriado_chromium.js:56-71`, `app/core/tests/smoke_processo.py:16,43-54,65-89`, `app/core/processo_grupo.py:7-9`.
- **Zumbi:** o anexo demonstra que a leitura encontrou o líder em Z com mais de uma thread. Essa é a única condição em que `_vivos_do_grupo` inclui um Z. Uma thread presa em espera não interrompível no kernel ou atrasada no encerramento explicaria a persistência, mas a causa efetiva e o estado individual das threads são [nao verificado]. `app/core/tests/smoke_processo.py:92-110`.
- A distinção exige observar as tarefas individuais, sinais pendentes e progresso do encerramento. Z com uma única thread já é descartado. Z com mais threads permanece vermelho deliberadamente. `app/core/tests/test_smoke_processo_prazo.py:245-284`.
- **Cura proposta:** aguardar a confirmação de saída do Chromium no driver, dentro do orçamento existente, preservando SIGKILL e verificação do grupo como contingência. O RED deve controlar deterministicamente o evento `exit` no dublê existente e exigir que o Node aguarde sua confirmação. Preservar os testes de descendentes resistentes e de líder Z com thread viva. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:223-267,511-543`, `app/core/tests/test_smoke_processo_prazo.py:164-179,272-284`.

## 27/12 17:44 · sessao 4865f261d80a · CENTRAL-DE-ACAO-LISTA-F3 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO, mutantes e suite, incluindo a âncora do mutante S143 | onde: app/chamados/tests/test_e4c_f5_volta3_selos.py:79

**OBRA CENTRAL-DE-ACAO-LISTA-F3 — bloco 2 de 4.**

Construção entregue sobre a BASE `3a087f1ccc1bf55dc654162628f26c3618ab4672`, conferida por Git. São **38 linhas de produto e 172 de teste**, contando inclusões. Os dois valores cabem no teto. Sintaxe AST dos 12 arquivos modificados e `git diff --check` conferidos.

## Lista fechada de x_1

| Item | Conserto entregue | Onde |
|---:|---|---|
| 1 | Classificação do aviso pelo ato pedido | `app/chamados/models.py:3966` e `:5381` |
| 2 | Rastro opcional, desligado nos quatro registros sanitizados | `app/core/observ.py:73`, `app/chamados/services/lista_resolver_lavrada.py:389` |
| 3 | Controle identificado pela chave | `app/chamados/tests/test_reconstruir_lista_resolver.py:84` |
| 4 | Controle identificado nas duas fotografias | `app/chamados/tests/test_reconstruir_lista_resolver.py:347`, `:359` |
| 5 | Leitura e atualizações restritas ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:147` |
| 6 | Atualização da versão restrita ao controle | `app/chamados/tests/test_reconstruir_lista_resolver.py:141` |
| 7 | Fotografia anterior à pausa | `app/chamados/tests/test_reconstruir_lista_resolver.py:203` |
| 8 | Fotografia anterior à exclusão concorrente | `app/chamados/tests/test_reconstruir_lista_resolver.py:214` |
| 9 | Fotografia posterior às criações | `app/chamados/tests/test_reconstruir_lista_resolver.py:256` |
| 10 | Controle identificado na reconstrução repetida | `app/chamados/tests/test_porta_chamado_e3.py:146` |
| 11 | Objeto sintético com os campos do receiver | `app/chamados/tests/test_e4b_c4_orm.py:230` |
| 12 | Dublê do aviso e identidade da disputa | `app/chamados/tests/test_e4b_classe_e_memoria.py:344`, `app/chamados/tests/test_e4b_c4v7_memoria.py:156` |
| 13 | Mesma montagem para a recusa da sentinela | `app/chamados/tests/test_e4b_c4v7_memoria.py:395` |
| 14 | Leitura da identidade anterior e dublês dos avisos | `app/chamados/tests/test_raiz_disputa_costura.py:83`, `:109` |
| 15 | Mesma montagem para a costura idempotente | `app/chamados/tests/test_raiz_disputa_costura.py:213` |
| 16 | Mesma montagem para a recusa sem trilha | `app/chamados/tests/test_raiz_disputa_costura.py:227` |
| 17 | Permissão semeada e relógio original da permuta | `app/chamados/tests/test_avisos_resolver_chamados.py:463`, `:473` |
| 18 | Veredito relido antes do ato | `app/chamados/tests/test_avisos_resolver_chamados.py:126` |
| 19 | Conversa com `mudou=False`, pergunta de fato com `mudou=True` | `app/chamados/tests/test_avisos_resolver_chamados.py:208` |
| 20 | Nove instruções e prova de isolamento da falha | `app/chamados/tests/test_porta_vinculos.py:81`, `:160` |
| 21 | Nove posições nominais restauradas | `app/chamados/models.py:1887` |
| 22 | Identidade física dos mesmos nove sítios restaurada | `app/chamados/tests/e4b_c12_base_sitio_mudou.py:54` |

Resultado de execução dos 22 itens [nao verificado].

## REDs e mutantes para o Code

Os motivos abaixo foram determinados pela leitura. A execução na BASE, na candidata e nos mutantes está [nao verificado].

### R-1 e R-2 — ato pedido

`test_carimbo_de_acervo_pelo_ato_pedido` atravessa o resolvedor real para validar o legado de texto sem instante e exige ato 12, ausência de 11, gravação dos atos e igualdade com a fonte viva. O subcaso responder exige 11. `app/chamados/tests/test_avisos_resolver_chamados.py:233`.

Mutante R-1 em `app/chamados/models.py:5381`, restaurando a classificação incondicional da BASE.

```python
# Candidata
if tipo_aviso is None:

# Mutante
if True:
```

O lote misto contém RESPOSTA e VALIDACAO com `MOTIVO_DO_CARIMBO`. A classificação antiga escolhe 11.

Mutante R-2 em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),

# Mutante
avisar_pessoas_resolver(12, max(d.ato_em for d in criadas),
```

Devem mordê-lo:

- O subcaso responder de `test_carimbo_de_acervo_pelo_ato_pedido`.
- `test_resposta_com_linha_de_acervo_continua_11`, que também exercita o chamador sem o argumento.
- `test_validar_resposta_antiga_emite_12`, que conserva a cobrança da filtragem do acervo. `app/chamados/tests/test_avisos_resolver_chamados.py:233`, `:266`, `:298`.

O comportamento de responder e dos chamadores sem o argumento é uma cobrança de preservação, já prevista na BASE.

### R-3 e R-4 — registro sanitizado

Mutar individualmente cada um dos quatro sítios, substituindo `com_rastro=False` por `com_rastro=True`.

| Sítio | Trecho da candidata | Teste que deve morder | [nao verificado]
|---|---|---|
| `lista_resolver_lavrada.py:389` | `registrar_engolido(__name__, 'emitir_aviso', causa, com_rastro=False, evento=chave_evento)` | `test_erro_do_aviso_no_rastro_mesmo_dentro_de_outro_except` |
| `lista_resolver_lavrada.py:400` | `registrar_engolido(__name__, 'sinal_aviso', causa, com_rastro=False, evento=chave_evento)` | Mesmo teste | [nao verificado]
| `lista_resolver_lavrada.py:490` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False)` | `test_falha_da_corrida_sem_rastro_bruto` |
| `lista_resolver_lavrada.py:533` | `registrar_engolido(__name__, 'consumir_avisos', causa, com_rastro=False, quantidade=len(ids))` | `test_r8_escrita_parcial_reverte_e_retry_publica` |

Os testes cobram a ausência do traceback. O teste adicional com ato 42 também cobra classe, SQLSTATE `23514`, local, ausência do conteúdo da linha, persistência do fato e incremento do contador. Na BASE, `exc_info=True` expõe o rastro bruto. `app/chamados/tests/test_avisos_resolver.py:96`, `:121`, `:151`, `:210`.

Mutante R-4 em `app/core/observ.py:73`.

```python
# Candidata
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=True, **contexto):

# Mutante
def registrar_engolido(logger_nome, operacao, exc, *, com_rastro=False, **contexto):
```

`test_registrar_engolido_conserva_rastro_por_padrao` exige a exceção original, traceback e contador. É uma prova de preservação do comportamento da BASE. `app/chamados/tests/test_avisos_resolver.py:140`.

O nome `com_rastro` foi conferido por `rg` em `app/` e `bin/`. Nenhuma ocorrência anterior à mudança foi encontrada. Contextos construídos dinamicamente [nao verificado].

### R-5 — conversa e pergunta de fato

Mutante em `app/chamados/models.py:5385`.

```python
# Candidata
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas),
                        ((cid, dia) for _cel, cid, dia in eventos))

# Mutante
avisar_pessoas_resolver(tipo_aviso, max(d.ato_em for d in criadas), ())
```

`test_r11_resposta_e_correcao_composta` exige aviso 11 nos dois tipos de pergunta. Cobra a conversa sem mudança na tabela e a pergunta de fato com mudança, referência e instante corretos. A BASE cobrava mudança na conversa, excluída pelo leitor. `app/chamados/tests/test_avisos_resolver_chamados.py:208`, `app/chamados/services/resolver.py:204`.

### R-6 — custo e ponto de retorno

Mutante no primeiro savepoint do aviso, em `app/chamados/services/lista_resolver_lavrada.py:381`.

```python
# Candidata
with transaction.atomic():

# Mutante
with transaction.atomic(savepoint=False):
```

Aplicar separadamente ao savepoint do sinal em `:393`.

- O custo nominal cai de nove para sete no primeiro mutante e deve ser acusado por `test_o_custo_pela_tupla_larga_tem_numero`.
- A falha SQL do aviso deve permanecer isolada, conservando o primeiro vínculo e permitindo o segundo.
- A falha SQL da própria gravação do primeiro vínculo deve permitir o segundo.
- A falha dos dois INSERTs deve preservar o fato.

Cobranças em `app/chamados/tests/test_porta_vinculos.py:160`, `:374` e `app/chamados/tests/test_avisos_resolver.py:86`. A recuperação transacional é uma propriedade preexistente da BASE.

### R-7 — nove sítios

Identidades conferidas estaticamente por AST em `app/chamados/models.py`, contra `app/chamados/tests/e4b_c12_ast.py:21`.

| Sítio | Nominal | Candidata |
|---|---:|---:|
| `transicionar` | 231 | 231 |
| `_gravar_estado` | 337 | 337 |
| `_aplicar` | 502 | 502 |
| `reconciliar` | 709 | 709 |
| `cancelar` | 881 | 881 |
| `analisar` | 901 | 901 |
| `reabrir` | 1547 | 1547 |
| `encerrar` | 1845 | 1845 |
| `encerrar_por_competencia_trancada` | 1865 | 1865 |

Mutante em `app/chamados/models.py:29`, inserir uma linha vazia imediatamente antes de `def _motor_humana():`.

Devem mordê-lo os dois selos existentes. `app/chamados/tests/test_e4b_c12_selo.py:22` e `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`.

### R-8 — reprodução dos vermelhos de montagem

Plantar cada alteração individualmente. Os trechos à esquerda são os da candidata e os da direita restauram o defeito anterior.

| Item | Candidata → mutante | Teste | [nao verificado]
|---:|---|---|
| 3 | `AvisoResolver.objects.get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_vazia_retira_tudo_e_carimba_controle` |
| 4 | `AvisoResolver.objects.values().get(chave_evento=L.CHAVE_CONTROLE)` → `AvisoResolver.objects.values().get()` | `test_recortes_preservam_outros_casos_e_controle` |
| 5 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` → `AvisoResolver.objects.update(reconstrucao_integral_em=AGORA + timedelta(minutes=1))` | `test_simulacao_detecta_carimbo_integral_futuro` |
| 6 | `AvisoResolver.objects.filter(chave_evento=L.CHAVE_CONTROLE).update(versao_controle=0)` → `AvisoResolver.objects.update(versao_controle=0)` | `test_versao_e_carimbos_incompativeis_inclusive_vazio` |
| 7 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_duas_reconstrucoes_mesmo_schema` |
| 8 | `self.assertEqual(self.fotografia(), antes)` → `self.assertEqual(self.fotografia(), ([], []))` | `test_frota_exclui_escritor_individual` |
| 9 | `antes = self.fotografia()` após a criação de `outro` → mover a mesma linha para antes da criação de `novo` | `test_queda_rollback_e_retry_integrais` |
| 10 | `AvisoResolver.objects.get(chave_evento=CHAVE_CONTROLE)` → `AvisoResolver.objects.get()` | `test_frota_repetida_so_avanca_carimbos` |
| 11 | `colaborador_id=self.c.pk, chamado_id=None, _agora_do_fecho=AGORA_E4B` → retirar os três argumentos | `test_RED_callback_real_de_retomada_desfaz` |
| 12 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_callback_retomada_desfaz_e_remove_so_novos` |
| 13 | `avisar_resolver=Mock()` → retirar o atributo do dublê | `test_RED_lote_recusado_desfaz_sentinela_de_C` |
| 14 | `avisar_pergunta_resolver=Mock(), avisar_resolver=Mock()` → retirar ambos | `test_RED_rechavear_religa_pela_porta_no_dia_do_juiz` |
| 15 | Mesmo mutante do item 14 | `test_RED_classe_79_costura_direta_duas_vezes_uma_lavra` |
| 16 | Mesmo mutante do item 14 | `test_RED_religacao_sem_trilha_desfaz_FK_e_evento` |
| 17 | Retirar `Permission.objects.get_or_create(content_type=ct, codename='rbac_editar_escalas', defaults={'name': 'Criar/editar escalas'})` | `test_r3_permuta_avisa_os_dois_donos`, após flush |
| 18 | Retirar o primeiro `c.refresh_from_db()` | `test_r4_insumo_em_lote_sem_mudar_veredito` |
| 19 | Restaurar `self.atualizar(11, self.ana, mudou=True)` na conversa | `test_r11_resposta_e_correcao_composta` |
| 20 | `QUERIES_APONTAR_CELULA = 9` → `QUERIES_APONTAR_CELULA = 6` | `test_o_custo_pela_tupla_larga_tem_numero` |

Os sítios e motivos dos itens 3 a 20 constam nas respectivas linhas da lista fechada acima.

Mutantes complementares das cobranças de negócio:

- **Cerca e sentinela, itens 11–13.** Mover `(signals.retoma_regularizacoes_ao_fechar_disputa, '_retomar'),` de `recusar` para `executar`. Os três testes devem acusar o escape do callback ou a sobrevivência da sentinela. `app/chamados/services/foto_e4b.py:65`.
- **Costura, itens 14–15.** Alterar `if celula is not None and p.celula_id != celula.pk:` para `if False:`. Deve cair a cobrança da FK correta. `app/chamados/services/fio.py:1244`.
- **Trilha, item 16.** Alterar `if registro is None:` para `if False:`. Deve cair a recusa com rollback. `app/chamados/services/fio.py:1268`.
- **Permuta, item 17.** Alterar `avisar_pessoas_resolver(3, agora, _quatro.values())` para `avisar_pessoas_resolver(3, agora, list(_quatro.values())[:1])`. Deve cair a cobrança dos dois donos. `app/ponto/portas/celula.py:1401`.
- **Insumos, item 18.** Alterar `avisar_pessoas_resolver(4, agora, ((cel.colaborador_id, cel.data) for cel in mudou))` para `avisar_pessoas_resolver(4, agora, ())`. Deve cair a cobrança do aviso 4. `app/ponto/portas/celula.py:2125`.

Todos são mutantes propostos em texto, com execução [nao verificado].

## Instruções de banco

- **Vínculos.** O contrato anterior cobrava seis. O dado de x_5 registra nove na BASE atual, incluindo `SAVEPOINT`, `INSERT` e `RELEASE` do aviso 8. A candidata cobra nove. Medição da candidata [nao verificado]. `app/chamados/tests/test_porta_vinculos.py:76`, `:81`.
- **Classificação do aviso.** A alteração é em memória, sem SQL adicional explícito. `app/chamados/models.py:5381`.
- **Registro sanitizado.** A alteração é no argumento do logger, sem SQL adicional explícito. `app/core/observ.py:73`.

## Conta de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/chamados/models.py` | 32 | |
| `app/chamados/services/lista_resolver_lavrada.py` | 4 | |
| `app/core/observ.py` | 2 | |
| `app/chamados/tests/test_avisos_resolver_chamados.py` | | 57 |
| `app/chamados/tests/test_avisos_resolver.py` | | 50 |
| `app/chamados/tests/test_reconstruir_lista_resolver.py` | | 12 |
| `app/chamados/tests/test_porta_chamado_e3.py` | | 2 |
| `app/chamados/tests/test_e4b_c4_orm.py` | | 2 |
| `app/chamados/tests/test_e4b_c4v7_memoria.py` | | 4 |
| `app/chamados/tests/test_e4b_classe_e_memoria.py` | | 1 |
| `app/chamados/tests/test_raiz_disputa_costura.py` | | 5 |
| `app/chamados/tests/test_porta_vinculos.py` | | 39 |
| **Total** | **38/100** | **172/220** |

Contagem obtida por `git diff --numstat`.

## Achado para a sessão

O mutante histórico `s143_coluna_diverge_do_vigente` procura literalmente a chamada antiga de `registrar` terminada em `projecao=(self, campos))`. O argumento novo altera essa âncora. A sessão precisa reaplicar o mesmo mutante sobre a chamada atual. O arquivo do mutante está fora da lista autorizada. `app/chamados/tests/test_e4c_f5_volta3_selos.py:79`, `app/chamados/models.py:3966`.

Suite, REDs na BASE, morte dos mutantes, concorrência efetiva, custo medido e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

LEI-AKITA: origem=app/chamados/models.py:3966,app/core/observ.py:73, testemunha=app/chamados/services/resolver.py:204, RED=app/chamados/tests/test_avisos_resolver_chamados.py:233,app/chamados/tests/test_avisos_resolver.py:96, quem-mais-le=app/chamados/services/validacao.py:177,app/chamados/services/vinculos.py:106, juizes novos=0, padrao=Single Source of Truth.

## 27/12 17:36 · sessao c748bdffd2e5 · GESTAO-DE-CAMPO-PAGINA-UNICA-F2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir REDs, mutantes e vizinhos na pista | onde: app/templates/core/partials/_supervisores_script.html:762

## Decisões

- **D-1** — A guarda lê a origem já registrada e permite a releitura pelo Dia a dia. Testes R-1 e R-2. `app/templates/core/partials/_supervisores_script.html:609,762-767`.
- **D-2** — Os dois testes exigem os quadros Supervisores e Postos, conforme a Lápide 84. `app/core/tests/test_supervisao_campo.py:269,298` e `app/docs/LAPIDES.md:1064-1069`.
- **D-3** — O esperado passa a três postos com supervisor. `app/core/tests/test_smoke_supervisao_campo.py:1785`.
- **D-4** — Enter e Espaço recebem `text` no `keyDown` do adaptador compartilhado. Teste R-3 e modo `direta` de R-1. `app/core/tests/test_smoke_supervisao_campo.py:124`.
- **D-5** — O mouse espera o fim da animação antes de calcular as coordenadas. Teste R-3. `app/core/tests/test_smoke_supervisao_campo.py:899-903`.

## REDs e defeitos a plantar

Os testes existentes foram aproveitados integralmente. A execução dos mutantes fica pendente de certificação pelo Code. [nao verificado]

### R-1 — Guarda excessiva

Na BASE, a guarda interrompe a releitura da atividade. O modo `linha` fica esperando a contagem aumentar. `app/core/tests/test_smoke_supervisao_campo.py:1109`.

Mutante em `app/templates/core/partials/_supervisores_script.html:762`.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
```

Plantado:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto)) return;
```

Teste que pega: `test_historico_e_dia_a_dia_releem_a_gravacao_da_gaveta_do_posto`, modo `linha`, nas duas cascas. [nao verificado]

### R-2 — Ausência da guarda

Controle adversarial já existente. A BASE preserva esse comportamento. Retirar a guarda provoca uma leitura excedente após a transferência.

Código entregue:

```js
    if (gavetaSupervisor() && emCena(supervisorAberto) && !supervisorAberto.origem?.controle?.endsWith(' [data-dia-a-dia]')) return;
    if (historico) {
```

Plantado:

```js
    if (historico) {
```

Teste que pega: `test_tirar_gente_e_voltar_rele_a_equipe_e_o_turno_do_supervisor`, pela cobrança de exatamente um pedido novo. `app/core/tests/test_smoke_supervisao_campo.py:1803`.

### R-3 — Entrada real

**Mutante do teclado**, em `app/core/tests/test_smoke_supervisao_campo.py:124`.

Código entregue:

```js
    const {method, dados} = JSON.parse(params.payload);
    if (method === 'Input.dispatchKeyEvent' && dados.type === 'keyDown' && ['Enter', ' '].includes(dados.key)) dados.text = dados.key === 'Enter' ? String.fromCharCode(13) : ' ';
```

Plantado:

```js
    const {method, dados} = JSON.parse(params.payload);
```

**Mutante do mouse**, em `app/core/tests/test_smoke_supervisao_campo.py:899`.

Código entregue:

```js
                await esperar('gaveta parada', () => !document.getElementById('drawer-geral').getAnimations().length);
                alvo.scrollIntoView({block: 'center'});
```

Plantado:

```js
                alvo.scrollIntoView({block: 'center'});
```

Teste que pega os dois mutantes, individualmente: `test_gaveta_do_supervisor_caso_de_origem_com_mouse_e_teclado_reais`, nas duas cascas e quatro larguras. O mutante do teclado também alcança o modo `direta`. `app/core/tests/test_smoke_supervisao_campo.py:882-967,1078-1093`.

O anexo x_4 registra seis quedas em oito rodadas sem a espera do mouse, portanto a manifestação depende do instante do clique. Certificação desta cópia [nao verificado].

### R-4 — Dois quadros

Na BASE, as expectativas cobram o terceiro quadro retirado pela Lápide 84. `app/docs/LAPIDES.md:1064-1069`.

Código entregue, em `app/core/tests/test_supervisao_campo.py:269`:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'postos'})
```

Plantado:

```python
                self.assertEqual({e['data-quadro'] for e in marcas.com('data-quadro')}, {'supervisores', 'dele', 'postos'})
```

Código entregue, em `app/core/tests/test_supervisao_campo.py:298`:

```python
                                     {'supervisores', 'postos'})
```

Plantado:

```python
                                     {'supervisores', 'dele', 'postos'})
```

Testes que pegam, respectivamente: [nao verificado]

- `test_enderecos_abrem_os_dois_quadros_na_mesma_casca`.
- `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca`.

### D-3 — Expectativa do contador

Código entregue, em `app/core/tests/test_smoke_supervisao_campo.py:1785`:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 3, 'linha': '2 e 2'}}
```

Plantado:

```python
                'depois_da_gaveta': {'sem': 0, 'outro': 2, 'linha': '2 e 2'}}
```

Teste que pega: `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`. [nao verificado]

## Linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/templates/core/partials/_supervisores_script.html:762` | 1 | 0 |
| `app/core/tests/test_smoke_supervisao_campo.py:124,899,1146,1785` | 0 | 4 |
| `app/core/tests/test_supervisao_campo.py:269,298` | 0 | 2 |
| **Total** | **1/25** | **6/87** |

`git diff --check` passou. O diff contém somente os três arquivos autorizados. [nao verificado]

## Pendências de certificação

REDs executados, mutantes, vizinhos verdes, suíte inteira e ocorrência em produção [nao verificado]. Nenhuma suíte ou navegador foi executado nesta construção, conforme o brief. [nao verificado]

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:762, testemunha=guardarFoco e supervisorAberto.origem (app/templates/core/partials/_supervisores_script.html:314-335,607-610), RED=R-1 e R-2, quem-mais-le=relerHistorico e devolverFoco (762,779), juizes novos=0, padrao=Single Source of Truth.

## 27/12 16:47 · sessao 8ad5e910fd53 · CENTRAL-DE-ACAO-LISTA-F3 · leitura · origem=Code

RESUMO: achado | cabe no teto: nao | proximo: guardar a BASE sem despacho parcial | onde: app/chamados/tests/test_porta_vinculos.py:337

A trava para liberar o pedido completo é o custo da porta de vínculos. As demais curas têm orçamento estimável, mas ainda não encontrei uma cura que devolva as seis consultas e preserve a recuperação de erros da produção. `app/chamados/services/vinculos.py:95-106`, `app/chamados/rejuncao.py:98-111`.

## 1. Censo dos vermelhos de x_6

As ocorrências repetidas nas três baterias foram consolidadas. A análise abaixo é estática. Execução dos testes nesta BASE [nao verificado]. [nao verificado]

### Reconstrução da tabela

O nascimento do chamado emite o aviso 5. O controle integral tem identidade própria, `CHAVE_CONTROLE = UUID(int=0)`. A criação isolada da pessoa como causa dessas quedas [nao verificado]. `app/chamados/signals.py:210-217`, `app/chamados/services/lista_resolver_lavrada.py:28,244-256`.

| Teste | Causa e cura mínima | Teste, linhas | [nao verificado]
|---|---|---:|
| `test_frota_vazia_retira_tudo_e_carimba_controle` | Selecionar controle pelo UUID. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-85` | 2 |
| `test_recortes_preservam_outros_casos_e_controle` | Selecionar controle pelo UUID nas duas fotografias. `app/chamados/tests/test_reconstruir_lista_resolver.py:340-357` | 4 |
| `test_simulacao_detecta_carimbo_integral_futuro` | Restringir leitura e atualizações ao controle. `app/chamados/tests/test_reconstruir_lista_resolver.py:144-152` | 6 |
| `test_versao_e_carimbos_incompativeis_inclusive_vazio` | O UPDATE geral viola `aviso_resolver_identidade`. Restringir ao controle. `app/chamados/tests/test_reconstruir_lista_resolver.py:133-142`, `app/chamados/models.py:5832-5847` | 2 |
| `test_duas_reconstrucoes_mesmo_schema` | Comparar com fotografia anterior à pausa, incluindo avisos existentes. `app/chamados/tests/test_reconstruir_lista_resolver.py:201-209` | 3 |
| `test_frota_exclui_escritor_individual` | Mesma cura, preservando a prova de exclusão concorrente. `app/chamados/tests/test_reconstruir_lista_resolver.py:211-218` | 3 |
| `test_queda_rollback_e_retry_integrais` | Fotografar depois das criações que antecedem o ato sujeito a rollback. `app/chamados/tests/test_reconstruir_lista_resolver.py:249-291` | 2 |
| `test_frota_repetida_so_avanca_carimbos` | Importar a identidade do controle e restringir o `get`. `app/chamados/tests/test_porta_chamado_e3.py:131-145` | 4 |

Os oito são defeitos de teste, ainda presentes na junção. Total estimado: 0 produto, 26 teste. Diff futuro [nao verificado]. [nao verificado]

### Cercas e costura

| Teste | Diagnóstico nesta BASE | [nao verificado]
|---|---|
| `test_RED_callback_real_de_retomada_desfaz` | Está em `test_e4b_c4_orm.py`, usando `_rodar` de `test_e4_backfill.py`. O objeto sintético carece dos IDs que o receiver passou a acessar. Provável `AttributeError`, antes da cerca. `app/chamados/tests/test_e4b_c4_orm.py:218-238`, `app/chamados/tests/test_e4_backfill.py:93-104`, `app/chamados/signals.py:133-140`. |
| `test_RED_callback_retomada_desfaz_e_remove_so_novos` | O dublê também carece de `avisar_resolver`. `app/chamados/tests/test_e4b_c4v7_memoria.py:130-164`, `app/chamados/tests/test_e4b_classe_e_memoria.py:343-344`. |
| `test_RED_lote_recusado_desfaz_sentinela_de_C` | Mesmo defeito do dublê, neste caso impedindo a prova de retirada da sentinela. `app/chamados/tests/test_e4b_c4v7_memoria.py:373-397`. |
| `test_RED_rechavear_religa_pela_porta_no_dia_do_juiz` | Importação ausente no dublê e nova leitura da identidade anterior sem representação adequada. `app/chamados/tests/test_raiz_disputa_costura.py:103-105,143-151`, `app/chamados/services/fio.py:1248-1263`. |
| `test_RED_classe_79_costura_direta_duas_vezes_uma_lavra` | Mesmo `ImportError` do dublê. `app/chamados/tests/test_raiz_disputa_costura.py:209-221`. |
| `test_RED_religacao_sem_trilha_desfaz_FK_e_evento` | Mesmo `ImportError`, anterior à recusa de trilha que o teste pretende alcançar. `app/chamados/tests/test_raiz_disputa_costura.py:223-234`, `app/chamados/services/fio.py:1263-1268`. |

Nos três testes de callback, a recusa produtiva esperada continua sendo a cerca de `efeito_pos_commit` para `_retomar`. A exceção interna efetiva dos três vermelhos [nao verificado]. `app/chamados/services/foto_e4b.py:69-97`.

Nos três de costura, os auxiliares existem no produto. A recusa produtiva por ausência de trilha continua obrigatória. `app/chamados/models.py:30-52`, `app/chamados/services/fio.py:1263-1268`.

São defeitos de teste ainda presentes na junção. Completar os dublês e a leitura da identidade anterior, preservando receiver, cerca, sentinela, trilha e rollback. Estimativa: ORM 7, memória 5, costura 3 linhas de teste. Diff futuro [nao verificado]. [nao verificado]

### Outros vermelhos

| Teste | Causa, classificação e cura | [nao verificado]
|---|---|
| `test_r3_permuta_avisa_os_dois_donos` | Teste. Provável ausência de `rbac_editar_escalas` após flush do `TransactionTestCase`. Semear a permissão antes da montagem e usar o relógio da fixture original. Erro terminal [nao verificado]. `app/chamados/tests/test_avisos_resolver_chamados.py:411-431`, `app/ponto/tests/test_o10b_editar_dia_troca.py:33,72-76`, `app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:9-37`. |
| `test_r4_insumo_em_lote_sem_mudar_veredito` | Teste. O objeto em memória conserva `None` depois do julgamento decorrente da criação do chamado. Fazer `c.refresh_from_db()` antes de guardar `antes`. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`, `app/chamados/signals.py:244-252`. |
| `test_r11_resposta_e_correcao_composta` | Teste. A conversa está fora dos leitores da pergunta exibida e da última resposta. Cura abaixo. `app/chamados/tests/test_avisos_resolver_chamados.py:186-211`, `app/chamados/services/resolver.py:204-235`, `app/chamados/juizes.py:2702-2715`. |
| `test_o_custo_pela_tupla_larga_tem_numero` | Produto. Continua emitindo aviso 8 com savepoint próprio. Cura integral [nao verificado]. `app/chamados/services/vinculos.py:95-106`. |
| `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | Produto. Os nove sítios nominais continuam deslocados. `app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54-59`, `app/chamados/tests/e4b_c12_ast.py:21-31`. |
| `test_RED_um_subTest_por_sitio` | Produto. Cada uma das nove quedas corresponde ao deslocamento individual demonstrado na seção 4. `app/chamados/tests/test_e4b_c12_selo.py:22-32`. |

Nenhuma dessas causas está comprovadamente curada pela junção. Execução [nao verificado].

## 2. O custo que bloqueia o despacho

O aumento observado em x_6 foi de **6 para 9 consultas, três a mais, 50%**. O acréscimo corresponde ao SAVEPOINT, INSERT de `AvisoResolver` e RELEASE. `app/chamados/tests/test_porta_vinculos.py:72-77,337-342`, `app/chamados/services/lista_resolver_lavrada.py:381-385`.

É possível economizar o SELECT de status quando `update_fields` exclui `status_local`, aproveitando a instância no pre-save. Isso devolve uma consulta. `app/chamados/signals.py:82-93,202-207`.

Restariam oito. Retirar o savepoint da porta recuperaria nominalmente as outras duas, mas a rejunção captura erros individuais e continua dentro de uma transação maior. Uma falha passaria a comprometer essa transação. `app/chamados/rejuncao.py:98-111`, `app/chamados/reconciliador.py:1697-1701,1772-1781`.

Também é necessário conservar o isolamento da falha do próprio aviso. `app/chamados/services/lista_resolver_lavrada.py:381-400`.

**Cura segura para seis consultas [nao verificado].** Aumentar o teto fica excluído.

## 3. Os dois bloqueios de x_4 e os quatro achados de x_5

São quatro defeitos distintos, pois os dois primeiros aparecem nos dois anexos.

- **D-2, produto:** acrescentar argumento opcional `tipo_aviso` a `DecisaoPergunta.registrar`. Em `carimbar`, passar 12 para o pedido `validar` e 11 para `responder`. Preservar a classificação atual dos demais chamadores, inclusive o filtro das linhas de acervo. `app/chamados/models.py:3913-3929,3967,5340,5381-5385`.
- **D-4, produto:** acrescentar `exc_info=True` como argumento opcional de `registrar_engolido`, passando `False` onde a causa já foi sanitizada. Aplicar aos registros do aviso, sinal e consumidor. `app/core/observ.py:73-83`, `app/chamados/services/lista_resolver_lavrada.py:359-400,490,533`.
- **Selo, produto:** recompor as nove posições conforme a seção seguinte. `app/chamados/tests/e4b_c12_ast.py:21-31`.
- **R11, teste:** conservar resposta e correção da conversa pela porta real, exigindo aviso 11, confirmação e igualdade com a fonte viva. Acrescentar resposta e correção de pergunta de fato, em instantes distintos, exigindo mudança efetiva, referência e data na tabela. `app/chamados/tests/test_avisos_resolver_chamados.py:42-53,202-223`, `app/chamados/services/resolver.py:227-235`.

## 4. Selo das nove posições

Identidades nominais conferidas em `app/chamados/tests/e4b_c12_ast.py:21-31`.

| Sítio | Nominal | Atual em models.py | Deslocamento |
|---|---:|---|---:|
| transicionar | 231 | `app/chamados/models.py:256` | +25 |
| _gravar_estado | 337 | `app/chamados/models.py:362` | +25 |
| _aplicar | 502 | `app/chamados/models.py:528` | +26 |
| reconciliar | 709 | `app/chamados/models.py:735` | +26 |
| cancelar | 881 | `app/chamados/models.py:907` | +26 |
| analisar | 901 | `app/chamados/models.py:927` | +26 |
| reabrir | 1547 | `app/chamados/models.py:1573` | +26 |
| encerrar | 1845 | `app/chamados/models.py:1871` | +26 |
| encerrar_por_competencia_trancada | 1865 | `app/chamados/models.py:1891` | +26 |

**A cura de x_5 continua válida.** Mover as 25 linhas de `app/chamados/models.py:30-54` para antes de `FollowupChamado`, em `app/chamados/models.py:1913`. Retirar a linha vazia 389, compensando a emissão da linha 365.

A chamada anterior ao novo local está no corpo do método `_gravar_estado`, executado posteriormente, e os auxiliares continuam definidos no módulo. `app/chamados/models.py:258-365,1909-1913`.

Custo: 25 retiradas + 25 inclusões + 1 retirada = **51 linhas de produto**. Selo verde após a mudança [nao verificado]. [nao verificado]

## 5. Contagem da construção

Estimativa de inclusões mais retiradas, baseada nos sítios identificados acima. Diff efetivo [nao verificado].

| Cura | Produto | Teste | [nao verificado]
|---|---:|---:|
| Reconstrução e idempotência | 0 | 26 |
| Callback ORM | 0 | 7 |
| Callbacks em memória | 0 | 5 |
| Costura | 0 | 3 |
| R3 permuta | 0 | 7 |
| R4 insumos | 0 | 1 |
| R11 conversa e pergunta de fato | 0 | 18 |
| D-2 classificação pelo pedido | 7 | 6 |
| D-4 registro sanitizado | 12 | 24 |
| Selo estrutural | 51 | 0 |
| **Subtotal** | **70** | **97** |
| Economia parcial do SELECT de status | 3 | até 15 |
| **Subtotal com economia parcial** | **73** | **até 112** |

A tentativa parcial excederia produto em **3 linhas** e ainda deixaria oito consultas. Acrescentar a retirada do savepoint levaria a aproximadamente 75 linhas, **5 acima do teto**, além da regressão de recuperação de erros. `app/chamados/signals.py:202-207`, `app/chamados/services/vinculos.py:100`, `app/chamados/rejuncao.py:103-111`.

Mesmo restringindo D-4 aos dois registros da emissão, economizando quatro linhas, a retirada insegura do savepoint excederia o teto em uma linha. Cura integral contabilizada dentro do teto [nao verificado].

## 6. Molde do pedido — bloqueado para despacho

PAPEL: construir
OBRA: CENTRAL-DE-ACAO-LISTA-F3, bloco 2 de 4, última volta.
APETITE: uma passada, até 70 linhas de produto e 150 de teste, somando inclusões e retiradas. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa). A cópia fornecida não dispõe de metadados Git para conferir HEAD e limpeza [nao verificado].
CASO-DE-ORIGEM: o fato grava, o aviso identifica o ato pedido, a tabela acompanha a fonte viva, as cercas conservam suas recusas e a porta mantém seu custo. `app/chamados/services/lista_resolver_lavrada.py:370-400`, `app/chamados/tests/test_porta_vinculos.py:337`.

ARQUIVOS: `app/chamados/models.py`, `app/chamados/services/lista_resolver_lavrada.py`, `app/core/observ.py`, os arquivos de teste identificados no censo. Arquivos necessários para a cura integral do custo [nao verificado].

leitores:
- `app/chamados/services/resolver.py:204-235` — última resposta válida.
- `app/chamados/services/foto_e4b.py:69-97,324-343` — alcance e recusa.
- `app/chamados/tests/e4b_c12_ast.py:21-31` — identidade nominal.
- `app/chamados/tests/test_porta_vinculos.py:72-77,337-342` — teto de consultas.

escritores:
- `app/chamados/models.py:3967,5340-5385` — carimbo e registro do ato.
- `app/chamados/services/lista_resolver_lavrada.py:370-400` — única emissão de aviso.
- `app/core/observ.py:73-83` — registro de erro.
- `app/chamados/services/vinculos.py:95-106` — vínculo e aviso 8.

decisoes:
- D-1. Corrigir a classificação pelo pedido e o registro sanitizado conforme seção 3. `app/chamados/models.py:3967,5381-5385`, `app/core/observ.py:73-83`.
- D-2. Restaurar fisicamente as nove posições. `app/chamados/tests/e4b_c12_ast.py:21-31`.
- D-3. Corrigir as montagens dos testes conforme seção 1, mantendo todas as cobranças. `app/chamados/tests/test_avisos_resolver_chamados.py:42-53`.
- D-4. A porta deve conservar seis consultas e recuperação de falhas. Implementação autorizável [nao verificado]. `app/chamados/tests/test_porta_vinculos.py:337-342`.

RED:
- R-1. Reconstruções conservam controle, avisos de atos e fotografias integrais. Plantar seleção geral do controle e fotografia anterior à criação dos avisos. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-357`.
- R-2. Callback verdadeiro recusado pelo nome, com rollback e fila preservados. Plantar permissão de `_retomar` na cerca. `app/chamados/services/foto_e4b.py:69-97`.
- R-3. Costura única, dia correto, trilha obrigatória e rollback quando ausente. Plantar supressão da recusa sem trilha. `app/chamados/services/fio.py:1248-1268`.
- R-4. Permuta real emite exatamente dois avisos, um por dono. Plantar emissão para apenas um. `app/chamados/tests/test_avisos_resolver_chamados.py:423-431`.
- R-5. Insumos gravados, veredito conservado e aviso 4. Plantar alteração do veredito ou ausência do aviso. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`.
- R-6. Conversa emite 11, pergunta de fato também emite 11 e atualiza referência e instante na tabela. Plantar retirada da emissão. `app/chamados/tests/test_avisos_resolver_chamados.py:202-223`.
- R-7. Carimbo legado pedido como validar emite 12 e nenhum novo 11. Plantar a classificação atual. `app/chamados/tests/test_materializar_carimba_respondida.py:66-79`.
- R-8. Erro real, inclusive ato 42, registra classe, SQLSTATE e local, sem conteúdo bruto nem exceção exterior, conservando o fato. Plantar `exc_info=True`. `app/chamados/tests/test_avisos_resolver.py:95-112`, `app/chamados/models.py:5832-5847`.
- R-9. Nove sítios nominais reconhecidos e nenhum escritor novo. Plantar deslocamento de uma linha. `app/chamados/tests/test_e4b_c12_selo.py:22-36`.
- R-10. Seis consultas na tupla larga e falha do primeiro vínculo isolada, permitindo o segundo. Plantar savepoint redundante e, separadamente, retirada do isolamento. `app/chamados/tests/test_porta_vinculos.py:325-351`, `app/chamados/rejuncao.py:103-111`.

perguntas de lei: 0

PROIBIDO: elevar teto de consultas, enfraquecer cercas, alterar ordem de travas, status, juízes, dinheiro ou recuperação de erros. Preservar o portão estrutural. `app/chamados/models.py:3275-3295`, `app/chamados/tests/e4b_c12_ast.py:21-31`.

ENTREGA: `r.md` no molde de x_3, com cada RED, mutante, consultas, diff somado e LEI-AKITA com juízes novos=0. Entrega integral nesta volta [nao verificado].

**Decisão de despacho:** bloqueado. A cura do custo permanece sem solução demonstrada que satisfaça simultaneamente a lei de recuperação de erros, as seis consultas e o orçamento de produto. `app/chamados/tests/test_porta_vinculos.py:337-342`, `app/chamados/rejuncao.py:103-111`.

## 27/12 16:45 · sessao f59b810bed61 · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 12 | proximo: registrar o aval e seguir a fila | onde: CLAUDE.md:212 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde | proibido verde | pronto verde [nao verificado]

**DIVERGENCIA**

Nenhuma regra viva contrariada sem cobertura pelo corte literal. CLAUDE.md:208-215.

**OBSERVACAO**

1. **Item (1)** — A autorização de subir o copiloto no comboio seguinte respeita a ordem e mantém as provas exigidas. app/docs/CORTES.md:2747-2750.
2. **Item (2)** — A última volta e os tetos de 40/160 emendam o limite anterior. Explicar as quedas antes da cura respeita a LEI-AKITA 5. CLAUDE.md:24-25; app/docs/CORTES.md:2636.
3. **Item (3)** — A volta adicional do bloco 2 tem autorização expressa. As autorizações anteriores dos blocos 3 e 4 continuam válidas. x_2_sim_para_todos_1501.txt:7; app/docs/BACKLOG.md:3059.
4. **Item (4)** — O corte define a nova contagem e a dispensa do LACO por bloqueio de leitura ou excesso de linhas de produto. Responde à LEI-PELO-CODEX (c) e à ENTRADA-DE-OBRA (5). CLAUDE.md:214-235,277-281.
5. **Alcance da dispensa** — O gatilho independente de repetição dos mesmos testes vermelhos em duas suítes inteiras continua vigente quando nenhuma das condições expressamente dispensadas ocorrer. CLAUDE.md:216-221. [nao verificado]
6. **Item (5)** — A espera é autorizada expressamente para estas três obras. A VAGA-NUNCA-OCIOSA continua valendo para as demais obras despacháveis, respeitada a janela do RUNNER. .claude/skills/fila-e-dossie/SKILL.md:16-29; app/docs/CORTES.md:2787-2789.
7. **ESPERA UNICA** — Segue como mecanismo de colheita durante a espera. A abertura da janela continua manual, com novo sim se virar o dia. CLAUDE.md:302-318; app/docs/CORTES.md:2788.
8. **Proibido** — Preserva os portões anteriores, inclusive entrega da 12/2026 nas três empresas, pouso separado da PILHA e 24 comparações antes da F4. app/docs/CORTES.md:2592-2593.
9. **Pronto** — É o pronto deste aval. Os casos de origem, provas e portões de pouso das obras continuam exigíveis. CLAUDE.md:46-49; .claude/skills/cura-e-selos/SKILL.md:50-57.
10. **x_5** — Prevalece o corte das 16:45. F3 passa de 70/150 para 100/220; copiloto passa de 46 linhas somadas autorizadas para 19 entradas diante do teto de 40. As duas autorizações de prosseguir permanecem. x_5_sim_autorizo_1636.txt:6; x_1_aval.txt:5-8.
11. **Corte adicional relevante** — CAMPO-SOBE-ASSIM-2712-1045 merece referência no registro. Seus dois casos anteriores continuam cobertos, assim como a leitura final por opus expressamente pedida para a F2. Outra emenda de mérito é desnecessária. app/docs/CORTES.md:2731-2734,2635.
12. **Rito de prova** — Recorte verde antes do verificador, mutantes na cadeia final, suíte inteira, bateria e recibo APROVA-DIFF em mão única são compatíveis com o aval. CLAUDE.md:150-154; app/docs/CORTES.md:897; .claude/skills/codex-e-agentes/SKILL.md:28-33.

**NAO VERIFICADO**

- Registro integral dos avais das 15:01, 16:36 e 16:45 no CORTES.md. Conferência feita pelos anexos fornecidos. [nao verificado]
- Laudos, contagens efetivas do diff, causas das seis quedas, contrato e4b_c12, estado atual das provas e entrega da competência 12/2026. [nao verificado]

## 27/12 16:44 · sessao b6def34c9dc8 · - · - · origem=Ronald (tmux)

- **Custo, produto, não curado nesta BASE:** 9 contra 6 consultas, +3 (+50%), pelo SAVEPOINT, INSERT em `AvisoResolver` e RELEASE do ato 8. `app/chamados/tests/test_porta_vinculos.py:72-77,337-342`, `app/chamados/services/vinculos.py:95-106`, `app/chamados/services/lista_resolver_lavrada.py:381-385`.
- O SELECT do status pode ser poupado quando `update_fields` exclui `status_local`, preservando o acesso ao campo diferido e a comparação dos receivers. Restariam 8 consultas. `app/chamados/signals.py:82-93,202-207,333-345,400-407`.
- Remover o savepoint externo para economizar as outras duas altera a recuperação de erro. A rejunção captura exceções individualmente e prossegue, inclusive dentro do atomic do consumidor. Sem savepoint, uma falha do UPDATE comprometeria esse atomic. `app/chamados/rejuncao.py:98-111`, `app/chamados/reconciliador.py:1697-1701,1772-1781`. Cura que mantenha as seis consultas e todos esses contratos [nao verificado].
- **D4, produto, não curado:** registrar a causa sanitizada com `exc_info=False`, mediante parâmetro keyword-only de valor padrão `True` em `registrar_engolido`. Aplicar às duas emissões e aos dois registros sanitizados do consumidor. Estimativa de 12 linhas somadas. `app/core/observ.py:73-83`, `app/chamados/services/lista_resolver_lavrada.py:359-400,487-490,532-533`.
- **RED D4:** preservar o teste de falha simples/dupla, exigir SQLSTATE 22012, local, ausência de `exc_info`, erro exterior e texto bruto formatado. Acrescentar rejeição real de `tipo_ato=42`, dia sentinela, SQLSTATE 23514, ambas as operações, ato preservado e ausência de dados da linha rejeitada. Mutante: restaurar `exc_info=True`. Estimativa de 17–20 linhas de teste. `app/chamados/tests/test_avisos_resolver.py:95-112`, `app/chamados/models.py:5847-5865`.

Execução e contagem do diff futuro [nao verificado].

## 27/12 16:42 · sessao be90a54f5f2d · - · - · origem=Ronald (tmux)

As quedas de reconstrução e idempotência persistem por montagem dos testes, com cura estimada de 26 linhas de teste e zero de produto. A criação do chamado emite aviso 5, e o controle é identificado por UUID zero. (`app/chamados/signals.py:210-217`, `app/chamados/services/lista_resolver_lavrada.py:28,306`)

- `test_frota_vazia_retira_tudo_e_carimba_controle`: filtrar controle, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:77-85`
- `test_recortes_preservam_outros_casos_e_controle`: filtrar ambas as leituras, 4 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:340-357`
- `test_simulacao_detecta_carimbo_integral_futuro`: filtrar leitura e duas atualizações, 6 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:144-152`
- `test_versao_e_carimbos_incompativeis_inclusive_vazio`: filtrar atualização que viola a identidade dos avisos de ato, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:133-142`, `app/chamados/models.py:5831-5835`
- `test_duas_reconstrucoes_mesmo_schema`: comparar com fotografia anterior à pausa, 3 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:201-209`
- `test_frota_exclui_escritor_individual`: mesma cura, 3 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:211-218`
- `test_queda_rollback_e_retry_integrais`: mover fotografia anterior para depois das novas criações, 2 linhas. `app/chamados/tests/test_reconstruir_lista_resolver.py:249-291`
- `test_frota_repetida_so_avanca_carimbos`: importar identidade do controle e filtrar leitura, 4 linhas. `app/chamados/tests/test_porta_chamado_e3.py:131-145`

R4 permanece com objeto desatualizado após o cartório julgá-lo na criação do chamado. Atualizar `c` antes da captura de `antes` custa uma linha de teste. `app/chamados/tests/test_avisos_resolver_chamados.py:117-125`, `app/chamados/signals.py:244-252`, `app/ponto/portas/celula.py:2104-2126`

R3 permanece exposto à ausência de permissão semeada após flush do `TransactionTestCase`. Semear antes da montagem custa aproximadamente 4–5 linhas de teste. O erro terminal do traceback está [nao verificado]. `app/chamados/tests/test_avisos_resolver_chamados.py:411-431`, `app/ponto/tests/test_o10b_editar_dia_troca.py:75-76`, `app/colaboradores/tests/test_porta_posto_supervisor.py:632-637`

Total estimado do grupo: 31–32 linhas de teste, zero de produto. Execução [nao verificado]. [nao verificado]

## 27/12 16:42 · sessao 912071f9d137 · - · - · origem=Ronald (tmux)

- `test_RED_callback_real_de_retomada_desfaz` está em `app/chamados/tests/test_e4b_c4_orm.py:218`, usando `_rodar` de `app/chamados/tests/test_e4_backfill.py:93-104`. O receiver agora acessa IDs ausentes no duble. Erro interno provável `AttributeError` [nao verificado]. `app/chamados/signals.py:133-140`. A produção continuaria sujeita à recusa correta de `_retomar`. `app/chamados/services/foto_e4b.py:69-97`.
- `test_RED_callback_retomada_desfaz_e_remove_so_novos` e `test_RED_lote_recusado_desfaz_sentinela_de_C` têm também duble de modelos sem `avisar_resolver`. `app/chamados/tests/test_e4b_c4v7_memoria.py:152-164,373-397`; `app/chamados/tests/test_e4b_classe_e_memoria.py:343-344`. Cura dos três testes por completar IDs e isolar a emissão nos dubles, conservando receiver, cercas e rollback. Aproximadamente 12 linhas de teste, zero produto [nao verificado].
- Os três testes de costura têm a mesma falha de importação. O duble omite `avisar_pergunta_resolver` e `avisar_resolver`. `app/chamados/tests/test_raiz_disputa_costura.py:103-105,143-151,209-234`. A produção dispõe deles. `app/chamados/models.py:30-52`. Completar o duble com ambos e a consulta da identidade anterior em `app/chamados/services/fio.py:1248-1268`. Três linhas de teste acrescentadas, zero produto [nao verificado]. A recusa sem trilha permanece obrigatória.

## 27/12 16:42 · sessao f6a75378ad41 · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e guardas do B1b, seguido da verificacao opus | onde: app/folha/services/rescisao_txt.py:44

Construído o lote B1c com fonte individual lavrada, montagem compartilhada, recorte temporal, diagnósticos e 17 testes. Os três arquivos passaram pela análise sintática AST. A execução dos testes e dos mutantes permanece [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação | Teste | [nao verificado]
|---|---|---|
| C-1 | Soma diária recortada e preservação dos três motivos de indisponibilidade. `app/folha/services/rescisao_txt.py:98` | R-1 e teste dos silêncios, `app/folha/tests/test_rescisao_txt.py:98,142` |
| C-2 | Cobertura pela união da grade, faltas decididas e turnos fechados. `app/folha/services/rescisao_txt.py:89` | R-2 e R-5, `app/folha/tests/test_rescisao_txt.py:118,180` |
| C-3 | Projeção em memória com colaborador real, identidade, competência e status. `app/folha/services/rescisao_txt.py:111` | R-1 e R-9, `app/folha/tests/test_rescisao_txt.py:98,234` |
| C-4 | Arredondamento separado das horas e conservação dos minutos da grade. `app/folha/services/rescisao_txt.py:111` | R-3, `app/folha/tests/test_rescisao_txt.py:150` |
| C-5 | Faltas recortadas por parâmetro opcional do montador. `app/folha/export.py:866` | R-4, `app/folha/tests/test_rescisao_txt.py:160` |
| C-6 | Montador único com a competência original. `app/folha/services/rescisao_txt.py:115` | R-9 e R-10, `app/folha/tests/test_rescisao_txt.py:234,266` |
| C-7 | Código, integração, rubricas ausentes, layout e ausência de evento. `app/folha/services/rescisao_txt.py:60,120`, `app/folha/export.py:831,860` | R-11 e R-12, `app/folha/tests/test_rescisao_txt.py:277,305` |
| C-8 | Limite de ontem aplicado à data solicitada pelo chamador. `app/folha/services/rescisao_txt.py:44` | R-6, `app/folha/tests/test_rescisao_txt.py:195` |
| C-9 | Consulta ao leitor de encerramento, recuo e motivo. `app/folha/services/rescisao_txt.py:71` | R-7, R-8 e R-10, `app/folha/tests/test_rescisao_txt.py:205,226,266` |
| C-10 | Pendências agrupadas por dia, consultando decisões vigentes. `app/folha/services/rescisao_txt.py:22` | R-13, `app/folha/tests/test_rescisao_txt.py:309` |
| C-11 | Comparação temporal da autorização com o carimbo diário. `app/folha/services/rescisao_txt.py:32` | R-14, `app/folha/tests/test_rescisao_txt.py:323` |
| C-12 | Informativo existente e aviso de indisponibilidade no agendado. `app/folha/services/rescisao_txt.py:68,107` | `app/folha/tests/test_rescisao_txt.py:349` |
| C-13 | Parâmetros opcionais, caminho padrão e retorno mensal preservados. `app/folha/export.py:804,874` | R-4, R-11 e guardas B1b, `app/folha/tests/test_rescisao_txt.py:160,277`, `app/folha/tests/test_lista_do_mensal.py:212` |
| C-14 | Identidade por colaborador e data do desligamento no resultado. `app/folha/services/rescisao_txt.py:54` | R-1, `app/folha/tests/test_rescisao_txt.py:116` |

## RED e mutantes a plantar

Na BASE, os novos testes dependem da porta individual ainda inexistente, importada em `app/folha/tests/test_rescisao_txt.py:17`. Os motivos específicos abaixo são a prova exigida após introduzir a porta. Execução efetiva dos RED e dos mutantes [nao verificado].

### R-1 — Fonte lavrada

Esperado 1,50 h, embora haja 13 h posteriores, fechamento mensal divergente, ajuste mensal e versão oráculo. `app/folha/tests/test_rescisao_txt.py:98`.

Mutante do recorte, em `app/folha/services/rescisao_txt.py:98`:

```python
# Antes
somas, sem_lavratura, sem_apuracao = soma_do_periodo([colaborador], inicio, fim)
# Depois
somas, sem_lavratura, sem_apuracao = soma_do_periodo([colaborador], inicio, competencia)
```

Mutante da fonte, em `app/folha/services/rescisao_txt.py:113`:

```python
# Antes
fech = SimpleNamespace(colaborador=colaborador, colaborador_id=colaborador.pk,
                       mes=competencia.month, ano=competencia.year, status='aberto', **parcelas)
# Depois
fech = colaborador.fechamentos.get(mes=competencia.month, ano=competencia.year)
```

Mutante do ajuste, inserir antes da projeção:

```python
ajuste = colaborador.dias_pagos.get(
    mes=competencia.month, ano=competencia.year, tipo='ajuste', versao='motor')
parcelas.update(horas_reflexo_dsr=ajuste.horas_reflexo_dsr,
                saldo_banco_horas=ajuste.saldo_banco_horas)
```

O R-1 confere também os campos entregues ao montador. `app/folha/tests/test_rescisao_txt.py:110`.

### R-2 — Cobertura

Esperada recusa com o dia faltante nas três fontes de exigibilidade. `app/folha/tests/test_rescisao_txt.py:118`.

```python
# Antes
for d in sorted(esperados - lavrados.keys()))
# Depois
for d in sorted(esperados - lavrados.keys()) if not lavrados)
```

Local do mutante `app/folha/services/rescisao_txt.py:96`.

### R-3 — Arredondamento

Esperado 0,04 h na 8069, com linhas mensal e individual iguais. `app/folha/tests/test_rescisao_txt.py:150`.

```python
# Antes
parcelas = {k: v if k in CAMPOS_GRADE else round(v, 2)
            for k, v in somas[colaborador.pk].items()}
# Depois
parcelas = dict(somas[colaborador.pk])
```

Local `app/folha/services/rescisao_txt.py:111`. A composição receberia as duas parcelas sem arredondamento prévio.

### R-4 — Faltas

Esperado registro de uma falta e `[cpf]`. O teste acrescenta o cenário em que ambas as datas pertencem à mesma competência, tornando a perda do recorte observável. `app/folha/tests/test_rescisao_txt.py:160`.

```python
# Antes
_datas = (datas_falta(fech.colaborador, empresa, mes, ano)
          if faltas_por_colaborador is None else faltas_por_colaborador.get(fech.colaborador_id, []))
# Depois
_datas = datas_falta(fech.colaborador, empresa, mes, ano)
```

Local `app/folha/export.py:866`.

Mutante adicional da perda do registro 11, em `app/folha/export.py:220`:

```python
# Antes
linhas.append('11' + d.strftime('%Y%m%d') + '1')
# Depois
pass
```

### R-5 — Dia sem ocorrência

Esperada cobertura da ausência exigível, com folga e dia fora do vínculo dispensados. `app/folha/tests/test_rescisao_txt.py:180`.

```python
# Antes
esperados = set().union(*mapas, faltas)
# Depois
esperados = {inicio + timedelta(days=i) for i in range((fim - inicio).days + 1)}
```

Local `app/folha/services/rescisao_txt.py:91`.

Mutante da falta indevida, em `app/folha/services/rescisao_txt.py:118`:

```python
# Antes
fechamentos=[fech], faltas_por_colaborador={colaborador.pk: faltas},
# Depois
fechamentos=[fech], faltas_por_colaborador={colaborador.pk: faltas + [fim]},
```

### R-6 — Parcial e final

Esperados 1,00 h na parcial e 3,00 h na final. `app/folha/tests/test_rescisao_txt.py:195`.

```python
# Antes
fim = ate_ontem(min(data_final, demissao), hoje=hoje)
# Depois
fim = min(data_final, demissao)
```

Local `app/folha/services/rescisao_txt.py:52`.

### R-7 — Virada da meia-noite

Esperado recuo às 3h e emissão de 1,00 h após o encerramento. `app/folha/tests/test_rescisao_txt.py:205`.

```python
# Antes
if em_curso:
# Depois
if False:
```

Local `app/folha/services/rescisao_txt.py:80`.

Mutante do corte civil, em `app/folha/services/rescisao_txt.py:73`:

```python
# Antes
turnos = turnos_do_colab(colaborador, inicio, fim, ate=agora)
# Depois
turnos = turnos_do_colab(colaborador, inicio, fim, ate=agora.replace(hour=0, minute=0))
```

### R-8 — Nenhum dia encerrado

Esperadas zero linhas e motivo específico. `app/folha/tests/test_rescisao_txt.py:226`.

```python
# Antes
recusas.append({'motivo': 'sem_dia_encerrado'})
# Depois
pass
```

Local `app/folha/services/rescisao_txt.py:86`.

### R-9 — Ramos mensais

Esperados isenção, supressão histórica, dobra pela cláusula e preservação do feriado classificado. `app/folha/tests/test_rescisao_txt.py:234`.

```python
# Antes
colaborador.empresa, competencia.month, competencia.year,
# Depois
colaborador.empresa, fim.month, fim.year,
```

Local `app/folha/services/rescisao_txt.py:116`.

Mutante adicional, na projeção de `app/folha/services/rescisao_txt.py:113`, substituir `colaborador=colaborador` por `colaborador=SimpleNamespace(codigo_dominio=codigo)`, perdendo a isenção do cadastro.

### R-10 — Folga, noturno e intrajornada

Esperadas quatro rubricas com 2,00 h, 3,00 h, 4,00 h e 0,50 h. `app/folha/tests/test_rescisao_txt.py:266`.

```python
# Antes
('hora_extra_diurna', float(fech.horas_extras_50)),
# Depois
('hora_extra_diurna', float(fech.horas_extras_50) + float(fech.horas_extras_50_noturna)),
```

Local `app/folha/export.py:455`. Variante soma `horas_folga_trabalhada` à HE50.

### R-11 — Validações

Esperadas recusas específicas de código, integração, rubrica e layout. `app/folha/tests/test_rescisao_txt.py:277`.

| Antes | Depois |
|---|---|
| `recusas.append({'motivo': 'sem_codigo_dominio'})` | `pass` |
| `recusas.append({'motivo': 'codigo_dominio_invalido'})` | `pass` |
| `recusas.append({'motivo': 'codigo_dominio_largo'})` | `pass` |

Locais `app/folha/services/rescisao_txt.py:62,64,66`.

```python
# Antes
diagnosticos.append({'motivo': 'rubrica_ausente', 'evento': evento})
# Depois
pass
```

Local `app/folha/export.py:862`. Repetir para a falta em `app/folha/export.py:873`.

```python
# Antes
diagnosticos.append({'motivo': 'sem_integracao', 'detalhe': str(exc)})
# Depois
raise
```

Local `app/folha/export.py:836`.

O teste também cobra a exceção original e a omissão padrão de rubrica no mensal. `app/folha/tests/test_rescisao_txt.py:288,300`.

### R-12 — Arquivo vazio

Esperada recusa `sem_evento_a_lancar`. `app/folha/tests/test_rescisao_txt.py:305`.

```python
# Antes
if not linhas and not recusas:
# Depois
if False:
```

Local `app/folha/services/rescisao_txt.py:122`.

### R-13 — HE de fora

Esperados 30 minutos em um único dia e eliminação da pendência pela recusa vigente. `app/folha/tests/test_rescisao_txt.py:309`.

```python
# Antes
fora = {
    date.fromisoformat(p['dia']): {'minutos': p['minutos_do_dia'], 'motivo': 'sem_decisao'}
    for p in pontas if (p['colab'], p['dia']) in pendentes
}
# Depois
fora = {}
for p in pontas:
    if (p['colab'], p['dia']) in pendentes:
        d = date.fromisoformat(p['dia'])
        fora[d] = {'minutos': fora.get(d, {}).get('minutos', 0) + p['minutos_do_dia'],
                   'motivo': 'sem_decisao'}
```

Local `app/folha/services/rescisao_txt.py:28`. Produziria 60 minutos para duas pontas.

Para plantar o pagamento da HE pendente, adicionar antes da projeção:

```python
parcelas['horas_extras_50'] += sum(
    d['minutos'] for d in resultado['he_de_fora'].values()) / 60
```

Local `app/folha/services/rescisao_txt.py:113`.

### R-14 — Autorização posterior

Esperada identificação temporal dos 30 minutos, retirada do informativo após novo carimbo e emissão de 0,50 h quando o dinheiro está lavrado. `app/folha/tests/test_rescisao_txt.py:323`.

```python
# Antes
if linha is None or decisao.atualizada_em > linha.lavrado_em:
# Depois
if linha is None:
```

Local `app/folha/services/rescisao_txt.py:36`. A variante `if True:` também deve cair na prova de retirada do informativo.

### R-15 — Somente leitura

Esperadas consultas de leitura, resultados repetíveis, linhas diárias intactas e zero exportações. `app/folha/tests/test_rescisao_txt.py:363`.

```python
# Antes
return resultado
# Depois
colaborador.save()
return resultado
```

Local `app/folha/services/rescisao_txt.py:125`.

### RED complementares

- Silêncios da lavratura. Trocar `recusas.append({'motivo': 'sem_apuracao'})` por `pass`. `app/folha/services/rescisao_txt.py:102`, `app/folha/tests/test_rescisao_txt.py:142`.
- Informativo do agendado. Trocar `if not esta_desligado(colaborador):` por `if False:`. `app/folha/services/rescisao_txt.py:68`, `app/folha/tests/test_rescisao_txt.py:349`.

## Guarda mensal e B1b

Mantidas as provas existentes de conteúdo literal, CRLF, hash, participantes com zero linhas e seleção pelos dois caminhos de geração. Os chamadores continuam usando os parâmetros anteriores. `app/folha/tests/test_lista_do_mensal.py:31,113,119,135,153,190,212,231,251`, `app/folha/views.py:311`, `app/folha/management/commands/regerar_txt_dominio.py:93`.

Mutante da guarda de bytes:

```python
# Antes
return ('\r\n'.join(linhas) + '\r\n') if linhas else ''
# Depois
return ('\n'.join(linhas) + '\n') if linhas else ''
```

Local `app/folha/export.py:567`. Teste que deve apanhá-lo em `app/folha/tests/test_lista_do_mensal.py:212`. Execução na BASE e depois [nao verificado].

## Testes vizinhos [nao verificado]

Nenhum teste vizinho foi modificado. As guardas examinadas permanecem no escopo de verificação. [nao verificado]

- Montagem e AST: `app/folha/tests/_inventario_c3_mutantes.py:259`, `app/folha/tests/test_pdf_export_conservacao.py:294`, `app/folha/tests/test_emissor_nao_multiplica.py:40`.
- Período e rubricas: `app/folha/tests/test_rescisao_periodo.py:35`, `app/folha/tests/test_export_59a.py:61`, `app/folha/tests/test_export_invariante_he.py:53`, `app/folha/tests/test_export_8069_antecipada.py:22`, `app/folha/tests/test_export_dsr_reflexo.py:32`, `app/folha/tests/test_isento_cargo_export.py:43`.
- Costuras e selos: `app/relatorios/tests/test_cartao_pela_celula.py:201`, `app/core/tests/test_selo_bolha_nao_importa.py:27`, `app/folha/tests/test_retrato_por_que_por_dia.py:1088`, `app/core/tests/test_medida_turno_do_par.py:528`, `app/ponto/tests/test_contract_no_batida_date.py:387`.

Resultado dessas guardas [nao verificado].

## Consultas antes e depois

| Caminho | Antes e depois |
|---|---|
| Montador mensal | Mesmas leituras de integração, rubricas, classificação, fechamentos e faltas quando chamados pelos parâmetros anteriores. `app/folha/export.py:831,866` |
| Montagem individual | Uma chamada de cada leitor de soma, linhas, grade e faltas, com os turnos reaproveitados pelo leitor de encerramento. `app/folha/services/rescisao_txt.py:73,89,98` |
| HE individual | Leitura das pontas, dos estados e das autorizações vigentes. `app/folha/services/rescisao_txt.py:22-34` |
| Listagens | Tetos existentes preservados nos respectivos testes. `app/folha/tests/test_rescisao.py:841`, `app/folha/tests/test_export_vigente.py:85`, `app/folha/tests/test_he_retem_so_o_colab.py:549`, `app/folha/tests/test_gestao_folha.py:347` |

O R-15 captura consultas das duas chamadas e exige somente leitura e ausência de crescimento na repetição. `app/folha/tests/test_rescisao_txt.py:363`. Contagem numérica antes e depois [nao verificado].

## Contagem de alteração

| Grupo | Entram | Saem | Total |
|---|---:|---:|---:|
| `app/folha/export.py:804` | 19 | 3 | 22 |
| `app/folha/services/rescisao_txt.py:1` | 125 | 0 | 125 |
| **Produção** | **144** | **3** | **147** |
| `app/folha/tests/test_rescisao_txt.py:1` | 381 | 0 | 381 |
| **Total** | **525** | **3** | **528** |

Dentro dos tetos de 180 linhas de produção, 420 de teste e 600 totais. [nao verificado]

## Achados e limites

- O carimbo `lavrado_em` também avança em alterações de grade e furo. Portanto, uma autorização anterior ao carimbo deixa de aparecer no informativo temporal, mas sua incorporação monetária continua [nao verificado]. O R-14 contém expressamente o caso de nova escrita somente da grade, ainda com zero HE lavrada. `app/ponto/services/dia_pago.py:596-615,738-750`, `app/folha/tests/test_rescisao_txt.py:334`.
- A leitura existente das pontas passa pelo espelho. Os valores monetários entregues ao montador vêm exclusivamente da soma lavrada. `app/ponto/services/he_pendente_lavrado.py:76`, `app/folha/services/rescisao_txt.py:23,98,111`.
- AST e `git diff --check` conferidos. Suíte, mutantes, consultas em execução e resultado em produção [nao verificado]. [nao verificado]

LEI-AKITA: juizes novos=0 padrao=Single Source of Truth

## 27/12 16:41 · sessao 31fda04e8c97 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | proximo: aval do Ronald para reduzir | onde: app/escala/escopo.py:69
DECISAO: do Ronald | mesma classe: sim | bloqueiam: B7, B8, B9, B10 | fila: nenhuma dos quatro | lei: CLAUDE.md:166-172,293 [nao verificado]; CLAUDE.md:29-30

## 1. Mesma classe? SIM

| Primeira leitura, x_4 | Segunda leitura, x_5 | Classe |
|---|---|---|
| B5 — “Ciclo calendário/entrega.” | B7 — “`no_key` abriu uma corrida de autorização.” | Concorrência entre escritores. `app/escala/views.py:684` |
| B6 — “Plano descumpre consultas fixas.” | B8 — “B6 permanece parcialmente aberto.” | Consultas crescentes por vínculo. `app/escala/views_plano_folgas.py:125` |
| B2 — “Folga de vínculo visível pode alcançar célula de vínculo invisível.” | B9 — “O lote passou a denunciar célula alheia em data inválida.” | Exposição de dado fora do recorte. `app/escala/views_plano_folgas.py:237-254` |
| B5 — “Ciclo calendário/entrega.” | B10 — “Inversão Empresa/vínculo permanece nas travas da fatia.” | Inversão da ordem das travas. `app/escala/escopo.py:51-56` |

O gatilho por contagem não dispararia, pois caiu de seis para quatro. O gatilho independente por classe dispara. `CLAUDE.md:216-227`

## 2. Quanto afeta?

A medida fornecida registra 745 ativos, 17 telas e **zero contas recortadas por posto com permissão na escala**. `x_7_medida.txt:2`

| Achado | Quem dispara | Código no ar × fatia |
|---|---|---|
| **B7** | Supervisor recortado editando, em concorrência com escritor autorizado. Zero supervisores nessa condição hoje. Contas amplas podem participar como segundo escritor. | A escrita sem recorte já existia. A corrida após a reconferência nasceu na fatia. `app/escala/views.py:684-690,764-776`, `app/escala/folgas.py:828-829` |
| **B8** | Qualquer conta autorizada a ler o Plano, inclusive DP, gerência, admin e supervisão ampla. | O N+1 já existia. A fatia reduziu as consultas diárias, mas deixou uma consulta por vínculo 6x1 sem folga semanal. `app/escala/views_plano_folgas.py:112-125`, `app/escala/models.py:1508-1517` |
| **B9** | Supervisor recortado enviando lote. Zero hoje. | A exposição sem recorte já existia. A diferença de resposta conforme a presença da célula invisível, antes de validar a vigência, nasceu na fatia. `app/escala/views_plano_folgas.py:237-254` |
| **B10** | Supervisor recortado editando calendário, em concorrência com DP ou outro escritor autorizado. Zero supervisores nessa condição hoje. | A inversão específica Empresa/vínculo nasceu com `travar_vinculos`. O serviço anterior já adquiria outras travas. `app/escala/escopo.py:51-56`, `app/colaboradores/services/vinculo.py:319-365`, `app/ponto/portas/celula.py:290-301` |

B10 pode interromper também o ato legítimo do DP quando houver um supervisor autorizado a editar. `app/escala/escopo.py:51-56`

O número de contas amplas com edição efetiva, vínculos 6x1 atingidos, ocorrências reais, tempos e minutos afetados [nao verificado].

## 3. Bloqueios pelo PRINCIPIO

| Achado | Destino | Regra |
|---|---|---|
| B7 | **Bloqueia** | Regressão introduzida pela volta, com possibilidade de alterar dado alheio em silêncio. `CLAUDE.md:166-168` |
| B8 | **Bloqueia** | Defeito preexistente, alcançável por porta de produção no caminho da fatia. `CLAUDE.md:167-169` |
| B9 | **Bloqueia** | Regressão de autorização introduzida pela volta. `CLAUDE.md:167-168` |
| B10 | **Bloqueia** | Regressão de concorrência introduzida pela fatia. `CLAUDE.md:167-168` |

B8 tem produtor no wizard de edição. A validação de folga obrigatória no 6x1 só vale na criação. `app/escala/services/cadastro_tipo.py:164-168,265-266`

O zero de supervisores reduz a urgência, mas a exceção expressa de produto exige proteção antes da concessão da tela. Os bloqueios continuam vigentes. `app/docs/CORTES.md:2375`, `CLAUDE.md:250-253`

Execução independente das reproduções concorrentes e medição de consultas [nao verificado].

## 4. Escrever ou só ler?

| Aval | Frase literal | Alcance |
|---|---|---|
| x_1 | “FATIA 1, a opcao (a) inteira, como esta na secao 4 do contrato” | Leitura e gravação recortadas, conforme contrato incorporado. `app/docs/CORTES.md:2386-2390` |
| x_2 | “Gravações revalidam todos os atingidos na confirmação, após a obtenção das travas.” | O contrato contempla gravação autorizada. x_2, seção 4. `app/docs/BACKLOG.md:2947` |
| x_3 | “Com a conta de gestao limitada o supervisor de posto so le a escala dos postos dele” e “A fatia 1 segue como esta.” | Somente leitura na fatia 2. Preserva o contrato da fatia 1. `app/docs/CORTES.md:2428` |

**Nenhum perfil `supervisor_posto` recebe automaticamente `editar_escalas` pelo cadastro padrão.** A semeadura contempla supervisão ampla, DP e TI. `app/colaboradores/mixins.py:355-393`

Uma concessão individual continua tecnicamente possível, pois o juiz lê as permissões efetivas do usuário. `app/colaboradores/mixins.py:322-332`

## 5. Decisão dentro do teto

### C — Continuar

Preservar a escrita limitada exigiria resolver conjuntamente as corridas de B7 e B10, além de B9 e B8. A primeira tentativa de ordenar as travas produziu B5 e a segunda produziu B7/B10. A viabilidade da cura integral em mais uma volta [nao verificado]. `app/escala/escopo.py:40-79`

### R — Reduzir por remoção

É a alternativa recomendada. Com a recusa de edição pelo juiz de ação existente, antes de qualquer consulta ao objeto ou trava, desaparecem B7, B9 e B10. Também desaparecem os contornos B1 e B4 da primeira leitura. `app/colaboradores/mixins.py:322-349`, `app/escala/escopo.py:35-79`

B8 permanece e exige cura pequena no próprio juiz, aproveitando as folgas já carregadas em lote. `app/escala/alimentacao.py:83-103`, `app/escala/models.py:1508-1517`

**Orçamento de remoção proposto**, contado estaticamente sobre os trechos da cópia e a restauração dos escritores de x_6.

| Arquivo | Linhas saem | Linhas entram |
|---|---:|---:|
| `app/escala/escopo.py:2-79` | 57 | 3 |
| `app/escala/views.py:8-776` | 55 | 12 |
| `app/escala/views_plano_folgas.py:21-238` | 25 | 18 |
| `app/escala/views_wizard.py:10-278` | 37 | 11 |
| `app/colaboradores/mixins.py:322-332` | 0 | 2 |
| **Total de produto estimado** | **174** | **46** |

Redução líquida estimada de **128 linhas**, antes da cura de B8 e da adequação dos REDs. Contagem do diff final [nao verificado].

A remoção inclui restaurar `_travar_correcao` original do código no ar para os escritores amplos, conforme x_6, preservando suas travas legítimas. `app/escala/views_plano_folgas.py:161,232`

A redução contraria a cláusula de gravações de x_2, incorporada integralmente por x_1 e preservada por x_3. Portanto, **depende de corte do Ronald**. `CLAUDE.md:29-30,194-196`

### D — Redesenhar

A remoção oferece uma saída existente, de menor tamanho e compatível com o caso de origem. Redesenho dispensável se Ronald aprovar R. `CLAUDE.md:270-272,277-282`

## 6. Pergunta ao Ronald

Ronald, hoje há zero supervisores de posto com permissão na escala. `x_7_medida.txt:2`  
**(C)** Manter a escrita recortada e gastar a última volta nas quatro curas, com custo final [nao verificado].  
**(R)** Liberar somente a leitura recortada e recusar toda edição, retirando aproximadamente 128 linhas líquidas e curando B8. `app/escala/escopo.py:35-79`  
DP, gerência, admin e supervisão ampla conservarão suas operações atuais, como exige o aval. `app/docs/CORTES.md:2396-2397`  
Recomendo **R**, que atende ao caso de origem com o mecanismo existente. `CLAUDE.md:270-272`  
Autoriza emendar a cláusula de gravações da fatia 1? `app/docs/BACKLOG.md:2947`, `CLAUDE.md:29-30`

---

Leitura exclusivamente estática. Identidade do hash por Git [nao verificado].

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

_7599 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
