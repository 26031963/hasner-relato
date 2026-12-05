# CODEX-ESTADO

> Ultima resposta processada: **05/12/2026 00:53** · publicado em **05/12/2026 00:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 05/12 00:53 · sessao 0de559353de3 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fixar os valores do Placar, resolver o RED de por_frente e fechar a validação do manifesto | onde: bin/placar_grade.py:648
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O Placar recalcula na raspagem.** A tomada fixa rodada, HEAD, SHA da Grade, recibo e medição `sem_obra`. Na publicação, o Placar relê a Grade privada e refaz contagens e médias. Na mesma tomada, injetei `pct = 7` só na raspagem. A média da ESPINHA-E saiu `100.0` no Placar privado e `7.0` no público, com rc 0. A testemunha comum ainda falta. (`bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`, `bin/placar_grade.py:667`, `bin/placar_grade.py:711`)
2. **O teste de `por_frente.md` passa na base.** Ele mata o mutante também na base, porque a leitura privada já existia. A lacuna de cobertura da c17 foi fechada. O requisito literal de RED na base continua pendente para esse teste novo. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1098`, `app/docs/PROMPTS.md:3225`)
3. **Mutante novo vivo, 100/100.** Excluí apenas `nascentes.md` da comparação dos SHA-256. Acrescentei `Nascentes de outra rodada` ao arquivo local e ao privado, preservando os manifestos. O controle deu `DIVERGE: nascentes.md` e reteve a publicação. O mutante deu rc 0 no `--check` e publicou a nascente adulterada junto dos outros quatro arquivos idênticos aos da emissão A. Os testes atuais adulteram `espinha_v0.md` na cópia privada. (`bin/gerar_inventario.py:511`, `bin/gerar_inventario.py:517`, `bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1093`)
4. **O reaproveitamento aceita manifesto inválido.** Depois de emitir A, troquei só `emissao.sha256.json` por `{}`. `--check` deu rc 75. Com o mesmo deploy, `--se-novo-deploy` deu rc 0, deixou `{}` e o `--check` continuou em rc 75. Ao remover o manifesto na fixture, a mesma geração o refez. A guarda verifica a existência do arquivo. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:621`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`)

### Curas da c17 e provas

| Bloqueio da c17 | Resultado na origem | Repetição na base reconstruída |
|---|---|---|
| `--check` recalculava | Confere os bytes gravados antes de ler o deploy ou derivar a ESPINHA-E. (`bin/gerar_inventario.py:505`, `bin/gerar_inventario.py:677`) | `AssertionError`, rc 1 contra 0, com divergência em `espinha_v0.json` e `lista.md`. (`bin/tests/test_grade_publicada.py:1069`) |
| Publicação dependia do par local | Confere a cópia privada. Depois de o gerador avulso gravar B, a publicação ainda entrega A. (`bin/gerar_inventario.py:516`, `bin/relato.sh:174`) | `AssertionError`, `ESPINHA-E divergente da emissão da Grade` contra rc 0. (`bin/tests/test_grade_publicada.py:1085`) |
| Mutante de `por_frente.md` vivo | Agora cai na igualdade de bytes quando a frente local é alterada. (`bin/tests/test_grade_publicada.py:1103`, `bin/tests/test_grade_publicada.py:1106`) | Passou na base intacta. Caiu por `AssertionError` com a leitura local restaurada. (`bin/relato.sh:179`, `bin/tests/test_grade_publicada.py:1106`) |

Os quatro blobs atuais e os quatro reconstruídos em memória bateram com os prefixos do delta. A base deu **2 falhas de asserção, 1 passou, 0 erros**. Na c18, as **21 variantes reconstruídas** do relato morreram por asserção, com zero erros nos alvos. Os patches exatos do construtor e o vínculo dos blobs aos hashes de commit [nao verificado]. (`bin/gerar_inventario.py:505`, `bin/tests/test_grade_publicada.py:905`, `bin/tests/test_grade_publicada.py:1016`, `bin/tests/test_grade_publicada.py:1058`)

A comparação por AST preservou os **97 métodos anteriores e as 400 expressões de asserção**. O caso da Grade inválida mantém a recusa nas duas formas de gerar. A expectativa para `--check` mudou deliberadamente para aceitar a emissão anterior válida. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:834`, `bin/tests/test_grade_publicada.py:816`, `bin/gerar_inventario.py:505`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **Inventário, RELATO e `--check`.** O Inventário grava os mesmos cinco arquivos e o mesmo manifesto na rodada local e na privada. A etapa do RELATO raspa `lista.md`, `nascentes.md` e `por_frente.md` dessa cópia. A ESPINHA-E pública usa o JSON privado e renderiza novamente o par após raspar. Depois de B, o `--check` avulso aceitou B e só a chamada com `--copia-da-rodada A` comparou contra A. O texto `RELATO.md` segue uma entrada separada. (`bin/gerar_inventario.py:520`, `bin/gerar_inventario.py:634`, `bin/gerar_inventario.py:677`, `bin/relato.sh:174`, `bin/relato.sh:238`)
- **LEI-AKITA.** `projecao reconstruivel` existe no plano e é realizado no par ESPINHA-E. O Markdown sai do mesmo objeto raspado que é serializado no JSON. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:486`, `bin/gerar_inventario.py:528`)
- **Mão dupla pelo escopo, pouso bloqueado pela evidência.** O classificador retornou mão dupla para os quatro caminhos, todos em `bin/` ou `bin/tests/`. Zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP entra como agregado na tabela. O juiz do wrapper liberou os quatro caminhos, incluindo o conteúdo atual e anterior dos dois selos. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:296`, `bin/gerar_inventario.py:543`, `CLAUDE.md:249`)
- **Bateria local.** Passaram 59 testes de publicação, 37 de Placar e 4 de Inventário, com Git simulado e datas de prova fixadas em `[nao verificado]`. A Grade da cópia deu 469 obras, zero recusas e Markdown igual à projeção. A ESPINHA-E leu 77 e emitiu 56. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_fonte_em_dados.py:801`, `bin/tests/test_placar_grade.sh:8`, `bin/gerar_inventario.py:466`)

Suíte integral do repositório, troca em disco nesta verificação, pouso, banco, logs e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:50 · sessao f150b673004c · RESOLVER-F1 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: colher o retorno e a testemunha do juiz por ID nos dois lados | onde: app/chamados/management/commands/medir_ramo_slot_celula.py:103  
leis lidas: LEI-AKITA 2 e 8 (CLAUDE.md:14, CLAUDE.md:29), L-099 (app/docs/LEIS.md:122), L-092 (app/docs/LEIS.md:125), L-113 (app/docs/LEIS.md:155), L-130 (app/docs/LEIS.md:151).

## 1. Passivo

| Veredito base → obra | Com célula | Sem célula |
|---|---:|---:|
| `sim → nao` | **118** | 0 |
| `nao → sim` | **153** | 0 |
| **Total** | **271** | **0** |

A contagem por direção bate com as **271 linhas de pergunta alteradas** no diff. Contei cada ID uma vez, inclusive `27394`, dividido entre dois blocos do diff. Excluí o marcador `LADO_TEM_RECORTE` e as linhas `NoneType: None`. A sonda chama o juiz real no universo carimbado `hora/data_hora`, com ou sem célula. O total de **41.853 por lado** foi informado no enunciado. A conferência dos TSVs integrais fica [nao verificado]. `diff_passivo_limpo.txt:1–1050` · [medir_passivo_slot_celula.py:62](/home/ronald/codex_ws/264d63693f0ce6dd54c828e0251c5808de08a9f8/app/chamados/management/commands/medir_passivo_slot_celula.py:62)

## 2. Ramo do juiz e dono L-099

- **118 `sim → nao`, com célula.** A perda é a **cura pedida**, de dono **ESTRUTURA**, se o `sim` anterior vinha de uma vinculada que deixou o marco cobrado sem prova. No ramo sem `SLOT` da obra, a vinculada precisa estar viva e coincidir em tipo e minuto civil com a luz de cada marco cobrado. Sem essa prova, o juiz ainda verifica destino encerrado fora da janela viva ou retratação com trilha. Há outro caminho possível. Para intervalo com célula, uma resposta vigente pode mudar o `SLOT` do marco fixo para o declarado ou cair em `PLANTIO_SEM_TS` por divergência de tipo. Se a mudança descarta uma testemunha que efetivamente provava o marco, é regressão de **ESTRUTURA**. A distribuição das 118 entre esses caminhos fica [nao verificado]. `app/chamados/juizes.py:417–427, 809–865` · `app/chamados/services/materializacao.py:702–725` · `app/docs/LEIS.md:122`
- **153 `nao → sim`, com célula.** O ganho é cura de **ESTRUTURA** se o novo `SLOT` encontra a batida do fato declarado ou se o ramo sem `SLOT` reconhece a vinculada que acendeu o marco devido. O juiz pode aprovar pelo vínculo na janela, por uma batida viva na janela do `SLOT` ou pela prova da luz no ramo sem `SLOT`. Aprovar um fato diferente do cobrado seria regressão. A direção do diff não distingue essas situações nem demonstra defeito de **CADASTRO** ou **BATIDA**. O ramo e o dono por ID ficam [nao verificado]. `app/chamados/juizes.py:255–284, 809–883, 999–1049` · `app/docs/LEIS.md:122`

| Grupo | ID | O que o dado e o código sustentam |
|---|---:|---|
| `nao → sim` | **25844** | A fixture nominal demonstra `PLANTIO_SEM_TS` com `True` quando a vinculada coincide com a luz da volta em **21:00/E**, e `False` com minuto ou tipo diferente. A execução desse ramo na Sombra fica [nao verificado]. `diff_passivo_limpo.txt:394–396` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:60–81, 171–181` |
| `nao → sim` | **26882** | Destino **22718**, o mesmo da `26883`, que mudou no sentido oposto. O ID do destino sozinho não identifica a prova. O ramo fica [nao verificado]. `diff_passivo_limpo.txt:418–422` · `app/chamados/juizes.py:809–883` |
| `nao → sim` | **27394** | O pareamento por ID confirma a troca apesar do `a` seguido de `c` no diff. A testemunha aceita pela obra fica [nao verificado]. `diff_passivo_limpo.txt:482–488` · `app/chamados/juizes.py:809–883` |
| `sim → nao` | **27212** | A fixture nominal demonstra `PLANTIO_SEM_TS` com `False` quando a vinculada das **12:00** acende a entrada e a saída do intervalo das **16:00** segue apagada. É o mecanismo da cura pedida. A execução desse ramo na Sombra fica [nao verificado]. `diff_passivo_limpo.txt:445–447` · `app/chamados/tests/test_sentinela_volta5_sem_banco.py:183–207` |
| `sim → nao` | **4518** | O destino é vazio dos dois lados, o que exclui a aprovação por destino encerrado na árvore lida. Um selo cita historicamente a pergunta como hora declarada sem batida no `SLOT`. O que sustentava o `sim` da base fica [nao verificado]. `diff_passivo_limpo.txt:34–36` · `app/chamados/juizes.py:854–865` · `app/chamados/tests/test_selo_escape_nao_e_declaracao.py:22–25` |
| `sim → nao` | **26883** | Destino **22718**, compartilhado com a `26882`. A troca oposta está provada. A via, o `SLOT` e as batidas da pergunta ficam [nao verificado]. `diff_passivo_limpo.txt:418–422` · `app/chamados/juizes.py:809–883` |

Os grupos sem célula têm zero trocas e zero IDs para amostrar. `diff_passivo_limpo.txt:5–1050`

## 3. Leitores das 118 perdas de lastro

| Leitor | Efeito sustentado pelo código |
|---|---|
| `vigia_carimbo` | Das 118, cada uma que tiver `validada_em` preenchido passa de `com_registro` para uma das três classes sem gravação. O acréscimo atribuível ao grupo é de **0 a 118**. Total efetivo e abertura por classe [nao verificado]. `app/chamados/services/vigia_carimbo.py:65–79, 111–141` |
| `passivo_validado` | Cada integrante que entrar no vigia como sem gravação soma no `alvo`. `slot_nao_derivavel` e `plantio_fora_do_slot` entram em `fora_do_escopo`. `sem_plantio_nenhum` segue para os filtros do reparo e a releitura antes do ato. Quantos entram ou seriam plantados [nao verificado]. `app/chamados/services/passivo_validado.py:58–65, 336–372, 457–468` |
| **C6** | No degrau 6, `sim → nao` no lastro vira `morta → viva`. Validação, tranca, resposta, via, luz, veredito da célula e lei do dia podem decidir antes. Quantas das 118 chegam ao degrau e voltam a ficar vivas [nao verificado]. `app/chamados/juizes.py:1535–1625` |
| **S143** | **0 das 118** entram no laço direto de carimbo na foto medida, pois ele exige `materializada_em IS NULL`. Nas pendentes elegíveis, a guarda pula as respondidas sem lastro. Entre as já carimbadas, pode haver efeito indireto pelo C6 na reabertura do credor ou no fecho da disputa. Quantas [nao verificado]. `app/chamados/services/disputa_emissao.py:1941–1955, 2050–2054, 2084–2135, 2227–2238` |
| **S144** | **0 das 118** entram no laço direto de carimbo na foto medida, pelo mesmo filtro de carimbo nulo. Nas pendentes elegíveis, o juiz `False` faz o S144 pular a pergunta antes da porta de carimbo. Efeito em futuros fechamentos [nao verificado]. `app/chamados/services/materializacao.py:2407–2422` |
| **Auditor I6** | A linha pode entrar se a disputa estiver fechada, sem recusa, e a pergunta não tiver simultaneamente vitalidade e porta visível. A via e, em certos casos, a data do carimbo determinam piso ou violação. Até **118** candidatas vindas deste grupo. Contagem efetiva [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:455–488, 525–548` |
| **Auditor S6** | Entre as 300 carimbadas sorteadas, uma integrante com lavra fresca `sim` passa a acusar deriva se o juiz der `nao`. Com lavra fresca `nao`, a troca pode retirar uma deriva. Amostra, lavras e saldo [nao verificado]. `app/chamados/management/commands/auditar_invariantes_chamados.py:1179–1205` |
| **`veredito_lavrado` / backfill** | Uma nova lavra que reproduza o `False` resulta em `nao`. A troca de código, por si, não é gatilho de `esta_stale`. O backfill compara o juiz com o campo gravado e só persiste divergências com `--apply`. Quantas das 118 têm lavra `sim` ou entrariam no backfill [nao verificado]. `app/chamados/veredito_lavrado.py:213–234, 254–277` · `app/chamados/management/commands/backfill_veredito_lavrado.py:100–146` |

## 4. Dinheiro

O delta é **minutos da hora declarada menos minutos do marco S139**, com ajuste de virada do turno. A sonda conta perguntas de intervalo `hora`, com célula, resposta vigente e pergunta viva, ainda sem validação pelo ato. As linhas citadas a seguir são as do bloco tabular de `dinheiro_obra.tsv`, com o cabeçalho na linha 1. `app/chamados/management/commands/medir_passivo_slot_celula.py:26–46, 95–129`

| Competência aberta | Empresa 2, divergentes / min | Empresa 3, divergentes / min | Empresa 4, divergentes / min | Total, divergentes / min | Sem comparação | Fonte |
|---|---:|---:|---:|---:|---:|---|
| 2026-10 | 37 / −4.669 | 11 / −226 | 1 / −12 | **49 / −4.907** | 58 | `dinheiro_obra.tsv:9–11` |
| 2026-11 | 106 / −9.214 | 37 / +588 | 3 / +253 | **146 / −8.373** | 162 | `dinheiro_obra.tsv:12–14` |
| 2026-12 | 39 / +144 | 9 / −33 | 7 / +245 | **55 / +356** | 88 | `dinheiro_obra.tsv:15–17` |
| **Total** | | | | **250 / −12.924** | **308** | `dinheiro_obra.tsv:9–17` |

**Exportadas intactas por hash: sim, nos 7 TXT vigentes da medida**, exportações `16`, `17`, `14`, `19`, `27`, `24` e `25`, pela igualdade base × obra informada. O comando calcula SHA-256 sobre o conteúdo de cada TXT vigente. A comparação independente com a saída da base e o efeito de eventual reprocessamento ficam [nao verificado]. `dinheiro_obra.tsv:2–8` · `app/chamados/management/commands/medir_passivo_slot_celula.py:82–93` · `app/folha/export.py:568–579, 685–699`

## 5. Veredito

**O passivo tem dono para tudo? Não.** Falta atribuição comprovada por ID para as **118 perdas** e os **153 ganhos**. O bloqueio é de evidência: o TSV traz o booleano e omite o ramo executado, o `SLOT`, a via, a ata, a batida e a trilha. As fixtures demonstram os mecanismos, mas a atribuição desses mecanismos às linhas da Sombra fica [nao verificado]. O próximo passo é colher os retornos e testemunhas dos 271 IDs em ambos os lados e conferir que reproduzem o diff. A sonda detalhada passa `agora` explicitamente, enquanto o c10 chama o juiz sem esse argumento. O corte precisa ser conferido na comparação. `app/docs/LEIS.md:122` · `app/chamados/management/commands/medir_passivo_slot_celula.py:62–73` · `app/chamados/management/commands/medir_ramo_slot_celula.py:103–110, 193–226`

Entreguei o conteúdo do `r.md` nesta resposta, em leitura pura. O teor independente do handback citado fica [nao verificado].

## 05/12 00:45 · sessao 8117b5bf3b85 · E4C-F8-FILA-POS-POUSO · leitura · origem=Code

RESUMO: vermelho 5 | proximo: sincronizar o selo com os 87 asserts e comparar os quatro smokes na base e na obra | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:24  
leis lidas: LEI-AKITA (origem e RED, `CLAUDE.md:11`, `CLAUDE.md:22`), PADRAO-NA-CURA (L-123, `app/docs/LEIS.md:144`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:38`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:13`).

Entrego o conteúdo de `r.md` nesta resposta. A cópia é somente leitura. Para o diff, consultei apenas os objetos Git dos hashes informados. `bin/codex_pergunta.sh:860`, `bin/codex_pergunta.sh:864`

### 1. Ausência — salvar atestado como falta

**Ambiente/infra do Chromium na medição.** O traceback mostra `Chromium sem medição concluída na etapa "carregando o documento no Chromium"` e registra `Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`. O instrumento devolve essa mensagem ao vencer o prazo de 30 s. O POST do cliente Django já havia passado pelas verificações de `204` e de persistência da falta aprovada. A falha veio antes dos asserts de efeito, chips e painel. D-Bus como causa do prazo vencido e reprodução na base [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:140`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:143`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:177`

### 2. Feriado — painel recortado na ficha real

**Ambiente/infra do Chromium na medição.** O subteste de `base.html`, página, feriado, largura 1366 esperava uma falha com `'fichaReal': True,.*'painelNaViewport': True, 'painelSemRecorte': False`. Recebeu a mesma mensagem de prazo vencido durante a carga do documento. O `assertRaisesRegex` falhou porque a sonda parou antes da comparação de geometria. D-Bus como causa deste bloco e reprodução na base [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:585`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:600`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/smoke_feriado_chromium.js:119`

### 3. Pautas — remetente abre a própria pauta

**Ambiente/infra da sonda é hipótese.** Em `pra_mim`, o traceback traz `SEM-LINHA []`. A sonda chegou à busca no DOM, encontrou zero rótulos com o título esperado e retornou antes do clique. Os asserts sobre POST e `lido_em` ficaram depois desse ponto. A causa de a lista estar sem os rótulos, o papel do temporizador e a reprodução na base estão [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:85`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:205`

### 4. Pautas — clicar no texto

**Ambiente/infra da sonda é hipótese.** Em `supervisao`, com `no_texto=True`, o traceback também traz `SEM-LINHA []`. A sonda retornou antes da linha que escolhe o texto como alvo. O assert de zero POSTs ficou depois desse ponto. A causa de a lista estar sem os rótulos e a reprodução na base estão [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:91`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:211`

O diff `889952d54..91c8a538e` preserva os arquivos dos quatro smokes, o instrumento Chromium compartilhado e o template do copiloto. Essa igualdade é de código. O resultado dos smokes em `889952d54` está [nao verificado]. `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/templates/core/_copiloto.html:359`

### 5. Chamados — contagem de asserts

**Diff da obra, confirmado.** O traceback mostra `87 != 85`. O teste leu `test_e4_backfill_porta_c3.py` do mesmo diretório, contou **87** pela AST e comparou com **85** da tabela `ASSERTS_MAIN`. A obra adicionou o arquivo contado e a entrada da tabela. Ambos estavam ausentes em `889952d54` e em `c3a691007`. Em `a4e445bf1`, a contagem era 85. `d8c3bcde7` acrescentou os dois `self.assert*` das linhas 660 e 661 e deixou a tabela em 85. A recontagem da cópia deu 87. `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:31`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:83`, `app/chamados/tests/test_e4_backfill_porta_c3.py:660`, `app/chamados/tests/test_e4_backfill_porta_c3.py:661`

**Linha a curar:** atualizar `ASSERTS_MAIN['test_e4_backfill_porta_c3']` de 85 para **87** na linha 24 e registrar no comentário os dois asserts da recusa de destino de empresa sem trava. O padrão é **Architecture Conformance Test**. O selo da obra exige igualdade exata entre a contagem AST e a referência declarada. A cura preserva a igualdade, o contador e os asserts de comportamento. `app/docs/GLOSSARIO.md:15`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52`, `app/chamados/tests/test_e4_backfill_porta_c3.py:655`

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_salvar_atestado_como_falta_atualiza_efeito_chips_e_painel` | Ambiente/infra — prazo da medição Chromium | `app/core/tests/test_smoke_clique_ausencia_efeito.py:168` |
| `test_MORDE_painel_recortado_na_ficha_real` | Ambiente/infra — prazo da medição Chromium antes da geometria | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | `SEM-LINHA []` antes do clique. Ambiente/infra é hipótese [nao verificado] | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:199` |
| `test_MORDE_clicar_o_texto_e_nao_o_rotulo_nao_posta` | `SEM-LINHA []` antes do clique. Ambiente/infra é hipótese [nao verificado] | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:210` |
| `test_contagem_dos_asserts_igual_ao_main` | Diff da obra — 87 medidos, 85 declarados | `app/chamados/tests/test_e4c_f5_duble_conforme.py:24`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52` |

**Contador == 5.**

## 05/12 00:45 · sessao f121f731d0cf · OS6-BOTAO-DO-DIA · leitura · origem=Code

RESUMO: vermelho | proximo: obter o diff da base e conferir o JSON e o DOM de Pra mim | onde: app/pautas/tests/test_smoke_clique_pauta_lida.py:174
leis lidas: LEI-AKITA 1 e 5 (`CLAUDE.md:11`, `CLAUDE.md:22`), prova por arquivo:linha (`CLAUDE.md:151`), L-123 (`app/docs/PLANO-PADROES.md:61`), `suite-e-pistas` (`.claude/skills/suite-e-pistas/SKILL.md:38`) e `cura-e-selos` (`.claude/skills/cura-e-selos/SKILL.md:16`).

A cópia de leitura é um `git archive` e o `git diff 0a1b59ab1..8c2a8e296` retornou `not a git repository`. Entrego o conteúdo de `r.md` nesta resposta porque a cópia é somente leitura. A atribuição ao diff e a existência de falhas já na base ficam [nao verificado]. `bin/codex_pergunta.sh:775`, `bin/codex_pergunta.sh:987`.

### Prova textual do anexo

- **T — 7 erros de execução do Chromium.** O traceback termina em `subprocess.TimeoutExpired` e `timed out after 120 seconds` enquanto o subprocesso executava `chromium --dump-dom` sobre `file://`. Em Tipo de Ausência, a exceção ocorre antes da leitura do veredito e das verificações de POST e gravação. Em Folha, ocorre após o HTTP 200, antes de o navegador devolver as medidas de geometria. A falha imediata é do instrumento. A origem do travamento no navegador, no host ou no conteúdo carregado fica [nao verificado]. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:104`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:145`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:154`, `app/core/tests/test_smoke_chromium.py:115`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:261`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:265`.
- **M — 4 falhas de medição no smoke de feriado.** Os quatro blocos trazem `Chromium sem medição concluída na etapa "carregando o documento no Chromium"` e `errosConsole: []`. Essa é a etapa inicial do driver, que devolve a mensagem ao expirar a espera de 30 s sem avanço registrado. O assert de `motivo` falha antes da comparação das medidas. Por isso o `assertRaisesRegex` recebe o diagnóstico do instrumento em cada mutante. A causa da falta de medição fica [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:30`, `app/core/tests/smoke_feriado_chromium.js:54`, `app/core/tests/smoke_feriado_chromium.js:113`, `app/core/tests/smoke_feriado_chromium.js:119`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:582`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`.
- **E — 1 falha no processo do smoke de feriado.** O Python acusa `1 != 0` no retorno do Node. O stderr traz `Error: Chromium encerrou (0)`, produzido pelo callback de saída do Chromium, e `Failed to connect to socket /run/dbus/system_bus_socket: No such file or directory`. A falha observada é do processo do instrumento, antes de o Python validar o resultado da medição. O papel causal do D-Bus e o motivo do encerramento ficam [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:24`, `app/core/tests/smoke_feriado_chromium.js:41`.
- **P — 1 falha antes do clique em Pautas, com causa [nao verificado].** A sonda devolveu `SEM-LINHA []`. Ela encontrou a raiz e a subaba, mas, na checagem agendada para 700 ms, coletou zero rótulos com o seletor esperado. O teste parou no assert que exigia um dicionário, antes de reenviar o POST e verificar `lido_em`. O teste verifica HTTP 200 no GET, mas o anexo não traz o corpo da resposta. O primeiro ponto a conferir é se a pauta A veio em `enviadas` e se `desenhar` chegou a inserir seu rótulo. A origem da ausência entre resposta, renderização e temporização fica [nao verificado]. `app/pautas/tests/test_smoke_clique_pauta_lida.py:75`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:84`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:170`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:203`, `app/pautas/views.py:66`, `app/templates/core/_copiloto.html:359`, `app/templates/core/_copiloto.html:492`.

**Linha a curar e padrão quebrado pela obra** ficam [nao verificado] para os 13 blocos. O próximo passo é ler o diff da base indicada. Para Pautas, a evidência que falta é o `enviadas` do GET e o estado de `#hx-pautas-lista` na hora da sonda. `CLAUDE.md:22`, `app/docs/PLANO-PADROES.md:62`, `app/pautas/views.py:66`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:86`.

| Teste | Causa observada | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_MORDE_o_clique_na_linha_salva_na_porta_de_editar_e_o_codigo_nao_muda` | Ambiente/instrumento (T). Chromium excedeu 120 s na edição. | `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97` |
| `test_MORDE_sem_nome_o_navegador_nao_posta_e_nada_grava` | Ambiente/instrumento (T). Chromium excedeu 120 s antes do veredito `SEM-POST`. | `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:143`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97` |
| `test_1366x768_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | Ambiente/instrumento (T). Chromium excedeu 120 s a 1366×768 com o badge aceso. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:286`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1366x768_o_atalho_Tela_anterior_NAO_custa_fileira` | Ambiente/instrumento (T). Chromium excedeu 120 s na medição do atalho a 1366×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:413`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_a_barra_nao_transborda_e_o_console_esta_limpo` | Ambiente/instrumento (T). Chromium excedeu 120 s antes de medir barra e console a 1920×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:272`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | Ambiente/instrumento (T). Chromium excedeu 120 s a 1920×768 com o badge aceso. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:283`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_1920_o_atalho_Tela_anterior_NAO_custa_fileira` | Ambiente/instrumento (T). Chromium excedeu 120 s na medição do atalho a 1920×768. | `app/folha/tests/test_retrato_folha_smoke_chromium.py:410`, `app/core/tests/test_smoke_chromium.py:115` |
| `test_MORDE_gatilho_ausente` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `Gatilho ausente no calendário`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:607`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_painel_recortado_na_ficha_real` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'painelSemRecorte': False`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:600`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_painel_sobre_o_gatilho` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'distancia': 0, 'painelEncostado': False`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:625`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_MORDE_viewport_do_host` | Ambiente/instrumento (M). O prazo expirou na etapa inicial e o mutante esperava `'larguraViewport': 1365`. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:604`, `app/core/tests/smoke_feriado_chromium.js:119` |
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` | Ambiente/instrumento (E). Node retornou 1 com `Chromium encerrou (0)` no subteste `base.html`, página, 1366. | `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/smoke_feriado_chromium.js:41` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | Causa [nao verificado] (P). A sonda retornou `SEM-LINHA []` antes do clique. | `app/pautas/tests/test_smoke_clique_pauta_lida.py:90`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174` |

**Contador == 13** no anexo e na tabela. São **7 ERROR** (T) e **6 FAIL** (4 M + 1 E + 1 P). `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/core/tests/test_smoke_chromium.py:115`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:766`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:174`.

## 05/12 00:43 · sessao accd71df4cc2 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

**c18 implementada e verde nos testes locais.** O `--check` confere os cinco arquivos pelo manifesto SHA-256 gravado na emissão. O RELATO raspa e valida a cópia privada de A mesmo depois que uma geração avulsa grava B no inventário local. [gerar_inventario.py](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:505) · [relato.sh](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/relato.sh:174) [nao verificado]

- **RED 1.** Na base fornecida, adiantar só o histórico fez `--check` divergir em `espinha_v0.json` e `lista.md`. O mutante que volta a ler o deploy e rederivar a ESPINHA-E reproduziu a falha por `AssertionError`. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1058) [nao verificado]
- **RED 2.** Na base, gerar B fez a publicação de A falhar por `AssertionError` com `ESPINHA-E divergente da emissão da Grade`. O mutante que volta a comparar A com o par local B reproduziu a recusa. Também morreram os mutantes que ignoram a cópia privada explícita no `--check` e que pulam a conferência dos bytes privados. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1075) [nao verificado]
- **Bloqueio 3.** O teste passou na base, que já lia `por_frente.md` da cópia privada. Redirecionar só esse arquivo para o inventário local fez o teste falhar por `AssertionError` na comparação dos bytes, com `Frente de outra rodada` na saída. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1098) [nao verificado]

**Resultados locais:** publicação **59/59**, Grade em dados **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n bin/relato.sh` com rc **0**. As **16 variantes reconstruídas** do laudo e as **5 da c18** morreram por `AssertionError`, com zero erros nos alvos. Os patches exatos anteriores [nao verificado]. [Resultados e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:22)

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [msg_c18.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c18.txt:1). Suíte integral, certificação pelo Code e pelo verificador, e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:42 · sessao 2cbd2bcb55f1 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code confere os REDs e Opus alinha a bateria Bash | onde: bin/tests/test_suite_rota_pista.sh:257
leis lidas: CLAUDE.md:11, :14, :17, :22, :26, :29, :31, :33, :58, :243; app/docs/PROMPTS.md:3258, :3265, :3515.

A suíte Python inteira passou na cópia com **rc 0, `Ran 93 tests`, `OK`**. Na base `29e9f5cef`, os seis REDs deram **rc 1, `Ran 6 tests`, `FAILED (failures=22)`**, com as falhas dos subcasos registradas. Os nove mutantes deram rc 1 e `FAILED`. [Saída local](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:22)

| Item | Regra removida pelos mutantes |
| --- | --- |
| 1. IFS | Retirar o IFS explícito do split de `LABELS` e voltar a unir as chaves do recibo remoto com o IFS ambiente. `app/r.md:93` |
| 2. Escritor | Pular a guarda de destinos do wrapper, permitindo sobrescrever o TSV por um alias. `app/r.md:95` |
| 3. Pre-opus | Aceitar `--only` e extras, ou dispensar `Found − podados = Ran`. `app/r.md:96` |
| 4. Escopo | Usar o argv pedido quando a prova falta e aceitar a última linha quando a prova se repete. `app/r.md:98` |
| 5. Legado | Exigir `Ran` para contar a inteira registrada em cinco campos. `app/r.md:99` |
| 6. Coleta | Remover o NUL depois de SSH retornar 0, ou gravar a hora local no campo `fim` remoto. `app/r.md:100` |

**Bloqueio de integração.** O selo Bash protegido ainda exige que `pre-opus -- --failfast` chegue à trava. A c5 recusa extras antes da rota, conforme pedido. A bateria Bash completa, o primeiro efeito em produção e eventual truncamento silencioso no servidor ficam [nao verificado]. `bin/tests/test_suite_rota_pista.sh:257`, `bin/suite.sh:257`, `app/r.md:20`.

Entrega na cópia, sem commit. [msg_c5.txt](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c5.txt:3) contém a linha `LEI-AKITA` com `padrao=n/a (instrumento)`. [r.md](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:1) reúne a cura, as saídas e o bloqueio para conferência. [nao verificado]

## 05/12 00:42 · sessao f7eae7b03943 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 13 | proximo: obter os 13 tracebacks completos e o diff 0a1b59ab1..8c2a8e296 | onde: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764  
leis lidas: LEI-AKITA 1 e 5, `CLAUDE.md:11` e `CLAUDE.md:22`; PADRAO-NA-CURA, `CLAUDE.md:60`; LER ANTES DE AFIRMAR, `CLAUDE.md:151`; L-071 e L-072, `app/docs/LEIS.md:98` e `app/docs/LEIS.md:99`.

O anexo reproduzido contém **7 cabeçalhos `ERROR` e 6 `FAIL`**. Faltam os quadros do traceback, a exceção final e o `stderr` de cada caso. A consulta Git retornou `not a git repository`, deixando o diff e o estado dos testes na base sem verificação. A classificação entre obra, base e ambiente fica **[nao verificado] em 13/13**. [nao verificado]

Nos cinco FAILs de feriado, o cabeçalho aponta o cenário `base.html`, página, feriado, 1366. O código registra esse cenário em `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:703` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:728`. O lançador registra `Chromium encerrou (...)` quando recebe o evento `exit` em `app/core/tests/smoke_feriado_chromium.js:41`. O teste verifica o retorno do processo e a presença de saída antes de conferir as medições em `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574` e `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`. A mensagem relatada para a `inteira_c11` é compatível com esse caminho. Sua ocorrência na `inteira_c11b` e a origem do encerramento ficam [nao verificado].

Nos sete ERRORs, Ponto chama o Chromium diretamente e Folha usa `abre()` depois do GET da tela. O tipo da exceção e o ponto em que ocorreu ficam [nao verificado]. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:260` e `app/core/tests/test_smoke_chromium.py:115`.

A linha a curar e o padrão quebrado pela obra ficam [nao verificado] para os 13 casos. A coluna final aponta o caminho no código da cópia. A prova da causa na execução fica [nao verificado].

| Teste | Causa | Arquivo:linha da prova | [nao verificado]
|---|---|---|
| `test_MORDE_o_clique_na_linha_salva_na_porta_de_editar_e_o_codigo_nao_muda` | `ERROR` · [nao verificado] | Clique, POST na porta de edição e código preservado. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:152`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:155`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:158` |
| `test_MORDE_sem_nome_o_navegador_nao_posta_e_nada_grava` | `ERROR` · [nao verificado] | Espera `SEM-POST` e ausência de gravação. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:145`, `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:148` |
| `test_1366x768_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | `ERROR` · [nao verificado] | Mede a barra acesa a 1366 px, com 12 pílulas e uma fileira esperadas. `app/folha/tests/test_retrato_folha_smoke_chromium.py:285` |
| `test_1366x768_o_atalho_Tela_anterior_NAO_custa_fileira` | `ERROR` · [nao verificado] | Compara altura e fileiras com e sem o atalho a 1366 px. `app/folha/tests/test_retrato_folha_smoke_chromium.py:401`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:405`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:412` |
| `test_1920_a_barra_nao_transborda_e_o_console_esta_limpo` | `ERROR` · [nao verificado] | Mede a barra a 1920 px e confere o console. `app/folha/tests/test_retrato_folha_smoke_chromium.py:271`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:443`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:472` |
| `test_1920_com_o_badge_bloqueado_ACESO_os_tres_eixos_cabem` | `ERROR` · [nao verificado] | Mede a barra acesa a 1920 px, com 12 pílulas e uma fileira esperadas. `app/folha/tests/test_retrato_folha_smoke_chromium.py:282` |
| `test_1920_o_atalho_Tela_anterior_NAO_custa_fileira` | `ERROR` · [nao verificado] | Compara altura e fileiras com e sem o atalho a 1920 px. `app/folha/tests/test_retrato_folha_smoke_chromium.py:401`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:405`, `app/folha/tests/test_retrato_folha_smoke_chromium.py:409` |
| `test_MORDE_gatilho_ausente` | `FAIL` · [nao verificado] | O controle espera `Gatilho ausente no calendário` depois da medição. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:606`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764` |
| `test_MORDE_painel_recortado_na_ficha_real` | `FAIL` · [nao verificado] | O controle espera detectar recorte do painel na ficha real. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:597` |
| `test_MORDE_painel_sobre_o_gatilho` | `FAIL` · [nao verificado] | O controle espera distância zero e `painelEncostado` falso. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:622` |
| `test_MORDE_viewport_do_host` | `FAIL` · [nao verificado] | O controle força 1365 px e espera essa largura na medição. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:565`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:603` |
| `test_clica_no_feriado_na_pagina_e_no_drawer_das_duas_cascas` | `FAIL` · [nao verificado] | O cenário confere a medição e o console depois de executar o navegador. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:588`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:585`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:769` |
| `test_MORDE_a_remetente_abre_a_propria_pauta_e_ela_nao_vira_lida` | `FAIL` · [nao verificado] | Confere a sonda do clique, o POST 204 e o estado de leitura. `app/pautas/tests/test_smoke_clique_pauta_lida.py:173`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:198`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:204`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:205` |

**Contador da tabela = 13**. O conteúdo de `r.md` foi entregue nesta resposta em respeito à restrição de leitura pura. [nao verificado]

## 05/12 00:40 · sessao 685dd2ebc1e6 · UI-RESCISAO · construtor · origem=Code

Implementei a c1d na cópia. O atalho **Rescisão** em `/folha/` abre o drawer com busca por CPF ou nome completo, lista de desligamentos, posição individual, prévia PDF pelo Card 4 e histórico paginado. Cada prévia grava o PDF sem hash. O histórico abre o arquivo daquela emissão. [Atalho](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/index.html:14) · [Emissão e histórico](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/views_rescisao.py:56)

**Validação parcial.** Os dois testes do período falharam antes da cura e depois passaram com `Ran 2 tests` e `OK`. Dois mutantes produziram `FAILED`: trocar a data de desligamento pelo fim da competência e ignorar o corte cadastrado da empresa. [RED e mutantes](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:51) [nao verificado]

A execução Django parou no import de `django.core`. Os sete testes de integração, a medição do CHECK-DE-TELA para 10 e 200 desligados e o smoke no navegador seguem **[nao verificado]**. O roteiro de clique para Fernando está no relato. [Bloqueio](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:44) · [Roteiro](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:85) [nao verificado]

A tela lê o aviso home office da ausência aprovada. A fonte estruturada para distinguir trabalhado de indenizado ficou **[nao verificado]**. O TXT segue pendente da decisão sobre a porta. [Aviso](/home/ronald/wt-codex-ui-rescisao-001531/app/templates/folha/_rescisao_posicao.html:86) · [Corte da c2](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:94)

[r.md](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) · [msg_c1d.txt](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1d.txt:7)

## 05/12 00:37 · sessao 094500b26e9f · RESOLVER-F1 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a integração e a sessão medir base × obra na SOMBRA | onde: app/r.md:16  
leis lidas: L-099 e L-126 (`app/docs/LEIS.md:122`, `app/docs/LEIS.md:147`), LEI-AKITA (`CLAUDE.md:8`), DINHEIRO item 1 (`.claude/skills/dinheiro-e-exportacao/SKILL.md:20`) e RED-CERTO (`.claude/skills/codex-e-agentes/SKILL.md:22`).

O instrumento está na cópia. `--c10 passivo` emite o TSV das carimbadas `hora` e `data_hora`, com e sem célula, ordenado por ID e com o veredito do juiz real. `--c10 dinheiro` mede o delta assinado **hora declarada − marco S139** por empresa e competência e calcula o SHA-256 do conteúdo dos TXT vigentes. `app/chamados/management/commands/medir_passivo_slot_celula.py:62`, `app/chamados/management/commands/medir_passivo_slot_celula.py:75`.

A sonda local com dublês deu `Ran 2 tests` e `OK`. Cada mutante deu `FAILED (failures=1)`. Recolocar `celula_id__isnull=False` no passivo removeu a pergunta sem célula. Trocar o SHA-256 calculado por `registro.hash_sha256` fez falhar a comparação com o conteúdo vigente. `app/r.md:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:154`, `app/chamados/tests/test_medir_passivo_slot_celula.py:208`.

A integração parou antes da coleta por falta de `django.core`. A captura efetiva de SQL, os totais e a igualdade dos hashes na SOMBRA ficam [nao verificado]. `app/manage.py:11`, `app/chamados/tests/test_medir_passivo_slot_celula.py:107`, `app/r.md:31`.

Entregues [msg_c10.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c10.txt:3) com `padrao=n/a (medida)` e [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:16) com os comandos para a régua e a SOMBRA.

## 05/12 00:32 · sessao b4656545b51c · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: vincular o --check à emissão fixada, conferir a publicação pela cópia privada e matar o mutante de por_frente.md | onde: bin/gerar_inventario.py:506
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do aval GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O `--check` avulso recalcula com as fontes correntes.** Em memória, gerei a emissão A com deploy `.000000` e alterei só o histórico para `.000001`. A publicação retornou `0` e entregou os cinco arquivos de A, byte a byte. O `--check` retornou `1` com `DIVERGE: espinha_v0.json` e `DIVERGE: lista.md`. Instrumentei uma chamada a `ler_deploy` e uma a `dados_da_espinha` no `--check`, e zero de ambas na publicação. (`bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:599`, `bin/gerar_inventario.py:617`, `bin/gerar_inventario.py:663`)
2. **A publicação ainda depende do par local depois de fixar a emissão.** Na mesma sonda, rodei o gerador avulso com `.000001`. Ele gravou B no inventário local e a cópia privada de A ficou intacta. Publicar A passou a devolver `ESPINHA-E divergente da emissão da Grade`. O gerador libera a trava ao sair. A etapa seguinte adquire a trava compartilhada e compara o JSON privado de A com o par local, que já pode ser B. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:503`, `bin/gerar_inventario.py:623`, `bin/gerar_inventario.py:659`, `bin/relato.sh:175`, `bin/relato.sh:185`)
3. **Mutante novo vivo, 97/97.** Fiz só `por_frente.md` voltar a ser lido do inventário local. Após emitir A, acrescentei `Frente de outra rodada` apenas àquele arquivo local. O controle publicou os cinco arquivos de A. O mutante também retornou `0` e publicou a frente alterada junto dos outros quatro arquivos de A. O RED existente altera apenas `lista.md`, e o conferidor testa presença para `por_frente.md`. (`bin/relato.sh:179`, `bin/gerar_inventario.py:487`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_publicada.py:1044`)

### Curas do c16b e provas

- **Delta isolado, curado na origem.** Com deploy e Grade iguais, a rodada do RELATO sai do reaproveitamento antecipado, renderiza o delta `1 → 2`, preserva a `hora` registrada e usa os mesmos bytes para o inventário local e a cópia privada. O teste confirma a lista atualizada e o par ESPINHA-E idêntico entre as rodadas. (`bin/gerar_inventario.py:601`, `bin/gerar_inventario.py:605`, `bin/gerar_inventario.py:610`, `bin/gerar_inventario.py:623`, `bin/tests/test_grade_publicada.py:1011`)
- **Segunda leitura do deploy e segunda derivação da ESPINHA-E, removidas da publicação.** O gerador fixa carimbo, SHA e contagem. A publicação lê o JSON privado, raspa seus valores e projeta os dois formatos. A troca isolada no histórico passou. A troca do par local ainda aciona o bloqueio 2. (`bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:512`, `bin/tests/test_grade_publicada.py:1033`)
- **Os três mutantes do c16b morreram.** Retirar o tipo inteiro de `estados` aceitou `true` e `1.0`. Ignorar só `emissao.deploy` aceitou o carimbo adulterado. Recontar na CLI escreveu **2** sob injeção de **13**. Cada variante falhou por asserção, com zero erros nos alvos. (`bin/gerar_inventario.py:491`, `bin/gerar_inventario.py:497`, `bin/tests/test_grade_publicada.py:656`, `bin/tests/test_grade_publicada.py:924`)

Os quatro blobs da cópia e os quatro reconstruídos em memória conferiram com os prefixos do `delta.diff`. Com o código-base reconstruído e os testes da c17, os dois REDs produziram **2 `AssertionError`, 0 erros**. O primeiro acusou `DIVERGE: lista.md`. O segundo recebeu `ESPINHA-E divergente da emissão da Grade` em vez de `0`. O controle c17 passou **56 de publicação, 37 de Placar e 4 de Inventário**, com Git simulado e datas de prova fixadas em `[nao verificado]`. (`bin/tests/test_grade_publicada.py:91`, `bin/tests/test_grade_publicada.py:817`, `bin/tests/test_grade_publicada.py:1026`, `bin/tests/test_grade_publicada.py:1046`, `bin/tests/test_grade_fonte_em_dados.py:801`)

**16/16 variantes reproduzidas em memória morreram por `AssertionError`, com zero erros nos alvos.** Além dos três acima, os nove anteriores foram confiar no JSON recebido, aceitar booleano em `obras_lidas`, restaurar `groupby` contíguo, mascarar após serializar, fixar o UUID, substituir `&&` por `;`, publicar a rodada privada, ignorar o SHA e restaurar a lista JSON avulsa. Os quatro da c17 foram reaproveitar pelo par, reler o deploy, rederivar a ESPINHA-E e raspar a lista local posterior. Usei variantes reconstruídas das descrições. Os patches exatos do construtor [nao verificado]. (`bin/tests/test_grade_publicada.py:841`, `bin/tests/test_grade_publicada.py:900`, `bin/tests/test_grade_publicada.py:936`, `bin/tests/test_grade_publicada.py:949`, `bin/tests/test_grade_publicada.py:961`, `bin/tests/test_grade_publicada.py:996`, `bin/tests/test_grade_publicada.py:1011`, `bin/tests/test_grade_publicada.py:1033`, `bin/tests/test_grade_fonte_em_dados.py:826`)

**Asserções anteriores preservadas.** A comparação por AST manteve os 95 métodos anteriores e todas as expressões de asserção. A testemunha do JSON ganhou a guarda de tipo `dict` antes de `['obras']` e manteve as quatro verificações de estado. Os novos mocks retiram a datação real da cobertura dessas sondas. O delta acrescenta zero `try/except`, e `bash -n` passou. (`bin/tests/test_grade_fonte_em_dados.py:799`, `bin/tests/test_grade_fonte_em_dados.py:824`, `bin/tests/test_grade_publicada.py:815`, `bin/gerar_inventario.py:502`, `bin/relato.sh:184`)

### Testemunhas, padrão e escopo

- **A emissão é compartilhada em parte.** O RELATO encaminha a tomada privada da Grade ao Inventário e raspa `lista.md`, `nascentes.md` e `por_frente.md` da cópia emitida. A ESPINHA-E pública usa o JSON dessa cópia, sujeito à comparação com o par local. O Placar usa a Grade privada e vincula rodada, HEAD e SHA, mas sua raspagem relê a Grade e refaz a projeção. O `--check` avulso deriva das fontes correntes. Portanto, a exigência de todos lerem uma emissão fixada sem recalcular fica pendente. (`bin/relato.sh:95`, `bin/relato.sh:171`, `bin/relato.sh:179`, `bin/gerar_inventario.py:502`, `bin/gerar_inventario.py:603`, `bin/placar_grade.py:346`, `bin/placar_grade.py:627`, `bin/placar_grade.py:648`)
- **A linha LEI-AKITA nomeia um padrão realizado.** `projecao reconstruivel` consta no plano e aparece no diff: o Markdown público da ESPINHA-E sai dos mesmos dados raspados que geram o JSON. A Grade da cópia conferiu com **469 obras e zero recusas**. A ESPINHA-E leu **77** e emitiu **56** na sonda. (`app/docs/PLANO-PADROES.md:57`, `bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:483`, `bin/gerar_inventario.py:512`, `bin/placar_grade.py:535`)
- **Mão dupla quanto ao escopo, pouso bloqueado pela evidência.** O delta c17 anexado tem **quatro** caminhos, todos em `bin/` ou `bin/tests/`. O classificador deu mão dupla e o juiz da lista fechada liberou os quatro, considerando também as versões anteriores dos dois selos. O delta tem zero alterações em `ponto/`, `folha/` de produção, célula, export ou holerite. O DIFF DP é lido como agregado para a tabela do Inventário. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/gerar_inventario.py:293`, `bin/gerar_inventario.py:534`, `CLAUDE.md:249`)

HEAD Git, suíte integral, banco, logs e efeito em produção [nao verificado]. [nao verificado]

## 05/12 00:32 · sessao 8479bf617325 · TELA-LINK-CALENDARIO · leitura · origem=Code

RESUMO: vermelho | proximo: encurtar e remedir a sombra pela fonte | onde: app/core/tests/marca_cron15.py:63
leis lidas: cura na origem e escritor único (`CLAUDE.md:11`, `CLAUDE.md:26`), prazo, tripwire e item de fila (`.claude/skills/cura-e-selos/SKILL.md:20`).

1. **O gatilho.** O `import config.crons` funciona. `RAW` guarda a lambda da sombra, e `_SchedDerivado.__getitem__` só a chama quando alguém lê `e['sched']`. No traceback, `_pares()` faz essa leitura antes de excluir o estágio `infra`. A lambda chama `inicio_derivado`, que levanta `CronNaoCabe` se o início calculado cair antes do piso. (`app/config/crons.py:94`, `app/config/crons.py:109`, `app/config/crons.py:350`, `app/config/crons.py:271`, `app/chamados/tests/test_contract_crons.py:94`)

2. **As entradas e o vizinho.** `DUR_MAX_S['sombra.sh']` recebe **5.188 s** do `dur_s` no JSON ao lado do módulo. O vizinho é **`pre_fechamento --apply`**, declarado como `25 5 * * *`, diariamente às **05:25**, com `depende=()`. O piso é **04:05** e a tolerância é **120 s**. O cálculo usa esses valores sem consultar relógio, dia da semana, variáveis de ambiente, `logs/`, `placar.jsonl` ou `logs/fim/`. O placar vivo é entrada do gerador do JSON, em outra etapa. (`app/config/crons.py:150`, `app/config/crons.py:154`, `app/config/crons.py:160`, `app/config/crons_duracao.json:78`, `app/config/crons.py:182`, `app/config/crons.py:183`, `app/config/crons.py:219`, `app/config/crons.py:266`, `app/config/crons.py:406`, `bin/crons_duracao.py:61`)

3. **A conta e o resultado no main.** `ceil(5.188 / 60) = 87 min`. `05:25 − 2 min = 05:23`. `05:23 − 87 min = 03:56`, **9 min antes do piso**. Na árvore fornecida para `9b7c10805`, confirmei em memória que o import passa e a leitura do `sched` levanta a mesma exceção do anexo. **O agendamento é vermelho determinístico com esse JSON. O resultado dos 15 testes depende da data local em que a marca foi importada.** (`app/config/crons_duracao.json:78`, `app/config/crons.py:94`, `app/config/crons.py:266`, `app/config/crons.py:271`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:60`)

4. **Por que apareceu neste run.** O relógio está na **marca de teste CRON-15**. Ela captura a data local do processo uma vez, com `datetime.date.fromtimestamp(time.time())`, e aplica `unittest.expectedFailure` aos 15 testes até **04/12/2026 inclusive**. A partir de **05/12**, devolve os testes sem essa marca e a mesma exceção aparece como `ERROR`. Confirmei a transição em memória com as duas datas. O horário exato do import, o fuso efetivo do runner e as datas das outras suítes são [nao verificado]. (`app/core/tests/marca_cron15.py:27`, `app/core/tests/marca_cron15.py:32`, `app/core/tests/marca_cron15.py:52`, `app/core/tests/marca_cron15.py:57`, `app/core/tests/marca_cron15.py:63`)

A correção na origem, com a janela atual, é encurtar o ensaio e obter uma medição real de **até 4.680 s já com a folga de 1,5**, pelo gerador do JSON. Para remedir enquanto o derivado ainda recusa, a referência para validar a amostra é o horário efetivamente instalado. O filtro atual volta a ler `e['sched']` e pode levantar a mesma exceção antes de gravar a nova medida. O horário instalado e uma nova medição são [nao verificado]. (`app/core/tests/marca_cron15.py:29`, `bin/crons_duracao.py:73`, `bin/crons_duracao.py:76`, `bin/crons_duracao.py:97`, `app/config/crons.py:2354`)

A sonda usou a árvore fornecida em modo somente leitura. A identidade dos commits e o delta de 36 arquivos ficam [nao verificado] de forma independente. [nao verificado]

## 05/12 00:23 · sessao 6aedc316aab3 · UI-RESCISAO · construtor · origem=Code

**UI-RESCISÃO c1c bloqueada no item 3.** A porta existente recebe empresa, mês e ano. O H12 classifica o desligamento na janela como `fora / rescisao_modulo_proprio`, e o montador do TXT mensal só inclui itens `entra`. Uma porta existente para emitir o TXT individual até a data da demissão ficou [nao verificado]. [folha/views.py:105](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/views.py:105) · [folha/export.py:819](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:819) · [folha/export.py:974](/home/ronald/wt-codex-ui-rescisao-001531/app/folha/export.py:974)

O ensaio H12 existente rodou em memória com `Ran 4 tests` e `OK`. O mutante removeu o ramo `if sai_pela_rescisao(...)` e fez três casos retornarem `entra` no lugar de `fora`, com `FAILED (failures=3)`. A implementação parou antes do drawer e do registro O58. REDs novos, CHECK-DE-TELA de 10 × 200 e smoke [nao verificado]. [r.md:16](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:16) [nao verificado]

Entreguei o [relatório da parada e do corte da c2](/home/ronald/wt-codex-ui-rescisao-001531/app/r.md:1) e a [mensagem de commit com a linha LEI-AKITA](/home/ronald/wt-codex-ui-rescisao-001531/app/msg_c1c.txt:1). [nao verificado]

## 05/12 00:18 · sessao 88d1b9dc544e · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 6 | proximo: refazer o RED para IFS, escrita, prova da inteira, métrica e coleta | onde: bin/suite.sh:315
leis lidas: CLAUDE.md:11 (origem), CLAUDE.md:17 (risco), CLAUDE.md:22 (RED primeiro), CLAUDE.md:26 (escritor único), CLAUDE.md:30 (contador igual ao universo), CLAUDE.md:31 (escopo do aval).

1. **A c4 fecha o `read` do relógio. A classe de IFS ainda está aberta.** Os três `read` de campos do escritor fixam seus separadores para tempo, medição e argv. A coleta remota usa `IFS=` para preservar o texto, e o leitor Python separa por tab explícito. No entanto, `_escopo_do_argv` divide `$LABELS` e `$ONLY` pelo IFS ambiente. Em memória, com `LABELS='core demo'` e argv `core demo`, o resultado mudou de `inteira` para `recorte`. Uma seleção de dois módulos também virou `recorte`. No leitor do recibo remoto, o `read` fixa o separador, mas `${campos[*]}` usa o IFS ambiente na checagem seguinte. O mesmo bloco `rc=0 rc=1 sha=abc oom=0` retornou 71 com IFS normal e 0 com IFS vazio. (bin/suite.sh:289–294,315–329,597,649–679; bin/suite_impacto_estado.py:44–53)

2. **Há um formatador canônico. A proteção do arquivo falha no chamador.** `_grava_recibo` é o ponto encontrado que escreve o TSV de nove campos, sob `flock`, no caminho da viva. O `rg` encontrou um leitor direto de produção, `suite_impacto_estado.py`, que aceita nove campos e normaliza o legado de cinco. `gerar_estado.py` delega a leitura. O selo também lê o TSV diretamente e escreve fixtures. As referências a `trava_teste.sh` e `pista_estado.py` no RELATO são históricas. A guarda de alias de `VOLTA_PORQUE` está dentro de `suite.sh`, mas `volta_intermediaria.sh` já truncou `"$OUT.porque"` antes de chamá-lo. Se esse caminho for um alias de `suites.log`, a recusa chega depois do truncamento. (bin/recursos.sh:106; bin/suite.sh:257–265,335–338,572–574,1177; bin/suite_impacto_estado.py:37–53; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:830–836,1057,1270,1309–1311; app/docs/RELATO.md:7500; bin/volta_intermediaria.sh:39–45)

3. **O aval tem guarda na escolha. Falta prova da inteira no retorno do pre-opus.** O wrapper com motivo final roda os selos e chama a inteira sem `--volta`. Na chamada direta com `--volta` e motivo final válido, a decisão é `INTEIRA` antes de consultar o mapa, e a porta recusa `--only` ou extras junto de `--volta`. No pouso certificável, exige-se a porta da própria cópia e `cert_rc=0`. Já na pista de pre-opus, reproduzi em memória um pedido com `LABELS='core demo'` cujo log devolve `AMBIENTE argv=core --noinput`, `Ran 7` e `OK`. A rota retorna 0 e o recibo classifica `recorte`. A entrada direta também aceita um recorte explícito com motivo pre-opus, como o próprio selo confirma. Uso de um desses verdes como aprovação de pre-opus real [nao verificado]. (app/docs/PROMPTS.md:3515; bin/volta_intermediaria.sh:13–16,39–50; bin/suite.sh:250–255,402–409,985–1019,1024–1042; bin/pista_certifica.sh:86–115; bin/tests/test_suite_impacto.py:1109–1130)

4. **O recibo ganhou um juiz paralelo de escopo.** `_escopo_do_argv` relê opções e labels por conta própria. Na ausência de `AMBIENTE argv=`, `_grava_recibo` usa o argv pedido. Se houver duas linhas `AMBIENTE argv=`, usa a última. Assim, um log com `Ran` e sem prova de argv pode virar `inteira` no TSV pelo pedido original. O certificador exige uma linha única e confere `Found − podados = Ran`. O ESTADO soma pelo escopo e pelo `Ran` gravados, inclusive quando a certificação recusou a rodada. (CLAUDE.md:14–16,29–30; bin/suite.sh:269–297,317–329,865–866,994–1003; bin/pista_certifica.sh:41–45,86–111; bin/suite_impacto_estado.py:25–32,63–70,83–88)

5. **O antes/depois perde inteiras do legado, e o fixture principal encobre a mudança.** A base contava o escopo dos recibos de cinco campos. Na c4, uma linha válida `200000<TAB>vm<TAB>1<TAB>inteira<TAB>0`, com um pouso na janela, rendeu `0 inteiras / 1 pousos` no ensaio em memória. O leitor preenche a medição com `-` e retira a rodada do numerador. O fixture que preserva as asserções antigas acrescenta `16` testes e `2.0` segundos a todas as linhas que chama de legado. O caso de legado de cinco campos passa a afirmar expressamente sua exclusão. O total do TSV conta linhas físicas e a janela deduplica por `(executor, job)`. (delta.diff, hunk de `bin/suite_impacto_estado.py:13`; bin/suite_impacto_estado.py:16–32,48–70,83–88; bin/tests/test_suite_impacto.py:1255–1278,1296–1308)

6. **A coleta nova pode truncar o log com rc 0 ou travar antes do recibo.** `_rp_coleta_texto` usa NUL como delimitador, espera o produtor e só então fecha o descritor. Com `antes<NUL>depois`, o ensaio devolveu `antes` e rc 0. Com uma cauda de 1 MiB, o produtor ficou bloqueado no pipe e o ensaio atingiu o timeout externo. A função está no caminho de `espera` e `log` da pista fora do pouso certificável. Ocorrência em produção [nao verificado]. (bin/suite.sh:590–602,920–926,962–969)

**Relógio, exceções e selo.** O `fim` novo é o `date` local na gravação, após a coleta remota. O código já lê o `fim=` remoto para estimar a fila. Um job terminado antes do marco e coletado depois pode cair na janela posterior. `linha()` conserva o relógio injetável, mas o selo novo do escritor depende da hora real e o golden de IFS confere o ID com um único app, sem conferir escopo ou medição. O delta fornecido não acrescenta `try/except` nem registro em `core/juizes.py`. Falhas de abertura, lock e decodificação podem propagar ao publicador. (bin/suite.sh:315–323,721–724,994,1040; bin/suite_impacto_estado.py:35–46; bin/gerar_estado.py:323–324; bin/tests/test_suite_impacto.py:95,830–840,857–867,1066–1069; CLAUDE.md:70–72)

O placar fornecido registra cura 0, base 1 e sete mutantes com rc 1. A conferência usou o delta anexado, a cópia e ensaios em memória. A identidade Git da cópia, a ordem temporal do RED, o primeiro efeito numa volta real e os recibos de produção ficam [nao verificado]. (red_placar.txt:1–3; app/docs/PROMPTS.md:3515)

## 05/12 00:17 · sessao 22e1532fa42b · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c17 está implementada na cópia. O RELATO e o `--check` usam a mesma renderização para `lista.md` e o par da ESPINHA-E. A publicação lê a emissão privada da rodada, com o carimbo fixado na geração. Com o mesmo deploy, a lista preserva a `hora` registrada. [gerar_inventario.py:502](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:502) · [gerar_inventario.py:610](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/gerar_inventario.py:610) [nao verificado]

Os dois REDs falharam na base fornecida por `AssertionError`, com zero erros de execução. Um acusou `DIVERGE: lista.md` após a mudança isolada do delta. O outro reteve a publicação após a troca do carimbo. Ambos passaram na c17. [test_grade_publicada.py:1011](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1011) · [test_grade_publicada.py:1033](/home/ronald/wt-codex-grade-fonte-em-dados-204253/bin/tests/test_grade_publicada.py:1033)

**16 mutantes mortos por `AssertionError` nos testes-alvo.** [nao verificado]

- Os três do laudo retiram o tipo inteiro de `estados`, ignoram apenas `emissao.deploy` ou recontam `obras_lidas` pelo tamanho do balde, produzindo 2 sob injeção de 13. [r.md:23](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:23) [nao verificado]
- Os nove do controle anterior confiam no JSON recebido, retiram o tipo de `obras_lidas`, restauram o `groupby` por balde contíguo, mascaram após serializar, fixam o UUID privado, trocam `&&` por `;` após a raspagem, publicam a rodada privada, ignoram `grade_sha256` ou restauram a lista JSON avulsa. [r.md:14](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:14)
- Os quatro da c17 reaproveitam a lista olhando só o par, releem o deploy, recalculam a ESPINHA-E na publicação ou raspam a lista local posterior à emissão. [r.md:26](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:26) [nao verificado]

**Verificação local** — publicação **56/56**, fonte em dados **41/41**, Placar **37/37**, Inventário **4/4** e `bash -n bin/relato.sh` com **rc 0**. A Grade conferiu com **469 obras e zero recusas**. [r.md:33](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:33)

Entregues [r.md](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:1) e [msg_c17.txt](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/msg_c17.txt:1). Os seis caminhos foram classificados como mão dupla na cópia. Suíte inteira, verificador, HEAD Git e produção [nao verificado]. [r.md:45](/home/ronald/wt-codex-grade-fonte-em-dados-204253/app/r.md:45) [nao verificado]

## 05/12 00:15 · sessao 66b852d09604 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os dois módulos no ambiente Django | onde: app/ponto/tests/test_ramo2_heranca_vao.py:8
leis lidas: LEI-AKITA `CLAUDE.md:11`, `CLAUDE.md:58`; L-025 `CLAUDE.md:133`, `app/docs/LEIS.md:76`; L-085 `app/docs/LEIS.md:117`; L-126 `app/docs/LEIS.md:147`

A chamada do fechamento está correta pela L-025. A porta única declara `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)` e usa `batidas=` para excluir retratadas de um lote já carregado, preservando a ordem. A cura ficou nos dublês, com as asserções originais preservadas. `app/ponto/turnos.py:2881`, `app/ponto/turnos.py:2903`, `app/ponto/services/fechamento.py:251`

- `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera`: a função local deu lugar ao dublê com a assinatura da porta. Os três subcasos seguem afirmando **0, 0 e 5 horas** na tela e no PDF. `app/ponto/tests/test_ramo2_heranca_vao.py:631`, `app/ponto/tests/test_ramo2_heranca_vao.py:649`, `app/ponto/tests/test_ramo2_heranca_vao.py:679`
- `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira`: o lambda deu lugar ao mesmo dublê. O teste segue afirmando os períodos de **660 e 480 minutos** atribuídos à véspera, **0 horas** na competência e igualdade entre tela e PDF. `app/ponto/tests/test_ramo2_heranca_vao.py:697`, `app/ponto/tests/test_ramo2_heranca_vao.py:727`

**RED e mutante.** Reproduzi em memória os quatro `TypeError` do anexo. Com a cura, as quatro chamadas isoladas passaram. Remover `*, batidas=None` da assinatura do dublê fez as quatro voltarem a falhar por argumento inesperado. `app/ponto/tests/test_ramo2_heranca_vao.py:31`, `app/ponto/services/fechamento.py:251`

**Execução.** Não rodei os módulos pelo Django porque o ambiente não tem `django.test`. As sete verificações AST do tripwire passaram em memória com `unittest.TestCase`. O resultado integral dos dois módulos fica [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:8`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:41`

Mensagem de commit em [app/msg_f28a.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-223003/app/msg_f28a.txt:1), com `padrao=Identity Map` e `juizes novos=0`. Esta resposta contém o `r.md`. O caminho externo de gravação fica [nao verificado]. [nao verificado]

## 05/12 00:07 · sessao 9327f8b44720 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: alinhar reaproveitamento e --check, fixar o carimbo da rodada e fechar os REDs | onde: bin/gerar_inventario.py:604
leis lidas: LEI-AKITA 1–10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123 e L-126 (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`), RED-CERTO e aval da obra (`app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`). Íntegra do aval GRADE-DESCONGELA-0412-2359 [nao verificado].

### Bloqueios

1. **O `--check` avulso ainda diverge após um ciclo aceito pelo RELATO.** Mantive deploy e Grade e mudei só o delta válido da rubrica sintética `0001`, de `1` para `2`. O gerador e a etapa de publicação deram `rc 0`, a lista pública conservou `1` e o `--check` deu `rc 1` com `DIVERGE: lista.md`. O reaproveitamento compara apenas o par da ESPINHA-E e retorna antes de renderizar a lista com o delta já lido. A divergência original de esquema do JSON foi curada. (`bin/gerar_inventario.py:292`, `bin/gerar_inventario.py:600`, `bin/gerar_inventario.py:604`, `bin/gerar_inventario.py:618`, `bin/relato.sh:174`, `bin/relato.sh:208`)
2. **A publicação relê o deploy e reconstrói a ESPINHA-E da rodada.** Instrumentei o trecho do RELATO com duas obras e contagem injetada de **13**. O JSON local e o público trouxeram **13 lidas, 2 emitidas** e a mesma emissão, com duas chamadas a `dados_da_espinha` sobre instâncias distintas da Grade. Ao interpor um segundo carimbo válido entre as etapas, com a mesma Grade, a publicação reteve o par com `ESPINHA-E divergente da emissão da Grade`. Cabeçalho e Placar usam `Grade.contagem_por_balde` e `Grade.total_obras`. O Placar vincula rodada, HEAD e SHA da Grade à tomada privada. O par da ESPINHA-E usa deploy e SHA da Grade, e o RELATO encaminha os argumentos da tomada. O SHA vincula a Grade, enquanto o carimbo vem de duas leituras do histórico. (`bin/placar_grade.py:79`, `bin/placar_grade.py:346`, `bin/placar_grade.py:419`, `bin/placar_grade.py:663`, `bin/gerar_inventario.py:462`, `bin/gerar_inventario.py:501`, `bin/gerar_inventario.py:602`, `bin/gerar_inventario.py:661`, `bin/relato.sh:171`)
3. **Três mutantes novos passaram 95/95.** Retirar o teste de tipo em `estados` aceitou `"REGISTRADA": true` e `1.0` no JSON com o Markdown original. Ignorar só `emissao.deploy` aceitou mudar `.000000` para `.000001` com o SHA e o Markdown intactos. Recalcular `obras_lidas` em `rodar` pela quantidade de registros do balde escreveu **2** sob a injeção de **13** e fez a publicação reter o par. O controle recusou as duas adulterações e, na terceira sonda, publicou **13**. (`bin/gerar_inventario.py:490`, `bin/gerar_inventario.py:496`, `bin/gerar_inventario.py:603`, `bin/tests/test_grade_publicada.py:639`, `bin/tests/test_grade_publicada.py:888`)

### Conferência das cinco curas do c15b

| Bloqueio | Resultado na origem |
|---|---|
| Comparador | Reconstrói o esperado da Grade vinculada e recusa a troca coerente de obra e o booleano em `obras_lidas`. (`bin/gerar_inventario.py:406`, `bin/gerar_inventario.py:486`, `bin/gerar_inventario.py:501`, `bin/tests/test_grade_publicada.py:888`) |
| Balde intercalado | A primeira ocorrência fixa a ordem das seções e cada grupo acumula as obras em ordem de leitura. `ESPINHA-E`, `20/20`, `ESPINHA-E` gerou uma seção `ESPINHA-E (2)`. (`bin/placar_grade.py:459`, `bin/placar_grade.py:478`, `bin/tests/test_grade_publicada.py:913`) |
| Raspagem | A máscara opera nos valores antes de gerar os dois formatos. `col1<TAB>IVO` deu `col1 [nome]` em ambos. (`bin/gerar_inventario.py:506`, `bin/gerar_inventario.py:511`, `bin/tests/test_grade_publicada.py:926`) |
| Idempotência | Com relógio fixo, mesmo deploy e Grade, os cinco arquivos locais e os cinco públicos ficaram iguais entre tomadas privadas distintas. O par público anterior conferiu, e a tomada privada anterior foi recusada com os argumentos da segunda. (`bin/placar_grade.py:362`, `bin/gerar_inventario.py:406`, `bin/gerar_inventario.py:464`, `bin/tests/test_grade_publicada.py:938`) |
| `--check` avulso | O caso original deu `rc 0` após emissão local e `rc 1` ao adulterar só `espinha_v0.json`. O reaproveitamento ainda deixa o caso de `lista.md` acima. (`bin/gerar_inventario.py:603`, `bin/gerar_inventario.py:618`, `bin/tests/test_grade_publicada.py:973`) |

### REDs e testemunhas anteriores

- **Controle 95/95 em memória.** Repeti os nove mutantes declarados. Confiar no JSON recebido, retirar o tipo de `obras_lidas`, restaurar o `groupby`, mascarar após serializar, fixar o UUID privado e trocar `&&` por `;` deram **1 falha de asserção cada**. Publicar a rodada privada e ignorar só `grade_sha256` deram **2 cada**. Esses oito tiveram zero erros. Restaurar a lista JSON avulsa deu **1 falha e zero erros** nos 54 testes de publicação, e também **1 `TypeError`** no recorte de 95, na testemunha antiga que agora acessa `['obras']`. A sonda simulou Git e usou `[nao verificado]` nas datas de prova. (`bin/tests/test_grade_publicada.py:829`, `bin/tests/test_grade_publicada.py:888`, `bin/tests/test_grade_publicada.py:913`, `bin/tests/test_grade_publicada.py:926`, `bin/tests/test_grade_publicada.py:938`, `bin/tests/test_grade_publicada.py:973`, `bin/tests/test_grade_fonte_em_dados.py:824`, `bin/gerar_inventario.py:338`)
- **Os 90 métodos antigos continuam presentes.** Reconstruí em memória os dois blobs-pai do anexo e conferi por AST. Omitir o símbolo novo reproduziu os dois `AttributeError` antes das asserções. A adaptação da barra e dos espaços preserva a prova de aceitação e verifica os dois formatos. A contagem adaptada preserva os três resultados esperados, mas chama `dados_da_espinha` diretamente e deixa escapar o recálculo na CLI. O teste de outra emissão passou a variar o SHA da Grade. O teste avulso preserva as quatro asserções de estado ao ler `['obras']`. (`bin/tests/test_grade_publicada.py:630`, `bin/tests/test_grade_publicada.py:829`, `bin/tests/test_grade_publicada.py:840`, `bin/tests/test_grade_fonte_em_dados.py:811`)

### Padrão e escopo

- A linha LEI-AKITA do anexo nomeia **projeção reconstruível**, realizada pelo cabeçalho derivado da Grade e pelo Markdown da ESPINHA-E renderizado dos mesmos dados do JSON. A Grade da cópia conferiu com **469 obras e zero recusas**, e a ESPINHA-E leu **77** e emitiu **56** na sonda. (`app/docs/PLANO-PADROES.md:57`, `app/docs/GRADE-MESTRA.json:1`, `bin/placar_grade.py:524`, `bin/gerar_inventario.py:462`, `bin/gerar_inventario.py:482`)
- Os seis blobs da cópia coincidem com o delta fornecido. A classificação dos seis caminhos foi **mão dupla**. O juiz do wrapper classificou todos fora da lista fechada, incluindo o conteúdo anterior e atual dos dois selos. O delta fornecido acrescenta **zero `try/except`**. HEAD Git, execução integral do inventário do wrapper, suíte integral e efeito em produção [nao verificado]. (`bin/mao_unica.py:220`, `bin/codex_pergunta.sh:278`, `bin/codex_pergunta.sh:332`, `bin/gerar_inventario.py:486`, `bin/placar_grade.py:459`, `bin/nome_no_texto.py:79`, `bin/relato.sh:183`, `bin/tests/test_grade_publicada.py:709`, `bin/tests/test_grade_fonte_em_dados.py:824`)

## 05/12 00:06 · sessao 059223e22838 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir o RED e o mutante, opus verificar o diff | onde: bin/suite.sh:315  
leis lidas: LEI-AKITA e rito RED-CERTO (`CLAUDE.md:8`, `.claude/skills/codex-e-agentes/SKILL.md:22`), L-001, L-002, L-005, L-007, L-074, L-123 e L-126 (`app/docs/LEIS.md:59`, `:60`, `:63`, `:65`, `:101`, `:144`, `:147`).

**O selo completo na cópia passou com `rc=0`, `Ran 87 tests in 26.219s`, `OK`.** Os casos TERM, INT e HUP passaram com as asserções originais. [app/r.md:8](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:8) [nao verificado]

**Origem e cura.** O sinal e a conclusão normal usam o mesmo escritor. Se o sinal chega durante a leitura da pista com `IFS` vazio, o escritor pode herdar esse valor e gravar segundos e nanossegundos juntos no primeiro campo. `_grava_recibo` agora usa `IFS=' '` na leitura de `date`. O selo verifica o primeiro campo do TSV. `bin/suite.sh:315`, `:369`, `:573`, `:597`, `:1040`, `bin/tests/test_suite_impacto.py:834`

**Por que uma corrida pode passar.** Com a mesma entrada de relógio, a reprodução em Bash separou os números quando o sinal chegou antes ou depois da leitura, e juntou os dois quando chegou durante a leitura. Na base, o caso de sinal passou isolado e HUP falhou no selo completo. O ambiente, o relógio e a ordem exata da corrida anterior são [nao verificado]. [app/r.md:5](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:5) [nao verificado]

**RED e mutante.** O novo teste força `IFS` vazio no caminho da VM. Na base e no mutante que remove apenas `IFS=' '` de `read -r fim ns`, ele falhou em `.isdigit()` porque o primeiro campo continha dois números separados por espaço. `bin/tests/test_suite_impacto.py:837`, `:857`, `app/r.md:6`, `:7`

Entreguei a mensagem com `padrao=n/a (instrumento)` e o resumo. Commit e certificação ficam pendentes. [app/msg_c4.txt:4](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c4.txt:4) · [app/r.md:9](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:9) [nao verificado]

## 05/12 00:04 · sessao ec0a1baa7ae0 · RAMO2-B-EM-TURNO-QUE-CRUZA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED, o mutante e as suítes Django | onde: app/manage.py:11  
leis lidas: L-001 app/docs/LEIS.md:59, L-002 app/docs/LEIS.md:60, L-097(b) app/docs/LEIS.md:115, L-085 app/docs/LEIS.md:117, L-110 app/docs/LEIS.md:136, L-126 app/docs/LEIS.md:147

**Origem e cura.** No espelho, `montar_dias` chama `marcar_pontas_fora`, que preenche `fora_da_janela`, `minutos_fora` e `sentido_fora`. O template lê o marco de `hora_marco`. No calendário, `contexto_calendario` usa a mesma função para listar as pontas e preenche os quatro atributos da batida, incluindo `marco_fora`. Os dois escritores agora exigem que os minutos coincidam com o recorte publicado pelo motor para aquela ponta e dia da jornada. [app/ponto/services/espelho.py:697, app/ponto/janela_he.py:305, app/colaboradores/services/calendario.py:453, app/colaboradores/services/calendario.py:709, app/templates/ponto/espelho.html:239]

`MotorBase._saida_efetiva` mantém a batida quando a opção e a flag do RAMO2-B estão ativas e `turno_cruza_meia_noite` confirma a virada. A decisão chega às telas pela `efetivo_saida` publicada em `_carimbar_segmento`. A cauda trabalhada segue como pendência de HE. O aviso do espelho e a observação do PDF informam o estado dessa decisão. O relatório de furos continua dispensando a consulta ao motor e só recebe marcações que o calendário consegue confirmar. [app/ponto/motor_calculo_v2.py:1945, app/ponto/motor_calculo_v2.py:2087, app/ponto/janela_he.py:203, app/ponto/services/espelho.py:746, app/templates/ponto/espelho.html:189, app/relatorios/pdf_espelho.py:636, app/relatorios/furos.py:170, app/colaboradores/services/calendario.py:634]

**RED e mutante.** A sonda local executou os trechos dos dois escritores. Na base `4d9fbd6e1`, ambos exibiram “6 min depois do marco 04:00 · nao conta”, embora a saída efetiva fosse `04:06` e o motor retornasse zero minutos fora na saída. Com a cura, ambos omitiram o riscado nessa saída. No controle diurno, os seis minutos depois das `19:00` continuaram riscados. O mutante `risca_sem_recorte` fez `ponta_recortada` devolver sempre `True` e reproduziu a falha por asserção. O teste destinado a matá-lo é `test_RED_cauda_que_o_motor_conta_nao_fica_riscada_nas_telas`. [app/ponto/motor_calculo_v2.py:1945, app/ponto/janela_he.py:228, app/templates/core/_relogio_riscado.html:15, app/colaboradores/tests/test_relogio_riscado_calendario.py:127]

**Execução.** Dezesseis testes isolados de marcação e markup passaram em `unittest`, com substitutos para os imports do Django. Não rodei as suítes Django de tela nem os 12 módulos `test_ramo2b_*.py`. O comando parou no import de `django.core`, antes de carregar os testes. O RED-CERTO do teste completo e a certificação ficam com o Code e o opus verificador. [app/ponto/tests/test_janela_he_saida.py:295, app/ponto/tests/test_b1_relogio_riscado_e_aviso.py:75, app/manage.py:11, app/docs/LEIS.md:147]

A mensagem de commit está em [app/msg_c5.txt](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/msg_c5.txt:1), com o censo dos leitores. Esta resposta entrega o corpo de `r.md`. O caminho externo de destino ficou [nao verificado]. [nao verificado]

## 05/12 00:02 · sessao 7c561519b68f · CATRACA-SEM-LINHA · verificador · origem=Code

RESUMO: verde | proximo: conferir a inteira da árvore do pouso antes das recomposições | onde: app/core/medida_turno_do_par.py:331
leis lidas: aval CATRACA-SEM-LINHA-0412-2300 (aval.txt:1), LEI-AKITA 1, 2, 5, 8 e 9 (CLAUDE.md:11, :14, :22, :29, :31), rito de mão dupla (CLAUDE.md:153, :245).

**0 bloqueios no delta c1d.** A correção passou nos 43 testes do módulo pelo roteiro em memória e no selo consumidor de `chamados`. Inteira da árvore do pouso e execução em produção: [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:28` · `app/chamados/tests/test_e3_c8c_sem_banco.py:151` · `CLAUDE.md:159`

1. **Origem.** `_gap` deduplica por nó `Assign` antes de projetar `lineno`. Duas atribuições na mesma linha contam duas. Uma atribuição encadeada ou visitada por duas guardas conta uma. A1/A2/B1/B2 guardam nós, e as portas nomeadas emitem um item por chamada. A deduplicação restante por `lineno` está na mensagem de `LookupError`, depois que o detector já decidiu rejeitar. `app/core/medida_turno_do_par.py:197` · `app/core/medida_turno_do_par.py:227` · `app/core/medida_turno_do_par.py:311` · `app/core/medida_turno_do_par.py:327` · `app/core/medida_turno_do_par.py:403`

   **Achado preexistente por texto.** `_aliases` guarda um destino por apelido. Em memória, plantei uma chamada a `parear_turnos` via `porta` antes de um segundo import que reutiliza `porta`. O último import encobriu o primeiro, o censo ficou idêntico e a catraca passou. É uma falha de resolução anterior à contagem, fora da cura c1d. `app/core/medida_turno_do_par.py:100` · `app/core/medida_turno_do_par.py:363` · `app/core/medida_turno_do_par.py:410` · `app/core/tests/test_medida_turno_do_par.py:580` · `delta.diff:5`

2. **Número na fonte.** O selo chama `m.censo(_app())` e soma `len(item['linhas'])` por `(arquivo::função, padrão)`. Medi **787 arquivos**, **9 e 75 itens** nos dois contadores publicados e **9 e 135 ocorrências** somando os respectivos mapas por par. Os dois mapas bateram com `CONTAGENS_REGISTRADAS`. Uma segunda atribuição de gap aumenta a ocorrência em ambos os mapas e mantém um item de gap em cada contador publicado. `app/core/tests/test_medida_turno_do_par.py:503` · `app/core/tests/test_medida_turno_do_par.py:562` · `app/core/medida_turno_do_par.py:420` · `app/core/medida_turno_do_par.py:447`

3. **Produção.** O delta fornecido altera o instrumento AST e seus testes, com zero `try/except` novos. Na cópia, a busca por referências encontrou imports explícitos nos testes e carregamento por caminho no leitor de host. A âncora que o medidor lê segue em `MotorBase.calcular_mes`. `delta.diff:1` · `delta.diff:15` · `app/core/medida_turno_do_par.py:22` · `app/core/tests/test_medida_turno_do_par.py:112` · `app/chamados/tests/test_e3_c8c_sem_banco.py:152` · `bin/turno_do_par_estado.py:33` · `app/ponto/motor_calculo_v2.py:2614`

4. **Catraca e allowlist.** O delta preserva o universo, a composição, o escopo das portas e os registros. A igualdade do mapa exige revisão para baixa, alta ou troca de par, inclusive quando o total coincide. O registro é a expectativa positiva do selo. `delta.diff:5` · `delta.diff:19` · `app/core/medida_turno_do_par.py:231` · `app/core/medida_turno_do_par.py:380` · `app/core/tests/test_medida_turno_do_par.py:17` · `app/core/tests/test_medida_turno_do_par.py:572` · `app/core/tests/test_medida_turno_do_par.py:628`

5. **Mutantes.** O placar informa saída `1` para `mut_gap_lineno` e `mut_gap_vinculo`. Reproduzi em memória as duas alterações correspondentes. Deduplicar por linha perde a segunda atribuição. Contar por vínculo infla uma atribuição encadeada. Também medi três atribuições iguais após deslocar o trecho e obtive `[51, 51, 51]`. O RED de gap admite um mutante por `(lineno, col_offset)` e um que só preserva `[11, 11]`. Os dois mutantes informados cobrem regressões distintas, com esse limite de cobertura. Código exato dos mutantes do anexo: [nao verificado]. `red_placar.txt:1` · `delta.diff:9` · `app/core/tests/test_medida_turno_do_par.py:611`

6. **Quem mais lê.** `bin/turno_do_par_estado.py` carrega o medidor, `bin/gerar_estado.py` publica a seção no ESTADO, e o selo de `chamados` consome o censo real. Reaplicando em memória a linha da c1c fornecida no delta, obtive o mesmo censo integral e a mesma seção renderizada na cópia. O único gap medido em ambas foi `[2614]`. `delta.diff:9` · `bin/turno_do_par_estado.py:28` · `bin/gerar_estado.py:317` · `bin/gerar_estado.py:412` · `app/chamados/tests/test_e3_c8c_sem_banco.py:151` · `app/ponto/motor_calculo_v2.py:2614`

## 05/12 00:01 · sessao 95a00dc4249a · RAMO2-B-EM-TURNO-QUE-CRUZA · leitura · origem=Code

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/r.md`

```text
RESUMO: achado 1 | proximo: medir o par do 634 nas duas arvores e cruzar as classes por fatia | onde: app/ponto/motor_calculo_v2.py:3068
leis lidas: L-031 app/docs/LEIS.md:79, L-032 app/docs/LEIS.md:80, L-093 app/docs/LEIS.md:111, L-097 app/docs/LEIS.md:115, L-085 app/docs/LEIS.md:117, L-091 app/docs/LEIS.md:124
```

**634, competência 10, jornada de 10/10.** O anexo relata trabalhado de 5,983 → 5,074 h, atraso de 4,963 → 5,926 h e noturnas de 4,935 → 4,989 h. São rubricas do dia. A atribuição da diferença a um par específico, os horários das batidas, o DNA e a classe de motor desse dia ficam [nao verificado]. `laudo_final_c4.md` fornecido, item 1, e `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/diff_frota_c4/comparacao.txt:101` para o movimento mensal citado no laudo.

**Mudança que pode produzir a perda.** No main, o 12x36 mede até a saída recortada pela janela de HE e desconta a pausa julgada se essa duração passar de **360 min**. Na obra, a janela pode devolver a saída batida para o trabalhado e reservar o marco para a base da HE. O gatilho do desconto passa então a ler a duração **integral**, com a cauda. Se o trecho até o marco ficava em até 360 min e a cauda faz passar de 360, a obra desconta uma pausa que o main deixava no trabalhado. Quando a pausa descontada é maior que a cauda adicionada, o par perde trabalhado. O Comercial tem o mesmo mecanismo com **240 min**. [Main 12x36](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:2966) · [Main Comercial](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:3407) · [Obra, saída efetiva](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1934) · [Obra 12x36](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3068) · [Obra Comercial](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3530)

**Como o atraso pode subir.** O teto da L-093 usa o previsto menos a soma de `minutos_trabalhados + minutos_fora_janela`. No main, a cauda recortada ia para `minutos_fora_janela`. Na obra, quando a saída batida é aceita, essa cauda entra no trecho integral e sai de `minutos_fora_janela`. Se a pausa recém-descontada reduz a soma que o teto lê, o teto sobe e pode deixar passar mais atraso já apurado. O noturno segue a saída efetiva e os intervalos entregues à função de noturnas, portanto pode subir junto. [Main, cauda recortada](/home/ronald/wt-ramo2b-antes-222647/app/ponto/motor_calculo_v2.py:1894) · [Obra, saída batida](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1943) · [Obra, teto](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1318) · [Obra, noturnas](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:1114)

**Resposta da L-097 emendada.** A emenda diz que “nenhum par perde trabalhado”. A cauda após o marco entra no trabalhado e no noturno, e a janela classifica a HE desse trecho. A L-032 continua mandando descontar a pausa cadastrada. Se o mesmo par e a mesma pausa passarem a perder trabalhado só porque a cauda acionou o gatilho, a emenda não sustenta a perda. Para o 634, falta conferir as pontas efetivas, `intra_descontada_min`, `fora_janela_min` e o atraso antes e depois do teto [nao verificado]. [L-097](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/docs/LEIS.md:115) · [L-032](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/docs/LEIS.md:80) · [Teto no fechamento do motor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3010)

**Escopo por motor.** O fechamento monta o motor por fatia via `get_motor_cct`, que delega a escolha da classe a `get_motor`. A sonda registra as classes efetivamente instanciadas, inclusive quando há troca de vínculo, e emite `sem_motor_observado` quando a leitura não passa pela fábrica para aquele ID. A afirmação “move só 12x36 e Comercial” segue [nao verificado]. [Fatia](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/services/fechamento.py:871) · [Fábrica CCT](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/core/regua_cct.py:428) · [Seletor](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/app/ponto/motor_calculo_v2.py:3928)

Os blocos abaixo são o conteúdo dos três arquivos, entregue em texto pela restrição de só leitura. Validei em memória a sintaxe Python e Bash e exercitei o parser com entrada sintética. O layout integral de `comparacao.txt`, a cobertura real do parser e a execução na sombra ficam [nao verificado]. O lançador usa a árvore da obra indicada no pedido. Em execução futura, o próprio wrapper repõe a lavra na sombra e lê o snapshot de produção. [bin/sombra.sh:136](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/bin/sombra.sh:136) · [bin/sombra.sh:615](/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542/bin/sombra.sh:615)

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/drill_634.py`

```python
import json
import sys
from datetime import date, timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento

from django.utils import timezone

from core import regua_cct
from escala.alimentacao import vinculo_do_dia
from ponto import turnos


CID = 634
ANO, MES = 2026, 10
ALVO = date(ANO, MES, 10)
UM_DIA = timedelta(days=1)
DIAS = (ALVO - UM_DIA, ALVO, ALVO + UM_DIA)


class ErroSonda(RuntimeError):
    pass


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def iso(valor):
    return valor.isoformat() if valor is not None else None


def local(instante):
    return timezone.localtime(instante) if instante is not None else None


def interessa(jornada, *instantes):
    return jornada in DIAS or any(t is not None and local(t).date() in DIAS for t in instantes)


def batida(b):
    return None if b is None else {
        "id": b.pk, "local": iso(local(b.timestamp)),
        "tipo_gravado": b.tipo, "is_intervalo": b.is_intervalo,
    }


def intervalos_json(intervalos):
    return [[iso(local(a)), iso(local(z))] for a, z in intervalos]


def periodo_json(p):
    return dict(
        entrada=iso(local(p.entrada)), saida=iso(local(p.saida)),
        entrada_efetiva=iso(local(p.efetivo_entrada)),
        saida_efetiva=iso(local(p.efetivo_saida)),
        intervalos_do_motor=intervalos_json(p.intervalos_do_motor),
        trabalhado_min=p.minutos_trabalhados, atraso_min=p.minutos_atraso,
        antecipada_min=p.minutos_saida_antecipada,
        noturno_relogio_min=p.minutos_noturnos_relogio,
        noturno_legal_min=p.minutos_noturnos_legais,
        intra_descontada_min=p.intra_descontada, fora_janela_min=p.minutos_fora_janela,
        base_he_min=getattr(p, "minutos_base_da_he", None),
        fim_base_he=iso(local(getattr(p, "saida_da_base_da_he", None))),
    )


def medir():
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    parear_original = turnos.parear_turnos
    fabrica_original = regua_cct.get_motor_cct
    captura = {}

    def colher(objeto, retornar_objeto):
        # app/ponto/services/fechamento.py:778-780, 1280
        chamador = sys._getframe(1)
        dados = chamador.f_locals
        if chamador.f_code is recalcular.__code__ and dados.get("fechamento") is objeto:
            captura.update(
                colab=dados["colab"], batidas=dados["batidas"],
                celulas=dados["_cels_lote"], escalas=dados["escalas_periodo"],
                resultado=dados["resultado"], r_orfa=dados.get("_r_orfa"),
                dias_orfaos=dados["_dias_orfaos"],
            )
        return forma_original(objeto, retornar_objeto)

    def observar_pareamento(*args, **kwargs):
        # app/ponto/motor_calculo_v2.py:551; app/ponto/turnos.py:1192
        chamador = sys._getframe(1)
        resposta = parear_original(*args, **kwargs)
        for t in resposta:
            if interessa(t.data_turno, *(b.timestamp for b in t.batidas)):
                emitir(
                    tipo="parear_turnos", dia_turno=iso(t.data_turno),
                    chamada=f"{chamador.f_code.co_filename}:{chamador.f_lineno}",
                    entrada=batida(t.entrada), saida=batida(t.saida),
                    batidas=[batida(b) for b in t.batidas],
                    intervalos=intervalos_json(turnos.intervalos_do_turno(t)),
                    aberto=t.aberto, cruza_meia_noite=t.cross_meianoite,
                )
        return resposta

    def observar_motor(*args, **kwargs):
        motor = fabrica_original(*args, **kwargs)
        calcular = motor.calcular_periodo

        def observar_periodo(entrada, saida, intervalos=(), *, dia_jornada=None):
            # app/ponto/motor_calculo_v2.py:2742-2745
            p = calcular(entrada, saida, intervalos, dia_jornada=dia_jornada)
            if interessa(dia_jornada, p.entrada, p.saida):
                emitir(
                    tipo="calcular_periodo", motor=type(motor).__name__,
                    fonte=f"{calcular.__code__.co_filename}:{calcular.__code__.co_firstlineno}",
                    dia_jornada=iso(dia_jornada), intervalos_recebidos=intervalos_json(intervalos),
                    **periodo_json(p),
                )
            return p

        motor.calcular_periodo = observar_periodo
        return motor

    with patch.object(fechamento, "_forma_da_leitura", new=colher), \
         patch.object(turnos, "parear_turnos", new=observar_pareamento), \
         patch.object(regua_cct, "get_motor_cct", new=observar_motor):
        leitura = recalcular(
            MES, ANO, colaborador_ids=[CID], somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )

    if not isinstance(leitura.get(CID), FechamentoMensal) or not captura or captura["colab"].pk != CID:
        raise ErroSonda("fechamento sem captura da apuracao corrente")

    # app/escala/alimentacao.py:238; app/escala/models.py:1109, 1708
    celulas = captura["celulas"]
    for dia in DIAS:
        cel = celulas.get((CID, dia))
        ec = vinculo_do_dia(CID, dia, captura["escalas"], celulas=celulas)
        marcos = ec.marcos_do_dia(dia, celulas=celulas) if ec is not None else None
        emitir(
            tipo="dia", dia=iso(dia), vinculo=ec.pk if ec is not None else None,
            celula=cel.pk if cel is not None else None,
            dna=cel.dna if cel is not None else None,
            marcos=dict(zip(("hi", "hf", "hii", "hfi"), map(iso, marcos))) if marcos else None,
            batidas_apuraveis=[
                batida(b) for b in captura["batidas"] if local(b.timestamp).date() == dia
            ],
        )

    # app/ponto/services/fechamento.py:395-422, 975-990
    for origem, r in (("fatia", captura["resultado"]), ("orfao", captura["r_orfa"])):
        if r is None:
            continue
        for grupo, periodos in (("normal", r.periodos), ("folga_trabalhada", r.periodos_ft)):
            for p in periodos:
                dia = r.dia_da_jornada.get(id(p))
                if origem == "orfao" and local(p.entrada).date() not in captura["dias_orfaos"]:
                    continue
                if interessa(dia, p.entrada, p.saida):
                    emitir(tipo="periodo_final", origem=origem, grupo=grupo, dia_jornada=iso(dia),
                           **periodo_json(p))


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise ErroSonda("use uma sessao autocommit configurada para sombra_db")
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")
        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO, mes=MES, colab=CID)
        medir()
        transaction.set_rollback(True)
    emitir(tipo="resumo", colab=CID, dias=list(map(iso, DIAS)))


main()
```

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/classe_por_motor.py`

```python
import json
import re
import sys
from pathlib import Path
from unittest.mock import patch

from django.db import connection, transaction

from core import regua_cct
from ponto.motor_calculo_v2 import get_motor
from ponto.services import fechamento


ANO = 2026
MESES = (10, 11, 12)
CABECALHO = re.compile(
    r"^\W*(?:(?:comp(?:et[eê]ncia)?\.?|m[eê]s)\s*[:=]?\s*(10|11|12)\b"
    r"|(10|11|12)/2026\b|2026-(10|11|12)\b)", re.I
)
COLAB = re.compile(r"\b(?:col(?:ab(?:orador)?)?|cid)[\s_:#=-]*(\d+)\b", re.I)
COLUNA_ID = re.compile(r"^\s*\|?\s*(\d+)\s*(?=\||:|,|\s)", re.I)
CAMINHO = Path(globals().get("CAMINHO_COMPARACAO", "/sombra/comparacao.txt"))


def emitir(**registro):
    print("JSONDUMP " + json.dumps(registro, allow_nan=False, sort_keys=True), flush=True)


def alvos():
    ids = {mes: {} for mes in MESES}
    cabecalhos = set()
    mes = None
    with CAMINHO.open(encoding="utf-8") as arquivo:
        for numero, linha in enumerate(arquivo, 1):
            cabecalho = CABECALHO.match(linha)
            if cabecalho:
                mes = int(next(grupo for grupo in cabecalho.groups() if grupo))
                cabecalhos.add(mes)
            if mes is None:
                continue
            encontrados = COLAB.findall(linha)
            if not encontrados and ("->" in linha or "→" in linha):
                coluna = COLUNA_ID.match(linha)
                encontrados = [coluna[1]] if coluna else []
            for cid in encontrados:
                ids[mes].setdefault(int(cid), []).append(numero)
    if cabecalhos != set(MESES) or 634 not in ids[10]:
        raise RuntimeError("formato de comparacao.txt sem as tres competencias ou sem 634 na 10")
    return ids


def medir(mes, ids):
    fabrica = regua_cct.get_motor_cct
    recalcular = fechamento.recalcular_fechamento_mes
    motores = {cid: [] for cid in ids}

    def colher(colaborador, competencia, **kwargs):
        chamador = sys._getframe(1)
        motor = fabrica(colaborador, competencia, **kwargs)
        if chamador.f_code.co_filename != recalcular.__code__.co_filename:
            return motor
        dados = chamador.f_locals
        if chamador.f_code.co_name == "_montar_motor":
            esc = dados["esc"]
            contexto = dict(vinculo=esc.pk, inicio=competencia.isoformat(),
                            fim=dados["fatia_fim"].isoformat())
        elif chamador.f_code is recalcular.__code__ and "_dias_orfaos" in dados:
            contexto = dict(vinculo=None, dias_orfaos=[d.isoformat() for d in dados["_dias_orfaos"]])
        else:
            return motor
        motores[colaborador.pk].append(dict(
            classe=type(motor).__name__,
            chamada=f"app/ponto/services/fechamento.py:{chamador.f_lineno}",
            fabrica=f"app/core/regua_cct.py:{fabrica.__code__.co_firstlineno}",
            seletor=f"app/ponto/motor_calculo_v2.py:{get_motor.__code__.co_firstlineno}",
            **contexto,
        ))
        return motor

    with patch.object(regua_cct, "get_motor_cct", new=colher):
        leitura = recalcular(
            mes, ANO, colaborador_ids=sorted(ids), somente_leitura=True,
            lavrar_dias_pagos=False, retornar_objeto=True, propagar_falha=True,
        )
    for cid in sorted(ids):
        emitir(tipo="classe", mes=mes, colab=cid, linhas_comparacao=ids[cid],
               motores=motores[cid], situacao="apurado" if motores[cid] else "sem_motor_observado",
               mensal_retornado=cid in leitura)


def main():
    if connection.settings_dict["HOST"] != "sombra_db" or not connection.get_autocommit():
        raise RuntimeError("use uma sessao autocommit configurada para sombra_db")
    ids = alvos()
    contagens = {mes: len(alvos_mes) for mes, alvos_mes in ids.items()}
    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()
        if (banco, schema) != ("sombra", "juliani"):
            raise RuntimeError("banco ou schema fora do alvo sombra/juliani")
        emitir(tipo="inicio", versao=1, banco=banco, schema=schema, ano=ANO, por_mes=contagens)
        for mes in MESES:
            if ids[mes]:
                medir(mes, ids[mes])
        transaction.set_rollback(True)
    emitir(tipo="resumo", por_mes=contagens, total=sum(contagens.values()))


main()
```

## `logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5/lanca_drill.sh`

```bash
#!/bin/bash
set -uo pipefail
cd /home/ronald/saas-hasner || exit 1
D="$PWD/logs/RAMO2-B-EM-TURNO-QUE-CRUZA/sonda_c5"
antes=/home/ronald/wt-ramo2b-antes-222647
obra=/home/ronald/wt-codex-ramo2-b-em-turno-que-cruza-221542

SOMBRA_ARVORE="$antes/app" SOMBRA_TRAVA_TIMEOUT=7200 \
  bash bin/sombra.sh --com-a-sombra RAMO2-B-EM-TURNO-QUE-CRUZA-drill-c5 -- \
  bash -euo pipefail -c '
    carimbo=$(sha256sum .sombra_stamp)
    dia=$(TZ=America/Sao_Paulo date +%F)
    drill=$(mktemp "$PWD/logs/sombra/ramo2b_c5.XXXXXXXX.py")
    classe=${drill%.py}.classe.py
    comparacao=${drill%.py}.comparacao.txt
    limpar() { rm -f -- "$drill" "$classe" "$comparacao"; }
    trap limpar EXIT

    cp -- "$3/drill_634.py" "$drill"
    cp -- "$3/../diff_frota_c4/comparacao.txt" "$comparacao"
    {
      printf "CAMINHO_COMPARACAO = \"/sombra/%s\"\n" "${comparacao##*/}"
      cat -- "$3/classe_por_motor.py"
    } >"$classe"

    rodar() {
      SOMBRA_ARVORE="$1/app" bash bin/sombra.sh --rodar "$2" "ramo2b_c5_$3" >"$4" 2>&1
      /bin/grep -q "^JSONDUMP .*\"tipo\": \"resumo\"" "$4"
    }
    rodar "$1" "${drill##*/}" main "$3/main.wrapper"
    rodar "$2" "${drill##*/}" obra "$3/obra.wrapper"
    rodar "$2" "${classe##*/}" classe "$3/classe.wrapper"

    test "$carimbo" = "$(sha256sum .sombra_stamp)"
    test "$dia" = "$(TZ=America/Sao_Paulo date +%F)"
    for lado in obra classe; do
      /bin/grep "^lavra_de_prod=OK " "$3/main.wrapper" |
        cmp - <(/bin/grep "^lavra_de_prod=OK " "$3/$lado.wrapper")
    done
  ' bash "$antes" "$obra" "$D" >"$D/par.out" 2>&1 </dev/null
rc=$?
printf "rc=par:%s antes=c9e7cf39c obra=4d9fbd6e1 %s\n" "$rc" "$(date +%H:%M:%S)" >"$D/drill.rc"
exit "$rc"
```

_10525 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
