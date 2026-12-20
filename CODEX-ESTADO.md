# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 02:12** · publicado em **20/12/2026 02:11** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 02:12 · sessao a9547ec18e1f · A4-PUSH-E-BOTAO-DA-ESPERA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: colher a volta e registrar a fila | onde: app/ponto/services/ausencia.py:987

## 1. Chamadores e estados

Há dois chamadores de produção no código.

- PWA, `submeter_ausencia`. Cria ou reabre a ausência e chama o serviço. `app/ponto/views.py:2682`, `:2693`.
- API, `api_ausencias`. Chama o serviço somente após criação nova. Reenvios e reaberturas com `_criada=False` saem antes. `app/api/views.py:1784`, `:1819`, `:1827`.

Ambos deixam a escolha do estado inicial para `estado_inicial`. `app/ponto/services/ausencia.py:618`, `:629`, `:1087`.

| Estado | Corpo do push | Veredito | [nao verificado]
|---|---|---|
| `aguardando_documento` | Aguardando documento. | Verdadeiro. Documento exigido e ausente. |
| `aguardando_decisao` | Aguardando decisao do DP. | Verdadeiro. Documento presente ou dispensado. |
| `aprovada` | Aprovada. | Fallback coerente. |
| `rejeitada` | Rejeitada. | Fallback coerente. |
| `pendente` | Pendente. | Fallback legado coberto pelo teste. | [nao verificado]

Fontes: `app/ponto/services/ausencia.py:987`, `:1098`, `app/ponto/services/dia_decidido.py:146`, `app/ponto/models.py:695`, `app/ponto/tests/test_push_diz_a_espera.py:65`.

Os dois primeiros são os estados alcançáveis pelos chamadores examinados. Na PWA, até a reabertura consulta `estado_inicial`. `app/ponto/services/ausencia.py:1542`. A presença de estados legados no banco atual é [nao verificado].

O título, a URL, a chave de deduplicação e o gate `if criado` conferem com o código anterior fornecido. `app/ponto/services/ausencia.py:955`, `:965`, `:986`.

## 2. Censo da palavra de espera

| Leitor ou escritor | Origem | Evidência |
|---|---|---|
| Push do DP | `ESPERA` | `app/ponto/services/ausencia.py:987` |
| Palavra do dia | `ESPERA` | `app/ponto/services/dia_decidido.py:479` |
| Linha do tempo | `ESPERA` | `app/ponto/services/dia_decidido.py:674` |
| Histórico do drawer | Linha do tempo | `app/ponto/views.py:2013`, `app/templates/ponto/partials/painel_ausencia.html:198` |
| Relatório em lote | Linha do tempo | `app/ponto/services/atestados_lote.py:54`, `app/templates/relatorios/atestados_lote.html:79` |
| Grade | Palavra do dia | `app/colaboradores/services/calendario.py:669` |
| Espelho e PDF | Palavra do dia | `app/ponto/services/espelho.py:314`, `app/relatorios/pdf_espelho.py:641` |
| Cabeçalho e irmãos do drawer | `get_status_display` | `app/templates/ponto/partials/painel_ausencia.html:24`, `:112` |
| API do app | `status`, `status_display`, `palavra_dia` | `app/api/views.py:1499`, `:1845` |
| Service worker | `data.body` recebido | `app/static/sw.js:92` |

O transporte do push serializa o corpo recebido diretamente. `app/chamados/push_utils.py:28–32`. O service worker o exibe. `app/static/sw.js:88–99`. A busca pelo texto antigo na cópia não encontrou comparador ou leitor dependente dele. Código do aplicativo nativo fora da cópia e comportamento de versões instaladas [nao verificado].

**FILA 1 — Rótulo paralelo na reversão de rejeição.** Uma falta rejeitada, sem documento, pode voltar para `aguardando_decisao` e receber a mensagem «o DP (o anexo ja esta la)». O anexo pode continuar ausente, pois o tipo dispensa documento. Defeito anterior à obra. `app/ponto/catalogo/ausencias.py:88`, `app/ponto/services/ausencia.py:1105`, `:1542`, `app/ponto/views.py:2738`.

**FILA 2 — Rótulo paralelo na materialização de disputa.** Uma resposta `ATESTADO` materializada sem anexo pode nascer em `aguardando_documento`, embora a descrição gravada diga «Aguarda aprovacao do DP.». `app/chamados/models.py:4676`, `app/chamados/services/materializacao.py:1087–1095`, `app/ponto/services/ausencia.py:1103`. Ocorrência desse caminho em produção [nao verificado].

## 3. Autoridade e import

`ESPERA` é a autoridade da **frase curta**. A autoridade do estado é `estado_inicial` e a máquina de transições. O rótulo completo pertence a `STATUS_CHOICES`. `app/ponto/services/dia_decidido.py:144–149`, `app/ponto/services/ausencia.py:1073–1105`, `app/ponto/models.py:695–710`.

O import reverso de `ABERTAS` em `dia_decidido` também é local. Não há ciclo de inicialização demonstrado. O novo import lê um módulo de apresentação e o acesso ao mapa não acrescenta consulta ORM. `app/ponto/services/ausencia.py:953`, `app/ponto/services/dia_decidido.py:146`, `:506`. Custo cronometrado [nao verificado].

## 4. Histórico

O escritor da chave é `_historico_do_colab`, consumido pelo painel. O leitor HTML é o link da linha 258. O selo passou a conferir precisamente o destino e o rótulo. `app/ponto/views.py:2034`, `:2110`, `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/tests/test_drawer_ausencia_no_molde.py:137–143`.

A rota devolve HTML com os atestados médicos aprovados do ano selecionado. `app/ponto/urls.py:75`, `app/ponto/views.py:3000–3015`, `:3054`, `app/templates/ponto/historico_atestados.html:1–6`.

O selo de PDF verifica botões que anunciam PDF. O smoke da ausência cobre edição e atualização de efeito, sem prova específica do clique em Histórico. `app/core/tests/test_contract_btn_pdf.py:59–90`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:210–219`. Nenhuma referência residual a `pdf_historico_url` foi localizada na cópia.

**FILA 3 — Perda do formulário na navegação.** Alterar `dias_corridos`, trocar para Histórico e clicar no link navega na mesma aba. A troca de guia apenas oculta o formulário, e o link não salva seus valores. O retorno pelo navegador ainda pode recarregar a página. Este comportamento já existia no ramo `pdf_href` do partial. `app/templates/ponto/partials/painel_ausencia.html:148–156`, `:258`, `app/templates/core/_drawer_generico.html:135–149`, `app/templates/core/_btn_pdf.html:35–38`, `app/static/pwa.js:431`. Clique em navegador real [nao verificado].

## 5. Outros avisos ao DP

**FILA 4 — Push paralelo na PWA.** Um atestado novo sem anexo dispara «Aguardando documento.» pelo serviço e também «Nova ausência» com tipo e período pela view. O segundo push tem URL genérica e não atravessa o gate de deduplicação do primeiro. Ambos já existiam antes da obra. `app/ponto/services/ausencia.py:986–989`, `app/ponto/views.py:2693–2698`.

O cron de SLA também pode notificar o DP sobre o chamado de ausência, com texto próprio de prazo estourado. `app/chamados/catalogo/natureza.py:36`, `app/chamados/services/painel.py:188–190`, `app/chamados/management/commands/alertar_chamados_sla.py:48–52`. A cobrança do documento envia push ao colaborador, enquanto o vencimento cria pauta ao DP. `app/ponto/services/ausencia.py:1424–1439`, `:1462–1480`.

**FILA 5 — Reabertura pela API pode deixar o chamado encerrado.** Um atestado anteriormente rejeitado, cujo chamado foi resolvido, pode ser reenviado. `_reabrir` devolve `_criada=False` e a API responde `ja_recebido` antes de chamar `abrir_chamado_ausencia_colab`. É uma assimetria anterior à obra. `app/ponto/services/ausencia.py:1000–1007`, `:1556–1558`, `app/api/views.py:1819–1827`. Ocorrência em produção [nao verificado].

## 6. RED e mutantes

O controle passou e todos os resultados observados são compatíveis com as respectivas asserções. [nao verificado]

| Prova | Resultado fornecido | Motivo conferido no código |
|---|---|---|
| RED | 6 falhas | Cinco corpos incorretos e o botão PDF antigo. `x_4_placar.txt:2` |
| M1 | 5 falhas | Corpo fixo viola as expectativas de espera e do legado. `app/ponto/tests/test_push_diz_a_espera.py:25`, `:34`, `:43`, `:59`, `:68` |
| M2 | 1 falha | Segunda chamada viola `call_count == 1`. `app/ponto/tests/test_push_diz_a_espera.py:49` |
| M3 | 1 falha | O partial devolve rótulo diferente de `Historico`. `app/ponto/tests/test_drawer_ausencia_no_molde.py:139–143` |
| M4 | 2 falhas | Classe incorreta viola a expectativa do link e a allowlist. `app/ponto/tests/test_drawer_ausencia_no_molde.py:142`, `:194–204` |

Os tracebacks individuais das falhas são [nao verificado]. O placar contém os nomes dos testes e as quantidades. `x_4_placar.txt:1–6`. [nao verificado]

O teste alterado do drawer ganhou precisão, preservando as demais verificações históricas e a allowlist. `app/ponto/tests/test_drawer_ausencia_no_molde.py:133–153`, `:194–204`.

**FILA 6 — Selo da autoridade ainda incompleto.** Uma cópia literal das duas entradas de `ESPERA` dentro de `abrir_chamado_ausencia_colab` satisfaria as cinco novas expectativas. Os selos antigos já demonstram a técnica de mutar o mapa original e exigir que seus leitores acompanhem a mudança. `app/ponto/tests/test_push_diz_a_espera.py:21–71`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:52–56`, `:131–142`. Execução desse mutante adicional [nao verificado].

## 7. Fecho

- **Segundo juiz e derivação paralela:** a implementação nova consulta `ESPERA`. Os rótulos paralelos anteriores estão nas filas 1 e 2. `app/ponto/services/ausencia.py:987`.
- **Import circular:** nenhum ciclo de inicialização identificado. `app/ponto/services/dia_decidido.py:506`.
- **Selo sem mordida:** os quatro mutantes morreram. A fidelidade à autoridade merece a fila 6. `x_4_placar.txt:3–6`.
- **Órfão:** escritor e leitor do histórico correspondem. A assimetria anterior da API está na fila 5. `app/ponto/views.py:2034`, `app/templates/ponto/partials/painel_ausencia.html:258`.
- **Dinheiro e exportação:** as alterações examinadas atingem apresentação, testes e chave de contexto. `x_7_delta.patch`. [nao verificado]
- **Volta fornecida:** 20.949 testes, zero vermelhos, zero fora da catraca e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

O resultado autoriza colher a volta pelo material apresentado. Banco, logs, entrega efetiva dos pushes e confirmação independente do hash Git [nao verificado]. [nao verificado]

## 20/12 02:09 · sessao 355cf8572168 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval quanto ao limite da tranca e reconferir | onde: app/colaboradores/services/pos_vinculo.py:89-93

## DIVERGÊNCIA

**1. A escrita não termina necessariamente quando a competência tranca.** O aval promete essa fronteira e afirma que nada precisa ser construído. O código demonstra o contrário.

| Caminho | Respeita a tranca? | Prova |
|---|---|---|
| Cron, competência anterior | Sim | `app/escala/services/furos_diarios.py:67-71` |
| Cron, competência corrente | Não | `app/escala/services/furos_diarios.py:61-71` |
| Pós-vínculo | Não | `app/colaboradores/services/pos_vinculo.py:86-93` |
| Porta compartilhada | Não | `app/ponto/portas/celula.py:1877-1905` |

O próprio vínculo admite alteração dentro do piso temporal em competência trancada, conforme o corte O44, e chama o pós-vínculo mesmo quando a regeneração devolve dias barrados. `app/colaboradores/services/vinculo.py:64-80,355-374`.

A fd1 preserva essas fronteiras. Portanto, manter literalmente **«até a competência trancar»** exige adequação do código. A afirmação **«nada a construir»** não se cumpre. `x_1`, `x_6`, hunk de `apurar_colab`.

## NOTAS

### 1. Conferência dos precedentes

| Referência | Conferência |
|---|---|
| L-113 | Confere. Revoga a guarda de regeneração como trava. Sua implementação permanece parcial. `app/docs/LEIS.md:160` |
| LEI-EXPORTADA-B-2511 | Confere como precedente. Recusou ampliar a guarda para 06/07/08. `app/docs/PROMPTS.md:2957` |
| MENOS-E-MAIS-1112-1615 | Confere. Mecanismo novo para casuísmo exige corte Ronald e custo escrito. `CLAUDE.md:175-179`, `app/docs/PROMPTS.md:3759` |
| K6 | Confere no sentido da parada. O alcance literal era a migração dos seis leitores em 08/2026. `app/docs/CORTES.md:86,489` |
| RELATO:4 vivo | Confere com a opção (a) e os custos apresentados. `x_2`, trecho RELATO:4 |
| Verif_j3, seção 2 | Confere a mudança da seleção pelo vínculo ativo para o dono do dia. `x_3`, seção 2, `x_6` |

Os números também conferem entre os anexos. São sete empresas, zero entregues sem tranca nas duas janelas medidas, 6.941 linhas na anterior e 6.502 na corrente. Historicamente, três das sete competências com TXT estão entregues sem tranca. `x_4`, seção 3, `x_5`, seções 1–3.

### 2. Escrita existente e efeito da fd1

Os dois caminhos de escrita já existem na base da fd1. A porta executa `update_or_create` e exclui os dias ausentes da apuração. `app/escala/services/furos_diarios.py:89-102`, `app/colaboradores/services/pos_vinculo.py:89-93`, `app/ponto/portas/celula.py:1892-1904`.

A mudança da seleção produz efeitos concretos no estoque.

| Régua do ativo | Régua do dono | Efeito da fd1 |
|---|---|---|
| Suspeita | Confiável | Pode criar linha antes ausente |
| Confiável | Suspeita | Pode apagar linha existente |
| Suspeita | Sem dono | Pode incluir dia pela ata |

`x_3`, seção 2, `x_6`, hunk de `apurar_colab`.

O aval acerta quanto à mudança de seleção. Convém explicitar que ela também altera quais linhas são criadas e apagadas pela porta existente.

### 3. GUARDA_COMPETENCIA

A guarda contém setembro de 2026. Ela alcança justamente as três competências entregues sem tranca da medida, das empresas 2, 3 e 4. `app/ponto/services/fechamento.py:39-53`, `x_5`, seção 3.

Seu objeto é o recálculo financeiro de `FechamentoMensal` e `DiaPago`. A LEIS.md:161 disciplina essa proteção, conforme DINHEIRO 2. `app/ponto/services/fechamento.py:30-34,773-775`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.

A guarda é independente da escrita de FuroDiario. Sua existência em setembro não altera a decisão sobre reapuração do indicador. `app/ponto/portas/celula.py:1877-1905`.

### 4. Compatibilidade com as leis e K6

A permissão de reapurar depois da entrega é compatível com as leis examinadas. K6 determina a parada com números e define entrega pela existência de TXT vigente. K9 disciplina a geração da célula. Nenhum deles estabelece congelamento de FuroDiario. `app/docs/CORTES.md:489-490`, `app/folha/export.py:668-724`.

O K6 admite a decisão expressa de Ronald como resposta à parada, conforme o rito de pergunta de lei. `CLAUDE.md:193-203`, `x_2`, RELATO:4.

A ressalva material permanece na fronteira da **tranca**, conforme a divergência acima.

### 5. Leitores de FuroDiario

| Leitor | Sítio |
|---|---|
| Universo do próprio cron | `app/escala/services/furos_diarios.py:82-85` |
| Ranking agregado | `app/escala/services/furos_diarios.py:126-155` |
| Ranking por colaborador | `app/escala/services/furos_diarios.py:171-179` |
| Quem Cobrar | `app/relatorios/views.py:1704-1713` |
| Pendências | `app/relatorios/views_pend.py:23-26` |
| Auditoria A4 | `app/chamados/management/commands/auditar_invariantes_chamados.py:1411-1430` |
| Deslogados | `app/ponto/services/deslogados.py:92-102` |
| Placar do pós-vínculo | `app/colaboradores/services/pos_vinculo.py:86-93` |

Nenhum caminho financeiro consumidor de FuroDiario foi identificado. O fechamento usa batidas e células, o TXT usa a apuração do fechamento e sua retenção consulta a célula. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:1356-1392`.

Há efeito operacional demonstrável na abertura e no encerramento de pautas de supervisão. `app/ponto/services/pautas_dos_deslogados.py:63-83`.

### 6. Reabertura e limite temporal

Reabrir remove a tranca vigente e permite novamente que a competência anterior entre no cron, enquanto ainda estiver nessa janela. `app/ponto/services/fechamento.py:1803-1812,1844-1851`, `app/escala/services/furos_diarios.py:67-71`.

A corrente e o pós-vínculo já permitem a escrita independentemente da reabertura. Competências mais antigas ficam fora do cron ordinário mesmo sem tranca. `app/escala/services/furos_diarios.py:61-71`, `app/colaboradores/services/pos_vinculo.py:86-93`.

### 7. Bloqueios restantes

O verif_j3 e o verif_fd1 têm um único bloqueio cada, da mesma classe. A decisão de permitir escrita após a entrega responde à lacuna que os originou. `x_3`, seção 2, `x_7`, seção 3, `x_4`, seção 5.

O que permanece é o descumprimento do limite temporal escrito no aval. As filas dos verificadores continuam classificadas como filas nos próprios laudos. `x_3`, `x_7`.

**Não demonstrado** — quantos colaboradores, dias e linhas de uma competência entregue seriam efetivamente criados, atualizados ou apagados pela fd1 em produção. A sonda contém contagens de estoque, sem esse delta. `x_5`, seções 1–3.

**Veredito:** devolver o aval ao chat para decidir se a tranca deve realmente impedir toda reapuração de FuroDiario ou se permanece o comportamento existente. Essa decisão determina se cabe afirmar «nada a construir». `app/ponto/portas/celula.py:1877-1905`, `CLAUDE.md:193-203`.

## 20/12 02:02 · sessao 0c36c6edb54b · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suíte | onde: app/core/mapa/contrato.py:197

**Diff:** dois arquivos modificados, 98 inserções e 5 remoções.

- Leitura AST restrita aos valores das duas formas de declaração de `JUIZES` (`app/core/mapa/contrato.py:167`).
- Formas desconhecidas acusam arquivo e linha (`app/core/mapa/contrato.py:157`).

**Universo medido**

| | Antes | Depois |
|---|---:|---:|
| Arquivos de juiz | 43 | 42 |
| Arquivos de porta | 39 | 39 |
| Total distinto | 76 | 75 |

O único excedente eliminado foi `holerite/views.py`, citado no passivo de `app/core/juizes.py:1706`.

**RED-CERTO — mutantes propostos**

| Teste | Mutante | [nao verificado]
|---|---|
| R1, linha 78 | Restaurar a varredura integral do AST. |
| R2, linha 96 | Voltar a colher referências de tabelas externas. |
| R3, linha 104 | Remover o reconhecimento de cada forma de declaração, individualmente. |
| R4, linha 113 | Remover a guarda de escritas desconhecidas. |

Referências em `app/core/tests/test_selo_mapa_contrato.py`. Execução dos REDs e dos mutantes [nao verificado].

**Prova e limites**

`py_compile` retornou 0 para os dois arquivos modificados. Cache temporário descartado. O teste original permanece em `app/core/tests/test_selo_mapa_contrato.py:44`, com resultado esperado verde [nao verificado].

Comando exato para o Code, a partir de `app/`:

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest core.tests.test_selo_mapa_contrato
```

Certificação da suíte e dos mutantes pendente pelo Code [nao verificado]. [nao verificado]

## 20/12 01:54 · sessao a69289cf4cef · VINCULO-DE-HOJE-FORA-DO-CENSO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: reduzir escopo da juncao e resolver a lacuna de lei | onde: app/escala/services/furos_diarios.py:76

## 1. O que o diff muda

A janela de escrita já existia na main. O diff muda **quais dias entram e quais dias são excluídos dentro dela**. Na main, pelo lado removido de x_4, a régua do vínculo ativo mais recente vetava o colaborador inteiro. Na junção, cada dia responde pela régua do seu dono. `app/escala/services/furos_diarios.py:25-57`, `app/escala/alimentacao.py:362-370`, `x_4_diff.patch`, hunk de `app/escala/services/furos_diarios.py:25`.

Para um dia elegível com previsão positiva:

| Régua do ativo | Régua do dono do dia | Main | Junção |
|---|---|---|---|
| Suspeita | Confiável | Exclui | Cria ou atualiza |
| Confiável ou ausente | Suspeita | Grava | Exclui |
| Suspeita | Suspeita | Exclui | Exclui |
| Confiável | Confiável | Grava | Grava |
| Suspeita | Sem dono | Exclui | Grava |

`app/escala/services/furos_diarios.py:35-57`, `app/ponto/portas/celula.py:1890-1904`.

A porta executa `update_or_create`, renovando `avaliada_em`, e apaga as linhas ausentes da apuração no intervalo solicitado. Ambas as operações já existiam. `app/ponto/portas/celula.py:1877-1905`.

Também já existiam três fronteiras:

- O cron inclui a competência corrente incondicionalmente e a anterior quando estiver sem tranca. `app/escala/services/furos_diarios.py:67-77`.
- Entrega e tranca são estados independentes. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`.
- O pós-vínculo chama a mesma porta, inclusive para hoje, sem consultar K6 nessa escrita. `app/colaboradores/services/pos_vinculo.py:62-63,86-95`.

Portanto, existe uma mudança efetiva nas possibilidades de criação e exclusão em competência entregue, embora o alcance temporal da escrita anteceda o diff. `app/escala/services/furos_diarios.py:35-57,67-108`.

A ancestralidade Git da main apresentada em x_4 permanece [nao verificado].

## 2. A proteção da competência exportada alcança FuroDiario?

**FuroDiario está fora do significado específico de GRAVADO financeiro. Seu regime de congelamento na entrega permanece indefinido.** DINHEIRO 2 identifica o GRAVADO como `FechamentoMensal`, enquanto FuroDiario é uma projeção de acompanhamento. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`, `app/escala/models.py:2040-2053`.

| Lei candidata | Resultado da leitura |
|---|---|
| PARADA 2 | Exige `!` para tocar o GRAVADO exportado. Seu objeto financeiro está delimitado em DINHEIRO 2. `CLAUDE.md:189-192` |
| L-092 e L-113 | Disciplinam o fechamento, a guarda, o TXT entregue e a pauta DP. Silenciam sobre o congelamento do indicador. `app/docs/LEIS.md:127,160-161` |
| L-020 e L-052 | Protegem a célula e disciplinam sua regeneração. `app/docs/LEIS.md:71,95` |
| L-050 e L-051 | Disciplinam perguntas e suas fronteiras. `app/docs/LEIS.md:93-94` |
| L-026 | Determina a janela oficial da empresa. `app/docs/LEIS.md:77` |
| L-099 | Exige coerência e tratamento das divergências. Não fixa o término da reapuração operacional. `app/docs/LEIS.md:124` |
| L-121 | Determina a reconstrução de projeções no pouso em competência não exportada e remete as exportadas a L-092/L-113. Não resolve a reapuração rotineira do indicador. `app/docs/LEIS.md:144` |
| L-124 | Disciplina o horizonte das regras do cartório. `app/docs/LEIS.md:147` |
| ESPELHO-ONLINE | Disciplina cálculo, guarda e entrega do TXT. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-44` |
| K6 e K9 | Definem respectivamente entrega por TXT vigente e proteção da geração da célula. Falta determinar qual fronteira o indicador deve obedecer. `app/docs/CORTES.md:489-490` |
| PRINCÍPIO 7b | Protege o pouso contra achado que mexe em competência exportada. A redação é mais abrangente que a proteção específica do GRAVADO. `CLAUDE.md:162-167` | [nao verificado]

O caminho financeiro consultado lê célula, batidas e fechamento. O próprio encadeamento declara a independência entre `furo_espelho` e `FuroDiario`. `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/config/crons.py:1743-1751`.

Há consequências operacionais possíveis, inclusive alteração da lista de deslogados e abertura ou encerramento de pautas de supervisão. `app/ponto/services/deslogados.py:92-186`, `app/ponto/services/pautas_dos_deslogados.py:59-89`.

Efeito financeiro efetivo em produção [nao verificado].

## 3. Bloqueio ou fila? A decisão de 19/12 se sustenta?

**A liberação de x_6 é insuficiente perante o PRINCÍPIO 7b.** Ele exige reprodução por porta de produção ou dado real, admite encaminhar ao saldo quando demonstrada a ausência de produtor pertinente e determina que a dúvida bloqueie. A ENTRADA-DE-OBRA disciplina a abertura de obra nova. `CLAUDE.md:158-170,233-238`.

O dado fornecido estabelece:

| Medida | Resultado |
|---|---:|
| Empresas examinadas | 7 |
| Competências anteriores entregues sem tranca | 0 |
| Competências correntes entregues sem tranca | 0 |
| Linhas de FuroDiario na anterior | 6.941 |
| Linhas de FuroDiario na corrente | 6.502 |
| Competências históricas entregues sem tranca | 3 |

`x_5_medida_hoje.md:7-35`, dado fornecido. Sonda original [nao verificado].

O zero sustenta a interseção vazia **no instante e universo medidos**. As três competências históricas de setembro demonstram que o estado entregue sem tranca existe no dado fornecido. A ocorrência de alterações de FuroDiario nesse estado permanece [nao verificado].

A virada é determinada pela janela oficial:

| Data da execução | Anterior | Corrente |
|---|---|---|
| 19 e 20/12/2026 | 21/10–20/11 | 21/11–20/12 |
| **21/12/2026** | **21/11–20/12** | 21/12–20/01/2027 |

`app/ponto/janelas.py:22-45`.

O cron de 21/12 pode reapurar a competência que acaba de se tornar anterior, incluindo o dia 20/12, enquanto estiver sem tranca. Uma entrega da corrente também pode ser alcançada antes da virada, pois sua inclusão independe de K6. `app/escala/services/furos_diarios.py:26,67-108`.

Estado das competências após a sonda e quantidade de dias efetivamente alterados [nao verificado].

A condição de reabertura registrada em x_6, limitada à competência anterior entregue sem tranca, deixa descoberta a corrente. A existência anterior da escrita e a possibilidade de `git revert` tampouco eliminam o delta de criação e exclusão. `x_6_decisao_1912.md:3`, `app/escala/services/furos_diarios.py:35-57,67-108`, `CLAUDE.md:162-170`.

**Veredito:** manter um bloqueio por dúvida sobre a fronteira protegida. A escrita indevida efetivamente ocorrida em produção [nao verificado]. `CLAUDE.md:162-167`.

## 4. LACO

**Reduzir escopo da junção, retirando fd1 enquanto se resolve a fronteira.** Os dois verificadores apontam o mesmo arquivo com contagem 1 → 1, situação prevista no LACO. `x_1_verif_fd1.md:1`, `x_2_verif_j3.md:1`, `CLAUDE.md:212-221`.

O corte posterior exige medir o impacto pela função real, e o corte de 19/12 amplia o gatilho do LACO para reprovações da mesma classe. `app/docs/CORTES.md:744,854-859`.

A fatia lt2 pode ser candidata a pouso independente, condicionada aos seus próprios portões. A certificação dessa junção reduzida permanece [nao verificado]. [nao verificado]

A lei escrita sustenta consultar o dono do dia, como faz fd1. A questão temporal do indicador permanece em aberto. `app/escala/alimentacao.py:281-298,362-370`, `app/escala/services/furos_diarios.py:35-56`.

Se a decisão de lei for congelar **toda escrita** na entrega, o sítio adequado será `gravar_furos`, alcançando criação, atualização e exclusão pelo cron e pós-vínculo, mediante K6 e a janela oficial. Uma guarda somente em `furos_diarios.py:76` seria insuficiente. `app/ponto/portas/celula.py:1877-1905`, `app/folha/export.py:668-705`, `app/ponto/janelas.py:72-84`, `app/colaboradores/services/pos_vinculo.py:86-95`.

**RED condicionado a essa decisão:**

- Competência entregue sem tranca, com linhas a criar, atualizar e apagar. Exigir preservação integral do estoque, inclusive PK e `avaliada_em`. `app/ponto/portas/celula.py:1890-1904`.
- Competência aberta e TXT revogado sem substituta devem permitir reapuração. A anterior trancada deve continuar sendo pulada pelo cron. `app/folha/export.py:668-705`, `app/escala/services/furos_diarios.py:72-77`.
- Exercitar a corrente entregue e o pós-vínculo atravessando competências. `app/escala/services/furos_diarios.py:67-108`, `app/colaboradores/services/pos_vinculo.py:86-95`.

Os novos testes de fd1 exercitam a competência corrente em 20/08. O teste anterior existente certifica a seleção pela tranca usando universo vazio. A fronteira da entrega permanece sem RED demonstrado. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:25-41,91-119`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

## 5. Lacuna de lei

**lei: FuroDiario permanece uma projeção operacional reapurável nas janelas vigentes após a entrega do TXT, ou vira fotografia enquanto houver TXT vigente?**

A PARADA 3 exige resolver essa lacuna mediante as candidatas lidas, números e custos. A cura mais restritiva da PARADA 5 pressupõe bug provado. `CLAUDE.md:193-203,219-221`, `.claude/skills/paradas-e-avais/SKILL.md:38-46`.

| Opção | Custo |
|---|---|
| A — Manter reapuração nas janelas vigentes | Preserva a atualização operacional. Indicadores históricos e pautas podem mudar após a entrega. `app/escala/services/furos_diarios.py:67-108`, `app/ponto/services/pautas_dos_deslogados.py:59-89` |
| B — Congelar na entrega pelo K6 | Preserva o indicador entregue. Pode deixar divergência posterior entre a ata e o indicador, além de exigir proteção comum ao cron e pós-vínculo. `app/escala/services/furos_diarios.py:29-57`, `app/ponto/portas/celula.py:1877-1905` |

Custo quantitativo de cada opção em colaboradores, dias e operações de escrita [nao verificado].

A decisão de 19/12 pode permanecer como registro da medida pontual e subsídio à ENTRADA-DE-OBRA. Para liberar fd1, falta resolver a lacuna e certificar a fronteira exigida pelo portão do pouso. `CLAUDE.md:162-167,193-221,233-238`. [nao verificado]

## 20/12 01:54 · sessao 1db20d5734fa · - · - · origem=Ronald (tmux)

**Lacuna de lei sobre o congelamento de FuroDiario na entrega.**

| Lei candidata | Alcance |
|---|---|
| L-020 e L-052 | Protegem a célula e disciplinam sua regeneração. `app/docs/LEIS.md:71,95` |
| L-092 e DINHEIRO 2 | Protegem expressamente `FechamentoMensal` nas competências cadastradas na guarda. `app/docs/LEIS.md:127,161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39` |
| L-113 e ESPELHO-ONLINE | Autorizam recálculo fora da guarda, conservando o histórico do TXT. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:726` |
| L-099 | Exige coerência e idempotência dos leitores, sem definir congelamento temporal do indicador. `app/docs/LEIS.md:124` |
| L-121 | Disciplina reconstrução de projeções no pouso e remete exportadas à L-092/L-113. `app/docs/LEIS.md:144` |
| L-124 | Disciplina horizonte das regras do cartório. `app/docs/LEIS.md:147` |
| K6 e K9 | Definem entrega e guarda da geração de células, respectivamente. `app/docs/CORTES.md:489-490` |

A L-110 determina que a referência seja a lei e que sua lacuna origine pergunta antes da construção. A existência da escrita anterior serve à medida de impacto. `app/docs/LEIS.md:138`.

O LACO deve ser aplicado pela repetição do bloqueio. O corte de 19/12 exige decisão de continuar, reduzir ou redesenhar antes de novo construtor, inclusive quando o arquivo diverge e a classe coincide. `app/docs/CORTES.md:854-859`.

A redução por impacto inferior a dez colaboradores exige medida pela função real e ausência de exportada errada. `app/docs/CORTES.md:744,751`. O alcance futuro após a virada permanece [nao verificado].

A cura mais restritiva da PARADA 5 pressupõe bug provado. A escolha de congelar esse indicador constitui decisão de negócio ainda pendente. `.claude/skills/paradas-e-avais/SKILL.md:38-46`, `app/docs/LEIS.md:140`.

## 20/12 01:54 · sessao f651b441a735 · - · - · origem=Ronald (tmux)

- **Bloqueia 1 pelo estado de dúvida.** O PRINCÍPIO julga por achado, abrange alteração de competência exportada independentemente de dinheiro errado, exige reprodução por porta de produção ou dado real e determina que dúvida bloqueia. A ENTRADA-DE-OBRA restringe a abertura de obras novas, sem revogar esse portão. `CLAUDE.md:158-170,233-238`.

- A decisão x_6 sustenta o alcance instantâneo vazio das duas janelas, conforme x_5, cuja fonte original permanece [nao verificado]. Não demonstra a invariância desse alcance. Em 21/12/2026, a competência 21/11–20/12 vira anterior e a corrente passa a 21/12–20/01/2027. A corrente entra incondicionalmente no cron, a anterior entra enquanto estiver sem tranca. Nenhuma dessas escolhas consulta entrega. `app/ponto/janelas.py:22-45,72-84`, `app/escala/services/furos_diarios.py:67-77`. Estado após a virada e diferenças efetivas por colaborador/dia [nao verificado].

- A prova de execução combinando exportação vigente, ausência de tranca e delta pelo cron permanece [nao verificado]. O teste específico da janela anterior usa `colabs=[]` e `PeriodoFechado`, certificando a seleção de janelas. `app/escala/tests/test_apurar_janela_anterior.py:13-26`. O teste de escrita do diff certifica preservação de PKs e exclusão de dias suspeitos, sem estabelecer a fronteira da entrega. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:109-119`.

- O LAÇO dispara pela repetição do arquivo e da contagem de bloqueios. `CLAUDE.md:212-221`. O corte posterior LACO-MEDE-IMPACTO exige medida pelo juiz real antes da decisão, por competência, e reduz alcance inferior a dez colaboradores sem exportação errada a lista ou aviso. `app/docs/CORTES.md:744`. O corte de 19/12 amplia o LAÇO por classe e acrescenta a quarta pergunta de entrada, sobre dependência de juiz em processo de unificação, com aplicação imediata às obras vivas. `app/docs/CORTES.md:854-859`. O vínculo do dia já possui juiz declarado. `app/docs/CORTES.md:498`. Dependência atual de outra obra [nao verificado].

- **Reduzir o escopo**, mantendo a fatia fd1 estacionada até resolver a fronteira e permitindo seguir as fatias independentes, observados seus portões. Lei escrita que responda autoriza decisão contestável, enquanto lacuna real exige pergunta com números, candidatas, duas opções e custos. `CLAUDE.md:193-203,212-228`. A cura mais restritiva por decisão técnica pressupõe bug provado. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 20/12 01:53 · sessao 00fc5105f077 · - · - · origem=Ronald (tmux)

**A prova de código confirma a alteração de quais linhas podem ser escritas ou excluídas, dentro de janelas já alcançadas antes do diff.**

- O cron inclui sempre a corrente e inclui a anterior enquanto não trancada. A porta utiliza `update_or_create`, renova `avaliada_em` e exclui os dias ausentes do resultado. O pós-vínculo também chama essa porta, inclusive para hoje. `app/escala/services/furos_diarios.py:67-108`, `app/ponto/portas/celula.py:1877-1905`, `app/colaboradores/services/pos_vinculo.py:86-95`.
- Entrega e tranca são predicados independentes. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`.
- Em 21/12/2026, para corte 21, a competência 21/11–20/12 vira anterior. Seu estado futuro de entrega/tranca permanece [nao verificado]. `app/ponto/janelas.py:22-45,72-84`.
- FuroDiario é agregado de acompanhamento. O cálculo financeiro recebe célula e batidas, o TXT recebe fechamento e classificação. `app/escala/models.py:2040-2053`, `app/ponto/services/fechamento.py:961-993`, `app/folha/views.py:203-210`, `app/folha/export.py:824-855,1096-1101`, `app/config/crons.py:1743-1751`.
- Há consequências operacionais possíveis no ranking, pendências, auditoria e abertura/fechamento de pautas de deslogados. `app/escala/services/furos_diarios.py:122-177,246-314`, `app/relatorios/views_pend.py:23-31`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1410-1430`, `app/ponto/services/deslogados.py:92-186`, `app/ponto/services/pautas_dos_deslogados.py:59-89`. Consequências efetivas em produção [nao verificado].
- Os novos testes exercitam competência corrente. O teste anterior de seleção por tranca usa universo vazio. A preservação do estoque diante de TXT vigente permanece [nao verificado]. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:25-41,91-119`, `app/escala/tests/test_apurar_janela_anterior.py:12-26`.

## 20/12 01:51 · sessao 468daa758cab · VINCULO-DE-HOJE-FORA-DO-CENSO · sonda · origem=Code

RESUMO: achado 3 | proximo: [nao verificado] | onde: sonda/anexos:20,22,25

As referências correspondem às linhas do bloco fornecido, contando `sonda_leitura` como linha 1. Arquivo original [nao verificado].

### 1. Por empresa

- Anterior — 2026-10-21 a 2026-11-20.
- Corrente — 2026-11-21 a 2026-12-20. (`sonda/anexos:4-17`)

| Empresa PK | Anterior entregue | Trancada | Furos | Corrente entregue | Trancada | Furos | Fonte |
|---:|---|---|---:|---|---|---:|---|
| 1 | False | False | 25 | False | False | 0 | `sonda/anexos:4-5` |
| 2 | False | False | 5513 | False | False | 5319 | `sonda/anexos:6-7` |
| 3 | False | False | 1166 | False | False | 962 | `sonda/anexos:8-9` |
| 4 | False | False | 237 | False | False | 221 | `sonda/anexos:10-11` |
| 20 | False | False | 0 | False | False | 0 | `sonda/anexos:12-13` |
| 21 | False | False | 0 | False | False | 0 | `sonda/anexos:14-15` |
| 29 | False | False | 0 | False | False | 0 | `sonda/anexos:16-17` |

### 2. Empresas entregues sem tranca

- Anterior — **0**. (`sonda/anexos:4-17`)
- Corrente — **0**. (`sonda/anexos:4-17`)

### 3. Histórico de TXT

Total de triplas com TXT — **7**. (`sonda/anexos:26`)

Entregues sem tranca — **3**. (`sonda/anexos:19-25`)

| Empresa PK | Competência | Primeiro TXT | Entregue | Trancada | Fonte |
|---:|---|---|---|---|---|
| 2 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:20` |
| 3 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:22` |
| 4 | 09/2026 | 2026-09-28 | True | False | `sonda/anexos:25` |

## 20/12 01:49 · sessao 157bde265865 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 17 | proximo: resolver a escrita de FuroDiario em competencia entregue e provar a fronteira | onde: app/escala/services/furos_diarios.py:76

A inteira da junção está verde, com 20.973 testes, 95 pulados e 28 falhas esperadas. O bloqueio identificado em fd1 permanece demonstrável pelo código. A sonda fornecida não demonstra sua ocorrência no estoque atual. `x_4_inteira.txt:1-5`, `x_5_placares.txt:15-17`, `app/escala/services/furos_diarios.py:72-108`.

## 1. Escritores, leitores e significado dos campos

| Campo ou valor | Escritor ou fonte | Leitor |
|---|---|---|
| `EscalaColaborador.data_inicio`, `data_fim`, `ativa` | Porta de vínculo, incluindo encerramento e absorção | Juíza de vigência e dona do dia. `app/colaboradores/services/vinculo.py:227-322`, `:609-669`, `:816-827`, `app/escala/alimentacao.py:207-298` |
| `CelulaDia.escala_geradora_id` | Porta da célula, na geração e regeneração | `vinculo_do_dia`, alimentada por `vinculos_dos_dias`. `app/ponto/portas/celula.py:346-352`, `:1470`, `app/escala/alimentacao.py:281-298`, `:367-370` |
| `data`, `tipo_dia`, lâmpadas, órfãs e cobertura parcial | Célula e ata do cartório | `grade_da_celula`, `contagem_de_marcos`, `apurar_colab`. `app/ponto/services/cartorio.py:763-807`, `app/escala/services/leitor_celula.py:515-574`, `app/relatorios/furos.py:53-59` |
| `isento_ponto` | Tela Passe Livre pela porta de cadastro | Juiz de isenção e apuração de furos. `app/colaboradores/views.py:181-184`, `app/core/constants.py:13-18`, `app/escala/services/furos_diarios.py:28` |
| `regua_confianca`, `regua_classe`, `regua_avaliada_em` | Termômetro e atos de corroboração pela porta `gravar_regua` | `rotulo_regua_para_espelho`, apuração de furos, universo da empresa e juiz de chamados. `app/escala/regua_defesa.py:660-666`, `:728-767`, `app/colaboradores/services/vinculo.py:1086-1121`, `app/chamados/juizes.py:579-581` |
| `FuroDiario.data`, `marcos_previstos`, `marcos_furados`, `orfas`, `avaliada_em` | `gravar_furos`, chamada pelo cron e pelo pós-vínculo | Rankings, Quem Cobrar, pendências, auditoria A4 e deslogados. `app/ponto/portas/celula.py:1877-1904`, `app/escala/services/furos_diarios.py:107-108`, `:132-186`, `app/colaboradores/services/pos_vinculo.py:89-93`, `app/ponto/services/deslogados.py:94-102` |
| `rbac_ver_painel_situacional` | Migration, semente de grupos e edição de permissões | `tem_acao`, tela, lote e célula viva. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:12-38`, `app/colaboradores/signals.py:25-31`, `app/core/views_quadro.py:37-45`, `app/colaboradores/mixins.py:322-331`, `app/colaboradores/views.py:2726`, `:2918`, `app/colaboradores/painel_cell.py:74` |

### Fronteiras do dia

- A vigência inclui `data_inicio` e `data_fim`. A troca em 05/08 encerra o anterior em 04/08. `app/escala/alimentacao.py:227-235`, `app/colaboradores/services/vinculo.py:227`.
- Grade, carga dos donos e exclusão de FuroDiario usam intervalo inclusivo. A apuração ordinária termina em ontem. `app/escala/services/leitor_celula.py:515-574`, `app/escala/alimentacao.py:76-80`, `app/escala/services/furos_diarios.py:26-28`, `app/ponto/portas/celula.py:1900-1904`.
- O pós-vínculo inclui hoje mediante `hoje + 1 dia`. Deslogados também lê até hoje, inclusive. Essas diferenças de fronteira são anteriores ao diff. `app/colaboradores/services/pos_vinculo.py:62-63`, `:89-93`, `app/ponto/services/deslogados.py:98-102`.
- A régua é o estado gravado do vínculo no momento da leitura. O termômetro ordinário percorre vínculos ativos. Uma avaliação histórica específica para cada data apurada permanece [nao verificado]. `app/escala/regua_defesa.py:618-631`, `app/escala/management/commands/termometro_regua.py:33-43`.

## 2. Diferenças entre main e junção

A main fornecida veta o colaborador inteiro pela régua do vínculo ativo mais recente. A junção veta individualmente os dias segundo a régua do respectivo dono. `x_1_diff_que_pousa.patch`, trecho de `app/escala/services/furos_diarios.py:25`, `app/escala/services/furos_diarios.py:35-56`.

Para um dia elegível com previsão positiva, a partição completa é:

| Régua consultada pela main | Régua do dono do dia | Main | Junção e efeito na próxima rodada |
|---|---|---|---|
| Confiável ou ausente | Confiável | Inclui | Inclui e atualiza |
| Suspeita | Suspeita | Exclui | Exclui e apaga |
| Suspeita | Confiável | Exclui | Inclui, cria ou recupera |
| Confiável ou ausente | Suspeita | Inclui | Exclui e apaga |
| Suspeita | Sem dono | Exclui | Inclui pela ata |
| Confiável ou ausente | Sem dono | Inclui | Inclui pela ata |

`app/escala/services/furos_diarios.py:35-56`, `app/ponto/portas/celula.py:1890-1904`, `x_1_diff_que_pousa.patch`, trecho removido de `apurar_colab`.

Nos quatro primeiros casos, a junção segue a autoridade do vínculo do dia. Nos dois últimos, a regra geral de cobrança para uma geradora inválida merece a ressalva da FILA 1. `app/escala/alimentacao.py:281-298`, `app/escala/services/furos_diarios.py:50-56`.

O termo «suspeita» nesse quadro abrange qualquer retorno diferente de `None` do leitor da régua, inclusive faixa incerta. A regra já era essa na main. `app/escala/regua_defesa.py:581`, `:597-631`.

A troca testada produz os seguintes resultados, considerando dois marcos furados por dia.

| Cenário | Main | Junção |
|---|---|---|
| Atual suspeito | Nenhum dia | 03 e 04/08 |
| Anterior suspeito | Cinco dias | 05, 06 e 07/08 |
| Vínculo único suspeito | Nenhum dia | Nenhum dia |

`app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-119`.

Isenção, ausência integral, ausência parcial, folga e previsão zero continuam sujeitos aos mesmos filtros. `app/escala/services/furos_diarios.py:26-28`, `:45-56`.

### BLOQUEIA 1 — Escrita em competência entregue

**Já estava em x_2, bloqueio 1. A sonda de x_5 não o encerra.**

Contraexemplo concreto de código:

1. Empresa com corte 21, execução em 22/08, competência de agosto entregue e ainda sem tranca.
2. O juiz `competencia_entregue` responde verdadeiro diante de TXT vigente. `competencia_trancada` consulta outro registro.
3. O cron inclui 21/07–20/08 porque verifica somente a tranca.
4. Com o vínculo atual suspeito e o anterior confiável, a junção cria ou recupera os FuroDiario de 03 e 04/08 nessa competência.

`app/ponto/janelas.py:22-45`, `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:1844-1851`, `app/escala/services/furos_diarios.py:72-108`, `app/ponto/portas/celula.py:1892-1904`.

O estado entregue sem tranca tem produtor no código. A geração do TXT registra `ExportacaoDominio` e devolve o arquivo, independentemente do ato de trancar. `app/folha/views.py:279-320`, `app/folha/models.py:174-188`.

Há ainda duas fronteiras a considerar na resolução:

- A janela corrente entra incondicionalmente no cron. `app/escala/services/furos_diarios.py:67-77`.
- O pós-vínculo grava o trecho inteiro solicitado, sem consultar K6 nessa escrita. `app/colaboradores/services/pos_vinculo.py:86-93`.

**Alcance medido:** sete empresas aparecem com `entregue=False trancada=False`. Nenhuma entregue sem tranca está listada. O estoque de criações, exclusões e alterações permanece [nao verificado]. `x_5_placares.txt:15-17`.

Pelo critério solicitado de escrita em exportada, mantenho o bloqueio. Alteração efetiva de dinheiro, do TXT entregue ou de FuroDiario de uma competência entregue em produção permanece [nao verificado]. O TXT é montado pela apuração do fechamento, enquanto FuroDiario é a projeção de acompanhamento. `app/folha/views.py:203-210`, `app/escala/models.py:2040-2052`.

## 3. Segurança da chave `donos[(colab.pk, dt_)]`

**Nenhum `KeyError` demonstrado para a grade real.**

O leitor produz uma lista de dias com datas dentro da janela. O carregador recebe todos os pares que poderão chegar ao acesso indexado e devolve uma entrada para cada par, inclusive quando a resposta é `None`. `app/escala/services/leitor_celula.py:515-574`, `app/escala/services/furos_diarios.py:35-50`, `app/escala/alimentacao.py:362-370`.

| Caso | Resposta da autoridade |
|---|---|
| Dia sem dono | Chave presente, valor `None` |
| Inativo com término válido | Continua dono das datas que cobre |
| Inativo sem término, sem geradora | Fica fora da candidatura |
| Inativo sem término, nomeado pela célula | A geradora prevalece, conforme o teste existente | [nao verificado]
| Dois vínculos sobrepostos | A geradora válida prevalece. Sem geradora, usa atividade e início |
| Geradora fora da vigência | Carregada pelo `mais`, mas juíza responde `None` |
| Dia sem célula | Grade responde `sem_celula`, sem apuração |

`app/escala/alimentacao.py:207-298`, `:362-370`, `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151-157`, `app/escala/services/leitor_celula.py:521-523`.

### FILA 1 — Ata positiva com geradora inválida

**Já estava em x_2, fila 1.**

Contraexemplo: ata de trabalho em 05/08 apontando para geradora encerrada em 04/08, com vínculo atual suspeito. A main exclui o dia. A junção pode criar FuroDiario porque a juíza devolve `None` e a ata continua positiva. `app/escala/alimentacao.py:281-298`, `app/escala/services/leitor_celula.py:525-553`, `app/escala/services/furos_diarios.py:50-56`.

O teste antigo prova ata positiva sem vínculo cadastrado. O caso específico da geradora inválida está sem prova dedicada de apuração. A autorização D2 citada por x_2 [nao verificado], pois seu documento de origem não foi anexado. `app/escala/tests/test_hx_furos_diarios_celula.py:13-30`, `app/escala/tests/test_escala_vigente_pergunta_a_celula.py:80-86`.

## 4. Consultas do cron

### FILA 13 — Custo adicional por colaborador e janela

**Achado novo, ausente de x_2 e x_3.**

A carga dos donos executa duas consultas, mais uma quando precisa buscar geradoras ausentes da seleção inicial. O leitor da régua usa campos já carregados, sem consulta adicional por dia. `app/escala/alimentacao.py:54-80`, `:107-163`, `:362-370`, `app/escala/regua_defesa.py:618-631`.

Para cada janela não vazia de um colaborador anteriormente aceito e com vínculo ativo encontrado, a carga substitui uma consulta pelo ativo por duas ou três consultas. O aumento isolado é de uma ou duas consultas.

Contraexemplo de escala: 100 colaboradores, duas janelas não vazias, todos com vínculo ativo anteriormente aceito. São 200 cargas, com acréscimo de 200 a 400 consultas somente nessa substituição. `app/escala/services/furos_diarios.py:72-98`, `app/escala/alimentacao.py:362-370`.

Para colaboradores antes vetados integralmente, também passam a executar a leitura da grade e possíveis escritas dos dias confiáveis. `x_1_diff_que_pousa.patch`, trecho de `apurar_colab`, `app/escala/services/furos_diarios.py:35-56`, `:98-108`.

O teste comprova igualdade entre cinco e trinta dias para um colaborador com dois vínculos. Ele executa as autoridades reais mediante `wraps`. Não mede o cron inteiro de uma empresa. Tempo, SQL total e impacto no orçamento de produção [nao verificado]. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:121-144`.

## 5. Leitores de FuroDiario afetados

### FILA 2 — `apurado` esconde cadastro suspeito

**Já estava em x_2, fila 2.**

Dois dias confiáveis recuperados antes de uma troca para vínculo suspeito fazem o colaborador receber `classe='apurado'`. O relatório de pendências cadastrais exclui essa classe e deixa de apresentar a suspeita atual. `app/escala/services/furos_diarios.py:277-282`, `:300-314`, `app/relatorios/pendencias.py:123-133`.

### FILA 3 — Ranking por template atribui o passado ao ativo

**Já estava em x_2, fila 3.**

Se os dias 03 e 04/08 pertencem ao template A e o vínculo atual usa template B, os furos recuperados entram agrupados em B. A dívida permanece expressamente em `ABERTO`. `app/escala/services/furos_diarios.py:119`, `:155-159`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:221-222`.

### FILA 4 — Deslogados e pauta de supervisão

**Já estava em x_2, fila 4.**

Dois plantões integralmente furados, recuperados antes da troca para vínculo suspeito, podem formar uma corrida de deslogamento. Satisfeitos os demais predicados, o comando encadeado grava o retrato e abre pauta. A exclusão dos dias suspeitos também pode retirar um colaborador da lista e fechar a pauta existente. `app/ponto/services/deslogados.py:64-65`, `:94-186`, `app/ponto/management/commands/lavrar_deslogados.py:69-82`, `app/ponto/services/pautas_dos_deslogados.py:63-89`, `app/config/crons.py:1680-1682`.

A necessidade de modificar a regra de deslogados permanece [nao verificado].

A auditoria A4 também muda seu universo quando um par ganha ou perde FuroDiario furado. Ela consulta o dia do fato pelo juiz e cruza os pares com `marcos_furados__gt=0`. `app/chamados/management/commands/auditar_invariantes_chamados.py:1379-1389`, `:1411-1430`.

## 6. Lote situacional

O diff contra a main altera somente o corpo da resposta de recusa. O predicado de autorização já estava presente no lado removido do patch.

| Usuário | Main | Junção |
|---|---|---|
| Anônimo | Redirecionamento para login | Igual |
| Staff sem ação | 403 | 403 |
| Pessoa autorizada sem staff | 200 | 200 |
| Superusuário | 200 | 200 |

`x_1_diff_que_pousa.patch`, trecho de `app/colaboradores/views.py:2917`, `app/colaboradores/views.py:2716-2728`, `:2903-2920`, `app/colaboradores/mixins.py:322-331`.

O consumidor HTMX trata 403 pelo status e apresenta recado próprio. O texto antigo não participa dessa decisão. Dependência externa do texto antigo [nao verificado]. `app/templates/core/_dialogo.html:56-73`.

### Filas confirmadas de x_3

| Achado | Contraexemplo conferido | Origem |
|---|---|---|
| **FILA 5 — Interrupção do lote** | Revogação entre lotes mantém a sentinela de carregamento e apresenta mensagem de sessão expirada. Inserção de página de login após 302 no navegador [nao verificado]. `app/templates/core/_dialogo.html:56-73`, `app/templates/colaboradores/partials/_ps_lote.html:12` | x_3 F01 |
| **FILA 6 — Botão por staff** | Pessoa sem staff e com ação recebe 200 nas rotas, mas não recebe o botão. `app/colaboradores/tests/test_lote_situacional_exige_acao.py:61-68`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2` | x_3 F02 |
| **FILA 7 — Busca divergente** | 31 resultados exclusivamente por matrícula. A tela inclui os primeiros 30 e o lote perde o restante. `app/colaboradores/views.py:2784-2787`, `:2947-2949` | x_3 F03 |
| **FILA 8 — Praça móvel** | Tela aberta na praça A sem parâmetro explícito, preferência alterada para B em outra aba. O próximo lote consulta B. `app/colaboradores/views.py:2733-2737`, `:2895-2900`, `:2930-2931` | x_3 F04 |
| **FILA 9 — Célula viva com universo ampliado** | Um leitor autorizado consulta diretamente colaborador desligado por PK, excluído do universo operacional da tela. `app/colaboradores/painel_cell.py:74-81`, `app/colaboradores/queries.py:25-29`, `:50-63` | x_3 F05 |
| **FILA 10 — Derivação paralela da linha viva** | Device ativo e última batida há dois dias. O painel de sete dias apresenta atividade e a atualização individual pode pintar «sem device ativo». `app/colaboradores/painel_cell.py:27-71`, `app/colaboradores/services/situacional.py:176-180`, `app/templates/colaboradores/partials/_ps_linha.html:12` | x_3 F06 |
| **FILA 11 — Semente DP divergente** | Dois grupos DP, um anterior à migration e outro criado posteriormente, sem edição manual. Recebem permissões diferentes. `app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:18-20`, `app/colaboradores/mixins.py:363-369` | x_3 F07 |
| **FILA 12 — Selo de paginação incompleto** | Lote que devolve apenas uma linha distinta das primeiras 30 satisfaz a asserção de não interseção. `app/core/tests/test_selo_placar_situacional.py:246-261` | x_3 F08 |

Todos esses caminhos antecedem a alteração do recado demonstrada em x_1. Ocorrência concreta em produção [nao verificado].

## 7. Junção, órfãos e classes de reprovação

A cópia contém os cinco testes de fd1, os dois de lt2, a alteração de `apurar_colab`, a mensagem equiparada à tela e a transferência do sítio para `CURADOS`. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:91-144`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:48-68`, `app/escala/services/furos_diarios.py:35-56`, `app/colaboradores/views.py:2920`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:44`.

A equivalência integral com os commits `a37f8a695` e `0495b28fb`, seus ancestrais e a main permanece [nao verificado]. A cópia não disponibiliza o histórico Git.

### FILA 14 — Relógio fora da borda

**Achado novo, ausente de x_2 e x_3.**

`apurar` aceita `hoje` explícito, mas `colaboradores_em_operacao` consulta novamente `timezone.localdate()`. Contraexemplo: reexecutar apuração para 20/08 no dia seguinte, quando um vínculo já deixou de cobrir hoje. Um colaborador sem FuroDiario prévio pode ficar fora do universo. `app/escala/services/furos_diarios.py:66-94`, `app/colaboradores/queries.py:59-63`.

É anterior ao diff. Os dois novos testes congelam o relógio. `app/escala/tests/test_furos_diarios_vinculo_do_dia.py:37`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:15`.

### FILA 15 — Documentação de autoridade envelhecida

**Achado novo, ausente de x_2 e x_3.**

- O modelo FuroDiario declara `apurar` como escritor único, embora o pós-vínculo também chame a porta. `app/escala/models.py:2040-2043`, `app/colaboradores/services/pos_vinculo.py:89-93`.
- A docstring da tela declara DP/RH bloqueado, embora DP possa receber a ação. `app/colaboradores/views.py:2718-2728`, `app/colaboradores/mixins.py:363-369`.

Ambas as divergências são anteriores à junção. Import morto ou função tornada órfã pelo diff [nao verificado].

### FILA 16 — Proveniência do RED de lt2

**Achado novo da comparação de x_1 com x_5.**

O RED de lt2 informa duas falhas compatíveis com o retorno ao juiz por staff. Contra a main exibida em x_1, a autorização por ação já existe. A diferença diretamente demonstrável é a igualdade do corpo de 403, testada na linha 59. `x_5_placares.txt:8-11`, `app/colaboradores/tests/test_lote_situacional_exige_acao.py:55-68`, `app/colaboradores/views.py:2918-2920`.

O RED fornecido comprova o recorte informado. Sua execução contra a base exata de x_1 [nao verificado].

### FILA 17 — Duas leituras temporais da mesma célula

**Achado novo, ausente de x_2 e x_3.**

Contraexemplo de intercalação: a apuração lê a ata antiga, uma regeneração muda a geradora, e a carga seguinte lê a geradora nova. A decisão resultante combina marcos da primeira leitura com a régua da segunda. O `atomic` da escrita começa posteriormente. `app/escala/services/furos_diarios.py:34-39`, `app/escala/services/leitor_celula.py:497-500`, `app/ponto/portas/celula.py:346-352`, `:1892-1904`.

Uma ocorrência concorrente em produção e seu impacto persistente [nao verificado].

### Catraca das classes recorrentes

| Classe | Resultado |
|---|---|
| Segundo juiz | Nenhum novo demonstrado. A carga delega ao juiz existente. `app/escala/alimentacao.py:370` |
| Segundo escritor fora da porta | Nenhum novo demonstrado. `app/escala/services/furos_diarios.py:106-108`, `app/ponto/portas/celula.py:1877` |
| Relógio fora da borda | FILA 14 |
| Derivação paralela | FILA 10, anterior à junção |
| Selo sem mordida | O selo estrutural e os novos comportamentais têm mordida informada. FILAS 12 e 16 permanecem |
| Ordem de trava | BLOQUEIA 1 e FILA 17 |
| Pouso antes do pré-requisito | Guarda RBAC presente na main fornecida. Ancestralidade dos commits [nao verificado] | [nao verificado]
| Campo com dois significados | FILA 2 |

## 8. Certidão das provas

| Recorte | Controle | RED | Mutantes |
|---|---|---|---|
| fd1 | 28 verdes | 8 falhas | M1: 8, M2: 7, M3: 6 |
| lt2 | 43 verdes | 2 falhas | M1: 2, M2: 1 |

`x_5_placares.txt:1-11`.

A inteira informa `rc=0`, hash solicitado e 20.973 testes. Não há regressão de suíte informada. Os tracebacks individuais dos mutantes, Ruff da junção e confirmação independente do hash [nao verificado]. `x_4_inteira.txt:1-5`

[truncado em 20000 de 20376 caracteres]

## 20/12 01:38 · sessao 1e2070c6d599 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar as duas sondas de leitura | onde: app/colaboradores/services/colaborador.py:160, app/chamados/models.py:1442

## Resultado da ENTRADA-DE-OBRA

| Obra | (1) Já faz? | (2) Quanto afeta? | (3) Cabe na origem? | (4) Depende de juiz em obra viva? |
|---|---|---|---|---|
| CDV-D3-SAVE-INTEGRAL | Parcialmente. Desligamento corrigido. Quatro portas ainda integrais. | Dano [nao verificado]. | Sim, na porta de gravação. Requer código. | Nenhuma dependência demonstrada. |
| VETO-ATO-HUMANO-MOSTRA-E-TRILHA | Parcialmente. Já registra assinatura humana em alguns atos. Falta registrar o veto ultrapassado. | Dano histórico [nao verificado]. | Sim, na porta de reabertura. Requer código. | Nenhuma dependência demonstrada para esse recorte. |

Fundamentos: `app/colaboradores/services/colaborador.py:126-201`, `app/colaboradores/services/desligamento.py:157-230`, `app/chamados/models.py:327-337,1227-1246,1442-1547`.

A pergunta (2) continua pendente para ambas. A abertura de obra depende da medida de dano, conforme `CLAUDE.md:233-238` e `app/docs/CORTES.md:855`.

## 1. CDV-D3-SAVE-INTEGRAL

### 1.a. O que mudou e quais rastros existem

| Porta | Código atual | Rastro |
|---|---|---|
| Vincular | Integral | Histórico de posto, omitido quando o anterior e o destino são iguais. `app/colaboradores/views.py:350,377-379` |
| Transferir | Integral | Histórico com posto de destino. `app/colaboradores/views.py:1496,1515-1529` |
| Editar | Integral | Sem antes/depois cadastral. `app/colaboradores/views.py:1428-1478` |
| Reativar | Integral | Histórico de reativação. `app/colaboradores/services/colaborador.py:184-201`, `app/colaboradores/services/desligamento.py:318-339` |
| Desligar | Campos específicos após releitura sob trava | Histórico e auditoria. `app/colaboradores/services/desligamento.py:157-185,201-205,230,260-266` |

A trava de `salvar_inteiro` protege a situação contra retorno indevido de desligado. As demais colunas continuam vindo da instância carregada anteriormente. `app/colaboradores/services/colaborador.py:55-91,152-161`.

**Rastros disponíveis:**

| Rastro | Escritor | Conteúdo útil |
|---|---|---|
| `HistoricoVinculo` | `app/colaboradores/services/historico_vinculo.py:7-27` | Colaborador, posto, motivo, destino e carimbo. |
| `LogAuditoria` | `app/core/observ.py:95-152`, `app/core/auditoria.py:8-21` | Objeto, ação, antes/depois, autor e carimbo, conforme o chamador. |
| Carimbos cadastrais | `app/colaboradores/models.py:380-381,415-426` | Criação e última atualização da linha. |
| Access log | `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/middleware.py:111-162` | Rota, método, status, duração e ator. Retenção configurada de sete dias. `app/core/management/commands/rotacionar_access_log.py:31-32,67-83` |

O `codigo_dominio` tem somente seu valor cadastral corrente. A edição integral não registra sua sucessão de valores nem o instante em que carregou a instância. `app/colaboradores/models.py:311-314`, `app/colaboradores/views.py:1356,1451-1478`.

**Conclusão do dano:** as 92 pessoas do dado fornecido representam exposição. Sobrescritas efetivas, colaboradores prejudicados e dinheiro errado exportado permanecem [nao verificado]. `app/docs/BACKLOG.md:2198`.

### 1.b. Outros escritores do mesmo cadastro

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, carimbos de permissões, termos, telefone, email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| App | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2730,2899`, `app/api/views_core.py:997,1053-1065,1234` |
| Sinais de batida e aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`, `app/config/crons.py:489` |
| Agendamento e efetivação de desligamento | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`, `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização de identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

O próprio `Colaborador.save` acrescenta os campos de onboarding a algumas gravações parciais. `app/colaboradores/models.py:415-426`.

A gravação de `codigo_dominio` e `matricula_nexti` na admissão pertence à criação de um colaborador. Para cadastro existente, o escritor encontrado é a edição integral. `app/colaboradores/views.py:1298-1334,1452-1461`.

**Pares possíveis de escritores:**

- Edição de código Domínio × vinculação, transferência ou reativação.
- Edição de cadastro × outra edição de cadastro.
- Qualquer gravação integral × os escritores parciais da tabela.
- Agendamento de desligamento × gravação integral que carregou os campos de demissão anteriormente.

A possibilidade decorre de `app/colaboradores/services/colaborador.py:84-91,126-161,184-201`. Ocorrência efetiva desses pares [nao verificado].

### 1.c. Limite do que a sonda consegue provar

Existem antes/depois declarados para:

- Isenção: `app/colaboradores/views.py:191-194`.
- Perfil: `app/core/credenciais.py:132-148`.
- Reversão de situação: `app/ponto/management/commands/reverter_situacao_afastado.py:73-80`.
- Desligamento efetivo: `app/colaboradores/services/desligamento.py:260-266`.
- Backfill de plataforma: `app/colaboradores/management/commands/backfill_plataforma_fossil.py:72-79`.

Há um defeito adicional na auditoria de plataforma da API. O valor anterior é lido depois que `gravar` já modificou a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.

A sonda abaixo conta apenas pares de rastros identificáveis e sequências de retorno registradas. As janelas de 1, 5, 30 e 60 segundos são parâmetros exploratórios. A duração da concorrência real permanece [nao verificado]. Mesmo uma sequência A→B→A pode corresponder a dois atos deliberados.

**Campos consultados:**

- `HistoricoVinculo`: `colaborador`, `tipo`, `motivo`, `posto`, `criado_em`. `app/colaboradores/models.py:565-584`.
- `LogAuditoria`: `modelo`, `objeto_id`, `acao`, `criado_em`, `valor_antes`, `valor_depois`. `app/core/models.py:296-307`.
- Chaves JSON conforme os escritores acima. Credenciais usam `colaborador_id` dentro de `valor_depois`. `app/core/credenciais.py:58-80,141-148,175-181`.

### Sonda 1 — CDV

Executar a partir de `app/`, no ambiente Django correspondente. No backend multitenant, fornecer `SONDA_SCHEMA` com o schema operacional. A escolha do backend e dos apps por tenant consta em `app/config/settings/saas.py:21-51,83-94`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):
    raise Prazo()

signal.signal(signal.SIGALRM, parar)
signal.setitimer(signal.ITIMER_REAL, 74)
logging.disable(logging.CRITICAL)

def medir():
    from django.db.models import Q
    from django.utils import timezone
    from colaboradores.models import HistoricoVinculo
    from core.models import LogAuditoria

    fim = timezone.now()
    inicio = fim - timedelta(days=90)
    atos = defaultdict(list)
    postos = defaultdict(list)
    trans = defaultdict(list)

    hv = HistoricoVinculo.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
        tipo='posto',
        motivo__in=('admissao', 'vinculo', 'desvinculo',
                    'transferencia', 'desligamento', 'reativacao'),
    ).order_by('criado_em', 'pk').values_list(
        'colaborador_id', 'criado_em', 'motivo', 'posto_id'
    )

    for cid, t, motivo, posto in hv.iterator(chunk_size=500):
        integral = motivo in ('transferencia', 'reativacao')
        atos[cid].append((t, integral))

        if motivo in ('admissao', 'vinculo',
                      'desvinculo', 'transferencia'):
            destino = None if motivo == 'desvinculo' else posto
            postos[cid].append((t, destino))

        if motivo == 'reativacao':
            trans[cid, 'situacao'].append(
                (t, 'desligado', 'ativo')
            )

    qs = LogAuditoria.objects.filter(
        criado_em__gte=inicio, criado_em__lt=fim,
    ).filter(
        Q(modelo='Colaborador', acao__in=(
            'fcm_token_removido', 'notificacao_negada',
            'plataforma_mudanca', 'plataforma_backfill',
            'reverter_situacao_afastado'
        )) |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='isento_ponto') |
        Q(modelo='Colaborador', acao='editar',
          valor_depois__has_key='historico_vinculo_id') |
        Q(modelo='User', acao__in=(
            'reset_senha_adm', 'alterar_perfil_adm',
            'reset_onboarding_adm'
        ), valor_depois__has_key='colaborador_id')
    ).order_by('criado_em', 'pk').values_list(
        'modelo', 'objeto_id', 'acao', 'criado_em',
        'valor_antes', 'valor_depois'
    )

    chaves = {
        'plataforma_backfill': ('plataforma_principal', 'plataforma'),
        'reverter_situacao_afastado': ('situacao', 'situacao'),
        'alterar_perfil_adm': ('perfil', 'perfil'),
    }

    for modelo, oid, acao, t, a, b in qs.iterator(chunk_size=500):
        a = a if isinstance(a, dict) else {}
        b = b if isinstance(b, dict) else {}
        cid = b.get('colaborador_id') if modelo == 'User' else oid

        if type(cid) is not int or cid <= 0:
            continue

        duplicado = (
            modelo == 'Colaborador' and acao == 'editar'
            and 'historico_vinculo_id' in b
        )
        if not duplicado:
            atos[cid].append((t, False))

        chave = chaves.get(acao)
        if acao == 'editar':
            chave = (
                ('situacao', 'situacao') if duplicado
                else ('isento_ponto', 'isento_ponto')
            )

        if chave:
            campo, k = chave
            if k in a and k in b:
                trans[cid, campo].append((t, a[k], b[k]))

        if acao == 'plataforma_mudanca':
            # Antes imprestável: interrompe a sequência.
            trans[cid, 'plataforma_principal'].append(
                (t, None, None)
            )

    print('rastros', sum(map(len, atos.values())),
          'colaboradores', len(atos))
    print('coleta_completa', 1)

    for segundos in (1, 5, 30, 60):
        pares = integrais = 0
        ids = set()
        ids_int = set()

        for cid, eventos in atos.items():
            eventos.sort()
            esquerda = n_int = 0

            for i, (t, integral) in enumerate(eventos):
                while (
                    t - eventos[esquerda][0]
                ).total_seconds() > segundos:
                    n_int -= eventos[esquerda][1]
                    esquerda += 1

                n = i - esquerda
                n2 = n if integral else n_int
                pares += n
                integrais += n2

                if n:
                    ids.add(cid)
                if n2:
                    ids_int.add(cid)

                n_int += integral

        print('segundos', segundos,
              'pares_rastros', pares,
              'pessoas', len(ids), 'ids', sorted(ids),
              'pares_com_integral_rastreada', integrais,
              'pessoas', len(ids_int), 'ids', sorted(ids_int))

        retornos = defaultdict(int)
        pessoas = defaultdict(set)

        for cid, eventos in postos.items():
            distintos = []
            for t, destino in eventos:
                if not distintos or distintos[-1][1] != destino:
                    distintos.append((t, destino))

            for (t0, a), (t1, b), (t2, c) in zip(
                distintos, distintos[1:], distintos[2:]
            ):
                if (
                    a == c and a != b and t0 < t1 < t2
                    and (t2 - t1).total_seconds() <= segundos
                ):
                    retornos['posto'] += 1
                    pessoas['posto'].add(cid)

        for (cid, campo), eventos in trans.items():
            eventos.sort(key=lambda x: x[0])

            for (t0, a, b), (t1, c, d) in zip(
                eventos, eventos[1:]
            ):
                if None in (a, b, c, d):
                    continue
                if (
                    a != b and a == d and b == c and t0 < t1
                    and (t1 - t0).total_seconds() <= segundos
                ):
                    retornos[campo] += 1
                    pessoas[campo].add(cid)

        for campo in (
            'posto', 'isento_ponto', 'situacao',
            'perfil', 'plataforma_principal'
        ):
            print('segundos', segundos,
                  'retorno_registrado', campo,
                  retornos[campo], len(pessoas[campo]),
                  sorted(pessoas[campo]))

try:
    modulo = os.environ.setdefault(
        'DJANGO_SETTINGS_MODULE', 'config.settings.saas'
    )
    if modulo in ('config.settings.saas', 'config.settings.prod'):
        if not os.path.isdir('/app/logs'):
            raise Prazo()

    import django
    from django.conf import settings
    settings.LOGGING_CONFIG = None
    django.setup()

    from django.db import connection, transaction

    contexto = nullcontext()
    if hasattr(connection, 'set_schema'):
        from django_tenants.utils import schema_context
        contexto = schema_context(os.environ['SONDA_SCHEMA'])

    with contexto, transaction.atomic():
        with connection.cursor() as cur:
            cur.execute(
                'SET TRANSACTION ISOLATION LEVEL '
                'REPEATABLE READ, READ ONLY'
            )
            cur.execute("SET LOCAL statement_timeout = '74000ms'")
        medir()

    print('completa', 1)
except BaseException:
    print('completa', 0, 'aviso_interrompida', 1)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
PY
```

A sequência de posto utiliza três destinos registrados, com `desvinculo` interpretado conforme o escritor que grava `posto=None`. `app/colaboradores/views.py:737-743`. A reativação usa a transição exigida pela porta. `app/colaboradores/services/colaborador.py:195-201`.

A sonda não consegue recuperar a edição cadastral silenciosa nem o eventual retorno silencioso de `codigo_dominio`. Quantidade de sobrescritas efetivas desse campo [nao verificado].

## 2. VETO-ATO-HUMANO-MOSTRA-E-TRILHA

### 2.a. O que mudou em relação ao x_2

A reabertura atual aceita `autor` e `motivo`, produz uma assinatura validada e grava `reabertura_assinada` na auditoria da transição. `app/chamados/models.py:327-337,1468-1478,1492-1493,1547`, `app/chamados/services/trilha_reabertura.py:29-42`.

O veto continua consultado somente na guarda da reabertura automática. A assinatura permite a passagem humana, porém não contém o dia e o motivo do veto ultrapassado. `app/chamados/models.py:1442-1445,1492-1498,1547`.

| Rastro humano | O que permite identificar |
|---|---|
| `estado_chamado`, via `admin`, encerrado→vivo | Transição humana. `app/chamados/models.py:143-164,231,499-503` |
| `estado_chamado`, `reabertura_assinada` | Autor e motivo da reabertura assinada. `app/chamados/models.py:327-337,1547` |
| `reabrir_por_competencia_reaberta` | Reabertura da competência que retornou sucesso. `app/chamados/services/competencia_trancada.py:51,294-301` |
| Desarquivamento | Pode ser apenas levantamento do véu. `app/chamados/views_arquivar.py:77-101`, `app/chamados/services/arquivo.py:121-138,194-212` |
| Reabertura administrativa de disputa | A nota pode existir mesmo sem transição bem-sucedida do chamado. `app/chamados/services/acoes_disputa.py:275-293` |

O usuário gravado na auditoria, isoladamente, é insuficiente para classificar uma reabertura como humana, pois o escritor também recupera o ator da requisição. `app/core/observ.py:94-102,110-127`.

### 2.b. Juiz real e temporalidade

O juiz registrado é `ponto/services/furos_vetados.py::motivo_do_veto`, em `app/core/juizes.py:310`. A porta `_veto_da_regua` o consulta em `app/chamados/models.py:1227-1246`.

| Insumo | Autoridade | Campos nos models |
|---|---|---|
| Universo e dia do chamado | `app/ponto/services/furos_vetados.py:78-85`, `app/chamados/juizes.py:90-132` | `modulo_origem`, `contexto_json`, `celula`, `colaborador`, `status_local`. `app/chamados/models.py:52,60-66` |
| Vínculo do dia | `app/escala/servico_jornada.py:15-66`, `app/escala/alimentacao.py:240-296` | `CelulaDia.colaborador`, `data`, `escala_geradora`. `app/escala/models.py:1839-1854`. `EscalaColaborador.colaborador`, `tipo_escala`, `data_inicio`, `data_fim`, `ativa`. `app/escala/models.py:1008-1013` |
| Régua degenerada | `app/escala/regua_defesa.py:16-33`, `app/escala/models.py:335-354` | Horas previstas, `intervalo_modo`, `horarios_por_dia`. `app/escala/models.py:49-55,102,202` |
| Régua suspeita | `app/escala/regua_defesa.py:552-560,597-605,639-642` | `regua_confianca`, `regua_avaliada_em`, `regua_dias_baixo`. `app/escala/models.py:1018-1021` |

**O veto de hoje aplicado ao dia antigo pode divergir do veto no momento da reabertura.** Há atualização do escore por avaliação e corroboração e existe trilha parcial das alterações da régua, sem reconstituição integral dos seus insumos históricos. `app/escala/regua_defesa.py:664-667,720-722,762-767`, `app/colaboradores/services/vinculo.py:1081-1119`.

A trilha do veto propriamente dita registra recusas. `app/chamados/models.py:1256-1289`. Portanto:

| Contagem solicitada | Resultado pelo dado fornecido |
|---|---|
| Reaberturas humanas que efetivamente ultrapassaram veto no instante do ato | [nao verificado] |
| Pessoas e dias atingidos naquele instante | [nao verificado] |
| Chamados que ficaram vivos sob aquele veto | [nao verificado] |
| Reaberturas humanas documentadas cujo dia seria vetado pela régua atual | Sonda abaixo |
| Destas, chamados ainda vivos sob veto atual | Sonda abaixo |
| Todos os chamados atualmente vivos em dia vetado | Sonda abaixo |

### Sonda 2 — VETO

A sonda chama `motivo_do_veto`, `vinculo_do_emissor` e `dia_do_fato(fortes=True)`, seguindo precisamente o caminho de leitura do vigia. `app/ponto/services/furos_vetados.py:21-47,88-114`.

```bash
timeout -k 1s 79s env PYTHONDONTWRITEBYTECODE=1 \
  PGOPTIONS='-c default_transaction_read_only=on' \
  python -u - 2>/dev/null <<'PY' || echo 'aviso_interrompida=1'
import os
import signal
import logging
from collections import Counter, defaultdict
from contextlib import nullcontext
from datetime import timedelta

class Prazo(BaseException):
    pass

def parar(*_):

[truncado em 20000 de 29095 caracteres]

## 20/12 01:34 · sessao 5e87eba556d3 · - · - · origem=Ronald (tmux)

**CDV-D3-SAVE-INTEGRAL permanece aberto.** A porta grava a instância inteira após verificar apenas a situação gravada, inclusive na reativação. O desligamento já usa escrita restrita. Dano ocorrido e quantidade de pessoas efetivamente atingidas [nao verificado]. `app/colaboradores/services/colaborador.py:84-91,152-161,184-201`, `app/colaboradores/services/desligamento.py:201,230`.

### Outros escritores no cadastro

Cada escrita abaixo pode coincidir com a janela entre a carga da instância e a gravação integral.

| Escritor | Campos | Evidência |
|---|---|---|
| Passe livre | `isento_ponto` | `app/colaboradores/views.py:184` |
| Vincular/desvincular pelo painel | `posto` | `app/colaboradores/views.py:710,737` |
| Onboarding individual e coletivo | `onboarding_pendente` | `app/colaboradores/views.py:1670,1692` |
| Credenciais administrativas | `deve_trocar_senha`, `perfil`, `foto`, `onboarding_completo`, `fcm_token` | `app/core/credenciais.py:57,73,135,165-166` |
| Login e dashboard | `plataforma_principal`, `atualizado_em` | `app/core/views.py:65-66,167-168` |
| Troca de senha web | `deve_trocar_senha` | `app/core/views.py:298` |
| Onboarding web | Flags, foto, permissões, aceite dos termos, telefone/email e confirmações | `app/core/views.py:484,1051,1067-1080,1096-1097,1116-1126` |
| Aplicativo | `fcm_token`, `plataforma_principal`, `atualizado_em`, `deve_trocar_senha` | `app/api/views.py:2399,2417,2718-2719,2729-2730,2899`; `app/api/views_core.py:997,1053-1054,1064-1065,1234` |
| Sinais de batida/aparelho | `onboarding_completo` | `app/colaboradores/signals.py:86-102,105-119` |
| Cadastro de férias | `data_admissao` | `app/ferias/views.py:151-161` |
| Negativa de notificação | `notificacao_negada_em` | `app/ponto/views.py:1963-1964` |
| Lançamento INSS | `situacao` | `app/ponto/views.py:2548-2568` |
| Reversor INSS agendado | `situacao` | `app/ponto/management/commands/reverter_situacao_afastado.py:73`; `app/config/crons.py:489` |
| Desligamento agendado/efetivo | `data_demissao`, `motivo_desligamento`, `situacao` | `app/colaboradores/services/desligamento.py:201,230`; `app/config/crons.py:481` |
| Limpeza FCM | `fcm_token`, `fcm_removido_em`, `fcm_removido_motivo` | `app/colaboradores/fcm.py:61-62` |
| Importação Nexti | `telefone`, `email_pessoal` | `app/colaboradores/management/commands/importar_telefones_nexti.py:91-113` |
| Backfill de plataforma | `plataforma_principal` | `app/colaboradores/management/commands/backfill_plataforma_fossil.py:73` |
| Normalização identificadores | `cpf` | `app/colaboradores/management/commands/normalizar_identificadores.py:109` |

A escrita de `codigo_dominio` e `matricula_nexti` em `views.py:1331` pertence à admissão recém-criada. A edição de colaborador existente grava esses campos em `app/colaboradores/views.py:1452-1461`. O par relevante é essa edição com vincular, transferir ou reativar. `app/colaboradores/views.py:350,377,1496,1517`; `app/colaboradores/services/desligamento.py:327`.

### Rastros disponíveis

- Histórico de vínculo registra atos e alguns destinos de posto. As vinculações sem mudança textual são omitidas. `app/colaboradores/services/historico_vinculo.py:7-27`.
- Auditoria guarda `isento_ponto`, mudança de perfil, reversão da situação e backfill de plataforma com antes/depois declarados. `app/colaboradores/views.py:191-194`, `app/core/credenciais.py:141-146`, `app/ponto/management/commands/reverter_situacao_afastado.py:77-80`, `app/colaboradores/management/commands/backfill_plataforma_fossil.py:75-79`.
- Há um defeito adicional no rastro da plataforma da API. O valor anterior é lido depois de `gravar` modificar a instância. `app/api/views.py:2729,2749-2751`, `app/api/views_core.py:1064,1084-1086`, `app/colaboradores/services/colaborador.py:134-136`.
- O lançamento INSS cria ou reabre uma ausência e grava `situacao` no mesmo atomic. A auditoria da ausência não identifica inequivocamente esse escritor cadastral. `app/ponto/views.py:2548-2568`, `app/ponto/services/ausencia.py:576-577,732-740,1180-1183`.
- O access log registra ator, rota, status e duração, com retenção configurada de sete dias. `app/core/middleware.py:111-162`, `app/gunicorn.conf.py:48-49`, `app/gunicorn.core.conf.py:40-41`, `app/core/management/commands/rotacionar_access_log.py:31-32,67-83`.

É possível sondar proximidade entre atos registrados e retornos declarados de valor A→B→A em campos com trilhas suficientes. A janela efetiva de concorrência e a reversão silenciosa de `codigo_dominio` continuam retrospectivamente indeterminadas. `app/colaboradores/models.py:311-314,380-381`, `app/colaboradores/views.py:1451-1464`.

## 20/12 01:34 · sessao 4cd94890a646 · - · - · origem=Ronald (tmux)

**VETO-ATO-HUMANO-MOSTRA-E-TRILHA continua aberto.** Desde o anexo, a reabertura passou a aceitar assinatura explícita, que também permite ultrapassar o veto. A assinatura registra autor e motivo humano, mas o veto ultrapassado segue ausente da trilha. `app/chamados/models.py:1442-1445,1473-1478,1492-1498,1544-1558,327-337`.

O juiz real permanece `ChamadoColaborador._veto_da_regua`, que consulta o dia forte, o vínculo e a régua atual. `app/chamados/models.py:1227-1246`, `app/chamados/juizes.py:90-132`, `app/ponto/services/furos_vetados.py:21-47`.

A trilha permite contar três grupos de reaberturas comprovadamente humanas.

- Transições de encerrado para vivo com `via='admin'`. `app/chamados/models.py:143-164,231,499-503`, `app/chamados/catalogo/motor.py:24-31,88-96`.
- Reaberturas assinadas, com autor e motivo. `app/chamados/models.py:327-337,1547`, `app/chamados/services/trilha_reabertura.py:29-42`.
- Reaberturas de competência bem-sucedidas. `app/chamados/services/competencia_trancada.py:51,294-301`.

Desarquivamentos sem assinatura e reaberturas administrativas de disputa não possuem trilha que identifique inequivocamente a transição do chamado. O desarquivamento pode apenas levantar o véu, e a nota de disputa administrativa é registrada mesmo quando `ch.reabrir()` não retorna sucesso. `app/chamados/views_arquivar.py:77-101`, `app/chamados/services/arquivo.py:121-138,194-212`, `app/chamados/services/acoes_disputa.py:275-293`.

A contagem de reaberturas efetivamente vetadas no instante histórico permanece [nao verificado]. A régua muda com avaliações e ações de cadastro. Existe trilha parcial das mudanças de escore, excluindo o carimbo de avaliação, insuficiente para reconstruir integralmente todos os insumos históricos do juiz. `app/colaboradores/services/vinculo.py:1078,1081-1119`, `app/escala/regua_defesa.py:659-665,717-720,763-765`.

Encaminhei ao agente principal a sonda para contar os atos comprováveis, os dias e colaboradores vetados pela régua atual, os respectivos chamados ainda vivos e o vigia global, com os grupos ambíguos separados. Nenhuma contagem de produção foi executada [nao verificado].

## 20/12 01:34 · sessao 2473b22d93fa · - · - · origem=Ronald (tmux)

**CDV-D3-SAVE-INTEGRAL: achado confirmado.**

A cópia ainda grava integralmente na vinculação, transferência, edição e reativação. O desligamento relê sob trava e grava campos específicos. `app/colaboradores/services/colaborador.py:84-91,152-161,184-201`, `app/colaboradores/services/desligamento.py:157-185,201,230`.

As 92 pessoas registradas representam exposição. Sobrescritas efetivamente ocorridas e dinheiro errado exportado permanecem [nao verificado]. `app/docs/BACKLOG.md:2198`.

A sonda entregue ao coordenador conta proximidade entre rastros identificáveis e retornos observados de posto, perfil, situação, isenção e plataforma. Os escritores atuais não registram histórico completo do `codigo_dominio`. `app/colaboradores/views.py:1451-1478`, `app/colaboradores/models.py:311-314,565-584`, `app/core/models.py:296-307`.

- **(1) Já faz?** Parcialmente. `app/colaboradores/services/colaborador.py:126-161`.
- **(3) Cabe na origem?** Requer restringir os campos gravados na porta existente. A validação numérica aceita um código antigo válido. `app/colaboradores/views.py:1382-1384,1461`.
- **(4) Depende de juiz em obra viva?** Nenhuma dependência demonstrada. A classe LOST-UPDATE-AUSENCIA já pousou, aplicando releitura e `update_fields` em outra entidade. `app/docs/BACKLOG.md:2688`, `app/ponto/services/ausencia.py:817,1173,1981`.

## 20/12 01:32 · sessao ee7860bbed84 · ENTRADA-DE-OBRA-1112-1620 · construtor · origem=Code

RESUMO: verde | proximo: Code confere RED e opus final confere APROVA-DIFF | onde: CLAUDE.md:46 [nao verificado]

[Relatório r.md com o diff completo e as linhas exatas alteradas](/tmp/tmp.EI09bMrdoe/r.md).

- Os dois textos foram inseridos literalmente. A LEI-AKITA conserva os 13 itens. `CLAUDE.md:46-49,259-262`
- O extrator reconheceu os quatro nomes, inclusive `CASO-DE-ORIGEM-1812-0825`. `bin/tests/claude_md_regras.ref:18-19,77-78`
- `claude_md_linhas.ref` permanece reservado à sessão. `bin/tests/test_claude_md_regras_preservadas.sh:116-138`

**Mutantes para o Code:** apagar individualmente cada bloco inserido, preservando suas referências. O RED esperado acusa a falta dos respectivos nomes. `bin/tests/test_claude_md_regras_preservadas.sh:66-73`

Suite e execução dos mutantes [nao verificado], conforme a PROVA. [nao verificado]

## 20/12 01:29 · sessao 8fc41a444958 · ENTRADA-DE-OBRA-1112-1620 · leitura · origem=Code

RESUMO: verde | proximo: inserir as duas frases pelo rito da petrea e atualizar as referencias | onde: CLAUDE.md:254 [nao verificado]

### 1. Compatibilidade com a lei viva

**Compatível, com uma ressalva de interpretação.**

- A pergunta (2) mantém o limiar de 10 colaboradores e o destino dos casos abaixo dele. A estratificação qualifica a medição. `CLAUDE.md:247-249`, `x_1_aval_estratifica.txt:1`.
- O LACO já exige medição pela função real. O novo corte reforça essa exigência, conforme também determina a LEI-AKITA 8. `CLAUDE.md:240-243`, `CLAUDE.md:29-30`.
- A MENOS-E-MAIS continua aplicável. A estratificação serve à decisão de escopo e destino por causa. `CLAUDE.md:175-180`, `app/docs/LEIS.md:124`.
- A ressalva é preservar a certificação do cálculo pela bateria de casos e pelas propriedades fixas. Usar a estratificação como certificação colidiria com a LEI-AKITA 13, a L-110 e a L-114. `CLAUDE.md:39-45`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`.
- A origem literal do corte satisfaz a L-117. `app/docs/LEIS.md:140`, `x_1_aval_estratifica.txt:1`.

A diferença de unidades já existe na cópia: colaboradores e dias na abertura, colaboradores e minutos por competência no LACO. O item (1) preserva ambas as medidas. `CLAUDE.md:247`, `CLAUDE.md:241-242`, `x_1_aval_estratifica.txt:1`.

### 2. Alcance dos avais posteriores

**Os dois avais decidiram o encerramento daquela obra.** O primeiro restringiu a investigação aos 17 FN das competências 10 e 12. O segundo destinou os 17 resíduos à lista e encerrou a obra. A regra geral do item (1) permanece vigente. `x_4_avais_posteriores.txt:1-2`, `x_1_aval_estratifica.txt:1`.

### 3. Frase exata proposta

> FOLHA-ESTRATIFICA (corte Ronald FOLHA-ESTRATIFICA-1712-1845). Em toda abertura, LACO e BO, QUANTO AFETA se responde por estratificacao, com afetados pelo rotulo do juiz real e filtro so por atributo de causa (nunca id de colab), testado no universo inteiro da comp ate falso positivo e falso negativo zerados e conferido na comp anterior sem ajuste.

Fonte — `x_1_aval_estratifica.txt:1`.

Inserir depois do trecho literal **“entrada como obra independente.”**, ao final da ENTRADA-DE-OBRA. `CLAUDE.md:254`.

### 4. Frase do CASO-DE-ORIGEM

**Cabe integralmente, sem ajuste.** O ponto de inserção continua sendo depois de:

> novo por DIFF contra o velho e PROIBIDO, e amostra nao e prova. **L-110**.

`CLAUDE.md:45`, `x_3_laudo_caso_de_origem.md:41-43`.

A ampliação do LACO por CLASSE continua dentro do item (c). A sonda do caso de origem antecede a medição de impacto e a decisão. `CLAUDE.md:212-243`, `x_2_aval_caso_de_origem.txt:1`.

### 5. Filtro que não consegue zerar

**Lacuna.** O aval exige FP e FN zerados, mas não estabelece o procedimento geral quando isso é inalcançável. Os avais posteriores resolvem somente os resíduos daquela obra. `x_1_aval_estratifica.txt:1`, `x_4_avais_posteriores.txt:1-2`.

### 6. Referências do selo

Para as duas frases acima, entram estas três linhas em `bin/tests/claude_md_regras.ref`, em ordem lexicográfica:

```text
CASO-DE-ORIGEM
FOLHA-ESTRATIFICA
FOLHA-ESTRATIFICA-1712-1845
```

Conferido pelo extrator literal de `bin/tests/test_claude_md_regras_preservadas.sh:54-56`:

```bash
_regras() {
  "$G" -oE '\bL-[0-9]{3}\b|\b[A-Z][A-Z0-9]*(-[A-Z0-9]+)+\b' "$1" | LC_ALL=C sort -u
}
```

O mesmo commit deve atualizar `claude_md_linhas.ref`, conforme `bin/tests/test_claude_md_regras_preservadas.sh:116-124`.

Resultado dos selos completos e hash Git da cópia [nao verificado].

## 20/12 01:21 · sessao f3215550911b · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code certificar os modulos e revisar as tres familias D5 | onde: app/ponto/tests/test_porta_celula_dia.py:160

**Cura entregue nos 14 arquivos autorizados.** `python3 -m py_compile` e `git diff --check` retornaram 0. Todas as asserções preexistentes foram preservadas na comparação AST.

- [r.md — relato por teste, atos encerrados, D2 e módulos a rodar](/tmp/tmp.PVsfagVYNA/r.md) [nao verificado]
- [Diff completo da frente B](/tmp/tmp.PVsfagVYNA/frente_b.diff)

Os registros E/C das fixtures são encerrados pelo instrumento existente. Os casos que exigem commit real usam `TransactionTestCase`. Os testes concorrentes aguardam a segunda conexão antes da aquisição real das travas. (`app/chamados/tests/_ato_da_fixture.py:17-35`, `app/ponto/tests/test_o10b_editar_dia_troca.py:65-69`, `app/chamados/tests/test_e4c_f5_passivo_releitura.py:86-113`.)

### Achados D5 preservados

- Quatro POSTs de fase sujeitos à trava da matrícula anterior (`app/colaboradores/tests/test_fase_12x36_tela.py:127,168,223,263`).
- O segundo colaborador do O207 (`app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:219`).
- A abertura explícita da lavra depois de C já registrado (`app/ponto/tests/test_porta_celula_dia.py:160-178`).

### Mutantes para certificação

Restaurar os registros residuais das fixtures, inverter a ordem E/C ou recolocar o concorrente após a aquisição real das travas. Esses mutantes devem reproduzir as respectivas recusas dos grupos 1, 2 e 3. (`app/ponto/services/cadastro_futuro.py:49-67`, `app/chamados/services/passivo_validado.py:440-442`.)

Suite, RED executado e morte dos mutantes **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## 20/12 01:21 · sessao 9663b1fe8e2b · ENTRADA-DE-OBRA-1112-1620 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: seguir rito da petrea | onde: CLAUDE.md:217–254

### 1. Fidelidade aos cortes

**Conforme.**

- **Gatilho por classe:** preserva a comparação entre verificadores consecutivos da mesma obra, os trechos dos dois laudos, o rito decisório e o registro por disparo. Vale inclusive com arquivos diferentes. (x_2_aval.txt:3–6; CLAUDE.md:217–224)
- **Quarta pergunta:** preserva juiz, célula ou entrada de juiz em unificação, destino como fatia k/N da dona e aplicação às obras vivas na próxima colheita. (x_2_aval.txt:2–4; CLAUDE.md:245–254)
- **Medida de impacto:** coincide integralmente com a frase corrigida no laudo, incluindo as condições cumulativas das obras antigas e do limite de 10 colaboradores. (x_3_laudo_impacto.md:9; app/docs/CORTES.md:736; CLAUDE.md:240–243)

### 2. Integridade do diff

**Conforme.** A reversão das alterações em memória reproduziu os três hashes anteriores informados no anexo x_1 (`c0a79b69b`, `d408abd5c`, `d20145930`). O restante do texto está preservado, inclusive sua ordem.

Os SHA-256 calculados das três linhas substituídas correspondem exatamente às três retiradas da referência.

| CLAUDE.md anterior | Hash retirado (prefixo) |
|---|---|
| 217 | `b02cc17a42ef` |
| 237 | `570729b7cb09` |
| 238 | `dbc81e96618b` |

A comparação do multiconjunto completo de linhas encontrou **zero diferenças**, e a conferência dos nomes de regras encontrou zero ausências. Os três novos nomes estão registrados. (bin/tests/test_claude_md_regras_preservadas.sh:54–56,116–129; bin/tests/claude_md_regras.ref:61,115–116)

### 3. Compatibilidade

- PARADA 2 e 3, MENOS-E-MAIS e L-117 preservadas. (CLAUDE.md:175–180,189–203,224–235)
- PARADA 4, PARADA 5 e B3 continuam aplicáveis. A redução de escopo respeita expressamente os bloqueios e portões vigentes. (CLAUDE.md:243; .claude/skills/paradas-e-avais/SKILL.md:20–46)
- A skill de verificação remete ao LACO em seus próprios termos. Os bloqueios do PRINCIPIO 7b continuam soberanos. (CLAUDE.md:158–170; .claude/skills/cura-e-selos/SKILL.md:42–57)

### 4. Consumidores

| Consumidor | Conferência |
|---|---|
| Selo de preservação | Referências conferidas por hash. `bin/tests/test_claude_md_regras_preservadas.sh:122–150` |
| Selos com recortes por âncora | Âncoras preservadas. `bin/tests/test_agente_no_modelo.sh:359–369,433–440`; `bin/tests/test_lei_akita.sh:44–47`; `bin/tests/test_suite_sh.sh:22–33` |
| Hook Stop | Lê BACKLOG e RELATO. `bin/hook_stop_fila1.py:1754–1784` |
| Wrapper e disjuntor | Tratam o arquivo por conteúdo integral e caminho. `bin/codex_pergunta.sh:274–301,357–358`; `bin/disjuntor.py:3098–3105` |
| Publicação do RELATO | Mantém o arquivo integral na raspagem. `bin/relato.sh:226–246` |

Nenhuma quebra identificada nesses leitores por inspeção estática.

### Fila — 2 achados preexistentes

1. **FOLHA-ESTRATIFICA:** falta incorporar a estratificação exigida para a pergunta (2). O encerramento da medição está registrado. (app/docs/CORTES.md:743; app/docs/BACKLOG.md:2634; CLAUDE.md:247–248)
2. **CASO-DE-ORIGEM:** falta incorporar o portão do caso de origem e sua sonda no LACO, pelo corte próprio. (app/docs/CORTES.md:747; CLAUDE.md:39–44,212–243)

**Limites:** execução integral dos selos, hash do commit e cumprimento efetivo dos ritos de pouso [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 20/12 01:20 · sessao 3a01dfd705c9 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: integrar assinaturas com a frente de fixtures e certificar REDs | onde: app/escala/tests/test_vigencia_um_escritor.py:106

- [Relatório r.md com censo e mutantes K7, K8 e K9](/tmp/tmp.RwunLf3Pzm/r.md)
- [Diff completo](/tmp/tmp.RwunLf3Pzm/o50.diff)

Sintaxe dos 46 arquivos alterados aprovada pelo `py_compile`. O censo estático encontrou 35 leituras de relógio e 21 entradas na catraca de folga, sem divergências dos respectivos tetos.

Quatro arquivos da frente paralela precisam receber as assinaturas novas. As causas dos grupos 21 e 22, a suíte e a execução dos mutantes continuam [nao verificado]. [nao verificado]

## 20/12 01:04 · sessao d966294c69ac · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code executar teste, RED e M5 | onde: app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107

- **D1:** comentário corrigido conforme o significado do mapa em `app/ponto/services/fechamento_lista.py:83`. Alteração em `app/ponto/views.py:1198-1200`.
- **D2:** célula gerada pela porta real, dois vínculos cobrindo o último dia, precedência sem geradora escolhendo A e referências singular e em lote exigindo B. `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:107-132`.
- **D3:** asserções existentes preservadas. A janela invertida permanece fora desta volta. `app/escala/alimentacao.py:382-393`.

Sintaxe conferida com `python3 -m py_compile`, rc 0, nos dois arquivos alterados. `git diff --check` passou. Suite, RED e morte do mutante [nao verificado]. [nao verificado]

## M5

Ao omitir `celulas`, a precedência escolhe A (`app/escala/alimentacao.py:283-298`). A falha esperada é na asserção do lote em `app/ponto/tests/test_vinculo_de_referencia_em_lote.py:132`, no teste `test_RED_lote_respeita_geradora_encerrada_com_vigencia_sobreposta`.

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero`, rc 0.

```diff
diff --git a/app/escala/alimentacao.py b/app/escala/alimentacao.py
--- a/app/escala/alimentacao.py
+++ b/app/escala/alimentacao.py
@@ -370 +370 @@
-    return {(cid, d): vinculo_do_dia(cid, d, _escs.get(cid, []), celulas=_cels) for cid, d in _pares}
+    return {(cid, d): vinculo_do_dia(cid, d, _escs.get(cid, [])) for cid, d in _pares}
```

## Diff da entrega

```diff
diff --git a/app/ponto/tests/test_vinculo_de_referencia_em_lote.py b/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
index ac872a202..c65c7120a 100644
--- a/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
+++ b/app/ponto/tests/test_vinculo_de_referencia_em_lote.py
@@ -104,6 +104,33 @@ class VinculoDeReferenciaEmLoteTest(TestCase):
             self.assertEqual([lote[c.pk].tipo_escala.tipo_ciclo for c in (unico, troca, encerrado)],
                              ['12x36', '12x36', '12x36'])
 
+    def test_RED_lote_respeita_geradora_encerrada_com_vigencia_sobreposta(self):
+        from escala.alimentacao import (celulas_do_periodo, escalas_do_periodo,
+                                        vinculo_cobre_a_data, vinculo_do_dia, vinculos_de_referencia)
+        from ponto.services.fechamento import vinculo_de_referencia
+
+        ini, fim = JANELA_11
+        colab = self._colab(0, self.posto11)
+        # A celula nasce de B enquanto ele esta ativo. A passa a cobrir o
+        # mesmo dia depois do encerramento de B, com inicio distinto.
+        encerrado = self._vinculo(colab, self.te12, fim, fim, encerrado=True)
+        ativo = EscalaColaborador.objects.create(
+            colaborador=colab, posto=colab.posto, tipo_escala=self.te5,
+            data_inicio=ini, ativa=True, data_ancora_colaborador=ini)
+
+        celulas = celulas_do_periodo([colab.pk], ini, fim)
+        self.assertEqual(celulas[colab.pk, fim].escala_geradora_id, encerrado.pk)
+        escalas = escalas_do_periodo(colab.pk, ini, fim,
+                                     mais={c.escala_geradora_id for c in celulas.values()})
+        self.assertCountEqual([ec for ec in escalas if vinculo_cobre_a_data(ec, fim)],
+                              [ativo, encerrado])
+        # Sem o carimbo da celula, a precedencia escolheria o ativo.
+        self.assertEqual(vinculo_do_dia(colab.pk, fim, escalas, celulas={}), ativo)
+
+        singular = vinculo_de_referencia(colab.pk, ini, fim, escalas, celulas)
+        self.assertEqual(singular, encerrado)
+        self.assertEqual(vinculos_de_referencia({colab.pk: JANELA_11}), {colab.pk: encerrado})
+
     def _dupla_com_troca_posterior(self, indice):
         # A troca de 11/09 ocorre fora da competencia do corte 11, mas
         # dentro da janela default 21. O primeiro tambem tem o fim orfao.
diff --git a/app/ponto/views.py b/app/ponto/views.py
index a4968e5d8..a012f2040 100644
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -1196,8 +1196,8 @@ def fechamento_mensal(request):
         pode_aprovar, n_sem_ancora = False, None
     sem_calculo = sum(1 for r in resumos if not r['fechamento'])
     # 31/07 PERF: era 1 EXISTS por colaborador dentro do laco (465 queries
-    # na J.A). O conjunto de quem TEM escala ativa ja e derivavel de _esc_lbl,
-    # montado numa query so la em cima.
+    # na J.A). _esc_lbl guarda o vinculo de referencia da competencia,
+    # e a chave falta quando nenhum dia da janela tem vinculo que responda.
     sem_escala = sum(1 for r in resumos if r['colaborador'].pk not in _esc_lbl)
     return render(request, 'ponto/fechamento.html', {
         'empresas': empresas,
```

## 20/12 01:01 · sessao 5c6f87cd8672 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: achado | seguem vermelhos 19 grupos | producao 2 | proximo: curar contratos de preparo, fixtures e selos numa volta | onde: app/ponto/services/cadastro_futuro.py:26-38,49-87

## 1. Resultado da leitura da c9

A contagem reúne 19 grupos com falha ainda demonstrável pela leitura, incluindo um grupo com parte dos testes cuja causa foi removida na c9. Outros três grupos têm resultado indeterminado. Os dois grupos de produção correspondem a infrações estruturais dos contratos existentes de relógio e de folga lançada. Incidência efetiva em produção [nao verificado]. [nao verificado]

A execução integral na c9 e a execução na base `90bcd7bdb` estão [nao verificado]. A cópia disponibilizada não contém o histórico Git.

### Grupo 1 — Entrega exigida depois de um ato anterior

**Segue vermelho em parte. Causa predominante nas fixtures.**

O preparo exige Empresa antes de Colaborador. A cada aquisição, o registro permanece na fila de `on_commit` até terminar a transação. O `TestCase` mantém aberta uma transação que atravessa atos que, em produção, teriam commits independentes. O próprio repositório documenta essa diferença e fornece um mecanismo de encerramento de ato de fixture. (`app/ponto/services/cadastro_futuro.py:49-67`, `app/folha/export.py:650-665`, `app/chamados/services/trava_do_colaborador.py:32-84`, `app/chamados/tests/_ato_da_fixture.py:1-29`.)

**Testes que conservam a causa:** [nao verificado]

| Arquivo em `app/` | Testes do x1 | Evidência na c9 | [nao verificado]
|---|---|---|
| `chamados/tests/test_a27_recusa_com_dono.py` | `test_lote_classe_a_reverte_so_o_item_cuja_consulta_do_lote_falha` | Atendimento preparado anteriormente, linhas 220-239, 278-288 e 441-465. |
| `chamados/tests/test_bug_par_projetado.py` | `test_RED_6_lote_trava_colaborador_disputa_e_chamados_antes_da_batida`, `test_9_lote_trava_as_quatro_antes_da_batida` | Validação antecede o lote, linhas 426-434 e 776-785. |
| `chamados/tests/test_o330_plantio_nao_abre_turno.py` | Os seis testes vermelhos de `ReparoNaoAbreTurnoTest` | Criação de dois colaboradores e preparação anterior ao lote, linhas 56-88 e 125-128. |
| `colaboradores/tests/test_feriado_por_posto.py` | `test_A3_ajustar_marca_muda_PELA_PORTA_e_desfazer_nasce_pela_nova` | Atos sucessivos na mesma transação de teste, linhas 803-813. |
| `colaboradores/tests/test_vincular_folga_view.py` | `test_post_grava_calendario_e_materializa`, `test_vazio_volta_ao_padrao_do_template` | A troca de calendário precede materialização, `app/colaboradores/views.py:248-253`, `app/colaboradores/services/vinculo.py:492`. |
| `escala/tests/test_termometro_camada3.py` | `test_realocar_para_destino_pela_porta_unica` | Segundo colaborador criado antes da realocação, linhas 89-100. |
| `escala/tests/test_vigencia_um_escritor.py` | `test_a_porta_humana_RECUSA_com_mensagem` | Dois donos no ato da fixture, linhas 102-117. |
| `ponto/tests/test_declarar_dia.py` | `test_MORDE_a_folga_declarada_fecha_o_chamado_do_dia` | Preparação anterior ao declarar, linhas 161-175. A folga continua entrando por `app/ponto/services/declarar_dia.py:179-212`. |

Os onze `setUpClass` de `P1MatrizTrocaNaMeiaNoite`, `Adversariais`, `Bordas`, `EditarDiaContrato`, `FixtureDoCadastro`, `Golden`, `AtomicidadeETravas`, `FixtureDaPermuta`, `NadaSaiAntesDoCommit`, `PermutaEfetiva` e `RegrasDaLei` têm a mesma causa. A fixture compartilhada cria quatro colaboradores e depois regenera o passado, mantendo registros anteriores de C. (`app/ponto/tests/test_o10b_editar_dia_troca.py:87-93`, `app/ponto/tests/test_o10d_permuta_reciproca.py:54`, `app/colaboradores/models.py:427-438`.)

**Causa removida pela mudança da c9, resultado integral ainda [nao verificado]:**

A c9 passou a preparar E antes de C na geração inicial de período passado quando ainda não existe C registrado. (`app/ponto/portas/celula.py:1524-1526`.)

- `HistoricoVinculoTest`: os dois vermelhos.
- `PosVinculoTest`: os dois vermelhos.
- `PortaAncoraTest`: os dois vermelhos.
- `TemplateRegeneraCelulasTest`: os dois vermelhos.
- `VinculoRegeneraCelulasTest`: `test_trocar_template_pela_porta_regenera_passado`.

Essas classes utilizam a preparação compartilhada de `app/colaboradores/tests/test_vinculo_regenera_celulas.py:20-26`.

Também têm a causa original removida pela geração antecipada:

- `test_MORDE_com_data_fim_declarada_regenera` — `app/escala/tests/test_e4_regenerar_recusa_sem_vigencia.py:36-41`.
- `test_stale_gritado_e_zerado_pos_regen` — `app/escala/tests/test_celula_dia.py:323-333`.
- Os quatro erros de `CausasParciaisComAtaTest` que passam pelo signal de vigência — `app/folha/tests/test_causas.py:474-479,601-605,799-813`.
- `test_MORDE_corrigido_o_cadastro_pela_porta_o_par_sai_da_lista` — `app/ponto/tests/test_col129_teto_vira_lista.py:184-198`.
- `test_RED_R5_competencias_10_e_11_entregues_sob_trava` — `app/ponto/tests/test_abandono_nucleo.py:55-78,128-153`. O comando já adquire E antes das consultas de entrega em `app/ponto/management/commands/marcar_abandono_provisorio.py:73-99`.

**Indeterminados dentro deste grupo:**

- Os quatro testes de `FaseMarcadaNoCalendario`. [nao verificado]
- `test_MORDE_caso_2_sem_batida_no_trecho_a_data_declarada_vale_igual`.
- Os dois testes de `FuroSemPremissaTest`. [nao verificado]
- `test_falha_apos_reescrita_desfaz_segmento_e_a_mesma_lista_pode_ser_retomada`.
- `test_ela_repassa_a_abertura_da_lavra_porque_o_uso_e_competencia_exportada`.

A existência de C anterior, o caminho da fixture e o dia utilizado na regeneração determinam se a nova preparação do gerador resolve o erro. (`app/colaboradores/tests/test_fase_12x36_tela.py:46-70`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:83-90`, `app/escala/tests/test_bug135_furo_sem_premissa.py:45-65`, `app/escala/tests/test_cura_de_fase_virada_data.py:59-73,169-198`, `app/ponto/tests/test_porta_celula_dia.py:160-178`.)

**Cura:** reproduzir as fronteiras dos atos mediante `TransactionTestCase` ou preparação de fixture com encerramento dos registros pertencentes ao próprio ato. Conservar as asserções de ordem E/C, rollback, plantio e aplicação. (`app/chamados/tests/_ato_da_fixture.py:15-29`.)

A existência de uma falha equivalente nas portas humanas de produção deste grupo está [nao verificado].

### Grupo 2 — Universo ampliado depois da trava do colaborador

**Segue vermelho. Teste/fixture.** [nao verificado]

São os 14 blocos:

- `CelulaDiaTest`: paridade, idempotência e editada/passado imutáveis.
- `ChokepointFase2Test`: os três herdados e `test_juiz_le_celula_editada`.
- `DnaContratoTest`: os três herdados, backfill, DNA congelado e vocabulário/conteúdo.
- `TripwireCelulasTest.test_feriado_relampago`.

A fixture cria dois colaboradores sem matrícula explícita. O segundo `save` registra a trava do primeiro para calcular a matrícula. A geração posterior alcança ambos e encontra universo parcialmente travado. A c9 mantém essa recusa. (`app/escala/tests/test_celula_dia.py:34-49,400-407`, `app/colaboradores/models.py:427-438`, `app/ponto/services/cadastro_futuro.py:63-67`.)

**Cura:** preparar a fixture com atos concluídos e conservar os contratos de paridade, imutabilidade, idempotência e DNA. Arquivo `app/escala/tests/test_celula_dia.py`.

### Grupo 3 — Concorrência instrumentada na fronteira antiga

**Segue vermelho. Teste que descreve a forma antiga.** [nao verificado]

Os sete testes são: [nao verificado]

- `GuardaPlantioS144ConcorrenteTest.test_RED_passivo_foto_velha_recusa_escopo_e_mesa_valida_mesmo_pk`.
- `PassivoReleituraTest.test_RED_batida_fora_do_slot_muda_a_classe_com_TS_igual`.
- `test_RED_conferencia_da_avulsa_recusa_o_grupo_sem_DATA_EM_DISPUTA`.
- `test_RED_corte_da_empresa_muda_a_competencia_com_dia_e_TS_iguais`.
- `test_RED_data_evento_muda_o_dia_com_TS_e_competencia_iguais`.
- `test_RED_marco_fixo_muda_o_TS_com_dia_e_competencia_iguais`.
- `test_RED_slot_do_contexto_muda_o_dia_e_a_competencia_sem_data_evento`.

O lote prepara E/C/D/Ch/P antes de `travar_o_ato_do_plantio`. Os testes interceptam essa segunda operação e esperam outra conexão concluir a alteração. A outra conexão encontra as linhas já travadas. Essa configuração explica os timeouts fornecidos no x1. (`app/chamados/services/passivo_validado.py:430-442`, `app/ponto/services/cadastro_futuro.py:44-87`, `app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:99-112,317-338`.)

**Cura:** posicionar o concorrente depois da fotografia inicial e antes da aquisição real, mantendo a segunda conexão, as mutações, a recusa por escopo alterado e os controles de ausência de gravação e validação posterior do mesmo PK. Os testes continuam exercitando as travas reais. (`app/chamados/tests/test_e4c_f5_passivo_releitura.py:49-102`, `app/chamados/tests/test_e4c_f5_guarda_plantio_s144.py:317-338`.)

A atribuição desses timeouts simplesmente à carga está [nao verificado].

## 2. Testes sem banco e fixtures quebradas [nao verificado]

| Grupo | Testes | Causa na c9 e cura | [nao verificado]
|---|---|---|
| **4 — Passivo sem banco** | Os cinco vermelhos de `DiaDoPassivoValidadoTest` | Seguem vermelhos. Dublês omitem `entregas_travadas`, `PerguntaDisputa` e a classe de exceção usada pelo `except`. Reconstituir o preparo e a exceção no ambiente AST. `app/chamados/tests/test_dia_batida_c1.py:16-30,44-90`, `app/chamados/tests/e4_apoio.py:52-77`, `app/chamados/services/passivo_validado.py:441,460,522`. |
| **5 — Plano de folgas sem banco** | L1, L2 e L3 de `EscalaNaoDescreveC5Test` | Seguem vermelhos. O teste substitui módulos de travas e `_travar_correcao`. A c9 prepara o universo coletivo na view. Reconstituir a transação simulada e os dublês de E/C. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:50,78-81,100`, `app/escala/views_plano_folgas.py:117-126`, `app/escala/folgas.py:440,469`. |
| **6 — Município sem banco** | `test_atomic_definir_municipio_desfaz_update`, `test_atomic_municipio_desfaz_save` | Seguem vermelhos. O dublê substitui `colaboradores.models` por módulo que contém somente `Posto`. Acrescentar Posto ao módulo preparado, preservando Colaborador. `app/ponto/tests/test_cadastro_futuro_c3.py:182-218`, `app/ponto/services/cadastro_futuro.py:20`, `app/colaboradores/services/estrutura.py:86,125`. |
| **7 — Mensal sem banco** | `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` | Segue vermelho. Dublê de `cadastro_futuro` omite `preparar_regeneracao`. Completar o dublê. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:372-389`, `app/escala/services/cadastro_tipo.py:312-318`. |
| **8 — Resolver hora sem banco** | Os doze vermelhos de `ResolverHoraTest` | Seguem vermelhos. Falta `colaboradores_travados` no dublê da trava. Completar preparo e registro coerentes. `app/ponto/tests/test_resolver_f1a.py:115-116`, `app/chamados/services/validacao.py:759-764`, `app/chamados/services/trava_do_colaborador.py:55`. |
| **9 — Importação de patch** | `FormaDaPortaTest.test_reparar_none_recusa_sem_escrever` | Segue vermelho. `patch` é chamado e não importado. `app/ponto/tests/test_cadastro_futuro_c5e.py:18,250`. |
| **10 — Fixture O317** | Os 17 blocos de `O317B2LavraUnicaTest`, R1 a R13 | Seguem vermelhos. Chamada de `setUpTestData` sobre fixture que fornece `setUp` de `TransactionTestCase`. Extrair preparação reutilizável entre as duas classes. `app/chamados/tests/test_o317_b1_lavra_unica.py:43-58`, `app/chamados/tests/test_o317_passivo_pela_porta.py:41-64`. |
| **11 — CPF da fixture O199** | `test_MORDE_C5_aceite_desfaz_carimbo_e_folga_se_fecho_falha` | Segue vermelho. Sufixo alfanumérico deixa dez dígitos após normalização. Usar identificador sintético numérico único. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:82,305`, `app/colaboradores/models.py:418`, `app/core/identifiers.py:39-43`. |

### Mordidas que devem permanecer

- **Grupo 4:** corte de competência, overnight, dia forte, primeira entrada exportada e distinção dry/apply. (`app/chamados/tests/test_dia_batida_c1.py:161-252,296-310,426-460`.)
- **Grupo 5:** recálculo e pauta DP, conservação do TXT e confirmação do calendário sem foto. (`app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:149-191`.)
- **Grupo 6:** falha após a escrita desfaz a alteração do município. (`app/ponto/tests/test_cadastro_futuro_c3.py:75-107,182-218`.)
- **Grupo 7:** invalidação das duas competências tocadas, preservação da vizinha e ausência de recálculo no commit. (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:383-389`.)
- **Grupo 8:** irmã correta, horários declarados, implausibilidade, rollback de resposta/nota/log, identidade dos pares, competência overnight, idempotência e batida retratada. (`app/ponto/tests/test_resolver_f1a.py:261-507`.)
- **Grupo 9:** recusa de `hoje=None` antes de classificar/escrever, com controle positivo. (`app/ponto/tests/test_cadastro_futuro_c5e.py:241-252`.)
- **Grupo 10:** lavra única, retrato, pauta, hash, vizinha, rollback, recuperação do oráculo e alterações de corte, feriado e CCT. (`app/chamados/tests/test_o317_b1_lavra_unica.py:139-646`.)
- **Grupo 11:** reversão do carimbo de aceite e da folga quando o fechamento falha. (`app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:307-317`.)

## 3. Demais vermelhos determinísticos

### Grupo 12 — Contagem de callbacks do E2

**Segue vermelho. Teste da forma anterior.** [nao verificado]

`CustoDoE2SemFalta.test_custo_do_E2_sem_falta_aberta_e_medido` espera um callback. A preparação acrescentou dois sentinelas de trava na fila usada pelo teste. (`app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329-335`, `app/folha/export.py:616-618`, `app/chamados/services/trava_do_colaborador.py:74-84`.)

**Contrato:** distinguir os sentinelas pelo tipo, exigir um callback funcional do E2 e conservar seu teto de quatro consultas. O custo efetivo na c9 está [nao verificado]. O agendamento mensal também precisa permanecer observável. (`app/ponto/portas/celula.py:680-697,1471-1482`.)

### Grupo 13 — Primeira consulta do gerador de fotos

**Segue vermelho. Testes da forma anterior.** [nao verificado]

- `test_materializa_e_carrega_provenance`.
- `test_sincronizar_foto_futura_trava_o_vinculo_e_grava_a_foto`.

O preparo agora consulta e trava o dono antes de travar o vínculo. A asserção da primeira consulta ficou incompatível com a ordem introduzida. (`app/escala/tests/test_gerador_folgas.py:42-68,94-102`, `app/escala/folgas.py:175-180,710-715`, `app/ponto/services/cadastro_futuro.py:39-70`.)

**Cura:** exigir E quando aplicável, C antes de EC, e EC antes da escrita da foto. Conservar as verificações de procedência, materialização e trava das células.

### Grupo 14 — Catraca do ativo

**Segue vermelho. Detector da forma anterior.**

`test_guarda_estrutural_da_arvore_sem_sitio_novo_nem_lista_velha`.

A leitura `ativa=True` permanece em `_propagar_regeneracao_template`, agora através de `qs`. O scanner reconhece a raiz do modelo e seus aliases, mas perde a raiz do queryset. (`app/escala/services/cadastro_tipo.py:340-346`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:127,278-291,350-355`.)

**Cura:** recuperar a detecção do sítio explicitando a consulta equivalente no código ou fazendo o detector acompanhar o queryset. A retirada da exceção permanece condicionada à cura real do sítio.

### Grupo 15 — Leituras de relógio acima do teto

**Segue vermelho. Produção da obra, infração estrutural.**

Abrange `CatracaDoRelogioNoInteriorTest.test_catraca_so_encolhe` e os mutantes:

- `test_a_catraca_MORDE_anotacao_sem_valor_nao_apaga`
- `test_a_catraca_MORDE_apelido_por_desempacotamento`
- `test_a_catraca_MORDE_escopo_de_comprehension_e_lambda`
- `test_a_catraca_MORDE_leitura_dentro_do_alvo`
- `test_a_catraca_MORDE_leitura_nova_com_apelido`
- `test_a_catraca_MORDE_nome_atribuido_ao_relogio`
- `test_a_catraca_MORDE_none_por_variavel`
- `test_a_catraca_MORDE_none_posicional`
- `test_a_catraca_MORDE_valor_resolvido_antes_do_alvo`
- `test_a_catraca_MORDE_value_none`
- `test_a_catraca_MORDE_walrus_none_no_argumento`
- `test_def_class_import_redefinem_o_nome`

Os mutantes exigem que o censo encontre exclusivamente o furo que cada teste introduz. Os nove excedentes reais contaminam essas comparações. (`app/ponto/tests/test_cadastro_futuro_c5e.py:601-611,629-651,695-704`.)

#### Inventário sítio a sítio

| Sítio na c9 | Classificação |
|---|---|
| `app/colaboradores/services/estrutura.py:85` — `atualizar_posto` | Leitura deslocada de `_evento_do_municipio`. |
| `app/colaboradores/services/estrutura.py:124` — `definir_municipio_posto` | Outra materialização da leitura deslocada. |
| `app/colaboradores/services/vinculo.py:887` — `encerrar_vinculo` | Leitura para preparar E/reparentamento. |
| `app/colaboradores/services/vinculo.py:1039` — `criar_trecho_retroativo` | Leitura para o novo preparo. |
| `app/colaboradores/services/vinculo.py:1053` — `corrigir_vinculo_retroativo` | Leitura para o novo preparo. |
| `app/escala/folgas.py:176` — `gerar_foto_folgas` | Leitura ligada ao preparo. |
| `app/escala/folgas.py:356` — `lancar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:438` — `alterar_folga` | Fallback de relógio interior. |
| `app/escala/folgas.py:615` — `reparentar_folgas_do_colaborador` | Fallback de relógio interior. |
| `app/colaboradores/services/pos_vinculo.py:62` — `reconciliar_apos_vinculo` | Leitura já admitida, teto 1. O excedente é injetado pelo mutante. |
| `app/colaboradores/services/vinculo.py:614` — `fechar_vigencia` | Leitura introduzida pelo próprio teste mutante. |

O teto antigo de `_evento_do_municipio` permanece em `app/ponto/tests/test_cadastro_futuro_c5e.py:353`. As injeções em `fechar_vigencia` e `reconciliar_apos_vinculo` estão nas linhas 629-651 e 695-704 do mesmo arquivo. A origem histórica exata contra a base está [nao verificado].

**Portas humanas e consequências possíveis:**

- A vinculação de folgas escolhe os meses por um dia e o materializador lê novamente o relógio para preparar e relavrar. Na virada do mês, os dois recortes podem divergir. (`app/colaboradores/views.py:248-253`, `app/escala/folgas.py:176-180,299-318`.)
- O encerramento de vínculo calcula o dia do fim na tela e o serviço lê outro dia para determinar o preparo. (`app/escala/views.py:504`, `app/colaboradores/services/vinculo.py:887-889`.)
- A correção retroativa fixa o dia na borda, mas os escritores e signals podem reler durante o ato. (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:196-219,232-238`, `app/colaboradores/services/vinculo.py:1039-1055`, `app/escala/signals.py:66,112`.)

Uma manifestação concreta em produção está [nao verificado].

**Cura:** descer o mesmo `hoje` desde a borda até os escritores e leitores. Retirar os sítios desaparecidos do teto e reduzir o total na mesma volta, conforme `app/ponto/tests/test_cadastro_futuro_c5e.py:608-611`.

### Grupo 16 — Segunda seleção da folga lançada

**Segue vermelho. Produção da obra, infração estrutural.**

`CatracaFolgaLancadaUmJuizTest.test_so_encolhe` acusa dois sítios dentro de `preparar_regeneracao`, a leitura da origem e o filtro de FolgaDia manual. Ambos permanecem na c9. (`app/ponto/services/cadastro_futuro.py:26-38`, `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:86-108,139-181`.)

A consulta dimensiona a necessidade de travar E antes de C devido ao possível reparentamento. Os escritores de vínculo a alcançam em `app/colaboradores/services/vinculo.py:888-889,1040-1041,1054-1055,1189,1209`. O signal e a porta que migram a folga estão em `app/escala/signals.py:176-193` e `app/escala/folgas.py:592-626`.

**Cura:** reaproveitar a autoridade de carregamento e julgamento da folga lançada, preservando todas as candidatas, inclusive as presas em vínculos anteriores. O carregador e o predicado existentes estão em `app/ponto/precedencia.py:226-271`. Preservar a consulta coletiva, o recorte e a necessidade de E.

O x1 demonstra a violação do selo. Folga migrada incorretamente ou entrega alcançada

[truncado em 20000 de 29220 caracteres]

_5352 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
