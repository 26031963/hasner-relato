# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 11:40** · publicado em **10/12/2026 11:39** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 11:40 · sessao adef88b67091 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado 1 | proximo: tirar o favicon da rede do smoke e reexecutar | onde: app/core/tests/test_smoke_clique_ausencia_efeito.py:168

**1. Asserção que falhou.** `self.assertIsNone(medidas.get('motivo'))` esperava `None` e recebeu uma mensagem do CDP. O comando `Fetch.fulfillRequest` para `interception-job-13.0`, do tipo `Other`, em `http://smoke.invalid/ponto/ausencias/static/favicon.ico`, retornou `Invalid InterceptionId.`. A sonda ainda marcava `pronto=False`, na etapa `aguardando o GET após o clique`. O `ABONA` e os chips `[1, 0, 0]` eram da página inicial. O `tipoNoPainel='falta'` já vinha da seleção feita pela própria sonda antes do clique. `anexo_falha.log:8208–8220` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:35–47` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:83–89`

**2. Mudança da obra e caminho da falha.** A atribuição a um commit da obra fica **[nao verificado]**. A cópia veio sem `.git`, e `git log` não conseguiu abrir o histórico. No código disponível, o escritor do erro é o driver do smoke, que envia `Fetch.fulfillRequest` e publica a última medição junto com `motivo` quando a interceptação falha. O leitor que fica vermelho é a asserção Python da linha 168. A sequência exata de eventos CDP que invalidou esse ID fica **[nao verificado]**. `app/core/tests/smoke_feriado_chromium.js:53–55` · `app/core/tests/smoke_feriado_chromium.js:88–109` · `app/core/tests/smoke_feriado_chromium.js:206–211` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:167–168`

**3. A regra do teste está certa.** O traceback chegou à linha 168 depois de passar pelo POST Django com `204`, pelo gatilho de sucesso e pela releitura do registro como `('falta', 'aprovada')`. O escritor grava o novo tipo. A coluna e os chips consultam o mesmo veredito por tipo e status, e o catálogo define `atestado` como `ABONA` e `falta` como `DESCONTA`. O painel relê o registro e seleciona `a.tipo`. Isso sustenta `['descontado', 'DESCONTA']`, chips `[0, 1, 0]` e painel reaberto em `falta`. As asserções desses valores ficaram sem executar nessa rodada. A quebra observada foi na medição do Chromium. `app/core/tests/test_smoke_clique_ausencia_efeito.py:138–146` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:175–182` · `app/ponto/services/ausencia.py:646–659` · `app/ponto/views.py:2267–2270` · `app/ponto/views.py:2377–2385` · `app/ponto/views.py:2418–2419` · `app/ponto/catalogo/ausencias.py:88–95` · `app/ponto/services/dia_decidido.py:80–83` · `app/ponto/services/dia_decidido.py:515–536` · `app/ponto/views.py:2167–2175` · `app/templates/ponto/ausencias.html:203–217` · `app/templates/ponto/partials/painel_ausencia.html:148–152`

**4. Cura mínima proposta.** Em `_pagina()`, trocar o `href` do favicon por um ícone embutido em `data:` nos HTMLs do smoke. A política do smoke já admite imagens `data:`. Isso retira a requisição auxiliar da interceptação e mantém o clique, a recarga e todas as asserções, inclusive `assertIsNone(motivo)`. Rodar primeiro o módulo isolado e depois a inteira. Resultado da cura **[nao verificado]**. `app/templates/base.html:9` · `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:35–40` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:119–125` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:132–160` · `app/core/tests/test_smoke_clique_ausencia_efeito.py:168–192`

## 10/12 11:33 · sessao 78a796781005 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

A c22 está em [r.md](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/INTERVALO-PRE-ASSINALADO-CONTRATO/r.md:1), com a linha LEI-AKITA, os comandos reproduzíveis, o censo e a lista de arquivos mudados.

- **F2 mantém 360 min.** O tipo B6 herda 60 min, mas a célula da fixture declara pausa zero. I26-A2 usa a duração efetiva de 60 min e agora exige `700 − 60 = 640` min trabalhados. `app/ponto/tests/test_o280_bateria_da_lei.py:1260`, `:1379`, `:5669`.
- **RED local.** `rodar_red original` passou com 420 min trabalhados, rc 0. `rodar_red mutante` falhou com 480 min, rc 1. O mutante trocou somente o retorno do desconto por duração sem janela por `return 0, (), 0`, em memória. A execução usou dublês de Django. Suíte Django e certificação pelo Code e pelo opus **[nao verificado]**. `app/ponto/tests/test_he_intra_dobrada.py:538`, `app/ponto/motor_calculo_v2.py:2167`.
- **Três achados no censo.** Tela e PDF leem o pago lavrado. O TXT lê rubricas do fechamento. O realizado bruto, o previsto e o diagnóstico de cadastro x realidade têm regras próprias, detalhadas no [censo](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-042825/app/docs/INTERVALO-PRE-ASSINALADO-CONTRATO/r.md:94).

## 10/12 11:32 · sessao 95132fa758cc · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · leitura · origem=Code

RESUMO: vermelho | proximo: sincronizar a trava da vaga 4 e cobrir #V:enc_limpa com mutante | onde: bin/tests/test_codex_n_vagas.sh:317, bin/codex_pergunta.sh:638

1. **A única falha adicional na contagem** é `FALHA: guarda #V:enc_limpa sem mutante no selo`. O selo salva `F_BASE` depois dos casos com o wrapper intacto e só então verifica se cada guarda `#V:` tem mutante cadastrado. `ORIGINAL` é o wrapper da própria árvore testada, antes das mutações. A guarda já existia em `6714d7139`, pai da primeira fatia. `bin/tests/test_codex_n_vagas.sh:44`, `bin/tests/test_codex_n_vagas.sh:1144–1146`, `bin/tests/test_codex_n_vagas.sh:1237–1239`, `bin/codex_pergunta.sh:638`.

2. **As duas fatias preservam o fluxo.** `dc6248683` altera a mensagem de `#G:censo` e mantém o comando, o teste de `_CRC` e `_recusa2`. O selo continua buscando `CENSO da obra`. O diff `dc6248683..e7388309a` acrescenta a definição e a emissão de `SAIDA_CURTA`. A guarda órfã e o selo N-vagas já estavam assim na base das duas fatias. `bin/codex_pergunta.sh:671`, `bin/codex_pergunta.sh:893`, `bin/codex_pergunta.sh:909`, `bin/tests/test_codex_n_vagas.sh:487–490`, `bin/tests/test_codex_n_vagas.sh:1235–1239`.

3. **As seis de base apontam para uma corrida na montagem do selo.** O processo de fundo tenta `flock -n` na vaga 4 ao mesmo tempo que `_presa1` tenta adquirir a mesma trava para sondá-la. Se a sonda ganhar, o processo que deveria segurar a vaga sai. O teste registra `n_mais_1_u4_cenario: a vaga 4 nao ficou presa` e segue para D mesmo assim. Daí vêm as cinco falhas em cascata do anexo: `rc=0`, ausência de `SEM_VAGA`, Codex chamado, marcador `rc=0 motivo=OK` e um `abriu`. Qual processo ganhou a trava naquela rodada e qual foi o efeito da carga ficam **[nao verificado]**. `bin/tests/test_codex_n_vagas.sh:255`, `bin/tests/test_codex_n_vagas.sh:316–322`, `bin/tests/test_codex_n_vagas.sh:257–274`.

4. **Cura mínima para o Opus.** Fazer o processo de fundo sinalizar prontidão *depois* de adquirir a trava da vaga 4, com espera limitada e falha explícita se a montagem falhar. Preservar as asserções de `75/SEM_VAGA`, Codex não chamado e zero `abriu`. Para `enc_limpa`, manter a guarda e cadastrar um mutante que neutralize só a checagem de limpeza pós-commit. O caso deve deixar um arquivo extra após o commit e verificar que `PROXIMO` continua `construindo` com a guarda e arma com o mutante. Rodar o selo inteiro para validar as duas correções. `bin/tests/test_codex_n_vagas.sh:313–323`, `bin/tests/test_codex_n_vagas.sh:1237–1276`, `bin/codex_pergunta.sh:633–638`, `bin/codex_pergunta.sh:1191–1198`.

## 10/12 11:29 · sessao ea2633c08322 · EC141-JORNADA-42H-1012-1110 · leitura · origem=Code

RESUMO: bloqueia 10 | proximo: obter o texto aplicável e o parecer C8, fechar P1–P10 antes do construtor | onde: app/docs/PROMPTS.md:3650

# EC141-JORNADA-42H-1012-1110

Dossiê de leitura, mão única. O aval de 10/12 fixa 44 → 42 h semanais em 16/12/2026, inclui 16–20/12 na competência 12 e veda `if` de data no motor e tocar competência exportada. O conteúdo de `r.md` segue abaixo. Nenhum arquivo foi criado, editado ou apagado, e a sonda ficou em texto. A cópia não expôs metadados Git para confirmar o `HEAD` `0c47e98b6e277a4109d4bb47da9e35b9a19fe2e0`. `app/docs/PROMPTS.md:3650` `app/docs/BACKLOG.md:1997` [nao verificado para o HEAD]

## 1. Mapa dos usos de 44 h e derivados

O grep por `EC 141`, `EC141`, `42 h`, `2520` e `42\*60`, também com espaços em torno do `*`, localizou o aval, seus registros e falsos positivos como `44,42 h` e referências à linha `2520`. O inteiro teor da EC não apareceu na árvore textual pesquisada. O único enunciado sobre a mudança usado neste dossiê é o aval. `app/docs/PROMPTS.md:3650` `app/docs/BACKLOG.md:1996-1997` `app/docs/RELATO.md:1153,1160` `app/ponto/calculador/periodo.py:165`

| Sítio | O que decide ou mostra | Fonte atual |
|---|---|---|
| `app/ponto/motor_calculo_v2.py:841-847,3405-3409,3446-3476` | **HE semanal do turno partido**, incluindo o noturno por herança. `semanal_44` desvia da HE diária. Soma minutos de relógio, exclui datas reconhecidas como feriado, subtrai **2.640**, aplica a tolerância e lança o excedente integral em HE50 no último período da última jornada computada. O alerta também fixa `44h`. | **Constante** `2640.0` e texto fixo. O modo é argumento da fábrica. `app/ponto/motor_calculo_v2.py:3859-3866,3928,4003` |
| `app/ponto/motor_calculo_v2.py:3493,3717-3749` | **Banco comercial.** O saldo usa trabalhado − extras pagos − referência proporcional. Em dobra, o trecho já pago também é retirado do banco. | **Constante** `44 * 60`. O **cadastro** decide apenas quais dias entram na proporção, via `EscalaColaborador.eh_dia_trabalho`, célula, fase, folga e feriado. `app/escala/models.py:1080-1107,1378-1406` |
| `app/ponto/motor_calculo_v2.py:3494,3576-3585,3676-3715` | **HE diária comercial.** `528 min` ou `8h48` é o exemplo de compensação de sábado em 5×2. O mensal obtém o limite pelos marcos e pelo primeiro intervalo. O cálculo avulso e a falta de marcos no mensal têm referência de **480 min**. | **Cadastro** `EscalaColaborador.marcos_do_dia` / `TipoEscala.marcos_do_dia`, ou **constante** diária de 480 no caminho indicado. A docstring menciona HE acima de 44 h, mas o bloco de HE da classe é diário. `app/ponto/motor_calculo_v2.py:3484-3494,3676-3715` |
| `app/ponto/motor_calculo_v2.py:3410-3445` | **HE diária do partido** em `relogio` ou `legais`. Em `legais`, usa até 480 min e acrescenta à base o ganho da hora noturna reduzida. | **Cadastro** do previsto do dia e da régua, com **constante** diária de 480 em `legais`. `app/ponto/motor_calculo_v2.py:1434-1449` `app/core/regua_cct.py:374-379` |
| `app/escala/models.py:46-55,135-144,198-211,1080-1107` `app/escala/utils.py:2371-2415,2432-2461` | **Previsto diário** líquido, por fase, folga, marcos e pausas. `7h20` = `440 min` e `8h48` = `528 min` podem resultar dos marcos. A busca por `7.333` não localizou regra de apuração. Os `440` de `rederivar_minutos_h06_comp11` pertencem a uma correção nominal da 11. | **Cadastro** do tipo, vínculo e `CelulaDia`; o juiz diário desconta todas as pausas declaradas. Exemplos de teste de 440 e 528. `app/ponto/tests/test_motor_partido_dia_do_turno.py:88` `app/ponto/tests/test_comercial_he_marcos.py:22,40` `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:73-77` |
| `app/ponto/motor_calculo_v2.py:1434-1477,2886-2915,3141-3167` `app/ponto/services/fechamento.py:1288-1294,1328-1331` | **HE por plantão 12×36, falta/abono e previsto mensal.** O limite de HE e o custo de falta/abono do motor leem o dia. O previsto mensal soma os minutos da grade dos dias `trabalho`/`ausencia`. | **Cadastro** dos marcos/pausas e da grade. `TipoEscala.minutos_jornada` é diário e entra no motor quando falta o juiz, como no avulso. A soma mensal não contém referência fixa de 220 h. `app/folha/export.py:1147-1173,1203-1234` |
| `app/ponto/motor_calculo_v2.py:2859-2949,3751-3798` | **DSR preservado/perdido e reflexo de HE.** O comercial faz nova passada após a HE diária. | **Cadastro** dos dias obrigatórios e justificativas injetadas, **fato** da jornada apurada e contagem dos dias no recorte. A fórmula não usa `44`, `2640` ou `220`. `app/ponto/services/fechamento.py:935-952,1346-1349` |
| `app/ponto/models.py:881-900` `app/folha/export.py:95-143,169-185,215-221` `app/ponto/services/fechamento.py:1123-1138,1242` | **Falta decidida no mensal e no TXT.** Preenche `Ausencia.minutos` ao salvar falta aprovada com zero a partir do previsto diário, preserva valor positivo, expande/rateia o intervalo cadastrado para a lavra. A 8792 leva quantidade de dias e datas. | **Cadastro/decisão** de ausência aprovada e tipo que desconta. O previsto diário é fonte da derivação inicial. |
| `app/core/regua_cct.py:39-54,374-379,396-425,428-479` | **Escolha e carimbo da régua.** Piso `relogio`, CCT vigente `legais`, `semanal_44` aceito pelo motor e mencionado no formato do carimbo. O grep dos chamadores explícitos encontrou `semanal_44` em testes, sem produtor produtivo localizado. | **Cadastro** `Empresa.regime_trabalhista`, `AplicacaoConvencao`, `Sindicato`, switch `ParametroSistema.regua_cct_ativa`. Os valores de modo acima são **constantes** da fábrica. `app/docs/RELATO-ARQUIVO.md:32159` `app/ponto/tests/test_regua_excedente.py:75-105` |
| `app/ponto/calculador/regras.py:533-544,680-707` `app/ponto/calculador/nucleo.py:285-321` `app/ponto/services/dia_pago.py:381-387,532-553` | **Calculador diário e lavra.** O diário lê previsto/CCT. DSR e banco chegam pelo ajuste mensal do `DiaPago`. | **Cadastro** diário e **resultado** do fechamento. A régua de excedente do v2 não ganha um cálculo semanal paralelo no calculador diário. `app/core/regua_cct.py:92-107` |
| `app/core/views_config.py:458-466,483-507` `app/templates/core/config/parametros.html:29` | **Divisor de HE 220 e divisor de falta 30**, exibidos na configuração arquivada. A tela recusa POST. | **Cadastro legado** `ParametroSistema.valor` para exibição, com **defaults** `220` e `30`. Nenhum leitor de apuração para as duas chaves. `app/core/configuracao_efeito.py:41-61` |
| `app/folha/export.py:383-397,419-475,1136-1141` | **TXT** lê quantidades de HE, adicional noturno, dobra, intra e falta parcial. A 8069 soma atraso e saída antecipada. O reflexo de DSR de HE e de adicional fica no Domínio. | **Resultado** `FechamentoMensal` e cadastro de rubrica. O divisor monetário efetivo do Domínio ficou [nao verificado]. `app/core/views_config.py:463-466` |
| `app/core/juizes.py:193,978,982,1039` `app/relatorios/views.py:63-79,112-129` | Inventário de leitores e relatório `horas_mes`. Agrega horas trabalhadas já gravadas. | **Resultado** do fechamento. Nenhum teto mensal em `horas_mes`. |
| `app/templates/core/manual.html:127,131,356-357` `app/templates/core/glossario.html:28-29,95,107,129` | **Texto fixo** de comercial 44 h/sem, banco, DSR, divisor 220/180 e referência de 220 h mensais. | **Constante de documentação**. |
| `app/templates/ponto/_fech_linha.html:46` `app/templates/ponto/partials/painel_fechamento.html:35` `app/templates/colaboradores/detalhe.html:58-59` `app/templates/inteligencia/index.html:194-196` | **Exibição** do reflexo ou de semanas DSR perdidas. | **Resultado** do fechamento, consumido também na inteligência. `app/inteligencia/views.py:120-125,401-413,538` |

Nas linhas atuais, `3405` abre o desvio `semanal_44`, `3463` subtrai 2.640, `3493` declara `JORNADA_SEMANAL_MINUTOS` e `2859` abre o DSR base. A busca de `JORNADA_SEMANAL`, `jornada_semanal` e `carga_semanal` localizou o par escritor/leitor da constante comercial, além dos comentários. O modelo de perfil tem `gerar_dsr` legado sem consumidor e sem campo semanal. `app/ponto/motor_calculo_v2.py:2859,3405,3463,3493,3745` `app/ponto/models.py:958-989` `app/ponto/views.py:3096-3101`

## 2. Censo de escritores, leitores e vigência

| Dado | Escritores e leitores | Vigência disponível |
|---|---|---|
| Referência semanal que decide banco e HE | Escritores em código: `JORNADA_SEMANAL_MINUTOS` e literal `2640.0`. Leitores: banco comercial e HE do partido. Nenhuma tela ou campo com escrita dessa referência foi localizado. `app/ponto/motor_calculo_v2.py:3463,3493,3745` | Nenhuma nesses dois sítios. `app/ponto/motor_calculo_v2.py:3446-3476,3717-3749` |
| Jornada **do dia** | Wizard, formulário admin, cópia e geração de tipo escrevem `TipoEscala`, seus marcos e `minutos_jornada`. Autoridades do dia, HE, falta e grade leem marcos e pausas. `app/escala/views_wizard.py:98-109` `app/escala/services/cadastro_tipo.py:271-309,376-412,425-448` `app/escala/utils.py:2371-2461` | `TipoEscala.data_ancora` estabelece fase. `EscalaColaborador.data_inicio/data_fim` versiona a atribuição do tipo ao colaborador. `app/escala/models.py:135-144,871-877` |
| Vínculo e foto diária | Porta de vínculo cria, encerra ou ajusta a vigência. A geração/edição da célula materializa o dia e seus marcos. O leitor de vínculo prioriza a geradora dentro da vigência e resolve a cobertura pelas vigências quando a célula não nomeia geradora. Fechamento e espelho montam o motor pela fatia. `app/colaboradores/services/vinculo.py:261-301,824-849,972-989,1110-1124` `app/escala/models.py:1646-1654` `app/escala/alimentacao.py:240-298` `app/ponto/services/fechamento.py:278-315,935-952` `app/ponto/services/espelho.py:1137-1148` | `data_inicio/data_fim` vale para o vínculo. A `CelulaDia` guarda a foto de cada dia. `app/escala/models.py:871-877,1646-1654` |
| Regime da empresa e CCT | A edição de empresa escreve `regime_trabalhista`. Os formulários de sindicato/aplicação e a semeadura escrevem o cadastro convencional. `regua_para` e `_aplicacao_vigente` leem regime, abrangência e vigência da CCT. `app/colaboradores/views.py:526-541` `app/core/views_config.py:261-328,390-445` `app/core/regua_cct.py:231-275,328-380` | `Sindicato.cct_vigencia_inicio/fim` existe. `AplicacaoConvencao` tem `ativo` e trilha, sem início/fim próprios na cópia. `Empresa.janela_he_desde` é precedente de vigência de **outra** política. `app/core/models.py:34-74,143-163` `app/colaboradores/models.py:117-122,150-157` |

Donos naturais candidatos, sem decisão de implementação: cadastro de política trabalhista com vigência para o teto geral por regime, vínculo vigente para carga contratual individual e aplicação da CCT vigente para exceção convencional comprovada. O tipo de escala conserva os marcos que tornam a jornada aplicável em cada dia. O horizonte `AAAA-MM` do cartório é um precedente de versionamento, com granularidade de competência. Sozinho, ele atribui a mesma versão aos dias 15 e 16 quando ambos caem na 12. `CLAUDE.md:37-44` `app/escala/models.py:46-55,871-877` `app/core/regua_cct.py:231-275` `app/ponto/services/cartorio.py:284-303` `app/docs/RELATO.md:3865`

## 3. Semana mista de 14–20/12

**Segunda a domingo.** Banco e DSR voltam até `weekday() == 0`. HE semanal usa `dia - timedelta(days=dia.weekday())`. A L-085 atribui a jornada ao dia de início resolvido pelo juiz. Assim, pelo regime interno atual, um turno iniciado em 15/12 e terminado em 16/12 integra o dia 15. Uma eventual exceção da EC para hora civil atravessando a vigência fica em P1. `app/ponto/motor_calculo_v2.py:2875-2882,3454-3464,3728-3733,3761-3766` `app/docs/LEIS.md:117`

| Sítio | Como apura hoje a semana mista |
|---|---|
| Banco comercial | Em uma fatia com os cinco dias de trabalho, continua referenciando 2.640 min. A proporção existente é de **dias previstos dentro da fatia / dias previstos da semana inteira**, multiplicada pelo mesmo teto antigo. Numa troca de vínculo, cada instância consulta os sete dias, inclusive datas fora da própria fatia. `app/ponto/motor_calculo_v2.py:3725-3749` `app/escala/models.py:1080-1107` |
| HE semanal do partido | Com `semanal_44` explicitamente injetado, compara a soma da semana com 2.640 min. Se houver duas instâncias por causa de duas fatias, cada uma tem sua própria soma e comparação com 2.640. Na fábrica produtiva encontrada, o partido recebe o modo diário `relogio` ou `legais`. `app/ponto/motor_calculo_v2.py:3405-3476` `app/core/regua_cct.py:39-54,374-379,428-459` `app/ponto/services/fechamento.py:413-433,935-952` |
| HE diária, falta e previsto | Cada data usa os marcos declarados para ela. Se os marcos continuam em 528 min, o previsto continua 528 mesmo depois de 16/12. Se o cadastro vigente passa para 504 min, a grade passa a somar 504 nos dias alcançados pela mudança. A falta decidida pode carregar minutos gravados anteriormente. `app/escala/utils.py:2371-2461` `app/ponto/motor_calculo_v2.py:3141-3167,3676-3715` `app/ponto/models.py:881-900` |
| DSR e 12×36 | DSR conta dias obrigatórios, trabalho e HE no recorte. A soma dos contadores de duas fatias pode contar a mesma semana duas vezes e produzir dois denominadores. No 12×36, o previsto mensal soma os plantões da grade e a HE lê o limite diário. `app/ponto/motor_calculo_v2.py:2859-2949,3141-3167,3751-3798` `app/ponto/services/fechamento.py:120-124,413-433,1288-1294` |
| Divisor, telas e TXT | O 220 arquivado e os textos fixos ficam iguais na árvore atual. Telas de resultados leem o fechamento. O TXT lê quantidades apuradas, sem uma divisão monetária semanal interna. `app/core/views_config.py:458-466,496-507` `app/templates/core/glossario.html:95,107,129` `app/folha/export.py:453-475` |

Candidatas de P2, sem escolha. Para 5×2 com cinco dias úteis iguais dentro de cada regra, a proporção por dia previsto dá `2×528 + 3×504 = 2.568 min`. Usar a regra do início da semana dá **2.640 min**. Usar a do fim dá **2.520 min**. Para 6×1 com duas jornadas antigas e quatro novas iguais dentro de cada regra, a proporção dá `2×440 + 4×420 = 2.560 min`. Uma proporção pelos sete dias corridos daria `2.554,2857… min`, com arredondamento a definir. O banco atual demonstra uma proporção pelos dias previstos para recorte de período. Ele não escolhe o critério de transição legal entre dois tetos. `app/docs/PROMPTS.md:3650` `app/ponto/motor_calculo_v2.py:3717-3749` [nao verificado como regra da EC]

## 4. 12×36 em dezembro e CCT de Londrina

O previsto mensal soma os plantões de trabalho e ausência da grade, com os minutos líquidos definidos pelos marcos e pausas. Com corte 21, a competência 12 cobre **21/11–20/12**. Uma alternância integral de 30 dias, sem exceções e com plantões de 720 min brutos e pausa de 60, dá **15 plantões, 10.800 min brutos e 9.900 min líquidos**. Em dezembro civil, a mesma hipótese dá **15 ou 16 plantões**, pela fase, com **165 ou 176 h líquidas**. O valor monetário do divisor é uma pergunta distinta, P6. `app/ponto/janelas.py:22-33,48-69` `app/escala/models.py:1282-1306` `app/escala/utils.py:2397-2461` `app/ponto/services/fechamento.py:1288-1294,1328-1331`

Em duas semanas alternadas, 7 plantões de 12 h dão média de **42 h brutas por semana**. Com a pausa do exemplo, a média é **38h30 líquidas**. Em semanas seg–dom isoladas, são **48/36 h brutas** ou **44/33 h líquidas**. Hoje, cumprir cada plantão previsto pode dar HE zero. Um teto semanal rígido de 42 h criaria, na semana de quatro plantões, **6 h brutas** ou **2 h líquidas** de excedente antes de tolerância, conforme a base escolhida. Se a EC preservar a escala e seus marcos, a soma da grade permanece a mesma. A aplicação de teto por semana ou média de ciclo depende de P5. `app/escala/models.py:1282-1306` `app/ponto/motor_calculo_v2.py:3141-3167` `app/docs/PROMPTS.md:3650` [nao verificado como regra da EC]

O lastro local da **PR000251/2026**, vigente de 01/02/2026 a 31/01/2028, traz a cl. 38-d com hora noturna de **60 min** no 12×36 e adicional de **20%**, a cl. 3 com piso para a **jornada legal** e a cl. 10 com janela 22h–05h aplicada por interpretação. A régua depende de empresa, aplicação e praça do vínculo. Os excertos não demonstram jornada semanal ou divisor salarial convencional próprio, nem precedência sobre a EC. O PDF integral e eventual cláusula prevalente ficam [nao verificado]. `app/core/regua_cct.py:127-150,231-275,467-479` `app/docs/LEIS.md:84` `.claude/skills/cct-vigilantes-londrina/SKILL.md:11-37`

## 5. Repousos e DSR

- **Reflexo de HE.** Em semana elegível, o v2 soma HE50 + HE100 − dobra de feriado, divide pelos dias com trabalho apurado e multiplica pelos demais dias do recorte. Com 60 min de HE, cinco dias trabalhados e dois restantes, a fórmula vigente dá **24 min** de reflexo. A mudança de 44 para 42 pode mover a base de HE e os dias de descanso se a escala mudar. O cálculo não divide por 44 nem 220. `app/ponto/motor_calculo_v2.py:2922-2946,3779-3795`
- **Desconto por falta.** Com previsão injetada, um dia obrigatório sem trabalho nem justificativa derruba o DSR da semana. O motor acumula `semanas_dsr_perdido`; o desconto da falta decidida segue `Ausencia` e a 8792. O repo mantém abertas as perguntas de lavra, rubrica e unidade de DSR devido/descontado. `app/ponto/motor_calculo_v2.py:2886-2915,2947-2949,3770-3798` `app/ponto/services/fechamento.py:1123-1138,1346-1349` `app/folha/export.py:169-185,215-221` `app/docs/FILA.md:53,57`
- **Ordem de cálculo.** O comercial refaz DSR depois de gravar HE. O partido chama o DSR da base antes de registrar a HE diária/semanal e retorna sem segunda passada. Um RED do partido precisa observar o reflexo efetivo, inclusive na semana mista. `app/ponto/motor_calculo_v2.py:3189-3220,3438-3481,3751-3798`
- **Folha externa.** O TXT entrega HE e adicional noturno, e o Domínio calcula seus reflexos. A alteração de divisor salarial e os critérios do primeiro DSR do horista no corte permanecem em P6 e P7. `app/folha/export.py:453-475` `app/core/views_config.py:463-466` `app/docs/FILA.md:34-36`

## 6. Leis herdadas e a competência 12

| Lei ou registro | Alcance nesta obra |
|---|---|
| **L-113, L-092 e guarda** | A regra geral permite recalcular exportada sem guarda, com trilha e preservação da versão anterior do TXT. A única linha nominal de guarda nesta cópia é `(9, 2026)`. O corte `ESPELHO-ONLINE` disciplina a lista ao DP gerada no ato e a ausência de TXT de reposição nos atos ali descritos. `app/docs/LEIS.md:125,155-156` `app/docs/CORTES.md:663` `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-44` `app/ponto/services/fechamento.py:39-53,734-779` |
| **C8** | O registro verificável da **volta C8 do Inventário pela Regra**, FOL-14, exige avisar o DP quando a reemissão corrige **30 → 0 min de atraso**, preservar **60 min de HE50** e guardar o TXT anterior. Isso soma trilha à L-113 no cenário de reemissão. A identificação dessa volta como o *parecer C8* nomeado no aval, e a íntegra do parecer, ficam [nao verificado]. `app/docs/FILA.md:11-22` `app/docs/RELATO.md:7868-7873` `app/docs/PROMPTS.md:3650` |
| **L-124** | Horizonte para frente, foto do passado até fato novo, backfill único em obra própria. O precedente `versao_para` resolve por competência e não representa por si só a virada de 16/12 dentro da 12. O aval de 10/12 para FOLHA confirma fato novo de feriado no seu próprio universo. `app/docs/LEIS.md:145` `app/docs/CORTES.md:513` `app/ponto/services/cartorio.py:284-303` `app/docs/RELATO.md:6` |
| **L-004** | Vale o escopo literal. A permissão geral da L-113 não amplia o aval desta obra. Empresa com comp. 12 exportada fica fora de qualquer escrita desta cura. O estado real de 12 por empresa ficou [nao verificado]. `app/docs/LEIS.md:62,155-156` `CLAUDE.md:31-32` `app/docs/PROMPTS.md:3650` |
| **L-031 e L-032** | Pausa declarada é cadastro e sai da jornada. Batida dentro do envelope continua sendo pausa. As hipóteses da matriz usam pausas explícitas. A obra INTERVALO responde pelo contrato de preassinalação em voo. `app/docs/LEIS.md:79-80` `app/docs/RELATO.md:7` `app/docs/PROMPTS.md:3651` |
| **L-114** | A b

[truncado em 20000 de 43728 caracteres]

## 10/12 11:25 · sessao 5351bfd4060c · - · - · origem=Ronald (tmux)

O mapa verificou dois usos diretos de 44 h no motor. O `MotorComercial` usa 2.640 minutos no banco semanal, com proporção baseada nos dias de trabalho do vínculo. Seu limite de HE é diário e vem dos marcos. O `MotorTurnoPartido` usa 2.640 minutos quando recebe `semanal_44`. A fábrica usada pelo fechamento resolve `relogio` ou `legais`, e o censo textual só achou quem passa `semanal_44` explicitamente nos testes. `app/ponto/motor_calculo_v2.py:3405-3476,3493,3676-3749`, `app/core/regua_cct.py:39-54,374-379,428-459`, `app/docs/RELATO-ARQUIVO.md:32159`.

Banco, HE semanal e DSR usam seg–dom. O fechamento monta um motor por fatia de vigência, resolve a régua pelo primeiro dia da fatia e soma os DSRs e bancos parciais. Cortar o vínculo no dia 16 pode contar a mesma semana duas vezes para DSR e comparar cada trecho contra 2.640 no ramo de HE semanal. A instância que calcula banco também pode consultar dias fora da sua vigência. `app/ponto/motor_calculo_v2.py:2875-2949,3446-3476,3725-3749,3758-3798`, `app/ponto/services/fechamento.py:120-124,278-284,413-433,935-952`, `app/escala/models.py:1080-1107`.

O previsto mensal do 12x36 soma os minutos previstos na grade, incluindo dias de trabalho e de ausência. O previsto diário vem dos marcos e das pausas do vínculo. A HE é calculada pelo previsto do plantão. Quinze plantões de 12 h com uma hora de pausa somam 165 h líquidas, enquanto dezesseis somam 176 h. A alternância dá média semanal bruta de 42 h em duas semanas, mas 48 h e 36 h por semana seg–dom. A cl. 38-d de Londrina só comprova a duração da hora noturna do 12x36. A cl. 3 citada fixa pisos para a jornada legal. Um divisor salarial próprio [nao verificado]. `app/ponto/services/fechamento.py:1253-1265,1288-1309,1328-1331`, `app/escala/utils.py:2397-2415,2432,2446-2461`, `app/escala/models.py:1282-1306`, `app/ponto/motor_calculo_v2.py:3134-3167`, `app/core/regua_cct.py:127-149`.

O DSR usa faltas nos dias obrigatórios e, nas semanas elegíveis, divide HE sem dobra de feriado pelos dias trabalhados e multiplica pelos dias restantes no recorte. Comercial recalcula o reflexo depois de apurar HE. Partido fecha o DSR no `super()` antes de gravar HE e retorna sem nova passada. O TXT importa HE e adicional e deixa o reflexo para o Domínio. A falta decidida no fechamento vem de `Ausencia.minutos`, preenchido a partir do previsto quando a falta aprovada ainda tem zero. A exportação rateia o total registrado igualmente pelos dias do registro para a lavra e envia contagem e datas na 8792. `app/ponto/motor_calculo_v2.py:2859-2949,3189-3220,3438-3481,3751-3798`, `app/folha/export.py:113-143,215-220,467-474`, `app/ponto/models.py:881-900`, `app/ponto/services/fechamento.py:1123-1138,1242`.

O divisor 220 é texto e padrão de configuração arquivada, com leitura de exibição e recusa do POST. A ocorrência 440 em teste é o resultado de marcos cadastrados com 500 minutos brutos e 60 de pausa. `app/core/views_config.py:458-466,482-507`, `app/core/configuracao_efeito.py:39-51`, `app/templates/core/manual.html:127,131,356`, `app/templates/core/glossario.html:95,107,129`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:61-76,242-244`.

O Natal pertence à competência 01/2027 com corte dia 21. Seu dia é o início resolvido do plantão, o 12x36 simples admite HE normal do próprio plantão, e a dobra convencional depende do campo cadastrado. No ramo `semanal_44`, a soma exclui a data sempre que `eh_feriado` responde verdadeiro. O corte sobre tolerância semanal já foi registrado por dia antes da reconciliação e o código ainda usa `10×dias`. `app/ponto/janelas.py:22-45,48-75`, `app/core/views_config.py:122`, `app/ponto/motor_calculo_v2.py:1017-1037,3134-3167,3454-3465`, `app/core/regua_cct.py:473-479`, `app/docs/RELATO.md:1128-1130`.

## 10/12 11:24 · sessao a4681836119e · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado | proximo: encaminhar o tipo 471 para revisão cadastral pelo admin [nao verificado] | onde: app/docs/PROMPTS.md:3651

Tabela **TIPOS** da saída raspada fornecida para 10/12/2026. Reexecução na sombra [nao verificado].

| tipo_pk | codigo | descricao | inicio_fim | span_min | trabalho_com_60_min | horarios_por_dia_preenchido | colabs_vigentes |
|---:|---|---|---|---:|---:|---|---:|
| 471 | `72` | busines2 | 07:30-13:30 | 360 | 300 | `false` | 1 |

**Totais da saída fornecida:** `n_tipos = 1`, `n_colabs = 1` [nao verificado].

Universo solicitado: tipos com vínculo vigente em 10/12/2026 e `intervalo_duracao_min = 60`. Campos em `app/escala/models.py:875` e `app/escala/models.py:110`.  
Recorte solicitado: sem janela fixa nem intervalo declarado em `horarios_por_dia`, com `span_min − 60 ≤ 360 min` [nao verificado].  
Limite: `horarios_por_dia_preenchido` só marca se o campo está preenchido. O conteúdo de cada dia fica sem leitura [nao verificado].

## 10/12 11:24 · sessao 7d7f1d355e58 · - · - · origem=Ronald (tmux)

- O divisor 220 aparece como parâmetro arquivado e em textos da interface. A tela lê `ParametroSistema.valor` ou exibe 220, recusa POST e informa que o Domínio aplica o divisor. O glossário também cita 180 para 36 h e 220 h no piso de Londrina de 2025. [app/core/views_config.py:458–507; app/core/configuracao_efeito.py:41–61; app/templates/core/manual.html:127–131,356–357; app/templates/core/glossario.html:94–108,127–130]
- O TXT emite quantidades de HE, feriado, adicional noturno e falta parcial. O Domínio calcula o reflexo de DSR a partir de HE e adicional noturno. A falta integral 8792 usa quantidade de dias e suas datas, a partir das ausências decididas. O sistema grava contagem de semanas DSR e horas de reflexo, estas também na linha de ajuste do `DiaPago`. [app/folha/export.py:169–185,215–221,453–475,836–848; app/ponto/services/fechamento.py:1346–1349; app/ponto/services/dia_pago.py:381–387; app/docs/FILA.md:53–58]
- O previsto da competência soma minutos dos dias de trabalho e ausência da grade soberana. `Motor12x36` calcula HE por plantão e herda a apuração de `MotorBase`; um divisor mensal de 220 no 12x36 ficou [nao verificado]. Com corte 21, 30 dias e alternância sem exceções, a competência 12 tem 15 plantões. Se forem 720 min brutos com 60 min de pausa por plantão, são 180 h brutas e 165 h líquidas. Em dezembro civil há 15 ou 16 plantões conforme a fase, ou 165/176 h líquidas nesse exemplo. [app/ponto/janelas.py:22–33; app/escala/models.py:824–829,948–954; app/folha/export.py:1203–1235; app/ponto/motor_calculo_v2.py:3024–3189]
- A CCT de Londrina PR000251/2026, com vigência de 01/02/2026 a 31/01/2028, dá hora noturna de 60 min no 12x36 e preserva o adicional de 20%. O lastro também menciona piso para jornada legal na cláusula 3 e janela 22h–05h na cláusula 10. Jornada semanal ou divisor convencional próprio e precedência sobre a EC ficaram [nao verificado]. A CCT é escolhida por regime da empresa, `AplicacaoConvencao`, praça do vínculo e vigência do sindicato. [app/core/regua_cct.py:127–150,231–275,321–380; .claude/skills/cct-vigilantes-londrina/SKILL.md:11–37]
- `semanal_44` é opção do motor e é consumida apenas pelo turno partido. O piso usa `relogio` e a CCT resolvida força `legais`. Chamadores explícitos encontrados são de teste. A fábrica produtiva escolhe a régua na data inicial da fatia. Cortar uma semana em duas fatias sem nova composição pode repetir a contagem do mesmo DSR, pois cada fatia apura semana e o mensal soma os contadores. [app/core/regua_cct.py:39–54,374–380,428–459; app/ponto/motor_calculo_v2.py:841–847,2875–2949,3405–3409,3446–3476; app/ponto/tests/test_regua_excedente.py:75–105; app/ponto/services/fechamento.py:120–124,341–348,409–433,935–951]
- Com corte 21, 25/12 fica em 01/2027. A bateria fixa Natal no plantão 12x36 previsto sem cláusula de dobra com 660 min previstos e trabalhados, sem dobra. A jornada iniciada em 24/12 pertence à véspera pela L-085. A possibilidade de cláusula convencional de 420 min de dobra pelas horas civis de 25/12 já está em aberto no CMP-07. [app/ponto/janelas.py:22–45,48–69; app/folha/tests/test_inventario_competencia.py:270–303; app/docs/LEIS.md:117–118; app/docs/FILA.md:31–33]
- O texto do parecer C8 ficou [nao verificado]. A menção ligada a esta obra aparece no aval e no backlog. [app/docs/PROMPTS.md:3650; app/docs/BACKLOG.md:1997]

## 10/12 11:24 · sessao 084e6c273111 · - · - · origem=Ronald (tmux)

- A referência semanal nasce em duas constantes do motor. `44 * 60` alimenta o banco comercial e `2640.0` o ramo explícito de HE semanal do turno partido. O piso usa `relogio`, a CCT ativa injeta `legais` e a busca de chamadores produtivos não encontrou quem passe `semanal_44`. `app/ponto/motor_calculo_v2.py:3405-3409,3446-3476,3493,3717-3749` `app/core/regua_cct.py:40,374-379,428-459`
- `TipoEscala` guarda marcos e minutos diários. Wizard, admin, cópia e derivação escrevem o template. `EscalaColaborador` guarda vigência e FK e pode trocar o template na data. A célula geradora válida e a vigência alimentam o juiz diário. Sindicato guarda vigência convencional. Empresa guarda regime e já tem um exemplo de vigência de outra política em `janela_he_desde`. Candidatas para a referência são a política trabalhista vigente para o geral, o vínculo para o contratual e a aplicação da CCT para exceção comprovada. `app/escala/models.py:49-56,135-144,198-211,871-877` `app/escala/services/cadastro_tipo.py:271-309,376-407,425-448` `app/colaboradores/services/vinculo.py:53-55,261-301,972-989,1110-1124` `app/escala/alimentacao.py:240-298` `app/core/models.py:34-74,119-170` `app/colaboradores/models.py:117-122,146-157`
- O previsto mensal 12x36 soma os minutos dos dias de trabalho e ausência da grade. O divisor 220 da configuração é somente leitura e o Domínio valoriza as referências exportadas. A CCT localizada trata da duração da hora noturna 12x36 e do adicional. Divisor convencional superior permanece [nao verificado]. `app/ponto/services/fechamento.py:1251-1265,1288-1294,1328-1331` `app/folha/export.py:1147-1152,1167-1173,1203-1234` `app/core/views_config.py:458-466,483-507` `app/core/configuracao_efeito.py:41-60` `app/core/regua_cct.py:129-150` `app/docs/RELATO.md:3954`
- O desenho da sonda usa transação `READ ONLY`, a autoridade de vínculo em lote, o seletor `get_motor_cct` e conjuntos de pessoas na memória para imprimir apenas contagens. Dezembro civil e competência 12 são recortes distintos. Com corte 21, o Natal entra na competência 01/2027. `bin/sonda_leitura.sh:235-240` `app/config/settings/sombra.py:29,47-60` `app/escala/alimentacao.py:346-370` `app/ponto/services/fechamento.py:935-952` `app/ponto/janelas.py:22-45,48-69`
- A volta C8 documenta o achado FOL-14, aviso ao DP e preservação do TXT anterior. O parecer integral permanece [nao verificado]. `app/docs/FILA.md:11,22` `app/docs/RELATO.md:7869,7873`

## 10/12 10:52 · sessao 385bdacad02a · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

A cura c20 está na cópia. `turno_do_chamado_aberto` usa o juiz C8 para comparar os dois carimbos até o segundo. O teste com `entrada_timestamp` sem fuso e com `T` falhou em `9c0c3ed31` por premissa morta e passou com a cura. Remover a troca de `T` por espaço do C8 reproduziu a mesma falha. [reconciliador.py:145](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/chamados/reconciliador.py:145) · [r.md:20](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:20)

No `--apply`, restaurei o critério de `5aae4ee0c`: um turno aberto na janela preserva o chamado. A exigência de dia estruturado segue pelo corte C.1(6), coberta pelo teste de `pendentes` em texto. O mutante que volta a exigir o turno exato chamou a retratação quando só a véspera estava aberta. [reconciliar_fantasmas.py:230](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/ponto/management/commands/reconciliar_fantasmas.py:230) · [r.md:5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5) · [r.md:21](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:21)

**56 testes sem banco passaram.** O censo registra `_veredito_premissa` e o auditor A4t como chamadores diretos no código de produção. A inteira e o efeito em produção ficam **[nao verificado]**. [Censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:9) · [Rodada local](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:25) [nao verificado]

O commit fica com o Code pela restrição do construtor. A mensagem com `OBRA` e `LEI-AKITA` está pronta. [Mensagem de commit](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:37) [nao verificado]

## 10/12 10:47 · sessao 9055bb9c7a01 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

A cura está na cópia. **81 testes locais sem banco passaram.** Os dois REDs da Parte B falharam antes da cura. A tabela dos 19 vermelhos em escopo está no relatório, com a regra e a mudança de cada classe. [r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:1) · [c11-provas.txt:188](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/c11-provas.txt:188) [nao verificado]

- **Parte A.** As 19 expectativas estavam corretas. O evento agora vence o carimbo quando a relavra retorna zero. Os dublês de C7, revisão de batida e TXT foram ajustados aos contratos atuais. [r.md:5](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:5)
- **Parte B.** O feriado usa a praça do vínculo no dia e a empresa selecionada, inclusive em competências antigas, sob a guarda existente. Datas futuras seguem pela porta das células. `invalidar_previsto` alcança toda competência liberada e usa a atualização em lote que trava as chaves da guarda. [r.md:20](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:20)

**Mutantes em memória.** Invalidar só em caso de exceção conservou o carimbo antigo. Remover a checagem da empresa levou o feriado a duas competências da empresa de destino. Aceitar qualquer município incluiu quatro apurações fora da praça. Inverter o teste da guarda permitiu a escrita simulada em 09/2026. Reintroduzir o horizonte conservou o previsto de 08/2026. [r.md:25](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:25) [nao verificado]

**Dois bloqueios de entrega.** Executei `bin/suite.sh --dir <wt> --only <rótulos> --seco`. O recorte real depende de rede ou Docker e banco, vedados pelo brief. O resultado dos módulos Django e a certificação pelo Code e pelo Opus ficam [nao verificado]. Os commits estão pendentes pela proibição de gravar o Git, com a mensagem `OBRA` e `LEI-AKITA` preparada. [Comando e log](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/c11-provas.txt:198) · [Mensagem de commit](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:41)

## 10/12 10:38 · sessao 3fca588fd6de · ATELA-PERGUNTA-PROPRIA-SEM-PAR · construtor · origem=Code

Corrigi o achado 2 da c24. `estado_da_lampada` agora devolve `None` por padrão quando falta `acesa`. Na ata sintética, `periodos_do_dia` e `marcos_apagados` reproduziram a leitura padrão do `main`. O censo dos 49 chamadores, com os modos antes e depois, está em [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:25).

O export e a pergunta sem par usam o modo lavrado. O export já veta a liberação quando há `batida_sem_par` ou `nao_sei`. A pergunta lê o marcador gravado ou o estado lavrado da ponta nominal. [folha/export.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/folha/export.py:1274) [ponto/services/lastro.py](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/ponto/services/lastro.py:165)

Os dois REDs falharam por asserção em `00df5477b` e passaram na cura. Cada mutante forçou `somente_lavrado=False` no respectivo leitor: ao compor os papéis de `periodos_do_dia` e ao ler a lâmpada em `marcos_apagados`. Ambos reproduziram as falhas esperadas. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:15)

Passaram 48 testes locais. A execução padrão dos testes que dependem de Django ficou limitada pela ausência de `django.test` e `django.db`. A suite integral, a certificação e a `sonda_d3` ficam [nao verificado]. [r.md](/home/ronald/wt-codex-atela-pergunta-propria-sem-par-055959/app/r.md:19) [nao verificado]

## 10/12 09:41 · sessao 90768ddec20b · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: verde | proximo: volta e verificador da c23 (00df5477b) | onde: logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642

### 1. Falhas por log

O lançador rodou `--only ponto` nas cinco cópias. Cada execução retornou `rc=1`. O `rc=0` em `r.rc` registra o fim do laço. [lanca.sh:3](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/lanca.sh:3) · [lanca.sh:5](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/lanca.sh:5) · [parcial.txt:1](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/parcial.txt:1)

| Log | Falhas |
|---|---|
| `base` (3) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2612), [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2632), [`Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2652). |
| `cura` (1) | [`Fatia2RegistroTest.test_MORDE_a_fatia_2_segue_REGISTRADA_com_o_pedido_de_patch`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2617). |
| `m1656` (2) | [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2617) e [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2638). |
| `m1743` (5) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2617), `LavraRazaoSobraTest.test_v2_contadores_conservam_o_universo` em três falhas ([subteste `atas_sem_razao=1`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2653), [subteste `atas_sem_razao=2`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2675) e [asserção final das atas legadas](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2697)), mais [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2724). |
| `migual` (3) | [`test_RED_pulo_apos_o_supra_compara_o_marco_da_ata`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2617), [`test_RED_pulo_nominal_em_dia_acontece_antes_do_supra`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2653) e [`Fatia2RegistroTest`](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2689). |

### 2. Falha de base

A falha comum é **`Fatia2RegistroTest`, coberta pelo VERMELHO-DE-BASE**. A mesma asserção acusa a ausência de `limite_decisao_rotulo` no `RELATO` nas duas cópias. O `Bug86` de `ponto.tests.test_a2_precedencia` foi o vermelho de relógio identificado no `red_c9`. O `red_c10` registra zero falhas desse teste. [base.log:2672](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2672) · [cura.log:2637](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2637) · [VERMELHO-DE-BASE/PROXIMO.md:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/PROXIMO.md:5) · [tri_red_c9/r.md:25](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/tri_red_c9/r.md:25)

### 3. RED da ATELA

- **Base e cura.** Os dois métodos falham na base pelo motivo certo. Ambos esperam uma chamada a `classificar_dia` e recebem zero, porque a base pula pela impressão em dia antes de chegar ao supra. O `TypeError` de preparo da rodada anterior foi superado. Os dois métodos passam na cura, cuja única falha é Fatia2. [base.log:2629](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2629) · [base.log:2649](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base.log:2649) · [cartorio.py da base:1560](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/base/app/ponto/services/cartorio.py:1560) · [tri_red_c9/r.md:5](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/tri_red_c9/r.md:5) · [cura.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642)
- **`m1656` morre pelo motivo certo.** Ao desativar o pulo anterior ao supra, o caso nominal faz uma chamada a `classificar_dia` quando esperava zero. [cartorio.py de m1656:1656](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656/app/ponto/services/cartorio.py:1656) · [m1656.log:2634](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1656.log:2634)
- **`m1743` morre pelo motivo certo.** Sem o pulo posterior ao supra, o caso de marcos iguais retorna `(pulados, julgadas) = (0, 1)` quando esperava `(1, 0)`. As três falhas de `razao_sobra_lavra` são o efeito esperado da mesma guarda desativada. O horizonte conta zero onde esperava uma e duas atas, e as atas legadas são relavradas. [cartorio.py de m1743:1743](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743/app/ponto/services/cartorio.py:1743) · [m1743.log:2643](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2643) · [m1743.log:2672](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2672) · [m1743.log:2694](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2694) · [m1743.log:2720](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/m1743.log:2720)
- **`migual` morre pelo motivo certo nos dois métodos.** Ao trocar a igualdade de `batida_sem_par` por `True`, o mutante pula quando o marco mudou entre as atas. Ambos obtêm `(1, 0)` e esperavam rejulgar, `(0, 1)`. A falha adicional no nominal era prevista na c23. [cartorio.py de migual:1744](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual/app/ponto/services/cartorio.py:1744) · [migual.log:2643](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2643) · [migual.log:2679](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/migual.log:2679) · [construtor_c23/r.md:18](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/construtor_c23/r.md:18)

### 4. Encaminhamento

**Sim. A c23 pode seguir para a volta e para o verificador.** O `red_c10` fecha o item ORM do handback. A medida de dinheiro da `sonda_d3` continua registrada como pendência de aval para fechar a obra. [PROXIMO.md:95](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/PROXIMO.md:95) · [cura.log:2642](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c10/cura.log:2642) · [handback_verificador.md:7](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:7) · [handback_verificador.md:6](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/final_c5/handback_verificador.md:6)

## 10/12 09:39 · sessao fa3f2efd87c0 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Retirei os seis congelamentos da c10. A comparação estática confirmou que o Bug86 da c8 e os arquivos da c11 foram preservados. A worktree ficou sem commit, com o relato e a linha `LEI-AKITA` em `app/r.md`. [app/r.md:5](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/r.md:5)

O mutante remove os seis decoradores de classe e seus congelamentos internos, mantendo o relógio próprio do Bug86. Na triagem, os 40 testes passaram em cada rodada de 10/12, 13/12 e 21/12, com zero RED demonstrados para a c10. [tri_red_c13/r.md:13](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c13/r.md:13)

A execução da suite nesta árvore ficou a cargo da sessão [nao verificado]. [app/r.md:17](/home/ronald/wt-codex-vermelho-de-base-0612-2210-060351/app/r.md:17) [nao verificado]

## 10/12 09:33 · sessao 972d5adb772c · VERMELHO-DE-BASE-0612-2210 · leitura · origem=Code

RESUMO: achado 1 | proximo: retirar os seis congelamentos do diff da c10 e rodar nova inteira | onde: logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:37

**1. O relógio pegou nas três datas pedidas.** O lançador rodou só `ponto.tests.test_a2_precedencia` em cada cópia. As linhas `RELOGIO` confirmam o instante no setup e no corpo do teste. [lanca.sh:3](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/lanca.sh:3)

| Cópia | Instante efetivo | Data local | Evidência |
|---|---|---|---|
| `d1012` | `2026-12-10T12:00:00+00:00` | `2026-12-10` | [d1012.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:5) |
| `d1312` | `2026-12-13T12:00:00+00:00` | `2026-12-13` | [d1312.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:5) |
| `d2112` | `2026-12-21T12:00:00+00:00` | `2026-12-21` | [d2112.log:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:5) |

O Bug86 manteve o congelamento próprio da c8 nas três rodadas, com gravação em **06/12 às 12h UTC** e leitura em **20/12 às 12h UTC**. [d1012.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:18) · [d1012.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:20) · [d1312.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:18) · [d1312.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:20) · [d2112.log:18](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:18) · [d2112.log:20](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:20)

**2. As seis classes ficaram verdes nas três datas medidas, antes dos congelamentos de `25af67f83`.** Na base instrumentada `63d60c953`, cada rodada registrou `Ran 40` e `OK`. O placar é **0 de 6 classes com RED demonstrado** para justificar a c10. Outras datas [nao verificado]. [handback_verificador.md:5](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/final_c11/handback_verificador.md:5) · [tri_red_c12/r.md:11](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:11) · [d1012.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1012.log:65) · [d1312.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d1312.log:65) · [d2112.log:65](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/red_c13/d2112.log:65)

**3. O FAIL da ATELA se explica pelo relógio solto na fixture antiga do Bug86.** A rodada `--only ponto` usou `3f999cba7` mais o teste da ATELA, com a fixture anterior à c8. Ela gravava as batidas de 09/12 antes de congelar a leitura em 20/12. Em 10/12, o `post_save` podia acionar o cartório e lavrar `ok` antes da primeira asserção, que esperava `sem_certidao`. Foi essa a divergência registrada. A c8 passou a gravar em 06/12, quando o dia 09/12 ainda era futuro. O mesmo label isolado em `828717693` segue [nao verificado]. [tri_red_c12/r.md:15](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:15) · [tri_red_c12/r.md:17](/home/ronald/saas-hasner/logs/VERMELHO-DE-BASE-0612-2210/tri_red_c12/r.md:17) · [base.log:2684](/home/ronald/saas-hasner/logs/ATELA-PERGUNTA-PROPRIA-SEM-PAR/red_c9/base.log:2684)

## 10/12 09:27 · sessao 5e7a29c2eb3e · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: verde | proximo: decidir o item 1 | onde: app/docs/RELATO.md:5

```json
{
  "total": {
    "tipos_vivos": 39,
    "tipos_com_60": 36,
    "colabs_vigentes": 186,
    "dias_previstos": 2806,
    "minutos_mes": 166605,
    "minutos_mes_com_60": 164040
  },
  "por_empresa": [
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 138, "dias_previstos": 2123, "minutos_mes": 126030, "minutos_mes_com_60": 125580},
    {"colabs_vigentes": 45, "dias_previstos": 638, "minutos_mes": 37875, "minutos_mes_com_60": 35760},
    {"colabs_vigentes": 3, "dias_previstos": 45, "minutos_mes": 2700, "minutos_mes_com_60": 2700},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0},
    {"colabs_vigentes": 0, "dias_previstos": 0, "minutos_mes": 0, "minutos_mes_com_60": 0}
  ]
}
```

Universo: tipos de escala vivos com duração de intervalo e sem janela fixa, quantos têm 60 min e quantos colaboradores têm vínculo vigente. Agregados da saída raspada fornecida (bin/codex_pergunta.sh:910). Critério exato de vigência [nao verificado].  
Mês: `dias_previstos` conta dias de trabalho previstos por colaborador. `minutos_mes` soma os minutos de intervalo nesses dias e `minutos_mes_com_60` soma a parcela dos intervalos de 60 min. Competência e fórmula exata da sonda [nao verificado].  
“Duração declarada” é o valor de `TipoEscala.intervalo_duracao_min` que o código lê na ausência de janela aplicável. O campo tem padrão de 60 min (app/ponto/juiz_batida.py:118, app/ponto/juiz_batida.py:150, app/escala/models.py:110).

## 10/12 09:18 · sessao 571749a9424c · PAR-PELO-TURNO · construtor · origem=Code

Implementei a c16 na cópia. O motor e o calculador consultam o carimbo do pareador por `ler_c9`. O censo por grep e AST encontrou **0 sítios que avaliam C9 por conta própria**. A linha `2691` da base foi conferida byte a byte. [Predicado e censo](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:5)

**RED-CERTO.** A c15 apresentou 19 falhas de asserção na bateria de 56 testes. Na cópia editada, passaram os 56, mais 4 controles da classe 19 e 19 do selo L-086, em memória com substitutos de Django. Os 14 mutantes falharam por asserção. [Resultados](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:15) [nao verificado]

- **Motor:** esvaziar o índice, retirar a guarda da ata, retirar a saída antecipada do 12x36, admitir C9 na HE diária ou semanal do Partido e retirar as proteções do Comercial na dobra avulsa, no excedente avulso ou no recálculo mensal. [Mutantes do motor](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:23)
- **Publicação e calculador:** omitir o carimbo, ignorá-lo nos segmentos, na dobra, na partição mista ou na promoção da folga em feriado, e restaurar o leitor c14 que julga pelo próprio DNA. No teste novo da partição mista, a remoção da guarda elevou cada rubrica de HE100 de 1 h para 16 h. [Mutantes do calculador](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:31) [nao verificado]

A suíte oficial retornou **rc 1** na importação de `django.core`, antes dos testes. O comando completo está no relato. Django real, produção e competências exportadas ficam **[nao verificado]**. [Comando e resultado](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:42) [nao verificado]

O commit ficou pendente pela proibição inicial do brief e porque os metadados do worktree ficam fora das raízes autorizadas. `OBRA: PAR-PELO-TURNO` e a linha `LEI-AKITA` completa estão no relato para a sessão colher. [Entrega](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:55) [nao verificado]

## 10/12 09:16 · sessao 87752d700d52 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

Implementei a L-032 na cópia. O espelho e o contador de bordas agora usam todas as janelas fixas do vínculo do dia no mesmo cálculo de realizado que a grade usa. [Espelho](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/services/espelho.py:253) · [Bordas](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/ponto/services/bordas_realizado.py:76) · [Grade](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/escala/utils.py:2179)

| Caso | Base → cura |
|---|---:|
| 08h–18h, duas pausas, só a primeira batida | 540 → **480 min** |
| 12h30–18h, pausa cadastrada de 12h a 13h | 330 → **300 min** |
| 07h–17h, duas pausas fixas, realizado / janela | 570/30 → **510/90 min** |

Os três casos falharam na base pelos valores acima e passaram com a cura. O mutante que passa só `[:1]` das janelas derrubou os dois casos com duas pausas. O mutante que descarta janelas iniciadas antes da entrada derrubou o caso das 12h30. Os controles de bordas também falharam com seus mutantes. Ao todo, **25 testes passaram em memória**. [Resultados e mutantes](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:13) [nao verificado]

O comando dos módulos retornou `rc 1` na importação por ausência de Django. Suíte e certificação pelo Code e pelo Opus [nao verificado]. O patch ficou sem commit por causa da proibição explícita do brief. A linha LEI-AKITA completa está no relatório. [Comando e pendências](/home/ronald/wt-codex-oraculo-e6-43-defeitos-190242/app/r.md:34) [nao verificado]

## 10/12 09:14 · sessao 352b70dd1945 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Retirei `erro_entrada_da_saida` da cópia de trabalho. A aprovação avulsa e a aprovação em lote voltaram ao texto da base, como confirma o diff contra `5aae4ee0c`. [r.md:5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:5)

Removi `test_RED_dp_recusa_saida_sem_entrada_apuravel` e registrei o motivo na linha `DIA-ERRO-ENTRADA-DA-SAIDA`. O teste passou com o código do c18 e falhou nas quatro combinações quando retirei a função e suas chamadas e restaurei a condição original da aprovação avulsa. [r.md:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:9) [r.md:15](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:15) [nao verificado]

Os 8 testes do recorte de justificativas passaram. Na seleção ampla, 326 passaram e 28 deram erro por dependências ausentes. A suíte Django/PostgreSQL ficou pendente. [r.md:15](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:15) [r.md:27](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:27) [nao verificado]

Segui a proibição explícita de commit. O `HEAD` segue em `f9de8ef70`, então a prova vale para o diff da cópia de trabalho. A mensagem com `OBRA` e `LEI-AKITA` está no relatório. [r.md:14](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:14) [r.md:31](/home/ronald/wt-codex-dia-da-batida-juiz-unico-185631/app/r.md:31)

## 10/12 09:12 · sessao 2a78dddd0fc6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e rodar os módulos ORM, depois opus verificador | onde: app/r.md:32

A cura c10 está no diff da cópia. No censo AST dos caminhos mensais e consumidores pedidos, os vetos paralelos passaram de **4 para 0**. O censo amplo também registra os três gates de admissão A07. [Censo e referências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:12)

**135 testes sem banco passaram.** Os mutantes observados retiraram a GUARDA, restauraram o veto por K6 ou status, apagaram o DIFF prévio, retiraram a classificação ou o filtro de status da Pauta, suprimiram a Pauta mensal nas folgas, recolocaram a invalidação incondicional ou os dois disparos de férias e retiraram o filtro de empresa da foto E4B. O selo E4B ficou em **77 asserts**. [REDs e mutantes](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:18) · [Comandos e resultados](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:30) [nao verificado]

A execução de integração parou na importação do Django. ORM, suíte inteira, DIFF de impacto em sombra e produção [nao verificado]. O commit ficou pendente pela proibição expressa no brief. O corpo com `OBRA` e `LEI-AKITA` está no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210708/app/r.md:69). [nao verificado]

## 10/12 09:09 · sessao 5f6064467f8b · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde 0 | proximo: executar a sonda na sombra | onde: app/config/settings/sombra.py:49

```python
import json

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

if (connection.settings_dict["NAME"], connection.settings_dict["HOST"]) != (
    "sombra", "sombra_db"
):
    raise SystemExit(2)

with schema_context("juliani"), transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")

    from colaboradores.models import Empresa
    from escala.alimentacao import (
        escalas_do_periodo_por_colab,
        q_vinculo_cobre_a_data,
        vinculo_do_dia,
    )
    from escala.models import CelulaDia, EscalaColaborador, TipoEscala
    from ponto.janelas import janela_atual
    from ponto.juiz_batida import intervalo_cadastrado

    hoje = timezone.localdate()
    vinculos_hoje = EscalaColaborador.objects.filter(q_vinculo_cobre_a_data(hoje))
    tipos_em_uso = TipoEscala.objects.filter(
        pk__in=vinculos_hoje.order_by().values("tipo_escala_id"),
        intervalo_duracao_min__gt=0,
    )
    duracao_por_tipo = {
        tipo.pk: tipo.intervalo_duracao_min
        for tipo in tipos_em_uso
        if not tipo.pausas_cadastradas() and not tipo._hpd_declara_intervalo()
    }
    vinculos_alvo = vinculos_hoje.filter(tipo_escala_id__in=duracao_por_tipo)

    por_empresa = []
    colabs_total = set()
    for empresa in Empresa.objects.only("dia_inicio_competencia").order_by("pk"):
        inicio, fim = janela_atual(hoje, empresa)
        colabs = set(
            vinculos_alvo.filter(colaborador__empresa=empresa)
            .order_by()
            .values_list("colaborador_id", flat=True)
            .distinct()
        )
        colabs_total.update(colabs)

        celulas = {
            (celula.colaborador_id, celula.data): celula
            for celula in CelulaDia.objects.filter(
                colaborador_id__in=colabs, data__range=(inicio, fim), trabalha=True
            ).only("colaborador", "data", "escala_geradora", "dna").order_by()
        }
        vinculos = escalas_do_periodo_por_colab(
            colabs, inicio, fim,
            mais={celula.escala_geradora_id for celula in celulas.values()},
        )

        dias_previstos = minutos_mes = minutos_mes_com_60 = 0
        for (colab, dia), celula in celulas.items():
            vinculo = vinculo_do_dia(colab, dia, vinculos.get(colab, ()), celulas=celulas)
            if vinculo is None or vinculo.tipo_escala_id not in duracao_por_tipo:
                continue
            pausas = tuple(
                (inicio_pausa, fim_pausa)
                for inicio_pausa, fim_pausa in vinculo.pausas_do_dia(dia, celulas=celulas)
                if inicio_pausa != fim_pausa
            )
            minutos, fonte = intervalo_cadastrado(
                vinculo.tipo_escala, dna=celula.dna or {}, pausas=pausas
            )
            if fonte == "duracao declarada":
                dias_previstos += 1
                minutos_mes += minutos
                if minutos == 60:
                    minutos_mes_com_60 += minutos

        por_empresa.append({
            "colabs_vigentes": len(colabs),
            "dias_previstos": dias_previstos,
            "minutos_mes": minutos_mes,
            "minutos_mes_com_60": minutos_mes_com_60,
        })

resultado = {
    "total": {
        "tipos_vivos": len(duracao_por_tipo),
        "tipos_com_60": sum(minutos == 60 for minutos in duracao_por_tipo.values()),
        "colabs_vigentes": len(colabs_total),
        "dias_previstos": sum(linha["dias_previstos"] for linha in por_empresa),
        "minutos_mes": sum(linha["minutos_mes"] for linha in por_empresa),
        "minutos_mes_com_60": sum(linha["minutos_mes_com_60"] for linha in por_empresa),
    },
    "por_empresa": por_empresa,
}
print(json.dumps(resultado, indent=2))
```

- `tipos_vivos` conta tipos com duração positiva, sem par fixo completo nos campos do modelo ou em `horarios_por_dia`, e com pelo menos um vínculo que cobre a data da coleta. `app/escala/models.py:110`, `app/escala/models.py:233`, `app/escala/models.py:262`, `app/escala/models.py:871`, `app/escala/alimentacao.py:227`.
- `tipos_com_60` conta, desse conjunto, os tipos com 60 gravado. O default e o preenchimento explícito com 60 produzem o mesmo valor. `app/escala/models.py:110`, `app/escala/services/cadastro_tipo.py:240`.
- `colabs_vigentes` conta pessoas distintas com vínculo que cobre hoje e aponta para um desses tipos. Cada posição em `por_empresa` representa uma empresa, agrupada pelo vínculo do colaborador com a empresa. `app/escala/alimentacao.py:227`, `app/colaboradores/models.py:321`.
- `dias_previstos` conta células gravadas com `trabalha=True` desses colaboradores na janela corrente de cada empresa, quando o vínculo do dia aponta para um tipo do conjunto e o leitor escolhe a duração. `app/ponto/janelas.py:72`, `app/escala/models.py:1696`, `app/escala/alimentacao.py:281`, `app/ponto/juiz_batida.py:127`.
- `minutos_mes` soma um intervalo cadastrado por dia contado. `minutos_mes_com_60` soma a parcela dos dias em que o leitor devolve 60 por duração. O motor consulta esse leitor com o DNA e as pausas do dia. Valores da sonda [nao verificado]. `app/ponto/juiz_batida.py:144`, `app/ponto/motor_calculo_v2.py:2134`.

_11331 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
