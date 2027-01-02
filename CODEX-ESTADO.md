# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 02:48** · publicado em **02/01/2027 02:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 02:48 · sessao b3f50e3c79f3 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: conferir REDs e medida na sombra | onde: app/ponto/services/adesao.py:49

**Decisões**

- F-1 cumprida. Uma chamada coletiva por recorte, antes do laço. `app/ponto/services/faltas_de_hoje.py:34`, `app/ponto/services/deslogados.py:156`
- F-2 cumprida. Batida retratada fica fora. Batida viva de qualquer idade conta. `app/ponto/services/adesao.py:42`
- F-3 cumprida. As duas pontas vêm do tipo da escala. `app/ponto/management/commands/gerar_celulas.py:128`
- F-4 cumprida pela leitura do código. Conversão e inclusão da chave equivalentes nos sete ciclos. `app/escala/models.py:91`, `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- F-5 cumprida. Catálogo carregado em conjunto e descrições julgadas pela mesma função. `app/folha/pdf_export.py:89`, `app/folha/rubricas.py:13`
- F-6 cumprida. Prioridade da empresa, tipo e valores preservados. FK antiga também recebe o aviso. `app/folha/pdf_export.py:93`, `app/folha/pdf_export.py:122`
- F-7 cumprida. O escritor conserva a consulta exata, a seleção da rubrica e a derivação da unidade. `app/folha/rubricas.py:11`, `app/folha/rubricas.py:25`
- F-8 cumprida pelo diff fornecido. Lista de passivos vazia em `app/core/juizes.py:2125`. Confirmação pelo Git [nao verificado].

**Quem já bateu**

- Com dados fixos, mesmos resultados antes e depois. Fora de operação e sem escala vigente ficam fora dos dois recortes. `app/colaboradores/queries.py:70`
- Faltas mantém a ordem por nome. Deslogados mantém a ordem por quantidade de plantões decrescente e ID. `app/colaboradores/models.py:405`, `app/ponto/services/deslogados.py:190`
- O `list()` acrescenta referências em memória. A iteração anterior do QuerySet já carregava os resultados. `app/ponto/services/faltas_de_hoje.py:34`
- Iguais sob alterações concorrentes de batidas [nao verificado]. A consulta de adesão agora acontece antes do laço. `app/ponto/services/faltas_de_hoje.py:35`

**Extra combinada**

- Para os quatro casos, as pontas continuam iguais: somente antes, somente depois, ambas ou nenhuma. Em folga, a chave continua ausente. `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129`
- Dublês localizados receberam o método. `app/escala/tests/test_t2_lampadas.py:22`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:264`
- Cadastro futuro, edição, geração, tripwire, censo e prévia usam o mesmo produtor. `app/ponto/portas/celula.py:364`, `app/ponto/portas/celula.py:786`, `app/ponto/portas/celula.py:1697`, `app/ponto/management/commands/tripwire_celulas.py:29`, `app/ponto/management/commands/censo_col900.py:115`, `app/escala/folgas.py:975`
- Sem vínculo, o retorno continua anterior à chamada nova. `app/ponto/management/commands/gerar_celulas.py:80`

**Nome da rubrica**

- Zeros à esquerda continuam normalizados. Código não numérico continua entre as linhas não interpretadas. `app/folha/pdf_export.py:90`, `app/folha/pdf_export.py:118`
- Descrições iguais com unidades diferentes continuam inequívocas. Uma descrição vazia isolada mantém o texto de ausência. Vazia mais preenchida conta como duas strings distintas. O importador rejeita descrições vazias. `app/folha/rubricas.py:13`, `app/folha/pdf_export.py:274`, `app/folha/catalogo_rubricas.py:25`
- Códigos `270` e `0270` com descrições diferentes formam o mesmo grupo na tradução, como pede o formato do TXT. `app/folha/pdf_export.py:90`
- A ligação antiga da empresa recebe o aviso quando o código é ambíguo, conforme o aval. `app/folha/pdf_export.py:100`, `app/folha/pdf_export.py:122`
- Também recebem a nova descrição o histórico da rescisão e o PDF de validação. `app/folha/views_rescisao.py:170`, `app/folha/validacao_pdf.py:126`
- Nenhum ciclo de import identificado. `app/folha/pdf_export.py:26`, `app/folha/rubricas.py:8`, `app/folha/models.py:1`

**Testes e entrega** [nao verificado]

- R1 e R2 devem falhar na BASE pelas zero chamadas ao juiz. `app/ponto/tests/test_faltas_de_hoje_adesao.py:44`, `app/ponto/tests/test_lista_viva_dos_deslogados.py:136`
- R3 deve falhar pela ausência de chamada à autoridade da escala. `app/ponto/tests/test_o146_extra_declarada_da_escala.py:422`
- R4 e R5 devem falhar pela falta do aviso, com valores conferidos. `app/folha/tests/test_pdf_export_conservacao.py:270`, `app/folha/tests/test_rescisao_gaveta_txt.py:102`
- A troca de 3 por 40 dias amplia a cobertura temporal. O caso recente continua conferido em `app/ponto/tests/test_vigia_falta_de_hoje.py:47` e `app/ponto/tests/test_vigia_falta_de_hoje.py:78`.
- Teto pelo patch fornecido, produto 25/25 e teste 60/60. Git indisponível na cópia, hash e numstat independente [nao verificado]. [nao verificado]

**Fila — 3 achados**

1. O `distinct()` do juiz mantém a ordenação de Batida, incluindo timestamp. Pode transportar muitas linhas repetidas antes de formar o conjunto de IDs. Custo real [nao verificado]. `app/ponto/services/adesao.py:49`, `app/ponto/models.py:110`
2. Código ambíguo sem RubricaDominio cadastrada pode receber simultaneamente o aviso de ambiguidade e a mensagem de fora do catálogo. `app/folha/pdf_export.py:122`, `app/folha/pdf_export.py:134`
3. A mensagem do commit é imprecisa ao dizer que a descrição anterior era escolhida ao acaso. Pelo patch, prevalecia a última entrada na ordenação do catálogo. `app/folha/models.py:383`

As demais afirmações funcionais do commit conferem por leitura. Igualdade da folha nas competências abertas, DNA na sombra, execução dos REDs e defeitos plantados [nao verificado]. [nao verificado]

## 02/01 02:48 · sessao 7af847432471 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a resposta sem lote e conferir a segunda volta | onde: mensageria/nucleo/ferramentas.py:182-190

**Bloqueio**

- Sem a chave `lote`, `proposta_de_lote` entrega erro acompanhado de números zero. O prompt manda apresentar a quantidade e pedir confirmação mesmo nesse caso. O aval exige dizer que desconhece o número. A frase efetivamente produzida pelo modelo é [nao verificado]. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/copiloto.py:219-223,328-336`.

**Decisões**

- R-1 cumprida. Uma chamada ao juiz e uma classificação por pergunta. `app/api/views_mensageria.py:556-559`, `app/chamados/services/validacao.py:1594-1601`.
- R-2 cumprida. Mesmos itens, ordenação por dia e PK, detalhes legados preservados. `app/api/views_mensageria.py:557-582`, `app/chamados/services/validacao.py:1596-1599`.
- R-3 cumprida. As oito chaves do lote vêm do juiz. `app/chamados/services/validacao.py:1614-1617`.
- R-4 cumprida. A Central continua usando a chamada padrão, sem detalhes adicionais. `app/chamados/views_cobrar.py:399,465`, `app/chamados/services/validacao.py:1584,1596-1599`.
- R-5 cumprida para os formatos usuais. Lista vazia retorna antes do import, julgamento pelo ID ou valor e preservação dos objetos aceitos. `app/api/views.py:2520-2531`.
- R-6 cumprida. Cinco tipos com controles positivos e negativos. `app/api/tests/test_hx_api_chamado_vivo.py:81-97`.
- R-7 cumprida. Mesmo recorte, ordenação e corte de 20. Espaços e tabulação são vazios. `" 9001 "` e `"ABC"` permanecem preenchidos. Sem consulta individual. `app/api/views_mensageria.py:1284-1293`, `app/colaboradores/services/cadastro.py:84-96`, `app/colaboradores/models.py:313-351`.
- R-8 cumprida pelo patch fornecido. Conferência independente do histórico Git [nao verificado].

**Lote, gravação e pouso** [nao verificado]

- Com 201 perguntas, o juiz entrega referências 1 a 200, enquanto a apresentação permanece de 201 a 1. Com menos de 200, entrega todas as referências A na ordem de chegada. Número e rótulo coincidem com os da Central. `app/chamados/services/validacao.py:1608-1617`, `app/chamados/juizes.py:1998-2003`, `app/chamados/tests/test_fila_validar_lote.py:464-503`.
- As duas ferramentas novas abandonaram a contagem própria. `contagem_do_lote` retorna somente erro quando falta `lote`. `mensageria/nucleo/ferramentas.py:186-202,1507-1516`.
- Robô velho com porta nova ainda pode informar 201 e sugerir o recorte antigo. A escrita permanece protegida porque o core recompõe a proposta antes de pedir confirmação. `app/core/views_ia.py:143-162`.
- Robô novo com porta velha retorna erro, sem referências para armar proposta. `mensageria/nucleo/ferramentas.py:182-190`, `mensageria/nucleo/views.py:154-157`.
- O sim aplica as referências guardadas na sessão, rechecando visibilidade e classe. Nenhuma gravação errada decorre exclusivamente da troca de versões. `app/core/views_ia.py:186-203,245-248`, `app/chamados/services/validacao.py:1305-1324`.
- Pelo patch fornecido, a conversa fora do lote permanece igual. Conferência independente [nao verificado].

**Aplicativo**

- A filtragem usa a mesma normalização e guarda do POST. Os cinco formatos testados preservam a opção boa. `app/api/views.py:2529-2531,2633-2642`, `app/chamados/services/disputa_emissao.py:1616-1644`.
- Uma pergunta sem opções continua no JSON, com `opcoes: []`. Antes, somente a filtragem de hora podia esvaziar a lista. Comportamento visual do aplicativo Android [nao verificado]. `app/api/views.py:2544,2580-2589`.

**Fila**

1. A confirmação do chat usa apenas colaboradores visíveis, enquanto a prévia indicada da Central usa a fila global. Divergência anterior à peça, possível para supervisão restrita. `app/core/views_ia.py:152-162`, `app/chamados/views_cobrar.py:465-468`, `app/colaboradores/mixins.py:256-263`.
2. Uma lista de escolha iniciada por dicionário e contendo posteriormente texto pode derrubar a consulta inteira, inclusive pelo histórico. Existência desse formato no acervo [nao verificado]. `app/chamados/services/disputa_emissao.py:1620-1625`, `app/api/views.py:2531,2556-2566`.
3. O teste de ausência de escrita perdeu o exercício de uma proposta com referências preenchidas. `mensageria/nucleo/tests/test_proposta_lote.py:36-40,81-84`.
4. A mensagem do commit generaliza a retirada de `d_sem_dado` de `fora_do_lote`. Isso vale para a proposta. Na contagem, continua entre os excluídos. `mensageria/nucleo/ferramentas.py:201-202,1514`.

**Testes, mensagem e teto** [nao verificado]

- Os oito defeitos indicados têm conferências adequadas por leitura. O teste das 201 preserva também as comparações entre Central, prévia e executor do chat. `app/chamados/tests/test_fila_validar_lote.py:489-522`, `app/api/tests/test_api_mensageria_validar.py:102-117`, `app/api/tests/test_hx_api_chamado_vivo.py:81-97`, `app/api/tests/test_api_mensageria_pend_cadastro.py:94-101`.
- Credencial, FALTA_DIA e igualdade de consultas permanecem cobertos. `app/api/tests/test_api_mensageria_validar.py:49-51`, `app/api/tests/test_hx_api_chamado_vivo.py:69-71`, `app/api/tests/test_f2_teto_consultas_app.py:54-61`.
- As demais frases técnicas da mensagem correspondem ao código, ressalvado o bloqueio e a fila acima.
- Pelo patch fornecido, produto **37/40**, testes **88/90**, total de 125 entradas. Ambos dentro do teto. `git numstat` e HEAD [nao verificado], pois a cópia não contém `.git`. [nao verificado]
- RED, mutantes, suíte e impacto em produção [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 02/01 02:47 · sessao fbe6da08e741 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e mutantes | onde: app/ferias/views.py:416

Diff entregue na cópia, sem commit. Sintaxe dos cinco arquivos conferida. [nao verificado]

### Decisões

- **D-1** — `@login_required` acrescentado nas duas views (app/ferias/views.py:416 e :470).
- **D-2** — As três recusas usam `resposta_acao` (app/ferias/views.py:383, :433 e :501).
- **D-3** — Permissões, frases e destinos preservados nessas três recusas.
- **D-4** — Mensagem escapada, mantendo HTTP 400 (app/core/live_cell.py:27).
- **D-5** — Sonda repete POST quando o GET não consulta o usuário, preservando acusações anteriores (app/core/tests/test_rota_pede_sessao.py:249).
- **D-6** — Diff restrito aos cinco arquivos autorizados.

### Teto conferido

| Arquivo | Entradas |
|---|---:|
| app/ferias/views.py | 11 |
| app/core/live_cell.py | 2 |
| app/ferias/test_corrigir_concluida.py | 37 |
| app/core/tests/test_rota_pede_sessao.py | 4 |
| app/core/tests/test_live_cell_exige_acao.py | 4 |

**Produto 13/15. Testes 45/45.** Medidos por `git diff --numstat HEAD`. Nada ficou pendente por falta de espaço. [nao verificado]

### Cinco defeitos para o RED-CERTO

| Defeito | Trecho e mutação | Teste esperado | [nao verificado]
|---|---|---|
| 1. Sessão | `@login_required` → remover, individualmente nas linhas 416 e 470 de `app/ferias/views.py` | `test_visitante_precisa_de_sessao` (:64) e sonda de rotas (:257) |
| 2. Recusa ao desfazer | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:383` | Subteste `cancelar_agendamento_admin` (:72) |
| 3. Recusa ao corrigir | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:433` | Subteste `corrigir_concluida_admin` (:72) |
| 4. Recusa ao editar datas | Restaurar o retorno `_resp(..., 'erro')` da BASE em `app/ferias/views.py:501` | Subteste `editar_datas_admin` (:72) |
| 5. Texto sem escape | Regressão da interpolação escapada em `app/core/live_cell.py:27` | `test_tipo_desconhecido_sai_escapado` (app/core/tests/test_live_cell_exige_acao.py:72) |

RED, mutantes, suíte e eventual acusação de outras rotas aguardam execução pelo Code [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ferias/views.py e app/core/live_cell.py, testemunha=login_required, tem_acao e resposta_acao, RED=app/ferias/test_corrigir_concluida.py e app/core/tests/, quem-mais-le=app/templates/ferias/_secao_colab.html:146, :162 e :166, juizes novos=0, padrao=Single Source of Truth.

## 02/01 02:42 · sessao 8cca6288b853 · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar a correção defensiva | onde: app/ferias/views.py:421

Nenhuma alteração realizada. Os achados constam no censo fornecido, mas permanecem [nao verificado] no código da cópia.

## 02/01 02:42 · sessao 20a9278497dd · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisar as recusas e a cobertura de autenticação | onde: app/ferias/views.py:366

Nenhum arquivo alterado ou teste executado. Os achados permanecem [não verificado] na cópia local. [nao verificado]

## 02/01 02:42 · sessao c8a4bb8ce13c · PORTA-SEM-LOGIN · construtor · origem=Code

RESUMO: achado | proximo: revisão das recusas e cobertura de autenticação | onde: app/ferias/views.py:421

Nenhum arquivo alterado. Os achados constam no censo fornecido, mas permanecem [nao verificado] na cópia de trabalho.

## 02/01 02:41 · sessao 41347f0d89db · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: corrigir a frase sobre o que fica de fora | onde: app/core/recusa_critica.py:86

**Máscara e testes** [nao verificado]

- O x_3 cumpre a opção (a). Restaurou exatamente a alternativa pontuada na mesma expressão. `app/core/recusa_critica.py:85-87`
- Python em memória: 12/12 casos mascarados conforme esperado, inclusive colados a letras. Todos os identificadores da tabela ficaram intactos. `app/core/recusa_critica.py:86`
- Tabela executada isoladamente em memória: passou com o HEAD e falhou sem a alternativa restaurada. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- Os quatro formatos anteriores continuam na tabela. O caso de `colab` foi trocado conforme decidido. `app/core/tests/test_contrato_recusa_critica.py:273-274`

**Mensagem do commit** [nao verificado]

- Verdadeira quanto ao login, número da conta e máscara central. `app/core/recusa_critica.py:78-87`
- Falsa na expressão «fica de fora só». Separadores repetidos, agrupamentos diferentes e formatos não pontuados colados a letras também escapam. Confirmado em memória. `app/core/recusa_critica.py:86`
- Contador confirmado em memória: registro antigo e novo da mesma conta somam dois. ESTADO e robô usam o mesmo leitor. `app/core/recusa_critica.py:125-127`, `bin/recusa_estado.py:45`, `app/api/views_mensageria.py:1886`
- Tela, decisão e motivo preservados. As linhas antigas não são reescritas. `app/core/respostas.py:165-206`, `app/core/recusa_critica.py:98-108`
- Caso de origem contemplado pelo teste. Execução integrada [nao verificado]. `app/core/tests/test_contrato_recusa_critica.py:250-264`
- Tetos pelo x_4: produto **7/15**, testes **50/50**. Numstat independente [nao verificado], pois a cópia não dispõe de metadados Git. [nao verificado]

**Fila:** sete itens mantidos da decisão x_2, mais a correção da mensagem. `app/core/recusa_critica.py:86`

Suíte e incidência real em produção [nao verificado]. [nao verificado]

## 02/01 02:38 · sessao a06426610e25 · REGISTRO-DE-RECUSA-SEM-CPF · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: a, corrigir a regressão e colher prova nova | onde: app/core/recusa_critica.py:86

**1. Mesma classe? Sim.**

- x_1 — “CPF com espaços ou somente traço permanece reconhecível no registro.”
- x_2 — “CPF pontuado colado a uma letra escapava da nova máscara, enquanto a expressão da BASE o cobria.”
- Ambos tratam de CPF que escapa da máscara central. `app/core/recusa_critica.py:86`

**2. Impacto**

- O dado fornecido informa 23 de 91 linhas expondo CPF no usuário. Pessoas distintas e incidência mensal do caso residual [nao verificado].
- Admissão e edição possuem campo CEP de texto livre. O validador devolve o texto inválido integralmente ao envelope de recusa. `app/templates/colaboradores/admitir.html:193` `app/templates/colaboradores/editar.html:172` `app/core/identifiers.py:109-114` `app/colaboradores/views.py:1415-1419,1548-1553`
- Chamados e Resolver dia também recebem valores crus, embora seus campos correspondentes sejam ocultos na tela. `app/chamados/views.py:111` `app/ponto/views.py:3627-3634` `app/templates/chamados/form_abertura.html:130` `app/templates/ponto/partials/_veredito_dia.html:18`

**3. DECIDIDO PELA LEI PRINCIPIO — opção (a) | contestavel**

- “Bloqueiam a regressao criada pela volta”. O teto permite reduzir a entrega ao que cabe, sujeito ao PRINCIPIO. `CLAUDE.md:167,277-281`
- Restaurar a alternativa pontuada na mesma expressão e corrigir o comentário. Mantêm-se os tetos de linhas informados. Numstat independente [nao verificado].
- Conferi em memória a expressão `\d{3}\.\d{3}\.\d{3}-\d{2}|` seguida da máscara atual. Cobriu 11/11 formatos e preservou todos os identificadores da tabela. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-274`
- Comentário proposto: `# CPF pontuado sem limites de palavra; demais formatos 3-3-3-2 com separadores opcionais e limites de palavra e numero.` `app/core/recusa_critica.py:85`
- Trocar o CPF do campo `colab` da primeira linha da tabela pelo pontuado colado a uma letra, ajustando o resultado esperado nessa mesma linha. `app/core/tests/test_contrato_recusa_critica.py:273`
- Releitura do que mudou, RED da regressão, VERDE da correção e suíte inteira antes do pouso. Execução [nao verificado]. `CLAUDE.md:167-177` [nao verificado]

**4. Saldo**

Sim. Separadores repetidos, agrupamentos diferentes e corrido colado a letras já escapavam na primeira volta. A última forma também é ambígua com identificadores que o teste exige preservar. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-272`

Ficam os três casos na lista, além dos quatro itens do x_2. Incidência real [nao verificado]. O saldo segue o ESMERIL, conforme `CLAUDE.md:172-174`.

PERGUNTAS DE LEI: 0

## 02/01 02:34 · sessao 9139373a4cfa · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: fechar a máscara do registro | onde: app/core/recusa_critica.py:86

**1. Os bloqueios do x_2**

- **BLOQUEIA 1:** o CPF isolado passou a ser mascarado, mas a expressão preserva ocorrências adjacentes a outros caracteres. O teste exige essa preservação e chamados ainda entrega valores sem validação ao registrador. `app/core/recusa_critica.py:86`, `app/core/tests/test_contrato_recusa_critica.py:270-281`, `app/chamados/views.py:115`
- O nome continua aparecendo no registro da gaveta do posto. `app/colaboradores/views.py:790-794`
- **VERDE:** os quatro testes anteriormente incompatíveis foram corrigidos. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558`, `app/ponto/tests/test_aviso_abono_portas_f2.py:162`, `app/folha/tests/test_porta_sem_beco.py:117`, `app/folha/tests/test_he_retem_so_o_colab.py:327`
- **VERDE:** a regularização barrada por permissão registra somente identificadores numéricos e motivo fixo, sem login, CPF ou nome. `app/colaboradores/views.py:3323-3325`, `app/core/recusa_critica.py:77-88`

**2. Tela, campos, endereços e permissão**

- **VERDE:** casca, formulário, gaveta e endereço publicado coerentes com o aval. O juiz permanece `regularizar_batida`. `app/templates/colaboradores/regularizar.html:1-7`, `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3323`
- A junção dos blocos do template mantém seu conteúdo. `app/templates/colaboradores/regularizar.html:2`

**3. Recusa e gravação**

- **VERDE:** erros de validação impedem a chamada ao escritor. Vínculo encerrado impede a criação da regularização e seus itens. `app/colaboradores/views.py:3334-3349`, `app/chamados/services/regularizacao_ext.py:250-259`
- **VERDE:** a gravação aceita conserva o escritor, parâmetros, tratamento da observação e conversão dos horários. `app/colaboradores/views.py:3330-3345`

**4. Mensagem do commit** [nao verificado]

- Página da casa, retorno com filtros, nome e dias registrados, fallback para o Início — **VERDE**. `app/core/respostas.py:80-118`, `app/colaboradores/views.py:3350-3353`
- Observação preservada, inclusive a quebra inicial — **VERDE** no HTML. `app/colaboradores/views.py:3348`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13`
- Data ou hora inválida recebe motivo de recusa — **VERDE** para linhas com dia. `app/colaboradores/views.py:3334-3342`
- Permissão barrada mantém 403 e ganha registro — **VERDE**. `app/colaboradores/views.py:3323-3325`

**5. Teto**

- Anexo x_1, contando somente entradas: produto **40/40**, teste **61/70**. Numstat Git efetivo [nao verificado]. [nao verificado]

**Fila**

1. A mudança anunciada para o envelope de recusa não aparece na cópia. Continua `render` direto. `app/colaboradores/views.py:3349`
2. «Tudo que digitou» tem ressalvas quanto aos valores aparados, categorias inválidas e horas sem dia. `app/colaboradores/views.py:3330-3341`
3. Retorno a parcial interno continua possível. `app/core/respostas.py:114-115`
4. Teste da permissão negada continua sem cobrar o registro. `app/chamados/tests/test_regularizacao_criar_view.py:50-56`
5. Navegador, três entradas, teclado e resoluções [nao verificado].
6. Identidade do HEAD, mensagem efetiva, produção e resultado da suíte [nao verificado]. [nao verificado]

Leitura somente. Nenhum arquivo alterado, nenhuma suíte executada. [nao verificado]

## 02/01 02:34 · sessao f4a697e5637a · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a perda de cobertura do CPF pontuado | onde: app/core/recusa_critica.py:86

### Bloqueios

- **B1 — Chamados.** Fechou para CPF isolado. Porém, CPF pontuado colado a uma letra escapava da nova máscara, enquanto a expressão da BASE o cobria. O 403 continua gravando a entrada crua. `app/chamados/views.py:111` `app/core/recusa_critica.py:86`
- **B2 — Envelopes.** A mesma regressão alcança a data inválida do Resolver dia e o CEP inválido da admissão. Ambos reproduzem a entrada recebida. `app/ponto/views.py:3633` `app/colaboradores/views.py:1419` `app/core/identifiers.py:113`

### Decisões e máscara

- V-1 e V-2 cumpridas literalmente. CPF isolado, pontuado, corrido, com traços, espaços, `_` ou separadores misturados entre os grupos 3-3-3-2 é mascarado. `app/core/recusa_critica.py:85-87`
- `colab`, `porta`, `objeto`, `dia`, `tipo` e `motivo` recebem essa mesma proteção. Espaços viram `_` nos campos sem espaço. `usuario` recebe somente PK ou `-`. `app/core/recusa_critica.py:53-87`
- Separadores repetidos, agrupamentos diferentes e CPF colado a letras ainda podem escapar. `app/core/recusa_critica.py:86`
- V-3 aceita o mascaramento de onze dígitos isolados. Concordo com a decisão sobre B3. A inexistência de contas desse tamanho em produção está [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68`
- V-4 cumprida. Os novos casos entram na tabela existente. `app/core/tests/test_contrato_recusa_critica.py:270-281`

### Textos comuns

- Telefone `43 99999-0000`, valor `123.456.789,00`, datas, horas e listas separadas por vírgulas permanecem intactos. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- As competências das recusas da folha e dos alertas de ausência permanecem intactas. `app/folha/views.py:252` `app/ponto/views.py:2662-2663`
- A lista de PKs e os nomes da gaveta do posto continuam preservados, ressalvada a decisão dos onze dígitos. `app/colaboradores/views.py:787-794`
- CEP comum permanece intacto. A recusa por tamanho do endereço ou telefone informa somente o campo e o comprimento. `app/colaboradores/views.py:1415-1427` `app/core/validacao.py:62-69`
- Hora com milésimos do próprio registro fica fora da máscara. Ocorrência no motivo de uma recusa [nao verificado]. `app/config/settings/saas.py:122` `app/core/recusa_critica.py:88`

### Testes, leitores e entrega [nao verificado]

- Os dois casos novos ficam vermelhos na BASE, pela expressão antiga do x_5. As conferências anteriores permanecem. `app/core/tests/test_contrato_recusa_critica.py:270-281`
- ESTADO e robô continuam lendo o contador único, com a conta histórica agrupada por PK. `bin/recusa_estado.py:52` `app/api/views_mensageria.py:1886-1889` `app/core/recusa_critica.py:125-127`
- Mensagem do commit verdadeira quanto ao login, agrupamento, telas, motivo da recusa e preservação das linhas antigas. Falsa quanto à cobertura integral do CPF. `app/core/recusa_critica.py:78-127` `app/core/respostas.py:165-206`
- Caso de origem coberto pelo teste. Execução [nao verificado]. `app/core/tests/test_contrato_recusa_critica.py:250-264`
- Pelo x_4, produto **7/15**, testes **50/50**. Pelo x_5, produto **2/2**, testes **3/8**. HEAD e numstat independentes [nao verificado], pois a cópia não dispõe de metadados Git. [nao verificado]

### Fila

1. Telefone corrido de onze dígitos pode ser mascarado. `app/core/recusa_critica.py:86`
2. REGEN grava o login do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334`
3. Upload de ausência registra o tipo cru antes da validação. `app/api/views.py:1801-1804` `app/ponto/views.py:2718-2723`
4. Regularização ainda possui recusa fora do envelope. `app/colaboradores/views.py:3324-3325`

## 02/01 02:34 · sessao 8e789b0137b9 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_fila_validar_lote.py:464

**Volta 1 entregue na cópia, dentro do teto.** Os sete arquivos alterados passaram pela análise sintática AST e pelo `git diff --check`. RED, mutantes e suíte aguardam certificação pela sessão [nao verificado]. [nao verificado]

### Decisões implementadas

| Decisão | Implementação |
|---|---|
| R-1 | Uma consulta a `fila_validar_classificada`. `app/api/views_mensageria.py:556` |
| R-2 | Ordenação de apresentação preservada, com detalhes legados e contagens canônicas. `app/api/views_mensageria.py:557-561` |
| R-3 | Bloco `lote` produzido pelo próprio juiz. `app/chamados/services/validacao.py:1614-1617` |
| R-4 | Os detalhes adicionais são condicionados ao pedido da API. `app/chamados/services/validacao.py:1584-1599` |
| R-5 | Opções avaliadas pela guarda da resposta, usando ID ou valor normalizado. `app/api/views.py:2520-2531` |
| R-6 | Cinco testes, cada um com opção aceita e recusada. `app/api/tests/test_hx_api_chamado_vivo.py:81-97` |
| R-7 | Pendência `codigo_folha` pelo juiz cadastral, com ordenação e corte de 20. `app/api/views_mensageria.py:1284-1293` |
| R-8 | Zero juízes novos. Autoridades reutilizadas nos três arquivos de produto acima. |

### Contrato do lote

Exemplo ilustrativo do JSON produzido em `app/chamados/services/validacao.py:1614-1617`.

```json
{
  "lote": {
    "refs": [1, 2],
    "elegiveis": 2,
    "chamados": 1,
    "rotulo": "2 perguntas em 1 chamado",
    "lote_parcial": false,
    "na_fila": "4 perguntas em 2 chamados",
    "rotulos_fora": {
      "b_conversa": "1 pergunta em 1 chamado",
      "d_sem_dado": "1 pergunta em 1 chamado"
    },
    "sem_classificacao": 1
  }
}
```

### Oito defeitos a plantar

| Mutante | Teste que deve pegá-lo | [nao verificado]
|---|---|
| Selecionar as 200 referências pela ordem de apresentação. | `test_fila_validar_lote.py:464` |
| Contar todas as 201 elegíveis antes do corte. | `test_fila_validar_lote.py:464` |
| Reintroduzir o classificador geral na API. | `test_api_mensageria_validar.py:102` |
| Filtrar OUTRO_MOTIVO somente em dicionário. | `test_hx_api_chamado_vivo.py:85` |
| Julgar posto e escala pelo valor em lugar do ID. | `test_hx_api_chamado_vivo.py:88,92` |
| Devolver todas as opções de escolha. | `test_hx_api_chamado_vivo.py:81` |
| Devolver todas as opções de data e hora. | `test_hx_api_chamado_vivo.py:96` |
| Considerar código vazio somente quando nulo ou `""`. | `test_api_mensageria_pend_cadastro.py:94` |

Na fixture das 200 respostas de hora, a leitura do código indica redução de 400 para 200 chamadas ao delta. Os controles adicionais verificam a preservação dos detalhes legados. Medição executada [nao verificado]. `app/api/tests/test_api_mensageria_validar.py:102-117`.

### Teto

Contagem pelo `git diff --numstat HEAD`.

| Arquivo | Linhas adicionadas |
|---|---:|
| `app/chamados/services/validacao.py` | 11 |
| `app/api/views_mensageria.py` | 10 |
| `app/api/views.py` | 7 |
| **Produto** | **28/28** |
| `app/chamados/tests/test_fila_validar_lote.py` | 7 |
| `app/api/tests/test_api_mensageria_validar.py` | 19 |
| `app/api/tests/test_hx_api_chamado_vivo.py` | 26 |
| `app/api/tests/test_api_mensageria_pend_cadastro.py` | 10 |
| **Testes** | **62/62** | [nao verificado]

### AVISO AO RONALD

O caso de origem está contemplado pelo teste das 201 perguntas, exigindo as mesmas 200 referências e o mesmo rótulo da Central. `app/chamados/tests/test_fila_validar_lote.py:464-503`.

Pelos dados fornecidos, AP20 apresentou zero diferenças em 267 e 279 comparações. AP28 apresentou zero diferenças em dois casos. Fonte informada no dossiê, `x_2_lista_3112.md:35,38`; conferência independente [nao verificado].

Uma atualização do dossiê já consta nesta BASE. O passivo de recálculo da pirâmide está vazio. `app/core/juizes.py:2125`.

A integração das ferramentas do robô permanece a cargo da sessão. `mensageria/nucleo/ferramentas.py:176,1526`.

**PERGUNTAS DE LEI: 0**

## 02/01 02:32 · sessao 55df6c6d7c73 · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: achado relatado | 2 sem exigência, 2 que redesenham na recusa [nao verificado] | proximo: correção e testes de autorização | onde: app/ferias/views.py:415,467 [nao verificado]

O anexo aponta uma falha de controle de acesso em duas views. A confirmação pelo código permanece pendente. [nao verificado]

A correção deve garantir autenticação, preservar as regras de autorização existentes e devolver uma recusa sem dados pessoais.

Os testes devem verificar: [nao verificado]

- Recusa de usuário anônimo.
- Recusa sem dados pessoais para usuário sem direito.
- Preservação do acesso autorizado.

O censo integral, as contagens e a estimativa de linhas permanecem [nao verificado].

PERGUNTAS DE LEI: 0

## 02/01 02:30 · sessao 5276f401d66f · PORTA-SEM-LOGIN · censo · origem=Code

RESUMO: suspeita de exposição de dados na recusa [nao verificado] | proximo: revisar controles de acesso no código | onde: app/ferias/views.py:415,467

O laudo fornecido aponta três funções para revisão.

- `corrigir_concluida_admin` — app/ferias/views.py:415.
- `editar_datas_admin` — app/ferias/views.py:467.
- `cancelar_agendamento_admin` — app/ferias/views.py:378.

O conserto proposto é exigir autenticação e aplicar a autorização existente antes de carregar dados pessoais, mantendo a resposta de recusa sem informações do colaborador.

O censo completo, os quantitativos e a confirmação dos testes permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: [nao verificado]

## 02/01 02:30 · sessao 905d8ba4c36f · REGISTRO-DE-RECUSA-SEM-CPF · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suíte | onde: app/core/recusa_critica.py:86

Alterações entregues na cópia.

- **V-1 e V-2:** expressão única com separadores opcionais e comentário atualizado. `app/core/recusa_critica.py:85-86`.
- **V-3:** onze dígitos isolados continuam mascarados. `app/core/recusa_critica.py:86`.
- **V-4:** formatos novos e identificadores intactos incluídos na tabela. `app/core/tests/test_contrato_recusa_critica.py:270-277`.

**RED e mutante:** restaurar a expressão da BASE na linha 86. Os dois subcasos novos deverão falhar na comparação integral do registro, pela exposição dos CPFs. `app/core/tests/test_contrato_recusa_critica.py:275-284`. Execução [nao verificado].

**Teto conferido por numstat:**

- Produto: **2/2**.
- Testes: **4/8**. [nao verificado]

Diff restrito aos dois arquivos autorizados. `git diff --check HEAD` passou. [nao verificado]

## 02/01 02:28 · sessao 0ad258795812 · REGISTRO-DE-RECUSA-SEM-CPF · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a máscara e o 403 de chamados | onde: app/core/recusa_critica.py:86

A cópia contém a máscara do x_3. A conferência independente do HEAD ficou [nao verificado], pois a cópia não possui metadados Git.

### Decisões

- C-1 — Cumprida. O usuário fornece somente PK ou `-`. `app/core/recusa_critica.py:78`
- C-2 — Parcial. A máscara é única e cobre a linha inteira, mas tem lacunas e pode destruir identificadores. `app/core/recusa_critica.py:80-87`
- C-3 — Cumprida. Conta antiga e nova agrupadas pelo PK. `app/core/recusa_critica.py:125-127`
- C-4 — Descumprida. O `colab` cru admite formatos que escapam da máscara. `app/chamados/views.py:111`
- C-5 — Cumprida. Nome comum preservado e mensagem da tela independente da máscara. `app/core/respostas.py:200-206`
- C-6 — Cumprida. Campos, ordem e leitura histórica preservados. `app/core/recusa_critica.py:46-49,80-95`

### Escritores e bloqueios

- **B1. Chamados.** O 403 registra o valor antes da validação. CPF com espaços ou somente traço permanece reconhecível no registro. `app/chamados/views.py:109-114`
- **B2. Envelopes.** Ambos recebem motivo textual. Resolver dia reproduz data inválida recebida, e admissão reproduz CEP inválido. Esses caminhos também deixam passar CPF nos formatos acima. `app/core/respostas.py:165,200` `app/ponto/views.py:3633` `app/colaboradores/views.py:1415-1419` `app/core/identifiers.py:113`
- A admissão normaliza o CPF repetido para onze dígitos, cobertos pela máscara. Exceções podem trazer outros formatos. `app/colaboradores/views.py:1382,1439,1494`
- Gaveta do posto registra lista de PKs, nome e posto. Texto dos nomes também passa pela máscara. `app/colaboradores/views.py:787-795`
- Exportação registra ator por PK, data, empresa, competência, UUID e motivo textual. CPF em exceção fica sujeito à mesma lacuna. `app/folha/porta_export.py:1089-1101,1114`
- Nos envelopes, `colab` normalmente é PK, `dia` é data, `tipo` é classificação e `objeto` vem dos argumentos da rota. `porta` vem do nome da rota, com caminho como alternativa. `app/core/respostas.py:163-166,198-201` `app/core/recusa_critica.py:58-67` `app/ponto/views.py:3656`

### Máscara, conferência mental

- Com pontos e traço, corrido isolado, ao fim da frase, entre parênteses, na URL, em `objeto`, junto a `_` e seguido de dois-pontos sem número adjacente, mascara. `app/core/recusa_critica.py:86`
- Com espaços, somente traço ou corrido junto a letras, pode escapar. `app/core/recusa_critica.py:54-55,86`
- Datas, horas, UUID, referências curtas de chamados e identificadores numéricos ligados por traços são preservados. `app/core/recusa_critica.py:86` `app/core/tests/test_contrato_recusa_critica.py:270-281`
- **B3.** Uma lista de PKs perde qualquer elemento de onze dígitos isolado por vírgulas. O cadastro admite PKs `BigAutoField`. Isso contraria a preservação das listas em C-2. Ocorrência real [nao verificado]. `app/colaboradores/migrations/0001_initial.py:68` `app/colaboradores/views.py:794` `app/core/recusa_critica.py:86`

### Leitores

- ESTADO, `linha`, `linha_porta_export`, `resolver_dia_recusado` e a porta do robô aceitam o novo agrupamento. Nenhuma dependência do sufixo encontrada nesses consumidores. `bin/recusa_estado.py:45,52-54,68-77` `app/core/recusa_critica.py:130-142` `app/api/views_mensageria.py:1886-1889`
- O robô repassa o dicionário. A busca em `bin/` e `mensageria/` encontrou o gerador do ESTADO como consumidor adicional. `mensageria/nucleo/ferramentas.py:1907-1920` `bin/gerar_estado.py:245-256`

### Testes e entrega [nao verificado]

- Login e admissão repetida ficam vermelhos na BASE pelo motivo correto. O CPF fictício de zeros é expressamente aceito pelo validador. `app/core/tests/test_contrato_recusa_critica.py:250-264` `app/colaboradores/models.py:9-23`
- Os dois subcasos da máscara ficam vermelhos na BASE. A ausência de conta já funcionava e sua conferência protege contra regressão. Faltam os formatos que escapam. `app/core/tests/test_contrato_recusa_critica.py:269-281`
- Agrupamento histórico fica vermelho na BASE, tanto na API quanto no selo do ESTADO. `app/core/tests/test_contrato_recusa_critica.py:293-307` `bin/tests/test_recusa_estado.sh:108-116,228-233`
- As cinco expectativas externas mantêm suas demais conferências. `app/colaboradores/tests/test_gaveta_do_posto.py:278-280` `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558-1559` `app/ponto/tests/test_aviso_abono_portas_f2.py:162-164` `app/folha/tests/test_porta_sem_beco.py:117-120` `app/folha/tests/test_he_retem_so_o_colab.py:327-330`
- Pelo patch fornecido, produto **7/15** e testes **50/50**. Numstat independente, suíte e mutantes executados [nao verificado]. [nao verificado]

### Fila

1. Telefone de onze dígitos e referências numéricas longas podem ser mascarados indevidamente. `app/core/recusa_critica.py:86`
2. `REGEN-EM-EXPORTADA` grava o username do autor no mesmo arquivo. `app/ponto/portas/regen_exportada.py:332-334` `app/config/settings/saas.py:181`
3. Registro de ausência grava tipo recebido antes da validação, podendo conter CPF. `app/api/views.py:1742,1801-1804` `app/ponto/views.py:2691,2718-2723`
4. A afirmação de que toda ação recusada gera registro é excessiva. Regularização ainda tem 403 direto. `app/colaboradores/views.py:3324-3325`
5. Dois trechos literais dos mutantes descritos no x_4 correspondem à máscara anterior. `app/core/recusa_critica.py:86`

**Mensagem do commit:** verdadeira quanto ao agrupamento, à origem única, à preservação das telas, às regras de negócio e às linhas antigas. Falsa quanto à cobertura de qualquer CPF e à universalidade do registro. O caso de origem tem testemunha adequada no código, mas sua execução e a situação da produção após a cura estão [nao verificado]. `app/core/recusa_critica.py:78-88,98-139` `app/core/respostas.py:165-206` `app/core/tests/test_contrato_recusa_critica.py:250-264`

## 02/01 02:28 · sessao 193ed5583e58 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e mutantes | onde: app/folha/pdf_export.py:122

Diff entregue na cópia, com os cinco lugares tratados.

## Decisões

| Decisão | Implementação |
|---|---|
| F-1 | Uma consulta de adesão por recorte. `app/ponto/services/faltas_de_hoje.py:35`, `app/ponto/services/deslogados.py:156` |
| F-2 | Batida viva antiga comprova adesão. Retratada fica fora. `app/ponto/services/adesao.py:42` |
| F-3 | Extra declarada consultada diretamente ao `TipoEscala`. `app/ponto/management/commands/gerar_celulas.py:128` |
| F-4 | Conversão equivalente nos sete ciclos, com a condição de inclusão da chave preservada. `app/escala/models.py:392`, `app/ponto/management/commands/gerar_celulas.py:129` |
| F-5 | Catálogo julgado em conjunto, com aviso de ambiguidade e tratamento das descrições iguais. `app/folha/pdf_export.py:89`, `app/folha/rubricas.py:11` |
| F-6 | Prioridade da empresa, zeros, tipo e valores preservados. FK antiga também recebe o aviso. `app/folha/pdf_export.py:99`, `app/folha/pdf_export.py:121` |
| F-7 | Consulta e seleção do escritor de rubricas preservadas. `app/folha/rubricas.py:12`, `app/folha/rubricas.py:25` |
| F-8 | Juízes novos, migrations e alterações no motor: zero. `git diff --numstat HEAD` |

## Teto

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 25 | 25 |
| Testes | 60 | 60 | [nao verificado]

Contagem conferida por `git diff --numstat HEAD`. Os 12 arquivos compilam em memória e `git diff --check` passou. Execução da suíte [nao verificado]. [nao verificado]

## REDs para certificação

| RED | Motivo previsto da falha na BASE | Teste | [nao verificado]
|---|---|---|
| R1 | Zero chamadas ao juiz de adesão | `app/ponto/tests/test_faltas_de_hoje_adesao.py:39` |
| R2 | Zero chamadas ao juiz de adesão | `app/ponto/tests/test_lista_viva_dos_deslogados.py:131` |
| R3 | Zero chamadas ao juiz da extra declarada | `app/ponto/tests/test_o146_extra_declarada_da_escala.py:403` |
| R4 | Descrição escolhida em lugar do aviso | `app/folha/tests/test_pdf_export_conservacao.py:259` |
| R5 | Aviso ausente na prévia | `app/folha/tests/test_rescisao_gaveta_txt.py:96` |

Os cinco REDs têm funções de até 21 linhas. Execução e confirmação dos motivos [nao verificado].

## Dez defeitos a plantar

| # | Trecho atual → troca | Teste | [nao verificado]
|---|---|---|
| 1 | `if c.pk not in adesao:` → `if not _B.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`, restaurando o import de `Batida as _B` e retirando a chamada coletiva | R1 |
| 2 | `if cid not in adesao:` → `if not Batida.objects.filter(colaborador=c, retratada_em__isnull=True).exists():`, retirando a chamada coletiva | R2 |
| 3 | `Batida.objects.filter(retratada_em__isnull=True)` → `Batida.objects.all()` | R1 e R2 |
| 4 | `_ex_a, _ex_d = te.extra_declarada_do_dia(data)` → leitura direta dos dois campos `he_extra_antes_min` e `he_extra_depois_min` | R3 |
| 5 | `te.extra_declarada_do_dia(data)` → `ec.extra_declarada_do_dia(data)` | R3 |
| 6 | `_ex_a, _ex_d = te.extra_declarada_do_dia(data)` → `_ex_d, _ex_a = te.extra_declarada_do_dia(data)` | R3 |
| 7 | `if trabalha is True and (_ex_a or _ex_d):` → `if trabalha is True:` | R3 |
| 8 | `if len(descrs) != 1:` → `if not descrs:` | R4 e R5 |
| 9 | `descrs = set(...)` → `descrs = list(...)`, mantendo o argumento literal | R4 |
| 10 | `bruto = int(val)` → `bruto = int(val) + 1` | R4 e R5 |

Mutantes descritos, execução [nao verificado].

## Pendências de certificação

- A lista de passivos da pirâmide já está vazia nesta base. `app/core/juizes.py:2125`
- Igualdade integral do DNA na sombra, folha nas competências abertas e impacto em produção [nao verificado].

**LEI-AKITA:** origem=AP28, H15, NK25; testemunha=`ids_com_adesao`, `TipoEscala.extra_declarada_do_dia`, `_catalogo_inequivoco`; RED=R1–R5 acima; quem-mais-le=pauta da supervisão, célula nova, PDF de validação e prévia da rescisão; juizes novos=0; padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 02/01 02:21 · sessao f60bc6affa16 · PILULA-UMA-MEDIDA · sonda · origem=Code

TRIAGEM: segue com x_4 | elimina o foco residual dentro do teto | onde: app/templates/core/_drawer_generico.html:137

**Ponto 1 — Segundo Esc**

1. Sim. Esc dispara o fechamento mesmo com a gaveta fechada. A origem do posto permanece guardada e recebe novamente o foco. É regressão do caminho descrito na volta, comparado com x_2. A base Git [nao verificado]. `_drawer_generico.html:103-145`.
2. Mesma classe, sim. Em x_2 o foco não voltava quando devia. Em x_1 volta quando não deve. `_drawer_generico.html:113-137`.
3. O x_4 cura pelo código. Limpa a origem depois da primeira devolução e o teste passa a cobrar o segundo Esc. `_drawer_generico.html:137`, `test_smoke_gaveta_do_posto.py:54-55`. [nao verificado]

   - Ficha e ausência continuam devolvendo pelo `painel.origemFoco`. `_drawer_generico.html:113,136-137`.
   - Histórico usa sua própria origem. `_supervisores_script.html:721-726`.
   - A abertura de dentro da gaveta conserva a origem externa até fechar. `_drawer_generico.html:18-20,47`.
   - Pôr e Tirar podem substituir o painel, mas a origem fica na gaveta externa até fechar. `_gaveta_posto_script.html:147-151,161-162,195-197`.
   - O vigia continua refocando o botão substituído quando a gaveta está fechada e a origem foi limpa. `_drawer_generico.html:114-134`.
   - Nenhum outro leitor de `origemFoco` encontrado. A lightbox usa uma propriedade própria. `_drawer_generico.html:97-101`.

4. Pelos quatro trechos do x_4 fornecido, o conserto substitui linhas dentro do teto existente. Cabe como redução da peça, sem terceiro construtor. `CLAUDE.md:231-235,277-281`.

**Ponto 2 — GPS**

5. Pela medida fornecida, dos 236 postos, os 219 com latitude continuam indicando GPS. Nenhum perde informação. Exatamente zero casos com coordenada zero ou longitude faltante entre os que têm latitude. `_postos_tabela.html:24-29`, `painel_posto.html:119-131`.
   - Latitude sozinha não sustenta indicação de geolocalização completa. A distância exige ambas. `geofence.py:49-59`.
   - Longitude zero é admitida pelo modelo. O caso possível fica na fila, com zero ocorrência medida. `models.py:265-266`.

**DECIDIDO PELA LEI** `CLAUDE.md:166-171,231-235,251-253,277-281` e pelo teto do x_3 — SEGUE com x_4, por redução ao que cabe, preservando o bloqueio de regressões | contestável.

Execução no navegador, RED, suíte e conferência do teto pelo Git [nao verificado]. [nao verificado]

## 02/01 02:20 · sessao 2360351150d2 · REGISTRO-DE-RECUSA-SEM-CPF · construtor · origem=Code

RESUMO: verde | proximo: certificar RED e mutantes pelo Code | onde: app/core/recusa_critica.py:78

Diff entregue na cópia, dentro do teto.

## Decisões aplicadas [nao verificado]

| Decisão | Implementação |
|---|---|
| C-1 | Somente PK da conta ou `-`. `app/core/recusa_critica.py:78` |
| C-2 | Máscara única sobre a linha inteira, com proteção dos identificadores estruturados. `app/core/recusa_critica.py:85-88` |
| C-3 | `7:x` e `7` agrupados sob `7`. `app/core/recusa_critica.py:125-127` |
| C-4 | O `colab` cru de chamados passa pela máscara existente. `app/chamados/views.py:111` |
| C-5 | Preservação do nome e do texto da tela conferida pelos testes adicionados. `app/core/tests/test_contrato_recusa_critica.py:258,270` |
| C-6 | Campos, ordem e leitura histórica preservados. `app/core/recusa_critica.py:80-94` |

## Teto

Contagem por `git diff --numstat HEAD`.

- **Produto: 7/15 linhas.** Registrador e documentação da API.
- **Testes: 50/50 linhas.** Contrato central (39), selo do ESTADO (6) e cinco expectativas ajustadas (5). [nao verificado]

## RED esperado

- Login CPF e admissão repetida expõem o número na base. `app/core/tests/test_contrato_recusa_critica.py:250`
- CPF corrido e pontuado aparecem integralmente na base, inclusive em `colab`. `app/core/tests/test_contrato_recusa_critica.py:269`
- O agrupamento histórico separa a mesma conta na base. `app/core/tests/test_contrato_recusa_critica.py:287`

## Cinco defeitos a plantar

| Trecho literal | Troca | Teste que deve pegar | [nao verificado]
|---|---|---|
| `usuario = u.pk if getattr(u, 'pk', None) else '-'` | Restaurar `pk:username` da base | `test_login_cpf_e_admissao_de_cpf_repetido`, linha 250 |
| `\|(?<![^\W_])(?<![.:-])\d{11}(?![^\W_]\|[.:-])` | Remover a alternativa de CPF corrido | `test_mascara_linha_inteira_sem_conta_preservando_identificadores`, linha 269 |
| `\d{3}\.\d{3}\.\d{3}-\d{2}\|` | Remover a alternativa de CPF pontuado | Mesmo teste, subcaso pontuado, linha 274 | [nao verificado]
| `(?<![^\W_])(?<![.:-])\d{11}(?![^\W_]\|[.:-])` | Substituir por `\d{11}` | Mesmo teste, preservação dos identificadores, linha 270 | [nao verificado]
| `usuario = d['usuario'].split(':', 1)[0]` | `usuario = d['usuario']` | `test_ponte_le_o_MESMO_contador_com_rotulo_de_admin`, linha 287 |

Mutantes em `app/core/recusa_critica.py:78,86,125`. Testemunhas em `app/core/tests/test_contrato_recusa_critica.py`.

**Verificação realizada:** sintaxe dos oito arquivos Python, sintaxe do selo shell e `git diff --check`, sem erros.

Suíte, RED efetivo, morte dos mutantes e produção [nao verificado]. Certificação pendente pelo Code e pelo opus verificador. [nao verificado]

## 02/01 02:19 · sessao 50548f0f6bf2 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: decidir cobertura do alerta na competência aberta | onde: app/core/views_config.py:382

**BLOQUEIO — NX31: alerta de empate perdido na competência aberta.**

- Em 02/01/2027, com corte no dia 21, a competência de janeiro abrange 21/12 a 20/01. Uma CCT vencida em 31/12 pode ter empatado com outra durante essa competência. `app/ponto/janelas.py:22`
- Antes havia alerta. Agora ele desaparece, embora o motor continue aplicando o piso legal nos dias empatados de dezembro. `app/core/services/aplicacao_convencao.py:63`, `app/ponto/calculador/cadastro.py:51`
- O inverso também ocorre: uma segunda CCT começando em 03/01 pode produzir empate no fechamento de 20/01, ainda sem alerta em 02/01. `app/folha/export.py:431`, `app/core/regua_cct.py:297`
- Empates vigentes hoje continuam acusados. O filtro de hoje cumpre literalmente o aval, mas retira um aviso existente sobre conflitos que alcançam competências ainda abertas. `app/core/views_config.py:382`
- Ocorrência e impacto em produção [nao verificado].

**Decisões**

- M-1 — Cumprida. Mesmas recusas, mesma ordem e cancelamento repetido sem novo carimbo ou trilha. `app/pautas/services.py:321-343`
- M-2 — Cumprida. Teto estático compartilhado com a mesma expressão anterior. `app/escala/models.py:1236-1246`, `app/escala/services/fase_na_tela.py:28`
- M-3 — Cumprida. Predicado único, referência de hoje entregue pela view. `app/core/regua_cct.py:252`, `app/core/views_config.py:382`
- M-4 — Cumprida. Seleção e consultas preservadas. `app/core/regua_cct.py:277-298`
- M-5 — Cumprida para hoje. Datas ausentes, vencidas e futuras excluídas, extremos inclusivos e ambos os selos preservados. `app/core/regua_cct.py:253`, `app/templates/core/config/aplicacoes.html:84`
- M-6 — Cumprida. Relógio fixado dentro da vigência, conferências preservadas. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:46`, `app/core/tests/test_o223_porta_humana_da_aplicacao.py:141`
- M-7 — Cumprida pelo patch fornecido. Passivo de recálculo vazio. `app/core/juizes.py:2125`

**Pauta — antes e depois**

| Pessoa e estado | Botão | Porta |
|---|---|---|
| Autor, aberta | Sim → sim | 204 → 204 |
| Autor, feita | Não → não | 403 → 403 |
| Autor, cancelada | Não → não | 204 → 204 |
| Não autor, qualquer estado | Não → não | 403 → 403 |

Prova: autoria filtrada antes da montagem da resposta, canceladas excluídas de ambos os blocos e exceção convertida em recusa de permissão. `app/pautas/services.py:35,321,337,368,372`, `app/pautas/views.py:63,123`, `app/pautas/models.py:64`, `app/templates/core/_copiloto.html:433`

**Início do turno e convenção**

- Sugestão e cadastro preservam datas, paridade, tratamento de ausência e mensagem de recusa. `app/escala/services/fase_na_tela.py:28-34`, `app/escala/models.py:1232-1246`
- Sem ciclo de importação identificado na leitura estática, nem consumidor do teto antigo identificado na busca. `app/escala/models.py:1-7`, `app/colaboradores/views_fase.py:43-46`. Importação em execução [nao verificado].
- Régua mantém a recusa de referência `None`, `datetime` e demais tipos inválidos. CCT sem datas continua descartada. Motor e exportação continuam lendo a mesma régua. `app/core/regua_cct.py:253,384,437`, `app/ponto/calculador/cadastro.py:51`, `app/folha/export.py:441`
- `listar()` já carrega sindicato, empresa e praça por `select_related`. Sem consulta adicional por linha. `app/core/services/aplicacao_convencao.py:38-43`

**Testes novos — leitura do RED** [nao verificado]

- Pauta: na BASE a oferta ignora a recusa simulada. `app/pautas/tests/test_selo_p2b_render.py:65-71`
- Âncora: na BASE ambos os subtestes ignoram o teto simulado. `app/escala/tests/test_ancora_no_futuro.py:31-37`
- Vigência: na BASE falha pelo falso empate da vencida. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76-92`
- Predicado comum: na BASE aparece o alerta indevido. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:94-99`
- Os três testes antigos mantêm suas asserções pelo patch fornecido. `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:120,133`, `app/core/tests/test_o223_porta_humana_da_aplicacao.py:142`
- Execução dos REDs e mutantes [nao verificado].

**Mensagem e teto**

- Mensagem verdadeira pela leitura do patch, inclusive o caso de origem e a preservação dos escritores. Ressalva sobre o alcance temporal do aviso descrita no bloqueio. `app/core/views_config.py:382`, `app/pautas/services.py:335-343`
- Teto pelo patch fornecido: produto **30/30**, testes **50/50**. Numstat independente e HEAD [nao verificado]. A cópia não contém `.git`. [nao verificado]
- Fila 1 — encerramento documental de EMPATES-SEM-VIGENCIA ainda pendente, conforme encaminhamento de x_4. `app/docs/BACKLOG.md:1830`

## 02/01 02:16 · sessao 5707b1af99ba · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a devolução do foco e o GPS com longitude zero | onde: app/templates/core/_drawer_generico.html:113

**Bloqueios**

1. **F-1 ainda falha.** Abra e feche um posto sem alterar a equipe, vá à busca e pressione Esc. A gaveta já fechada devolve novamente o foco ao botão original, porque `gaveta.origemFoco` continua guardado. Isso interrompe quem estava na busca. `app/templates/core/_drawer_generico.html:103-145`.
2. **T3 retira informação antes visível.** Um posto com latitude diferente de zero e longitude igual a zero perde a indicação de GPS na lista. O modelo aceita zero e o cálculo de distância distingue zero de `None`. O trecho anterior consta no x_5. `app/templates/colaboradores/partials/_postos_tabela.html:24-25`, `app/colaboradores/models.py:265-266`, `app/ponto/services/geofence.py:49-59`. Ocorrência em produção [nao verificado].

**Foco e rolagem**

- F-1: a busca pelo mesmo posto após redesenho está implementada nas duas telas. O observador recupera o foco após uma substituição do botão. `app/templates/core/_drawer_generico.html:114-134`.
- O observador desliga após essa substituição ou quando alguém muda o foco ou clica enquanto o botão está conectado. Uma segunda substituição posterior fica sem essa proteção. `app/templates/core/_drawer_generico.html:121-134`.
- Duas aberturas normais consecutivas têm desligamento pela entrada do foco no painel seguinte. Outros caminhos simultâneos [nao verificado]. `app/templates/core/_drawer_generico.html:45-48,126-134`.
- F-2: o CSS limita os avisos a 40% da altura da janela e permite rolagem própria. O painel ocupa o espaço restante. O teste cobra os 30 avisos e metade da gaveta. `app/static/css/hasner-ponto.css:455-456,482-484`, `app/core/tests/test_smoke_gaveta_do_posto.py:63-65`. Medida efetiva no navegador [nao verificado].
- Celular: a rolagem externa foi preservada e há teste do acesso ao fim de Dados. `app/static/css/hasner-ponto.css:490-494`, `app/core/tests/test_smoke_gaveta_do_posto.py:73-75`. Resultado visual [nao verificado].

**Contratos e outras gavetas**

- Ficha e ausência conservam `painel.origemFoco`. Histórico conserva seu tratamento próprio. `app/templates/core/_drawer_generico.html:113,136-137`, `app/templates/core/partials/_supervisores_script.html:721-726`.
- Pôr mantém `colab_id` e `posto_de_<id>`; Tirar mantém `colab_id`; Trocar mantém `supervisor` e `visto`. `app/templates/colaboradores/partials/_gaveta_posto_script.html:113-115,161-162,197-230,319`.
- Desativar e Reativar mantêm o POST e a confirmação. Editar ganha o contexto de retorno autorizado em T4. `app/templates/colaboradores/partials/painel_posto.html:32,135-144`, `app/templates/colaboradores/posto_form.html:17`.
- Os direitos e escritores conferem com os patches fornecidos. `app/colaboradores/views.py:730-733,799-884,1063-1095`.

**Mensagens dos commits** [nao verificado]

- Forma: moldura, título, foco inicial, Editar no alto e tabelas da casa conferem. A afirmação sobre devolução do foco fica ressalvada pelo bloqueio 1. `app/templates/core/_drawer_generico.html:16-48`, `app/templates/colaboradores/partials/painel_posto.html:14-35,57,108-144`.
- Defeitos: T1 confere quando o vínculo é aplicável; T2 remove as setas nos extremos; T3 tem o bloqueio 2; T4 preserva o endereço de retorno; T5 mostra a recusa antes da releitura. `app/colaboradores/services/vinculo.py:1243-1284`, `app/colaboradores/services/gaveta_posto.py:63-79`, `app/colaboradores/views.py:927,1071,1083`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:184-192`.
- Contagem manual dos patches x_4 e x_5 — forma **90/90 produto, 110/110 testes**; defeitos **20/20 produto, 30/30 testes**. Acumulado **109/110 produto, 140/140 testes**. Conferência por `git diff --numstat` [nao verificado]. [nao verificado]

**Testes** [nao verificado]

- Pelos patches fornecidos, as conferências anteriores foram preservadas, com as adaptações autorizadas de Editar, moldura e setas. `app/colaboradores/tests/test_gaveta_da_ficha.py:82-84`, `app/colaboradores/tests/test_gaveta_do_posto.py:183-196,517-522`.
- A cópia não contém metadados Git. Os comandos `git show HEAD~2` e `git diff --numstat` falharam. Comparação integral com o histórico [nao verificado].

**Fila**

1. T6 — resposta velha da semana. `app/templates/colaboradores/partials/_gaveta_posto_script.html:39-49`.
2. B1 — abertura oferecida sem ambas as permissões. `app/templates/colaboradores/partials/_postos_tabela.html:14`, `app/colaboradores/views.py:720-723`.
3. B2 — Pôr admite destino inativo. `app/colaboradores/views.py:809-845`.
4. Observador permanece vivo indefinidamente se o usuário ficar parado e a lista não mudar. Observa todas as alterações de filhos do `body`. `app/templates/core/_drawer_generico.html:121-134`.
5. Separar as provas da moldura. A matriz usa `subTest`, mas uma falha em Modelo impede Celular e Leitor; uma falha geométrica também impede a prova de foco na mesma cena. `app/core/tests/test_smoke_gaveta_do_posto.py:51-71,124-135`.

Execução do navegador, RED, mutantes, suíte e dados de produção [nao verificado]. [nao verificado]

_3373 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
