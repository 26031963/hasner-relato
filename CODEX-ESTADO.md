# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 01:00** · publicado em **02/01/2027 01:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 01:00 · sessao 800a78c6ca7f · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 3 | proximo: abrir ultima volta da 11a e reservar item (2) ao lote 5 | onde: CLAUDE.md:195 [nao verificado]

**a) Conferência por item**

- (1) VERDE. A volta expressamente autorizada respeita o escopo literal do aval. Esgotado o teto, guarda com AVISO. CLAUDE.md:28,277–281. [nao verificado]
- (2) VERDE. Perguntas distintas justificam autoridades distintas. app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:24,38.
- Os dois avisos devem baixar como RESPONDIDA. .claude/skills/paradas-e-avais/SKILL.md:53.

**b) Teto e alcance**

- Correto: uma volta, 35 linhas de produto e 45 de teste entrando, sem folga adicional. Totais máximos de 255 e 290. Anexos x_1:1 e x_2:2. [nao verificado]
- O horista do c78 cabe expressamente na autorização do primeiro defeito. Anexo x_2:1.
- A 11b e a 12 seguem conforme x_4, depois da leitura verde da 11a. A 13 permanece fechada. Anexo x_4:15–18. [nao verificado]

**c) Registro dos juízes**

- Cumpre o aval: `data_do_chamado` responde pela data declarada e `dia_do_fato` pelo dia a que o chamado se refere. app/chamados/catalogo/modulos.py:241–247; app/chamados/juizes.py:92–103.
- São duas funções existentes. Documentar suas perguntas não cria predicado novo. app/core/juizes.py:301,1460.

**d) Leis das quatro curas**

1. Entrada recusada e horista: L-097, F9-6 e Portaria 2.041, art. 11, §4. app/docs/LEIS.md:117; app/docs/CORTES.md:4989,4997–5002.
2. Feriado sem duplicar pausa indenizada: L-031 e L-095. app/docs/LEIS.md:79–80,115; app/ponto/tests/test_v3_he_diaria_dos_julgados.py:76–83.
3. Espera noturna: L-035, L-097 e F7-N. app/docs/LEIS.md:85,117; app/docs/CORTES.md:4991.
4. Consulta indisponível: L-097 distingue consulta ausente de consulta vazia. O próprio carregador preserva essa distinção. app/docs/LEIS.md:117; app/ponto/calculador/dia_e_pares.py:93–100; anexo x_4:7.

Nenhuma das quatro curas exige lei nova. CLAUDE.md:200–207.

**Observações**

1. Na cópia, somente `data_do_chamado` consta formalmente em `JUIZES`. Uma eventual inclusão formal de `dia_do_fato` deve observar a PARADA 5 e a L-011. A documentação textual cabe no aval. app/core/juizes.py:301,1460; app/docs/LEIS.md:69; .claude/skills/paradas-e-avais/SKILL.md:41–45.
2. Os anexos foram lidos no texto fornecido. Seus arquivos e os avais posteriores não foram encontrados na cópia. [nao verificado]
3. O cabimento efetivo do conserto, seus testes e o impacto na árvore guardada ainda dependem da prova da volta. [nao verificado] [nao verificado]

## 02/01 00:58 · sessao 53a0c79bdb84 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: reforçar os testes | onde: app/inteligencia/tests/test_piramide_lote1.py:50

**Decisões do aval**

- L-1 — Cumprida. A data escolhida chega ao campo, texto, painel, detalhe e PDF. app/templates/inteligencia/index.html:33,37,255; app/inteligencia/views.py:116,261,514,577.
- L-2 — Cumprida. Fora do personalizado, a data final recebida é ignorada. app/inteligencia/views.py:65.
- L-3 — Cumprida. Final vazio ou inválido vale hoje, futuro é limitado e intervalo invertido produz ausência de resultados nas consultas do período. app/inteligencia/views.py:64-75,116.
- L-4 — Cumprida. Cartão e detalhe consultam `_sem_ausencia`. app/inteligencia/views.py:129,254.
- L-5 — Cumprida. Os três leitores usam `custo_mensal`, com dias úteis calculados previamente. Zero funciona. app/colaboradores/models.py:979-985; app/colaboradores/views.py:2492-2495; app/inteligencia/views.py:180,464.
- L-6 — Cumprida. VA tem função comum e ambas as parcelas são somadas em Decimal. app/inteligencia/views.py:83-88,180-182,478.
- L-7 — Cumprida. Totais e consulta de extras são compartilhados. O limite continua estritamente acima de 10h. app/inteligencia/views.py:90-97,151,156,397,533.
- L-8 — Cumprida. Conta agendamentos, inclui ambas as pontas e exclui cancelados. Caso de origem dá **1 e a pessoa na lista**, pela leitura estática. app/inteligencia/views.py:77-81,136,297-300.
- L-9 — Cumprida. Pendência retirada e lista efetivamente reduzida de 105 para 104, contadas por AST. app/core/juizes.py:778; app/core/tests/test_contract_juiz_tela.py:90.
- L-10 — Cumprida. Nenhum juiz novo no diff do registro. app/core/juizes.py:990-994.

**Números antes e depois**

| Número | Antes → depois | Aval |
|---|---|---|
| Férias em 30 dias | 0 → 1 no caso de origem. Duas frações → 2. | Sim. app/inteligencia/views.py:77-81 |
| Ausências, mês atual com final antigo no endereço | Janela truncada → até hoje | Sim. app/inteligencia/views.py:65,116 |
| Ausências, personalizado | Detalhe recebia hoje → recebe final escolhido | Sim. app/templates/inteligencia/index.html:255 |
| Sem ausência, pessoa com falta somente amanhã | Excluída → incluída | Sim. app/inteligencia/views.py:73-75 |
| VT | Mesma fórmula, agora Decimal | Sim. app/inteligencia/views.py:180 |
| VA | Mesmos ativos por empresa, agora Decimal | Sim. app/inteligencia/views.py:83-88 |
| Benefícios | 206,60 em float → 206,60 em Decimal no exemplo | Sim. app/inteligencia/views.py:180-182 |
| Jornada, inconsistências, abertos, extras e DSR | Mesmos totais | Sim. app/inteligencia/views.py:90-97 |

- VA com várias configurações. A unicidade de empresa/mês/ano impede duplicatas nessa competência. A agregação também opera por configuração. Não identifiquei multiplicação indevida. app/colaboradores/models.py:1007; app/inteligencia/views.py:84-88.
- Formato monetário preservado. Cartões arredondam para reais inteiros, detalhes retornam strings com duas casas e o gráfico não recebe valores financeiros. A correção Decimal pode alterar arredondamentos limítrofes. app/templates/inteligencia/index.html:207,211,215,380-400; app/inteligencia/views.py:470,482-483.
- Quantidades efetivas de pessoas e valores em produção [nao verificado].

**Demais leitores e direitos**

- Nenhum consumidor executável encontrado lendo `custo_mensal` sem parênteses. A referência textual restante no teste identifica o método pelo nome. app/core/tests/test_medida_turno_do_par.py:365.
- Em 05/01, corte 21 dá 21/12–20/01 e corte 2 dá 02/01–01/02, antes e depois. Corte vazio ou ausente usa 21. O campo cadastrado é obrigatório e tem default 21. app/ponto/janelas.py:22-75,130-132; app/colaboradores/models.py:46.
- Dashboard do supervisor e contador de projeções vencidas preservam a janela. app/core/views.py:440-442; app/ponto/services/fechamento.py:2223-2229.
- O filtro repetido de empresa era redundante. ID inexistente produz conjunto vazio, ID malformado continua sujeito ao erro de conversão anterior. app/ponto/janelas.py:128-133.
- Permissões preservadas. As novas pessoas nas listas de férias e sem ausência decorrem das regras autorizadas. app/inteligencia/views.py:44-48,73-81; app/colaboradores/views.py:2471-2473.

**Fila — cinco achados**

1. `test_MORDE_periodo` aceita uma implementação que sempre retorna todos os ativos. Falta ausência dentro do intervalo. O teste de final também não verifica Sem ausência com falta futura. app/inteligencia/tests/test_piramide_lote1.py:50-68.
2. `test_MORDE_beneficios` verifica valores do painel e detalhe VT, mas não verifica valor do detalhe VA nem custo exibido na tela de transporte. app/inteligencia/tests/test_piramide_lote1.py:70-78.
3. `getsource` encontra até chamadas em comentários ou código morto. O teste de leitores comuns também não compara os totais efetivos do painel e PDF. app/inteligencia/tests/test_piramide_lote1.py:80-87.
4. O teste de consultas soma quatro requisições e aumenta três dimensões simultaneamente. Falta verificar isoladamente cada leitor e cada crescimento. app/inteligencia/tests/test_piramide_lote1.py:89-99.
5. A ordenação do detalhe de férias passa de colaborador/período para data do agendamento. app/ferias/models.py:138,461; app/inteligencia/views.py:297.

Os testes de origem e limites de férias, período e final fora do personalizado têm casos que distinguem a BASE da cura. A execução dos vermelhos permanece [nao verificado]. [nao verificado]

**Mensagem do commit e tetos** [nao verificado]

- As frases sobre férias, datas, ausência e contas compartilhadas conferem com L-1 a L-8. O PDF compartilha os totais de jornada e o período. app/inteligencia/views.py:508-585.
- Nenhum escritor de folha alterado no diff. Igualdade dos valores pagos em produção [nao verificado].
- HEAD `b45e6bffbc2356f62777e6bf04620861b40cd9da`. Numstat confirmado: **produto 65/65, testes 100/100**. Sem suíte executada e sem alterações de arquivos.

## 02/01 00:57 · sessao 90f99788b6d3 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: corrigir a abertura dos links e a prova dos números | onde: app/templates/colaboradores/calendario_partial.html:42

**Bloqueios**

1. Clique do meio abre o fragmento isolado, sem a casca, CSS e JavaScript da página. Sem HTMX, o clique comum faz o mesmo. Antes, as âncoras não tinham `href`. `app/templates/colaboradores/calendario_partial.html:42`; `app/colaboradores/views.py:2316`.
2. A prova dos dias e números anteriores compara duas chamadas ao mesmo serviço alterado. Um erro comum às duas passa verde. Falta uma referência independente dos resultados anteriores em Competência. `app/colaboradores/tests/test_cal_competencia_nucleo.py:113–120`.

**Decisões**

- C-1 cumprida. Destinos e rótulos prontos, campos antigos preservados, salvo o cedilha pedido. `app/colaboradores/services/calendario.py:1044–1064,1145–1162`.
- C-2 cumprida. Quinzena pelas pontas, Semana por ±7 dias, Competência pelo par mês/ano. `app/colaboradores/services/calendario.py:1053–1064`.
- C-3 cumprida pelos botões. `dia_modo` escolhe hoje ou 1. `app/colaboradores/services/calendario.py:1153`; `app/templates/colaboradores/calendario_partial.html:57–64`.
- C-4 cumprida. Mês e Competência recebem o mês da referência semanal. `app/colaboradores/services/calendario.py:432–433,1136–1144`.
- C-5 cumprida. Títulos dos intervalos completos e Março corrigido. `app/colaboradores/services/calendario.py:1149–1162`.
- C-6 parcialmente cumprida. Seis links, medida e azul corretos pelo código. Abertura isolada é o bloqueio 1. `app/templates/colaboradores/calendario_partial.html:41–68`; `app/static/css/hasner-ponto.css:352–392`.
- C-7 cumprida. O diff troca exclusivamente três tamanhos de letra por `inherit`, conservando textos, ordem, cores e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.
- C-8 cumprida pelo diff. Grade sem alterações, cálculo dos dias e resumo intactos. `app/colaboradores/services/calendario.py:466–1041,1101–1130`.
- C-9 cumprida pelo código de T5–T9. Nenhuma das demais correções entrou nos dois commits. [nao verificado]
- C-10 cumprida. Peça `01d31e09e6`, defeitos `4c8034c50d`, conferidos por Git e discriminados abaixo.

**CASO-DE-ORIGEM — em 20/01/2027**

Leitura das datas abaixo por `app/colaboradores/services/calendario.py:413–448,1044–1064,1153` e `app/templates/colaboradores/calendario_partial.html:41–68`.

| Clique | Entrada mês/ano/dia | Período exibido | Setas anterior / próxima |
|---|---|---|---|
| Abrir | 01/2027/ausente | Janeiro | 12/2026 / 02/2027 |
| Quinzena | 01/2027/20 | 16–31/01 | 15/01 / 01/02 |
| ← | 01/2027/15 | 01–15/01 | 31/12/2026 / 16/01 |
| ← | 12/2026/31 | 16–31/12 | 15/12 / 01/01/2027 |
| Semana | 12/2026/1 | 30/11–06/12 | 24/11 / 08/12 |
| ← | 11/2026/24 | 23–29/11 | 17/11 / 01/12 |
| → | 12/2026/1 | 30/11–06/12 | 24/11 / 08/12 |
| Mês | 12/2026/ausente | Dezembro | 11/2026 / 01/2027 |

Nas três semanas, `data_ref` vale respectivamente 01/12, 24/11 e 01/12. `mes_periodo` vale 12, 11 e 12. Nas demais etapas acompanha `mes`. `app/colaboradores/services/calendario.py:424–448`.

**Bordas e leitores**

- Fila 1. Semana diretamente pedida sem dia ou com dia torto em dezembro usa dia 20; dia 31 em fevereiro/abril cai em 20/01. Comportamento herdado. Quinzena aceita 31 como segunda metade e limita o fim a 28/29/30 corretamente. `app/colaboradores/services/calendario.py:426–448`.
- Semana de referência 01/01/2027 mostra 28/12–03/01, setas 25/12 e 08/01, guarda janeiro. `app/colaboradores/services/calendario.py:429–440,1060–1064`.
- Fila 2. Mês/ano inválidos usam os atuais. A seta além dos anos 2000–2100 também cai no ano atual. `app/core/sanitiza.py:11–35`; `app/colaboradores/services/calendario.py:413–414`.
- `dia` repetido usa o último no `request.GET` do Django; na abertura pela ficha/gaveta, JavaScript usa o primeiro. `app/colaboradores/services/calendario.py:427,442`; `app/templates/core/_drawer_generico.html:177–183`. Execução [nao verificado].
- Datas livres 31/03–02/04 com `mes=4` mostram Março, setas para março e maio, conservando a regra anterior. Corte 26 produz 26 do mês anterior a 25 do indicado. `app/colaboradores/services/calendario.py:449–463,1044–1055`; `app/ponto/janelas.py:26–36,66–69`.
- Furos só consome datas livres, dias e resumo. Gestão de campo consome Mês/custom e os campos antigos de navegação; apenas Março muda de grafia. `app/relatorios/furos.py:184`; `app/templates/relatorios/furos.html:48`; `app/core/views_gestao_campo.py:236–248`.
- Resolver fornece referência válida com dia explícito. Resolver dia e lote trabalham com datas das células; seus filtros de retorno seguem o período exibido. `app/chamados/views_resolver.py:594–608`; `app/templates/ponto/partials/_veredito_dia.html:48`; `app/templates/ponto/partials/_veredito_lote_barra.html:5`; `app/templates/core/_posicao_volta.html:67`.
- Não há duplicação de `dia` nas setas. `herdar=True` guarda filtros antigos dentro de `contexto_volta`; o dia novo é parâmetro externo. T5 substitui o dia herdado na volta. `app/core/templatetags/nav_extras.py:61–105`; `app/templates/colaboradores/calendario_partial.html:41–49`.
- Ctrl com HTMX continua sendo interceptado, pois a exceção para Ctrl é de links boosted. Clique do meio perde também os `hx-vals` da Resolver. `app/core/tests/vendor/htmx-1.9.10.min.js:1`; `app/templates/chamados/partials/_resolver_pessoa.html:228`.

**T5–T9 e testes** [nao verificado]

- T5 cura a volta. Diff `app/colaboradores/services/calendario.py:1164`; teste `app/colaboradores/tests/test_volta_calendario_chamado.py:138–143`.
- T6 cura 403, 500 e rejeição do fetch, permitindo nova tentativa. Diff `app/templates/core/_drawer_generico.html:194,200–203`; teste `app/colaboradores/tests/test_smoke_calendario_periodo.py:44–55,116–117`.
- T7 e T8 curados exatamente em `app/templates/colaboradores/partials/painel_colaborador.html:56` e `app/templates/chamados/partials/_resolver_pessoa.html:229`.
- T9 curado. A condição reproduz a do checkbox, inclusive quando somente Trabalhou está impedido. `app/colaboradores/services/calendario.py:1163`; `app/templates/colaboradores/calendario_partial.html:76`; `app/templates/colaboradores/partials/_calendario_grade.html:159–165`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:864–872`.
- Das 38 linhas retiradas do teste UI, as conferências de título condicional, `mes_nome` e competência passam ao núcleo e ao navegador; contagem de duas setas passa à matriz de seis links; modo literal passa a `modo_seta`; quatro usos de `competencia_rotulo` viram dois, mantendo gate, title e contrato com o núcleo. `app/colaboradores/tests/test_ui_cal_competencia.py:123–137,162–184`; `app/colaboradores/tests/test_smoke_calendario_periodo.py:60–77`.
- Fila 3. Rótulo errado de uma seta pode passar nos testes novos, que conferem destino, título central e presença da variável, sem conferir seu texto. `app/colaboradores/tests/test_cal_competencia_nucleo.py:88–99`; `app/colaboradores/tests/test_smoke_calendario_periodo.py:60–65`.
- Em 375px, os botões crescem de 3px/10px para 6px/14px de padding e ganham quebra de linha. A grade continua com sete colunas. Resultado visual e ausência de recorte [nao verificado]. `app/static/css/hasner-ponto.css:352–392`; `app/templates/colaboradores/calendario_partial.html:40,52`.

**Tetos conferidos por `git diff --numstat`**

- `01d31e09e6` — produto **64/100**, testes **150/150**.
- `4c8034c50d` — produto **10/20**, testes **30/30**.

Nenhuma suíte executada. Resultado dos testes em navegador e prova `r_cal1` [nao verificado]. [nao verificado]

## 02/01 00:56 · sessao fd557a3eb967 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

TRIAGEM: segue | os dois achados são de recorte, sem agravamento demonstrado | onde: CLAUDE.md:166

**Impacto.** O aval declara 0 colaboradores, 0 minutos e nenhuma competência afetada. Medição real dos dois achados [nao verificado]. (x_3_aval.txt:3)

### Ponto 1 — Confirmação da Central

- **Mesma classe? Sim.** x_2: “o envio valida as referências recebidas sem conferir supervisor”. x_1: “alterações nesses campos podem permitir validações fora da prévia exibida”. (x_2_leitura_anterior.md:5; x_1_leitura_da_volta.md:5)
- **Verdadeiro.** A pessoa logada precisa ter `gerir_chamados` e poder agir pela supervisão. O servidor aceita supervisor e referências do formulário sem vinculá-los à prévia. (app/chamados/views_cobrar.py:449-505)
- Essa mesma pessoa pode escolher B ou Todos pela tela e validar as perguntas elegíveis de B. O supervisor é um filtro, conforme o aval anterior. (app/core/views_supervisao_campo.py:93-95; app/docs/CORTES.md:4804-4806)
- Cada referência é reclassificada, inclusive sob a trava. A validação registra o autor real e pode materializar a batida. (app/chamados/services/validacao.py:1322-1327,1373-1384,169-184,858-890)
- A prévia oferece até 200 perguntas vivas. O escritor aceita referências além da relação exibida. Esse risco também consta do desenho descrito em x_2. (app/chamados/services/validacao.py:1583-1606,1291-1305; x_2_leitura_anterior.md:5)
- **Regressão:** pelo x_2, o caminho anterior era pior, pois sequer aplicava o recorte no envio. Comparação direta com `f600735826` [nao verificado], pois a cópia não contém `.git`.
- O teste pela porta HTTP confirma o recorte de A, a recusa de valor torto e o alcance global de Todos. Reprodução específica da adulteração [nao verificado]. (app/chamados/tests/test_supervisor_grudado.py:154-166)

### Ponto 2 — Mudança simultânea de dono

- **Mesma classe? Sim.** x_2: “se o posto mudar de dono após a oferta”. x_1: “utiliza os identificadores de postos obtidos antes da trava”. (x_2_leitura_anterior.md:6; x_1_leitura_da_volta.md:6)
- **Verdadeiro.** O administrador confirma o lote de A. Outro usuário autorizado pode transferir o posto para B enquanto o lote ainda usa a relação anterior de postos. (app/chamados/views_resolver.py:387-418; app/core/views_supervisao_campo.py:199-212)
- A janela começa na leitura dos donos e alcança a conferência de cada pergunta. Pode abranger a execução dos itens anteriores do lote. Duração em segundos [nao verificado]. (app/colaboradores/services/estrutura.py:267-270; app/chamados/services/validacao.py:1310-1357)
- Grava-se uma validação atribuída ao administrador sobre uma pessoa cujo posto agora pertence a B. O resultado informa a quantidade validada, sem avisar dessa troca. A autoria fica na auditoria. (app/chamados/services/validacao.py:169-184,1409-1422; app/chamados/views_cobrar.py:481-485)
- O aval x_3 exige expressamente uma leitura dos donos por envio de **Cobrar todos**. O código cumpre essa letra e também lê uma vez nas validações com supervisor escolhido. (x_3_aval.txt:10; app/chamados/views_cobrar.py:182-184,504; app/chamados/views_resolver.py:407)
- Garantir o dono vigente até a gravação exigiria sincronizar a validação com a alteração do posto, por trava compartilhada ou mecanismo equivalente. A trava atual protege a pessoa. (app/colaboradores/services/estrutura.py:317-328; app/chamados/models.py:3326-3331)
- **Regressão:** pelo x_2, a confirmação anterior ignorava totalmente o recorte. A atual respeita as mudanças anteriores à leitura dos donos. (x_2_leitura_anterior.md:6; app/chamados/views_resolver.py:407-418)
- O ensaio existente cobre transferência da pessoa entre postos durante a trava. Reprodução concorrente da troca do dono do próprio posto [nao verificado]. (app/chamados/tests/test_resolver_validacao_lote.py:217-237)

### Decisão

- Nenhum dos dois achados demonstra dinheiro errado, corrupção ou mistura de dados. A guarda da competência entregue continua na validação. Irreversibilidade do dano alegado [nao verificado]. (app/chamados/services/validacao.py:821-823,892-911)
- O aval exige recorte na prévia e no envio, preservando as permissões. A exigência de vínculo assinado na Central ou de trava dos donos durante todo o lote não consta dele. (x_3_aval.txt:10,22)
- O teto está consumido conforme o dado fornecido. A lei manda julgar cada bloqueio pelo achado e destinar os saldos à lista. (x_4_aval_do_teto.txt:2; CLAUDE.md:166-174,277-281)

**DECIDIDO PELA LEI PRINCIPIO e PARADA 3(c): SEGUE, ambos à lista | contestável.** (CLAUDE.md:166-174,222-235)

## 02/01 00:55 · sessao 3ba4fbfe8a93 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suíte | onde: app/ponto/services/geofence.py:124

**Decisões**

- R-1. Contagem por períodos de 24 horas, com teste atravessando a meia-noite. `app/ponto/services/geofence.py:124`, `app/ponto/tests/test_lugar_da_equipe.py:26`
- R-2. Preservados o 404 do ato e a conferência do pino. A transferência efetiva precede a conferência do 404 da tela. `app/core/tests/test_gestao_campo.py:319`
- R-3. Comprovantes adulterado e sem assinatura testados, exigindo aviso, cadastro intacto e ausência de trilha de gravação. `app/core/tests/test_gestao_campo.py:311`
- R-4. Alterações restritas aos três arquivos autorizados, com conferências anteriores preservadas.

**Teto da peça inteira**, medido por `git diff --numstat HEAD~1`

| Categoria | Linhas | Teto |
|---|---:|---:|
| Produto | 158 | 190 |
| Testes | 210 | 210 | [nao verificado]

**Três defeitos a plantar**

| Mutante | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Restaurar `timezone.localdate(em)` | `test_limites_batidas_dias_e_concentracao`, `app/ponto/tests/test_lugar_da_equipe.py:56` |
| Retirar a conferência do dono após a trava | `test_validar_dono_muda_ao_travar`, `app/core/tests/test_gestao_campo.py:319` |
| Retirar a conferência da assinatura | `test_validar_comprovante_falso`, `app/core/tests/test_gestao_campo.py:311` |

Diff entregue na cópia, sem commit. Sintaxe conferida e `git diff --check` limpo. [nao verificado]

RED, mutantes, suíte e caso de origem no navegador [nao verificado]. [nao verificado]

## 02/01 00:53 · sessao 339f9daa9de5 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/inteligencia/tests/test_piramide_lote1.py:37

Lote 1 construído na cópia, dentro dos dois tetos. Certificação pendente.

### Decisões implementadas

| Decisão | Implementação |
|---|---|
| L-1 | Data final efetiva no campo, texto, painel, detalhe e PDF. `app/templates/inteligencia/index.html:33`, `:37`, `:255` |
| L-2 | Períodos não personalizados terminam hoje. `app/inteligencia/views.py:65` |
| L-3 | Datas inválidas, futuras e intervalos invertidos tratados. `app/inteligencia/views.py:65`, `:73` |
| L-4 | Sem ausência consulta o mesmo universo nos dois leitores. `app/inteligencia/views.py:129`, `:254` |
| L-5 | VT pelo método `custo_mensal`, aceitando zero dias úteis. `app/colaboradores/models.py:979`, `app/colaboradores/views.py:2494`, `app/inteligencia/views.py:180`, `:464` |
| L-6 | VA por função comum, com total em Decimal. `app/inteligencia/views.py:83`, `:181`, `:478` |
| L-7 | Jornada e extras pelas funções comuns. `app/inteligencia/views.py:90`, `:96`, `:397`, `:533` |
| L-8 | Férias conta agendamentos não cancelados, incluindo ambas as pontas. `app/inteligencia/views.py:77`, `:136`, `:297` |
| L-9 | Pendência removida. Registro conferido estaticamente de 105 para 104, com folga anterior de uma entrada nomeada. `app/core/juizes.py:991`, `app/core/tests/test_contract_juiz_tela.py:90` |
| L-10 | Funções comuns internas à Inteligência. Zero juízes novos. `app/inteligencia/views.py:73` |

### Teto

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 65 | 65 |
| Testes | 100 | 100 | [nao verificado]

Contagem por `git diff --numstat HEAD`, incluindo separadamente as 99 linhas do novo `app/inteligencia/tests/test_piramide_lote1.py` e uma linha do selo do registro.

### Oito defeitos a plantar

Testes em `app/inteligencia/tests/test_piramide_lote1.py`.

| Mutante | Teste que deve matá-lo | [nao verificado]
|---|---|
| M1 — Restaurar hoje em `FILTROS`. | `test_MORDE_periodo`, linha 50 |
| M2 — Aceitar término antigo em Mês atual. | `test_MORDE_fim_so_personalizado`, linha 63 |
| M3 — Restaurar multiplicação float no cartão VT. | `test_MORDE_beneficios`, linha 71 |
| M4 — Restaurar multiplicação própria no detalhe VT. | `test_MORDE_leitores_comuns`, linha 80 |
| M5 — Restaurar cálculo próprio no detalhe VA. | `test_MORDE_leitores_comuns`, linha 80 |
| M6 — Restaurar agregação própria no PDF. | `test_MORDE_leitores_comuns`, linha 80 |
| M7 — Trocar `gt=10` por `gte=10`. | `test_MORDE_leitores_comuns`, linha 85 |
| M8 — Contar períodos aquisitivos distintos nas férias. | `test_MORDE_ferias_limites_e_fracoes`, linha 41 |

O teste de crescimento de consultas está na linha 89. [nao verificado]

**CASO-DE-ORIGEM:** em 05/01/2027, férias agendadas para 20/01/2027 devem produzir contador 1 e uma linha com o nome da pessoa. `app/inteligencia/tests/test_piramide_lote1.py:37`.

**LEI-AKITA:** origem=app/inteligencia/views.py, testemunha=LinhaTransporte.custo_mensal, AgendamentoFerias e ponto.janelas, RED=app/inteligencia/tests/test_piramide_lote1.py, quem-mais-le=tela de linhas de transporte e PDF da Inteligência, juizes novos=0, padrao=Single Source of Truth.

**Reversão da baixa:** a pendência volta se o contador de férias divergir do universo do detalhe.

**AVISO AO RONALD:** o caso de origem prevê a correção de zero para um em dados de teste. Impacto em produção [nao verificado]. [nao verificado]

Sintaxe Python conferida por AST e diff sem erros de whitespace. RED executado, mutantes, suíte e contagem efetiva de consultas [nao verificado]. A sessão certifica esses portões. [nao verificado]

## 02/01 00:53 · sessao b96dd26b7861 · TEXTO-CRU-EM-COMANDO · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: leitura final e conferência do verde integral de r3 | onde: app/core/tests/test_smoke_texto_cru.py:21

1. Ponto anterior curado. A sonda exige o texto literal completo, com 11 ocorrências no Dashboard, 1 nos Turnos e 4 na TV. Escape duplo ou texto incompleto reduz essa contagem. app/core/tests/test_smoke_texto_cru.py:10-49.
2. A sonda pode passar com texto oculto ou cortado visualmente, pois usa `textContent`. A TV inclusive admite reticências. app/core/tests/test_smoke_texto_cru.py:21, app/templates/core/painel_tv.html:53,64,82.
3. r2 passou nas três partes, com uma omissão declarada (`skipped=1`). r3 passou nos 12 testes informados. Verde integral de r3 [nao verificado]. Anexo x_3_placar.txt:1-15. [nao verificado]
4. Os doze defeitos falharam, cada qual no teste esperado, segundo o placar. t10 e t11 confirmam a captura do escape duplo. Anexo x_3_placar.txt:5-18. [nao verificado]

Fila anterior de três pontos mantida. Anexo x_2_leitura_anterior.md, seção 5.

## 02/01 00:52 · sessao a42dd14bc6a8 · TEXTO-CRU-EM-COMANDO · sonda · origem=Code

RESUMO: achado | bloqueia 1 | fila 1 | proximo: repetir a sonda com arquivos de acesso disponíveis | onde: app/core/urls.py:44

**1. Números da sonda**
- Zero arquivos lidos, zero linhas examinadas e zero acessos registrados. [dado fornecido]
- Chrome, Safari, Firefox, Edge e demais navegadores: zero acessos observados em qualquer versão, inclusive abaixo dos limites indicados. [dado fornecido]
- Período coberto e dias sem acesso: [nao verificado]. A sonda não examinou nenhum arquivo.
- A ausência de acessos observados não prova que não existe TV antiga. [nao verificado]

**2. Rota e guarda**
- Exige usuário autenticado, ativo, superusuário ou com permissão `rbac_ver_painel_situacional`. app/core/views.py:776-780; app/colaboradores/mixins.py:348-366.
- Supervisão, DP e TI recebem essa permissão por padrão. Permissões efetivas em produção [nao verificado]. app/colaboradores/mixins.py:395-426.
- Encontrei uma única rota para a tela, com filtro opcional de empresa. app/core/urls.py:44; app/core/views.py:789-795.

**3. Compatibilidade**
- A sintaxe mais recente é `?.` (ES2020). Chrome 80, Safari 13.1, Firefox 74 e Edge 80, conforme os limites fornecidos. app/static/js/hasner-ui.js:66.
- Também existem `const`, funções de seta e template literals (ES2015), além das APIs `closest` e `NodeList.forEach`. app/static/js/hasner-ui.js:6-15,44,55-66.

**4. Divergência importante**
- Nesta cópia, o painel ainda é independente de `hasner-ui.js` e interpola texto diretamente no HTML. A correção descrita não consta da cópia examinada. app/templates/core/painel_tv.html:192-242.
- Se o arquivo falhar, a versão examinada não perde funcionalidades por essa dependência. Desacoplá-la custa zero linhas. app/templates/core/painel_tv.html:1-345.
- Na versão corrigida, caso dependa apenas de `hxEsc`, bastariam aproximadamente seis linhas de função local e a retirada da importação. [nao verificado]. Referência: app/static/js/hasner-ui.js:81-88.
- O próprio painel já usa `padStart` e `NodeList.forEach`, outro limite de compatibilidade para TVs antigas. app/templates/core/painel_tv.html:269,289,328-330.

**5. O que a medida não enxerga**
- TVs desligadas, navegadores instalados, acessos fora da amostra, falhas de JavaScript e sucesso da renderização. [nao verificado].

## 02/01 00:52 · sessao d6b9c7bbc4a4 · - · - · origem=Ronald (tmux)

RESUMO: achado | bloqueia 0 | fila 2 | proximo: repetir sonda com logs e conferir revisão implantada | onde: app/templates/core/painel_tv.html:141

**1. Números**

- Arquivos lidos: 0. Acessos registrados: 0. Versões desconhecidas: 0. (Dado raspado fornecido.)
- Chrome, Safari, Firefox e Edge abaixo dos limites indicados: 0 observados. (Dado raspado fornecido.)
- Período coberto e dias sem acesso: [nao verificado].
- Não houve acesso registrado. A ausência de acesso não prova que não existe TV antiga, especialmente porque nenhum arquivo foi lido. (Dado raspado fornecido.)

**2. Rota e guarda**

- Exige usuário autenticado, ativo, superusuário ou com permissão `ver_painel_situacional`. Supervisão, DP e TI recebem essa permissão por padrão. `app/core/views.py:776-780`, `app/colaboradores/mixins.py:348-426`.
- Nenhuma segunda rota encontrada para a mesma tela. `app/core/urls.py:44`, `app/core/views.py:903`.

**3. JavaScript**

- A sintaxe mais recente é `?.` (ES2020). Chrome 80, Safari 13.1, Firefox 74 e Edge 80. `app/static/js/hasner-ui.js:66` (versões fornecidas, confirmação independente [nao verificado]).
- Também usa `const`, funções seta, interpolação de strings, `closest` e `forEach`. São recursos anteriores. `app/static/js/hasner-ui.js:6-15,44-66`.

**4. Dependência e custo**

- A cópia examinada diverge da premissa. O painel tem JavaScript próprio e ainda não importa `hasner-ui.js`. Sua falha não afetaria esta versão. `app/templates/core/painel_tv.html:1-345`.
- Custo para manter a independência ao aplicar o escape: aproximadamente 6 linhas de função local e 4 interpolações alteradas. `app/static/js/hasner-ui.js:81-86`, `app/templates/core/painel_tv.html:220-236`.
- O painel também usa `padStart` e CSS Grid, cuja compatibilidade precisa ser considerada. `app/templates/core/painel_tv.html:34,328-330`.

**5. Limites da medida**

- TVs desligadas, navegadores reais, telas que renderizaram vazias, falhas de JavaScript e cobertura dos logs: [nao verificado].

## 02/01 00:52 · sessao f81398eb261f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: prova r_uniformes4 e conferir numstat | onde: app/colaboradores/views_uniformes.py:117

**1. Cura confirmada.** Com supervisor escolhido, a abertura automática exige simultaneamente visibilidade e pertencimento ao supervisor. Lista e Histórico compartilham essa regra. `views_uniformes.py:117`, `urls.py:10-13`.

Sem supervisor, o comando de abertura sai independentemente da existência do pedido. A gaveta exige o recorte autorizado e devolve 404 quando não encontra o pedido. `views_uniformes.py:117`, `services/uniformes.py:235`.

**2. Aberturas preservadas.** O recorte não restringe estado. Pedidos abertos, entregues e recusados continuam acessíveis para quem pode vê-los. `services/uniformes.py:60-67`.

Pedir novo, Pedir repetido, Separar, Entregar e Recusar preservam a volta e a escolha do supervisor. `views_uniformes.py:34-38`, `:140-161`.

**3. Consultas.** Para uma conta estável, a exigência já foi satisfeita ao entrar na página. O pior caso acrescenta quatro consultas, uma de Campo e três de perfil para gestor regional ou supervisor de posto. Supervisão acrescenta três, superusuário uma, escolha vazia nenhuma. `views_uniformes.py:48-51`, `mixins.py:150`, `:213`, `:252-265`, `:340-346`. Medição executada [nao verificado].

**4. Teste vermelho pela leitura.** O pedido `sem` perde a visibilidade após a mudança de empresa do colaborador. A linha antiga ainda produziria `abrir_url` preenchida, contrariando a igualdade esperada com `''`. `tests/test_uniformes.py:225-250`.

A junção do preparo preserva as cinco variáveis e suas inicializações. Nenhuma conferência desapareceu. `tests/test_uniformes.py:58-59`, `:250`.

**5. Tetos.** Contagem do anexo x_4_peca.patch:1: produto **40/40**, teste **70/70**. O `git diff --numstat HEAD~1` falhou porque a cópia não contém `.git`. Confirmação independente [nao verificado]. [nao verificado]

**Fila anterior**

- `q=` ou `pedido=` vazio ainda suspende a escolha guardada. `views_uniformes.py:52`.
- Navegação completa por mouse e teclado e futura peça 3 [nao verificado].

Resultado da prova `r_uniformes4` [nao verificado].

## 02/01 00:51 · sessao d52c415c6c7c · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: corrigir a confirmação dos lotes | onde: app/chamados/views_cobrar.py:504

**Bloqueios**

1. **Central — confirmação sem vínculo com a prévia.** O servidor confia no supervisor e nas referências enviados pelo formulário. Alterações nesses campos podem permitir validações fora da prévia exibida. app/templates/chamados/partials/_lote_preview.html:22-23; app/chamados/views_cobrar.py:503-505.
2. **Central e Resolver — mudança simultânea de dono.** Sob a trava, o escritor relê o posto da pessoa, mas utiliza os identificadores de postos obtidos antes da trava. Uma mudança de supervisor nesse intervalo pode passar despercebida. app/colaboradores/services/estrutura.py:267-270,319-328; app/chamados/services/validacao.py:1343-1357.

**Conferência dos 11 pontos**

1. A prévia da Central corrige referências, totais e classes pelo supervisor escolhido. Todos conserva a fila global. Mudança de dono anterior à leitura do envio é respeitada. A recusa aparece como “Caso nao encontrado no recorte do supervisor.” app/chamados/views_cobrar.py:467-476,504; app/chamados/services/validacao.py:1356; app/templates/chamados/partials/_lote_preview.html:7-9.
2. Na Resolver, o envelope assinado protege recorte, referências e identidade das respostas. Transferência de pessoa é conferida sob trava. Envelope antigo recebe 403 e “Abra a prévia novamente.” Resta o bloqueio 2. app/chamados/views_resolver.py:350-351,390-418; app/chamados/services/validacao.py:1351-1362.
3. **Lista pronta curada.** Divergência de posto aciona a consulta viva, usando o mesmo filtro da gaveta. Acrescenta uma consulta coletiva, sem consulta por linha. Tempo real [nao verificado]. app/chamados/services/resolver_lavrado.py:142-150; app/chamados/views_resolver.py:457-462,575-576.
4. **Justificativa curada.** `colab` dispensa a escolha guardada e efetivamente filtra a pessoa. Os demais endereços identificados usam parâmetros reconhecidos. Links genéricos da pauta semanal ainda herdam a escolha. app/templates/ponto/partials/painel_justificativa.html:86; app/chamados/views.py:859-869; app/pautas/semanal.py:137,186.
5. **Arquivados.** A consulta aplica supervisor. A reabertura recebe o campo, mas age pelo chamado individual exibido. A pílula conta arquivamento vigente e a gaveta inclui históricos e encerrados pela tranca, conforme seu contrato anterior. app/templates/chamados/partials/_busca_arquivados.html:73-85; app/chamados/views_arquivar.py:61-99,174-207; app/chamados/services/verbos.py:46-51.
6. **Fio.** A triagem procede. A troca do filtro conserva o fio identificado pelo nome e seu botão individual. A exclusão dessa cobrança consta do aval anterior. app/templates/chamados/painel_gestao.html:342-360,490-497; app/chamados/views_cobrar.py:140-145; app/docs/CORTES.md:4820.
7. **Chamadores antigos.** Os argumentos opcionais preservam os caminhos existentes:
   - Escritor de validação — porta JSON, intermediário da tela e IA. app/chamados/views_cobrar.py:374,492; app/core/views_ia.py:200.
   - Filas viva e lavrada — Gestão de campo, com entradas vazias e universo próprio. app/core/views_gestao_campo.py:81-83.
   - Montagem e apresentação — lavra, lista e gaveta. app/chamados/services/lista_resolver_lavrada.py:145; app/chamados/services/resolver.py:185; app/chamados/services/resolver_lavrado.py:186; app/chamados/views_resolver.py:207,491,575.
   - Recorte e donos — painel, placar, estrutura, supervisão, cadastro e furos diários. app/chamados/services/painel.py:134,214; app/chamados/views.py:997; app/colaboradores/services/estrutura.py:267,328,408,461,615; app/core/views_supervisao_campo.py:31,187; app/colaboradores/views.py:724; app/colaboradores/mixins.py:232; app/escala/services/furos_diarios.py:144.
8. **Placar.** H1, H2 e H4 pegam prévia, envio e campo oculto. H6–H9 pegam transferência, envelope antigo, escritor e lavra. H10–H12 pegam link e arquivo. Os ensaios correspondem aos testes. app/chamados/tests/test_supervisor_grudado.py:43,154,168; app/chamados/tests/test_resolver_validacao_lote.py:94,101,217; app/chamados/tests/test_f9_busca_historico.py:53; x_6_placar.txt:33-44.
   - H3 e H5 morreram na repetição correta. O teste exige a URL com supervisor e a exceção do HTMX. app/chamados/tests/test_fila_validar_lote.py:425-434; x_6_placar.txt:45-49.
9. **Relógio.** Retirada correta. A classe inteira agora tem `freeze_time`. app/chamados/tests/test_f9_busca_historico.py:16; app/core/tests/testes_sem_relogio.txt:74-76.
10. **Teto.** Contagem das linhas acrescentadas no x_2 fornecido: 150 de produto e 260 de teste. X_7 já está incluído. Mensagem do commit, hash efetivo e numstat do Git [nao verificado], pois a cópia veio sem `.git`. [nao verificado]
11. **Virada do relógio.** Troca correta. O temporizador dispara na fronteira dos 120 segundos. O dublê responde somente ao endereço exato com `null`, que o placar aceita sem alterar números. As verificações de navegação e erros continuam. app/templates/chamados/painel_gestao.html:276-279,328-333; app/chamados/tests/test_smoke_central_abre_resolver.py:63-87; app/core/tests/smoke_feriado_chromium.js:303; x_6_placar.txt:50-53.

**Fila (8)**

- Permanecem os cinco registros da leitura anterior, com o teto do patch agora conferido. x_3_leitura_anterior.md.
- Fio aberto, conforme triagem. app/templates/chamados/painel_gestao.html:490.
- Arquivados: conferir a reabertura após transferência e esclarecer a diferença de universos da pílula e gaveta. app/chamados/views_arquivar.py:61-99,184-207.
- Resolver: quando toda a seleção sai do recorte antes da prévia, o texto fica vazio, sem explicar a recusa. app/templates/chamados/partials/_js_resolver.html:497-498.

Ocorrência em produção e reexecução independente dos testes [nao verificado]. [nao verificado]

## 02/01 00:50 · sessao 2b43de37015b · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/colaboradores/tests/test_smoke_calendario_periodo.py:111

Cura entregue na cópia, sem commit. HEAD permanece `19fbde40368a19c085a501707eda646cf5a7c11f`.

## Decisões atendidas

| Decisão | Implementação |
|---|---|
| C-1 | Destinos e título produzidos pelo serviço. Campos legados preservados. `app/colaboradores/services/calendario.py:1044–1064,1145–1162` |
| C-2 | Setas avançam conforme o período aceso. `app/colaboradores/services/calendario.py:1053–1064` |
| C-3 | Quinzena e Semana recebem o dia de entrada adequado. `app/colaboradores/services/calendario.py:1153` |
| C-4 | Semana conserva o mês da data de referência. `app/colaboradores/services/calendario.py:424–433,1136` |
| C-5 | Títulos dos intervalos e Março com cedilha. `app/colaboradores/services/calendario.py:1149,1155–1162` |
| C-6 | Seis links com `href`, medida da casa e modo aceso em azul. `app/templates/colaboradores/calendario_partial.html:41–68` |
| C-7 | Letra uniforme na legenda, preservadas cores, ordem, palavras e dicas. `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28` |
| C-8 | Grade e cálculo dos dias intactos no diff. `app/templates/colaboradores/partials/_calendario_grade.html:75`, `app/colaboradores/services/calendario.py:997,1106` |
| C-9 e C-10 | T5 a T9 implementados, com trechos discriminados abaixo. |

## T5 a T9 — segundo commit [nao verificado]

| Defeito | Trecho exato de produto | RED e mutante |
|---|---|---|
| T5 | `app/colaboradores/services/calendario.py:1164` | Restaurar `GET.get('dia')` para Quinzena. `test_volta_calendario_chamado.py:138` detecta a volta com dia herdado incorreto. |
| T6 | `app/templates/core/_drawer_generico.html:194,201–204` | Suprimir a verificação de `r.ok`. `test_smoke_calendario_periodo.py:116` cobra aviso em 403 e 500 e nova tentativa. |
| T7 | `app/templates/colaboradores/partials/painel_colaborador.html:56` | Restaurar `{{ mes_atual }}`. `test_volta_calendario_chamado.py:123` cobra o nome Espelho. |
| T8 | `app/templates/chamados/partials/_resolver_pessoa.html:229` | Restaurar o título externo dependente do período. `test_calendario_na_gaveta.py:110` cobra Espelho na Resolver. |
| T9 | `app/colaboradores/services/calendario.py:1163` e `app/templates/colaboradores/calendario_partial.html:76` | Retirar `and tem_lote`. `test_calendario_na_gaveta.py:115` cobra ausência do lote sem dia selecionável. |

## Dez defeitos a plantar

| Mutante | Teste que deve capturá-lo | [nao verificado]
|---|---|
| 1. Seta de Quinzena pede Mês. | `test_smoke_calendario_periodo.py:111` |
| 2. Seta de Semana anda um mês. | `test_smoke_calendario_periodo.py:111` |
| 3. Semana anda seis dias. | `test_cal_competencia_nucleo.py:88` |
| 4. Semana guarda o mês da segunda-feira. | `test_smoke_calendario_periodo.py:111` |
| 5. Quinzena fixa `dia=1`. | `test_smoke_calendario_periodo.py:111` |
| 6. Semana usa o dia atual em outro mês. | `test_smoke_calendario_periodo.py:111` |
| 7. Datas livres conservam `modo=custom` nas setas. | `test_cal_competencia_nucleo.py:101` |
| 8. Competência perde seu modo nas setas. | `test_cal_competencia_nucleo.py:106` |
| 9. Retirar `href` dos controles. | `test_smoke_calendario_periodo.py:111` |
| 10. Trocar a palavra Hora extra na legenda. | `test_legenda_calendario.py:14` |

Mutantes descritos para plantio e certificação pelo Code [nao verificado].

## Tetos

Contagem pelo `git diff --numstat HEAD`, incluindo separadamente as 117 linhas do arquivo novo mediante `git diff --no-index`.

| | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça principal | 64/100 | 150/150 |
| T5–T9 | 10/20 | 30/30 |
| Total | **74/120** | **180/180** |

Composição do teste novo em `app/colaboradores/tests/test_smoke_calendario_periodo.py:1–117`. T6 ocupa as linhas 44–51, 55 e 115–117.

## Verificação pendente

- A matriz de navegador contempla as 16 combinações de casca, resolução, porta e gesto. A segunda casca é exercitada mediante troca do template pai no teste. `app/colaboradores/tests/test_smoke_calendario_periodo.py:95–114`.
- A guarda dos dias e números compara Mês e Competência com as respectivas janelas em datas livres. `app/colaboradores/tests/test_cal_competencia_nucleo.py:113`.
- AST dos seis arquivos Python e `git diff --check` conferidos. Sintaxe JavaScript, RED executado, mutantes, Chromium e suíte [nao verificado]. O executável Node não está disponível na cópia. [nao verificado]

**LEI-AKITA:** origem=app/colaboradores/services/calendario.py:1053, testemunha=contexto_calendario, RED=app/colaboradores/tests/test_smoke_calendario_periodo.py:111, quem-mais-le=ficha completa, gaveta, Resolver, Furos e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

Perguntas de lei: 0.

## 02/01 00:50 · sessao b8eb8f2bab98 · PIRAMIDE-DOS-JUIZES · sonda · origem=Code

RESUMO: achado | fila 1 | proximo: ajustar a exibição dos botões ao direito de editar férias | onde: app/templates/ferias/saldo.html:46 e :70

**1. Contas ativas — dado raspado fornecido**

| Grupo | Contas |
|---|---:|
| Vê e edita | 26 |
| Só o próprio saldo | 719 |
| Não abre | 6 |
| **Total** | **751** |

Conferência: 26 + 719 + 6 = 751. Soma exata. Banco [nao verificado].

**2. Contas que veriam botões sem direito**
- Vê qualquer pessoa: **0**. Só o próprio saldo: **263**, sendo 260 com Agendar e 3 com Cancelar. Dado raspado, `app/templates/ferias/saldo.html:46` e `:70`.
- Dessas 263, **223 já entraram** e 40 nunca entraram. Das 719, 556 já entraram e 163 nunca entraram. Dado raspado, histórico independente [nao verificado].

**3. Caminhos para a tela**
- Links nos formulários de criação de período e agendamento (`app/templates/ferias/criar_periodo.html:28`, `app/templates/ferias/agendar.html:31`).
- Link e endereço nas mensagens de ausência derivada de férias (`app/templates/ponto/partials/painel_ausencia.html:175`, `app/ponto/services/ausencia.py:157` e `:163`). O painel exige `ver_ausencias` (`app/ponto/views.py:2108`).
- Endereço enviado na notificação ao DP quando o colaborador recusa férias (`app/ferias/views.py:1012`). O clique na notificação web abre a aplicação (`app/static/sw.js:102`).
- Redirecionamentos de criação, agendamento e cancelamento (`app/ferias/views.py:148`, `:242`, `:305`, `:331`, `:365`, `:368`).
- Correções administrativas e edição de agendamento (`app/ferias/views.py:387`, `:435`, `:498`, `:722`).
- Edição, exclusão de período, envio para confirmação e venda de dias (`app/ferias/views.py:910`, `:911`, `:933`, `:934`, `:951`, `:960`, `:979`, `:1030`, `:1045`).
- A lista de férias abre uma gaveta (`app/templates/ferias/lista.html:81`).
- Colaborador comum, no celular ou computador, não tem link no painel web. Resta o endereço direto, sujeito ao acesso da plataforma (`app/core/tests/test_dashboard_colab_sem_ferias_beneficios.py:37` e `:48`, `app/templates/base.html:195`, `app/core/middleware.py:309`). App nativo [nao verificado].

**4. Clique sem direito**
- **Agendar:** retorna ao painel inicial, sem mensagem de recusa (`app/ferias/views.py:290`).
- **Cancelar:** pergunta “Cancelar este agendamento?”. Confirmado, retorna à lista de férias, que também recusa e manda ao painel inicial (`app/templates/ferias/saldo.html:72`, `app/ferias/views.py:350` e `:25`).
- Ambas as portas exigem `editar_ferias` antes de alterar férias. Nenhuma exceção encontrada nessas duas portas (`app/colaboradores/mixins.py:348`, `app/ferias/views.py:290` e `:350`).
- A própria abertura do saldo pode gravar atualização automática de status e dias de direito (`app/ferias/views.py:124`, `app/ferias/services.py:399`).

**5. Limites da medida**
- Visitas efetivas ao saldo, cliques, recusas ocorridas, aparelhos utilizados e gravações reais [nao verificado].
- A medida não contou o botão Novo período, também exibido sem verificar o direito de edição (`app/templates/ferias/saldo.html:10`, `app/ferias/views.py:134`).

## 02/01 00:48 · sessao 8d2b9e86a864 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: bloqueio verdadeiro, cura cabe no teto | proximo: reduzir | onde: app/colaboradores/views_uniformes.py:117

**1. Mesma classe? Sim.** Abertura automática fora do recorte.

- x_2: “a gaveta exibe B”, apesar da escolha de A (x_2_leitura_anterior.md:5).
- x_1: “A consulta nova ignora o recorte autorizado” (x_1_leitura_da_volta.md:17).

**2. O ponto é verdadeiro.** A conta de Supervisão recebe `ver_postos` por padrão, mas vê somente as empresas dos seus setores ativos (app/colaboradores/mixins.py:217, :395; app/colaboradores/signals.py:30).
Entra pela pílula do Painel Situacional (app/colaboradores/views.py:3056; app/colaboradores/services/uniformes.py:263). Campo é barrado (app/colaboradores/services/uniformes.py:38).
Antes, o comando saía para qualquer número. Agora revela a existência do pedido e sua pertinência ao supervisor escolhido (app/colaboradores/views_uniformes.py:117; app/templates/colaboradores/uniformes/lista.html:48).
Contas efetivamente atingidas em produção [nao verificado].

**3. Quanto afeta?** Revela existência e pertinência. A gaveta, os atos e a foto continuam protegidos pelo recorte autorizado (app/colaboradores/services/uniformes.py:93, :147, :235; app/colaboradores/views_uniformes.py:260).
Colaboradores atingidos e minutos por competência em produção [nao verificado].

**4. Cabe no teto? Sim.**

- A troca proposta cura o ponto e preserva toda abertura autorizada, inclusive de pedidos encerrados (app/colaboradores/services/uniformes.py:60, :235).
- A busca do pedido continua sendo uma consulta. Na Supervisão, acrescenta três consultas à versão atual, uma de Campo e duas de perfil. Para superusuário, acrescenta uma. Sem supervisor escolhido, nenhuma (app/colaboradores/mixins.py:150, :213, :252, :340). Medição executada [nao verificado].
- O import continua usado em `PedidoUniforme.MOTIVOS` (app/colaboradores/views_uniformes.py:193).
- Teste: substituir literalmente a linha app/colaboradores/tests/test_uniformes.py:251 por:

```python
self.assertEqual((self.client.get(reverse('colaboradores:uniformes_gaveta', args=[pk])).status_code, self.client.get(reverse('colaboradores:uniformes'), {'pedido': pk, 'supervisor_id': 'sem'}).context['abrir_url']), (404, ''))
```

Preserva a conferência anterior e acrescenta a da abertura, mantendo 40/40 e 70/70 segundo a contagem fornecida (x_1_leitura_da_volta.md:23). Execução [nao verificado].

**5. DECIDIDO PELA LEI CLAUDE.md:231 — reduzir | contestável.** A troca elimina a revelação indevida dentro do teto autorizado (app/colaboradores/views_uniformes.py:117; x_3_aval.txt:2). A prova cabe na linha existente, sem ampliar permissões (app/colaboradores/tests/test_uniformes.py:251).

## 02/01 00:47 · sessao 97ab131ae791 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: pousar lote (1) | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:7

1. Sim. As quatro perguntas e os cinco destinos correspondem integralmente ao aval (`ADR 0004:15-26`, `x_2_aval.txt:5`).
2. Nenhuma regra, passo, portão ou meta adicional (`ADR 0004:9-29`).
3. Sim. `tranca_viva` devolve as trancas vigentes e `competencia_trancada` devolve um booleano (`app/ponto/services/fechamento.py:1855-1869`).
4. Sem contradição com o restante do ADR (`ADR 0004:48-76`).
5. Teto respeitado: 24 linhas acrescentadas, de 30 permitidas (`x_1_secao.patch:5`, `x_2_aval.txt:15`).

Fila 1: o corte citado em `ADR 0004:11` não foi localizado em `app/docs/CORTES.md`. O aval fornecido confirma seu conteúdo (`x_2_aval.txt:1-5`). Registro do corte [nao verificado].

## 02/01 00:39 · sessao 3c9a0a79c605 · PIRAMIDE-DOS-JUIZES · sonda · origem=Code

RESUMO: achado | fila M | proximo: medir decisões dos leitores | onde: app/chamados/rejuncao.py:83

**1. Os números** — dado raspado fornecido, arquivo da sonda [nao verificado].

| Grupo | Inteiro | Fortes |
|---|---:|---:|
| Vivos | 7.684 | 7.684 |
| Iguais | 6.700 | 6.700 |
| Dia diferente | 0 | 0 |
| Só a lista responde | 0 | 0 |
| Só `dia_do_fato` responde | 657 | 61 |
| Nenhuma responde | 327 | 923 |
| Soma conferida | 7.684 | 7.684 |

**2. As causas** — a lista lê a chave declarada. O juiz começa pela célula e desce até os carimbos (app/chamados/catalogo/modulos.py:241; app/chamados/juizes.py:92).

- **6.700 iguais:** 6.667 pela célula e 33 pela chave do catálogo. Distribuição por módulo [nao verificado].
- `disputa_supervisao`: 296 pela menor data das perguntas, 47 pela célula e 15 por carimbo fraco. `disputa_supervisao_manual`: 33 pelas perguntas, 9 pela célula e 1 por `data_turno`. Ambas têm chave de catálogo nula (app/chamados/catalogo/modulos.py:142; app/chamados/juizes.py:61; app/chamados/juizes.py:124).
- `gps_fora_geofence` (241) e `gps_ausente` (11): dia da batida identificada. O catálogo deixa a chave nula de propósito (app/ponto/services/geofence.py:344; app/chamados/catalogo/modulos.py:49; app/chamados/juizes.py:53).
- `justificativa_colab` (4): dia da célula, embora o módulo declare chave nula (app/chamados/catalogo/modulos.py:190; app/chamados/juizes.py:105).
- Dos 327 sem resposta, **18 são cadastro**: 12 `sem_previsao_escala`, com início vazio, e 6 `geofence`, revisão de vínculo sem dia próprio. O início do período representa o defeito cadastral (app/chamados/catalogo/modulos.py:126; app/chamados/catalogo/modulos.py:164; app/ponto/management/commands/detectar_ausencias.py:231).
- Outros 16 têm `data_turno` vazio: 14 `batida_fora_escala_leve` e 2 `turno_aberto_24h` (app/chamados/catalogo/modulos.py:109; app/chamados/catalogo/modulos.py:168).
- Os 293 restantes têm chave nula e nenhum degrau encontrado: `chamados` 281, `ping_geo_fora` 4, `gps_fora_geofence` 3, `agenda_dia` 2, `beneficio`, `gps_ausente` e `acesso_bloqueado` 1 cada (app/chamados/catalogo/modulos.py:147; app/chamados/catalogo/modulos.py:187; app/chamados/catalogo/modulos.py:195).

**3. Quem lê a lista**

- Rejunção e vigia descartam 597 vivos sem célula cujo juiz inteiro encontra dia. Existência da célula a ligar [nao verificado]. (app/chamados/rejuncao.py:83).
- Validação da resolvedora permite a passagem por falta de data declarada. Até 653 vivos de escopo DIA entram nessa diferença. Costuras erradas [nao verificado]. (app/chamados/juizes.py:2614).
- Cobrança exclui por falta de data. Os 252 GPS já ficam fora da cobrança em massa por natureza. Impacto nos outros 405 [nao verificado]. (app/chamados/services/cobranca_folha.py:65; app/chamados/catalogo/natureza.py:18; app/chamados/views_cobrar.py:177).
- Repasse pode deixar passar dia reservado à lista do admin por desconhecer a data. Ocorrências efetivas [nao verificado]. (app/chamados/services/disputa_emissao.py:1044).
- Cobrança de marcos e leitura da ata restringem-se a `batida_ausente`. Nenhum dos 657 pertence ao módulo (app/chamados/services/disputa_emissao.py:833; app/chamados/services/disputa_emissao.py:1344).
- Diagnóstico de pergunta no app restringe-se aos módulos de cobrança isentável. Nenhum dos 657 pertence a eles (app/chamados/services/pergunta_no_app.py:241; app/chamados/catalogo/modulos.py:257).
- Cobertura passada já reconhece os 60 pela célula. Perde os outros 597 na seleção por dia. Fechamentos afetados [nao verificado]. (app/ponto/services/cobertura.py:235).
- Mapa de divergência omite datas sem chave da sua métrica. Não decide chamados (app/ponto/management/commands/mapa_divergencia.py:293).
- Detector de ausências usa a data na referência da nota. O próprio `dia_do_fato` também lê o catálogo (app/ponto/management/commands/detectar_ausencias.py:573; app/chamados/juizes.py:120).

**4. As duas saídas** (contagens do dado raspado, fonte app/chamados/juizes.py:92).

- **(a)** Só `dia_do_fato`: 657 ganham data no modo inteiro, ou 61 no forte. Zero trocam de data.
- **(b)** Duas perguntas explícitas — «Qual data foi declarada?» e «De qual dia trata o fato?». Preserva as respostas atuais e explicita a diferença nos mesmos 657 vivos, dos quais 596 dependem dos degraus inferiores.

**5. Limites:** correção real das datas, quantidade de dias dentro de cada disputa, decisões efetivamente alteradas, chamados encerrados e distribuição por módulo dos iguais [nao verificado]. O `git grep` não funcionou porque a cópia não contém repositório Git. Conferi os leitores com `rg`, incluindo importações com apelidos.

## 02/01 00:39 · sessao b15f2950eef7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: respeitar o recorte autorizado na abertura | onde: app/colaboradores/views_uniformes.py:117

**1. A volta**

- Pedir repetido está curado. Separar, Entregar e Recusar continuam abrindo a gaveta quando o pedido pertence ao supervisor escolhido, inclusive após encerramento. `app/colaboradores/views_uniformes.py:117`, `:140`, `:146`.
- Cancelar não é um ato de Uniformes. Fechar a gaveta continua disponível. `app/colaboradores/views_uniformes.py:156`, `app/templates/core/_drawer_generico.html:100`.
- Lista e Histórico usam a mesma regra. `app/colaboradores/urls.py:10`, `:12`.

**2. Aviso e casos extremos**

- Aviso sem supervisor explícito ignora a escolha guardada e abre a gaveta normalmente. `app/core/filtro.py:79`.
- Pedido inexistente, com supervisor escolhido, não abre. Sem escolha, tenta abrir e recebe 404. `app/colaboradores/views_uniformes.py:117`, `app/colaboradores/services/uniformes.py:235`.
- Pedido sem posto ou sem dono abre com `sem` ou escolha vazia. Com supervisor nominal, fica fechado. `app/colaboradores/views_uniformes.py:56`.

**3. Regressão encontrada**

- A consulta nova ignora o recorte autorizado. A presença do comando de abertura revela a existência e pertinência de um pedido fora da visibilidade da conta. A gaveta propriamente dita continua protegida. `app/colaboradores/views_uniformes.py:117`, `:133`.
- Uma consulta adicional somente quando há pedido no endereço e supervisor escolhido. Foto e PDF conservam suas regras. `app/colaboradores/views_uniformes.py:50`, `:71`, `:117`, `:253`.

**4. Testes e teto** [nao verificado]

- Nenhuma conferência anterior desapareceu. As igualdades foram reunidas e os três caminhos novos foram acrescentados. `app/colaboradores/tests/test_uniformes.py:56`, `:87`, `:319`.
- Contagem manual de x_1 fornecido: produto **40/40**, teste **70/70**. Numstat independente [nao verificado]. [nao verificado]
- Resultado da prova x_5 [nao verificado].

**Fila anterior**

- `q=` ou `pedido=` vazio suspende a escolha guardada. `app/colaboradores/views_uniformes.py:52`.
- Navegação completa por mouse e teclado e futura peça 3 [nao verificado].

## 02/01 00:38 · sessao 2f49eb32e2f1 · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: conferir as duas curas e os treze defeitos plantados | onde: app/core/tests/test_gestao_campo_uniformes.py:65

**As doze decisões**

- S-1 — Cumpre. Modo campo separado, direitos antigos preservados. `app/colaboradores/services/uniformes.py:39`
- S-2 — Cumpre. Recorte pelo posto do pedido, inclusive foto e endereço direto. `app/colaboradores/services/uniformes.py:76,284`
- S-3 — Cumpre. Campos completos, separados primeiro, ordenação por antiguidade e leitura em lote. `app/colaboradores/services/uniformes.py:283-307`
- S-4 — Cumpre. Meu dia conta separados pelo mesmo recorte. `app/core/views_gestao_campo.py:77`
- S-5 — Cumpre. Entrega única, repetição inofensiva e recusa antes da separação. `app/colaboradores/services/uniformes.py:194-219`
- S-6 — Cumpre. Pessoa ativa, ficha e vínculo conferidos novamente sob trava. Duplicidade em outro posto recebe mensagem genérica. `app/colaboradores/services/uniformes.py:80-130`
- S-7 — Cumpre. Posto travado antes da pessoa, dono relido antes da gravação. `app/colaboradores/services/uniformes.py:102,187-193`
- S-8 — Cumpre. Separar, recusar e cadastrar peças exigem os direitos da central. `app/colaboradores/services/uniformes.py:227-248`
- S-9 — Cumpre. Nome da pessoa ligada ao login, com leitura em lote. `app/colaboradores/services/uniformes.py:274-286`
- S-10 — Cumpre. Endereços novos, POST para gravar, direito e carimbo conferidos. `app/core/views_campo_uniformes.py:12-52`
- S-11 — Cumpre no desenho. Três colunas iguais e controles de 44 px. Execução a 375 [nao verificado]. `app/templates/core/gestao_campo.html:6`
- S-12 — Cumpre pelo patch fornecido. Alterações compartilhadas limitadas à navegação, contagem e rotas. `app/core/urls.py:34-38`

**Demais conferências**

- Central — Lista, PDF e histórico preservam filtros e ordenação. Gaveta e pílula conservam o recorte antigo. `app/colaboradores/views_uniformes.py:47-75,129-133`, `app/colaboradores/services/uniformes.py:307-316`
- Pessoa — Meus uniformes, Recebi e foto própria preservam mensagens, sequência das operações, recusas e redirecionamento. `app/colaboradores/views_uniformes.py:222-269`
- Travas — Campo usa posto → pessoa → pedido. Troca de supervisor trava o mesmo posto. Transferência usa empresa → pessoa → escala. Central separa e entrega travando o pedido. Nenhuma espera circular identificada nesses caminhos. `app/colaboradores/services/estrutura.py:317`, `app/colaboradores/views.py:777`, `app/colaboradores/services/vinculo.py:1242`, `app/colaboradores/services/uniformes.py:193`
- Transferência durante Pedir — Relê ficha e vínculo. Mudança para posto fora do recorte ou do conjunto travado resulta em 404. `app/colaboradores/services/uniformes.py:104-119`
- Transferência durante Entreguei — Continua permitido ao dono do posto original do pedido. `app/colaboradores/services/uniformes.py:185-193`
- Aviso — Um disparo após commit, inclusive pelo supervisor. Recebimento efetivo no aparelho [nao verificado]. `app/colaboradores/services/uniformes.py:215-219`
- Autoria — Gaveta mostra todos os autores. PDF e histórico mostram quem pediu. Central sem pessoa conserva nome completo ou usuário. Desligamento conserva a ligação do login pessoal. `app/colaboradores/services/uniformes.py:274-286`, `app/core/credenciais.py:192-200`
- Foto — Titular, central autorizada e dono atual do posto pelas respectivas portas. `@never_cache`, sem armazenamento novo pelo service worker. Antigo dono recebe 404 na próxima consulta. `app/colaboradores/views_uniformes.py:255-279`, `app/static/sw.js:78-82`
- Casos especiais — Posto inativo e pedido sem posto somem do campo. Peça desativada e pessoa afastada permanecem nos pedidos existentes, mas saem das opções de Pedir. `app/colaboradores/services/estrutura.py:249,462`, `app/core/views_campo_uniformes.py:21`, `app/colaboradores/services/uniformes.py:284`
- Consultas — Crescimento previsto de 0 entre poucas e 100 pessoas. Meu dia ganha uma consulta com postos e zero sem postos. Medição executada [nao verificado]. `app/core/tests/test_gestao_campo_uniformes.py:180-189`, `app/core/views_gestao_campo.py:57,77`

**Fila da obra**

1. Histórico da Gestão de campo ainda não recolhe os atos de Uniformes. `app/core/atos_de_gestao.py:580-592`
2. Formulários funcionam sem JavaScript, mas o aviso fica oculto. A sonda de 375 não percorre uma recusa. `app/templates/core/_gestao_campo_uniformes.html:19-29`, `app/templates/base_app.html:92`, `app/templates/base.html:328`
3. Cobertura adicional da transferência durante a trava e de dois toques realmente simultâneos no campo. Os testes novos simulam a troca do supervisor e fazem toques sequenciais. `app/core/tests/test_gestao_campo_uniformes.py:117-159`

**Prova e teto**

- Os treze defeitos têm conferências correspondentes no código dos testes. Queda efetiva pelo motivo correto [nao verificado]. `app/core/tests/test_gestao_campo_uniformes.py:65-213`
- Nenhuma conferência antiga retirada no patch fornecido. `app/colaboradores/tests/test_uniformes_pessoa.py:52-79`
- Teto pelo patch anexado, **200/200 de produto e 220/220 de teste**. Confirmação por `git diff --numstat HEAD` [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- Os três anexos solicitados foram lidos pelo conteúdo fornecido na mensagem. A existência local deles [nao verificado].

Verde nesta leitura. Aprovação da sessão condicionada à prova que ainda roda. [nao verificado]

## 02/01 00:38 · sessao 9bb6d18d1c3b · GESTAO-DE-CAMPO-CELULAR · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir leitura concorrente e conferir os defeitos plantados | onde: app/core/views_gestao_campo.py:137

**Decisões**
- V-1. Cumpre. Uma função em lote, usada nas três portas. app/ponto/services/geofence.py:105
- V-2. Cumpre os filtros pedidos, dependendo da integridade do histórico. app/ponto/services/geofence.py:109
- V-3. Cumpre mediana, arredondamento, quantidade, dias e concentração. app/ponto/services/geofence.py:128
- V-4. Cumpre os quatro casos. app/ponto/services/geofence.py:138
- V-5. Cumpre quadro, textos, mapa e destaque de pessoa única. app/templates/core/gestao_campo.html:22
- V-6. Cumpre marca curta e leitura em lote. app/templates/core/gestao_campo.html:67
- V-7. Cumpre POST, confirmação, trava, releitura e comparação em metros inteiros. app/core/views_gestao_campo.py:172
- V-8. Cumpre gravação exclusiva das coordenadas e trilha atômica. app/core/views_gestao_campo.py:189
- V-9. Cumpre dois toques com a mesma amostra. app/core/tests/test_gestao_campo.py:343
- V-10. **Bloqueio 1.** Na leitura, o dono pode mudar entre o recorte e `postos_e_donos`, que já carrega o novo dono, mas as telas ignoram essa informação. app/core/views_gestao_campo.py:137,157; app/core/views_supervisao_campo.py:30
- V-11. Cumpre portas somente de leitura e aumento de um no teto. app/core/tests/test_gestao_campo.py:249,263
- V-12. Cumpre. Grava a mediana refeita pelo servidor. app/core/views_gestao_campo.py:190

**Conferências**
- Sem ficha ou desligada, entra somente com posto efetivo. Admitida recentemente entra se ativa e elegível. Ordem de substituição sem posto efetivo fica fora. app/ponto/services/geofence.py:115
- Histórico ausente pode atribuir batidas antigas ao posto atual. Inclusive há uma porta que omite histórico quando os textos dos dois postos coincidem. app/colaboradores/views.py:450; app/colaboradores/services/historico_vinculo.py:10
- O histórico guarda data informada e data de registro separadamente. Transferências normais usam hoje. Data retroativa anterior ao intervalo ou futura escapa do filtro. app/colaboradores/models.py:579,586; app/colaboradores/views.py:1697
- Os 30 dias são uma janela móvel de 720 horas. Dias distintos e datas do histórico usam o fuso de São Paulo. app/ponto/services/geofence.py:108,126; app/config/settings/base.py:95
- Ato relê dono e posto ativo sob trava. Comprovante vazio, adulterado ou de outro posto é recusado. Posto sem pino pode ser validado. app/core/views_gestao_campo.py:179; app/ponto/services/geofence.py:138
- A trilha estrita participa da transação. A revisão GPS acontece após o commit. Há também o sinal síncrono de revalidação de disputas enquanto a trava está presa. app/core/observ.py:110,136; app/ponto/signals.py:348; app/colaboradores/signals.py:49
- A cura usa o posto de cada ocorrência e preserva chamado que ainda acusa. app/ponto/services/geofence.py:486,511
- Consultas adicionais: uma na lista com 100 postos e uma no detalhe. Existe índice de timestamp. Plano efetivamente escolhido [nao verificado]. app/ponto/models.py:113; app/ponto/tests/test_lugar_da_equipe.py:30
- Botão funciona com o mapa indisponível ou `L` ausente, desde que o JS próprio carregue. app/static/js/gestao-campo-lugar.js:2
- Ambas as cascas recebem o JS. O SW não grava essas páginas no cache e os estáticos de produção têm hash. Aplicativo instalado [nao verificado]. app/templates/base.html:392; app/templates/base_app.html:142; app/static/sw.js:45; app/config/settings/saas.py:111
- Coordenadas ficam na trilha exigida. O sinal registra ID e eventual exceção. Conteúdo dos logs reais [nao verificado]. app/core/views_gestao_campo.py:191; app/ponto/signals.py:339

**Prova e teto**
- **Bloqueio 2.** O teste de mudança de dono cria o vínculo dentro da transação que o próprio 404 desfaz. A leitura seguinte espera 404 com a transferência já revertida. app/core/tests/test_gestao_campo.py:313; app/core/views_gestao_campo.py:178
- **Bloqueio 3.** Falta teste de comprovante inválido em posto próprio para demonstrar que a assinatura é indispensável. Resultado do defeito plantado v14 e dos demais [nao verificado]. app/core/tests/test_gestao_campo.py:301,343
- Nenhuma conferência anterior aparece removida no patch fornecido. Teto de consultas passou de 14/15 para 15/16. app/core/tests/test_gestao_campo.py:249
- Pelo patch fornecido, produto **157/190** e teste **210/210**. Conferência por `git diff --numstat HEAD` [nao verificado]. [nao verificado]

**Fila da obra**
1. Histórico incompleto ou com data fora da janela. app/ponto/services/geofence.py:109
2. Distância inteira permite deslocamento físico entre 50 e 51 metros. app/ponto/services/geofence.py:102
3. Formulário antigo da central pode regravar o pino anterior. app/colaboradores/views.py:1051,1071

**Medida antes da subida**
- Usar `lugares_da_equipe(postos, agora)` para contar a/b/c/d e cronometrar `gestao_campo_postos`. app/ponto/services/geofence.py:105; app/core/views_gestao_campo.py:133
- `reavaliar_chamados_geofence(..., aplicar=False)` conta perda de premissa, mas ainda relê os pinos do banco. Falta permitir o pino proposto em memória para a medida exigida. app/ponto/services/geofence.py:473,488,517
- Quantidades, tempos e resultados da pista [nao verificado].

## 02/01 00:36 · sessao e178d086c69f · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: lotes (1) e (6) nas brechas | onde: x_1_aval.txt:13 (anexo fornecido) [nao verificado]

**a) Conferência por lote**

- (1) Verde. O objetivo complementa o desenho vigente. ADR/0004-piramide-dos-juizes-camada-aberta.md:17.
- (2) Verde. A unificação preserva os efeitos distintos para folha e cobrança. app/ponto/turnos.py:2733,3027.
- (3) Verde. O novo juiz resolve pergunta expressamente sem autoridade. app/core/juizes.py:378,520.
- (4) Verde. A aposentadoria está expressamente autorizada. x_1_aval.txt:8,11. [nao verificado]
- (5) Verde. As retiradas e a declaração nova têm aval literal. x_1_aval.txt:9,11. [nao verificado]
- (6) Verde. O envelope de leitura é o previsto pela casa. .claude/skills/codex-e-agentes/SKILL.md:19.

**b) Impacto**

Nenhum lote autoriza mudança de valor pago, gravado de competência exportada, migration ou motor. O N4 altera o momento do aviso e seu carimbo de envio. x_1_aval.txt:16; app/ponto/management/commands/escalonar_chamados_supervisao.py:169,178. Impacto efetivo em produção [nao verificado].

**c) Janela comercial**

Não contraria L-060 nem L-101. O comando é classificado como alerta, roda a cada cinco minutos e preserva o SLA do N1. app/docs/LEIS.md:96,129; app/config/crons.py:425,2411; app/chamados/catalogo/motor.py:76.
A cura também fecha FERI-11. app/docs/BACKLOG.md:3413.

**Observação 1.** Converter somente a janela N4 para Brasília. `agora` também serve ao silêncio, idade, SLA e carimbos dos cinco níveis. app/ponto/management/commands/escalonar_chamados_supervisao.py:47,65,90,97,104,139,159,162,178,194.

**d) Porta antiga**

Único chamador encontrado fora dos testes: `diff_e3_sombra.py:144`. O comparador consta como instrumento de uma vez. app/config/crons.py:918.
**Observação 2.** A proibição da Folha independe da existência da função. O selo examina nomes, imports e atributos por AST. app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21,48. Adaptar também o teste que usa `mock.patch`. app/chamados/tests/test_e3_leitores_c17_chamadores.py:194.

**e) Lista certa**

**Observação 3.** A guarda usa os cinco pelo registro geral. `resumo_atestados`, `abono_oferecido_no_dia` e `escala_descreve_a_pessoa` possuem composições declaradas a reconciliar. app/core/tests/test_piramide_dos_juizes.py:45,56; app/core/juizes.py:1703,2092,2110.
Os outros dois têm cadastro próprio de prazo, que sustenta o selo e deve permanecer. app/config/crons.py:2189,2316; bin/tests/test_papel_prazo_nao_deriva.sh:260.
Nasceram por corte `turno_aberto_ha`, `lembrete_fim_turno`, `abono_oferecido_no_dia` e `escala_descreve_a_pessoa`. app/docs/CORTES.md:792,793,3426,3732. `resumo_atestados` está na base histórica. bin/tests/juizes_antes_da_trava.txt:43.
**Observação 4.** As duas perguntas da tranca são K4 e K7. `tranca_viva` já é a consulta comum de K7. app/core/juizes.py:343,355; app/ponto/services/fechamento.py:1849,1855,1862.

**f) Mão única**

Lotes (2), (3), (4) e (5). O (4) também apaga arquivo de comando. (1) mão dupla e (6) leitura. bin/mao_unica.py:27,226,283.

**g) Vez, ordem e teto**

Corretos. (1) e (6) já nas brechas, depois dos sete lotes a ordem 3, 2, 5, 4, com alternância e prioridades herdadas. Tetos conferem, duas voltas, linhas retiradas não contam e saldo sai com AVISO. x_1_aval.txt:13-15; x_3_PIRAMIDE-FECHA-OS-LUGARES-0201-0010.txt:16.
**Observação 5.** O lote documental fecha seu próprio marco, conforme L-106. A referência dos testes é a regra, conforme L-110. app/docs/LEIS.md:134,138.
**Observação 6.** Data final anterior à inicial pode diferenciar a consulta antiga da Folha. O modelo recusa esse caso; contar o legado na sombra. app/ponto/models.py:936; app/folha/export.py:91; app/ponto/turnos.py:3027.
**Observação 7.** Os arquivos x_1 a x_4 não estão na cópia. Conferi os três literais fornecidos. O registro de 06/12 existe em app/docs/PROMPTS.md:3602. Literal integral do x_4, hash Git e números das sondas [nao verificado].

_3309 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
