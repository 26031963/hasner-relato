# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 21:13** · publicado em **01/01/2027 21:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 21:13 · sessao a464893ca0f2 · - · - · origem=Ronald (tmux)

O10-B-FILA, anexo 2846, corresponde a `app/docs/BACKLOG.md:2845`.

| Item | Saída | Prova |
|---|---|---|
| Guarda antes do atomic | FECHAR | Legado vulnerável; ato humano já confere sob trava. `app/ponto/portas/celula.py:744-781` |
| Predicado exportada repetido | FECHAR | Autoridade única existente; divergência não demonstrada. `app/folha/export.py:772-803` |
| Empresa da instância | FECHAR | Recálculo serializado relê empresa; agrupamento anterior conserva risco. `app/ponto/portas/celula.py:1629-1640` |
| Carta com data_fim | FECHAR | Usa data inicial; regra de intervalo [nao verificado]. `app/ponto/portas/celula.py:956-966` |
| L-052/L-113 | FECHAR | Referência documental incompleta, sem dano demonstrado. `app/docs/LEIS.md:95,160` |
| Concorrência e rollback | JA FAZ | Atomic, marca e rabo adiado; teste específico da marca [nao verificado]. `app/ponto/portas/celula.py:826-864,927-977` |
| Reversão sem marcar órfãs | FECHAR | Juiz e fila enxergam reescrita; dano [nao verificado]. `app/escala/services/regeneracao.py:177-195` |
| Renovar contexto sem lock | FECHAR | Risco permanece; perda em produção [nao verificado]. `app/chamados/models.py:2627-2641` |
| Seletor de ações | JA FAZ | Usa valores efetivamente gravados. `app/core/views.py:754-759` |
| Folga trabalhada | LISTA AO DP | 18 dias, 13 pessoas, encerrada em 24/12 após uma volta. `app/docs/BACKLOG.md:1170` |

Sondas encaminhadas ao agente principal. Nenhuma obra independente demonstrada. A O121 disciplina atos humanos, com teto de três voltas e autorização individual delimitada, `app/docs/CORTES.md:1225-1236`. Para permuta, a recusa em competência lavrada permanece expressa, `app/docs/CORTES.md:1925,1932`.

## 01/01 21:12 · sessao 78f30c55468e · - · - · origem=Ronald (tmux)

- 2843 C — **LISTA AO DP**. Os 16 lançamentos SOLO exigem o substituto informado pelo admin; nenhuma escrita automática. A porta existe e a tela de convocação também. `app/docs/PROMPTS.md:1907`, `app/ponto/views.py:3778`.
- 2843 convocação — **LISTA AO DP**. O juiz ainda pode suprimir um feriado convocado. Medida de 19/12: competência 11, 8 pessoas/13 dias; competência 12, 2/2. `app/ponto/precedencia.py:444-445`, `app/docs/BACKLOG.md:2234`. O posto fechado também conserva veto. `app/ponto/management/commands/detectar_ausencias.py:623-637`.
- 2844 — **FECHAR**. Registro arquivado, 19 dias gerados na competência 09, nenhum erro demonstrado para essa classe. `app/docs/BACKLOG.md:2843`.
- 2845 — **FECHAR**. Absorvida pela FERIADO-POR-POSTO. A porta propaga a marca aos vínculos pertinentes. `app/docs/BACKLOG.md:2844`, `app/colaboradores/services/feriado_do_posto.py:208-242,367-371`.
- 2847 — **JA FAZ** para ida e desfazer. **ESPERA PALAVRA** para o saldo da fatia 3. O aval da fatia 2 limitou a duas voltas e proibiu motor, migration e API do app. `app/docs/CORTES.md:1920-1932`. Pergunta: Autoriza a fatia 3 da O10-D?
- 2848 — **FECHAR**. A materialização de férias usa a mesma ordem de travas da permuta. Dois testes em conexões distintas registram os resultados esperados. `app/ponto/services/ausencia.py:1650`, `app/ponto/portas/celula.py:1086-1097`, `app/ponto/tests/test_o10d_troca_duas_conexoes.py:146-159`.

Consultas propostas e referências complementares enviadas ao agente principal. Nenhuma nova obra abre por estes itens. `CLAUDE.md:263-283`.

## 01/01 21:12 · sessao afffe512698f · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: mesma classe, foco ainda falha | proximo: B, separar o foco e subir cor e nome | onde: CLAUDE.md:167-168

**1. Mesma classe? SIM.**

- Primeira leitura: “Fechar diretamente a gaveta do posto pelo X [...] perde o foco”. `x_1_primeira_leitura.md:7`.
- Segunda leitura: “O ouvinte do posto não devolve o foco e o genérico ainda não tem painel para devolvê-lo”. `x_2_segunda_leitura.md:5`.
- A contagem caiu de três bloqueios para um, mas a classe permaneceu. Dispara o laço. `CLAUDE.md:222-226`.

**2. Antes e depois**

A cópia veio sem metadados Git. `git show HEAD~1` falhou. A base foi reconstituída pelo patch fornecido, cuja correspondência com HEAD~1 é [nao verificado].

- Antes, fechar diretamente o posto perdia o foco depois de usar um controle interno. O genérico só devolvia o foco quando encontrava uma ficha ou painel de ausência. `app/templates/core/_drawer_generico.html:107-112,215-218`.
- Antes, fechar a ficha ainda carregando também perdia o foco. O conteúdo anterior já tinha sido substituído por “Carregando...”. `app/templates/core/_drawer_generico.html:29,101-112`.
- Com a peça, o fechamento direto funciona. No fechamento da ficha ainda carregando, o contador chega a N+2 e nenhuma das duas rotinas devolve o foco. `app/templates/colaboradores/partials/_gaveta_posto_script.html:36,289`.
- Nos caminhos examinados, a peça melhora o fechamento direto e conserva o defeito anterior no fechamento antecipado da ficha. Outras regressões [nao verificado].

**3. Quanto afeta**

- Quem navega pelo teclado perde a posição na lista. Pode reencontrar o posto pela busca e pelo botão do nome. `app/templates/colaboradores/postos.html:44`, `app/templates/colaboradores/partials/_postos_tabela.html:17`.
- Impacto do foco sobre cálculo e gravação: zero pelo recorte do código. Quantidade de usuários atingidos [nao verificado]. `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- A cor tem impacto informado de 7 dias de 6 pessoas em janeiro e 78 dias de 47 pessoas em dezembro. `x_3_contrato.md:9`.
- Consulta proposta, sem executar: `awk '/ GET \/colaboradores\/postos\/[0-9]+\/painel\/ -> 200 /{n[$1]++} END{for(d in n) print d,n[d]}' /app/logs/access-{ui,core}.log*`
- Mede requisições por dia. Aberturas exatas são [nao verificado], pois a rota também atende atualizações internas. `app/gunicorn.conf.py:48-49,98`, `app/gunicorn.core.conf.py:90`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:190`.

**4. DECIDIDO PELA LEI: B | contestável**

- A não cabe. O princípio bloqueia também bug provado no caminho da fatia, e T-5 promete o retorno do foco. A dispensa especial do aval refere-se à gaveta da Ausência. `CLAUDE.md:167-168`, `x_3_contrato.md:46`, `app/docs/CORTES.md:4935-4936`.
- Encerrada a volta, cabe reduzir o escopo. O impacto limitado do foco reforça a redução. `CLAUDE.md:250-253,277-281`.
- C é desnecessária porque as curas são separáveis. O aval manda preservar a parte independente e emitir aviso. `app/docs/CORTES.md:4938`.
- Restaurar as três alterações de foco em `app/templates/colaboradores/partials/_gaveta_posto_script.html:28-32,269-275,289`.
- Retirar as novas verificações de foco em `app/colaboradores/tests/test_gaveta_da_ficha.py:92-100`, preservando a conferência anterior da linha 91.
- A cor e os dez escapes de nome são independentes dessas alterações. `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`, `app/templates/colaboradores/editar.html:234`, `app/colaboradores/tests/test_gaveta_da_ficha.py:105-116`.

**5. Prova que fica**

- Permanecem t1, t7 a t11 e t13. Saem t2 a t6 e t12, exclusivos da cura retirada. `x_6_placar.txt:8-21`.
- Os oito grupos `cura_*` são prova histórica aproveitável. O resultado na árvore reduzida é [nao verificado]. O aval exige nova prova, leitura e suíte nessa árvore. `app/docs/CORTES.md:4938`.

## 01/01 21:11 · sessao 84f6eac1809d · - · - · origem=Ronald (tmux)

- **2804 — JA FAZ**, exclui corretamente RC2 das mortes. O placar contabiliza RC2 como ALARME, porém ainda não inclui na lista A5, saldo registrado separadamente. `app/core/services/crons_quebrados.py:16,46`, `app/core/management/commands/pipeline_placar.py:78-82,133-149`, `app/docs/BACKLOG.md:2810`.
- **2805 — FECHAR**, há teste ORM que exige RC2 com pendência deixada pelo evento. O teste específico de encerrados permanece em dublê. `app/ponto/tests/test_varredura_cluster_evento.py:65-85`, `app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388-396`.
- **2806 — FECHAR**, rótulo ainda PONTO, deveria ESTRUTURA pela L-099. Dano do rótulo [nao medido]. `app/ponto/services/cluster_espurio.py:150,232`, `app/docs/LEIS.md:124`.
- **2809 — FECHAR**, o serviço relê sob trava, verifica a permanência no universo e grava trilha na mesma transação. Prova concorrente [nao verificado]. `app/ponto/services/cluster_espurio.py:273-304`.
- **2815 — FECHAR**, fragilidade de teste persiste, `assertIn` aceita 10 quando espera 1. Dano produtivo [nao medido]. A alteração de produção cruzaria o leitor do livro `vigiar_fio_morto.py`. `app/chamados/tests/test_selo_emissor_fio_mudo.py:245-274`, `app/chamados/management/commands/vigiar_fio_morto.py:77,209`.

Nenhuma abertura proposta, teto zero voltas pela ausência de dano medido. `CLAUDE.md:263-283`. Consultas e referências adicionais enviadas ao agente principal.

## 01/01 21:09 · sessao 87df84c9a5c8 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | onde: app/ponto/models.py:120 e bin/deploy.sh:295

1. **Separação.** O modelo e a migration conferem com x_1. As portas e o escritor ficaram em x_2. Identidade com a árvore aprovada por hash [nao verificado].
2. **Prova a quente.** Sim. O programa executa `django.setup()`, verifica os três módulos ausentes da memória e somente depois troca os arquivos. Os dois passos passam nas duas cascas (x_5:10-17, x_4:2-8).
3. **Convivência por uma semana.**
   - Censo: a classe não contém escritas e migrations ficam fora da varredura (app/ponto/models.py:120-138, app/core/censo_escritas.py:78-85).
   - Mapa: o teste exige que as portas declaradas existam. Modelo sem escritor declarado não o derruba (app/core/tests/test_censo_escritas.py:325-359).
   - Migration: 0084 depende da 0083. A proteção contra TRUNCATE é dispensada na régua (app/ponto/migrations/0084_livro_da_marcacao.py:5-12, app/config/settings/ci.py:41).
   - Sombra: nenhum campo novo casa com o padrão de colunas pessoais (bin/sombra_regras_pessoais.py:194-197, app/ponto/models.py:121-128).
   - Folha: a autoridade de apuração continua lendo `Batida` (app/ponto/turnos.py:3126-3158).
4. **Ordem.** Migração na linha 295, HUP na 338. A tabela é independente, sem chave estrangeira nem alteração de tabela existente (app/ponto/migrations/0084_livro_da_marcacao.py:14-46).
5. **Volta.** A batida continua funcionando mesmo se as portas nunca subirem. Seu escritor permanece independente do livro (app/ponto/registro_batida.py:171-230). Reversão executada [nao verificado].
6. **Processo aquecido.** Sim, desde que recarregado após o primeiro passo. O import tardio encontra `ToqueMarcacao` já carregado (app/ponto/utils_turno_orfao.py:46, app/ponto/models.py:120, x_4:4).
7. **Mensagem x_6.**
   - Dois passos e tabela protegida: verdade (app/ponto/migrations/0084_livro_da_marcacao.py:40-46).
   - Batida igual e risco da junção única: coerentes com a prova (x_4:2-8).
   - Caso de origem: confirmado para os imports (x_5:10-17).
   - LEI-AKITA: padrão cadastrado (app/docs/GLOSSARIO.md:11).

**Fila.**
- O RED `test_livro_da_marcacao.py` anunciado em x_6 não aparece nos dois patches fornecidos. Inclusão no próximo comboio [nao verificado].
- A contagem futura pode acusar falta de toques durante os dias entre os passos, pois usa a data da migration como início (app/ponto/livro_marcacao.py:65-79, anexo x_2).
- O deploy dispensa a confirmação dos workers quando não consegue listar seus PIDs (bin/deploy.sh:341). Recarga integral em produção [nao verificado].

Suíte completa, selos executados e banco de produção [nao verificado]. [nao verificado]

## 01/01 21:09 · sessao 20efb72dbd62 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: corrigir retorno do foco durante carregamento da ficha | onde: app/templates/core/_drawer_generico.html:29

**Bloqueio**

- Abra o posto, abra a ficha e feche pelo X antes de ela carregar. A abertura do posto vale N e o fechamento da ficha vale N+2. O ouvinte do posto não devolve o foco e o genérico ainda não tem painel para devolvê-lo. O mesmo acontece se a ficha falhar ao carregar. `app/templates/colaboradores/partials/_gaveta_posto_script.html:289`, `app/templates/core/_drawer_generico.html:29,62,101,109`.

**Conferência**

- A condição do contador funciona no fechamento direto do posto e na troca entre postos. Uma abertura posterior invalida o contador anterior. `app/templates/colaboradores/partials/_gaveta_posto_script.html:26-36,289`.
- Esc, fundo e X chamam `fecharDrawer()`. Os retornos explícitos usam `preventScroll`. Rolagem efetiva [nao verificado]. `app/templates/core/_drawer_generico.html:3,7,110,120`.
- A cor chega ao calendário do perfil, ficha, diagnóstico, relatório de furos e Espelho. `app/colaboradores/services/calendario.py:997`, `app/colaboradores/services/drawer.py:142`, `app/relatorios/furos.py:184`, `app/ponto/services/espelho.py:336`.
- Todas as cores não vazias do juiz têm seis dígitos hexadecimais. Os sufixos `66` e `1a` são válidos. O fallback laranja existe e o roxo das demais ausências foi preservado. `app/ponto/services/dia_decidido.py:46-59`, `app/templates/colaboradores/partials/_calendario_grade.html:110`, `app/templates/ponto/espelho.html:206`.
- `refazerTabela` preserva o botão, atualiza seu nome e substitui o selo sem duplicá-lo. Células sem botão seguem pela substituição integral. A linha vazia não tem `data-posto`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:266-275`, `app/templates/colaboradores/partials/_postos_tabela.html:37`.
- Na varredura, não encontrei outro nome, razão social ou título cru em comandos examinados. `escapejs` e `textContent` preservam o apóstrofo. Cobertura universal [nao verificado]. `app/templates/colaboradores/editar.html:234`, `app/templates/core/_dialogo.html:190,248`.
- Conferências antigas preservadas pelo patch. Nenhuma alteração de gravação ou consulta ao banco identificada. `x_1_peca.patch` (anexo), `app/colaboradores/tests/test_gaveta_da_ficha.py:91-100`.
- Os oito grupos de cura passaram, com uma prova pulada. Todos os 13 defeitos plantados foram pegos. `x_5_placar.txt:1-21` (anexo).
- Teto cumprido pelo dado fornecido, 25/25 de produto e 39/100 de testes. `x_7_construtor.md:17-18` (anexo). Numstat independente [nao verificado]. [nao verificado]

**Fila**

1. Gestão de campo abre sem linha e perde o retorno direto do foco. Fica na fila conforme o recorte dado. `app/templates/core/partials/_supervisores_script.html:469`.
2. Contraste insuficiente para texto pequeno. Cinza 2,56:1 e amarelo 2,94:1 sobre branco. O vermelho do Espelho fica em 4,12:1 sobre seu fundo. `app/ponto/services/dia_decidido.py:48-58`, `app/templates/ponto/espelho.html:206`.
3. O teste usa `aguardando`, estado que não existe nas escolhas atuais. Falta conferir a pendência real, cujo juiz pode dar amarelo no Espelho. `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:223`, `app/ponto/models.py:711-714`, `app/ponto/services/dia_decidido.py:475-481`.
4. Se o nome mudar durante a atualização, busca e ordenação podem conservar os atributos antigos. Defeito anterior à troca. `app/templates/colaboradores/partials/_gaveta_posto_script.html:269-275`, `app/static/js/hasner-table.js:194,238`.
5. Ampliar a conferência de apóstrofos para razão social, títulos e scripts. A expressão atual cobre um subconjunto dos comandos. `app/colaboradores/tests/test_gaveta_da_ficha.py:115`.

## 01/01 21:05 · sessao f77b0534648e · AEJ-GERADOR · leitura · origem=Code

RESUMO: livro pronto para receber o fiscal; confirmação do navegador sem decisão de NSR | proximo: fechar essa escolha e abrir P2A com RED | onde: app/ponto/livro_marcacao.py:25-48

## 1. JÁ FAZ?

- **Trava por chave:** existe `pg_advisory_xact_lock`, incluindo o schema na chave e funcionando mesmo sem registro anterior. Reaproveitar o desenho com aquisição sem bloqueio. app/core/services/carga_semanal.py:35-40.
- **Trava com prazo:** existe na exportação da folha, mas é de sessão e tem espera incompatível com a batida. app/folha/porta_export.py:960-1015.
- **Sequencial:** a matrícula calcula o maior número mais um, mas grava fora do `atomic` local. O contador de setores permite saltos. Nenhum serve diretamente ao NSR. app/colaboradores/models.py:429-441, app/colaboradores/services/contas_setores.py:113-149.
- **SHA-256:** existe cálculo isolado para PDF. Precedente de cadeia entre registros [nao verificado]. app/relatorios/pdf_base.py:151-178.
- **Imutabilidade:** copiar a proteção SQL e a ordem de reversão da migration do livro. app/ponto/migrations/0084_livro_da_marcacao.py:39-54.
- **Configuração por empresa:** vigência nula com leitor já existe na janela de HE e na rescisão. app/colaboradores/models.py:47,118-120, app/core/configuracao_efeito.py:225-229, app/folha/services/rescisao_veredito.py:56-57.

## 2. O ENCAIXE

As três portas chamam o livro antes das recusas de cadastro ou apuração. app/api/views_core.py:401, app/api/views.py:423, app/ponto/views.py:273-274.

**Proposta de construção**, fundamentada em x_2(2),(4),(5) [nao verificado].

- Dentro de `registra_toque`, consultar marco e CNPJ da empresa numa única consulta. Se a consulta falhar, preservar a escrita do livro.
- Marco nulo: manter a inserção atual, sem consulta fiscal, trava ou pendência.
- Marco ligado: identificar a linha efetivamente persistida. Executar o fiscal **depois do `atomic` do livro**, entre a inserção da linha 39 e o retorno da linha 40. app/ponto/livro_marcacao.py:25-40.
- Transação fiscal própria, com captura da falha depois do rollback. Sua falha deixa o livro preservado. `atomic` externo envolvendo as portas deve ser conferido na prova de concorrência [nao verificado].
- Incluir toda a duração fiscal no tempo que o livro devolve para compensação da hora da batida. app/api/views_core.py:508, app/api/views.py:530, app/ponto/services/triagem_batida.py:645.

`ignore_conflicts=True` não entrega a identidade necessária. As chaves atuais distinguem três casos. app/ponto/models.py:131-136.

| Entrada | Recuperação proposta |
|---|---|
| Hora interpretável | Buscar por colaborador, tipo e `hora_lida`. |
| Hora ilegível, texto presente | Buscar por colaborador, tipo e `hora_aparelho` limitado a 64 posições. |
| Hora vazia | Com marco ligado, usar inserção que devolva a PK. Cada chegada tem linha própria. |

O fiscal busca o registro pelo ID recuperado e devolve internamente o NSR existente. Conferir empresa e conteúdo persistido antes de considerar reenvio. A identidade definitiva entre tentativas depende da parte 3. app/ponto/tests/test_livro_da_marcacao.py:131-150; x_1, P2-11 e P3-4 [nao verificado].

## 3. PEDIDO E CONFIRMAÇÃO

**Ninguém fecha expressamente a escolha.** P2-4 e P2-11 mandam numerar a marcação antes do julgamento. O aval x_3(3) delega a decisão à parte 2 e proíbe formar pares. x_2(2) não distingue as confirmações [nao verificado].

O navegador grava cada confirmação com `nav_conf` e hora de aparelho vazia. A pergunta de confirmação pode ser devolvida antes da gravação da batida. app/ponto/livro_marcacao.py:43-48, app/ponto/views.py:340-354.

No caso de pedido às 18h50 e confirmações às 18h51 e 18h53, descrito em x_3 [nao verificado].

- Numerar tudo: três registros tipo 7 no AFD.
- Numerar somente o pedido: um registro tipo 7 às 18h50.
- Numerar somente confirmações: dois registros tipo 7 e perda fiscal dos pedidos sem confirmação.

Escolher apenas a primeira confirmação exigiria reconhecer sua relação com o pedido, operação proibida por x_3(3). Minha proposta é numerar todas as linhas, sujeita à resposta da pergunta 1 [nao verificado].

## 4. A TABELA

`RegistroFiscal` em `app/ponto/models.py`, junto de `ToqueMarcacao`, com migration 0085. O arquivo é `models.py` comum, permitido ao construtor Codex. app/ponto/models.py:120-138, CLAUDE.md:329-333.

Campos propostos, conforme P2-7 a P2-9 [nao verificado].

| Campo | Tipo no banco | Representação fiscal |
|---|---|---|
| `id` | BigAutoField | Identidade interna |
| `toque_id` | BigInteger, único | Referência à linha do livro |
| `empresa_id` | BigInteger | Empresa histórica |
| `cnpj` | Char(14) | Estabelecimento |
| `nsr` | PositiveInteger | 9 posições, de 1 a 999999999 |
| `tipo` | Char(1) | `7` nesta fatia |
| `marcacao` | DateTime | 24 posições |
| `cpf` | Char(11) | 12 posições após prefixar zero |
| `gravacao` | DateTime | 24 posições |
| `coletor` | Char(2) | `01` ou `02` |
| `conexao` | Char(1) | `0` provisório |
| `codigo_anterior` | Char(64), admite vazio | Antecessor |
| `codigo` | Char(64) | SHA-256 hexadecimal |

- Unicidade de `(cnpj, nsr)` e de `toque_id`. Preparar a mesma sequência para os outros tipos da P2B. Sem nome nesta fatia. P2-1, P2-2, x_2(6) [nao verificado].
- CNPJ normalizado para 14 dígitos. Duas empresas com o mesmo CNPJ normalizado, no mesmo schema, compartilham sequência. Sem CNPJ válido, registrar falha fiscal e preservar toque e batida. app/core/identifiers.py:46-62, app/colaboradores/models.py:43,173-176.
- O cadastro possui unicidade textual. Ocorrência de duplicidade normalizada, inclusive entre schemas, [nao verificado].
- Gatilhos recusam UPDATE, DELETE e TRUNCATE em produção. Reversão remove gatilhos, função e tabela. app/ponto/migrations/0084_livro_da_marcacao.py:39-54.
- Máscara: admitir UPDATE exclusivamente dos campos pessoais no banco `sombra`, com marcador local à transação da máscara e conferência do destino. A casa já confere banco configurado e conectado. bin/sombra_mascara.py:32-67. Implementação proposta [nao verificado].
- A troca do CPF altera os bytes do SHA. Provar a cadeia com registros sintéticos criados depois da máscara. P2-7 [nao verificado].

## 5. A TRAVA

Proposta baseada na trava existente em app/core/services/carga_semanal.py:35-40 [nao verificado].

1. Abrir transação fiscal e tentar `pg_try_advisory_xact_lock` por schema e CNPJ normalizado.
2. Sob a trava, conferir NSR existente, ler último NSR e último código tipo 7, calcular e inserir.
3. Confirmar a transação. A trava termina junto. Em rollback, nenhum NSR é consumido.
4. Usar tentativas curtas dentro do orçamento restante de 20 ms, incluindo o livro, com limites locais para os comandos SQL. Espera bloqueante pela trava: zero.
5. Prazo esgotado, registrar falha sanitizada e seguir com a batida. Uma tentativa única poderia perder o segundo toque simultâneo.

A trava no PostgreSQL vale entre trabalhadores do gunicorn. CNPJs distintos têm chaves distintas. Tempo efetivo, inclusive confirmação da transação, [nao verificado].

O anexo x_6 informa 566 pessoas, pico de 4 toques/s, 913 toques refeitos, p95 de 2,89 ms e pior de 15,63 ms. Nenhum acima de 20 ms. Medida fiscal adicional [nao verificado]. Repetir essa carga inteira concentrada num CNPJ, conforme x_2(5). Mais de 5% acima de 20 ms gera AVISO.

## 6. O CÓDIGO

`hora_lida` é a hora interpretada da marcação. `chegada` é a hora do servidor imediatamente anterior à escrita do livro. O texto original fica em `hora_aparelho`. app/ponto/livro_marcacao.py:27-36.

Para o fiscal, proponho usar a hora interpretada quando confiável e `chegada` quando ausente, ilegível ou futura. A hora da gravação fiscal é capturada na inserção fiscal. A regra atual das 48 horas da apuração permanece na sua porta. app/api/hora_do_aparelho.py:98-153; x_2(1),(7) [nao verificado].

Função pura proposta em `app/ponto/services/hash_afd.py`, após validação das entradas, conforme P2-7 a P2-9 [nao verificado].

```python
def codigo_afd(nsr, marcacao, cpf, gravacao, coletor, conexao, anterior):
    def hora(dt):
        return dt.astimezone(ZoneInfo("America/Sao_Paulo")).strftime(
            "%Y-%m-%dT%H:%M:00%z"
        )
    texto = (
        f"{nsr:09d}7{hora(marcacao)}0{cpf}"
        f"{hora(gravacao)}{coletor}{conexao}{anterior}"
    )
    return sha256(texto.encode("iso-8859-1")).hexdigest()
```

- São 73 bytes sem antecessor e 137 com antecessor. Hexadecimal minúsculo. Representação provisória autorizada por x_2(7) [nao verificado].
- CPF ausente, inválido ou reservado para sistema: proposta de falha fiscal sem NSR, sem inventar valor. O validador atual aceita um placeholder que o fiscal precisa rejeitar. app/colaboradores/models.py:7-37.
- Nunca imprimir exceção original do fiscal. O normalizador pode incluir CPF no erro e `engolir` imprime causa e traceback. app/core/identifiers.py:24-42, app/core/observ.py:73-92.
- Coletor deriva do canal já gravado. app/ponto/registro_batida.py:83-91. Conexão `0` e fuso de São Paulo são provisórios por x_2(7).

## 7. O MARCO ZERO

Proposta: `Empresa.marco_zero_fiscal = DateField(null=True, blank=True, editable=False)`. Converter o dia para meia-noite em São Paulo e comparar o instante original, antes de arredondar para o leiaute. Toque anterior recebido depois continua sem NSR. P2-18, x_2(1),(4) [nao verificado].

- `editable=False` retira o campo do formulário automático do admin. app/colaboradores/admin.py:20-44, app/core/tests/test_contract_configuracao_nao_mente.py:70-97.
- O formulário próprio recebe campos explicitamente. app/colaboradores/views.py:588-662.
- Proteger também criação e atualização genéricas de empresa, que aceitam `**campos`. app/colaboradores/services/estrutura.py:81-105.
- Comandos conhecidos de normalização e janela de HE recebem campos específicos. app/colaboradores/management/commands/normalizar_identificadores.py:110-112, app/ponto/management/commands/aplicar_janela_he_total.py:41-58. Outros instrumentos genéricos [nao verificado].
- Ativação real, responsável, registro inicial e trava contra retroatividade pertencem à P2B. Nesta fatia, preencher exclusivamente em teste e ensaio. x_2(2),(4), P2-16 a P2-18 [nao verificado]. [nao verificado]

## 8. CENSO

| Local | Efeito da P2A |
|---|---|
| app/ponto/livro_marcacao.py:25,39,64-97 | Escritor único e leitor informativo. Chamador produtivo do leitor [nao verificado]. |
| app/core/portas.py:40-43,109-115 | Declarar entidade fiscal e escritor. |
| app/core/tests/test_selo_mapa_contrato.py:41-49 | Declarar contrato do módulo fiscal. |
| app/docs/MAPA.md:1-4,13-22 | Conferir regeneração pelo selo de diagrama. |
| app/core/tests/test_medida_turno_do_par.py:421,647-653 | CLASSIFICAR: conferir novo uso de hora/data. |
| app/ponto/tests/test_livro_da_marcacao.py:303-315 | Teto atual de três consultas. Ajustar somente pelo adicional autorizado. |
| app/ponto/tests/test_selo_chokepoint_escrita.py:385,400,413 | Testa escritor da batida diretamente. Manter seus tetos. |
| bin/sombra_regras_pessoais.py:190-197 | CPF fiscal entra no inventário obrigatório. |
| bin/sombra_selo_pessoal.py:23-54 | Conferir cobertura e transformação da máscara. |
| bin/sombra.sh:204-207,391-426 | Fluxo de máscara, selo e inventário do banco. |
| bin/sombra_incremental.sh:33-37 | Lista própria de tabelas. Conferir cópia fiscal sem sobrescrever histórico. |
| scripts/drill_restore.sh:48 | TRUNCATE geral já incompatível com o livro. |

Voltas de migrations que exigem conferência: `test_contas_setores_migration.py:14-25`, `test_contas_setores_catalogo.py:398-409`, `test_contas_setores_escritor.py:984-988`, `test_uniformes_pessoa.py:274-284`, todos em `app/colaboradores/tests/`, e `app/chamados/tests/test_origem_mensagem_dp.py:31-52`. O teste de uniformes restaura uma migration fixa anterior ao marco novo.

## 9. OS CASOS ANTES DO CÓDIGO

Casos do contrato renumerados para P2A, começando com NSR 1 conforme o aval. Provas e defeitos propostos [nao verificado].

| Nº | Entrada e resultado esperado | Concorrência real e defeito plantado |
|---|---|---|
| 1 | Dois postos, mesmo CNPJ → 1 e 2 | Duas conexões simultâneas. Retirar trava. |
| 2 | Outro CNPJ → 1 próprio | Bater enquanto o primeiro está travado. Usar chave global. |
| 3 | Reenvio do 2 → permanece 2 | Dois envios idênticos simultâneos. Ignorar toque existente. |
| 4 | Novo E segundos depois → 3 | Enviar instantes distintos em paralelo. Deduplicar pela janela da apuração. |
| 5 | S colado, recusado → 4 | E e S em conexões distintas, ordem controlada. Numerar após julgamento. |
| 6 | Pessoa em férias → 5 | Disputar sequência com toque normal. Pular pessoa em férias. |
| 7 | Falha fiscal → próximo NSR 6 | Falhar depois do INSERT, antes do commit, com outro toque concorrente. Consumir número fora da transação. | [nao verificado]
| 8 | Toque anterior ao marco → sem NSR | Envio atrasado simultâneo a toque posterior. Comparar pela chegada. |
| 9 | Origem do aval: duas pessoas, dois postos, mesmo segundo | Números consecutivos, cadeia verificável e batidas iguais. Trocar campo do hash ou omitir antecessor. |

Usar `TransactionTestCase`, threads, conexões PostgreSQL independentes e barreiras. A casa já prova concorrência distinguindo PIDs das sessões. app/ponto/tests/test_f4e_ordem_batida.py:110-138,332-352.

Acrescentar RED de UPDATE/DELETE/TRUNCATE; CPF inválido e sigilo; marco desligado nas três portas; latência sob contenção; vetores SHA calculados independentemente. Precedentes de falha, imutabilidade e comparação de resposta em app/ponto/tests/test_livro_da_marcacao.py:242-315. Execução [nao verificado].

## 10. O TAMANHO

Estimativa de linhas novas ou alteradas por arquivo [nao verificado].

| Produto | Linhas |
|---|---:|
| ponto/models.py | 35 |
| ponto/migrations/0085_* | 82 |
| colaboradores/models.py | 4 |
| colaboradores/migrations/0068_* | 15 |
| colaboradores/services/estrutura.py | 6 |
| ponto/livro_marcacao.py | 43 |
| ponto/services/livro_fiscal.py | 108 |
| ponto/services/hash_afd.py | 35 |
| core/portas.py | 8 |
| docs/MAPA.md | 8 |
| **Total** | **344/350** |

| Teste | Linhas | [nao verificado]
|---|---:|
| test_livro_fiscal.py | 90 |
| test_hash_afd.py | 56 |
| test_livro_concorrencia.py | 130 |
| test_livro_fiscal_portas.py | 112 |
| test_marco_fiscal.py | 40 |
| test_livro_da_marcacao.py | 6 |
| Cinco testes de migrations antigas, até 3 cada | 15 | [nao verificado]
| test_medida_turno_do_par.py | 6 |
| **Total** | **455/460** |

Duas migrations ordinárias são necessárias porque o marco foi antecipado para a P2A pelo x_2(2). Máscara e selo pessoal ficam fora do teto por x_2(6). Se estourar, consolidar fixtures e parametrizar os casos das portas. Preservar os RED e mutantes obrigatórios [nao verificado].

## 11. PERGUNTAS QUE FALTAM

1. **Confirmação do navegador.** Toda linha recebe NSR, incluído no teto, ou somente o pedido, cerca de mais 3/15 linhas de produto/teste? x_3(3) [nao verificado]. [nao verificado]
2. **CPF de trabalhador inválido.** Falha fiscal sem NSR até saneamento, incluída no teto, ou representação excepcional expressamente autorizada pelo Ministério, estimativa de 15/35 linhas? P2-7, x_2(6) [nao verificado].
3. **Pergunta pronta ao Ministério:** “O SHA-256 deve usar ISO-8859-1, concatenação sem separadores, hexadecimal minúsculo, segundos iguais a 00 e o código da última marcação tipo 7, inclusive quando houver registros de outros tipos entre elas?” Manter a proposta atual custa zero adicional. Adequar à resposta, estimativa de 10/25 linhas. x_2(7), P2-8 e P2-9 [nao verificado].

O rito exige RED, volta intermediária, mutantes, verificador, suíte e opus final com APROVA-DIFF. CLAUDE.md:23-25,151-154,175-178, .claude/skills/codex-e-agentes/SKILL.md:28-32.

**Leitura encerrada.** Nenhum arquivo criado, editado ou apagado. Hash independente da cópia, estado em produção e testes da P2A [nao verificado]. [nao verificado]

## 01/01 21:04 · sessao 6ae1ceca2196 · O280 · verificador · origem=Code

TRIAGEM: bloqueia 1 | onde: app/ponto/calculador/cadastro.py:69

**1. Fato.** Os dois casos são possíveis pelas portas existentes. A folga deliberada perde 24 minutos de reflexo. A restauração do feriado deve continuar fora dos repousos. `app/ponto/portas/celula.py:799-808,1465-1469`, `app/ponto/calculador/ajustes_semanais.py:151-154`.

A célula guarda a mesma origem nos dois casos. A trilha de auditoria guarda motivo, estado anterior e identificador da permuta, permitindo investigar a distinção. `app/ponto/portas/celula.py:816-819,1387,1470-1474`.

**2. Tamanho.** A contagem responde à incidência atual: zero folgas editadas, com controle positivo de 25 células editadas, todas de trabalho. `x_5_contagem.txt:3-24`. Execução independente da sonda [nao verificado].

**3. Lei.** O resultado desta fatia é calculado em memória e publicado pelo comando de comparação, sem gravação de pagamento ou alteração de competência. `app/ponto/calculador/ajustes_semanais.py:160-161`, `app/ponto/management/commands/diff_calculador.py:116-117`.

MENOS-E-MAIS e LACO-MEDE-IMPACTO sustentam a redução de escopo, respeitados os bloqueios vigentes. `CLAUDE.md:179-184,250-253`.

O PRINCIPIO também manda segurar bug provado no caminho da fatia e entrega obrigatória descumprida. D-4 permanece parcialmente descumprido, com produtor pelas portas existentes. `CLAUDE.md:166-171`, `app/ponto/calculador/cadastro.py:69`.

O x_9 registra corretamente os dois casos. Dispensa expressa do cumprimento de D-4 [nao verificado].

**4. Fila.** Os seis primeiros pontos podem permanecer na fila. `app/ponto/tests/test_v3_ajustes_semanais.py:50-54,195-213`, `app/ponto/tests/test_s5b_porta_unica.py:703-706`, `app/ponto/calculador/ajustes_semanais.py:24,137`.

O sétimo envolve D-12. O x_7 fornecido retira as comparações apontadas e encaminha os minutos retidos à exclusão semanal. `app/ponto/calculador/ajustes_semanais.py:31-40,94-105,119,141,144`. Aplicação conjunta e execução dos testes [nao verificado].

## 01/01 21:04 · sessao 4c5e343e507d · ENTRADA-LOTE65-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/management/commands/aplicar_col900.py:79

**ENTRADA-LOTE65-0101 — 01/01/2027**

O BACKLOG da cópia está em `app/docs/BACKLOG.md`, uma linha antes das referências do anexo. Confirmação independente do hash e dos logs originais [nao verificado].

**Regra comum:** teto de zero novas voltas para os itens abaixo. Exportada, motor v2, alteração de escala, vínculo e migration exigem `!`. Caso sem dano comprovado segue a saída existente. `CLAUDE.md:193-196,255-283`, `app/docs/CORTES.md:1208`.

### Consultas propostas, nenhuma executada

Convenções Django ORM: `P=PerguntaDisputa`, `DP=DecisaoPergunta`, `C=CelulaDia`, `E=EscalaColaborador`, `Co=Colaborador`, `L=LogAuditoria`. Campos conferidos em `app/chamados/models.py:3037-3077,4345,4850`, `app/escala/models.py:1131,1978-1999`, `app/core/models.py:349-370`.
`R(S)` conta, para cada competência 12/2026 e 01/2027, pessoas distintas e pares distintos `(colaborador_id,dia)` de `S`, usando `competencia_de(dia, empresa)` de `app/ponto/services/passivo_s84.py:38`. `agora=timezone.now()`, `hoje=timezone.localdate(agora)`. Janeiro ainda incompleto. Resultados atuais [nao verificado].

**2781 — ABSOLVIDA-PELA-FOLGA**
- (0–1,A) Fechada em 23/12. #51407, turno 28/10, pergunta em 29/10, absolvida indevidamente. Horário [nao verificado]. Hoje o emissor consulta o turno e o rechaveamento preserva a identidade. `app/docs/BACKLOG.md:2780`, `app/chamados/services/disputa_emissao.py:277-299`, `app/chamados/services/fio.py:1663-1736`.
- (2–6) Dezembro 2 pessoas/2 dias na peneira de 19/12. Em 23/12, fonte com zero erro comprovado, passivo de 71 perguntas/54 pessoas já distribuído. FECHAR. Corte de 17/11 destina entregue ao DP e aberta ao admin, vigente sem prazo declarado. Escrita nas exportadas exige `!`. Nenhum arquivo guardado precisa mudar. `app/docs/BACKLOG.md:2780`, `app/docs/CORTES.md:955`, `app/docs/LEIS.md:127`.
- (B) `P.objects.filter(motivo='orfao_14h',via_resolucao='celula_absolveu',conversa=False,respondida_em__isnull=True,resposta_colab='',data_evento__isnull=False)`. Para cada `p`, chamar `_fonte_viva(p,p.colaborador,turnos_do_colab(p.colaborador,p.data_evento-timedelta(days=2),p.data_evento+timedelta(days=1)))`. Se retornar `(batida,t)`, incluir `(p.colaborador_id,t.data_turno)` em `R`. Ambíguas e fatos históricos sem testemunha [nao verificado]. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95-127`.

**2782 — LOTE-VALIDAR-REGRESSAO-0311**
- (0–1,A) Arquivada em 18/12. Em 11/11 às 09:20, 59/59 recusas repetidas. O clique continua síncrono, mas a investigação encontrou custo unitário estável. Regressão atual [nao verificado]. `app/docs/BACKLOG.md:2781`, `app/docs/RELATO-ARQUIVO.md:46810`, `app/chamados/views_cobrar.py:492-501`.
- (2–6) Histórico de 8 cliques entre 40–123 segundos, sem 5xx. Pessoas/dias [nao medido]. A prévia já classifica referências. FECHAR, sem cruzamento de escrita com obra guardada comprovado, sem `!` necessário. `app/docs/RELATO-ARQUIVO.md:46776`, `app/chamados/services/validacao.py:1583-1613`.
- (B) Para cada período, `Counter(r['ref'] for v in L.objects.filter(acao='validou_lote_tela',modelo='PerguntaDisputa',criado_em__date__range=(inicio,fim)).values_list('valor_depois',flat=True) for r in (v or {}).get('recusados',[]))`. Buscar `P.objects.filter(pk__in=[k for k,n in counter.items() if n>1])`, aplicar `R` aos respectivos dias do fato. Duração e IDs das aceitas não constam dessa auditoria. `app/chamados/views_cobrar.py:476-481`.

**2785 — BO-0611-07-E4B-COBRE**
- (0–1,A) E4b não cobriu o caso col836 de 14/10. No reteste de 06/11, uma pergunta validada/carimbada não aceitava nova validação. Hora [nao verificado]. Hoje existe reparador próprio de pergunta validada sem plantio. Cobertura individual [nao verificado]. `app/docs/RELATO-ARQUIVO.md:46989,47532`, `app/chamados/services/vigia_carimbo.py:65-128`, `app/chamados/services/passivo_validado.py:584-650`.
- (2–6) Incidência atual [nao medido]. Residual pertence à O261 e cruza o juiz consumido pelo livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:196`. E4b pousada, exportadas aguardam DIFF e `!`. `app/docs/BACKLOG.md:2645,2784`, `app/docs/LEIS.md:144,147`.
- (B) `R({(p.colaborador_id,p.data_evento) for p,classe,slot in vigia_carimbo.classificar(com_slot=True) if p.materializada_em and p.data_evento and classe in vigia_carimbo.CLASSES_SEM_GRAVACAO})`. Separar por classe e cruzar com `censo_alcance(competencia=(mes,ano),agora=agora)['alcance_dias']`, rota `sem_porta`, sem desconhecimento. Equivalência integral com o BO 07 [nao verificado]. `app/chamados/services/vigia_fio.py:526-550`.

**2793 — MODO-COMUM-PASSADO-SEM-TURNO**
- (0–1,A) Pousada em 09/11. Fixture de 04/08 às 18h UTC: uma pauta fechada, zero novas ao rejulgar 03–04/08, como manda a regra. Dia posterior ao fechamento pode gerar nova pendência. `app/chamados/tests/test_e4a_pauta_cadastro_contador.py:25-26,81-87`, `app/chamados/services/fabrica_da_celula.py:351-371`.
- (2–6) Contador registrado em zero na emp2 em 09/11. Atual [nao medido]. JA FAZ. Cruza PIRAMIDE em `app/core/juizes.py:318` e livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:254`. Teto zero, sem `!`. `app/docs/BACKLOG.md:2634,2792`, `app/docs/CORTES.md:872`.
- (B) Definir `T` como células de `C.objects.filter(data__lt=hoje,colaborador__situacao='ativo')` sem `dia_nunca_bateu_sem_adesao(c)`, sem `dia_sem_trabalho(c)` e com `vencidos_no_instante(c.colaborador,c,hoje,agora) is None`. `R({(c.colaborador_id,c.data) for c in T if not pauta_cadastro_existente(c.colaborador_id,c.data)})`. `app/chamados/services/fabrica_da_celula.py:35-49,185-207,351-371`.

**2794 — E4A1-C6-X-PASSADO-SEM-TURNO**
- (0–1,A) Retorno antecipado permanece. Exemplo sintético em 22/12 às 09h: dia 21/12 sem turno, célula `furo`, uma pergunta antiga carimbada, C6 viva e zero descarimbos pela fábrica. A ressalva pede tratar o carimbo pelo CONTRACT. `app/chamados/services/fabrica_da_celula.py:203-211`, `app/chamados/juizes.py:1677-1680`, `app/docs/BACKLOG.md:2793`.
- (2–6) Medida de 09/11 21:53: zero na classe. CONTRACT pousado em 29/11. FECHAR por falta de incidência comprovada. Se voltar, pertence ao juiz do fio, compartilhado pelo livro dos toques. Exportadas seguem DP, abertas admin. `app/docs/BACKLOG.md:850,2793`, `app/docs/CORTES.md:955`.
- (B) Para cada `c` de `T`, selecionar `P.objects.filter(q_carimbo_desfazivel(so_disputa_aberta=True),disputa__colaborador_id=c.colaborador_id,data_evento=c.data,conversa=False)`. Incluir o par em `R` quando `pergunta_viva(p,hoje=hoje,agora=agora)` for verdadeira. Estratificar por `competencia_do_dia_entregue`. `app/chamados/services/relavra_via.py:171-185`, `app/chamados/services/vigia_fio.py:807-855`.

**2800 — REVERTER-VOLTA-TRILHA-NA-PORTA**
- (0–1,A) Fechada sem obra. Defeito permanece: numa VOLTA hipotética em 22/12 às 10h, uma reversão autorizada registra DNA e `revertida=True`, faltando `apesar_da_lavra` e a frase presente na IDA. `app/ponto/portas/celula.py:469-483,1605-1610`.
- (2–6) Zero voltas na sombra de 13/12. FECHAR, reabre no primeiro uso comprovado. Código de trilha pode ser isolado, alteração efetiva de escala/exportada exige `!`. `app/docs/BACKLOG.md:2799`, `app/docs/LEIS.md:65,127`.
- (B) `R({(E.objects.get(pk=l.objeto_id).colaborador_id,date.fromisoformat(l.descricao.split()[1])) for l in L.objects.filter(acao='regenerar_celulas_vinculo',modelo='EscalaColaborador',valor_depois__revertida=True,descricao__startswith='celula ') if 'apesar_da_lavra' not in l.valor_depois})`. Vínculos apagados e override efetivo [nao verificado]. `app/ponto/portas/celula.py:1605-1610`.

**2801 — REVERTER-IDA-TRILHA-FRACA**
- (0–1,A) Aberta e defeito presente. Exemplo hipotético em 22/12 às 10h, ato sobre um dia lavrado: o motivo abre a guarda automaticamente, sem os dois hashes por ato, e ainda imprime ordem de relavrar. O certo é autorização explícita, prova antes/depois e um processamento pela porta. `app/ponto/management/commands/aplicar_col900.py:234-255`, `app/ponto/portas/celula.py:1489-1525`.
- (2–6) [nao medido]. FECHAR por ausência de dano comprovado. A reabertura de lavra ou escrita exportada exige `!`. Possível cruzamento com O280 no domínio da regeneração, alteração de arquivo guardado [nao verificado]. `app/docs/BACKLOG.md:2800,3597`, `app/docs/LEIS.md:127`.
- (B) `R({(E.objects.get(pk=l.objeto_id).colaborador_id,date.fromisoformat(l.valor_depois['desde'])) for l in L.objects.filter(acao='regenerar_celulas_vinculo',modelo='EscalaColaborador',ator='sistema:aplicar_col900',descricao__contains='pela correcao do DIA') if l.valor_depois.get('apesar_da_lavra') and l.valor_depois['desde']==l.valor_depois['ate']})`. `app/ponto/portas/celula.py:477-483,1524`.

**2802 — REVERTER-ANTES-LOG-ANTES-DO-JSON**
- (0–1,A) Aberta. Exemplo hipotético em 22/12 às 10h: falha de gravação do JSON para um dia deixa um registro ANTES apontando arquivo inexistente. Correto: zero referências falsas. O teste existente comprova parada antes da porta. `app/ponto/management/commands/aplicar_col900.py:79-90`, `app/ponto/tests/test_reverter_exportada_sem_banco.py:248-260`.
- (2–6) [nao medido]. FECHAR. Nenhuma escrita em motor, escala, vínculo ou exportada seria necessária para corrigir a ordem da trilha. Corte específico de espera [nao verificado]. `app/docs/BACKLOG.md:2801`, `app/docs/LEIS.md:65`.
- (B) `F=set(L.objects.filter(acao='reverter_col900_exportada',modelo='Colaborador').values_list('valor_depois__reversao',flat=True))`. `R({(l.objeto_id,date.fromisoformat(d)) for l in L.objects.filter(acao='reverter_col900_exportada_antes',modelo='Colaborador') if l.valor_depois['reversao'] not in F for d in l.valor_depois['dias']})`. São suspeitas. A inexistência do JSON exige conferência do arquivo, indisponível [nao verificado].

**2813 — E4A2-JANELA-POR-EMPRESA**
- (0–1,A) Fechada sem obra. Erro potencial permanece. Em 01/01 às 10h, empresa de corte 15: janela global 21/12–20/01, correta 15/12–14/01, diferença de seis dias em cada borda. Ocorrência real [nao verificado]. `app/chamados/management/commands/disparar_perguntas_competencia.py:90-93,148-175`, `app/ponto/janelas.py:22-75`.
- (2–6) Sombra de 13/12: zero omitidos e zero excedentes. FECHAR. Cruzamento com livro dos toques no contador chamado por `app/chamados/management/commands/vigiar_fio_morto.py:209`. Sem alteração de cadastro ou `!`. `app/docs/BACKLOG.md:2812`.
- (B) Por empresa e competência, definir `U(i,f,e)` como união de (a) pares de `C.objects.filter(colaborador__empresa=e,data__range=(i,f),data__lt=hoje)` com `motivos_que_o_evento_deixou(c,hoje,agora)`, excluindo ontem enquanto `_ontem_em_janela` e (b) `{(c.pk,d) for c,d,m in contador_fio_mudo(ini=i,fim=f,hoje=hoje,agora=agora,empresas=[e.pk])['alvos']}`. Contar diferenças nos dois sentidos entre `U(*janela_fechamento(m,a),e)` e `U(*janela_fechamento(m,a,e),e)`. `app/chamados/management/commands/disparar_perguntas_competencia.py:77-126,175-191`.

**2818 — PAUTA-SEM-TURNO-PREFIXO-RESERVADO**
- (0–1,A) Congelada. Exemplo sintético em 02/12 às 09h e 09h01: dois POSTs humanos com prefixo reservado, mesma âncora colab e DP, geram duas cabeças. Correto: uma cabeça ou recusa do prefixo. `app/pautas/views.py:76-88`, `app/pautas/services.py:176-212`, `app/chamados/services/fabrica_da_celula.py:307-345`.
- (2–6) [nao medido]. Cruza PIRAMIDE em `app/core/juizes.py:318`. TRES-ITENS de 10/11 congelou por DESENHO, sem soltura expressa, texto integral em CORTES [nao verificado]. Nova identidade em campo próprio exigiria migration e `!`. **ESPERA PALAVRA: libera um novo desenho da identidade reservada da pauta?** `app/docs/BACKLOG.md:2817`, `app/docs/PROMPTS.md:2039`, `app/docs/RELATO-ARQUIVO.md:47048`.
- (B) `q=list(_pautas_cadastro(vivas=False).filter(texto__startswith=PAUTA_SEM_TURNO,criado_em__lt=agora).values_list('ancora_id','criado_em','feito_em','cancelado_em'))`. Por cada dia civil `[i,f)`, contar pares de cabeças do mesmo colab com `max(criacao1,criacao2,i)<min(f,agora,fechamentos_nao_nulos)`. Conta sobreposição real. Identidade humana inequívoca [nao verificado]. `app/pautas/models.py:57-64,83-104`.

**2822 — E3-ENTRADA-ORFA-SEM-TURNO**
- (0–1,A) Lei dada e porta admin existente. Brecha na emissão: exemplo sintético 02/12 às 08h, uma entrada real, sem turno, célula sem veredito. Em 03/12 às 09h pode nascer uma pergunta de saída; regra manda zero perguntas e decisão pelo admin. `app/chamados/services/disputa_emissao.py:262-307`, `app/ponto/views.py:173-187`, `app/docs/CORTES.md:959`.
- (2–6) [nao medido]. LISTA AO DP conforme triagem. Cura estrutural eventual cruza o livro dos toques em `app/ponto/views.py:178` e PIRAMIDE pelo juiz de dia sem trabalho, `app/core/juizes.py:314`. Lei vigente, sem nova pergunta. `app/docs/BACKLOG.md:2821`, `app/docs/LEIS.md:481`.
- (B) `R({(p.colaborador_id,p.data_evento) for p in P.objects.filter(motivo='orfao_14h',conversa=False,data_evento__lt=hoje) if marcos_vencidos(p.colaborador,p.celula,p.data_evento,agora)==([],[]) and classificar_falta(p.colaborador,p.data_evento,agora=agora)[1]=='orfao_14h'})`. Estratificar por `pergunta_viva(p,hoje=hoje,agora=agora)`. `app/ponto/services/cartorio.py:937-966`, `app/escala/servico_jornada.py:417-468`.

**2824 — BUG-PAR-DO-INTERVALO-EM-DOIS-ATOS**
- (0–1,A) Fechada em 30/11. Fixture #5644: 25/09 E18h30, 26/09 S01h00 e E02h00 propostas, S06h30 existente. Antes zero plantios; hoje dois em ato indivisível. Metade isolada recebe recusa explícita. `app/chamados/tests/test_bug_par_projetado.py:255-311`, `app/chamados/services/validacao.py:663-709`.
- (2–6) Histórico 60 respostas/18 pessoas, competências 09–11. Dez/jan [nao medido]. JA FAZ. Descongelada em 13/11 e encerrada. Exportadas seguem corte próprio; eventual escrita exige `!`. `app/docs/BACKLOG.md:2823`, `app/docs/CORTES.md:939,942`.
- (B) `P.objects.filter(motivo__in=('intervalo_saida','intervalo_volta'),tipo_resposta='hora',conversa=False).select_related('disputa','colaborador__empresa')`. Para respondidas por `pergunta_respondida(DP.composta(p))`, aplicar `R` separadamente aos estados `bloqueada_paridade` e `recusada_paridade` de `estado_aplicacao_pergunta(p.disputa,p,ato_humano=True)`. Separar par válido por `par_do_intervalo(p.disputa,p)[0]`. Validade histórica de pares já encerrados [nao verificado]. `app/chamados/services/materializacao.py:198-265,983-1084`.

### Fecho

| BACKLOG anexo | Item | Saída | Motivo | Onde |
|---|---|---|---|---|
| 2781 | Absolvida | FECHAR | Fonte curada, passivo encaminhado | BACKLOG.md:2780 |
| 2782 | Lote | FECHAR | Arquivada; regressão unitária não comprovada | BACKLOG.md:2781 |
| 2785 | E4b | FATIA DE O261 | Reparador existe; conferir residual do caso | BACKLOG.md:2784 |
| 2793 | Modo comum | JA FAZ | Pauta única e contador existentes | fabrica_da_celula.py:351 |
| 2794 | C6 | FECHAR | Retorno permanece, medida histórica zero | BACKLOG.md:2793 |
| 2800 | Volta | FECHAR | Zero usos na medida da sombra | BACKLOG.md:2799 |
| 2801 | Ida | FECHAR | Trilha fraca, impacto sem medida | aplicar_col900.py:234 |
| 2802 | ANTES | FECHAR | Falha possível, dano sem comprovação | aplicar_col900.py:79 |
| 2813 | Janela | FECHAR | Zero omitidos e excedentes medidos | BACKLOG.md:2812 |
| 2818 | Prefixo | ESPERA PALAVRA | Desenho congelado pelo Ronald | BACKLOG.md:2817 |
| 2822 | Entrada órfã | LISTA AO DP | Porta admin existente, emissão residual | CORTES.md:959 |
| 2824 | Par | JA FAZ | Par projetado e unidade atômica | validacao.py:663 |

**Nenhuma obra independente abre.** Não há pedido de construtor elegível pela régua de `CLAUDE.md:255-283`.

## 01/01 21:03 · sessao 49878d510fc3 · - · - · origem=Ronald (tmux)

**Encaixe:** `registra_toque` é o escritor único. Grava antes dos julgamentos de cadastro e apuração nas três portas. O fiscal deve ser chamado após o `atomic()` do livro e antes do retorno que mede sua duração, em transação própria [nao verificado]. `app/ponto/livro_marcacao.py:25-40`; `app/api/views_core.py:393-421`; `app/api/views.py:415-443`; `app/ponto/views.py:264-285`.

- Consultar marco e CNPJ numa única consulta após gravar o livro. Marco nulo encerra o trabalho fiscal [nao verificado].
- Recuperar o ID real do livro pela chave de unicidade existente quando houver hora, e pela PK retornada pelo INSERT quando não houver. `ignore_conflicts=True` não fornece essa PK. A unicidade utiliza colaborador, tipo e hora interpretada ou texto bruto, conforme o caso. Hora vazia permite outra linha. `app/ponto/models.py:120-138`; `app/ponto/livro_marcacao.py:32-39`.
- A chave atual não comprova igualdade integral do pedido. Um conflito com empresa/canal diferentes requer investigação. Não usar a deduplicação de cinco minutos da apuração para identificar toque fiscal. `app/api/views_core.py:538-550`.
- Conservar o NSR recuperado internamente. A duração fiscal integra a duração descontada pelas portas. `app/api/views_core.py:508`; `app/ponto/services/triagem_batida.py:128,645`.

**Navegador:** `nav_conf` é uma chegada própria, sem hora de aparelho, por construção. O pedido pode retornar a pergunta de confirmação antes do ramo que grava a batida. `app/ponto/livro_marcacao.py:43-48`; `app/ponto/views.py:340-354,370-378`. A decisão fiscal permanece aberta no x_3(3). P2-4/P2-11 e x_2(2) não a fecham. No exemplo de origem, numerar tudo produz três registros tipo 7. Numerar somente o pedido produz um registro às 18:50. Numerar somente confirmações produz dois e perde o pedido sem confirmação. Não há evidência para escolher a primeira confirmação sem violar a proibição de formar par.

**Hora e código:** `hora_lida` fornece o instante interpretado e `chegada` a recepção pelo servidor. `hora_aparelho` preserva texto bruto até 64 caracteres. `app/ponto/livro_marcacao.py:27-36`; `app/api/hora_do_aparelho.py:98-121`. A apuração atualmente aplica a janela de 48 horas, com fallback para o servidor. `app/api/hora_do_aparelho.py:124-153`. O fiscal deve seguir a preservação de atraso confiável do aval, provisoriamente usando São Paulo e servidor para hora ausente/ilegível/futura. Hora de gravação deve ser capturada na inserção fiscal. Proposta [nao verificado].

Função pura proposta [nao verificado], conforme P2-7–P2-9, representa os instantes com `%Y-%m-%dT%H:%M:00%z`, concatena NSR de nove posições, `7`, marcação, CPF precedido de zero, gravação, coletor, conexão e código anterior quando houver, então calcula `sha256(texto.encode('iso-8859-1')).hexdigest()`. São 73 bytes inicialmente, 137 nos demais registros. Canal `apk`/`pwa` deriva da presença de `device_id`. `app/ponto/registro_batida.py:83-91`.

**CPF e CNPJ:** reaproveitar normalização canônica, que verifica comprimento, e validação do CPF, que admite um placeholder reservado. Rejeitar placeholder, ausente ou inválido no fiscal, registrando falha sanitizada sem consumir NSR, salvo decisão expressa do dono [nao verificado]. `app/core/identifiers.py:24-62`; `app/colaboradores/models.py:7-37`. Não imprimir a exceção original, pois os normalizadores incluem o valor bruto e `engolir` escreve exceção e traceback. `app/core/identifiers.py:38-42,57-61`; `app/core/observ.py:73-92`.

**Marco:** `DateTimeField(null=True, blank=True, editable=False, default=None)` por empresa [nao verificado], à meia-noite São Paulo. Comparar o instante original, inclusive no reenvio. Precedente de vigência nula `app/colaboradores/models.py:118`; configuração de fuso `app/config/settings/base.py:95-97`.

- Admin edita campos comuns e encaminha `changed_data`/`cleaned_data`. `app/colaboradores/admin.py:20-44`. `editable=False` exclui o campo inclusive do censo de configuração. `app/core/tests/test_contract_configuracao_nao_mente.py:70-97`.
- Formulário próprio lê chaves explícitas. `app/colaboradores/views.py:593-660`.
- Escritores genéricos recebem `**campos`. Bloquear o novo campo nesses caminhos e provar POST forjado [nao verificado]. `app/colaboradores/services/estrutura.py:80-99`.
- Comando conhecido de normalização altera exclusivamente CNPJ por esta porta. `app/colaboradores/management/commands/normalizar_identificadores.py:110-112`; `app/colaboradores/services/estrutura.py:108-111`. Outros comandos genéricos [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 01/01 21:03 · sessao f0564c119f8a · - · - · origem=Ronald (tmux)

Censo entregue ao agente principal, incluindo escritores e leitores do livro, selos de escrita, CLASSIFICAR, consultas, inventário pessoal da sombra e testes de reversão das migrations. [nao verificado]

O teste `app/colaboradores/tests/test_uniformes_pessoa.py:274-284` merece atenção especial por restaurar uma migration fixa, anterior ao novo marco zero.

Nenhum arquivo foi criado, alterado ou apagado. Execução dos testes [nao verificado]. [nao verificado]

## 01/01 21:03 · sessao 699127a0180b · - · - · origem=Ronald (tmux)

- Trava por chave existente em `app/core/services/carga_semanal.py:35-40`. Adaptar a trava transacional para tentativa sem bloqueio, com orçamento curto. A implementação atual espera. Trava de sessão com prazo em `app/folha/porta_export.py:960-1015`.
- Sequenciais existentes em `app/colaboradores/models.py:429-441` e `app/colaboradores/services/contas_setores.py:113-149`. A primeira grava fora do `atomic` local e a segunda permite saltar números. Para NSR, usar último registro fiscal sob trava por CNPJ.
- O SHA existente em `app/relatorios/pdf_base.py:151-178` é isolado. Precedente de encadeamento [nao verificado].
- Imutabilidade no banco em `app/ponto/migrations/0084_livro_da_marcacao.py:5-8,40-54`. Testes ORM, SQL e TRUNCATE em `app/ponto/tests/test_livro_da_marcacao.py:273-302`.
- Marco nulo com leitor tem precedente em `app/colaboradores/models.py:47,118-120` e `app/folha/services/rescisao_veredito.py:56-57`. Proposta `editable=False`, recusa explícita do campo nas portas genéricas de cadastro e teste contra POST adulterado. `app/colaboradores/admin.py:20-44`, `app/colaboradores/views.py:588-662`, `app/colaboradores/services/estrutura.py:81-105`.
- CNPJ normalizado em `app/core/identifiers.py:43-58`, campo único em `app/colaboradores/models.py:43,173-176`. CNPJ normalizado igual compartilha sequência. Inválido ou vazio gera falha fiscal sem consumir NSR [nao verificado].
- CPF precisa de normalização e validação, rejeitando explicitamente o placeholder aceito pelo cadastro. `app/core/identifiers.py:23-40`, `app/colaboradores/models.py:7-37`. Exceções podem carregar CPF. `app/core/observ.py:73-92` imprime causa e traceback, exigindo registro fiscal sanitizado.
- Sombra já verifica o banco configurado e conectado e gera CPF determinístico. `bin/sombra_mascara.py:32-67`. Proposta de exceção SQL exclusivamente para UPDATE dos campos pessoais no banco sombra, mediante marcador transacional local. Inventário e selo em `bin/sombra_regras_pessoais.py:190-197`, `bin/sombra_selo_pessoal.py:23-54`. Cadeia de ensaio deve usar dados sintéticos posteriores à máscara [nao verificado].

Nenhum arquivo foi alterado.

## 01/01 21:01 · sessao 46f625acc0c0 · - · - · origem=Ronald (tmux)

- **2781 — FECHAR.** Fonte sem erro comprovado em 23/12. Restam 71 perguntas de 54 pessoas já distribuídas entre DP e admin. Sonda somente leitura pelo `_fonte_viva` e pelo juiz do turno. [BACKLOG:2780], [RELATO:2239-2248], [CORTES:955].
- **2782 — FECHAR.** Arquivada em 18/12. Processamento continua síncrono, mas o levantamento de 11/11 atribuiu a demora ao crescimento do lote, com custo unitário estável. [BACKLOG:2781,2343], [RELATO-ARQUIVO:46810], [views_cobrar.py:492-501].
- **2785 — JA FAZ para o passivo de horas validado e carimbado; cobertura individual do item 07 [nao verificado].** O E4b excluía o caso, mas existe reparador próprio que usa a classificação do vigia de carimbo e o escritor canônico. Residual comprovado fica com O261. [RELATO-ARQUIVO:46989,47532], [vigia_carimbo.py:65-128], [passivo_validado.py:316-398,584-650], [test_o317_passivo_pela_porta.py:201-222].

Consultas, cortes e referências encaminhados ao agente principal. Nenhum arquivo alterado.

## 01/01 21:01 · sessao a38a77094596 · O280 · leitura · origem=Code

RESUMO: achado | proximo: B — registrar o caso no AVISO e na bateria, antes da troca do motor | onde: app/ponto/calculador/cadastro.py:69

**1. MESMA CLASSE? Sim.**

- x_1, ponto 4: “Folga mensal coincidente com feriado desaparece”. `app/escala/models.py:1598-1606`.
- x_1, ponto 5: “Repouso anterior à admissão entra na conta”. `app/ponto/calculador/lavratura_dia.py:46`.
- x_2: “O cálculo aritmético ignora a edição humana”. `app/ponto/calculador/cadastro.py:69`.

Classe: contagem de repousos que desrespeita o cadastro válido do dia. `app/ponto/calculador/ajustes_semanais.py:151-154`.

**2. LEI VIVA.** A célula é soberana, inclusive quando editada. A folga humana do caso x_2 deve contar como repouso. `CLAUDE.md:130-135`, `app/docs/LEIS.md:71`, `app/docs/CORTES.md:1018`, `app/escala/models.py:1365-1367`. O motor antigo também conta esse dia no multiplicador. `app/ponto/motor_calculo_v2.py:3983-3989`.

**3. PORTAS DE PRODUÇÃO.**

- Sim. `trocar_plantao` grava o cedente com `False`. A porta `editar_dia` grava `origem='editada'`. `app/ponto/portas/celula.py:969-971,799-808`.
- Sim. `desfazer_permuta` restaura o `trabalha_antes`, inclusive uma folga originalmente causada pelo feriado. `app/ponto/portas/celula.py:1376-1387,1465-1469`.
- O Plano de Folgas também pode restabelecer o resultado calculado com feriado sobre uma edição anterior. `app/escala/folgas.py:974,999,582-584`.
- A edição exclusiva de horários por essa porta [nao verificado]. Ela monta o DNA pelo template. `app/ponto/management/commands/gerar_celulas.py:73-93`.

**4. DECISÃO B.** A cura proposta cabe no teto e corrige x_2, mas introduz erro ao restaurar um feriado originalmente sem trabalho. Passaria de `False` para `True` em `repouso`. `app/ponto/calculador/cadastro.py:69`, `app/ponto/portas/celula.py:1465`.

Os anexos x_6 e x_7 informam zero casos nas três competências e 25 células editadas, todas de trabalho. Medida independente [nao verificado]. Aplica-se a redução de escopo prevista em `CLAUDE.md:228-233,250-253`, respeitando os demais portões de aprovação.

**5. CENSO DA CLASSE — cura proposta / regra D-4.**

- Folga fixa: verdadeiro / verdadeiro. `app/escala/models.py:1094-1117`.
- Folga marcada: verdadeiro / verdadeiro. `app/escala/models.py:1598-1606`.
- Fase de ciclo em folga: verdadeiro / verdadeiro, sem reflexo semanal para ciclos excluídos. `app/escala/models.py:1579-1584`, `app/ponto/calculador/ajustes_semanais.py:19-24`.
- Feriado que suprimiu trabalho: falso / falso, quando gerado ou sem célula. `app/escala/models.py:1655-1666`.
- Célula gerada: mantém a classificação atual. `app/ponto/portas/celula.py:1691-1697`.
- Sem célula: mantém a classificação aritmética. `app/escala/models.py:1367`.
- Editada em dia comum ou folga deliberada em feriado: verdadeiro / verdadeiro. `app/ponto/calculador/cadastro.py:69`, `app/ponto/portas/celula.py:799-808`.
- **Editada restaurando feriado que suprimiu trabalho: verdadeiro / falso. Divergência.** `app/ponto/portas/celula.py:1465-1469`.
- Intermitente convocado: verdadeiro no cadastro, excluído do repouso quando trabalhou / excluído. `app/escala/models.py:1079-1082`, `app/ponto/calculador/ajustes_semanais.py:151-153`.
- Fora do vínculo: falso / falso. Antes da admissão ou após demissão, excluído da contagem pela lavratura. `app/ponto/calculador/cadastro.py:48-69`, `app/ponto/calculador/lavratura_dia.py:46`.

**A classe ainda não acabou.** A origem `editada` registra o ato humano, mas não distingue a criação de uma folga da restauração de um feriado. `app/ponto/portas/celula.py:799-808,1465-1469`.

## 01/01 21:01 · sessao 4648d800b2fc · - · - · origem=Ronald (tmux)

- **2818 — ESPERA PALAVRA.** O prefixo continua aceito no POST humano e reconhecido pelo juiz. Há risco de duas pautas simultâneas para uma pessoa. Medida de produção [nao medido]. O congelamento de 10/11 permanece registrado, sem soltura expressa. `app/pautas/services.py:176-212`, `app/chamados/services/fabrica_da_celula.py:307-370`, `app/docs/BACKLOG.md:2817`, `app/docs/PROMPTS.md:2039`.
- **2822 — LISTA AO DP.** Existe porta de decisão administrativa, mas a emissão de pergunta por entrada órfã ainda pode contornar a ausência de turno previsto. Sem incidência comprovada em dezembro ou janeiro. `app/docs/CORTES.md:959`, `app/chamados/services/disputa_emissao.py:262-307`, `app/escala/servico_jornada.py:417-468`, `app/ponto/views.py:173-187`.
- **2824 — JA FAZ.** O par passou a ser julgado conjuntamente e gravado em unidade atômica. A fixture do caso 960 verifica duas novas batidas, inclusive a passagem da meia-noite. `app/chamados/tests/test_bug_par_projetado.py:255-281`, `app/chamados/services/validacao.py:663-709`, `app/docs/BACKLOG.md:2823`.

Consultas somente de leitura, referências complementares e limites encaminhados ao agente principal.

## 01/01 21:00 · sessao 9882ee82164b · - · - · origem=Ronald (tmux)

- **2800 — FECHAR.** O erro de trilha permanece em `app/ponto/portas/celula.py:1605-1610`. A sombra registrou zero voltas em 13/12, e a condição de reabertura é o primeiro uso (`app/docs/BACKLOG.md:2799`).
- **2801 — FECHAR.** A IDA continua abrindo a guarda pelo motivo e mandando relavrar após o processamento pela porta (`app/ponto/management/commands/aplicar_col900.py:234-255`). Impacto [nao medido].
- **2802 — FECHAR.** A gravação do ANTES precede a fotografia durável (`app/ponto/management/commands/aplicar_col900.py:79-90`). O teste existente verifica a parada antes da porta (`app/ponto/tests/test_reverter_exportada_sem_banco.py:248`). Impacto [nao medido].
- **2813 — FECHAR.** A janela global ainda existe (`app/chamados/management/commands/disparar_perguntas_competencia.py:90-93`). A sombra registrou zero omitidos e excedentes em 13/12 (`app/docs/BACKLOG.md:2812`). O contador cruza o livro dos toques em `app/chamados/management/commands/vigiar_fio_morto.py:209`.

Consultas, exemplos e referências completos enviados à consolidação. Nenhum corte específico de espera por palavra foi encontrado para os itens 2801/2802 [nao verificado].

## 01/01 20:55 · sessao f5beb609f40f · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir repouso de célula editada em feriado | onde: app/ponto/calculador/cadastro.py:69

**BLOQUEIO**

1. D-4. Escala antiga 6x1, domingo de folga fixa, feriado na quinta, vínculo que trabalha em feriados. Quinta transformada em folga por edição humana. Cinco dias trabalhados, 120 extras autorizadas. Esperado 120×2/5 = **48**. Publicado 120×1/5 = **24**. O cálculo aritmético ignora a edição humana, embora ela seja a autoridade do dia. `cadastro.py:67-69`, `escala/models.py:1363-1367`, `ponto/portas/celula.py:799-808`, `ajustes_semanais.py:152-154`.

**CONTRATO**

- D-1. Cumpre por leitura. Nove campos, competência herdada, uma resposta por semana. Teste repete com mapas invertidos. `ajustes_semanais.py:16,129,160-161`, `test_v3_ajustes_semanais.py:53-54`. [nao verificado]
- D-2. Domingo escolhe a fórmula. Cadastro ausente deixa resultado nulo. `ajustes_semanais.py:137-146`, `test_v3_ajustes_semanais.py:213`.
- D-3. Origem correta. Terça com 120 extras, 120/6 = 20. `ajustes_semanais.py:149-154`, `test_v3_ajustes_semanais.py:201-202`.
- D-4. Bloqueio acima. Folga marcada em feriado e admissão receberam as curas esperadas. `test_v3_cadastro_por_dia.py:120-122`, `test_v3_ajustes_semanais.py:212`.
- D-5. Gabarito simples correto. 60 diários + 120 semanais = 180; reflexo 30. Composição das pendências permanece encaminhada à 11a. `ajustes_semanais.py:118-144`, `test_v3_ajustes_semanais.py:219`.
- D-6. Falta, suspensão ou duas faltas produzem uma perda semanal, reflexo zero. Atraso de seis minutos conserva. `ajustes_semanais.py:135-147`, `test_v3_ajustes_semanais.py:204-207`.
- D-7. Sumiço e turno aberto deixam base conhecida de 120, descanso e reflexo nulos. Falta decidida prevalece. `ajustes_semanais.py:145-147`, `test_v3_ajustes_semanais.py:207-211`.
- D-8. SDF e ciclos excluídos com causa. `ajustes_semanais.py:19-24,132-134`, `test_v3_ajustes_semanais.py:226-227`.
- D-9. Horista nos gabaritos corretos. 2.400/6 = 400; (2.700−180)/6 = 420. `ajustes_semanais.py:155-159`, `test_v3_ajustes_semanais.py:228-232`.
- D-10. Semana vazia conservada, 0/6 = 0. `ajustes_semanais.py:145-154`, `test_v3_ajustes_semanais.py:210`.
- D-11. Uma resposta adicional por semana, porta incluída no selo. `diff_calculador.py:116-117`, `test_s5b_porta_unica.py:68-91`.
- D-12. Parcial. Comparações diretas de minutos ainda presentes, conforme FAMILIA. `ajustes_semanais.py:119,141,144,154`.

**ORIGEM, ESPERA E BASE**

- Origem antiga confirmada, 120×2/5 = 48. Com falta na quinta, zero nas duas fórmulas. `motor_calculo_v2.py:3964-3989`, `test_v3_ajustes_semanais.py:202-205`.
- Pendências isoladas de 120 comuns dão 20. Pendência isolada de folga dá zero. Feriado com falha de consulta pode ficar pendente. `test_v3_ajustes_semanais.py:220-223`, `he_diaria.py:88-101`.
- Pendências juntas, em qualquer posição, com todas as decisões pendentes: cinco dias de 528, 60 extras comuns, 120 de folga e 120 de feriado. Excedente 420. Reflexo pendente (420−240)/6 = 30. Autorizando tudo, 60 diários + 120 semanais dão os mesmos 30. `ajustes_semanais.py:94-105,118-144`.
- Contracaso já destinado à 11a. Segunda com 120 pendentes, sexta recusada e sábado com 60 pendentes. Publica 120/6 = 20; autorizando as pendências, 180/6 = 30. `ajustes_semanais.py:94-105,144`, `x_6_leitura_anterior.md:5`.
- Cotas de folga e dobra autorizadas ficam fora da base. Intervalo indenizado sai dos trechos disponíveis à semana. 2.580 trabalhados, 60 indenizados, extra semanal zero. `ajustes_semanais.py:31-39,118`, `test_v3_ajustes_semanais.py:130-133`.

**DIVISÃO ANTIGA E VIRADA**

- Folga fixa e mensal são reconhecidas. Folga mensal em feriado também. Feriado que suprimiu trabalho fica fora. Célula editada em feriado falha no caso do bloqueio. `escala/models.py:1094-1117,1598-1609,1655-1660`, `cadastro.py:69`.
- Dia trabalhado, inclusive folga trabalhada, entra no divisor. Feriado parado em dia previsto fica fora de ambos. Domingo feriado originalmente de folga permanece repouso. `ajustes_semanais.py:151-154`.
- Dia abonado integralmente em dia previsto fica fora dos dois lados. 120×2/4 = 60. `test_v3_ajustes_semanais.py:208-210`.
- Admissão e desligamento filtrados pela lavratura. Exemplo de admissão corrigido, 120/4 = 30. Intermitente tem cadastro sem dia previsto e os dias trabalhados são retirados dos repousos. `lavratura_dia.py:45-47`, `test_v3_ajustes_semanais.py:212`, `escala/models.py:1079-1082`.
- Campo novo sem consulta adicional por leitura. Tipo de escala carregado, folgas em mapa e feriados em conjunto. `cadastro.py:21-22,34-45,69`, `escala/models.py:1573-1580,1690-1692`.
- Virada preserva seleção, ordem e conteúdo das linhas diárias por leitura estática. Faltas, abonos e justificativas carregados desde `lo`. `diff_calculador.py:85-105`, `pontualidade.py:22-68`, `lavratura_dia.py:45-47`.
- `_fora_da_semana` preserva a precedência anterior de ciclo sobre SDF e a classificação do ciclo misto. `ajustes_semanais.py:19-24,59-62`, `x_1_peca.patch:19`.
- Único chamador de produto localizado no comando. Selo captura chamadas diretas e apelidos comuns. Atribuição anotada escapa. `diff_calculador.py:116`, `test_s5b_porta_unica.py:68-100,685-706`.
- Teto informado, 74/75 produto e 66/66 teste. `x_7_construtor.md:9-19`. Numstat independente [nao verificado]. [nao verificado]
- Placar fornecido registra 24 defeitos plantados capturados. `x_5_placar.txt:4-28`. Execução independente [nao verificado].

**FILA — 7**

1. Testar mudança de quantidade de repousos durante a semana. `ajustes_semanais.py:137`.
2. Testar ordem e competência de várias semanas. `test_v3_ajustes_semanais.py:195-197`.
3. Teste recompõe a lavratura e mascara eventual entrega de `{}` pelo comando. `test_v3_ajustes_semanais.py:50-54`. [nao verificado]
4. Cobrir apelido por atribuição anotada no selo. `test_s5b_porta_unica.py:703-706`.
5. Identificar mistura de SDF com escala semanal na causa. `ajustes_semanais.py:24`.
6. Acrescentar férias, afastamento, desligamento e semana inteira fora do vínculo aos gabaritos. `test_v3_ajustes_semanais.py:208-213`.

**FAMILIA**

7. Comparações diretas de restos inferiores a um segundo. `ajustes_semanais.py:119,141,144`, `pontualidade.py:73`.

## 01/01 20:53 · sessao 7efda8845397 · AEJ-GERADOR · verificador · origem=Code

TRIAGEM: segue | onde: app/ponto/services/aviso_da_batida.py:68

**1. O fato existe.** As duas APIs chamam `aviso_do_dia` sem passar a data compensada. A função consulta `timezone.localdate()` e pode encontrar a licença do dia seguinte. Muda o campo `aviso` da resposta, preservando o horário da marcação. `app/ponto/services/aviso_da_batida.py:68-89`, `app/api/views_core.py:811-822`, `app/api/views.py:828-839`.

A reprodução específica da virada permanece [nao verificado].

**2. O aval autoriza exatamente esse caso.** O item (2) diz: “As outras leituras do relogio no mesmo pedido podem ver os milesimos que o livro gastou, ate na virada do dia” e “Nao se muda codigo por causa delas.” `x_3_aval_ultima_volta.txt:6`.

O aval posterior mantém essa autorização. Seu item (5) exige compensar a hora da batida. A EMENDA preserva a prova anterior e termina com “O resto vale.” O TETO restringe o bloqueio a “batida ou resposta diferente na prova do item (3)”. `x_4_aval_toda_confirmacao.txt:9,12,16`.

Revogação do item (2) [nao verificado]. O texto dos dois avais sustenta sua manutenção.

**3. O tamanho.** Os onze minutos são artificiais. A medição fornecida registra:

- Geral: p95 de 2,89 ms.
- Linhas do livro: p95 de 3,87 ms.
- Primeira confirmação: p95 de 1,42 ms.
- Pior tempo observado: 15,63 ms, correspondente aos últimos 0,01563 segundo antes da meia-noite. `x_5_tempo_medido.txt:8-11`.

A rede já introduz espera no `fetch`. A configuração do servidor registra inclusive um incidente histórico com fila de 30 segundos. `app/templates/ponto/bater_ponto_v2.html:393-396`, `app/gunicorn.conf.py:6-21`. Latência atual da rede, fila atual e limite máximo real do livro [nao verificado].

**4. A hora gravada fica compensada, inclusive na virada**, pela subtração da duração medida após o `atomic`. `app/ponto/livro_marcacao.py:25-40`, `app/api/views.py:530`, `app/api/views_core.py:508`, `app/ponto/services/triagem_batida.py:645`.

`test_RED_hora_da_batida_sem_o_tempo_do_livro` prova 660 segundos de demora nas três portas. `test_RED_com_e_sem_o_livro` compara respostas completas com relógio parado e tipo e horário com demora. `app/ponto/tests/test_livro_da_marcacao.py:152-165,242-250`. Teste específico atravessando meia-noite [nao verificado].

**5. As nove linhas da fila:**

- **1, 2 e 9:** contagens informativas e subida do vigia. O aval declara que “numero informativo do vigia nao seguram”. `x_4_aval_toda_confirmacao.txt:7,16`.
- **3:** conflito possível de unicidade, mas o formulário examinado não envia hora do aparelho. Produtor real que perca toque assim [nao verificado]. `app/templates/ponto/triagem/apto.html:86-103`, `app/ponto/models.py:132-136`.
- **4 e 5:** primeiro acesso destinado à parte 3. Problema efetivo com sessões antigas [nao verificado]. `x_4_aval_toda_confirmacao.txt:10`.
- **6:** transação externa pode desfazer a inserção. Produtor normal nessa condição [nao verificado]. `app/ponto/livro_marcacao.py:38-39`.
- **7:** presença efetiva de dado pessoal [nao verificado]. `app/ponto/livro_marcacao.py:29-35`.
- **8:** a medição fornecida atende ao limite de 20 ms. `x_5_tempo_medido.txt:8-11`.

Nenhum bloqueio da fila ficou demonstrado pelos critérios dos dois avais. `x_3_aval_ultima_volta.txt:14`, `x_4_aval_toda_confirmacao.txt:16`.

## 01/01 20:52 · sessao 1a2ded30cadd · ENTRADA-LOTE64-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: CLAUDE.md:255-283

**Regra de entrada**

- A numeração da cópia mudou uma linha em relação ao anexo. Uso os números do anexo na tabela e os endereços atuais nas referências. `app/docs/BACKLOG.md:2762-2777`
- Hash sem confirmação independente, anexo utilizado conforme o texto recebido. Produção e logs [nao verificado].
- Teto proposto de zero voltas para fechamentos e saídas simples, uma volta para eventual cura localizada autorizada. Motor v2, exportada, dados de escala, vínculo e migration exigem `!`. `CLAUDE.md:192-196,255-283`

**Leitura dos 12 registros**

- **2763 — ID do clique.** Ainda falta. Exemplo hipotético em 12/12, E às 08:00 e outro toque às 08:03: dois cliques distintos podem devolver um único registro. A identidade do clique não existe no modelo. [nao medido]. Cruzamento com AEJ, livro dos toques e ESMERIL-V2 em `app/api/views.py:555-570`, `app/ponto/models.py:27-111`. Corte de 11/11 manda registrar. Seu literal no CORTES [nao verificado]. Autoriza medir e construir o ID opcional com migration? `app/docs/PROMPTS.md:2118`, `app/docs/CORTES.md:4961-4970`.
- **2765.1 — Ramo órfão.** Permanece, protegido pelo retorno antecipado. Alcançabilidade concorrente [nao verificado]. Medida inexistente. Cabe no esmeril da L-111, com `app/api/views.py:708-765`, `app/ponto/services/triagem_batida.py:742-750`.
- **2765.2–3 — Payload e oposta.** Repetição hipotética às 08:03 de 12/12 recebe status/ID na triagem, enquanto a API também informa hora e sequência. Dano [nao medido]. A oposta já consulta a porta única. `app/ponto/services/resposta_batida.py:7-25`, `app/ponto/services/triagem_batida.py:689,735`, `app/ponto/registro_batida.py:125-165`.
- **2765.4–5 — Allowlist e corrida.** Permissão continua por arquivo. Dois pedidos concorrentes às 08:00:00 podem passar a consulta e disputar uma única inserção; a segunda deveria reutilizar a primeira. Ocorrência real [nao medido]. Cruzamento com livro e ESMERIL pela API. `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:59-80`, `app/ponto/registro_batida.py:186-232`, `app/ponto/models.py:111`.
- **2767 — GLPI.** Vivo. Hipótese 16/12 08:00: escolher Encerrar e comentar gera um comentário, zero transições. A tela deve oferecer somente ações efetivas. [nao medido]. `app/templates/chamados/detalhe.html:126-145`, `app/chamados/views.py:329-361`, `app/docs/LEIS-UI.md:39-49`.
- **2768 — Reabrir.** Vivo. Hipótese 16/12 08:00, chamado resolvido, gestor comum: uma nota gravada, transição recusada. A opção deveria estar ausente. Em 17/12, 29.292/31.177 chamados, 977 colaboradores, 26 gestores; cliques [nao medido]. `app/chamados/catalogo/motor.py:139-156`, `app/chamados/services/acoes_chamado.py:431-477`, `app/docs/BACKLOG.md:2767`.
- **2767–2768 — Corte comum.** SMOKES-1211, registrado em 12/11, aguarda aval próprio de construção; CONGELA-O-20 vigente desde 11/11. Teto proposto uma volta na tela, sem zonas proibidas. Autoriza retirar o seletor GLPI e filtrar as ações do detalhe local por estado e perfil? `app/docs/BACKLOG.md:2890`, `app/docs/CORTES.md:877`, `app/docs/RELATO.md:19554-19560`.
- **2769 — Vocabulário.** Pousou em 19/12 às 09:35. Os quatro estados terminais recebem Encerrado pelos leitores comuns. Conferência produtiva de 13/12 (admin) e 16/12 (colaborador), horários [nao verificado]. Medida anterior: 689 pessoas; em 18/12, 290 dias/78 pessoas na comp. 12 com aviso. O duplo sentido de arquivar permanece, dano [nao medido]. `app/docs/RELATO.md:6621,17516`, `app/chamados/services/verbos.py:115-178`, `app/templates/relatorios/historico_chamados.html:122-124`. TRES-PARADAS de 19/12 liberou o B3; eventual alteração do C19 cruza PIRAMIDE em `app/core/juizes.py:315`, `app/docs/CORTES.md:1103`.
- **2773 — Forma.** GLPI e Reabrir são duplicatas acima. Controles fora do seletor, choices e script externo: dano [nao verificado]. GET ainda lê dois relógios. Hipótese na virada 20/12 23:59:59 → 21/12 00:00:00, duas janelas possíveis; divergência efetiva [nao verificado]. PROPORCAO-FECHA-NA-V10 de 11/11 encerrou a construção do selo, remetendo achados posteriores à auditoria POS-20. `app/chamados/views.py:1072,1090`, `app/docs/CORTES.md:874-878`.
- **2774.1 — Foto online.** Já enviada pelo formulário independentemente da fila PWA. Hipótese 12/12 08:00, uma foto capturada acompanha uma batida. `app/templates/ponto/bater_ponto_v2.html:388-395`.
- **2774.2 — Sincronização.** Ainda perde precisão e compensação. Hipótese 12/12 08:00, relógio bruto 08:05, precisão 12 m: fila guarda os dados, POST envia hora bruta sem precisão. [nao medido]. Cruza aparência em `app/static/pwa.js:107-168` e livro/ESMERIL em `app/api/views.py:449,687`. Corte ESMERIL-NA-RUA de 29/12, itens 5–6, permite medida e contrato, depois AVISO. Autoriza transportar os dados já guardados pela fila? `app/docs/CORTES.md:3796`, `app/docs/BACKLOG.md:2839`.
- **2774.3–4 — Selfie e onboarding.** Tela antiga ainda pode gerar zero batidas quando a câmera falha. Fechada em 01/01 às 07:07: zero aberturas em oito dias; 50 contas usam a nova. Onboarding já oferece câmera alternativa. `app/templates/ponto/triagem/apto.html:243-255`, `app/templates/core/onboarding.html:158-185`, `app/docs/BACKLOG.md:2743`.
- **2775 — Rascunho.** Fechado em 18/12. Entrega de 11/11 às 12:4x, 14 obras e 134 itens. Registro documental, sem contagem de pessoas ou dias aplicável. `app/docs/BACKLOG.md:2774`, `app/docs/RELATO-ARQUIVO.md:46780,61091`, `app/docs/CORTES.md:1094`.
- **2776 — Leitores GPS.** Modal, relatório e feeds já consultam o juiz. Ainda existem leitores por nulidade: hipótese 15/12 08:00, coordenadas (0,-51,3), leitor diz GPS presente e juiz diz ausente. O teste de vínculo exige zero como evidência. Os 41 leitores/35 divergentes de 10/11 são sítios de código; pessoas/dias [nao medido]. `app/ponto/services/geofence.py:126-145,436`, `app/ponto/tests/test_bo0611_05_vinculo_geo_parcial.py:135`, `app/docs/BACKLOG.md:2775`.
- **2776 — Donas e corte.** JUIZ-TEM-GPS-NASCE de 10/11, vigente, limitou a volta 7 aos feeds. A reavaliação de GPS espera palavra desde 30/12. Cruza GPS-REVE em `app/ponto/services/geofence.py:433-451`, aparência em `app/colaboradores/views.py:458-505` e PIRAMIDE em `app/core/juizes.py:1240`. Autoriza incluir os leitores divergentes no dossiê GPS-REVE, com uma volta? Dado de vínculo exige `!`. `app/docs/CORTES.md:873,4156-4163`, `app/docs/BACKLOG.md:3038`.
- **2777 — Estado GPS.** Ainda erra na origem: precisão 250 m pode receber indicação verde; captura às 08:00 mostrada às 08:00:30 parece ter zero segundos; precisão 30 m pode chegar nula na sincronização. Exemplos hipotéticos. Medida 19/12: 57 pessoas web, oito sem GPS, cinco sem precisão; dias [nao medido]. Saída simples, explicitamente sem obra. `app/templates/ponto/bater_ponto_v2.html:202-258`, `app/static/pwa.js:116-167`, `app/docs/BACKLOG.md:2776`, `app/docs/CORTES.md:2079`.
- **2778 — Admin.** Porta comum ainda grava estado e ator sem motivo próprio do ato. A porta da disputa exige motivo. Registrados 18 dias sem motivo em 11/11; em 19/12, 11 fechos pelo detalhe, zero sem texto. Cabe lista ao DP se reincidir. Corte E4B-CLASSE-E-ALCANCE de 11/11 manda registrar; literal no CORTES [nao verificado]. `app/chamados/models.py:328-334,2427-2437`, `app/docs/PROMPTS.md:2075`, `app/docs/RELATO.md:6999`, `app/docs/LEIS.md:65`.
- **2330 — Plantio.** Absorvido pela E1, emissão fechada em 17/12 às 03:51. Hipótese: turno 12/12 19:00–13/12 07:00, uma saída declarada às 07:00 planta em 13/12, corretamente. Passivo [nao medido]. Reversão exige prova da ida, trava, dia intacto, veto de competência e trilha antes/depois. `app/docs/BACKLOG.md:2329,2607`, `app/chamados/juizes.py:335-371`, `app/chamados/services/fio.py:1663-1733`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:503-576`.

**Sondas exatas de leitura**

- Base Django: `B=Batida.objects`, `Ch=ChamadoColaborador.objects`, `P=PerguntaDisputa.objects`, `L=LogAuditoria.objects`. Campos conferidos em `app/ponto/models.py:27-84`, `app/chamados/models.py:52-83,3030-3075`, `app/core/models.py:349-371`.
- Agregação por competência: para cada `(m,a)` em `[(12,2026),(1,2027)]`, formar `S={(i,d) for i,d in pares if d and competencia_do_fato(Colaborador.objects.get(pk=i),d)==(m,a)}`. Resultado `(len({i for i,d in S}),len(S))`, pessoas e pessoas-dia. Chamo isso de `C(pares)`. `app/ponto/services/fechamento.py:2015`.
- Para batidas, `CB(q)` usa `bs=list(q); ds=dias_das_batidas_identificadas(bs); C([(b.colaborador_id,ds.get(b.pk)) for b in bs])`. `app/ponto/turnos.py:3201`. Para chamados, `CJ(q)=C([(c.colaborador_id,dia_do_fato(c,fortes=True)) for c in q])`; dia ausente fica separado. `app/chamados/juizes.py:92-139`.
- **2763/2765:** `CB(B.filter(origem='app'))` mede exposição. Cliques perdidos, respostas divergentes e corridas recusadas não são recuperáveis do modelo; sonda mínima dos pedidos e respostas [nao verificado]. `app/ponto/models.py:27-111`.
- **2767/2768/2773:** `CJ(Ch.filter(ticket_id_glpi__isnull=False).exclude(status_local='fechado'))`; local: `CJ([c for c in Ch.filter(ticket_id_glpi__isnull=True) if any(_is_gestor(u) and pode_agir_chamado(u,c) and not decidir(c.status_local,'TRANSICAO_HUMANA',destino='aberto',perfil=get_perfil(u)).permitido for u in User.objects.filter(is_active=True))])`. Mede alcance atual, cliques [nao medido]. `app/chamados/views.py:55`, `app/chamados/utils.py:76`, `app/chamados/catalogo/motor.py:126`.
- **2769:** por competência, `S={(l['colab'],d) for f in RetratoFolha.objects.filter(mes=m,ano=a) for l in f.linhas for d in avisos_cadastrais_da_linha(l)}`; contar pessoas e pares. Conferir pelo C19 `tarefa_do_dia`. Visualizações históricas [nao verificado]. `app/folha/models.py:449-461`, `app/folha/portas_retencao.py:420`, `app/chamados/services/tarefa_do_dia.py:1317`.
- **2774:** `CB(B.filter(canal='pwa',timestamp_dispositivo__isnull=False).filter(Q(gps_accuracy__isnull=True)|Q(timestamp_gap_ms__isnull=True)))`; exposição, sem identificar a causa. Câmera negada/toque perdido [nao verificado]. `app/ponto/models.py:61-84`.
- **2776/2777:** `CB([b for b in B.filter(latitude__isnull=False,longitude__isnull=False) if not tem_gps(b.latitude,b.longitude)])`; separadamente `CB([b for b in B.filter(canal='pwa') if not tem_gps(b.latitude,b.longitude)])` e `CB([b for b in B.filter(canal='pwa',gps_accuracy__isnull=True) if tem_gps(b.latitude,b.longitude)])`. Idade da captura e estado visual [nao verificado]. `app/ponto/services/geofence.py:126`, `app/ponto/models.py:61-84`.
- **2778:** `q=L.filter(acao='estado_chamado',modelo='ChamadoColaborador',valor_depois__via='admin',valor_depois__status_local__in=['resolvido','fechado']).exclude(valor_depois__has_key='motivo'); CJ(Ch.filter(pk__in=q.values('objeto_id')))` conta dias com motivo ausente na trilha, não ausência de comentário. `app/chamados/models.py:328-334`.
- **2330:** `bs=list(B.filter(origem='disputa_s84_retro',aprovada=True,retratada_em__isnull=True,pergunta_origem__tipo_resposta='hora',pergunta_origem__data_evento__isnull=False).select_related('pergunta_origem')); ds=dias_das_batidas_identificadas(bs); C([(b.colaborador_id,b.pergunta_origem.data_evento) for b in bs if ds.get(b.pk) and ds[b.pk]!=b.pergunta_origem.data_evento])`. `app/ponto/management/commands/vigia_plantio_overnight.py:60-101`.
- **2775 e achados puramente documentais/de instrumento:** contagem produtiva inaplicável. Nenhuma sonda executada. [nao verificado].

**Fecho**

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 2763 | ID do clique | ESPERA PALAVRA | Corte vigente, migration exige aval | `app/docs/PROMPTS.md:2118` |
| 2765 | Ramo órfão | FATIA DE ESMERIL-V2 | Confirmar alcance antes da retirada | `app/api/views.py:759` |
| 2765 | Payload | FECHAR | Divergência sem dano provado | `app/ponto/services/triagem_batida.py:689` |
| 2765 | Oposta | JA FAZ | Escritor centralizado | `app/ponto/registro_batida.py:125` |
| 2765 | Allowlist | FECHAR | Instrumento sem dano produtivo | `app/ponto/tests/test_contract_no_raw_tipo_judgment.py:59` |
| 2765 | Corrida | FECHAR | Reabre com ocorrência medida | `app/ponto/registro_batida.py:230` |
| 2767 | Seletor GLPI | ESPERA PALAVRA | Aval próprio pendente | `app/docs/RELATO.md:19554-19560` |
| 2768 | Reabrir | ESPERA PALAVRA | Ação oferecida e recusada | `app/docs/BACKLOG.md:2890` |
| 2769 | Dono e vocabulário | JA FAZ | Pousado, conferência produtiva pendente | `app/docs/RELATO.md:6621` |
| 2769 | Arquivar | FECHAR | Confusão produtiva sem prova | `app/chamados/services/verbos.py:135` |
| 2773 | Forma do selo | FECHAR | Corte encerrou construção | `app/docs/CORTES.md:878` |
| 2773 | GLPI | ESPERA PALAVRA | Duplicata 2767 | `app/docs/BACKLOG.md:2890` |
| 2773 | Reabrir | ESPERA PALAVRA | Duplicata 2768 | `app/docs/BACKLOG.md:2890` |
| 2773 | Controles | FECHAR | Dano não demonstrado | [nao verificado] |
| 2773 | GET e relógio | FECHAR | Divergência sem ocorrência provada | `app/chamados/views.py:1072,1090` |
| 2773 | Choices/script | FECHAR | Achado de forma | `app/docs/CORTES.md:874-878` |
| 2774 | Foto online | JA FAZ | Formulário envia foto | `app/templates/ponto/bater_ponto_v2.html:388` |
| 2774 | Gap/precisão | ESPERA PALAVRA | Saldo da PWA aguarda autorização | `app/docs/BACKLOG.md:2839` |
| 2774 | Selfie offline | FECHAR | Zero uso da tela antiga | `app/docs/BACKLOG.md:2743` |
| 2774 | Onboarding | JA FAZ | Câmera alternativa disponível | `app/templates/core/onboarding.html:158` |
| 2775 | Rascunho | FECHAR | Arquivado como feito | `app/docs/BACKLOG.md:2774` |
| 2776 | Modal/relatório/feeds | JA FAZ | Leem juiz comum | `app/core/templatetags/hasner_filters.py:47` |
| 2776 | Nulidade e vínculo | ESPERA PALAVRA | Cruza GPS guardado | `app/docs/CORTES.md:4156` |
| 2776 | Drawer/dashboard | FECHAR | Semântica equivalente, dano não provado | `app/colaboradores/services/drawer.py:95` |
| 2776 | N1/exclude/T1 | FECHAR | Alcance atual não comprovado | [nao verificado] |
| 2777 | Selo verde | LISTA AO DP | Saída simples já determinada | `app/docs/BACKLOG.md:2776` |
| 2777 | Instante GPS | LISTA AO DP | Sem dano medido | `app/templates/ponto/bater_ponto_v2.html:206` |
| 2777 | Sincronização | LISTA AO DP | Medida abaixo do limite | `app/docs/BACKLOG.md:2776` |
| 2778 | Motivo do fecho | LISTA AO DP | Medida posterior sem reincidência | `app/docs/RELATO.md:6999` |
| 2330 | Plantio e reversão | JA FAZ | Emissão absorvida, trilha existente | `app/docs/BACKLOG.md:2329` |

**Nenhuma obra independente abre.** Os dois seletores devem integrar um único pedido após a palavra do Ronald. `app/docs/BACKLOG.md:2890`, `CLAUDE.md:255-283`.

## 01/01 20:51 · sessao ecf5a0996fd0 · O280 · construtor · origem=Code

RESUMO: achado | proximo: certificar REDs, mutantes e suite na sessão | onde: app/ponto/calculador/ajustes_semanais.py:152

## 1. Entrega

A troca de `x_4_troca.patch` foi aplicada integralmente na cópia. Os seis hashes resultantes coincidem com os hashes de destino do anexo. [nao verificado]

| Arquivo | Linhas adicionadas | Hash resultante |
|---|---:|---|
| `calculador/ajustes_semanais.py:124` | 62 | `139dbb633e` |
| `calculador/cadastro.py:69` | 4 | `755a396f50` |
| `management/commands/diff_calculador.py:116` | 8 | `87e7119350` |
| `tests/test_v3_ajustes_semanais.py:199` | 61 | `fb8d08ba99` |
| `tests/test_v3_cadastro_por_dia.py:120` | 3 | `ab06ed7e00` |
| `tests/test_s5b_porta_unica.py:68` | 2 | `2735804507` |

**Teto medido pelo `git diff --numstat HEAD`**:

- Produto: **74/75**.
- Teste: **66/66**. [nao verificado]
- Novos `except`: **0**.
- Novos mecanismos de fallback de erro: **0**.

Os seis arquivos passaram pela análise sintática AST e pelo `git diff --check HEAD`. A entrega permanece sem commit. Execução dos REDs, dos mutantes e da suíte [nao verificado]. [nao verificado]

## 2. Cura dos bloqueios 4 e 5

**Bloqueio 4 — Folga marcada em feriado.** Aprovado por leitura. O cadastro chama o juiz existente com as folgas carregadas e o calendário de feriados vazio. A folga marcada é reconhecida pelo próprio juiz. O feriado que somente suprimiu um dia de trabalho fica fora do multiplicador. `app/ponto/calculador/cadastro.py:67-69`, `app/escala/models.py:1598-1606,1655-1660`.

**Bloqueio 5 — Repouso anterior à admissão.** Aprovado por leitura. A contagem passa a exigir a presença do dia na lavratura, cujo universo respeita a admissão e o desligamento. O gabarito acrescentado exige 120/4 = **30 minutos**. `app/ponto/calculador/ajustes_semanais.py:152`, `app/ponto/calculador/lavratura_dia.py:45-47`, `app/ponto/tests/test_v3_ajustes_semanais.py:212`.

Concordo com ambas as curas.

## 3. Conferência D-1 a D-12

| Decisão | Parecer estático |
|---|---|
| D-1 | Cumpre. Nove campos, uma resposta por semana, ordem e competência herdadas. `ajustes_semanais.py:16,129,160-161`. |
| D-2 | Cumpre. Quantidade de repousos obtida do domingo, com causa quando indisponível. `ajustes_semanais.py:137-146`. |
| D-3 | Cumpre. 120/6 = 20. `ajustes_semanais.py:149-154`, `test_v3_ajustes_semanais.py:202`. |
| D-4 | Os dois bloqueios recebem a cura. O divisor considera trabalho efetivo. `cadastro.py:69`, `ajustes_semanais.py:150-154`. |
| D-5 | Cumpre os gabaritos isolados. A composição entre decisão diária e excedente semanal permanece com os três bloqueios destinados à 11a. `ajustes_semanais.py:118-144`. |
| D-6 | Cumpre. Falta decidida produz uma única resposta semanal de perda, com reflexo zero. `ajustes_semanais.py:135-147`. |
| D-7 | Cumpre nos casos escritos. A dúvida mantém a base conhecida, e a falta decidida prevalece. `ajustes_semanais.py:138-147`. |
| D-8 | Cumpre para SDF e ciclos puros. A causa da mistura entre SDF e escala semanal continua genérica. `ajustes_semanais.py:19-24,132-134`. |
| D-9 | Cumpre nos gabaritos de 400 e 420 minutos. Horista com um repouso ou vínculo misto recebe causa. `ajustes_semanais.py:155-159`. |
| D-10 | Cumpre na semana vazia testada. As demais variantes de afastamento precisam de confirmação. `ajustes_semanais.py:145-154`, `test_v3_ajustes_semanais.py:210`. |
| D-11 | Cumpre por leitura. Uma linha adicional de descanso por semana na porta exclusiva. `diff_calculador.py:114-117`, `test_s5b_porta_unica.py:68-91`. |
| D-12 | Parcial. Permanecem comparações diretas em `if espera` e nos dois `max(0,...)`. `ajustes_semanais.py:119,141,144`. |

A discordância com a conformidade integral do anexo está em D-12 e na identificação da causa da semana parcialmente SDF em D-8. Mantive a troca exata solicitada.

## 4. RED-CERTO

Na BASE, os três novos testes semanais encontram primeiro a ausência do campo `repouso` ao construir o cadastro. Superada essa ausência, encontram a falta da porta de descanso no comando. Motivo estático do vermelho, execução [nao verificado]. `cadastro.py:15`, `test_v3_ajustes_semanais.py:47,53,196`. [nao verificado]

Mutantes propostos para a certificação pela sessão:

| Caso | Gabarito | Mutante literal |
|---|---|---|
| Origem, norma nova | 20 | `vezes, divisor = 1, 6` → `vezes, divisor = 1, 5`. `ajustes_semanais.py:149`. |
| Origem, conta antiga | 48 | `if repousos == 1:` → `if False:`. `ajustes_semanais.py:150`. |
| F12 | Base 150, reflexo 60 | Remover `if q.origem not in ('folga','feriado')`. `ajustes_semanais.py:118`. |
| Falta e suspensão | Perdido, reflexo zero | `if True in faltas.values()` → `if False`. `ajustes_semanais.py:146`. |
| Abono | Conservado, reflexos 20 e 60 | Incluir dias abonados no `divisor`. `ajustes_semanais.py:153`. |
| Turno aberto e sumiço | Base conhecida, descanso e reflexo nulos | Remover `None in faltas.values() or` da dúvida. `ajustes_semanais.py:145`. |
| Atraso de seis minutos | Conservado | Fazer a perda depender também de `lavrados[d]['atraso']`. `ajustes_semanais.py:146`. |
| HE diária e semanal | 180/6 = 30 | `base = decidida+semanal` → `base = decidida`. `ajustes_semanais.py:142`. |
| HE pendente ou recusada | Base zero | `base = decidida+semanal` → `base = decidida+semanal+espera`. `ajustes_semanais.py:142`. |
| SDF e 12x36 | Valores nulos | `if _fora_da_semana(cs):` → `if False:`. `ajustes_semanais.py:132`. |
| Horista | 400 e 420 | `horista = (s.trabalho-max(s.excedente,base+espera))/6` → `horista = s.trabalho/6`. `ajustes_semanais.py:157`. |
| Bloqueio 4 | Folga marcada é repouso | `ec.eh_dia_trabalho_calculado(...)` → `ec.tipo_escala.eh_dia_trabalho(dia)`. `cadastro.py:69`. |
| Bloqueio 5 | 30 | Remover `and d in lavrados`. `ajustes_semanais.py:152`. |
| Porta exclusiva | Chamada obrigatória | `for semana in (*semanas,*descanso_e_reflexo(...)):` → `for semana in semanas:`. `diff_calculador.py:116`. |

Os três testes novos têm respectivamente 15, 10 e 9 linhas. O teste de cadastro ampliado tem 36 linhas. A repetição com mapas invertidos e a exigência de zero consultas estão presentes nas fontes. `test_v3_ajustes_semanais.py:50-57,199-232`, `test_v3_cadastro_por_dia.py:103-138`, `test_v3_lavratura_dia.py:30`. [nao verificado]

O anexo usa 120 minutos nos casos equivalentes a B14 e B15. Os gabaritos literais de 60 minutos do estudo ficaram sem cobertura específica. `test_v3_ajustes_semanais.py:201,208-211`.

Morte efetiva dos mutantes [nao verificado].

## 5. Lacunas de prova e defeitos a plantar

| Lacuna | Trecho e troca proposta |
|---|---|
| Vigências diferentes na mesma semana | `cs[-1]` → `cs[0]`. `ajustes_semanais.py:137`. Segunda com um repouso e domingo com dois deve produzir 20. |
| Ordem de várias semanas | `return tuple(resposta)` → `return tuple(reversed(resposta))`. `ajustes_semanais.py:161`. |
| Competência herdada | `Descanso(*s[:3],...)` → `Descanso(s.segunda,s.domingo,None,...)`. `ajustes_semanais.py:160`. |
| Entrega dos fatos pelo comando | `descanso_e_reflexo(semanas,cadastro,noturno,lavrados)` → `descanso_e_reflexo(semanas,cadastro,noturno,{})`. O captador atual recompõe a lavratura, podendo mascarar esse defeito. `diff_calculador.py:116`, `test_v3_ajustes_semanais.py:52`. |
| 24x48 | `c.ciclo in TipoEscala.CICLICOS` → `c.ciclo == '12x36'`. `ajustes_semanais.py:21`. |
| Perda pela conta antiga | Acrescentar `and repousos == 2` à condição da perda. `ajustes_semanais.py:146`. |
| Semana inteira fora do vínculo | Acrescentar `or not faltas` à condição da perda. `ajustes_semanais.py:146`. |
| Resto inferior a um segundo | `if sobra(v) else 0` → `if v else 0`. `ajustes_semanais.py:154`. |

Há também dois contracasos ainda abertos no texto atual.

- O selo de apelidos reconhece `ast.Assign`. A contraprova é substituir `a=h.{porta}` por `a: object=h.{porta}` no teste de apelido. `test_s5b_porta_unica.py:99,703-706`. [nao verificado]
- A semana parcialmente SDF recebe `SDF: parcela fixa`. Falta distinguir a mistura na causa. `ajustes_semanais.py:24`.

## 6. Rito final

A única chamada de produto localizada está em `diff_calculador.py:116`. O único leitor de `repouso` está em `ajustes_semanais.py:152`. Nenhum juiz novo.

A composição das extras recusadas e pendentes continua destinada à 11a, conforme o brief. `ajustes_semanais.py:118-144`.

**Diff entregue exatamente como autorizado.** A certificação pertence à sessão e ao opus verificador.

PERGUNTAS DE LEI: 0.

_3180 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
