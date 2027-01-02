# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 02:28** · publicado em **02/01/2027 02:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 02/01 02:14 · sessao 7f76f425013d · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED na BASE, oito mutantes, guarda, suite e opus final | onde: app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76

**As três curas estão construídas na cópia**, dentro do teto. HEAD confirmado em `892a77c845a8ad0607a58b50505de76b246caa5e`.

## Decisões entregues

| Decisão | Entrega |
|---|---|
| M-1 | Recusa compartilhada, ordem das mensagens e idempotência preservadas. `app/pautas/services.py:321`, `app/pautas/views.py:58` |
| M-2 | Marcação e recusa consultam o mesmo teto estático. `app/escala/models.py:1236`, `app/escala/services/fase_na_tela.py:28` |
| M-3 | Régua e contador consultam `cct_vigente`, com a data entregue pela view. `app/core/regua_cct.py:252`, `app/core/services/aplicacao_convencao.py:63`, `app/core/views_config.py:382` |
| M-4 | Predicado de vigência preservado por extração, sem consulta adicional. `app/core/regua_cct.py:253`, `:285` |
| M-5 | Vigência incompleta, vencida e futura excluídas do empate, com extremos inclusivos. `app/core/regua_cct.py:253` |
| M-6 | Os três testes existentes usam relógio fixado em 02/01/2027. `app/core/tests/test_o223_porta_humana_da_aplicacao.py:141`, `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:46` |
| M-7 | Zero juízes registrados, migrations ou alterações no motor, conforme inventário do diff. |

## RED-CERTO

Quatro testes escritos antes da cura. Motivos esperados do vermelho na BASE. [nao verificado]

| Teste | Falha esperada | [nao verificado]
|---|---|
| `app/pautas/tests/test_selo_p2b_render.py:65` | A oferta ignora a recusa simulada. |
| `app/escala/tests/test_ancora_no_futuro.py:31` | Marcação e recusa ignoram o teto simulado. |
| `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` | A convenção vencida produz falso empate. |
| `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` | A tela acusa empate apesar do predicado simulado. |

Execução dos REDs e da suíte [nao verificado]. [nao verificado]

## Oito defeitos a plantar

Cada troca deve ser aplicada isoladamente. [nao verificado]

| Nº | Local | Trecho literal → mutante | Teste que deve pegar | [nao verificado]
|---|---|---|---|
| 1 | `app/pautas/views.py:58` | `not sv.recusa_cancelamento(p, user)` → `not p.feito_em` | `test_selo_p2b_render.py:65` |
| 2 | `app/pautas/services.py:335` | `if recusa := recusa_cancelamento(pauta, user):` → `if recusa := '':` | `test_selo_p2b_render.py:65` |
| 3 | `app/escala/services/fase_na_tela.py:28` | `EscalaColaborador.teto_da_ancora(hoje, data_inicio)` → `max(hoje, data_inicio) if data_inicio else hoje` | `test_ancora_no_futuro.py:31`, marcação |
| 4 | `app/escala/models.py:1236` | Mesma troca do nº 3 | `test_ancora_no_futuro.py:31`, recusa |
| 5 | `app/core/services/aplicacao_convencao.py:63` | `if not linha.ativo or not regua_cct.cct_vigente(linha.sindicato, hoje):` → `if not linha.ativo:` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` |
| 6 | `app/core/regua_cct.py:254` | `sindicato.cct_vigencia_inicio <= referencia <= sindicato.cct_vigencia_fim` → `sindicato.cct_vigencia_inicio < referencia < sindicato.cct_vigencia_fim` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76` |
| 7 | `app/core/regua_cct.py:285` | `if not cct_vigente(sd, competencia):` → `if not (sd.cct_vigencia_inicio and sd.cct_vigencia_fim and sd.cct_vigencia_inicio <= competencia <= sd.cct_vigencia_fim):` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` |
| 8 | `app/core/views_config.py:382` | `servico.empates(timezone.localdate())` → `servico.empates(timezone.localdate() - datetime.timedelta(days=1))` | `test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:95` |

Mordida efetiva dos mutantes [nao verificado].

## Teto e conferência

Contagem efetiva por `git diff --numstat HEAD`, somente linhas que entram.

| Ficha | Produto | Teste | [nao verificado]
|---|---:|---:|
| PA10 | 9 | 9 |
| NE2 | 8 | 10 |
| NK31 | 13 | 31 |
| **Total** | **30/30** | **50/50** |

- Os 11 arquivos modificados passaram pela leitura AST e `git diff --check`.
- As quatro novas funções de teste têm entre 5 e 17 linhas. [nao verificado]
- A BASE já contém o passivo da pirâmide vazio. `app/core/juizes.py:2125`
- O encerramento documental de EMPATES-SEM-VIGENCIA fica com a sessão, conforme a proibição de editar `app/docs/`.
- Impacto em produção [nao verificado]. O aval fornecido registra zero colaboradores afetados na folha, zero minutos e nenhuma competência (`x_2_aval.txt:3`).

**LEI-AKITA:** origem=app/pautas/views.py:58, app/escala/services/fase_na_tela.py:28, app/core/services/aplicacao_convencao.py:63, testemunha=app/pautas/services.py:328, app/escala/models.py:1208, app/core/regua_cct.py:257, RED=app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:76, quem-mais-le=app/ponto/calculador/cadastro.py:51 e app/folha/export.py:441, juizes novos=0, padrao=Single Source of Truth.

Diff entregue sem commit. Certificação pendente da sessão e do opus final. [nao verificado]

## 02/01 02:12 · sessao 053f95b7e571 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: completar T2 na recusa de conta protegida | onde: app/colaboradores/views.py:1498

**Bloqueio**

1. T2 incompleto. Se a conta for protegida entre a abertura e a gravação, a recusa redireciona para Editar sem conservar `contexto_volta`. A proteção continua correta, mas a origem e os dados digitados se perdem, contrariando E-6. `app/colaboradores/views.py:1498`, `app/colaboradores/views.py:1618`, `app/core/credenciais.py:95`.

**Conferência do produto**

- Gravação: conferi contra `HEAD~2`. Nomes de envio, ordem, atributos, opções dos selects, action, enctype e CSRF preservados. A inclusão do envelope é a mudança autorizada. Os formulários laterais continuam fora do principal. `app/templates/colaboradores/editar.html:25-295`.
- Direito: CPF protegido continua readonly. As condições de exibição dos botões e as permissões das rotas permanecem iguais à BASE. `app/templates/colaboradores/editar.html:51,215,230,285`, `app/colaboradores/views.py:1507,1663,1717,1738,1785,1808,1829,1887`.
- T1: data válida retorna preenchida, vazia retorna vazia, ausente recupera a data cadastrada. Data torta fica no atributo HTML, mas o campo `date` não consegue apresentá-la como data válida. `app/templates/colaboradores/editar.html:80,97`.
- As atribuições das datas e a gravação permanecem iguais à BASE. O aviso da foto aparece quando há arquivo no POST que reexibe a tela. `app/colaboradores/views.py:1588-1589,1610-1626`, `app/templates/colaboradores/editar.html:41`.
- T2: na recusa comum, o envelope é repassado. No sucesso, acompanha o redirecionamento. Voltar passa por `destino_volta`, que valida o endereço. Nenhum novo caminho para site externo encontrado. `app/templates/colaboradores/editar.html:14,27`, `app/colaboradores/views.py:1641-1647`, `app/core/respostas.py:51-95,186`.
- T3: botão e Enter passam pela validação do campo obrigatório antes da confirmação. O Sim chama `submit()` diretamente, evitando uma segunda pergunta. `app/templates/colaboradores/editar.html:219-226`, `app/templates/core/_dialogo.html:237-255`.
- T4: a ajuda conserva o texto inteiro e usa `details/summary`, acessível pelo teclado. `app/templates/colaboradores/editar.html:255`.
- T5: nenhuma colisão de ID encontrada na busca dos templates e scripts. O CPF oculto é corretamente pulado. A matrícula permanece desabilitada. Os três campos laterais ganham nomes acessíveis. `app/templates/colaboradores/editar.html:50-56,221,225,244,300-302`.
- CSS: as regras dos quadros e do Desligar estão presas à tela. `badge-info` também muda Configurações, Feriados, Sindicatos e o histórico de vínculos. O aval permite todos os consumidores da marca. `app/static/css/hasner-ponto.css:502-504,599`, `app/templates/core/config/feriados.html:43`, `app/templates/core/config/sindicatos.html:27`, `app/templates/colaboradores/editar.html:191`.
- Aparência: título, quadros, cores, informações e duas colunas preservam o desenho pedido. `app/templates/colaboradores/editar.html:5-295`. Ausência de rolagem horizontal a 1366 e resultado no celular [nao verificado].

**Fila**

1. T1: faltam provas de data vazia, torta, ausente e de ausência do aviso da foto no GET. `app/colaboradores/tests/test_bug109_form_nao_descarta.py:84`.
2. T2: a prova do navegador verifica a pessoa na lista, mas pode passar mesmo perdendo o filtro de Férias. `app/colaboradores/tests/test_editar_no_modelo.py:31,56`.
3. T3: o teste verifica a pergunta e cancela. Pode passar com o envio após confirmar quebrado. Também não exercita Enter no campo de observação. `app/colaboradores/tests/test_editar_no_modelo.py:34-36`.
4. T5: o teste aceita qualquer `aria-label` não vazio e não verifica IDs repetidos na página inteira. `app/colaboradores/tests/test_editar_no_modelo.py:39-41`.
5. A prova visual não mede rolagem horizontal e força a casca app por substituição de `ExtendsNode.get_parent`. A tela real continua declarando `base.html`. `app/colaboradores/tests/test_editar_no_modelo.py:47-50,92-105`, `app/templates/colaboradores/editar.html:1`.
6. A entrega errou a contagem da aparência em cinco linhas de produto. Os tetos continuam respeitados. `app/templates/colaboradores/editar.html:5`, `app/static/css/hasner-ponto.css:502`.

**Commits e tetos** [nao verificado]

| Commit | Produto | Teste | [nao verificado]
|---|---:|---:|
| Aparência | 79/110 | 110/110 |
| Defeitos | 20/20 | 30/30 |

Contagem conferida pelos dois `git diff --numstat`. Mensagens de aparência sustentadas pela leitura do código. A mensagem dos defeitos precisa ressalvar a recusa protegida. O comportamento anterior das datas no navegador [nao verificado]. `app/core/reexibir.py:44`, `app/colaboradores/views.py:1498`.

Os testes de data, foto, envelope, pergunta, ajuda e rótulos contêm verificações que atingem as respectivas alterações. `app/colaboradores/tests/test_bug109_form_nao_descarta.py:84-98`, `app/colaboradores/tests/test_editar_no_modelo.py:34-41`. A execução do RED, dos mutantes e da suíte [nao verificado].

## 02/01 02:12 · sessao e7c1738c9959 · REGISTRO-DE-RECUSA-SEM-CPF · leitura · origem=Code

RESUMO: defeito de produto, CPF gravado na origem | proximo: corrigir escritor e leitor únicos | onde: app/core/recusa_critica.py:77-91

## ENTRADA-DE-OBRA

1. **É obra.** O próprio sistema grava o login em toda recusa, independentemente do cadastro estar correto. `app/core/recusa_critica.py:78`
2. **Impacto.** Dado fornecido de 02/01/2027: 23 de 91 linhas (25,3%) expõem CPF em `usuario`. Pessoas distintas, dias, rotados e demais campos [nao verificado].
3. **Cabe na saída existente.** Corrigir o registrador atual, mantendo os dois envelopes. `app/core/respostas.py:165,200`
4. **Dependência.** Nenhum juiz de negócio precisa mudar. Sobreposição com obra viva [nao verificado]. `app/core/recusa_critica.py:70-139`
5. **Teto proposto.** 60 linhas de produto, 120 de teste, uma fatia e duas voltas. `CLAUDE.md:277-283` [nao verificado]

**Sonda de leitura**, da raiz da aplicação, usando o leitor existente (`app/core/recusa_critica.py:89-105`). Conta candidatos pelo formato, inclusive nos rotados. A confirmação de que cada candidato é CPF [nao verificado].

```bash
python3 -B - <<'PY'
import sys, re
from collections import Counter
sys.path.insert(0, 'app')
from core.recusa_critica import linhas_do_arquivo, ler_linha, PREFIXO

cpf = re.compile(r'(?<!\d)(?:\d{11}|\d{3}\.\d{3}\.\d{3}-\d{2})(?!\d)')
campos = 'porta usuario colab dia objeto tipo motivo'.split()
c = Counter({k: 0 for k in campos})
for linha in linhas_do_arquivo('app/logs'):
    if PREFIXO not in linha:
        continue
    c['recusas'] += 1
    d = ler_linha(linha)
    if not d:
        c['ilegíveis'] += 1
        continue
    achou = [k for k in campos if cpf.search(d[k])]
    c.update(achou)
    c['linhas_com_candidato'] += bool(achou)
print(dict(c))
PY
```

## Decisões de desenho

**A.** Gravar somente `user.pk`, ou `-` quando ausente. Nenhum consumidor encontrado separa ou utiliza especificamente o sufixo do login. O agrupamento usa a chave inteira. `app/core/recusa_critica.py:78,122-123`, `bin/recusa_estado.py:52-54`
- Normalizar também a chave histórica em `contar`: `7:x` e `7` passam a contar juntos. `app/core/recusa_critica.py:122`
- O robô recebe o contador pronto. `mensageria/nucleo/ferramentas.py:1900-1920`

**B.** Uma máscara central, dentro de `registrar`, aplicada aos campos textuais antes da montagem da linha. `app/core/recusa_critica.py:80-85`
- Cobrir CPF corrido e pontuado no motivo, inclusive texto de exceções. `app/colaboradores/views.py:1439,1494`, `app/folha/porta_export.py:1089-1094`
- Em chamados, omitir o `colab` ainda não validado no 403. `app/chamados/views.py:110-115`
- Preservar PKs, listas de PKs, datas, horários e identificadores estruturados, inclusive o UUID da tentativa de exportação. Sanear valores textuais livres da rota. `app/core/recusa_critica.py:58-67`, `app/folha/porta_export.py:1038-1040,1092-1094`
- Onze dígitos sozinhos são ambíguos. Preservar documentos identificados como PIS, RG ou outros por seu contexto de origem. A distinção perfeita em texto livre sem contexto [nao verificado]. `app/colaboradores/models.py:337-338`

**C.** Manter o nome da gaveta. O teste exige expressamente sua presença. `app/colaboradores/tests/test_gaveta_do_posto.py:278-280`
- Há regra de proteção na exportação de dados pessoais. Proibição geral de nome em registro interno [nao verificado]. `CLAUDE.md:159`

**D.** A rotação ocorre por tamanho, 5 MiB, com três arquivos rotados. Prazo em dias [nao verificado]. `app/config/settings/saas.py:160-166`
- O ESTADO recebe o login histórico, mas passa pela raspagem antes do push. `bin/recusa_estado.py:52-54`, `bin/relato.sh:226-262`, `bin/nome_no_texto.py:192`
- A API devolve `por_usuario` diretamente. O robô pode encaminhar esse contexto à Anthropic. Vazamento externo efetivo [nao verificado]. `app/api/views_mensageria.py:1886-1889`, `mensageria/nucleo/copiloto.py:379,660-663`
- Normalizar o leitor desde já e deixar os arquivos antigos expirarem pela rotação. `app/core/recusa_critica.py:122`, `app/config/settings/saas.py:162-165`

**E. Testes e selos encontrados na cópia** [nao verificado]

| Arquivo:linha | Troca |
|---|---|
| `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1558` | PK seguido de espaço |
| `app/ponto/tests/test_aviso_abono_portas_f2.py:162` | Somente PK |
| `app/folha/tests/test_porta_sem_beco.py:117` | Somente PK |
| `app/folha/tests/test_he_retem_so_o_colab.py:327` | Somente PK |
| `app/colaboradores/tests/test_gaveta_do_posto.py:278` | Trocar `:` por espaço |
| `app/core/tests/test_contrato_recusa_critica.py:222` | Igualdade direta do PK |
| `app/core/tests/test_contrato_recusa_critica.py:256-273` | Manter entrada antiga e cobrar agrupamento por PK |
| `bin/tests/test_recusa_estado.sh:100-115,201-210` | Exercitar formatos antigo e novo juntos |
| `bin/tests/test_recusa_estado.sh:147-152,228-232` | Chaves e frase publicada somente com PK |

Preservar o selo estrutural dos envelopes e o hash do medidor. `app/core/tests/test_contrato_recusa_critica.py:121-139`, `bin/tests/test_recusa_estado.sh:73-85`

**F. Mão única.** O diff necessariamente toca testes nas pastas `ponto` e `folha`. `bin/mao_unica.py:25-29,233-244`

## Brief do construtor

- **ARQUIVOS:** `app/core/recusa_critica.py:70-123`, `app/chamados/views.py:111`, `app/api/views_mensageria.py:1875` e testes acima.
- **leitores:** `app/core/recusa_critica.py:89-139`, `bin/recusa_estado.py:44-77`, `app/api/views_mensageria.py:1886`, `mensageria/nucleo/ferramentas.py:1907`.
- **escritores:** `app/core/recusa_critica.py:85`, `app/core/respostas.py:165,200`, `app/chamados/views.py:111`, `app/colaboradores/views.py:794`, `app/folha/porta_export.py:1091`.
- **decisoes:** escritor único, saneamento central por campo e agrupamento histórico por PK. Zero juiz novo. `app/core/recusa_critica.py:9-23,70-123`
- **RED:** CPF nos formatos corrido e pontuado, admissão duplicada, POST cru negado, PK antigo e novo no mesmo dia, preservação de documentos e UUID, usuário ausente. `app/core/tests/test_contrato_recusa_critica.py:203-273`, `app/chamados/tests/test_ui2_abrir_para_colaborador.py:102`
- **Defeitos a plantar:** restaurar login, retirar máscara de um campo, mascarar documento estruturado, publicar sufixo histórico, separar a mesma conta em dois grupos. `app/core/recusa_critica.py:78-85,122`
- **Teto:** 60 linhas de produto, 120 de teste, duas voltas. `CLAUDE.md:277-283` [nao verificado]

A cópia ainda contém o escritor anterior ao x_2, e a regularização negada ainda retorna 403 direto. `app/core/recusa_critica.py:78`, `app/colaboradores/views.py:3324-3325`. Execução dos testes e produção após a cura [nao verificado].

## 02/01 02:09 · sessao 128f87166579 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: garantir recusa sem escrita na resposta HTMX | onde: app/ferias/views.py:871

### 1. L-3 — exclusão

- Nos quatro estados oficiais, a decisão permanece igual. Estado vazio ou qualquer outro texto não cancelado passa a impedir a exclusão. O campo aceita textos sem restrição de escolhas no banco definido pelas migrations. `app/ferias/models.py:247-248,321`, `app/ferias/migrations/0001_initial.py:68`.
- A contagem da mensagem corresponde ao predicado da recusa. Período vazio ou somente com cancelados continua excluível. `app/ferias/services.py:892-898`.
- Quantos períodos reais mudam de resposta [nao verificado].

### 2. L-5 — todos os chamadores produtivos

Legenda: G = aceita a gravação, R = recusa. Antes → depois, sem corrida e satisfeitas as demais condições.

| Porta | Agendado | Em gozo | Concluída | Concluída antiga | Cancelado |
|---|---|---|---|---|---|
| Corrigir concluída (`app/ferias/views.py:433-446`) | R→R | R→R | G→G | G→G | R→R |
| Simulação DP (`app/ferias/management/commands/listar_ferias_dp.py:98-116`) | G→G | G→G | G→G | G→G | R→R |
| Admin individual (`app/ferias/views.py:385-392`) | G→G | G→G | R→R | R→R | R→R |
| Lote (`app/ferias/views.py:581,610-614`) | G→G | G→G | R→R | R→R | R→R |

- O robô consulta férias, sem chamar o escritor. `app/api/views_mensageria.py:919-922`, `mensageria/nucleo/core_client.py:168-176`.
- A simulação desfaz integralmente suas gravações. Nenhuma correção legítima perde acesso fora da corrida nos estados examinados. `app/ferias/services.py:695-710`, `app/ferias/management/commands/listar_ferias_dp.py:109-116`.

### 3. Relógio

- `pode_corrigir_concluida` usa exclusivamente o estado gravado, sem consultar data. Vale igualmente para tela, porta e comando. O teste congela 02/01/2027, mas a data é indiferente ao predicado. `app/ferias/models.py:353-357`, `app/templates/ferias/_secao_colab.html:163`, `app/ferias/test_hj090_um_juiz.py:429`.
- Sem mudança de estado, direito ou justificativa insuficiente, não há divergência causada pelo relógio. `app/ferias/views.py:430-446`.

### 4. Bloqueio — recusa ainda pode gravar

- O escritor recusa antes de devolver saldo, alterar agendamento ou rejeitar ausências. A transação impede devolução parcial. `app/ferias/services.py:691-710`.
- **O POST recusado em HTMX ainda sincroniza todos os períodos do colaborador ao montar a resposta.** Um período adquirido, com saldo e limite vencido em 31/12, pode ser gravado como vencido em 02/01 durante essa resposta. Também existe recálculo de dias de direito. A exigência de recusar sem gravar nada fica incompleta. `app/ferias/views.py:425-429,450-453,836,871`, `app/ferias/services.py:385-399`, `app/ferias/models.py:99-106`.
- O teste novo mantém o período válido até dezembro de 2027 e não confere seu estado gravado. Esse caso escapa. `app/ferias/test_hj090_um_juiz.py:74-76,419,435`.

### 5. Testes [nao verificado]

- Pelo patch fornecido, as conferências anteriores da lista, PDF, direito, calendário, quantidade de consultas e simulação foram preservadas. `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-89`, `app/ferias/test_hj090_volta7.py:310-334`, `app/ferias/test_hj090_um_juiz.py:82-92`.
- Sem a cura L-3, o teste falha pela exclusão indevida do período com estado vazio. Sem L-5, falha pela alteração do agendamento remarcado. Os testes têm condições para detectar esses defeitos. `app/ferias/test_hj090_um_juiz.py:407-410,423-438`. Execução [nao verificado].

### 6. Mensagem x_5 e fila

1. Lista, PDF e corte em 300 conferem, assim como o caso de origem. Porém, a situação impressa ainda pode dizer Vencido. `app/ferias/views.py:76-79`, `app/relatorios/services.py:323-325,342-355`, `app/templates/ferias/_tabela_ferias.html:29`.
2. Agendar e Cancelar consultam os juízes dos botões. A afirmação de que consultam exatamente o juiz das portas é imprecisa. `app/ferias/services.py:584-587,669`, `app/ferias/models.py:235-236,342-343`. Corrigir a mensagem.
3. Os quatro controles respeitam o direito. O acesso ao saldo está preservado. O aviso Vencendo ainda consulta o relógio da parede. `app/ferias/views.py:119-123`, `app/templates/ferias/saldo.html:10,28,46,70,88`, `app/ferias/models.py:230-232`.
4. Os testes simulam a mudança antes da trava, sem duas conexões concorrentes. Permanecem as lacunas de cobertura da leitura anterior. `app/ferias/test_hj090_um_juiz.py:396-439`.
5. A cópia não contém metadados Git. `git show` e `git diff --numstat` falharam. Comparação direta com a base e tetos de produto 32/40 e testes 90/90 informados em x_6 [nao verificado]. [nao verificado]

A mensagem sobre as duas portas sob trava confere no escritor. A promessa de que nada é alterado precisa da correção do bloqueio acima. `app/ferias/services.py:696-700,892-895`, `app/ferias/views.py:871`.

## 02/01 02:07 · sessao d30c42b81be3 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e opus conferir | onde: app/templates/core/_drawer_generico.html:114

### Decisões

- **F-1.** O foco acompanha o posto pela marca `data-posto`, inclusive após redesenhos posteriores ao fechamento. Ficha e ausência conservam sua regra. `app/templates/core/_drawer_generico.html:18,114-137`.
- **F-2.** Os avisos têm rolagem própria e altura limitada a 40% da janela no computador. O teste cobra metade da gaveta disponível para o painel. A rolagem externa do celular permanece. `app/static/css/hasner-ponto.css:482-493`, `app/core/tests/test_smoke_gaveta_do_posto.py:64-65`.
- **F-3.** Contratos, textos e gravações preservados. `app/colaboradores/views.py:737-741,853`.

### Tetos

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 109 | 110 |
| Testes | 140 | 140 | [nao verificado]

Contagem pelo `git diff --numstat` contra `4c8034c50d54daa982c3244e82ba6e58350415f7`.

Os testes anteriores foram consolidados preservando suas conferências. A cena compartilhada passou a usar 02/01/2027, e o teste geométrico usa 30 avisos produzidos pelo POST com o texto da escala controlado por mock. `app/core/tests/test_smoke_gaveta_do_posto.py:92,121-135`.

### Quatro mutantes a plantar

| Local | Trecho literal | Troca | Teste que deve falhar | [nao verificado]
|---|---|---|---|
| `_drawer_generico.html:117` | `var botao = document.querySelector(seletor);` | `var botao = origem;` | `test_moldura_nas_duas_portas_e_cascas`, Gestão de campo, linha 69 |
| `_drawer_generico.html:134` | `vigia.observe(document.body, {childList:true, subtree:true});` | `vigia.disconnect();` | Mesmo teste, Postos, linha 69 | [nao verificado]
| `hasner-ponto.css:483` | `max-height: 40vh;` | `max-height: none;` | `test_trinta_avisos_deixam_metade_da_gaveta_para_o_posto`, linha 64 |
| `hasner-ponto.css:483` | `overflow-y: auto;` | `overflow-y: hidden;` | Mesmo teste, linha 65 | [nao verificado]

Diff entregue sem commit. Sintaxe Python e JavaScript conferida, e `git diff --check` sem ocorrências. [nao verificado]

Execução do RED, mutantes, navegador e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

**LEI-AKITA:** origem=`_drawer_generico.html:114` e `hasner-ponto.css:482`, testemunha=`data-posto`, RED=`test_smoke_gaveta_do_posto.py:64,69`, quem-mais-le=Postos e Gestão de campo, juízes novos=0, padrão=Single Source of Truth.

## 02/01 02:02 · sessao 077273a711d7 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: fechar CPF no motivo e corrigir os quatro testes restantes | onde: app/colaboradores/views.py:1439

## 1. Registro da recusa

- **VERDE** — O bloqueio original do campo `usuario` fechou. O registrador usa somente `user.pk`. A recusa da regularização leva motivo fixo, identificador numérico do colaborador e identificadores da rota. (`app/core/recusa_critica.py:77-85`, `app/colaboradores/views.py:3323-3325`, `app/colaboradores/urls.py:97`)
- **BLOQUEIA 1 — Dados pessoais em outros campos.**
  - Na admissão, uma recusa contém explicitamente o CPF integral no `motivo`. O envelope encaminha essa mensagem ao registrador. (`app/colaboradores/views.py:1438-1439`, `app/core/respostas.py:200-201`)
  - Na gaveta do posto, o `motivo` contém o nome do colaborador. O próprio teste exige sua presença. (`app/colaboradores/views.py:787-795`, `app/colaboradores/tests/test_gaveta_do_posto.py:278-280`)
  - Em chamados, `colab` recebe diretamente o valor do POST antes da validação numérica. Pode carregar CPF ou login. (`app/chamados/views.py:110-116`)
  - Na porta do export, o ator é gravado pelo PK, mas o motivo admite texto de exceções sem saneamento. (`app/folha/porta_export.py:1089-1094`, `1114-1116`, `1312-1319`)
  - `porta` e `objeto` admitem caminho e argumentos da rota sem saneamento de dados pessoais. Exposição efetiva por esses campos [nao verificado]. (`app/core/recusa_critica.py:58-67`)

## 2. Leitores

- **VERDE** — `ler_linha` aceita tanto `usuario=7:x` quanto `usuario=7` e `usuario=-`. Conta sem PK sai como `-`. (`app/core/recusa_critica.py:47-55`, `77-91`)
- **VERDE** — `contar`, `resolver_dia_recusado` e `porta_export_falhou_hoje` conservam a contagem total e o filtro por porta. (`app/core/recusa_critica.py:108-139`)
- **VERDE** — Os consumidores continuam utilizando o leitor central. (`bin/recusa_estado.py:44-54`, `69-77`, `bin/gerar_estado.py:245-254`, `app/api/views_mensageria.py:1886-1889`)
- **FILA 1 — Histórico.** A mesma conta aparecerá em dois agrupamentos quando coexistirem `7:x` e `7`. O login antigo também continua sendo publicado pelo ESTADO e pela API do Resolver dia. A documentação da API ainda descreve `id:username`. (`app/core/recusa_critica.py:122-123`, `bin/recusa_estado.py:52-54`, `app/api/views_mensageria.py:1875-1889`)

## 3. Testes e selos [nao verificado]

**BLOQUEIA 2 — Quatro testes ainda exigem `pk:username`.** São incompatíveis com o novo escritor. [nao verificado]

| Arquivo | Linha |
|---|---:|
| `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py` | 1558 |
| `app/ponto/tests/test_aviso_abono_portas_f2.py` | 162 |
| `app/folha/tests/test_porta_sem_beco.py` | 117 |
| `app/folha/tests/test_he_retem_so_o_colab.py` | 327 |

- **VERDE** — Os dois testes indicados em x_2 foram corrigidos. (`app/core/tests/test_contrato_recusa_critica.py:222`, `app/colaboradores/tests/test_gaveta_do_posto.py:278`)
- **VERDE** — O selo estrutural continua exigindo o registrador único. As linhas antigas sintéticas do teste shell continuam legíveis. (`app/core/tests/test_contrato_recusa_critica.py:121-139`, `bin/tests/test_recusa_estado.sh:100-115`, `228-232`)
- **FILA 2** — Acrescentar cobertura do formato novo ao teste shell e cobrar explicitamente o registro sem CPF no teste de regularização negada. (`bin/tests/test_recusa_estado.sh:100-115`, `app/chamados/tests/test_regularizacao_criar_view.py:51-57`)

## 4. Mensagem x_3, frase a frase

| Afirmação | Veredito |
|---|---|
| Abre na página da casa | **VERDE** — `app/templates/colaboradores/regularizar.html:1-8` |
| Volta à origem com filtros | **VERDE** — `app/core/respostas.py:80-116`, `app/chamados/tests/test_regularizacao_criar_view.py:65-79` |
| Exibe nome e dias registrados | **VERDE** — `app/colaboradores/views.py:3350-3352` |
| Sem origem, volta ao Início | **VERDE** — `app/colaboradores/views.py:3351`, `app/core/urls.py:21` |
| Preserva a observação, inclusive a linha em branco inicial | **VERDE** — `app/colaboradores/views.py:3348-3349`, `app/templates/colaboradores/partials/_form_regularizar.html:12-13` |
| Dia ou hora inválida recebe mensagem de recusa | **VERDE** — `app/colaboradores/views.py:3334-3344` |
| Endereço, permissão e gravação | **VERDE** quanto ao funcionamento atual. Identidade com a versão anterior [nao verificado]. `app/colaboradores/urls.py:97`, `app/colaboradores/views.py:3323-3346` |
| Sem permissão, continua barrado e deixa registro | **VERDE** — `app/colaboradores/views.py:3323-3325` |
| Registro único guarda somente o número da conta | **VERDE** para `usuario`. A ausência de CPF nos demais campos permanece no bloqueio 1. `app/core/recusa_critica.py:78-85` |

- **FILA 3** — As recusas de validação continuam saindo por `render` direto, sem registro crítico. (`app/colaboradores/views.py:3334-3349`)
- **FILA 4** — A expressão «tudo que digitou» é absoluta demais. Os campos de dia e hora passam por `strip()`, e a categoria inválida não possui opção correspondente no formulário. (`app/colaboradores/views.py:3330-3333`, `app/templates/colaboradores/partials/_form_regularizar.html:7-9`)

Os dois serviços publicam o endereço esperado, e a gaveta reutiliza o formulário. (`app/escala/services/cadastro_realidade.py:22`, `app/ponto/services/diagnostico_escala.py:43`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:24`)

**Produção e execução da suíte após a cura:** [nao verificado]. Verificação exclusivamente por leitura. Nenhum arquivo alterado. [nao verificado]

## 02/01 01:59 · sessao d43024ffbefa · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: r_cal2 | onde: app/templates/colaboradores/calendario_partial.html:42

Os dois bloqueios da leitura anterior estão fechados pelo código. A execução dos RED e da prova de defeitos plantados permanece [nao verificado].

## 1. Decisões da volta

| Decisão | Aval | Evidência |
|---|---|---|
| V-1 | Cumprida | Seis botões, sem `href`, com destinos, textos, ordem e modo aceso preservados. `app/templates/colaboradores/calendario_partial.html:41–64` |
| V-2 | Cumprida | Os seis têm `type="button"`. Mesmo dentro de formulário, não disparam submissão. |
| V-3 | Cumprida | Datas, quantidade de dias, batida, status e resumo têm valores esperados explícitos. `app/colaboradores/tests/test_cal_competencia_nucleo.py:110–119` |
| V-4 | Cumprida | Ambos os textos das setas são conferidos nos quatro modos. `app/colaboradores/tests/test_smoke_calendario_periodo.py:67–79` |
| V-5 | Cumprida | As conferências anteriores foram preservadas, com a substituição expressamente pedida em V-3. `app/colaboradores/tests/test_ui_cal_competencia.py:85–175` |
| V-6 | Cumprida | Espera pela borda direita da gaveta conforme a expressão pedida. `app/colaboradores/tests/test_smoke_calendario_periodo.py:38` |

## 2. Os seis controles

- Os textos continuam disponíveis como nomes acessíveis dos botões. Tab e Enter têm teste com gestos reais. Leitura efetiva por leitor de tela [nao verificado]. `app/templates/colaboradores/calendario_partial.html:42–64`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:22–34`.
- Clique do meio não tem mais destino de hiperlink. Ctrl também não dispõe de `href` para abrir outra aba. `app/templates/colaboradores/calendario_partial.html:42–64`.
- O endereço da página conserva o comportamento anterior de navegação HTMX com substituição local. `app/templates/colaboradores/calendario_partial.html:44–64`.
- Os seletores dependentes de `a[hx-get]` foram ajustados na prova da gaveta e na Folha. A classe CSS continua atendendo aos controles. `app/colaboradores/tests/test_calendario_na_gaveta.py:98`, `app/folha/tests/test_smoke_gestao_folha.py:761`, `app/static/css/hasner-ponto.css:352–392`.

## 3. Números e bordas

A prova de V-3 agora tem referência independente do resultado do serviço.

| Modo | Janela | Dias | Abertos | Sem dados |
|---|---|---:|---:|---:|
| Mês | 01–30/09/2026 | 30 | 1 | 29 |
| Competência | 21/08–20/09/2026 | 31 | 1 | 30 |

A entrada isolada de 08/09 permanece aberta porque não há escala que determine sua expiração. Os demais contadores esperados são zero. A regra anterior foi preservada pelo diff. `app/colaboradores/tests/test_cal_competencia_nucleo.py:110–119`, `app/ponto/turnos.py:2100–2130`, `app/ponto/status_dia.py:290–339`, `app/colaboradores/services/calendario.py:1106–1125`.

- **Corte 26** — competência de setembro continua de 26/08 a 25/09, com teste preexistente preservado. `app/ponto/janelas.py:23–36,66–69`, `app/colaboradores/tests/test_cal_competencia_nucleo.py:63–69`.
- **Fevereiro** — segunda quinzena termina em 28 ou 29, conforme o ano. Março termina em 31. `app/colaboradores/services/calendario.py:442–448`.
- **Virada de ano e semana entre meses** — as setas usam as pontas da quinzena e deslocamentos semanais de sete dias. `app/colaboradores/services/calendario.py:1053–1064`.
- **Datas livres** — conservam a janela solicitada e as setas mensais anteriores. `app/colaboradores/services/calendario.py:449–463,1053–1055`.

## 4. Grade e celular

O arquivo `_calendario_grade.html` tem o mesmo hash de conteúdo da BASE `19fbde4036`. O diff preserva integralmente a montagem dos dias e os contadores. `app/templates/colaboradores/partials/_calendario_grade.html:1`, `app/colaboradores/services/calendario.py:466–1041,1106–1125`.

No celular, os controles mantêm a medida da casa e permitem quebra de linha. A volta não introduziu alteração na geometria da grade. A prova de navegador cobre 1366 e 1920 pixels de largura. Ausência de recorte em celular real [nao verificado]. `app/templates/colaboradores/calendario_partial.html:40–52`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:114`.

## 5. Os cinco defeitos da caça

| Cura | Testemunha preservada |
|---|---|
| Volta para a quinzena correta | `app/colaboradores/services/calendario.py:1164`, `app/colaboradores/tests/test_volta_calendario_chamado.py:138–143` |
| Erro da gaveta e nova tentativa | `app/templates/core/_drawer_generico.html:194–203`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:39–48,118–119` |
| Nome da aba Espelho | `app/templates/colaboradores/partials/painel_colaborador.html:56` |
| Título Espelho na Resolver | `app/templates/chamados/partials/_resolver_pessoa.html:229` |
| Barra de lote somente com dia selecionável | `app/colaboradores/services/calendario.py:1163`, `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_calendario_grade.html:161–163` |

## 6. Testes e contratos [nao verificado]

- A prova do botão do meio verifica o gesto `auxclick`, a conservação do título e a ausência de pedido de Quinzena. `app/colaboradores/tests/test_smoke_calendario_periodo.py:54–58,110–111`.
- A prova das setas reúne as mesmas comparações antes feitas separadamente. Nenhum destino esperado desapareceu. `app/colaboradores/tests/test_cal_competencia_nucleo.py:88–96`.
- O selo das duas cascas inspeciona atributos `hx-target`, independentemente da etiqueta HTML. Continua aplicável aos botões. `app/chamados/tests/test_e3_r3_c14_sem_banco.py:36–103`.
- Os selos da legenda, da barra de lote e do envelope de retorno conservam suas testemunhas. `app/core/tests/test_selo_espelho_sinais.py:98–110`, `app/ponto/tests/test_veredito_view.py:265–269`, `app/core/tests/test_selo_volta_ao_contexto.py:632–637`.
- Em `app/folha/tests/`, a única alteração é o seletor na linha 761, confirmado pelo diff.

Na busca em `core/tests`, `chamados/tests`, `ponto/tests`, `folha/tests` e `bin/tests`, não encontrei contrato incompatível com a troca. Resultado da suíte [nao verificado]. [nao verificado]

## 7. Fila

1. Dia inválido ou ausente na Semana ainda pode deslocar a referência para hoje. Comportamento herdado. `app/colaboradores/services/calendario.py:426–432`.
2. Navegação além dos anos 2000–2100 ainda recai no ano atual. Comportamento herdado. `app/core/sanitiza.py:31–35`.
3. O estado aceso continua comunicado por classe visual, e os controles substituídos por `outerHTML` não têm restauração explícita de foco. O teste procura o próximo controle com Tab, até 220 vezes. Limitação anterior à volta. `app/templates/colaboradores/calendario_partial.html:42–64`, `app/colaboradores/tests/test_smoke_calendario_periodo.py:24–26`.

## 8. Mensagem e tetos

As afirmações funcionais de x_5 conferem pelo código, inclusive o caso de origem, a navegação dos quatro modos, a uniformização da legenda e as cinco curas. `app/colaboradores/services/calendario.py:1044–1164`, `app/templates/colaboradores/calendario_partial.html:40–73`, `app/templates/colaboradores/partials/_calendario_legenda.html:7,26,28`.

**Tetos conferidos pelo diff e pelos hashes dos arquivos da cópia:**

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 71 | 120 |
| Testes | 180 | 180 | [nao verificado]

A exportação de leitura não contém `.git`. Os hashes de conteúdo coincidem com x_3 e com o diff da worktree indicada em x_1. A existência de um único commit na exportação permanece [nao verificado]. [nao verificado]

Nenhuma suíte executada, nenhum arquivo alterado. Próximo passo é a prova `r_cal2`. [nao verificado]

## 02/01 01:58 · sessao 247c2adb547b · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, quatro mutantes e verificação opus | onde: app/ferias/services.py:697

### Decisões entregues

- **L-3:** `vivo.pode_excluir` consultado após a trava. Estado vazio impede exclusão. A contagem serve à mensagem, cujo texto foi preservado. `app/ferias/services.py:892-898`.
- **L-5:** o agendamento travado responde a `pode_corrigir_concluida` antes de qualquer devolução de saldo. A view apresenta a frase exigida e preserva a mensagem de já cancelado. `app/ferias/services.py:696-701`, `app/ferias/views.py:450-453`.
- **L-7:** zero alterações em `app/ferias/models.py`. Zero juízes novos.
- **L-10:** cenas compartilhadas, com as conferências preservadas conforme o mapa abaixo.

### Tetos

Conferidos por `git diff --numstat 2c78f38b0f36a17784d940f1885f9a79bc93f87d`.

| Categoria | Primeira volta | Total | Teto |
|---|---:|---:|---:|
| Produto | 18 | 32 | 40 |
| Testes | 90 | 90 | 90 | [nao verificado]

### Conferências transferidas

Linhas anteriores referem-se à BASE.

| Arquivo | Linhas anteriores | Destino atual |
|---|---:|---|
| `test_ferias_em_gozo_pelo_juiz.py` | 76, 80, 83–85, 92–95 | 76–86. Cena única, mesmos candidatos e congelamento. |
| Mesmo arquivo | 89–90, 96 | 87. Lista, KPI e total do PDF na mesma asserção. |
| Mesmo arquivo | 97–98 | 88–89. Conferência dos nomes no PDF. |
| `test_hj090_volta7.py` | 311–320 | 310–320, 324, 327–328. Cenário, relógio, autenticação e captura de consultas. |
| Mesmo arquivo | 321–327 | 321–323, 329–334. Presença na véspera, ausência no início e igualdade das consultas. |
| Mesmo arquivo | 11, 329–342 | 310–323. Titular, DP, subtestes, presença e ausência dos controles. |
| Mesmo arquivo | 344–351 | 325–332. Conteúdo do saldo com e sem período, dias e agendamento. |
| `test_hj090_um_juiz.py` | 86, 90–91 | 87, 91. Estado, observação, saldo e ausências após a simulação. |

A redução líquida dos testes da lista/PDF e do saldo liberou 26 linhas, utilizadas em `test_hj090_um_juiz.py`. [nao verificado]

### Quatro defeitos a plantar

| Onde | Trecho literal atual | Troca | Teste que deve falhar | [nao verificado]
|---|---|---|---|
| `services.py:893-894` | `if not vivo.pode_excluir:` seguido da contagem por `exclude(status='cancelado')` | Restaurar a contagem `filter(status__in=['agendado', 'em_gozo', 'concluido'])` seguida de `if ativos:` | `test_hj090_um_juiz.py:396`, pela exclusão indevida do ciclo com estado vazio. |
| `services.py:697-700` | Bloco `if permitir_concluido and not vivo.pode_corrigir_concluida:` até `raise erro` | Apagar o bloco | `test_hj090_um_juiz.py:418`, pela alteração indevida do agendamento remarcado. |
| `services.py:697` | `not vivo.pode_corrigir_concluida` | `not ag.pode_corrigir_concluida` | `test_hj090_um_juiz.py:418`, pela decisão sobre a foto anterior à trava. |
| `views.py:453` | `return _resp(str(_rec), 'erro')` | `return _resp('Este agendamento ja estava cancelado: o saldo nao foi alterado.', 'erro')` | `test_hj090_um_juiz.py:418`, pela mensagem incorreta. |

**Caso de origem:** o teste de `app/ferias/test_hj090_um_juiz.py:418` cobre 02/01/2027, HTMX e POST comum, saldo, datas, 14 ausências e trilha preservados.

Execução dos RED, mutantes e suíte: **[nao verificado]**, conforme o rito solicitado. Sintaxe dos cinco arquivos alterados e `git diff --check` conferidos. Diff entregue na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/ferias/services.py, testemunha=PeriodoAquisitivo.pode_excluir e AgendamentoFerias.pode_corrigir_concluida, RED=app/ferias/test_hj090_um_juiz.py, quem-mais-le=tela e simulação do DP, juizes novos=0, padrao=Single Source of Truth

## 02/01 01:54 · sessao 9f409550f7e4 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: sanar o registro de CPF | onde: app/core/recusa_critica.py:78

1. **VERDE — Placar.** A variável local foi renomeada nos dois usos. A chave JSON continua `lido_em`, como espera o JavaScript. A cura elimina o falso positivo do contrato P13. (`app/chamados/views.py:1031-1042`, `app/templates/chamados/painel_gestao.html:290-292`, `app/pautas/tests/test_contract_um_escritor.py:24-31`)

2. **VERDE — Relógio.** `SupervisorLavradoTest` agora toma emprestados os dois métodos, equilibrando o início e o fim do congelamento. O outro empréstimo de classe congelada localizado também está pareado. (`app/chamados/tests/test_supervisor_grudado.py:148-152`, `app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:27`)

   A confirmação de todos os arquivos alterados pelo comboio ficou pendente porque a cópia não contém `.git`. [nao verificado]

3. **VERDE — Cartão da Central.** O teste conserva a igualdade exata do endereço, incluindo a volta, e acrescenta recorte e supervisor. Mantém as verificações de destaque, aviso e rolagem. Nenhuma cobrança anterior foi afrouxada. (`app/folha/tests/test_os6_botao_do_dia_c6.py:238-256`, `app/templates/chamados/painel_gestao.html:505-507`)

4. **BLOQUEIA — Registro da recusa.** O registrador grava `user.pk:username`. O cadastro de colaboradores usa o CPF como `username`, portanto a nova chamada pode gravar o CPF integral de quem foi barrado. O código da casa estabelece o uso de ID para evitar essa exposição. (`app/core/recusa_critica.py:78-84`, `app/colaboradores/views.py:1432-1443`, `app/core/middleware.py:132-133`)

   - **Verde:** preserva a resposta 403 e seu texto. (`app/colaboradores/views.py:3323-3325`)
   - **Fila:** itens ausentes, data ou hora inválida e categoria inválida continuam saindo pelo `render` direto, sem registro de recusa crítica. (`app/colaboradores/views.py:3334-3349`)

5. **VERDE — Cerca.** Os dois modelos são importados dentro da função que os utiliza. A direção exigida pelo A16 foi restaurada. Não encontrei consumidor externo dos nomes removidos nem ciclo de importação criado pela cura. (`app/ponto/services/geofence.py:13-19`, `app/ponto/services/geofence.py:434-454`, `app/core/tests/test_contract_direcao_a16.py:123-136`)

6. **FILA — Brecha no selo do relógio.** O selo examina chamadas `ast.Call`, mas o empréstimo que causou o vazamento é uma atribuição. Assim, o selo sequer detectaria a versão defeituosa anterior. Convém fazê-lo cobrar também empréstimos por atribuição. (`app/core/tests/test_selo_freeze_setup_nao_emprestado.py:74-94`, `app/chamados/tests/test_supervisor_grudado.py:152`)

**Verificação final:** a suíte inteira após as cinco curas permanece [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 02/01 01:54 · sessao 534a35222622 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: verde | proximo: construir o lote 4, na vez do aval | onde: app/chamados/juizes.py:1940

O C17 pode ser aposentado. Seu único chamador de produção é o instrumento `diff_e3_sombra`. Os leitores de negócio já consultam a tarefa do dia. A retirada autorizada é compatível com a L-111. `app/chamados/management/commands/diff_e3_sombra.py:144`; `app/docs/LEIS.md:139`.

Conferi também a retirada das ligações da pirâmide, simulada exclusivamente em memória. O saldo de arestas ficou zerado. O defeito plantado no juiz substituto foi detectado. `app/core/management/commands/gerar_diagrama.py:1048`.

Os dois anexos foram lidos pelo texto fornecido. Eles estão ausentes da cópia em disco. A identificação do hash pelo Git ficou [nao verificado].

## 1. Onde estão as duas respostas

| Lugar | Situação |
|---|---|
| `app/chamados/juizes.py:1940` | C17, porta antiga. Aposentar o corpo inteiro. |
| `app/chamados/services/tarefa_do_dia.py:826` | Conta vigente da porta, do dono e dos verbos. |
| `app/chamados/services/tarefa_do_dia.py:1238` | Projeção pública `porta_da_tarefa`. Fica. |
| `app/core/juizes.py:313` | Registro da autoridade antiga. Sai. |
| `app/core/juizes.py:315` | Registro da autoridade vigente, `tarefa_do_dia`. Fica. |
| `app/chamados/management/commands/diff_e3_sombra.py:144` | Único chamador da porta antiga. Sai o arquivo inteiro. |
| `app/config/crons.py:917` | Registro do instrumento de uma vez. Sai pela sessão. |

### Casos em que as respostas divergem

Estas são diferenças entre os dois juízes existentes na cópia, anteriores à aposentadoria.

| Caso | C17 | Resposta certa da tarefa |
|---|---|---|
| Chamado A na fila e pergunta pendente sob B | `porta_fila`, fila A, fio colab | `porta_app`, fila vazia, verbos de A e B, fio colab. `app/chamados/tests/test_e3_portas_tarefa.py:56` |
| Pergunta pendente no aplicativo, com âncora fora da fila | Pode ficar sem porta | `porta_app`, colab. L-129 e LU-07. `app/docs/LEIS.md:151`; `app/chamados/services/tarefa_do_dia.py:864` |
| Pergunta respondida sob âncora viva, registrada ou silenciada | Pode ficar sem porta | Admin, `porta_acao`, validar quando há modal. LU-03. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:274` |
| Pergunta devida pelo colab enquanto o painel apresenta validar | Fio determinado pelo verbo do painel | Colab, enquanto a resposta for exigível pelo aplicativo. `app/docs/LEIS.md:151`; `app/chamados/tests/test_e3_portas_v6_sem_banco.py:16` |
| Residual `cobrar`, sem pergunta exigível | Colab | Sem dono por esse residual. `app/chamados/services/tarefa_do_dia.py:868` |
| Residual `historico` ou verbo `None` | Porta residual, fio chamado | Sem porta por esse residual. LU-02. `app/docs/CORTES.md:900`; `app/chamados/tests/test_e3_portas_tarefa.py:588` |
| Chamado sem FK de célula, ligado pelo dia forte | C17 depende da célula | Porta do dia forte quando o chamado estiver na fila. `app/chamados/services/tarefa_do_dia.py:840`; `app/chamados/tests/test_e3_portas_tarefa.py:601` |
| Ação direta do DP oferecida pelo Resolver dia | Sem porta | Admin, `porta_acao`, `resolver_dia`. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:314` |
| Desconhecimento da tarefa, sem rota | C17 carece desse estado | Envelope `nao_sei=True`, rota `None`. `app/chamados/services/tarefa_do_dia.py:1238` |

### Casos já curados ou concordantes

- Fila com residual `decidir`, sem pergunta, publica `porta_fila`, admin e ação `decidir`. LU-01. `app/chamados/tests/test_e3_portas_tarefa.py:47`; `app/docs/CORTES.md:899`.
- Isento com residual `decidir` conserva a porta e o fio admin, sem criar ação de instância. `app/chamados/tests/test_e3_portas_tarefa.py:73`.
- Pergunta respondida sob âncora terminal, sem modal, fica sem porta. `app/chamados/tests/test_o261e_f5b_juiz_porta.py:137`.
- Os verbos continuam vindo da partição do painel. `app/chamados/services/tarefa_do_dia.py:846`.

A aposentadoria conserva todas essas respostas vigentes. `x_1_aval.txt:8`, anexo fornecido.

## 2. Registro, motor e gravação

Em `app/core/juizes.py`, retirar:

- Constante `_C17`, linha 138.
- Registro, linha 313.
- Classificação na camada 2, linha 1593.
- Nove composições, linhas 1756–1773.
- Três limites, linhas 2419–2474.

A simulação dessas retiradas, juntamente com a exclusão dos dois respondedores antigos, produziu saldo de arestas `([], [], set())`. `app/core/management/commands/gerar_diagrama.py:1004,1048`.

**O novo alvo do defeito da pirâmide** é `escala/services/regeneracao.py::cobranca_orfa`, que possui limite inscrito para `ponto/juiz_batida.py::periodos_do_dia`. `app/core/juizes.py:2140`.

Plantei em memória uma chamada direta a `periodos_do_dia()` dentro de `cobranca_orfa`. A guarda respondeu:

```text
limite mudou de sitios
escala/services/regeneracao.py::cobranca_orfa
ponto/juiz_batida.py::periodos_do_dia
```

Resultado conferido pelo corpo real da guarda. `app/core/tests/test_piramide_dos_juizes.py:121`; `app/core/management/commands/gerar_diagrama.py:1063`.

O lote dispensa alterações em `models.py`, motor, migrations e escritores. A operação consiste em retirar um respondedor de leitura, seu comparador e as respectivas dependências de teste. `app/chamados/juizes.py:1971`; `x_1_aval.txt:16`, anexo.

## 3. Quem mais lê

### Produção

| Leitor | Autoridade que já consulta |
|---|---|
| Folha, lista de retidos e detalhe individual | `porta_da_tarefa`. `app/folha/fora_da_folha.py:74,265,361` |
| Retrato e botões da folha | `porta_da_tarefa`. `app/folha/retrato_folha.py:1267` |
| Publicação dos destinos da retenção | `porta_da_tarefa`. `app/folha/portas_retencao.py:305` |
| Pauta dos discordantes | `_fio_do_dia`, que lê a tarefa. `app/ponto/services/pautas_dos_discordantes.py:87` |
| Vigia do fio morto | Rota e fio da tarefa. `app/chamados/services/vigia_fio.py:646` |
| Furo sem canal | Rota e desconhecimento da tarefa. `app/chamados/services/furo_sem_canal.py:98` |
| Cadastro x Realidade, beco C11 | Presença da porta publicada pela tarefa. `app/escala/services/cadastro_realidade.py:558` |
| Aplicativo, API e questionários | Consulta do app e exigências da tarefa. `app/api/views.py:2506,2518` |
| Gestão de campo | Exigências das perguntas e fio dos verbos. `app/core/views_gestao_campo.py:95,105,232,247` |
| Robô de cobrança e aviso de pendência | `consulta_do_app()['pendentes']`. `app/chamados/services/cobranca.py:48`; `app/chamados/services/aviso_pendencia.py:9` |
| Comandos da manhã | `lavrar_furo_sem_canal`, `lavrar_retrato_folha` e `vigiar_fio_morto`. `app/config/crons.py:596,1796,1883` |
| Pautas sob ordem | `dias_sem_fio`. `app/ponto/management/commands/pautas_discordantes.py:71` |
| Backfill E4b | Censo de alcance e tarefa do dia. `app/chamados/management/commands/backfill_fio_morto_e4b.py:81,90` |

**Funções que ficam**

- `alimentar_portas`, utilizada por Cadastro x Realidade e pelo vigia. `app/escala/services/cadastro_realidade.py:546`; `app/chamados/services/vigia_fio.py:609`.
- `fio_pelos_verbos`, utilizada pela tarefa e pela gestão de campo. `app/chamados/services/tarefa_do_dia.py:870,899`; `app/core/views_gestao_campo.py:105`.
- `alimentar_fila`, utilizada pela carga da tarefa. `app/chamados/services/tarefa_do_dia.py:765`.

### Testes que usam diretamente a porta antiga [nao verificado]

| Teste ou preparação da cena | Destino | [nao verificado]
|---|---|
| `app/ponto/tests/test_cxr_tela_le_o_motor.py:354,379` | Retirar a asserção antiga de `_beco`. A prova equivalente pela tarefa, incluindo ausência de desconhecimento, já está na linha 388. Preservar os três testes C11 das linhas 411, 422 e 431. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:74` | Retirar a chamada antiga. A ausência de porta da tarefa já é comprovada na linha 81. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:237` | Perguntar à projeção da tarefa ou aproveitar sua asserção equivalente na linha 251. O residual `decidir` tem porta. |
| `app/escala/tests/test_f3_beco1_folga_na_lista.py:258` | Retirar a asserção antiga da linha 281. A tarefa responde admin, validar, `porta_acao`. |
| `app/chamados/tests/test_e3_leitores_c17_chamadores.py:94` | `_so_fila` passa a perguntar à projeção vigente. As oito verificações dos leitores ficam. |
| `app/chamados/tests/test_e3_leitores_c17_chamadores.py:188` | Manter o selo dos leitores e adaptar o `mock.patch` da linha 194 com `create=True`. |
| `app/core/tests/test_piramide_dos_juizes.py:121` | Transferir o defeito para `cobranca_orfa`, conforme ensaio acima. |

### Inventário do teste original da porta [nao verificado]

Todos os itens seguintes estão em `app/chamados/tests/test_o261e_f5b_juiz_porta.py`.

| Linha e teste | Destino | [nao verificado]
|---|---|
| 94, `_juiz` | Passar a ler a projeção de `tarefa_do_dia(self.c, DIA, AGORA)`. |
| 133, Ricardo sem porta no C17 | Sai. |
| 137, Ricardo na folha | Fica. Retirar asserção duplicada da porta antiga. |
| 144, Ricardo na folha e vigia | Fica. Preservar as testemunhas de leitura da tarefa. |
| 158, A/B | Muda. `porta_app`, fila vazia, verbos A/B conservados, colab. |
| 171, somente fila | Muda. Manter expectativa literal de admin, ação decidir e chamado correspondente, pela tarefa. |
| 183, silenciado | Sai a caracterização exclusiva da porta antiga. As regras vigentes estão em `app/chamados/tests/test_e3_portas_tarefa.py:106,493`. |
| 206, respondida sob âncora na fila | Muda. Preservar admin e validar. A fila da porta vigente contém a âncora do dono. `app/chamados/tests/test_e3_portas_tarefa.py:308`. |
| 215, registrado | Pergunta à tarefa. Sem porta quando o Resolver dia inexiste. |
| 221, alimentação em lote do C17 | Sai. |
| 250, auxiliar do verbo do painel, usado pelos testes 266 e 270 | Muda. Comparar os verbos da tarefa aos do painel e conservar a expectativa de `porta_acao`, fila vazia, admin. | [nao verificado]
| 274, âncora arquivada | Retirar a asserção de ausência da porta antiga. Manter admin pelo modal vigente. |
| 293, membro com verbo `None` | Muda. A tarefa conserva `{a.pk: None}` no mapa, sua porta é `None` e a folha diz `nada`. |
| 314, oferta direta administrativa | Fica integralmente. |
| 334, escada do fio | Fica integralmente. A função possui leitores vivos. |
| 344, registrado fora da fila | Fica integralmente. |
| 354, presença do C17 no registro | Sai. |

### Comparador, testes sem banco e mutantes [nao verificado]

Este é o restante necessário para que a retirada não deixe testes com dependências de arquivos apagados. [nao verificado]

| Arquivo e linha | Destino |
|---|---|
| `app/chamados/tests/test_e3_diff_sombra.py:19` | Apagar o arquivo. Seus 12 testes sustentam o instrumento, incluindo guarda SQL, classificação A/B e projeções. Preservar o contrato próprio de `porta_da_tarefa`, descrito abaixo. |
| `app/chamados/tests/test_e3_pendentes_app.py:145` | Catraca passa de um chamador permitido para zero. |
| `app/chamados/tests/test_e3_pendentes_app.py:150` | Defeito de retorno ao C17 passa a produzir um chamador indevido. |
| `app/chamados/tests/test_e3_pendentes_app.py:171` | Sai o contrato exclusivo da função aposentada. |
| `app/chamados/tests/test_e3_pendentes_app.py:120,125,161` | Ficam os selos de escopo, import por apelido, atribuição e `getattr`. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:199` | Sai auxiliar `diff` e os dois testes de `K4InstrumentoLeOFioPublicado`. |
| `app/chamados/tests/test_e3_r3_c14_sem_banco.py:167` | Sai a comparação D2. Fica o caso do drawer na linha 142. |
| `app/chamados/tests/test_e3_portas_v6_sem_banco.py:119` | Manter as asserções da porta e da folha. Retirar somente as projeções do comparador, linhas 130–135. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:24` | Sai `test_diff_AB`. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:91` | `test_fachada` passa a provar diretamente a projeção vigente, incluindo o envelope `nao_sei`. |
| `app/chamados/tests/e3_volta7_apoio.py:74,80,144` | Retirar carregamento do C17 e `comparar_ab`. O auxiliar `_juiz` do cenário lê a tarefa. |
| `app/chamados/tests/e3_v8_apoio.py:69` | Retirar o dublê da função aposentada. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:43,261` | Retirar entrada `diff` da matriz e seu teste. Preservar os outros leitores. |
| `app/chamados/tests/e3_mutantes.py:52,117` | Retirar os nove mutantes exclusivos do comparador e a constante `DIFF`. |
| `app/chamados/tests/e3_mutantes.py:85` | Preservar `fila_aceita_sem_verbo`, aproveitando o teste vigente que comprova `{pk: None}`. |
| `app/chamados/tests/e3_mutantes.py:143` | Preservar os cinco defeitos sintéticos de retorno ao C17. |
| `app/chamados/tests/e3_r3_c6_mutantes.py:38` | Retirar os três mutantes exclusivos das projeções K4 do comparador. |
| `app/chamados/tests/e3_volta7_mutantes.py:17` | Retirar `diff_AB` de `INVERTIDOS`. Conservar os mutantes da projeção vigente. |
| `app/chamados/tests/e3_v8_mutantes.py:34` | Retirar a mutação dependente do C17 real. A catraca AST continua cobrindo o retorno do leitor antigo. |

### Selos e documentos

- Conservar a proibição nominal em `PROIBIDOS`, inclusive import, atributo e string. `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:21,48,105`.
- Conservar a proibição do import antigo no Haiku. `app/folha/tests/test_haiku_fora_da_folha.py:284`.
- Conservar o selo de alvo único dos mutantes. Ele acusará arquivo apagado se o catálogo permanecer. `app/chamados/tests/test_e3_mutantes_alvo.py:15`.
- A base histórica `bin/tests/juizes_antes_da_trava.txt` prescinde de alteração neste lote. A busca pelo C17 nela foi vazia. O corte de nascimento está em `app/docs/CORTES.md:865`.
- Acertar a descrição viva do C17 em `app/docs/JUIZES.md:95` e regenerar os mapas de `app/docs/MAPA-JUIZES.md:118` e `app/docs/MAPA.md:191`.
- Dar baixa na pendência exclusiva do instrumento em `app/docs/BACKLOG.md:2684`.
- Os cortes e relatos históricos ficam como registro dos acontecimentos. `app/docs/CORTES.md:865,870`; `app/docs/LEIS.md:134`.

**Arquivo em possível conflito com obra viva:** `app/chamados/juizes.py`. Há registro de cópia da CENTRAL-DE-ACAO-LISTA com `juizes.py` e `resolver_caso.py` modificados. A situação atual dessa cópia está [nao verificado]. `app/docs/RELATO.md:27357`.

## 4. A medida

| Medida | Antes | Depois esperado |
|---|---:|---:|
| Chamadores de produção do C17 | 1 | 0 |
| Perguntas declaradas em `JUIZES` | 108 | 107 |
| Autoridades distintas registradas | 95 | 94 |
| Composições associadas ao C17 | 9 | 0 |
| Limites associados ao C17 | 3 | 0 |

Contagem estática conferida no registro e nas ligações da cópia. `app/core/juizes.py:313,1593,1756,2419`; `app/chamados/management/commands/diff_e3_sombra.py:144`.

**Impacto esperado do lote:** zero colaboradores com mudança de resposta, zero minutos e zero competências afetadas. Os leitores vivos já pedem a tarefa. Essa é também a expectativa do aval fornecido. A medição efetiva em produção está [nao verificado]. `x_1_aval.txt:3,8`, anexo; `app/folha/fora_da_folha.py:74`.

### Consulta de leitura para a sessão

Antes de apagar o instrumento, medir no mesmo universo explícito de colaborador-dia e no mesmo instante com fuso. A unidade é o dia e a pessoa é contada distintamente.

O próprio comparador já possui as projeções por consumidor, porém a lista `row['colabs']` inclui todos os colaboradores do recorte. Ela carece de contagem distinta exclusiva dos divergentes. `app/chamados/management/commands/diff_e3_sombra.py:147–161`.

A seguinte sonda proposta pode ser executada pela sessão na cópia anterior à retirada, dentro do envelope de leitura da casa. `bin/sonda_leitura.sh:142,239`.

```python
from collections import Counter, defaultdict
from chamados.juizes import alimentar_portas, porta_alcancavel_do_dia
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
from chamados.management.commands.diff_e3_sombra import projecoes, casos_do_par
from colaboradores.models import Colaborador
from escala.models import CelulaDia

def medir(ini, fim, agora):
    dias = list(CelulaDia.objects.filter(
        data__range=(ini, fim)
    ).values_list('colaborador_id', 'data', 'pk'))

    colabs = Colaborador.objects.in_bulk({cid for cid, _, _ in dias})
    alim = alimentar_portas(
        [pk for _, _, pk in dias], colabs=colabs.values(), agora=agora)
    carga = carga_da_tarefa(list(colabs.values()), ini, fim, agora)

    totais = Counter()
    pessoas = defaultdict(set)

    for cid, dia, pk in dias:
        tarefa = carga.tarefa(colabs[cid], dia)
        antes = projecoes(porta_alcancavel_do_dia(pk, alimentacao=alim))
        depois = projecoes(porta_da_tarefa(tarefa))

        for caso in casos_do_par(pk, alim, tarefa):
            for leitor in antes:
                mudou = antes[leitor] != depois[leitor]
                chave = (caso, leitor, 'mudou' if mudou else 'igual')
                totais[chave] += 1
                pessoas[chave].add(cid)

    for chave in sorted(totais):
        print(*chave, totais[chave], len(pessoas[chave]))
```

Usar a proteção de cursor de somente leitura e a alimentação da tranca com o usuário de sistema existente, como faz o comando atual. A janela e o instante são parâmetros da sessão. `app/chamados/management/commands/diff_e3_sombra.py:30,101–118`.

Essa consulta mede a diferença histórica entre as autoridades. Para o impacto da aposentadoria, comparar a saída da **tarefa vigente** nas duas árvores, sobre os mesmos fatos. Esperado zero diferenças em rota, fio, fila, verbos e ação. Resultado em produção [nao verificado].

## 5. Perguntas de lei

Nenhuma pergunta de lei impede este lote.

- L-002 determina uma autoridade para os leitores. `app/docs/LEIS.md:60`.
- L-111 determina a retirada do respondedor órfão e dos testes que o sustentam. `app/docs/LEIS.md:139`.
- L-110 determina que os casos sejam certificados pela regra. `app/docs/LEIS.md:138`.
- L-129 define a prioridade do colaborador que deve resposta. `app/docs/LEIS.md:151`.
- LU-01, LU-02, LU-03, LU-04 e LU-07 resolvem os casos de residual, modal e rota. `app/docs/CORTES.md:899–905`.
- A autorização literal para retirar a função e o comparador está no lote 4. `x_1_aval.txt:8`, anexo.

## 6. BRIEF pronto para o construtor

**OBRA: PIRAMIDE-DOS-JUIZES — lote 4**

Teto de 10 linhas de produto e 60 de teste que entram. Duas voltas. Retiradas não contam. Respeitar a vez das obras vivas. `x_1_aval.txt:13–16`, anexo. [nao verificado]

### leitores:

```text
app/folha/fora_da_folha.py:74 — porta e fio publicados
app/folha/retrato_folha.py:1267 — portas do retrato
app/folha/portas_retencao.py:305 — destinos da retenção
app/ponto/services/pautas_dos_discordantes.py:87 — fio da pauta
app/chamados/services/vigia_fio.py:646 — alcance e papel
app/chamados/services/furo_sem_canal.py:98 — canal do dia
app/escala/services/cadastro_realidade.py:558 — beco
app/chamados/services/tarefa_do_dia.py:765 — alimentação da fila
app/chamados/services/tarefa_do_dia.py:870 — escada residual
app/core/views_gestao_campo.py:105 — fio dos verbos
app/api/views.py:2518 — exigências do aplicativo
```

### escritores:

```text
app/chamados/juizes.py:1940 — apagar porta_alcancavel_do_dia
app/chamados/management/commands/diff_e3_sombra.py:20 — apagar arquivo
app/core/juizes.py:138 — retirar constante, registro, camada, nove composições e três limites
app/chamados/services/tarefa_do_dia.py:40 — acertar descrição da aposentadoria
app/core/tests/test_piramide_dos_juizes.py:121 — transplantar defeito
app/chamados/tests/test_e3_pendentes_app.py:145 — catraca zero; retirar contrato antigo
app/chamados/tests/test_e3_leitores_c17_chamadores.py:94 — acertar cena e mock
app/chamados/tests/test_o261e_f5b_juiz_porta.py:94 — aplicar inventário individual acima
app/chamados/tests/test_e3_diff_sombra.py:19 — retirar testes do instrumento
app/chamados/tests/test_e3_r3_c6_sem_banco.py:199 — retirar K4
app/chamados/tests/test_e3_r3_c14_sem_banco.py:167 — retirar D2
app/chamados/tests/test_e3_portas_v6_sem_banco.py:130 — retirar asserções do DIFF
app/chamados/tests/test_e3_volta7_

[truncado em 20000 de 25134 caracteres]

## 02/01 01:54 · sessao 48b7cee07ee1 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 5 com a reconciliacao da guarda e os cortes registrados | onde: app/core/juizes.py:191

## 1. A lista certa

**Os cinco podem sair do registro geral.** Dois deles precisam permanecer no cadastro próprio dos prazos. As cinco funções continuam atendendo seus leitores atuais. A simulação em memória confirmou que a guarda admite a nova configuração. `app/core/juizes.py:254,294,769,1347`; `app/config/crons.py:2182`; `app/core/management/commands/gerar_diagrama.py:1004`.

| Função | Onde está a conta | Quem usa a resposta |
|---|---|---|
| `lembrete_fim_turno` | `app/ponto/turnos.py:3716` | Cron de alertas, `app/ponto/management/commands/processar_alertas_turno.py:118` |
| `turno_aberto_ha` | `app/ponto/turnos.py:3673` | Cron de alertas avançados, `app/ponto/management/commands/processar_alertas_avancados.py:63` |
| `resumo_atestados` | `app/ponto/services/alertas_ausencia.py:36` | Tela de ausências, `app/ponto/views.py:2341,2656` |
| `escala_descreve_a_pessoa` | `app/escala/services/escala_descreve.py:19` | Gaveta do Resolver e aviso de escala, `app/chamados/views_resolver.py:70,564,631` |
| `abono_oferecido_no_dia` | `app/colaboradores/services/calendario.py:115` | Calendário e porta de gravação do Resolver, `app/colaboradores/services/calendario.py:1077`; `app/ponto/services/veredito_celula.py:548` |

### O destino de cada um

- **Lembrete.** Sai do registro e da camada em `app/core/juizes.py:261,1557`. Continua obrigatório no cadastro `JUIZES_DO_PRAZO` e no cadastro da delegação. O selo usa esse cadastro para distinguir quem decide de quem apenas executa. `app/config/crons.py:2183,2311`; `bin/tests/test_papel_prazo_nao_deriva.sh:260,335`.
- **Turno aberto.** Mesmo destino em `app/core/juizes.py:258,1556`. Permanecem o cadastro do prazo e sua autoridade. `app/config/crons.py:2182,2309`.
- **Resumo de atestados.** Saem registro, camada, duas composições e a linha da base histórica da trava. `app/core/juizes.py:294,1575,1701-1704`; `bin/tests/juizes_antes_da_trava.txt:43`.
- **Descrição da escala.** Saem registro, camada e duas composições. O teste que compara o dicionário inteiro da família escala precisa acompanhar a retirada. A exceção do selo que protege a medida continua válida. `app/core/juizes.py:1347,1645,2107-2112`; `app/escala/tests/test_contract_juiz_escala.py:164`; `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:135`.
- **Oferta de abono.** Saem registro, camada, seis composições e o limite entre `tarefa_do_dia` e essa função. As composições pertinentes ao veto passam a ser representadas pelo novo juiz do ato humano. `app/core/juizes.py:769,1643,2089-2106,2690-2702`.

Nenhum dos cinco foi encontrado como autoridade individual procurada no registro geral para tomar uma decisão de negócio. Os selos gerais leem o registro para montar seu universo. O selo específico dos prazos usa o cadastro próprio. `app/core/mapa/contrato.py:158-199`; `app/core/tests/test_piramide_dos_juizes.py:45-61`; `bin/tests/test_papel_prazo_nao_deriva.sh:260-266`.

### Regras que já funcionam

| Caso | Resposta correta |
|---|---|
| Turno inexistente, encerrado ou sem entrada | `None`. Se aberto, horas desde a entrada. `app/ponto/turnos.py:3673-3683` |
| Escada de turno aberto | N3 conforme o fim previsto ou 8 h sem previsão, N5 a partir de 24 h, emergência a partir de 72 h. `app/ponto/turnos.py:3686-3703` |
| Lembrete no limite de 240 segundos | Incluído. Entre 6 e 9 minutos depois do fim podem sair dois lembretes. `app/ponto/turnos.py:3711-3724` |
| Atestado atravessa o corte da competência | Conta os dias cobertos dentro da competência, com registros distintos. `app/ponto/services/alertas_ausencia.py:36-55` |
| Escala com oito dias examináveis e mais de 20% divergentes | Acende o aviso. A divergência exige mais de 60 minutos. `app/escala/services/escala_descreve.py:40-65` |
| Abono em dia com batida, futuro ou ausência incompatível | Recusa. No dia corrente sem batida, a oferta depende das condições previstas e do veto ao ato. `app/colaboradores/services/calendario.py:115-143` |

Nesses lugares a conta já está na função chamada pelo consumidor. A retirada do registro não tem diferença funcional prevista. `app/ponto/management/commands/processar_alertas_turno.py:118`; `app/ponto/management/commands/processar_alertas_avancados.py:63`; `app/ponto/views.py:2341`; `app/chamados/views_resolver.py:70`; `app/colaboradores/services/calendario.py:1077`.

## 2. A tranca e o novo juiz

### Tranca

| Pergunta | Autoridade atual | Situação |
|---|---|---|
| K4, a competência está trancada? | `app/ponto/services/fechamento.py:1862` | Repete a consulta |
| K7, qual é a tranca viva? | `app/ponto/services/fechamento.py:1849` | Já curado, pergunta a `tranca_viva` |
| Consulta comum | `app/ponto/services/fechamento.py:1855` | Já existe |

Conservar o retorno antecipado de K4 quando não há empresa e substituir sua consulta duplicada por:

```python
return tranca_viva(empresa_id, mes, ano).exists()
```

O filtro permanece empresa, mês, ano e `reaberto_em__isnull=True`. K4 continua devolvendo booleano e K7 continua devolvendo a linha ou `None`, por `.first()`. Uma consulta com empresa, zero sem empresa. Como as funções estão no mesmo módulo, não nasce import nem ciclo. `app/ponto/services/fechamento.py:1849-1869`.

| Estado | K4 | K7 |
|---|---|---|
| Sem empresa ou sem registro | `False` | `None` |
| Tranca sem carimbo de reabertura | `True` | Registro |
| Tranca reaberta | `False` | `None` |

A fonte dessas respostas é `app/ponto/services/fechamento.py:1849-1869`.

### Ato humano

`motivo_que_barra_ato_humano` já é a composição que decide a recusa. Deve entrar no registro como juiz de camada 2, sem alteração no corpo. `app/ponto/services/fechamento.py:2048-2115`.

As decisões que ele já toma são:

- A competência vem do fato ou da competência lavrada informada, incluindo as demais datas atingidas pelo ato. `app/ponto/services/fechamento.py:2059-2070`.
- Se houver TXT em qualquer competência do ato, todas as competências tocadas precisam passar pela tranca. `app/ponto/services/fechamento.py:2081-2088`.
- Holerite publicado do próprio colaborador veta mesmo sem TXT no ato. `app/ponto/services/fechamento.py:2089-2090`.
- Havendo TXT no ato, a guarda da competência também pode vetar. `app/ponto/services/fechamento.py:2091-2095`.
- F6, quando solicitada, continua aplicável às competências sem TXT. `app/ponto/services/fechamento.py:2096-2115`.

A nova autoridade tem cinco composições efetivas, com K4, K9, K10, F6 e `janela_atual`. `app/ponto/services/fechamento.py:2062,2079,2086,2094,2112`; `app/ponto/services/dia_pago.py:800`.

## 3. As duas datas do chamado

**Há uma correção de endereço importante.** Na cópia, `data_do_chamado` está definida no catálogo. `dia_do_fato` está em `chamados/juizes.py`. `app/chamados/catalogo/modulos.py:241`; `app/chamados/juizes.py:92`.

Registrar as duas perguntas:

| Pergunta | Autoridade |
|---|---|
| Que data foi declarada? | `app/chamados/catalogo/modulos.py:241` |
| De que dia o chamado trata? | `app/chamados/juizes.py:92` |

A primeira pergunta está registrada hoje com o rótulo ambíguo «qual o dia do chamado?». A segunda ainda não está na lista. `app/core/juizes.py:111,301`.

Os dois leitores têm razões legítimas para obter respostas diferentes.

| Caso | Data declarada | Dia do fato |
|---|---|---|
| Contexto declara dia 15 e célula aponta dia 14 | 15 | 14 |
| Célula existe e módulo não declara chave | Vazia | Dia da célula |
| Sem chave declarada, mas com `data_turno` válido | Vazia | `data_turno` |
| Sem data de contexto, com batida ou disputa identificável | Vazia | Dia identificado |
| Sem informação suficiente | Vazia | Vazio |

Esses resultados decorrem das duas funções reais. `app/chamados/catalogo/modulos.py:241-246`; `app/chamados/juizes.py:104-144`.

O catálogo inclusive documenta módulos cuja chave fica vazia deliberadamente porque o fato é identificado pela batida ou disputa. `app/chamados/catalogo/modulos.py:48-58`.

**Para preservar os leitores, conservar as definições nos endereços atuais.** Transferir a definição do catálogo para `juizes.py` pode criar dependência circular com `models.py` e quebra o dublê que extrai a função diretamente do catálogo. `app/chamados/juizes.py:13-16`; `app/chamados/models.py:5618-5620`; `app/chamados/tests/e3_v8_apoio.py:124-126`.

## 4. O tamanho real do acerto da guarda

Fiz a simulação em memória usando o próprio censo estático da Pirâmide, retirando os cinco nomes, incluindo os dois juízes e fazendo K4 delegar à consulta comum. `app/core/management/commands/gerar_diagrama.py:836,957-986,1004-1089`.

| Medida | Cópia atual | Proposta |
|---|---:|---:|
| Perguntas no registro | 108 | 105 |
| Autoridades distintas | 95 | 92 |
| Composições | 220 | 214 |
| Limites de arestas | 33 | 20 |
| Arestas efetivas | 253 | 234 |
| Ciclos | 0 | 0 |
| Pendentes das famílias | 237 | 237 |

Fonte da medida estática: `app/core/juizes.py:191,1517,1529,1658,2139`; `app/core/management/commands/gerar_diagrama.py:836-986`.

A guarda precisa de **19 novas composições, 25 retiradas, 14 limites retirados e um limite reexpresso**. O motivo é que, ao encontrar uma autoridade registrada, o censo para de atravessar seus auxiliares. `app/core/management/commands/gerar_diagrama.py:957-971`.

Acertos principais:

- `dia_do_fato` passa a concentrar suas seis ligações com a data declarada, vínculo, virada, correspondência de marcos, períodos do dia e vão da jornada. `app/chamados/juizes.py:119,136`; `app/ponto/turnos.py:2039,2060,2092`.
- Os leitores de `dia_do_fato` passam a declarar essa composição. Entre eles estão competência do chamado, pergunta viva, porta antiga, abertura, fabricação da disputa, silêncio por ausência e tarefa do dia. `app/chamados/juizes.py:303,1854,2685`; `app/chamados/models.py:1340`; `app/chamados/services/disputa_emissao.py:888`; `app/chamados/services/silencio_ausencia.py:64`.
- `cobranca_orfa` consulta `dia_do_fato(fortes=True)`. Mantém-se um limite identificado para essa ligação de camada 1 a 2, com seus dois sítios reais. Os cinco limites anteriores derivados desse caminho saem. `app/escala/services/regeneracao.py:138,151`; `app/core/juizes.py:2140,2158,2175,2307,2804`.
- `tarefa_do_dia` passa a declarar o novo veto humano. Quatro limites sobreviventes precisam perder os sítios que agora terminam nos novos juízes, nos pares abertura/vão, silêncio por ausência/vão, tarefa/F6 e tarefa/vão. `app/core/juizes.py:2209,2475,2602,2703`.

**Resultado da reconciliação em memória:** nenhuma declaração órfã, nenhuma diferença na catraca de arestas, nenhum ciclo e nenhuma incerteza nova. A suíte Django ainda não foi executada. `app/core/management/commands/gerar_diagrama.py:1004-1089,1200`.

Essa medida pertence à cópia lida. O construtor deverá repeti-la após os lotes anteriores, porque a árvore de entrada poderá mudar. `x_1_aval.txt:13` (anexo).

## 5. Brief para o construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 5.

**Escopo:** registro, composição, delegação de K4, selos e documentação derivada. Teto de 60 linhas de produto, 60 de teste, duas voltas, conforme `x_1_aval.txt:9,15` (anexo). [nao verificado]

### leitores:

```text
app/ponto/management/commands/processar_alertas_turno.py:118 — lembretes
app/ponto/management/commands/processar_alertas_avancados.py:63 — turno aberto
app/ponto/views.py:2341,2656 — resumo de atestados
app/chamados/views_resolver.py:70,564,631 — descrição da escala
app/colaboradores/services/calendario.py:142,240,253,993,1077 — veto e oferta de abono
app/ponto/services/veredito_celula.py:285,537,548,594,638 — validação dos atos
app/ponto/services/ausencia.py:1318,1322 — veto e tranca
app/ponto/services/flip_batida.py:48,92 — inversão de batida
app/ponto/services/justificativa.py:380,755 — justificativa
app/ponto/services/cartorio.py:1110 — ato na célula
app/ponto/services/declarar_dia.py:111 — declaração de dia
app/ponto/services/par_relampago_na_lista.py:339 — revisão de par
app/ponto/portas/celula.py:287,774 — portas da célula
app/ponto/views.py:1057,1158,1592,1704,3392 — painel e atos
app/ponto/services/fechamento.py:1932,2086,2132,2355,2453,2509 — tranca e veto
app/escala/folgas.py:147,309,451,533,885 — atos sobre folga
app/escala/management/commands/lavrar_foto_folgas.py:92 — lavratura
app/escala/services/furos_diarios.py:74 — recorte da tranca
app/escala/services/previsto_cego.py:134 — recorte da tranca
app/folha/services/gestao_fechamento.py:125 — oferta visual
app/chamados/services/tarefa_do_dia.py:635 — veto na tarefa
app/chamados/services/materializacao.py:905,960 — veto na materialização
app/colaboradores/services/pos_vinculo.py:74 — veto após vínculo
app/chamados/juizes.py:119,1180,1228,2614,2685 — data, tranca e competência
app/chamados/models.py:217,825,1147,1246,1340,1374,1452,2269,4062 — dia e tranca
app/chamados/signals.py:241 — dia do fato
app/chamados/reconciliador.py:46,1171 — dia do fato
app/chamados/canal.py:45 — dia do fato
app/chamados/services/fio.py:89,930 — dia do fio
app/chamados/services/disputa_vista.py:65 — dia no atendimento
app/chamados/services/disputa_emissao.py:236,844,888,1044,1238,1343 — duas datas
app/chamados/services/competencia_trancada.py:88,95,290 — tranca e dia
app/chamados/services/cobranca_folha.py:32 — data declarada
app/chamados/services/pergunta_no_app.py:177 — data declarada para aplicativo
app/chamados/rejuncao.py:83 — data declarada
app/chamados/services/silencio_ausencia.py:64 — dia do fato
app/chamados/services/celula_carimbada.py:57,92,151 — dia do fato
app/chamados/services/foto_e4b.py:275 — dia do fato
app/chamados/services/limbo_folgas.py:239,358 — dia do fato
app/chamados/services/resposta_tardia.py:41 — dia do fato
app/chamados/services/feriado_reavaliar.py:31 — dia do fato
app/chamados/services/vigia_loop.py:49 — dia do fato
app/chamados/services/materializacao.py:2489,2497 — dia do fato
app/escala/services/regeneracao.py:138,151 — dia forte
app/ponto/services/esmeril_espelho.py:228 — dia do fato
app/ponto/services/furos_vetados.py:105 — dia forte
app/ponto/services/cluster_espurio.py:70,116,258 — dia forte
app/ponto/services/cartorio.py:155 — dia forte
app/ponto/services/justificativa.py:26 — dia do fato
app/ponto/services/lastro.py:292,485 — dia do fato
app/ponto/services/faltas_de_hoje.py:65 — dia forte
app/ponto/services/cobertura.py:235 — data declarada
app/ponto/worklist.py:59 — dia do fato
app/ponto/management/commands/detectar_ausencias.py:409,567 — duas datas
app/ponto/management/commands/detectar_intervalo_ausente.py:131 — dia do fato
app/ponto/management/commands/reconciliar_grade.py:372 — dia do fato
app/ponto/management/commands/supra_juiz.py:172 — dia forte
app/ponto/management/commands/emitir_furo_retroativo.py:89 — dia forte
app/ponto/management/commands/reconciliar_fantasmas.py:177 — dia estruturado
app/ponto/management/commands/fechar_chamados_meio_periodo.py:65 — dia do fato
app/ponto/management/commands/mapa_divergencia.py:239,286 — duas datas
app/chamados/management/commands/auditar_invariantes_chamados.py:234,621,644,988,1373 — auditoria
app/chamados/management/commands/arquivar_sem_dia_irrecuperavel.py:62 — dia do fato
app/chamados/management/commands/retratar_chamados_lei_cala.py:40 — dia do fato
app/api/views_mensageria.py:1464 — contador de famílias para o robô
app/core/mapa/contrato.py:158,182 — universo do selo
app/core/medida_turno_do_par.py:246,344 — medida do turno
bin/mao_unica.py:200,233 — classificação pela lista
bin/esmeril_turno_censo.py:201 — censo das autoridades de turno
app/config/crons.py:2182,2183,2309,2311 — cadastro próprio de prazos
```

As telas também leem a oferta pela grade e pelo formulário. `app/templates/colaboradores/partials/_calendario_grade.html:159,164`; `app/templates/ponto/partials/_veredito_dia.html:74`.

### escritores:

```text
app/core/juizes.py:111,191,1529,1658,2139 — registro, camadas, composições e limites
app/ponto/services/fechamento.py:1862 — única alteração funcional de produto
app/ponto/services/fechamento.py:1785,1817 — escritores existentes da tranca e reabertura
app/ponto/services/veredito_celula.py:496,654 — escritor existente do ato e ausência
app/chamados/models.py:1158,1197 — escritor existente do chamado
app/core/management/commands/gerar_diagrama.py:1538 — gerador dos derivados
bin/gerar_mapa_juizes.py:66 — gerador do mapa dos juízes
bin/gerar_cortes.py:23,24 — fonte e derivado dos cortes
```

Nenhum escritor novo é necessário. O modelo, o motor e as migrations ficam fora do diff. A consulta já existe e as portas atuais continuam gravando pelos mesmos caminhos. `app/ponto/services/fechamento.py:1785-1869`; `x_1_aval.txt:16` (anexo).

### decisoes:

- Os cinco saem da lista geral e preservam suas respostas e leitores. `app/core/juizes.py:258,261,294,769,1347`.
- Os dois prazos continuam registrados no cadastro de crons. `app/config/crons.py:2182-2183`.
- Competência com tranca viva responde `True` por `.exists()`, usando o mesmo filtro de K7. `app/ponto/services/fechamento.py:1849-1869`.
- Ato que toca competência com TXT verifica todas as trancas atingidas e preserva a recusa de holerite próprio, guarda e F6. `app/ponto/services/fechamento.py:2081-2115`.
- Data declarada responde pela chave do catálogo; dia do fato responde pela escada existente, com prioridade da célula. `app/chamados/catalogo/modulos.py:241`; `app/chamados/juizes.py:104`.
- O censo deve representar as ligações reais e conservar os limites existentes ainda pertinentes. `app/core/management/commands/gerar_diagrama.py:1004-1065`.

### Testes que cairão e acertos [nao verificado]

- `app/core/tests/test_piramide_dos_juizes.py:52` — cai se registro, camadas, composições e limites forem alterados pela metade.
- `app/core/tests/test_piramide_dos_juizes.py:65` — adaptar o ensaio de divisão de auxiliar para um limite sobrevivente, como `turno_aberto_de` → `vao_da_jornada`.
- `app/core/tests/test_piramide_dos_juizes.py:80` — substituir as três expectativas antigas de `cobranca_orfa` pelo limite pertinente ao dia do fato.
- `app/core/tests/test_piramide_dos_juizes.py:127` — retirar as duas expectativas de camada do abono e da descrição da escala.
- `app/escala/tests/test_contract_juiz_escala.py:164` — retirar a descrição da escala do dicionário esperado.
- `bin/tests/test_juiz_novo_tem_corte.sh:68,77` — registrar os cortes novos e retirar o resumo de atestados da base histórica.
- `app/core/tests/test_selo_diagrama_do_codigo.py:44` — regenerar `ARQUITETURA.mmd` e `MAPA.md`.
- `bin/tests/test_mapa_juizes.sh:53` — regenerar `MAPA-JUIZES.md`.

São vermelhos previstos por leitura e simulação, sem execução da suíte [nao verificado]. [nao verificado]

### RED e defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| K4 volta a consultar o modelo diretamente | Novo teste de delegação em `app/ponto/tests/test_marco_da_competencia.py:128` |
| K4 usa `ativo` como verdade ou faz consulta sem empresa | Novo teste de tranca viva, reabertura e número de consultas no mesmo arquivo | [nao verificado]
| Ato com TXT em uma competência deixa de conferir a outra | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460-1497` |
| Sai uma composição necessária ou sobra um limite morto | `app/core/tests/test_piramide_dos_juizes.py:52` |
| Segunda chamada em uma ligação limitada | `app/core/tests/test_piramide_dos_juizes.py:65,323` |
| Surge ciclo entre autoridades | `app/core/tests/test_piramide_dos_juizes.py:159` |
| Célula perde prioridade sobre contexto | `app/chamados/tests/test_c5_regeneracao.py:32` |
| Data declarada deixa de respeitar a chave do catálogo | `app/chamados/tests/test_f4_catalogo.py:51` |

Adicionar um teste pequeno de presença das duas autoridades novas e ausência das cinco retiradas junto da guarda do registro. `app/core/tests/test_piramide_dos_juizes.py:42-63`.

### Estimativa contra o teto

| Arquivo | Linhas que entram |
|---|---:|
| `app/core/juizes.py` | 53–59 |
| `app/ponto/s

[truncado em 20000 de 25706 caracteres]

## 02/01 01:51 · sessao d325a22b13bf · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir o lote 3 com RED e conferir a vez de Uniformes | onde: app/ponto/management/commands/escalonar_chamados_supervisao.py:24

## 1. Os lugares que respondem hoje

| Lugar | Resposta de hoje | Resposta pela regra |
|---|---|---|
| `app/core/feriados.py:57` | Decide o alcance nacional, estadual e municipal. | Fica. É a fonte do feriado. |
| `app/colaboradores/models.py:1152` | Conta segunda a sexta, descontando feriados. | Mesmo número, perguntando a `dia_util` para cada data. |
| `app/colaboradores/services/uniformes.py:264` | Conta os dias úteis posteriores ao pedido. | Mesmo número, perguntando a `dia_util`. |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py:24` | Janela em UTC, sem descontar feriado. | Janela em Brasília, descontando feriados nacionais. |

### VT e VA

A conta do VT já foi curada quanto aos feriados. Os casos existentes devem continuar dando:

| Caso | Hoje | Depois |
|---|---:|---:|
| Setembro/2026 sem feriados | 22 | 22 |
| Com feriado nacional em 07/09 | 21 | 21 |
| Feriado no sábado | 22 | 22 |
| Dezembro/2026 com feriado municipal de Londrina, sem município informado | 23 | 23 |
| Mesmo mês, informando Londrina | 22 | 22 |

Fonte dos casos: `app/colaboradores/tests/test_dia_util_pelo_feriado.py:25-40`.

**O VA já tem sua própria conta no lote 1.** O valor mensal é multiplicado pelo número de colaboradores ativos da empresa. A quantidade de dias úteis não participa dessa multiplicação. Preserve `_custos_va`, inclusive o compartilhamento entre painel e detalhe financeiro. `app/inteligencia/views.py:83-88,181,476`.

O teste do lote 1 já fixa VA de R$ 200, VT de R$ 6,60 e total de R$ 206,60. `app/inteligencia/tests/test_piramide_lote1.py:70-82`.

### Uniformes

O dia do pedido é excluído. O dia final entra se for útil. O município é o do posto guardado no pedido. Entrega e recusa encerram a contagem. O vermelho começa quando os dias decorridos ultrapassam o prazo da peça. `app/colaboradores/services/uniformes.py:264-267,293-300` e `app/docs/CORTES.md:3866`.

Com pedido na sexta, 18/12/2026, feriado municipal dia 21 e nacional dia 22:

| Consulta | Hoje | Depois |
|---|---:|---:|
| Dia 18 | 0 | 0 |
| Domingo, dia 20 | 0 | 0 |
| Dia 25, no município | 3 | 3 |
| Dia 29, no município | 5 | 5 |
| Dia 23, sem município | 2 | 2 |

Fonte: `app/colaboradores/tests/test_uniformes.py:158-177`.

### Escalonamento N4

Considerando disputa elegível, aberta há pelo menos quatro horas e sem carimbo N4:

| Caso em Brasília | Hoje | Pela regra |
|---|---|---|
| Segunda, 05h | Escala | Espera |
| Segunda, 07h59 | Escala | Espera |
| Segunda, 08h | Escala | Escala |
| Segunda, 15h | Espera | Escala |
| Segunda, 16h | Espera | Escala |
| Segunda, 17h59 | Espera | Escala |
| Segunda, 18h | Espera | Espera |
| Sábado ou domingo | Espera | Espera |
| Feriado nacional, 12h | Escala | Espera |
| Feriado somente municipal ou estadual, 16h | Espera | Escala |

Fonte: `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,169-178`, `app/config/settings/base.py:95-97`, `app/docs/PENDENTES_RONALD.json:622-629` e `x_1_aval.txt:8` (anexo fornecido).

A primeira oportunidade após um feriado, conforme a frequência atual do cron, é às 08h02 do próximo dia útil, se a disputa continuar elegível. `app/config/crons.py:425`.

As perguntas sobre escala 5x2, repouso individual e início de férias têm regras próprias. Ficam fora deste lote. `app/escala/models.py:1113-1120`, `app/ferias/situacao.py:29-45`.

## 2. Como construir

Proposta de contrato para o novo juiz, baseada no carregamento já existente em `app/core/feriados.py:70-105`:

```python
def dia_util(data, municipio=None, *, feriados=None):
    return data.weekday() < 5 and (
        not eh_feriado(data, municipio)
        if feriados is None else data not in feriados
    )
```

O conjunto opcional contém as datas de feriado já apuradas para o lugar. Um conjunto vazio é válido.

- **Mês:** conservar `dias_uteis_do_mes` e seu carregamento único de feriados. Trocar o predicado do `sum`. `app/colaboradores/models.py:1152-1164`.
- **Uniforme:** conservar a função de intervalo e o parâmetro `carregados`. Trocar o predicado do `sum`. `app/colaboradores/services/uniformes.py:264-267,294-299`.
- **N4:** converter o instante dentro de `_em_janela_comercial`, pela zona padrão das configurações, e calcular a janela uma vez por execução do comando. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24-26,34,53,169`; `app/config/settings/base.py:95`.

**Toca `models.py`? Sim**, duas ou três linhas da função comum. É possível preservar sua assinatura e todos os imports existentes. Nenhum campo de modelo precisa mudar. `app/colaboradores/models.py:1152-1164`.

Motor e migration ficam fora. Os cinco níveis continuam usando os mesmos limites e as mesmas portas de escrita. `app/chamados/catalogo/motor.py:78-80`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:97-194`.

## 3. Leitores, registros e selos

### Quem mais lê

| Leitor | Efeito |
|---|---|
| `app/colaboradores/views.py:2490-2499` | Tela de linhas de transporte e total estimado. |
| `app/inteligencia/views.py:176-182,458-480` | Painel e detalhes de VT e VA. |
| `app/colaboradores/views_uniformes.py:25,51,74-78,133` | Lista, filtro de atrasados, PDF e gaveta. |
| `app/colaboradores/services/uniformes.py:310-315` | Pílula vermelha ou azul de Uniformes. |
| `app/core/views_campo_uniformes.py:23` | Uniformes da gestão de campo. |
| `app/api/painel_do_app.py:55,90` | Ícone pessoal conta pedidos separados. A conta do prazo não entra nele. |
| `app/colaboradores/views_uniformes.py:250-255` | Meus pedidos usa `ler_meus`, que conserva estados e passos. |
| `app/api/views.py:2233-2258` | Benefícios no aplicativo lê valores gravados de `Beneficio`. |
| `app/relatorios/views.py:659-692` | Relatório consolidado lê esses valores gravados. |
| `app/colaboradores/views.py:2211-2238` | CSV de benefícios lê esses valores gravados. |
| `app/chamados/services/fila.py:145-181` | Contador de encaminhados ao DP lê `escalonado_em`, carimbo do N1. |
| `app/api/views_mensageria.py:690-705` | Robô recebe os números da fila de gestão. |
| `app/config/crons.py:684,825` | Alertas matinais de justificativas e disputas têm comandos próprios. |

**Arquivo compartilhado com outra obra:** `app/colaboradores/services/uniformes.py`. A obra UNIFORMES tem histórico próprio e saldo registrado. Confirmar a disponibilidade do arquivo antes de construir. `app/docs/BACKLOG.md:3142,3596`. Ocupação atual da vaga e do arquivo [nao verificado].

Há também um saldo separado sobre a entrega de push às contas de gestão. O N4 chama `push_dp`, cujo envio depende de o usuário possuir colaborador e assinatura ativa. O carimbo prova a passagem pelo comando, sem provar a entrega ao aparelho. `app/chamados/push_utils.py:11-27,64-86`, `app/docs/BACKLOG.md:3143`.

### O que se fecha

| Registro | Alteração |
|---|---|
| `app/core/juizes.py:328` | Registrar `_F9` em `JUIZES['feriado/prazo']`, apontando para `core/feriados.py::dia_util`. |
| `app/core/juizes.py:378` | Retirar `_F9`, “o que e dia util?”, de `SEM_JUIZ`. |
| `app/core/juizes.py:520` | Retirar o pendente do escalonamento. |
| `app/core/juizes.py:772` | Retirar o juiz `dias_uteis_decorridos` da família tela. |
| `app/core/juizes.py:1601,1644` | Registrar a camada 1 do novo juiz e retirar a classificação do uniforme. |
| `app/core/juizes.py:1656` | Declarar a composição de `dia_util` com `eh_feriado`, conforme o contrato proposto. |
| `app/docs/BACKLOG.md:3413` | Fechar FERI-11. |
| `app/docs/PENDENTES_RONALD.json:622-629` | Fechar `janela-comercial-pelo-feriado`, de 24/09, marcando `respondido` e a data do fechamento. |

O registro de 24/09 está hoje com `estado: sem-motivo` e `respondido_em: null`. Seu fechamento tem formato previsto em `bin/tests/test_avais_na_mesa.sh:24-35`.

Placar esperado:

- Feriado/prazo: autoridades **6 → 7**, perguntas sem juiz **2 → 1**, pendentes **11 → 10**. `app/core/juizes.py:322-329,375-378,500-520`.
- Tela: autoridades **14 → 13**. `app/core/juizes.py:756-776`.
- Total de autoridades declaradas permanece igual. `app/docs/MAPA-JUIZES.md:203-206`.

### Selos que caem ou precisam acompanhar

| Selo | Acerto |
|---|---|
| `app/ponto/tests/test_contract_juiz_feriado.py:32` | Cai. Trocar o número de perguntas sem juiz de 2 para 1. |
| `app/ponto/tests/test_contract_juiz_feriado.py:37` | Cai se a impressão antiga sumir e o pendente permanecer. |
| `app/ponto/tests/test_contract_juiz_feriado.py:82-86` | Preservar a leitura de `feriados_de` e ampliar a prova para exigir a delegação a `dia_util` nos três lugares. |
| `app/core/tests/test_piramide_dos_juizes.py:54-63` | Exige camada e composição coerentes. |
| `app/core/tests/test_piramide_dos_juizes.py:127-135` | Cai ao retirar o juiz do uniforme. Substituir sua asserção pela camada de `_F9`. |
| `bin/tests/test_juiz_novo_tem_corte.sh:52-68` | Exige o literal `corte Ronald: juiz dia_util nasce` em `CORTES.md`. |
| `app/core/tests/test_contract_fuso_uma_fonte.py:60-64` | Impede escrever outro fuso fixo no comando. |
| `app/core/tests/test_contract_feriado.py:47-70` | Impede consultar `Feriado.objects` fora do dono. |
| `bin/tests/test_mapa_juizes.sh:53` | Exige a nova autoridade no mapa. |
| `app/core/tests/test_selo_diagrama_do_codigo.py:44-57,167-176` | Exige os documentos derivados coerentes com o código. |

O corte literal está autorizado no anexo. Na cópia, encontrei sua referência no ADR, mas o literal do nascimento ainda precisa alcançar a fonte `CORTES.json` e o `CORTES.md` gerado. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-11`, `bin/gerar_cortes.py:23-24`, `app/docs/LEIS.md:69`.

O teto de pendentes da família já aceita sua redução. Não precisa mudar. `app/ponto/tests/test_contract_juiz_feriado.py:96-111`.

Os testes acima foram avaliados por leitura. Execução [nao verificado]. [nao verificado]

## 4. A medida

| Unidade | Mudança esperada pela regra |
|---|---|
| Dias úteis do mês | 0 de diferença |
| Valor estimado de VT e VA | R$ 0 de diferença |
| Prazo de uniforme | 0 dias de diferença |
| Caso de origem | 0 → 1 aviso N4 para uma disputa de um colaborador |

Fontes: `app/colaboradores/models.py:979-985,1152-1164`, `app/inteligencia/views.py:83-88`, `app/colaboradores/services/uniformes.py:264-267`, `x_1_aval.txt:5,19` (anexo fornecido).

Quantidade real de chamados, colaboradores e avisos afetados em produção [nao verificado].

### Sonda de produção proposta

A consulta mede os candidatos elegíveis do N4 em um mesmo instante, incluindo silêncio, idade, disputa aberta e ausência do carimbo N4. Reproduz o universo de `app/ponto/management/commands/escalonar_chamados_supervisao.py:44-59,90-91,169-178` e o limite de `app/chamados/catalogo/motor.py:79`.

```python
from datetime import timedelta
from django.db.models import Exists, OuterRef
from django.utils import timezone
from chamados.catalogo.motor import COBRANCA, ESCALONAMENTO_MIN_N3
from chamados.models import ChamadoColaborador, DisputaSupervisao
from core.feriados import eh_feriado

agora = timezone.now()
local = timezone.localtime(agora, timezone.get_default_timezone())
antes = agora.weekday() < 5 and 8 <= agora.hour < 18
depois = (
    local.weekday() < 5 and 8 <= local.hour < 18
    and not eh_feriado(local.date())
)

qs = ChamadoColaborador.objects.filter(
    area="supervisao",
    modulo_origem="disputa_supervisao",
    status_local__in=COBRANCA,
    criado_em__lte=agora - timedelta(minutes=ESCALONAMENTO_MIN_N3),
).exclude(silenciado_ate__gt=agora).filter(
    Exists(DisputaSupervisao.objects.filter(
        chamado_id=OuterRef("pk"), fechada_em__isnull=True
    ))
)

pessoas = [
    cid for cid, marca in qs.values_list(
        "colaborador_id", "contexto_json__escalado_n4_comercial"
    ) if not marca
]

print({
    "elegiveis": len(pessoas),
    "avisos_antes": len(pessoas) if antes else 0,
    "avisos_depois": len(pessoas) if depois else 0,
    "chamados_diferentes": len(pessoas) if antes != depois else 0,
    "colabs_diferentes": len(set(pessoas)) if antes != depois else 0,
})
```

Depois da construção, a sonda deve chamar a função real nova para obter `depois`. Só publica os agregados. A reconstrução histórica de avisos efetivamente entregues depende de dados indisponíveis nesta leitura. [nao verificado]

## 5. BRIEF para o construtor

**OBRA:** PIRAMIDE-DOS-JUIZES — lote 3. Teto de 35 linhas de produto e 70 de teste. Duas voltas. `x_1_aval.txt:15` (anexo fornecido). [nao verificado]

### leitores:

```text
app/colaboradores/models.py:979 — custo mensal de VT
app/colaboradores/models.py:1152 — calendário mensal
app/colaboradores/views.py:2492 — linhas de transporte
app/inteligencia/views.py:83 — VA mensal por ativos
app/inteligencia/views.py:176 — painel financeiro
app/inteligencia/views.py:458 — detalhe financeiro
app/colaboradores/services/uniformes.py:264 — prazo do uniforme
app/colaboradores/services/uniformes.py:283 — leitura em lote dos pedidos
app/colaboradores/services/uniformes.py:310 — pílula Uniformes
app/colaboradores/views_uniformes.py:51 — lista, histórico e PDF
app/core/views_campo_uniformes.py:23 — gestão de campo
app/ponto/management/commands/escalonar_chamados_supervisao.py:169 — N4
app/chamados/services/fila.py:181 — contador do N1
app/config/crons.py:425 — execução a cada cinco minutos
```

### escritores:

```text
app/core/feriados.py:70 — novo juiz apoiado no alcance existente
app/colaboradores/models.py:1152 — delegar o predicado mensal
app/colaboradores/services/uniformes.py:7 — retirar declaração antiga do juiz
app/colaboradores/services/uniformes.py:264 — delegar o predicado do intervalo
app/ponto/management/commands/escalonar_chamados_supervisao.py:24 — janela N4
app/ponto/management/commands/escalonar_chamados_supervisao.py:178 — manter porta do carimbo
app/core/juizes.py:328 — inscrição da nova autoridade
app/core/juizes.py:378 — baixa de SEM_JUIZ
app/core/juizes.py:520 — baixa de FERI-11
app/core/juizes.py:772 — saída do juiz do uniforme
app/core/juizes.py:1644 — acertar camada e composição
```

### decisoes:

- Segunda a sexta sem feriado aplicável dá verdadeiro. `x_1_aval.txt:8` (anexo fornecido).
- Sem município, apenas feriado nacional impede o dia útil. `app/core/feriados.py:101-105`.
- Um feriado no sábado não reduz a contagem de segunda a sexta. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:31-33`.
- O mês inclui suas duas extremidades. `app/colaboradores/models.py:1162-1164`.
- O prazo de uniforme exclui o dia do pedido e inclui o dia final útil. `app/docs/CORTES.md:3866`.
- Entrega e recusa congelam a contagem no último passo. `app/colaboradores/services/uniformes.py:298-300`.
- Segunda às 16h de Brasília, disputa elegível de cinco horas, dispara N4. `x_1_aval.txt:5` (anexo fornecido).
- Feriado nacional suspende N4 até a próxima janela útil. `app/docs/PENDENTES_RONALD.json:624`.
- A conversão de fuso pertence à janela N4. `x_2_conferencia.md:20-35` (anexo fornecido).
- N1, N2, N3 e N5 conservam prazo, idade e carimbos. `app/ponto/management/commands/escalonar_chamados_supervisao.py:97-194`.

### RED e defeitos a plantar

Os nomes abaixo são propostas de testes, ainda por escrever. [nao verificado]

| Teste | Defeito que deve pegar | [nao verificado]
|---|---|
| Janela Brasília, incluindo 07h59, 08h, 17h59 e 18h. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24` | Restaurar UTC ou incluir 18h. |
| Feriado nacional suspende N4 e segunda útil libera. `app/ponto/management/commands/escalonar_chamados_supervisao.py:169` | Ignorar feriado nacional. |
| Feriado estadual ou municipal permite N4. `app/core/feriados.py:57` | Tratar todo feriado como nacional. |
| Duas disputas na mesma execução, um carregamento do feriado. `app/ponto/management/commands/escalonar_chamados_supervisao.py:53` | Consultar feriado por disputa. |
| N5 sai em feriado e os carimbos restantes conservam o instante original. `app/ponto/management/commands/escalonar_chamados_supervisao.py:185-194` | Aplicar a janela comercial aos outros níveis. |
| Mês com feriados e uma consulta ao período. `app/colaboradores/tests/test_dia_util_pelo_feriado.py:25-40` | Consultar feriado por dia ou descontar sábado. |
| Uniforme em intervalo de vários dias, com conjunto carregado vazio. `app/colaboradores/tests/test_uniformes.py:158` | Reconsultar feriados ou contar o dia do pedido. |
| Os três leitores efetivamente chamam `dia_util`. `app/ponto/tests/test_contract_juiz_feriado.py:82` | Restaurar qualquer uma das três decisões próprias. |
| Nova inscrição e retirada das antigas. `app/core/tests/test_piramide_dos_juizes.py:127` | Omitir camada, recriar juiz duplicado ou conservar a inscrição antiga. |

Preservar ainda os testes do lote 1, de uniformes, de SLA e da eleição da disputa do N3. `app/inteligencia/tests/test_piramide_lote1.py:70-100`, `app/colaboradores/tests/test_uniformes.py:294-317`, `app/chamados/tests/test_sla_pelo_juiz.py:78-96`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:570-590`.

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/core/feriados.py` | 6 | |
| `app/colaboradores/models.py` | 6 | |
| `app/colaboradores/services/uniformes.py` | 2 | |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py` | 7 | |
| `app/core/juizes.py` | 5 | |
| `app/ponto/tests/test_contract_juiz_feriado.py` | | 9 |
| `app/core/tests/test_piramide_dos_juizes.py` | | 1 |
| `app/colaboradores/tests/test_dia_util_pelo_feriado.py` | | 8 |
| `app/colaboradores/tests/test_uniformes.py` | | 7 |
| `app/chamados/tests/test_porta_chamado_ciclo.py` | | 42 |
| **Total estimado** | **26/35** | **67/70** |

Estimativa de construção [nao verificado]. A classe de teste do comando já oferece uma montagem de disputa aberta com idade controlada, aproveitável dentro do teto. `app/chamados/tests/test_porta_chamado_ciclo.py:439,469-484`.

Documentos do marco acompanham pelas fontes e geradores existentes: `CORTES.json`, `CORTES.md`, `PENDENTES_RONALD.json`, `MAPA-JUIZES.md`, `MAPA.md`, `ARQUITETURA.mmd` e `BACKLOG.md`. `app/docs/LEIS.md:134`, `bin/gerar_cortes.py:23-24`, `bin/gerar_mapa_juizes.py:66`, `bin/gerar_backlog.py:145`, `app/core/management/commands/gerar_diagrama.py:1551-1563`.

## 6. Perguntas de lei

**Nenhuma questão de lei pendente para este lote.**

- L-002 manda compartilhar a autoridade. `app/docs/LEIS.md:60`.
- L-011 exige o corte literal do novo juiz, já fornecido no aval. `app/docs/LEIS.md:69`.
- L-060 e L-101 permitem conservar o papel de alerta do comando. `app/docs/LEIS.md:96,129`, `app/config/crons.py:2404`.
- L-110 manda estabelecer os resultados esperados pela regra. `app/docs/LEIS.md:138`.
- O corte de Uniformes resolve início, término e alcance municipal do prazo. `app/docs/CORTES.md:3866`.
- O aval novo abre expressamente esta exceção à P4 fechada. `x_1_aval.txt:11` (anexo fornecido).

O lote é mão única. Segue com RED, defeitos plantados, verificador Codex, suíte do comboio e opus final com APROVA-DIFF. `CLAUDE.md:164-177`, `.claude/skills/codex-e-agentes/SKILL.md:27-35`.

**Aviso ao Ronald previsto para o pouso:** a janela do aviso comercial ao DP passa a funcionar das 8h às 18h de Brasília, em dias úteis nacionais. As contas de VT, VA e prazo de Uniformes conservam seus valores. Número real de pessoas atingidas e entrega dos pushes [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado nesta leitura. O hash informado não pôde ser conferido por Git, pois a cópia não contém o repositório. [nao verificado]

## 02/01 01:51 · sessao f53f3fc19e70 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: RED das oito delegações e medida na sombra | onde: app/folha/export.py:91

A unificação cabe no teto. Das nove consultas, oito já concordam na resposta de datas. A Folha pode passar a selecionar um registro antigo com data final anterior à inicial. Esse registro continua produzindo zero dias e zero minutos. `app/ponto/turnos.py:3027-3032`, `app/folha/export.py:91-123`.

Quantidade atual desses registros e impacto efetivo em produção [nao verificado].

## 1. Os nove lugares

A autoridade escolhida pelo aval é `_q_cobertura`, de `app/ponto/turnos.py:3027`.

### Tabela de hoje → depois

Cada célula mostra se a consulta seleciona a ausência, considerando satisfeitas suas condições de tipo, situação e colaborador.

- **Sim/Sim** significa que seleciona antes e depois.
- **Não/Sim** significa que passa a selecionar.
- Para as consultas de um dia, considere a janela `[dia, dia]`.
- No caso invertido, considere o início dentro da janela e o fim anterior ao começo dela.

| Lugar | Dia único dentro | Range fechado intersecta | Em aberto permitido | Invertido | Início = fim da janela | Fim = início da janela |
|---|---|---|---|---|---|---|
| `_q_cobertura`, `turnos.py:3027` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_do_periodo`, `turnos.py:2745` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencia_cobre`, `turnos.py:2760` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `afastamentos_no_dia`, `turnos.py:2973` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_sobrepostas`, `turnos.py:3075` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_vigentes`, `turnos.py:3629` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `ausencias_na_janela`, `folha/export.py:75` | Sim/Sim | Sim/Sim | Sim/Sim | **Não/Sim** | Sim/Sim | Sim/Sim |
| `_ausencias_da_janela`, `precedencia.py:291` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |
| `absenteismo`, `relatorios/views.py:190` | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim | Sim/Sim |

Referência comum para as nove respostas após a cura. `app/ponto/turnos.py:3027-3032`.

Uma ausência sem data final, de tipo que não admite duração indeterminada, cobre somente a data inicial. Se começou antes da janela, todas as nove a excluem. `app/ponto/turnos.py:3027-3032`.

### O que cada lugar guarda

| Lugar | Responsabilidade própria |
|---|---|
| `_q_cobertura` | Fornece o predicado de datas. Já é o juiz escolhido. `app/ponto/turnos.py:3027` |
| `ausencias_do_periodo` | Todas as ausências pelo efeito pedido. `app/ponto/turnos.py:2745` |
| `ausencia_cobre` | Uma vencedora, maior data inicial e maior PK. `app/ponto/turnos.py:2760-2781` |
| `afastamentos_no_dia` | Tipo INSS, efeito e universo de colaboradores. `app/ponto/turnos.py:2971-2998` |
| `ausencias_sobrepostas` | Não rejeitadas, exclusão dos PKs pedidos, ordem crescente por data e PK. `app/ponto/turnos.py:3094-3106` |
| `ausencias_vigentes` | Todos os estados, com filtro opcional por colaborador. `app/ponto/turnos.py:3644-3653` |
| `ausencias_na_janela` | Tipos solicitados, aprovadas, ordem por data. `app/folha/export.py:90-97` |
| `_ausencias_da_janela` | Colaboradores solicitados, não rejeitadas, ordem por data. `app/ponto/precedencia.py:291-299` |
| `absenteismo` | Aprovadas, mês civil, empresa, praça, agregação por pessoa e tipo, dias limitados até hoje. `app/relatorios/views.py:203-224` |

### O caso do dado antigo

Exemplo pela regra escolhida, com janela de 21/12 a 20/01.

| Ausência | Consulta antiga da Folha | Juiz | Dias efetivos |
|---|---|---|---|
| 25/12 a 20/12 | Exclui | Inclui | 0 |
| 25/12 a 22/12 | Inclui | Inclui | 0 |
| 25/12 a 25/12 | Inclui | Inclui | 1 |

`app/folha/export.py:91-97`, `app/ponto/turnos.py:3027-3032,3056-3072`.

**A distinção é importante.** O teste do robô exige expressamente que a seleção preserve o início de uma ausência invertida. O teste da Folha exige que sua expansão devolva zero dias. Os dois contratos estão escritos e devem permanecer. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

### Lugares já curados

- Cobertura individual e carga coletiva. `app/ponto/turnos.py:3022,3564`.
- Calculador de pontualidade. `app/ponto/calculador/pontualidade.py:27`.
- Carga de perguntas vivas do robô. `app/chamados/services/carga_pergunta_viva.py:100,105`.

Há ainda perguntas de datas fora das nove autorizadas, relativas a trilha de decisão, alteração de insumos e pré-seleção de candidatos. `app/ponto/services/dia_decidido.py:618`, `app/ponto/services/cartorio.py:414`, `app/ponto/services/vigia_ausencia_veredito.py:48`.

## 2. Arquivos de produto

A construção pode ficar em quatro arquivos.

| Arquivo | Mudança proposta |
|---|---|
| `app/ponto/turnos.py:2753` | Cinco funções passam a usar `_q_cobertura`. |
| `app/folha/export.py:87` | Importação local e delegação da consulta. |
| `app/ponto/precedencia.py:291` | Importação local e delegação da consulta. |
| `app/relatorios/views.py:202` | Importação local e delegação da consulta. |

**Dispensa mudança em `models.py`, motor e migration.** A validação de intervalo invertido já existe no `save` da ausência. O juiz de datas existente devolve um `Q` componível com o mesmo `QuerySet`. `app/ponto/models.py:935-942`, `app/ponto/turnos.py:3027-3032`.

Cada chamada mantém a avaliação atual de sua consulta. O catálogo de tipos em aberto permanece dinâmico, com o cache existente. `app/ponto/catalogo/ausencias.py:269-286,398-415,435-440`.

## 3. Leitores, selos e outras obras

O censo de leitores está no brief abaixo.

### Testes existentes [nao verificado]

| Teste | Contrato que protege | [nao verificado]
|---|---|
| `app/ponto/tests/test_ausencias_vigentes.py:54-74` | Vigência e filtro por colaborador. |
| `app/ponto/tests/test_ausencia_cobre_para.py:35-68` | Aprovação para Folha e suspensão da cobrança. |
| `app/ponto/tests/test_selo_b5s_desempate_ausencia.py:53-112` | Desempate por data e PK. |
| `app/ponto/tests/test_afastado_hoje.py:46-69` | Range aberto e afastamento. |
| `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:272-307` | Sobreposição nas duas pontas e veto por registro. |
| `app/ponto/tests/test_ausencia_coerencia.py:38-42` | Veto ao cadastro de intervalo invertido. |
| `app/folha/tests/test_r8_datas_invariantes.py:45-48` | Expansão vazia do intervalo invertido. |
| `app/ponto/tests/test_aus_espelho_2.py:47-50` | Absenteísmo pela expansão em dias. |
| `app/folha/tests/test_falta_coberta_por_abono.py:216,253` | Reuso de cobertura, consultas e absenteísmo. |
| `app/chamados/tests/test_e3_c8b_sem_banco.py:300-312,363-380` | Carga coletiva, custo e intervalo invertido. |
| `app/relatorios/tests/test_pdf_nao_calcula.py:35,116-119` | PDF como leitor. |

Nenhum teste existente identificado exige alteração de sua resposta esperada para a delegação proposta. A execução da suíte permanece [nao verificado]. [nao verificado]

A lista já declara `ausencia_cobre` e `cobertura_ausencia_periodo`. `_q_cobertura` continua como auxiliar comum, sem juiz novo na lista. `app/core/juizes.py:199-200,266`.

### Arquivo em possível conflito

- **`app/ponto/turnos.py`**, destinado também à obra DIA-DA-BATIDA-JUIZ-UNICO. O último estado localizado dessa obra diz congelada. `app/docs/CORTES.md:3525`, `app/docs/BACKLOG.md:1951`.
- **`app/folha/export.py`**, também relacionado à PILHA-DA-BATIDA-RECALCULO-INLINE. `app/docs/RELATO.md:2967`, `app/docs/BACKLOG.md:827`.

A posse atual desses arquivos por construtores está [nao verificado]. Vale a reserva pelo arquivo em comum. `.claude/skills/raias-e-pouso/SKILL.md:36-38`.

## 4. Medida

| Número | Resultado esperado pela leitura | Produção |
|---|---|---|
| Registros adicionais na consulta da Folha | Somente invertidas iniciadas na janela e terminadas antes dela. `app/folha/export.py:91-97` | [nao verificado] |
| Pessoas com diferença de dias de ausência | Zero. `app/ponto/turnos.py:3056-3072` | [nao verificado] |
| Minutos de falta diferentes | Zero. `app/folha/export.py:117-128,161-172` | [nao verificado] |
| Dias descontados ou abonados diferentes | Zero. `app/folha/export.py:230-269` | [nao verificado] |
| TXT e retidos diferentes | Meta zero. `app/folha/management/commands/simular_folha.py:163-230` | [nao verificado] |
| Total de ausências invertidas | Contar. `app/ponto/models.py:936` | [nao verificado] |

### Consulta de leitura para produção

Proposta em ORM Django, dentro do tenant. Usa os limites reais das competências de cada empresa e retorna somente contadores. `app/ponto/janelas.py:66-84`, `app/ponto/services/fechamento.py:1910-1943`.

```python
from collections import Counter
from django.db.models import F, Q
from django.utils import timezone
from colaboradores.models import Empresa
from ponto.models import Ausencia, FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto.turnos import _q_cobertura, dias_da_ausencia
from ponto.services.fechamento import (
    GUARDA_COMPETENCIA, marcos_da_competencia,
)
from ponto.services.he_pendente_lavrado import competencias_a_lavrar

invertidas = Ausencia.objects.filter(data_fim__lt=F('data'))
print("invertidas", invertidas.count())
print("pessoas", invertidas.order_by()
      .values('colaborador_id').distinct().count())

def dias(qs, ini, fim):
    return Counter(
        (cid, dia, tipo)
        for cid, tipo, inicio, final in qs.order_by().values_list(
            'colaborador_id', 'tipo', 'data', 'data_fim')
        for dia in dias_da_ausencia(tipo, inicio, final, ini, fim)
    )

registros_novos, pessoas_novas = set(), set()

for emp in Empresa.objects.filter(ativa=True):
    comps = set(competencias_a_lavrar(emp, timezone.localdate()))
    comps.update(FechamentoMensal.objects.filter(
        colaborador__empresa_id=emp.pk
    ).order_by().values_list('mes', 'ano').distinct())

    for mes, ano in sorted(comps):
        m = marcos_da_competencia(emp.pk, mes, ano)
        if ((mes, ano) in GUARDA_COMPETENCIA or m['exportada']
                or m['trancada'] or m['holerite_publicado']):
            continue

        ini, fim = janela_fechamento(mes, ano, emp)
        base = Ausencia.objects.filter(
            colaborador__empresa_id=emp.pk, status='aprovada')

        velho = Q(data__lte=fim) & (
            Q(data_fim__gte=ini)
            | Q(data_fim__isnull=True, data__gte=ini)
            | Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)
        )
        novo = _q_cobertura(ini, fim)
        extras = base.filter(novo).exclude(velho).order_by()

        pares = list(extras.values_list('pk', 'colaborador_id'))
        registros_novos.update(pk for pk, cid in pares)
        pessoas_novas.update(cid for pk, cid in pares)

        a = dias(base.filter(velho), ini, fim)
        b = dias(base.filter(novo), ini, fim)
        delta = (a - b) + (b - a)

        print(emp.pk, mes, ano,
              "registros adicionais", len(pares),
              "pessoas adicionais", len({cid for pk, cid in pares}),
              "dias antes/depois", sum(a.values()), sum(b.values()),
              "dias diferentes", sum(delta.values()),
              "pessoas com dias diferentes",
              len({k[0] for k in delta}))

print("total registros adicionais", len(registros_novos))
print("total pessoas adicionais", len(pessoas_novas))
```

A consulta reproduz a seleção anterior e a compara com o juiz existente. O universo usa as competências mantidas vivas e as existentes no fechamento. Competências abertas sem registro fora desse universo [nao verificado]. `app/folha/export.py:91-97`, `app/ponto/services/he_pendente_lavrado.py:330-345`.

### Prova na sombra

Na mesma fotografia do banco e no mesmo instante, rodar as duas revisões.

1. Comparar os dias por pessoa, tipo e multiplicidade usando as funções reais da Folha. `app/folha/export.py:230-269`.
2. Comparar cobertura vencedora por dia, inclusive para cobrança e Folha, e a lista de ausências inteiras. `app/ponto/turnos.py:2733-2742,2961-2964,3001-3024`.
3. Derivar a Folha com `recalcular_fechamento_mes(somente_leitura=True, retornar_objeto=True, agora=instante)`, para cada competência aberta. `app/ponto/services/fechamento.py:654-680`.
4. Comparar todas as linhas do TXT, incluindo multiplicidade, e os retidos com motivo, horas e prontidão. Publicar contadores e hashes. `app/folha/management/commands/simular_folha.py:65-92,124-155,163-230`.

O modo `instantaneo` existente mede a competência corrente. A sonda precisa repetir essa mesma leitura nas demais competências abertas. `app/folha/management/commands/simular_folha.py:95-100`.

## 5. Brief para o construtor

```text
leitores:
app/ponto/turnos.py:3022 — cobertura individual
app/ponto/turnos.py:3119 — sobreposição singular
app/ponto/turnos.py:3564 — cobertura coletiva
app/ponto/turnos.py:3625 — mesa de ausências do DP
app/ponto/views.py:1698,2243 — telas de ausência
app/colaboradores/views.py:3278 — tela de afastados
app/colaboradores/services/calendario.py:767,815 — calendário
app/colaboradores/services/situacao_exibida.py:49,66 — situação exibida
app/inteligencia/views.py:126,528 — painéis
app/relatorios/views.py:214,468 — absenteísmo e afastados
app/relatorios/cartao_pela_celula.py:146,335 — cartão
app/ponto/services/espelho.py:616,622 — espelho
app/folha/services/rescisao.py:142,163 — rescisão
app/folha/services/rescisao_txt.py:145 — TXT da rescisão
app/folha/export.py:156,230,239 — parcelas e dias da Folha
app/ponto/services/fechamento.py:891,933,1181 — fechamento
app/ponto/calculador/pontualidade.py:27,60 — cálculo
app/ponto/services/credito_parcial.py:28 — crédito parcial
app/ponto/services/efeito_ausencia.py:47 — efeito financeiro
app/api/views.py:1577 — aplicativo
app/api/views_mensageria.py:754,1049,1262 — robô
app/chamados/services/carga_pergunta_viva.py:100,105 — lote do robô
app/chamados/juizes.py:566,2074 — cobrança
app/chamados/services/materializacao.py:83,1375,1401 — materialização
app/chamados/services/silencio_ausencia.py:67 — silêncio
app/chamados/services/vigia_fio.py:270 — vigia
app/ponto/services/ausencia.py:578,625,818,1326 — portas
app/ponto/services/checar_ausencia.py:41 — conflito
app/ponto/services/veredito_celula.py:667 — veredito
app/ponto/portas/celula.py:1076 — ato humano
app/ponto/services/cartorio.py:1612 — cartório
app/ponto/precedencia.py:323,350,561 — fatos e veto
app/escala/servico_jornada.py:347 — jornada
app/escala/services/previsto_cego.py:146 — previsto
app/ponto/management/commands/detectar_ausencias.py:843 — cron
app/ponto/management/commands/processar_alertas_turno.py:97 — cron
app/ponto/management/commands/processar_alertas_avancados.py:123 — cron
app/ponto/management/commands/reconciliar_grade.py:400 — cron da manhã
app/ponto/management/commands/vigia_b5_ausencia.py:68 — vigia da manhã
app/chamados/management/commands/auditar_invariantes_chamados.py:165,654,671,1499 — auditoria
app/config/crons.py:418,529,697,743,608 — agenda dos comandos
app/core/juizes.py:199,200,266 — declaração dos juízes
app/core/tests/test_piramide_dos_juizes.py:45 — guarda
app/docs/MAPA-JUIZES.md:63 — documentação
app/docs/RELATORIOS-PLANO.md:51,71 — relatório de afastados

escritores:
app/ponto/turnos.py:2745,2760,2973,3075,3629 — delegar ao Q
app/folha/export.py:75 — delegar ao Q
app/ponto/precedencia.py:291 — delegar ao Q
app/relatorios/views.py:190 — delegar ao Q
app/ponto/tests/test_ausencias_vigentes.py:74 — matriz e delegação
app/folha/tests/test_r8_datas_invariantes.py:45 — proteção do legado
app/folha/tests/test_falta_coberta_por_abono.py:253 — delegação da tela
```

### decisoes:

- Dia único sem fim, de tipo sem duração indeterminada, ocupa sua data inicial. `app/ponto/turnos.py:3027-3032`.
- Range fechado toca o período nas duas bordas, inclusive. `app/ponto/turnos.py:3031`.
- Range aberto toca os dias posteriores ao início quando o tipo autoriza. `app/ponto/catalogo/ausencias.py:435-440`.
- Intervalo invertido iniciado na janela entra na seleção e expande para zero dias. `app/ponto/turnos.py:3027-3032,3056-3072`.
- Ausência aguardando decisão suspende a cobrança e só cobre a Folha quando aprovada. `app/ponto/turnos.py:2733-2742`.
- Havendo empate de cobertura, vence o maior par `(data, pk)`. `app/ponto/turnos.py:2770-2781`.
- Sobreposição devolve todas as linhas válidas, respeitando as exclusões pedidas. `app/ponto/turnos.py:3094-3106`.
- Absenteísmo conserva as ocorrências e os dias por tipo, inclusive atraso e saída antecipada. `app/relatorios/views.py:214-224`, `app/docs/CORTES.md:4215`.

### Testes vermelhos a construir primeiro [nao verificado]

- **RED 1:** substituir `_q_cobertura` em teste por `Q(pk__in=[])` e exigir que todos os sete leitores de consultas devolvam vazio, provando a delegação. `app/ponto/turnos.py:3027`, `app/folha/export.py:75`, `app/ponto/precedencia.py:291`.
- **RED 2:** fazer o mesmo pela rota de absenteísmo com uma ausência aprovada na janela e exigir relatório vazio. `app/relatorios/views.py:190-224`.
- **RED 3:** cadastrar intervalo válido em banco de teste e simular legado invertido por `QuerySet.update`; exigir que a Folha selecione o registro e devolva zero dias e zero minutos. `app/folha/export.py:91-128`.

Acrescentar à matriz os seis casos de datas, dois controles externos à janela, aberto de tipo proibido, estados, tipo INSS e desempate. `app/ponto/turnos.py:2733-2781,2971-2998,3027-3032`.

### Defeitos a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Restaurar a consulta própria de qualquer dos oito leitores | RED 1 ou RED 2 |
| Restaurar a seleção antiga da Folha | RED 3 |
| Trocar uma borda inclusiva por exclusiva | Matriz de datas |
| Tratar qualquer ausência sem fim como aberta | `test_ausencias_vigentes.py:67` |
| Excluir o início de uma ausência invertida | `test_e3_c8b_sem_banco.py:363` |
| Dar um dia de Folha à ausência invertida | `test_r8_datas_invariantes.py:45` |
| Permitir pendente na Folha | `test_ausencia_cobre_para.py:35` |
| Inverter o desempate | `test_selo_b5s_desempate_ausencia.py:90` |
| Perder uma ponta de sobreposição | `test_bo_atestado_range_absolve_tudo.py:283` |
| Aumentar consultas por dia ou pessoa | `test_falta_coberta_por_abono.py:216`, `test_e3_c8b_sem_banco.py:300` |

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/turnos.py` | 10 | |
| `app/folha/export.py` | 5 | |
| `app/ponto/precedencia.py` | 3 | |
| `app/relatorios/views.py` | 3 | |
| `app/ponto/tests/test_ausencias_vigentes.py` | | 60 |
| `app/folha/tests/test_r8_datas_invariantes.py` | | 10 |
| `app/folha/tests/test_falta_coberta_por_abono.py` | | 15 |
| **Estimativa** | **21/40** | **85/90** |

Estimativa de construção [nao verificado].

Duas voltas. RED antes, defeitos plantados, guarda da pirâmide, verificador, suíte do comboio e leitura final no opus. `CLAUDE.md:22-23,39-45`, `.claude/skills/cura-e-selos/SKILL.md:13-19,50-54`, `bin/mao_unica.py:25-28`.

## 6. Perguntas de lei

**Nenhuma pergunta de lei impede este lote.** O aval escolheu o predicado, e os testes existentes respondem ao caso do intervalo invertido. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

Li L-089, L-092, L-110, L-114 e L-117, os cortes FALTA-COM-ABONO e PARCIAL-NAO-E-DIA, e a decisão de composição da pirâmide. `app/docs/LEIS.md:123,127,138,140,159`, `app/docs/CORTES.md:3383-3387,4214-4217`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:43-48`.

Se a sombra mostrar mudança em direito, cobrança, folha ou valor, o aval fornecido exige segurar o lote. `CLAUDE.md:29-32`.

**Limites desta leitura:** o arquivo físico `x_1_aval.txt` não foi localizado, usei o anexo fornecido. O hash Git e os números de produção permanecem [nao verificado]. Um auxiliar relatou duas janelas de leitura acima da dieta, de 173 e 146 linhas, cujos arquivos exatos estão [nao v

[truncado em 20000 de 20054 caracteres]

## 02/01 01:49 · sessao 985ea41c896e · - · - · origem=Ronald (tmux)

As cinco funções podem sair do registro mantendo seus leitores e resultados. A guarda exige limpar cinco camadas, dez composições e o limite de `tarefa_do_dia` para `abono_oferecido_no_dia`. `app/core/juizes.py:1556-1557,1575,1643,1645,1701-1704,2089-2112,2690-2702`.

- A lista histórica perde apenas `resumo_atestados`. `bin/tests/juizes_antes_da_trava.txt:43`.
- Os dois prazos preservam seus cadastros e o selo que verifica delegação dos crons. `app/config/crons.py:2182-2183,2308-2311`; `bin/tests/test_papel_prazo_nao_deriva.sh:260-266,335-341`.
- O teste de composição e os espelhos fixos precisam acompanhar a retirada. `app/core/tests/test_piramide_dos_juizes.py:52-61,127-135`; `app/escala/tests/test_contract_juiz_escala.py:164-169`.
- A declaração de `dia_do_fato` também exige adaptar o teste de três limites de `cobranca_orfa` e o teste de divisão intermediária. `app/core/tests/test_piramide_dos_juizes.py:65-91`.
- Os selos de mapa e arquitetura exigem regeneração documental. `app/core/tests/test_selo_diagrama_do_codigo.py:44-47`; `bin/tests/test_mapa_juizes.sh:53`.
- Medida estrutural atual feita em memória: 108 perguntas, 95 autoridades, 106 classificações, 220 composições, 33 limites e 237 pendentes. A retirada de cinco funções e declaração de duas produz 105 perguntas e 92 autoridades. `app/core/juizes.py:191,1538,1658,2139`.

Nenhum arquivo foi alterado. Os testes de execução não foram rodados, pois Django não está disponível na cópia. [nao verificado]

_3359 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
