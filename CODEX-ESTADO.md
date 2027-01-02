# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 01:48** · publicado em **02/01/2027 01:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/01 01:48 · sessao a52ea0d8782b · - · - · origem=Ronald (tmux)

**Tranca:** a duplicação está em `app/ponto/services/fechamento.py:1862-1869`. K4 pode conservar o retorno antecipado sem empresa e usar `return tranca_viva(empresa_id, mes, ano).exists()`. K7 já usa `.first()`, devolvendo objeto ou `None` (`app/ponto/services/fechamento.py:1849-1860`). Zero consultas sem empresa, uma com empresa, mesmo filtro e nenhum import novo. O campo determinante é `reaberto_em` (`app/ponto/models.py:982-1008`).

**Ato humano:** a autoridade já funciona e tem leitores. Declarar em camada 2, com cinco composições efetivas: K4, K9, K10, F6 e `janela_atual`. O censo em memória confirmou ausência de ciclo e incertezas novas. A declaração faz o censo parar nesta autoridade, exigindo redistribuição das composições antigas e ajuste do limite tarefa→F6 (`app/core/management/commands/gerar_diagrama.py:957-971`; `app/core/juizes.py:2210-2235`).

A tranca sem TXT no ato não barra, holerite próprio publicado sempre barra, TXT em qualquer competência tocada exige consultar todas as trancas, e F6 só é dispensada na competência com TXT. O memo conserva fontes por competência, sem agregar a resposta final (`app/ponto/services/fechamento.py:2048-2115`). Testes existentes provam virada, guarda, holerite e memo (`app/ponto/tests/test_dia_causa_e_guarda.py:82-118`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1460-1497`).

RED proposto em `app/ponto/tests/test_marco_da_competencia.py`, junto dos casos de `:37-49,120-134`. Mock da consulta comum exige `.exists()` em K4 e `.first()` em K7. Teste real exige 1 consulta com empresa, 0 sem empresa e distingue tranca viva e reaberta pelo carimbo. Mutações correspondentes são reintroduzir filtro duplicado, consultar pela linha inteira e trocar `reaberto_em` por `ativo`.

O selo O44 continua protegendo seus próprios leitores por AST (`app/chamados/tests/test_o44_tranca_nao_barra_o_toque.py:360-408,435-480`). O mapa e o diagrama deverão ser regenerados (`app/core/tests/test_selo_diagrama_do_codigo.py:43-47`). A L-011 exige o corte literal de nascimento em `CORTES.md` (`app/docs/LEIS.md:69`), cujo registro novo não foi encontrado na cópia.

Arquivo concorrente a conferir antes de abrir o construtor é `app/ponto/services/fechamento.py`, com três lugares destinados à O280 (`app/docs/CORTES.md:3750`; `app/docs/BACKLOG.md:1785`). Nenhum arquivo foi alterado.

## 02/01 01:47 · sessao 885a9f0919b0 · - · - · origem=Ronald (tmux)

- A unificação já está autorizada pelo aval. O ADR confirma composição direta sem recalcular e sem ciclos. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:43–48`.
- Mão única, pelo caminho dos arquivos. `bin/mao_unica.py:25–28`. Exige RED, mutantes, suíte, verificador e opus final. `CLAUDE.md:22–23`, `.claude/skills/cura-e-selos/SKILL.md:13–19,50–54`.
- Possível conflito em `app/ponto/turnos.py`, explicitamente destinado à DIA-DA-BATIDA-JUIZ-UNICO em `app/docs/CORTES.md:3525`. A última situação documentada é congelada. `app/docs/BACKLOG.md:1951`. Reserva atual [nao verificado].
- A obra PILHA-DA-BATIDA-RECALCULO-INLINE também estudou `app/folha/export.py::travar_entrega`, com fila guardada e medida em curso. `app/docs/RELATO.md:2967`, `app/docs/BACKLOG.md:827`. Reserva atual [nao verificado].
- O absenteísmo conserva o mês civil, cuja divergência da L-090 já está registrada. `app/docs/LEIS.md:186`. Conserva também atrasos e saídas antecipadas no relatório por tipo. `app/docs/CORTES.md:4214–4217`.
- Manter o conjunto dinâmico de tipos em aberto e o desempate por data e PK. `app/ponto/catalogo/ausencias.py:435–440,469`, `app/docs/CORTES.md:3383–3387`.
- Nenhuma pergunta de lei para a unificação das nove consultas. O modelo veta intervalo invertido e a expansão atual produz zero dias para ele. `app/ponto/models.py:935–942`, `app/ponto/turnos.py:3061–3072`. Eventual alteração de folha, direito ou cobrança encontrada na sombra impede o pouso pelo aval fornecido. `CLAUDE.md:29–32,39–45,197–207`.

## 02/01 01:47 · sessao f7742df0d074 · - · - · origem=Ronald (tmux)

O juiz deve conservar o início de uma ausência com range invertido na seleção, inclusive para cobranças. O teste de C6 exige isso expressamente. A expansão para a Folha continua vazia, conforme outro teste existente. Nenhum desses testes deve mudar. `app/chamados/tests/test_e3_c8b_sem_banco.py:363-380`, `app/folha/tests/test_r8_datas_invariantes.py:45-48`.

A única diferença de seleção identificada está em `ausencias_na_janela`, da Folha. Um registro invertido iniciado dentro da janela poderá entrar na consulta, mas não produzirá dias nem parcelas de minutos. `app/folha/export.py:91-95,117-123,161,230-232`.

O censo dos leitores, comandos, testes e possível conflito com a obra DIA-DA-BATIDA-JUIZ-UNICO foi encaminhado ao agente principal. `app/docs/CORTES.md:3525`.

Resultados de testes e quantidade atual de registros invertidos em produção [nao verificado]. [nao verificado]

## 02/01 01:46 · sessao b3311a0194d4 · - · - · origem=Ronald (tmux)

A mudança possível é de conjunto de registros na Folha, nas ausências com `data_fim < ini <= data <= fim`. A regra compartilhada inclui o registro, mas `dias_da_ausencia` devolve zero dias e `_rateio_por_dia` devolve zero parcelas. Os efeitos previstos para dias e minutos permanecem iguais. `app/folha/export.py:91-128`, `app/ponto/turnos.py:3027-3032,3056-3072`.

A medida real deve contar registros invertidos, pessoas distintas, diferença de consultas, dias por pessoa, multiplicidade por tipo, TXT e retidos. Em produção, todos esses números são [nao verificado].

- Usar as janelas por empresa de `app/ponto/janelas.py:66-84`.
- Delimitar competências abertas conforme `.claude/skills/dinheiro-e-exportacao/SKILL.md:29-35` e `app/ponto/services/fechamento.py:1910-1943`.
- Repetir na mesma sombra, antes e depois, o método somente leitura de `app/folha/management/commands/simular_folha.py:120-155`, incluindo a comparação de retidos de `app/folha/management/commands/simular_folha.py:163-230`.

A consulta ORM e os casos adicionais fora do lote foram enviados ao agente principal. Nenhum arquivo foi alterado.

## 02/01 01:45 · sessao bfe86245da3d · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/colaboradores/tests/test_editar_no_modelo.py:77

Diff entregue na cópia, sem commit. [nao verificado]

### Decisões implementadas

| Decisão | Entrega | Onde |
|---|---|---|
| E-1 | Nome em `h1`, situação ao lado e Voltar | `editar.html:5-14` |
| E-2 | Campos com `hx-campo-filtro` e largura integral | `editar.html:43-174` |
| E-3 | Quadros brancos com a moldura da casa | `hasner-ponto.css:502` |
| E-4 | Quatro cores dos botões e confirmações preservadas | `editar.html:259,266,291`, `hasner-ponto.css:504` |
| E-5 | `badge-info` em azul claro | `hasner-ponto.css:599` |
| E-6 | T1 a T5 implementados | Trechos abaixo |
| E-7 | Separação dos trechos para os commits da sessão | Trechos abaixo | [nao verificado]
| E-8 | Escopo de gravação e direitos preservado | `views.py:1585-1626` |
| E-9 | Grade, campos, atributos e ações conferidos contra a BASE | `editar.html:21-295`. Resultado visual no celular [nao verificado] |

### Tetos

Linhas entrantes, incluindo o arquivo de teste novo medido por `git diff --no-index`. [nao verificado]

| Recorte | Produto | Testes | [nao verificado]
|---|---:|---:|
| Aparência | 74/110 | 110/110 |
| T1–T5 | 20/20 | 30/30 |
| **Total** | **94/130** | **140/140** |

### Trechos dos defeitos T1–T5

| Defeito | Produto | RED e mutante a plantar |
|---|---|---|
| T1 | `editar.html:41,80,97` | `test_bug109_form_nao_descarta.py:84`, `test_editar_no_modelo.py:59`. Retirar a recuperação das datas ou o aviso da foto. |
| T2 | `editar.html:27`, `views.py:6,1641-1647` | `test_bug109_form_nao_descarta.py:90`. Retirar o campo oculto ou o envelope do redirecionamento. |
| T3 | `editar.html:219,226` | `test_editar_no_modelo.py:35-37`. Recolocar a confirmação no `onclick`. |
| T4 | `editar.html:255` | `test_editar_no_modelo.py:38-39`. Restaurar o `span` com `title`. |
| T5 | `editar.html:25,221,225,244,300-302` | `test_editar_no_modelo.py:40-42`. Retirar a associação dos rótulos ou os nomes acessíveis. |

A seleção dos casos T3–T5 está em `test_editar_no_modelo.py:96`. Nas linhas compartilhadas com a aparência, separar apenas as alterações identificadas acima.

### Dez defeitos a plantar

| Mutante | Teste que deve acusar | [nao verificado]
|---|---|
| 1. Restaurar o `span` do título | `test_editar_no_modelo.py:44` |
| 2. Tirar `hx-campo-filtro` de um campo | `test_editar_no_modelo.py:51` |
| 3. Aplicar essa classe à foto | `test_editar_no_modelo.py:50` |
| 4. Retirar Voltar | `test_editar_no_modelo.py:45` |
| 5. Colorir novamente um quadro | `test_editar_no_modelo.py:47` |
| 6. Deixar Desligar azul | `test_editar_no_modelo.py:53` |
| 7. Alterar um nome de envio | `test_editar_no_modelo.py:61,110` |
| 8. Perder uma data ou a volta | `test_bug109_form_nao_descarta.py:84,90` |
| 9. Permitir edição do CPF protegido | `test_editar_no_modelo.py:120` |
| 10. Retirar a regra de `badge-info` | `test_editar_no_modelo.py:28-34` |

### Conferência e saldo

- Sintaxe Python e JavaScript conferida. Campos, atributos, ações, confirmações e grades comparados com a BASE.
- O selo prevê as duas cascas, 1920×950 e 1366×650, mouse e teclado. Execução do navegador, RED, mutantes e suíte [nao verificado]. `test_editar_no_modelo.py:77-111`. [nao verificado]
- T1–T5 couberam no teto. O saldo do T2 na Conta bancária e ações laterais continua para a fila, conforme E-7. `editar.html:209-291`.
- B1–B8, registros do BACKLOG e fotografias ficam com a sessão, conforme o recorte autorizado.

**Perguntas de lei: 0.**

## 02/01 01:45 · sessao d1b35de151cb · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir o teste da trilha e esclarecer o lembrete no aval | onde: app/holerite/tests/test_selo_api_ciencia.py:143

### Bloqueios

1. **Teste que funcionava agora quebra.** `depois__via='api'` consulta um campo inexistente. O campo correto é `valor_depois`. O teste falhará mesmo com a ciência correta. `app/holerite/tests/test_selo_api_ciencia.py:143`, `app/core/models.py:365`.

2. **Divergência do aval.** O item (3) manda avisar que o lembrete deixa de sair para quem baixou. O lembrete automático continua elegível, exatamente como H-9 exige. Somente o reenvio de não lidos deixa de sair. É preciso resolver essa divergência antes do pouso. `app/holerite/management/commands/lembrar_holerites.py:77`, `app/holerite/servicos.py:103`.

### Decisões H-1 a H-9

- **H-1 cumprida.** Primeiro sem ciência, primeiro quando todos assinaram, `None` para lista vazia. Barra e gaveta chamam a função. `app/holerite/matriz.py:258,496`, `app/holerite/views.py:299`.
- **H-2 cumprida.** Web Push associado à instância escolhida, com carregamento em lote e sem consulta adicional por pessoa. `app/holerite/matriz.py:255-259`, `app/holerite/views.py:277-305`.
- **H-3 cumprida na seleção da célula.** Envio, reenvio, maço e relatório recebem o recibo escolhido na origem. `app/holerite/views.py:583,614,740,931,996`.
- **H-4 cumprida.** Escritor comum, sessão opcional, aplicativo desliga a sessão. `app/holerite/views.py:1253-1272`, `app/api/views.py:1283`.
- **H-5 cumprida quanto à abertura.** Ambos chamam o escritor depois de `_entregar_pdf`. Arquivo ausente na abertura conserva o 404. `app/holerite/views.py:1366-1382,1452`, `app/api/views.py:1280`.
- **H-6 cumprida.** Titularidade conferida e atualização condicionada a `visto_em` nulo. Gestor somente carimba a sessão. `app/holerite/views.py:1262-1272`.
- **H-7 cumprida.** Recusas, ordem, IP, aparelho, frases da trilha e respostas preservados. `app/holerite/views.py:1490-1522`, `app/api/views.py:1310-1314`.
- **H-8 cumprida pela leitura estática.** Unicidade por holerite, `get_or_create` e trilha somente quando criada. `app/holerite/models.py:193`, `app/holerite/views.py:1508-1522`.
- **H-9 cumprida.** Nenhuma alteração nos arquivos proibidos pelo diff entre BASE e HEAD. Emenda presente em `app/docs/LEIS-UI.md:35-39`.

### Números e pessoas

Considerando uma pessoa e dois recibos, na ordem de `seq`:

| Ciências | Matriz sem ciência | Barra/gaveta sem ciência | Recibo antes → depois |
|---|---:|---:|---|
| Sim, não | 1 → 1 | 0 → 1 | 1 → 2 |
| Não, sim | 1 → 1 | 1 → 1 | 1 → 1 |
| Não, não | 1 → 1 | 1 → 1 | 1 → 1 |
| Sim, sim | 0 → 0 | 0 → 0 | 1 → 1 |

Fonte da tabela e do caso de origem: `app/holerite/matriz.py:154-160,258-266,471-498`, `app/holerite/views.py:299-310,583`.

- No primeiro caso, assinados cai de 1 para 0. Não enviados sobe de 0 para 1 quando o segundo está novo e tem canal. Sem canal, entra no estado correspondente. `app/holerite/matriz.py:369-382,471-493`.
- Transferido continua transferido na empresa sem documento próprio. `app/holerite/matriz.py:192-199,468`.
- Dois sem ciência, primeiro avisado e segundo visto, continuam aparecendo como enviados. Na ordem inversa, aparecem como lidos. `app/holerite/matriz.py:475-498`.
- O filtro por data também passa a usar aviso/publicação do segundo recibo quando ele é escolhido. `app/holerite/views.py:408`.
- Essas mudanças correspondem ao aval, item (3), que manda escolher o primeiro sem ciência e preservar a escolha quando nenhum assinou. `app/docs/LEIS-UI.md:35-39`.

### Envio e demais leitores

- Uma pessoa por seleção da empresa. O aviso anterior do primeiro recibo não trava o segundo. Pode haver novo push à mesma pessoa quando o segundo passa a ser escolhido. Também pode deixar de haver push quando o segundo já foi avisado. `app/holerite/views.py:295-311,583`, `app/holerite/servicos.py:92-111`.
- O job recebe os IDs escolhidos e mantém sua ordem. `app/holerite/views.py:635-641`, `app/holerite/management/commands/enviar_holerites_em_lote.py:54-70`.
- Quem baixa pelo site passa a escapar do reenvio de não lidos. Seu estado pode passar de novo, enviado ou falhou para lido. Continua sem ciência até assinar. `app/holerite/servicos.py:103`, `app/holerite/matriz.py:375-382,473-493`.
- O aplicativo lista recibos individualmente e informa a assinatura de cada um. Seu painel mantém o atalho para Holerites. `app/api/views.py:1222-1242`, `app/api/painel_do_app.py:56`. Efeito no robô [nao verificado].

### Entrega e ciência

- Visualizador mantém o carimbo antecipado. Prévia do lote, link temporário e comprovante conservam seus comportamentos. `app/holerite/views.py:1314,1571-1597,1403-1407,849-869`.
- Site conserva JSON 403 e 409 com ou sem XMLHttpRequest. Sucesso conserva JSON com AJAX e redirecionamento sem AJAX. API conserva 404 para recibo inexistente e aceita prova por sessão ou banco. `app/holerite/views.py:1474,1489-1504`, `app/api/views.py:1310-1314`.
- Duas ciências concorrentes, em funcionamento normal, produzem uma assinatura, uma trilha e a mesma hora nas respostas. Execução [nao verificado]. `app/holerite/models.py:193-196`, `app/holerite/views.py:1508-1522`.

### Fila

1. Barra e gaveta ordenam por `seq`, mas versões podem compartilhar o mesmo `seq`. O desempate não está definido. A matriz agrega pessoas sem escolher recibo. Divergência concreta [nao verificado]. `app/holerite/matriz.py:154,252`, `app/holerite/views.py:267`, `app/holerite/models.py:181`.
2. `FileResponse` abre o arquivo antes do carimbo, mas transmite posteriormente. Uma falha durante a transmissão pode deixar o visto gravado. H-5 exige abertura, que está cumprida. `app/holerite/views.py:1375-1382,1452`.
3. O relatório antigo de confirmação conta documentos. Avisar lote carimba todos os recibos da pessoa naquela competência. O lembrete também trabalha por recibo. São caminhos anteriores ao lote. `app/holerite/views.py:1535-1545,1743-1745`, `app/holerite/management/commands/lembrar_holerites.py:77-97`.
4. A conversão para `TransactionTestCase` limpa dados entre testes, inclusive cadastros postos por migration. A classe cria seus próprios usuários e colaboradores. Não encontrei dependência direta de cadastro semeado nela. Impacto nos testes seguintes [nao verificado]. `app/holerite/tests/test_selo_api_ciencia.py:43-60`, `app/chamados/tests/test_resolver_validacao_lote.py:137`.
5. O teste concorrente sincroniza a entrada no `get_or_create`, mas não garante colisão na inserção. `app/holerite/tests/test_selo_api_ciencia.py:104-120`.

### Testes e mensagem [nao verificado]

- Os RED da escolha, canal, envio, ciência após novo login, reenvio, arquivo ausente e escritor único atingem os defeitos pretendidos pela leitura. `app/holerite/tests/test_selo_badge_viaja.py:263-290`, `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:77-101,151-157`, `app/holerite/tests/test_selo_verbos.py:125-142`, `app/holerite/tests/test_selo_api_ciencia.py:94-99`.
- As conferências antigas foram preservadas, com a exceção quebrada do bloqueio 1. `app/holerite/tests/test_selo_api_ciencia.py:69-146`.
- Teto confirmado pelo numstat da BASE até o commit: **45/45 produto, 90/90 testes**, mais seis linhas da emenda autorizada. `app/holerite/matriz.py:496`, `app/docs/LEIS-UI.md:35`.
- A mensagem x_4 descreve corretamente a seleção, o envio, os escritores e a emenda. Seu alcance deve considerar os dois bloqueios acima.
- Quantidade e identidade das pessoas afetadas em produção [nao verificado]. RED executados, mutantes e suíte [nao verificado]. [nao verificado]

## 02/01 01:43 · sessao 721a03ff3a10 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: APROVA-DIFF do lote 7 | onde: app/config/crons.py:2099

**1. Bloqueio anterior fechado.**

Casos executados em memória.

- Duas raízes: `x@388, y@389`, uma vez cada. A segunda volta resolveu a duplicação. `app/config/crons.py:2102-2110`
- Dois `x` na mesma corrente: sai um só. `app/config/crons.py:2106-2108`
- Ciclo alcançável `r → x → y → x`: termina com `x,y`, sem repetição. `app/config/crons.py:2106-2108`
- A produção pula o comando cujo carimbo diário existe. `bin/encadeado.sh:83-86`

**2. Nenhum passo perdido na grade de hoje.**

- 16 encadeados, 16 nomes distintos, zero nomes também declarados em `CRONS`. Uma única raiz, `processar_cartorio`. `app/config/crons.py:697,1669-1957`

**3. Bloco conservado.**

- Comparei em memória as declarações do x_5 com a cópia atual. **82/82 linhas idênticas**, incluindo minuto, comando, argumentos e estágio. `app/config/crons.py:2071-2112`

**4. Testes conferidos isoladamente.** [nao verificado]

- Ordem da corrente: vermelho antes por inversão de `b` e `a1`, verde agora. `app/chamados/tests/test_contract_crons.py:604-613`
- Duas raízes: vermelho na primeira volta por duplicação, verde agora. `app/chamados/tests/test_contract_crons.py:615-619`
- Conservação da corrente atual: verde antes e depois. `app/chamados/tests/test_contract_crons.py:621-627`

**5. Mensagem e aval.**

- Conta própria anterior, função compartilhada agora, caso de origem e conservação das 82 linhas confirmados. CF02 cumprido, nenhum juiz novo. `app/config/crons.py:2099-2112`
- A equivalência da deduplicação pressupõe carimbo de conclusão. `bin/cron_run.sh:22-26`
- Tetos do x_2 cumpridos: produto **12/15**, teste **25/25**. `app/config/crons.py:2099-2110`, `app/chamados/tests/test_contract_crons.py:11,604-627`

**Fila — cinco casos fora da grade atual.**

1. Ciclo que volta à própria raiz ainda a duplica, defeito anterior à peça. `app/config/crons.py:2102-2110`
2. Chave repetida com estágios diferentes conserva o último estágio. `app/config/crons.py:2101`
3. Raiz declarada em dois horários ainda causa recusa na produção. `app/config/orcamento_cron.py:40`
4. Ordem entre correntes e crons independentes continua aproximada. `app/config/crons.py:2111`
5. Sem carimbo após uma falha, a produção pode tentar novamente. O conjunto `feitos` elimina essa segunda tentativa. `bin/cron_run.sh:22-26`, `app/config/crons.py:2106-2108`

HEAD, mensagem gravada, guarda, APROVA-DIFF e execução real em produção [nao verificado]. Nenhuma suíte rodada. [nao verificado]

## 02/01 01:37 · sessao 85a85476da87 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: impedir elo dobrado entre raízes | onde: app/config/crons.py:2102

**1. Produção**

- A produção percorre `corrente()` pela sequência `linhas()` → `encadeado.sh` → `crons corrente` → `corrente_com_prazos()`. Hoje a única raiz com corrente é `processar_cartorio`, com 16 elos. `app/config/crons.py:2065`, `bin/encadeado.sh:45`, `app/core/management/commands/crons.py:45`, `app/config/orcamento_cron.py:36`.

**2. Antes e agora**

- Importei o módulo sem banco. Comparei as 82 linhas, incluindo minuto, comando, argumentos e estágio. Resultado de 82/82 iguais, nenhuma perdida, dobrada ou deslocada. `app/config/crons.py:2071-2108`.
- A cópia veio sem `.git`. Reconstituí o anterior em memória pelas linhas removidas de x_2. O conteúdo efetivo de `HEAD^` permanece [nao verificado].

**3. Casos executados em memória**

- **Ramificação:** produção `a,a1,b`; antes `a,b,a1`; agora `a,a1,b`, nos minutos 443, 444 e 444. Cura correta. `app/config/crons.py:2008-2028,2102-2107`.
- **BLOQUEIO 1 — duas raízes:** com `x` pendurado em `r` e `s`, e `y` pendurado em `x`, antes saía um `y`; agora saem dois, nos minutos 389 e 391. A produção protege `y` pelo carimbo diário. O ensaio executa ambos. `app/config/crons.py:2102-2106`, `bin/encadeado.sh:83-86`, `bin/sombra.sh:507`.
- **Fila 1 — comando repetido e ciclo:** numa mesma corrente, duas declarações de `x` saem duas vezes, antes e agora. A produção pula a segunda após o carimbo. Ciclo isolado fica ausente nos três percursos. Ciclo alcançável termina, mas pode repetir comando. Defeitos anteriores à peça. `app/config/crons.py:2008-2028`, `bin/encadeado.sh:85-86`.
- **Fila 2 — gatilho às 06:27 e 08:27:** ambos os ensaios põem o elo às 08:28. A produção levanta `ValueError` ao exigir uma única entrada da raiz. `app/config/orcamento_cron.py:40`.
- **Gatilho ausente:** nenhum dos três percursos inclui seu elo. `app/config/crons.py:2012-2017,2102-2106`.

**4. Estágios**

- Hoje, 16 chaves distintas, nenhum estágio ausente ou inválido. `corrente()` devolve o gatilho original da declaração. `app/config/crons.py:24-26,59,2026`.
- **Fila 3:** duas declarações com a mesma chave e estágios diferentes recebem ambas o último estágio no ensaio novo. Antes cada uma preservava o seu. Reproduzido em memória. `app/config/crons.py:2101,2106`.

**5. Ordenação**

- O minuto nunca diminui dentro da corrente e o `sort` estável preserva os empates. `app/config/crons.py:2105-2107`.
- **Fila 4:** a ordem entre a corrente e crons independentes continua aproximada. A produção espera carimbos e pode executar em outra ordem. As chamadas concorrentes também usam trava por elo. Ordem efetiva de produção [nao verificado]. `bin/encadeado.sh:83-99`.

**6. Outros leitores**

- `crons sombra` imprime o bloco, e `sombra.sh` executa suas linhas em sequência. A lista atual permanece igual. `app/core/management/commands/crons.py:50-54`, `bin/sombra.sh:478-512`.
- O tabuleiro e o desenho leem as declarações diretamente. A peça não altera essas declarações. `app/core/management/commands/gerar_diagrama.py:166-188,235-244`.

**7. Testes** [nao verificado]

- Executei isoladamente os dois métodos novos. O MORDE falhou no anterior pela inversão de `b` e `a1`, e passou no atual. O segundo passou nos dois. `app/chamados/tests/test_contract_crons.py:604-620`.
- Faltam casos de duas raízes com descendente comum, chave repetida e comparação integral de estágio e minuto no bloco real. `app/chamados/tests/test_contract_crons.py:610-620`.

**8. Mensagem x_3**

- Conta própria anterior, leitura compartilhada agora, caso `a,a1,b` e igualdade das 82 linhas com 16 elos: confirmados. `app/config/crons.py:1984-2028,2099-2108`.
- A afirmação de equivalência geral da ordem precisa da ressalva do bloqueio e da fila 4. Nenhum juiz novo na peça fornecida. `app/config/crons.py:2101-2107`.
- Mensagem efetivamente gravada no commit [nao verificado]. [nao verificado]

**9. Tetos**

- Pelo x_2, produto 8/15 e teste 19/25. Dentro do aval. `app/config/crons.py:2099-2106`, `app/chamados/tests/test_contract_crons.py:11,603-620`.

Nenhuma suíte rodada. Uma janela de leitura excedeu o limite solicitado sem justificativa prévia (`app/config/crons.py:1970-2117`). Guarda, prova plantada em `r_lote7` e produção real [nao verificado].

## 02/01 01:36 · sessao ba7140754e80 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes, suíte e opus final | onde: app/holerite/matriz.py:496

Diff entregue na cópia, sobre a BASE `2c78f38b0f36a17784d940f1885f9a79bc93f87d`.

### Decisões

| Decisão | Implementação |
|---|---|
| H-1 | Escolha comum do primeiro recibo sem ciência. `app/holerite/matriz.py:496` |
| H-2 | Canal associado à instância escolhida. `app/holerite/matriz.py:259`, `app/holerite/views.py:305` |
| H-3 | Envio, reenvio, maço e relatório consomem a escolha da origem. `app/holerite/views.py:299,583,739,931,996` |
| H-4 | Escritor único da entrega, com sessão opcional. `app/holerite/views.py:1253`, `app/api/views.py:1283` |
| H-5 | Carimbo após abertura do arquivo nos dois downloads. `app/holerite/views.py:1452`, `app/api/views.py:1280` |
| H-6 | Titularidade e preservação do primeiro visto. `app/holerite/views.py:1268-1272` |
| H-7 | Ciência centralizada, preservando recusas, trilha e formatos das respostas. `app/holerite/views.py:1496-1522`, `app/api/views.py:1313` |
| H-8 | Concorrência protegida pela unicidade da assinatura, com teste em duas conexões. `app/holerite/models.py:192`, `app/holerite/tests/test_selo_api_ciencia.py:102` |
| H-9 | O diff contém exclusivamente os oito arquivos autorizados. A emenda da L3 cabe à sessão. |

### Teto medido

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `holerite/matriz.py` | 8 | |
| `holerite/views.py` | 29 | |
| `api/views.py` | 8 | |
| `test_selo_badge_viaja.py` | | 31 |
| `test_selo_hb_ciencia_e_ato.py` | | 13 |
| `test_selo_api_ciencia.py` | | 40 |
| `test_selo_matriz_dp.py` | | 1 |
| `test_selo_verbos.py` | | 5 |
| **Total** | **45/45** | **90/90** |

Contagem pelo `git diff --numstat HEAD`.

### Oito defeitos a plantar

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| 1. Gaveta escolhe sempre o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 2. Barra escolhe sempre o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 3. Dois sem ciência passam a escolher o último. | `test_selo_badge_viaja.py:130` |
| 4. Web Push é associado ao recibo errado. | `test_selo_badge_viaja.py:289` | [nao verificado]
| 5. Envio volta a selecionar o primeiro recibo. | `test_selo_badge_viaja.py:282` |
| 6. Download web grava somente a sessão. | `test_selo_hb_ciencia_e_ato.py:77`, `test_selo_verbos.py:125` |
| 7. Download da API volta a gravar sessão. | `test_selo_api_ciencia.py:87` |
| 8. API recupera seu próprio `get_or_create` de ciência. | `test_selo_hb_ciencia_e_ato.py:151` |

O RED adicional de H-5 deve reprovar o mutante que antecipa o carimbo da API à abertura do arquivo. `app/holerite/tests/test_selo_api_ciencia.py:95`.

### Conferência

A contagem estática pela AST passou de **2 para 1 escritor** em cada operação, visto, sessão de entrega e ciência. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:151`.

A classe `ApiCienciaTest` passou a usar `TransactionTestCase` para comportar a prova concorrente dentro do teto. `app/holerite/tests/test_selo_api_ciencia.py:43,102`.

RED executados, mutantes, suíte e comportamento em produção permanecem **[nao verificado]**, conforme o rito reservado à sessão. [nao verificado]

**AVISO AO RONALD:** quem baixou pelo site passa a ser dispensado do reenvio de holerites não lidos. `app/holerite/servicos.py:103-105`. O lembrete automático de ciência conserva sua elegibilidade. `app/holerite/management/commands/lembrar_holerites.py:77-84`. Quantidade de pessoas afetadas **[nao verificado]**.

## 02/01 01:36 · sessao ca8521f6f7d8 · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: segunda volta, L-3 e L-5 | onde: app/ferias/services.py:889

### 1. Decisões entregues

- **L-1 cumprida.** Agendar consulta `pode_agendar` e o passivo está vazio. `app/templates/ferias/saldo.html:46`, `app/core/juizes.py:2125`.
- **L-2 cumprida.** Cancelar consulta `pode_cancelar_em` com o dia da view. `app/ferias/views.py:121`, `:840`, `app/templates/ferias/saldo.html:70`.
- **L-4 cumprida.** Lista e PDF consultam `vencendo` antes do corte e da contagem, respectivamente. `app/ferias/views.py:76`, `app/relatorios/services.py:323`.
- **L-6 cumprida.** Simulação escolhe a porta pelo juiz e desfaz a transação. `app/ferias/management/commands/listar_ferias_dp.py:98-111`.
- **L-7 cumprida.** Nenhuma alteração em `app/ferias/models.py`, conferida pelo diff contra a BASE.
- **L-8 cumprida.** Cancelamento comum, leitor do robô e acesso ao saldo preservados. `app/ferias/services.py:256`, `:661`, `app/ferias/views.py:119`.
- **L-9 cumprida.** Os quatro controles consultam a autorização entregue pela view. `app/ferias/views.py:122`, `app/templates/ferias/saldo.html:10`, `:46`, `:70`, `:88`.

### 2. Antes e depois, para quem usa

- **Vencido em 29/12:** em 31/12, com estado gravado adquirido, aparecia na lista e no PDF. Agora sai de ambos. O válido de 03/01 entra, respeitado o saldo. `app/ferias/models.py:99-106`, `:257-263`. Aval «perguntam a vencendo» (`x_2_aval.txt:7`).
- **Direito totalmente consumido:** antes poderia entrar pelo estado adquirido atrasado. Agora sai se o saldo for zero ou negativo. Ciclo realmente em curso também sai. `app/ferias/models.py:99-103`.
- **Agendamento em gozo ou cancelado:** o estado do agendamento é irrelevante para esse filtro. Entra o período adquirido com saldo e limite na janela, inclusive saldo devolvido por cancelamento. `app/ferias/models.py:99-106`, `:257-263`, `app/ferias/services.py:670`.
- **Estado gravado atrasado:** antes excluía períodos válidos marcados em curso, vencido ou concedido. Agora entram quando o juiz responde adquirido. `app/ferias/views.py:65-78`.
- **Corte:** antes carregava até 300 candidatos da lista; agora carrega todos os candidatos dentro do limite superior, inclusive vencidos antigos, julga e mostra até 300. Na cena do teste, carrega 302 e mostra 2. O KPI já consultava o juiz. `app/ferias/views.py:37`, `:65-79`, `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-90`. Aval «antes do corte das 300 linhas» (`x_2_aval.txt:7`).
- **PDF:** conta todos os períodos aprovados pelo juiz, sem corte de 300. `app/relatorios/services.py:322-325`.
- **Novo período e Criar primeiro período:** antes qualquer leitor do saldo via os links quando aplicáveis; agora só quem tem `editar_ferias`. `app/templates/ferias/saldo.html:10`, `:88`.
- **Agendar:** para quem tem direito, o predicado é idêntico ao anterior; para quem não tem, desaparece. `app/ferias/models.py:235-236`, `app/templates/ferias/saldo.html:46`.
- **Cancelar:** antes bastava estado agendado. Agora exige direito e início posterior ao dia da view. No caso de origem, aparece na véspera e desaparece em 31/12. `app/ferias/models.py:336-343`, `app/templates/ferias/saldo.html:70`. Aval «com o dia da view» (`x_2_aval.txt:7`) e «só aparecem para quem tem editar_ferias» (`x_3_aval_saldo.txt:2`).
- **Impacto:** o aval informa 719 contas de saldo próprio e nenhuma abertura em sete dias. Quantas pessoas ou linhas mudariam na lista e no PDF em produção [nao verificado]. `x_3_aval_saldo.txt:4`.

### 3. Contexto, direito e simulação

- O contexto entrega colaborador, períodos, hoje e os novos atributos usados pelo saldo. Sobram `aviso_a_partir`, `vencendo_no_dia`, `iniciado_no_dia` e `editavel_no_dia`, usados pela seção compartilhada. `app/ferias/views.py:827-842`, `app/templates/ferias/saldo.html:14-88`.
- Antes, `hoje` vinha diretamente de `date.today()`; agora vem de `_hoje_ferias`, que conserva a data da request. A ordem dos ciclos continua decrescente por início e a dos agendamentos crescente por início. `app/ferias/views.py:16-20`, `:832`, `app/ferias/models.py:461`.
- Mesmo prefetch e mesma sincronização por período. Os três predicados do agendamento leem atributos em memória. Nenhuma consulta por agendamento nem escrita adicional introduzida pelo contexto. `app/ferias/views.py:832-840`, `app/ferias/models.py:336-343`, `app/ferias/services.py:382-402`. Contagem executada [nao verificado].
- O direito é exatamente o mesmo das quatro portas. Cancelar exige também POST, que o formulário envia. Nenhuma autorização divergente encontrada. `app/ferias/views.py:122`, `:128`, `:284`, `:344`, `app/templates/ferias/saldo.html:71`.
- DP: antes passava `True` para todos; agora passa `False` para agendado e em gozo, `True` para concluído, inclusive antigo. As três situações continuam aceitas pelo escritor nas condições anteriores. A transação externa continua voltando integralmente. `app/ferias/models.py:353-357`, `app/ferias/services.py:695-708`, `app/ferias/management/commands/listar_ferias_dp.py:98-116`.

### 4. Guarda e testes [nao verificado]

- O passivo está vazio para os dois padrões reconhecidos pela guarda. A busca na casa não encontrou outra ocorrência produtiva desses padrões. A guarda inteira executada [nao verificado]. `app/core/management/commands/gerar_diagrama.py:1119-1173`.
- M3 continua conferindo detecção, multiplicidade e exceção morta sobre textos de ensaio. A guarda viva continua lendo os arquivos reais. `app/core/tests/test_piramide_dos_juizes.py:44`, `:166-173`, `:409-423`, `:452-467`.
- L-1 fica vermelha na BASE pelo passivo e pega a volta do predicado próprio. Pode escapar uma condição incompleta, como somente `p.status == 'adquirido'`. `app/core/tests/test_piramide_dos_juizes.py:166-173`, `app/ferias/test_hj090_volta7.py:346-351`.
- L-2 pega a condição antiga e o uso do relógio da parede. Compara consultas com um e dois agendamentos. `app/ferias/test_hj090_volta7.py:311-327`.
- L-4: o teste da lista pega corte prematuro e estado atrasado; o do PDF pega filtro antigo pelo total e pelos nomes. Faltam casos de saldo zero e ciclo realmente em curso. `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76-98`.
- L-6 pega `True` fixo e confere saldo, estado, observação e ausências após rollback. A trilha de auditoria não é conferida. `app/ferias/test_hj090_um_juiz.py:81-92`.
- L-9 pega a retirada do direito de qualquer dos quatro controles. `app/ferias/test_hj090_volta7.py:329-351`. RED e mutantes executados [nao verificado].

### 5. Fila — seis itens

1. **L-3.** Em `app/ferias/services.py:889-891`, testar `not vivo.pode_excluir` e contar os não cancelados somente para a mensagem. Prova curta em duas conexões: criação vence a trava, agendamento fica com estado vazio, exclusão espera e recusa com contagem 1. Preservar o teste de somente cancelados em `app/ferias/test_hj090_um_juiz.py:409`.
2. **L-5.** Após `app/ferias/services.py:696`, recusar com `AgendamentoNaoCancelavel` se `permitir_concluido` e o objeto travado não puder corrigir concluída. Trocar a mensagem de `app/ferias/views.py:450-451` pela frase do aval. Provar com remarcação vencedora para o futuro, POST concorrente HTMX e comum, conferindo mensagem, saldo, datas, ausências e trilha.
3. A lista pode mostrar **Vencido** dentro de Vencendo se o estado gravado estiver atrasado. O PDF também continua imprimindo o estado gravado. `app/templates/ferias/_tabela_ferias.html:29`, `app/relatorios/services.py:342-355`.
4. O saldo calcula `vencendo_no_dia`, mas o aviso ainda consulta a data da parede por `vencendo_em_breve`. Possível divergência na virada do dia. `app/templates/ferias/saldo.html:28`, `app/ferias/models.py:230-232`.
5. Lacunas de testes identificadas acima. Para liberar teto, unir lista e PDF na mesma cena congelada (`app/ferias/test_ferias_em_gozo_pelo_juiz.py:84-98`), compartilhar cenário de saldo dos testes de direito e data e condensar as verificações repetidas (`app/ferias/test_hj090_volta7.py:311-351`). Reaproveitar a espera concorrente de `app/ponto/tests/test_abono_a4_portas.py:485-519`, `:615-620` para ambas as provas. Cabimento exato [nao verificado].
6. **Mensagem do commit:** a frase «Agendar e Cancelar aparecem quando a porta aceita» é imprecisa. O cancelamento comum ainda aceita férias iniciadas, e agendamento tem validações adicionais. Corrigir a frase para os juízes dos botões. `app/ferias/services.py:661-674`, `app/ferias/views.py:240-270`. As demais afirmações funcionais e o caso de origem conferem nos termos acima.

**Tetos conferidos contra a BASE:** produto **18/40**, testes **90/90** (`git diff --numstat`). Correspondem à entrega `x_6_entrega.md`. Sem execução de suíte ou banco. [nao verificado]

## 02/01 01:34 · sessao a79b08769fbf · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir foco e rolagem dos avisos | onde: app/templates/core/_drawer_generico.html:109

**Bloqueios**

1. **Postos e Gestão de campo perdem o foco.** A gaveta guarda o botão original, mas Postos substitui o conteúdo da célula e Gestão de campo recria as linhas. Quando o botão desaparece, a devolução do foco falha. `_drawer_generico.html:109-113`, `_gaveta_posto_script.html:262-267`, `_supervisores_script.html:278-289`.
2. **Avisos compridos podem esconder a gaveta.** O POST coloca os avisos de todas as pessoas antes do painel. Esse bloco fica fora da área que rola. Com avisos suficientes, o painel pode ficar sem altura disponível. `app/colaboradores/views.py:737-741,853`, `app/static/css/hasner-ponto.css:444-456`.

**Decisões**

- G-1 — Parcial. Moldura, título e foco inicial corretos. Falta devolver o foco após redesenho. `_drawer_generico.html:16-45,109-113`.
- G-2 — Cumprida. Editar no alto, Desativar/Reativar em Dados. `painel_posto.html:14-35,135-144`.
- G-3 — Parcial. Equipe, Semana e Dados seguem o modelo. A rolagem dos avisos tem o bloqueio 2. `painel_posto.html:57,108-126`, `_posto_semana.html:20`.
- G-4 — Cumprida com o acréscimo de contexto autorizado por T4. `painel_posto.html:5-12,32`, `posto_form.html:17`.
- G-5 — T1 a T5 entregues. T6 ficou na fila. `_gaveta_posto_script.html:43-53,184-192`.
- G-6 — Cumprida na separação dos commits. Identificação dos trechos abaixo. A resposta original do construtor [nao verificado]. [nao verificado]

**Portas, foco e rolagem**

- Postos e Gestão de campo chamam a mesma rota. `_gaveta_posto_script.html:31`, `_postos_tabela.html:14`, `_supervisores_script.html:469`.
- A Gestão de campo do aplicativo possui outra rota, de página inteira, com equipe e escala. Está fora da moldura da gaveta. `app/core/urls.py:26`, `app/templates/core/gestao_campo.html:14-27`.
- Na ficha, o nome do posto é texto. Não encontrei gesto para abrir essa gaveta de dentro dela. `painel_colaborador.html:79-87`, `_cabecalho_drawer.html:39`.
- Abrir a ficha pela Equipe usa o drawer comum. Ao fechar, devolve ao gatilho externo original, enquanto conectado. `painel_posto.html:70`, `_drawer_generico.html:18,44,109,149`.
- Ficha e ausência conservam a regra anterior de devolução pelo `painel.origemFoco`. `_drawer_generico.html:108-113`.
- Em computador, há uma área de rolagem vertical e rolagem horizontal nas tabelas quando necessário. O mapa mantém 300px. No celular, a rolagem externa é liberada. `hasner-ponto.css:440-456,487-490`, `painel_posto.html:56,125-126`, `_posto_semana.html:19`. Dimensões efetivas nas resoluções pedidas [nao verificado].

**Permissões e defeitos**

- Editar, Tirar e Desativar continuam sob `editar_postos`. Trocar supervisor exige posto ativo e `editar_gestao_de_campo`. `app/colaboradores/views.py:730-733`, `painel_posto.html:19,31,71,135`.
- T1 — Correto. Com vínculo aplicável, a mudança começa amanhã ou na vigência futura. Sem vínculo ou retornando ao posto já registrado na escala, pode não haver troca de vínculo. A empresa permanece. `app/colaboradores/views.py:827-843`, `app/colaboradores/services/vinculo.py:1243-1252,1274-1284`.
- T2 — Correto. O limite é ±365 dias. A seta desaparece quando segunda alcança o limite inferior ou domingo alcança o superior. A semana que contém o dia exato continua acessível. `gaveta_posto.py:63,72-79`, `app/escala/services/semana_do_posto.py:51-56`.
- T3 — Corrige a divergência entre lista e gaveta. `_postos_tabela.html:24-25`, `painel_posto.html:119`.
- T4 — Destinos externos passam pela validação de origem da casa. Salvar, Cancelar, Voltar e os links do formulário recusado usam o mesmo destino. `app/core/respostas.py:51-120`, `app/colaboradores/views.py:927,1034,1061,1071,1083-1095`, `posto_form.html:8,17,134`.
- Novo posto, pelo botão existente, continua voltando à lista. O contexto explícito agora também é aceito na criação. `postos.html:28`, `app/colaboradores/views.py:924-927,1068-1071`.
- A recusa de CEP ou tamanho passa a mostrar empresas e praças, com as mesmas consultas do formulário inicial. `app/colaboradores/views.py:925-927,1034,1061`, `posto_form.html:26-39`.
- T5 — Correto. Mostra o motivo antes do GET e repõe o texto no painel substituído caso o GET funcione. Uma mensagem visível por vez. `_gaveta_posto_script.html:141-145,184-192`.

**Diff e testes** [nao verificado]

- Os escritores de pessoas e supervisor, URLs e métodos permanecem iguais no diff. `colaboradores/urls.py:47-54`, `app/colaboradores/views.py:798-884`, `_gaveta_posto_script.html:113-115,161-162,197,229-230,295,319`.
- T1: `painel_posto.html:99`. T2: `gaveta_posto.py:63`, `_posto_semana.html:13,15`. T3: `_postos_tabela.html:24-25`. T4: `painel_posto.html:2,32`, `views.py:927,935,940,1034,1061,1071-1072,1083`, `posto_form.html:8,17,134`. T5: `_gaveta_posto_script.html:186`.
- Nenhum teste existente foi afrouxado fora das adaptações autorizadas. A verificação dos extremos da semana ficou mais forte. `test_gaveta_da_ficha.py:82-84`, `test_gaveta_do_posto.py:183-199,527-529`. [nao verificado]
- O teste da moldura espera a borda chegar a menos de 1px da posição final e usa eventos reais de mouse e teclado. Não exercita a devolução após redesenho. `app/core/tests/test_smoke_gaveta_do_posto.py:38-54`.
- As primeiras quatro afirmações visuais da mensagem da peça estão ressalvadas pelos bloqueios acima. Permissões, tabelas e contratos conferem pelo diff. A mensagem dos cinco defeitos confere, com a condição de aplicabilidade de T1. Casos de origem executados [nao verificado].
- Tetos conferidos por `git diff --numstat`. Peça `a7b5a586`: **60/90 produto, 110/110 teste**. Defeitos `039462d6`: **20/20 produto, 30/30 teste**. `test_smoke_gaveta_do_posto.py:36,383`.

**Fila**

1. T6 — Resposta velha da semana. `_gaveta_posto_script.html:39-49`.
2. B1 — Postos oferece abertura a quem não possui ambas as permissões. `_postos_tabela.html:14`, `views.py:720-723`.
3. B2 — Pôr aceita destino inativo. `views.py:809-845`.
4. GPS com coordenada zero continua tratado como ausente nas duas telas. `_postos_tabela.html:24-25`, `painel_posto.html:119`.
5. Reforçar testes de fronteira exata das setas, volta externa, criação, foco após redesenho e avisos longos. `test_gaveta_do_posto.py:201-214,527-529`, `test_smoke_gaveta_do_posto.py:50-54,383-390`. [nao verificado]

Execução dos testes, navegador e produção [nao verificado]. [nao verificado]

## 02/01 01:27 · sessao c7d53611b653 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir lote 6 com os cinco lugares | onde: app/ponto/management/commands/gerar_celulas.py:128

## 1. Os cinco lugares

Os cinco continuam refazendo a conta. Nenhum deles está curado nesta cópia. Os anexos foram conferidos pelo texto fornecido. A identidade Git da cópia está [nao verificado], pois ela não contém `.git`.

| Lugar | Conta de hoje | Juiz que deve responder |
|---|---|---|
| AP28 — Faltas de hoje | `app/ponto/services/faltas_de_hoje.py:55` | `app/ponto/services/adesao.py:32` |
| AP28 — Deslogados | `app/ponto/services/deslogados.py:161` | `app/ponto/services/adesao.py:32` |
| H15 — Extra antes | `app/ponto/management/commands/gerar_celulas.py:128` | `app/escala/models.py:378` |
| H15 — Extra depois | `app/ponto/management/commands/gerar_celulas.py:129` | `app/escala/models.py:378` |
| NK25 — Descrição da rubrica | `app/folha/pdf_export.py:86` | `app/folha/rubricas.py:11` |

### AP28 — Faltas de hoje

Hoje, para cada pessoa que chega ao filtro de adesão, acontece uma consulta:

```python
_B.objects.filter(
    colaborador=c, retratada_em__isnull=True
).exists()
```

Depois, materializar o universo de `colaboradores_em_operacao()` uma vez, consultar `ids_com_adesao(ids=[c.pk for c in colabs])` antes do laço e perguntar `c.pk in adesao`. `app/ponto/services/faltas_de_hoje.py:33-56`

### AP28 — Deslogados

Hoje ocorre a mesma consulta individual. O universo da segunda fase já está carregado no dicionário `em_op`. Depois, basta `ids_com_adesao(ids=em_op)` antes do laço. `app/ponto/services/deslogados.py:153-162`

Em ambos:

- Adesão é ter alguma batida viva na vida inteira, inclusive anterior à competência. `app/ponto/services/adesao.py:32-49`
- Para N pessoas que chegam à pergunta, as consultas de adesão passam de N para uma consulta em conjunto, podendo ser zero no recorte vazio. `app/ponto/services/adesao.py:47-49`
- A consulta da última batida dos deslogados continua necessária para informar sua data. `app/ponto/services/deslogados.py:174-185`
- As demais perguntas sobre cobertura, trabalho, batidas apuráveis e chamados conservam seus predicados. `app/ponto/services/faltas_de_hoje.py:57-69`, `app/ponto/services/deslogados.py:163-186`

### H15 — As duas pontas da extra

A troca inteira cabe em uma linha de produto:

```python
_ex_a, _ex_d = te.extra_declarada_do_dia(data)
```

O `te` é o `TipoEscala` do vínculo. O juiz retorna exatamente a conversão dos dois campos que hoje o produtor lê diretamente. `app/ponto/management/commands/gerar_celulas.py:85,128-131`, `app/escala/models.py:392`

**A diferença entre os dois juízes é decisiva.**

Exemplo pela L-020. A célula existente declara zero, e o cadastro da escala passa a declarar 30 minutos antes e 120 depois.

- O papel do dia existente responde `(0, 0)`, pelo DNA congelado. `app/escala/models.py:1504-1509`
- O produtor de uma célula nova responde `(30, 120)`, pelo template. `app/escala/models.py:378-392`

Usar o juiz do vínculo no produtor faria a célula antiga alimentar a criação do novo desenho, podendo congelar novamente a declaração anterior. `app/escala/models.py:1480-1509`

**Prova pelo código, escala por escala:**

| Ciclo | Equivalência antes/depois |
|---|---|
| 12x36 | Mesmos dois campos, mesma conversão |
| 24x48 | Mesmos dois campos, mesma conversão |
| 5x2 | Mesmos dois campos, mesma conversão |
| 6x1 | Mesmos dois campos, mesma conversão |
| Semanal | Mesmos dois campos, mesma conversão |
| Personalizado | Mesmos dois campos, mesma conversão |
| Intermitente | Mesmos dois campos, mesma conversão |

Os sete ciclos usam a mesma implementação, sem ramificação por ciclo ou data. `app/escala/models.py:82-100,378-392`

A igualdade do DNA decorre ainda destas condições:

- Trabalho com extra declarada grava as duas pontas.
- Trabalho sem extra e dia de folga ficam sem a chave `extra_declarada`.
- Dia sem vínculo conserva sua resposta própria.
- A versão do DNA continua 2.

`app/ponto/management/commands/gerar_celulas.py:16,80-84,128-134`

A prova sobre cada escala efetivamente cadastrada em produção permanece [nao verificado]. Deve entrar na conferência da sombra.

### NK25 — Descrição ambígua

Hoje o catálogo é colocado num dicionário de código normalizado para descrição. Cada entrada posterior sobrescreve a anterior. O catálogo está ordenado por código e descrição, e essa ordem acaba escolhendo o texto. `app/folha/pdf_export.py:86-93`, `app/folha/models.py:381-383`

O juiz `_catalogo_inequivoco` só aceita uma descrição distinta. O código 270 com descrições DIARIAS e BONIFICACAO já possui teste dessa regra no cadastro. `app/folha/rubricas.py:11-14`, `app/folha/tests/test_r2a_helper_vinculo.py:22-43`

Conserto proposto:

- Alimentar o juiz existente com as entradas do catálogo já carregadas em conjunto.
- Se houver mais de uma descrição distinta para o código, mostrar **`(codigo com mais de uma descricao no catalogo)`**.
- Duas entradas com a mesma descrição continuam inequívocas.
- Preservar a normalização dos zeros, a prioridade da empresa sobre o cadastro global, o tipo e a unidade.
- Se uma FK antiga apontar para uma descrição de código que agora ficou ambíguo, mostrar a ambiguidade. A regra escrita permite a FK quando o código é inequívoco.

`app/folha/rubricas.py:11-30`, `app/folha/models.py:59-65,366-383`, `app/folha/pdf_export.py:82-101`

Uma cura em `traduzir_texto` alcança o PDF histórico, o PDF de validação, a prévia da rescisão e seu acervo. O valor vem da linha do TXT e permanece igual. `app/folha/pdf_export.py:63-73,112-126,191`, `app/folha/validacao_pdf.py:76`, `app/folha/views_rescisao.py:170,180`

## 2. Limites da alteração

**Zero linhas em models.py, motor e migrations.** Os dois juízes de escala, o de adesão e o de catálogo já existem. `app/escala/models.py:378,1480`, `app/ponto/services/adesao.py:32`, `app/folha/rubricas.py:11`

NK25 pode usar um argumento opcional no juiz de catálogo para receber os candidatos carregados. A chamada existente do escritor conserva a consulta e a seleção atuais, inclusive a derivação de tipo. `app/folha/rubricas.py:11-30`

A cura de H15 fica no produtor do desenho. Nenhuma regeneração extraordinária, recalculadora ou escrita no gravado faz parte do lote. `CLAUDE.md:122-145`, `x_1_aval.txt:22` (anexo).

**Achado de sequência:** a cópia ainda contém FE05 em `PASSIVO_RECALCULO_PIRAMIDE`. Esvaziar essa lista pertence ao lote 2. Conferir sua conclusão antes do pouso final do lote 6. `app/core/juizes.py:2127-2131`, `x_1_aval.txt:7` (anexo).

Há outros trabalhos registrados para AP28 e H15 no BACKLOG. Construtor concorrente efetivamente aberto [nao verificado]. `app/docs/BACKLOG.md:1979,2902`

## 3. Testes que cairiam hoje [nao verificado]

Pela leitura, há dois suportes de teste que precisarão ensinar o objeto falso a responder à nova chamada de H15. [nao verificado]

| Arquivo | Motivo |
|---|---|
| `app/escala/tests/test_t2_lampadas.py:19-24` | O `SimpleNamespace` representa o template e ainda não implementa `extra_declarada_do_dia`. |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:254-264` | A classe falsa `Tipo` também carece do método. É compartilhada pelos testes de cadastro futuro. |

Os testes T2 das chaves, duas pausas e folga passam por esse falso. `app/escala/tests/test_t2_lampadas.py:31,36,59`

A família de cadastro futuro carrega o produtor real em memória. A correção cabe no falso compartilhado. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:395-398`

Os testes atuais de comportamento de AP28 e de conservação do PDF devem conservar suas expectativas. `app/ponto/tests/test_faltas_de_hoje_adesao.py:35-39`, `app/ponto/tests/test_lista_viva_dos_deslogados.py:128-165`, `app/folha/tests/test_pdf_export_conservacao.py:238-261`

Execução efetiva dos testes [nao verificado]. [nao verificado]

## 4. Medida de produção

| Lugar | Diferença esperada | Pessoas efetivamente medidas |
|---|---|---|
| AP28 faltas | Zero no resultado. Redução de N consultas de adesão para uma | Universo [nao verificado] |
| AP28 deslogados | Zero na lista e na pauta. Mesma redução de consultas | Universo [nao verificado] |
| H15 antes/depois | Zero minutos e zero diferença no DNA para o mesmo cadastro | Universo [nao verificado] |
| NK25 | Muda o texto nas rubricas ambíguas. Zero alteração de quantidade | [nao verificado] |

O anexo classifica AP28 e H15 como equivalentes. NK25 ficou sem medida por falta de TXT utilizável e pela ausência das prévias na sonda. `x_2_lista_3112.md:29,47-50` (anexo).

### Consultas de leitura para a conferência

**AP28.** Medir a diferença de conjuntos pela consulta antiga e pelo juiz real, no mesmo recorte. `app/ponto/services/adesao.py:32-49`, `app/colaboradores/queries.py:55-71`

```python
from colaboradores.queries import colaboradores_em_operacao
from ponto.models import Batida
from ponto.services.adesao import ids_com_adesao

ids = set(colaboradores_em_operacao().values_list('pk', flat=True))

antes = {
    i for i in ids
    if Batida.objects.filter(
        colaborador_id=i, retratada_em__isnull=True
    ).exists()
}
depois = ids_com_adesao(ids=ids)

print(len(ids), len(antes), len(depois), len(antes ^ depois))
```

Para medir os dois consumidores completos, chamar `faltas_de_hoje_sem_cobranca(agora=agora)` e `deslogados.apurar(hoje=agora.date())` nas duas versões, com relógio e fotografia iguais. Contar as consultas de adesão, comparar os itens e publicar apenas os totais e a quantidade de diferenças. `app/ponto/services/faltas_de_hoje.py:13`, `app/ponto/services/deslogados.py:125`

**H15.** Examinar todos os tipos com vínculo ativo, apresentando a quantidade de escalas por ciclo e a quantidade de respostas divergentes. `app/escala/models.py:1133-1136,392`

```python
from escala.models import TipoEscala

for te in TipoEscala.objects.filter(escalas__ativa=True).distinct():
    antes = (
        int(te.he_extra_antes_min or 0),
        int(te.he_extra_depois_min or 0),
    )
    depois = te.extra_declarada_do_dia()
    print(te.pk, te.tipo_ciclo, int(antes != depois))
```

Na sombra, comparar também o dicionário inteiro produzido por `montar_dna` nas duas versões, nos dias de cada vínculo ativo. O selo existente `medir_stale` já trabalha com essa igualdade integral. `app/ponto/management/commands/tripwire_celulas.py:12-35`

**NK25.** Consultar os TXT disponíveis de dezembro e janeiro da mesma fotografia.

```python
from django.db.models import Q
from folha.models import ExportacaoDominio
from folha.pdf_export import traduzir_conteudo

registros = ExportacaoDominio.objects.filter(
    Q(ano=2026, mes=12) | Q(ano=2027, mes=1)
).exclude(conteudo='')

for reg in registros.iterator():
    t = traduzir_conteudo(reg)
    # Comparar as descrições e os valores nas duas versões.
    # Publicar somente totais por competência e empresa.
```

Contar linhas com descrição alterada, códigos de pessoa atingidos e diferenças de `valor_bruto`, `valor_exibido`, `tipo`, datas e `soma_por_rubrica`. Para contar pessoas reais, usar os participantes gravados do arquivo. Onde a identificação for ausente ou ambígua, registrar a quantidade indeterminada. `app/folha/pdf_export.py:112-126`, `app/folha/models.py:248-258`

Para as prévias, consultar os colaboradores com data de demissão e chamar `veredito_rescisao` com a data de início da empresa. Traduzir as linhas devolvidas pela montagem, incluindo o caminho de correção utilizado pela gaveta. Contar pessoas distintas com mudança de descrição. `app/folha/views_rescisao.py:121-122,145-180`, `app/folha/services/rescisao_veredito.py:112-118,213-224`

**Folha aberta.** Comparar as leituras antes/depois com `simular_folha.instantaneo(hoje=dia_da_competencia, lido=True)` e `comparar`. Repetir para cada competência aberta e empresa pertinente. Publicar somente contagens e diferenças agregadas. `app/folha/management/commands/simular_folha.py:95-157,163-169`

Todas essas sondas estão propostas. Resultados de execução [nao verificado].

## 5. Perguntas de lei

Nenhuma pergunta nova identificada.

- A origem do desenho e sua irretroatividade estão respondidas pela L-020. `app/docs/LEIS.md:71`
- A autoridade comum dos leitores está na LEI-AKITA 2 e nas L1/L2 de UI. `CLAUDE.md:13-15`, `app/docs/LEIS-UI.md:12-29`
- A ambiguidade do catálogo está respondida pela regra do cadastro. `app/folha/rubricas.py:1-14`
- A conservação do TXT e da prévia está respondida pelo corte da rescisão. `app/docs/CORTES.md:2844`
- Os casos pela regra certificam a cura. A comparação anterior/posterior mede impacto, conforme L-110. `app/docs/LEIS.md:138`

---

## 6. BRIEF PARA O CONSTRUTOR

**OBRA: PIRAMIDE-DOS-JUIZES — lote 6.** Cinco lugares, duas voltas, 25 linhas de produto e 60 de teste. RED antes, mutantes, verificador, guarda, suíte do comboio e opus final com APROVA-DIFF. `x_1_aval.txt:11,20-23` (anexo). [nao verificado]

```text
leitores:
app/ponto/services/faltas_de_hoje.py:55 — AP28, filtro de faltas
app/ponto/services/deslogados.py:161 — AP28, filtro de deslogados
app/ponto/management/commands/faltas_de_hoje_sem_cobranca.py:15 — contador do placar
app/ponto/management/commands/lavrar_deslogados.py:38 — lista e métrica
app/ponto/services/pautas_dos_deslogados.py:62 — pauta da supervisão
app/colaboradores/services/situacional.py:169 — adesão no painel, já pelo juiz
app/escala/services/furos_diarios.py:233 — adesão no período
app/api/views_mensageria.py:1254 — adesão na API do robô
app/ponto/management/commands/gerar_celulas.py:128 — H15, as duas pontas
app/ponto/motor_calculo_v2.py:1916 — extra na apuração
app/ponto/calculador/pausa_janela.py:75 — extra no calculador
app/ponto/services/espelho.py:760 — extra no espelho
app/colaboradores/services/calendario.py:649 — extra no calendário
app/api/views.py:1355 — espelho servido ao aplicativo
app/relatorios/pdf_espelho.py:180 — papel do espelho
app/ponto/management/commands/tripwire_celulas.py:29 — comparação do DNA
app/ponto/services/vigia_cadastro_futuro.py:88 — vigia do desenho
app/folha/pdf_export.py:86 — NK25, tradução
app/folha/pdf_export.py:247 — descrição no resumo do PDF
app/folha/pdf_export.py:268 — descrição por pessoa
app/folha/validacao_pdf.py:126 — PDF de validação
app/folha/views_rescisao.py:170 — acervo da rescisão
app/folha/views_rescisao.py:180 — prévia da rescisão
app/core/tests/test_piramide_dos_juizes.py:166 — guarda de recálculo

escritores:
app/ponto/registro_batida.py:171 — registro da batida
app/ponto/registro_batida.py:399 — retratação
app/ponto/registro_batida.py:409 — restauração
app/ponto/management/commands/lavrar_deslogados.py:68 — gravação da métrica
app/ponto/services/pautas_dos_deslogados.py:77 — abertura e fecho das pautas
app/escala/services/cadastro_tipo.py:263 — cadastro das extras
app/ponto/portas/celula.py:786 — DNA da edição
app/ponto/portas/celula.py:1697 — DNA da geração
app/folha/catalogo_rubricas.py:39 — importação do catálogo
app/folha/rubricas.py:27 — vínculo de evento com rubrica
app/folha/views.py:365 — registro do TXT mensal
app/folha/services/rescisao_emissao.py:97 — registro do TXT da rescisão
```

O placar de faltas também é lido por `bin/placar_code.sh:414-416`. A descrição de NK25 aparece no template `app/templates/folha/_rescisao_txt_linhas.html:3`. Consumidores externos ao código da cópia [nao verificado].

### decisoes:

- Uma pessoa com apenas batida retratada tem dívida de adesão e fica fora das faltas e dos deslogados. `app/ponto/services/adesao.py:42`
- Uma batida viva antiga comprova adesão, inclusive fora da competência atual. `app/ponto/services/adesao.py:37-49`
- Cada consumidor consulta o conjunto de adesão uma vez por chamada. `app/ponto/services/adesao.py:34-40`
- A célula nova congela as duas extras do template, inclusive quando existe célula antiga com outra declaração. `app/escala/models.py:378-392`
- Folga e escala sem extra ficam sem a chave adicional do DNA. `app/ponto/management/commands/gerar_celulas.py:130-131`
- Código com duas descrições distintas mostra a ambiguidade, conservando tipo, quantidade e datas do TXT. `app/folha/rubricas.py:11-14`, `app/folha/pdf_export.py:112-126`
- Duas entradas de catálogo com descrição igual continuam inequívocas. `app/folha/rubricas.py:13-14`

### REDs a escrever

Um por frase, aproveitando as fixtures existentes.

1. Faltas de hoje consulta o juiz exatamente uma vez para duas ou mais pessoas e exclui a batida somente retratada. `app/ponto/tests/test_faltas_de_hoje_adesao.py:35`
2. Deslogados consulta o juiz exatamente uma vez, inclui quem parou de bater e exclui quem só tem batida retratada. `app/ponto/tests/test_lista_viva_dos_deslogados.py:128`
3. Com DNA antigo sem extra e template declarando 30 antes e 120 depois, `montar_dna` consulta `TipoEscala` exatamente uma vez e produz `{'antes': 30, 'depois': 120}`. `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402`
4. O mesmo código normalizado com duas descrições distintas produz o aviso, conserva a quantidade e continua ambíguo mesmo com FK anterior. `app/folha/tests/test_pdf_export_conservacao.py:238`
5. A prévia real da rescisão mostra a ambiguidade e conserva a linha e quantidade esperadas. `app/folha/tests/test_rescisao_gaveta_txt.py:62`

Evidência RED ainda [nao verificado].

### Defeitos a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Voltar ao `exists()` individual | RED 1 e RED 2 |
| Chamar o juiz dentro do laço | RED 1 e RED 2 |
| Aceitar batida retratada | RED 1 e RED 2 |
| Ler a extra pelo vínculo ou diretamente pelos campos | RED 3 |
| Trocar antes por depois | RED 3 |
| Introduzir chave extra zerada | Teste existente em `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402` |
| Escolher a primeira ou última descrição | RED 4 e RED 5 |
| Considerar duplicata de descrição igual como ambiguidade | Controle no RED 4 |
| Alterar tipo ou quantidade | RED 4, RED 5 e conservação em `app/folha/tests/test_pdf_export_conservacao.py:85-107` |

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/ponto/services/faltas_de_hoje.py:33` | 5 | |
| `app/ponto/services/deslogados.py:153` | 3 | |
| `app/ponto/management/commands/gerar_celulas.py:128` | 1 | |
| `app/folha/rubricas.py:11` | 7 | |
| `app/folha/pdf_export.py:86` | 8 | |
| `app/ponto/tests/test_faltas_de_hoje_adesao.py:35` | | 10 |
| `app/ponto/tests/test_lista_viva_dos_deslogados.py:128` | | 10 |
| `app/ponto/tests/test_o146_extra_declarada_da_escala.py:402` | | 10 |
| `app/escala/tests/test_t2_lampadas.py:19` | | 1 |
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:264` | | 1 |
| `app/folha/tests/test_pdf_export_conservacao.py:238` | | 18 |
| `app/folha/tests/test_rescisao_gaveta_txt.py:62` | | 8 |
| **Total estimado** | **24/25** | **58/60** |

Estimativa sem diff construído [nao verificado].

### Pronto para pousar

- Cinco destinos registrados no mapa.
- REDs pelo motivo certo e defeitos plantados detectados.
- Guarda verde e suíte do comboio verde. [nao verificado]
- DNA inteiro equivalente em todas as escalas ativas na sombra.
- Zero diferença de folha nas competências abertas.
- Aviso ao Ronald com número de pessoas, minutos e descrições afetadas.
- Leitura final no opus com APROVA-DIFF.

`x_1_aval.txt:20-23` (anexo), `CLAUDE.md:22-65,161-179`.

**LEI-AKITA:** origem=cinco lugares da tabela inicial, testemunha=juízes existentes, RED=cinco casos acima, quem-mais-le=censo acima, juizes novos=0, padrao=juiz unico. `CLAUDE.md:67-75`, `app/docs/GLOSSARIO.md:12`

Leitura concluída. Nenhum arquivo alterado.

## 02/01 01:27 · sessao 88225e7e4de4 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e mutantes | onde: app/ferias/services.py:889

**Entrega parcial da primeira volta**, na cópia indicada, sem commit. O teto de testes foi atingido. [nao verificado]

| Decisão | Entrega |
|---|---|
| L-1 | Agendar consulta `pode_agendar`. Passivo vazio. `app/templates/ferias/saldo.html:46`, `app/core/juizes.py:2125` |
| L-2 | Cancelar consulta o juiz pelo dia da view. Teste compara consultas com um e dois agendamentos. `app/ferias/views.py:840`, `app/ferias/test_hj090_volta7.py:311` |
| L-3 | **Pendente.** Exclusão ainda utiliza a lista de estados gravados. `app/ferias/services.py:889` |
| L-4 | Lista e PDF consultam `vencendo`. Corte da lista posterior ao juiz. `app/ferias/views.py:77`, `app/relatorios/services.py:324` |
| L-5 | **Pendente.** Falta a pergunta sob trava e a recusa concorrente. `app/ferias/services.py:695` |
| L-6 | Simulação consulta `pode_corrigir_concluida`. `app/ferias/management/commands/listar_ferias_dp.py:100` |
| L-7 | Zero linhas em `app/ferias/models.py:235`. |
| L-8 | Lugares registrados para a fila. `app/ferias/services.py:256`, `:661`, `app/ferias/views.py:111` |
| L-9 | Os quatro controles dependem da autorização calculada pela view. `app/ferias/views.py:122`, `app/templates/ferias/saldo.html:10`, `:46`, `:70`, `:88` |

**Teto conferido por `git diff --numstat HEAD`**

| Tipo | Entraram | Limite |
|---|---:|---:|
| Produto | 18 | 40 |
| Testes | 90 | 90 | [nao verificado]

### Oito defeitos a plantar

| # | Mutante | Teste que deve capturá-lo | [nao verificado]
|---|---|---|
| 1 | Restaurar o predicado próprio de Agendar. | `app/core/tests/test_piramide_dos_juizes.py:166` |
| 2 | Mostrar Cancelar apenas pelo estado gravado. | `app/ferias/test_hj090_volta7.py:311` |
| 3 | Excluir pela lista fechada de estados ativos. | Pendente. Caso do estado vazio, a incluir junto ao teste de exclusão em `app/ferias/test_hj090_um_juiz.py:396`. |
| 4 | Consultar `pode_excluir` antes da trava. | Pendente. Criação concorrente em duas conexões, conforme `app/ponto/tests/test_abono_a4_portas.py:486`. |
| 5 | Restaurar o filtro pelo estado gravado na lista e no PDF. | `app/ferias/test_ferias_em_gozo_pelo_juiz.py:84`, `:92` |
| 6 | Cortar as 300 linhas antes do juiz. | `app/ferias/test_ferias_em_gozo_pelo_juiz.py:84` |
| 7 | Omitir a pergunta da concluída sob trava. | Pendente. Correção concorrente por HTMX e POST convencional, em `app/ferias/services.py:695` e `app/ferias/views.py:450`. |
| 8 | Passar sempre `permitir_concluido=True`. | `app/ferias/test_hj090_um_juiz.py:80` |

O mutante adicional da L-9 é retirar a condição de autorização de qualquer um dos quatro controles. O teste de titular e DP deve capturá-lo em `app/ferias/test_hj090_volta7.py:329`.

### Aviso ao Ronald

O caso de origem está representado pelos testes de 31/12/2026, incluindo o limite vencido em 29/12 e o início das férias no próprio dia. Lista e PDF compartilham a cena de 302 ciclos. `app/ferias/test_ferias_em_gozo_pelo_juiz.py:76`, `app/ferias/test_hj090_volta7.py:311`

Impacto informado no aval fornecido: 719 contas que somente abrem o próprio saldo, nenhuma abertura em sete dias, zero minutos de folha e competência nenhuma. `x_3_aval_saldo.txt:4`. Produção atual [nao verificado].

**Conferência:** sintaxe Python e `git diff --check HEAD` passaram. RED, mutantes, contagem efetiva de consultas e suíte [nao verificado]. A certificação fica com o Code e o opus final. [nao verificado]

**Saldo da obra:** L-3 e L-5, incluindo suas provas concorrentes. `app/ferias/services.py:889`, `:695`.

## 02/01 01:26 · sessao 83ef626691c8 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construir as tres curas do lote 5 | onde: app/pautas/views.py:58, app/escala/services/fase_na_tela.py:25, app/core/services/aplicacao_convencao.py:61

Os três lugares continuam abertos. O lote cabe no teto estimado de 30 linhas de produto e 50 de teste. A execução dos testes e a existência de construtor concorrente estão [nao verificado]. [nao verificado]

## 1. Mapa dos três lugares

| Ficha | Conta repetida | Autoridade | Situação |
|---|---|---|---|
| PA10 | `app/pautas/views.py:58` | `app/pautas/services.py:322-339` | Aberto |
| NE2 | `app/escala/services/fase_na_tela.py:25` | `app/escala/models.py:1232-1243` | Aberto |
| NK31 | `app/core/services/aplicacao_convencao.py:51-64` | `app/core/regua_cct.py:279-294` | Aberto |

### PA10 — Cancelar pauta

A view oferece o botão pela condição `not p.feito_em`. O escritor verifica autoria, recusa pauta feita e trata pauta já cancelada como sucesso idempotente. (`app/pautas/views.py:58`, `app/pautas/services.py:329-339`)

A equivalência de hoje decorre do universo da lista, que contém somente pautas próprias e não canceladas. (`app/pautas/services.py:368-372`)

**Cura:** extrair `recusa_cancelamento(pauta, user)` no próprio service. O escritor usa a recusa para levantar a exceção existente e a view usa sua resposta para preencher `pode_cancelar`. Preservar as duas mensagens de recusa e a idempotência. (`app/pautas/services.py:329-339`)

**Já curados:**

- O template consome `pode_cancelar`. (`app/templates/core/_copiloto.html:433-440`)
- O POST chama o escritor. (`app/pautas/views.py:118-124`)
- Os dois comandos de reversão chamam `cancelar`. Seus filtros prévios servem também à contagem do relatório. (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:282-296`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:54-65`)

### NE2 — Teto do início do turno

A tela repete literalmente o cálculo do juiz.

`max(hoje, data_inicio) if data_inicio else hoje`

A cópia está em `app/escala/services/fase_na_tela.py:25` e a autoridade em `app/escala/models.py:1236`.

**Cura:** mover o cálculo para o método estático `EscalaColaborador.teto_da_ancora(hoje, data_inicio=None)`, imediatamente ao lado de `recusa_ancora_futura`. A recusa e `ancora_da_marcacao` passam a chamá-lo. (`app/escala/models.py:1208-1243`, `app/escala/services/fase_na_tela.py:23-37`)

**Já curados:**

- A porta do vínculo pergunta a `recusa_ancora_futura`. (`app/colaboradores/services/vinculo.py:178-181`)
- O comando de correção retroativa faz a mesma pergunta. (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:185-188`)
- O vínculo pelo chat passa pela porta do vínculo. (`app/colaboradores/services/troca_pelo_chat.py:58,72-75`)

### NK31 — Empate de convenções

`empates()` agrupa todas as aplicações ativas por empresa e praça. O juiz descarta primeiro as convenções sem vigência completa ou fora do intervalo de datas. (`app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:279-282`)

**Cura:** extrair `cct_vigente(sindicato, referencia)` em `regua_cct.py`, com o predicado existente. O juiz e `empates(hoje)` usam essa função pura. A view passa `timezone.localdate()`. (`app/core/regua_cct.py:279-282`, `app/core/views_config.py:377-390`)

O filtro de aplicações ativas permanece. O agrupamento continua incluindo a hipótese de praça vazia, que representa o nível da empresa. (`app/core/regua_cct.py:240-249`, `app/core/services/aplicacao_convencao.py:61-64`, `app/core/models.py:125-128`)

**Já curados:**

- O alerta e os badges consomem `n_empates` e `pks_empate`. (`app/templates/core/config/aplicacoes.html:67-84`)
- A régua já respeita a vigência, a precedência da praça e a queda no piso legal em caso de empate. (`app/core/regua_cct.py:279-294`)

## 2. Models, motor e migration

| Ficha | Arquivos necessários |
|---|---|
| PA10 | Service e view. (`app/pautas/services.py:322`, `app/pautas/views.py:58`) |
| NE2 | `models.py` e service da tela. O método estático fica ao lado da autoridade existente. (`app/escala/models.py:1208`, `app/escala/services/fase_na_tela.py:23`) |
| NK31 | Régua CCT, service e view. (`app/core/regua_cct.py:279`, `app/core/services/aplicacao_convencao.py:51`, `app/core/views_config.py:381`) |

Zero campos novos, zero migrations, zero alterações no motor. O NE2 exige apenas uma alteração de método Python em `models.py`. Os três consertos extraem condições existentes. (`app/escala/models.py:1208-1243`, `app/pautas/services.py:329-334`, `app/core/regua_cct.py:279-282`)

## 3. Testes existentes e selos [nao verificado]

| Ficha | Teste ou selo | Efeito esperado | [nao verificado]
|---|---|---|
| PA10 | `app/pautas/tests/test_selo_p2b_render.py:47-62` | Preservar oferta para pauta aberta e retirada da oferta para pauta feita. |
| PA10 | `app/pautas/tests/test_selo_p2b_vivas.py:110-193` | Preservar autoria, recusas, idempotência e contadores. |
| PA10 | `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:147-184` | Preservar clique real. |
| NE2 | `app/escala/tests/test_ancora_no_futuro.py:29-64` | Preservar hoje, futuro agendado, ausência de âncora e recusas. |
| NE2 | `app/colaboradores/tests/test_fase_12x36_tela.py:99-105` | Preservar fase e teto da marcação. |
| NE2 | `app/ponto/tests/test_cadastro_futuro_c5e.py:344,363` | Preservar a leitura de relógio existente na recusa. |
| NK31 | `app/core/tests/test_regua_pela_empresa.py:203-275` | Preservar vigência, especificidade e empate da régua. |
| NK31 | `app/core/tests/test_regua_pela_empresa.py:324-397` | Preservar os quatro papéis autorizados sobre aplicações de convenção. |

**Testes existentes que precisam de ajuste:** os três casos de alerta do NK31 têm fixtures com vigência até 31/01/2028. Fixar o relógio para uma data dentro dessa vigência. [nao verificado]

- `app/core/tests/test_o223_porta_humana_da_aplicacao.py:140-166`
- `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:91-101`
- `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:104-129`

Em 02/01/2027, suas respostas esperadas permanecem válidas. Execução [nao verificado].

**Guarda da pirâmide:** a cópia ainda contém o passivo FE05, pertencente ao lote 2. Nenhuma das três fichas consta nesse passivo. Conferir a guarda no dia da construção. (`app/core/juizes.py:2127-2131`, `app/core/tests/test_piramide_dos_juizes.py:166-172`)

## 4. Medida

| Ficha | Dado fornecido em 31/12 | Mudança esperada |
|---|---|---|
| PA10 | Sem diferença possível no universo oferecido. `x_2_lista_3112.md:52` | Zero botões diferentes. |
| NE2 | Sem diferença possível para as mesmas datas válidas. `x_2_lista_3112.md:51` | Zero datas diferentes. |
| NK31 | Zero diferenças, universo zero. `x_2_lista_3112.md:30` | Desaparece o falso empate quando houver convenção fora da vigência. |

O aval registra zero colaboradores afetados na folha, zero minutos e nenhuma competência. A quantidade absoluta de pautas, vínculos e pessoas atualmente alcançadas pelas três telas está [nao verificado]. (`x_1_aval.txt:3`)

### Consultas de leitura para produção

**PA10.** Rodar após a extração da função pura. Mede exatamente as pautas oferecidas na aba, incluindo seu limite de 50. (`app/pautas/views.py:27-66`, `app/pautas/services.py:352-372`)

```python
from django.contrib.auth import get_user_model
from pautas import services as sv

total = antes = depois = divergentes = 0
autores = set()

for u in get_user_model().objects.filter(is_staff=True).iterator():
    for p in sv.listar_por_aba(u, 'pra_mim')['enviadas'][:50]:
        velho = not p.feito_em
        novo = not sv.recusa_cancelamento(p, u)
        total += 1
        antes += velho
        depois += novo
        if velho != novo:
            divergentes += 1
            autores.add(u.pk)

print(total, antes, depois, divergentes, len(autores))
```

Saída agregada de pautas e autores. Colaboradores associados às âncoras [nao verificado].

**NE2.** Mede os vínculos ativos dos ciclos atendidos pela tela, pelas duas fases possíveis. Consulta os respondedores reais da tela e da recusa. (`app/escala/services/fase_na_tela.py:20-37`, `app/escala/models.py:1208-1243`)

```python
from datetime import timedelta
from django.utils import timezone
from escala.models import EscalaColaborador as E
from escala.services.fase_na_tela import ancora_da_marcacao

hoje = timezone.localdate()
pessoas, dif = set(), set()

qs = E.objects.filter(
    ativa=True, tipo_escala__tipo_ciclo__in=('12x36', '24x48')
).values_list('colaborador_id', 'data_inicio')

for cid, inicio in qs.iterator():
    pessoas.add(cid)
    for clique in (hoje, hoje + timedelta(days=1)):
        a = ancora_da_marcacao(clique, hoje, inicio)
        if (E.recusa_ancora_futura(a, hoje, inicio)
                or not E.recusa_ancora_futura(
                    a + timedelta(days=2), hoje, inicio)):
            dif.add(cid)

print(len(pessoas), len(dif))
```

Propostas efetivamente escolhidas pelos usuários da tela [nao verificado].

**NK31.** Antes da cura, consultar o contador antigo e passar cada aplicação isoladamente pelo juiz real, com a mesma data. Mede níveis, badges e pessoas associadas aos níveis que mudam. (`app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:272-294,387-393`, `app/escala/alimentacao.py:340-351`)

```python
from django.utils import timezone
from core.services.aplicacao_convencao import empates
from core.regua_cct import _aplicacao_vigente
from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado

hoje = timezone.localdate()
antes = empates()
validas = {
    k: [l for l in ls if _aplicacao_vigente(
        k[0], k[1], hoje, aplicacoes=[l])[0] is not None]
    for k, ls in antes.items()
}
depois = {k: ls for k, ls in validas.items() if len(ls) > 1}
mudam = {
    k for k, ls in antes.items()
    if {l.pk for l in ls} != {l.pk for l in depois.get(k, [])}
}

pessoas = list(Colaborador.objects.filter(
    situacao='ativo').values_list('pk', 'empresa_id'))
vinculos = vinculos_do_dia_carregado(
    [pk for pk, _ in pessoas], hoje)

alcancadas = {
    pk for pk, emp in pessoas
    if (emp, None) in mudam
    or (emp, getattr(getattr(vinculos[pk], 'posto', None),
                     'praca_id', None)) in mudam
}

print(len(antes), len(depois),
      sum(map(len, antes.values())),
      sum(map(len, depois.values())),
      len(mudam), len(alcancadas))
```

Após a cura, conferir o resultado de `empates(hoje)`. As três consultas são propostas de execução, com saída sem nomes nem CPF. Resultados [nao verificado].

## 5. Perguntas de lei

**Nenhuma pendente para este lote.**

- PA10 está respondido por L2 e L4, que mandam a tela consultar a mesma regra da ação. (`app/docs/LEIS-UI.md:23-29,39-49`)
- NE2 está respondido pela L-112 e pelo limite escrito na autoridade, incluindo vínculo futuro agendado. (`app/docs/LEIS.md:162`, `app/escala/models.py:1221-1236`)
- NK31 está respondido pela L-034, pelo critério de vigência do juiz e pelo aval que entrega hoje como referência. (`app/docs/LEIS.md:84`, `app/core/regua_cct.py:279-294`, `x_1_aval.txt:10`)

A pergunta sobre vigência histórica da própria aplicação de convenção pertence a outra obra. (`app/docs/BACKLOG.md:1865`, `app/docs/RELATO.md:17810`)

---

## 6. BRIEF PRONTO PARA O CONSTRUTOR

**OBRA:** PIRAMIDE-DOS-JUIZES — lote 5  
**PAPEL:** construtor  
**RECORTE:** PA10, NE2, NK31. Duas voltas. RED antes, mutantes, verificador Codex, guarda da pirâmide, suíte do comboio e opus final com APROVA-DIFF. (`x_1_aval.txt:10,17-20`) [nao verificado]

### leitores:

```text
app/pautas/views.py:58 — oferta de cancelar no JSON da aba.
app/pautas/views.py:16 — direito de acesso staff.
app/templates/core/_copiloto.html:433 — botão consome pode_cancelar.
app/pautas/services.py:368 — universo de pautas próprias.
app/pautas/context_processors.py:28 — leitura do contador.
app/api/views_mensageria.py:1327 — robô recebe pautas recebidas.
mensageria/nucleo/ferramentas.py:2235 — consumo do robô.
app/escala/services/fase_na_tela.py:31 — teto da marcação.
app/escala/services/fase_na_tela.py:72 — sugestão de fase.
app/escala/services/fase_na_tela.py:86 — segunda chamada da sugestão.
app/colaboradores/views_fase.py:38 — direito de ver cadastro.
app/colaboradores/views_fase.py:60 — dia entregue à tela.
app/templates/colaboradores/partials/_fase_12x36.html:20 — início do turno.
app/colaboradores/mixins.py:348 — direitos de cadastro e escala.
app/api/views_mensageria.py:1687 — consulta da fase gravada.
app/core/views_config.py:377 — listagem e direito de acesso.
app/colaboradores/mixins.py:324 — direitos de convenções.
app/templates/core/config/hub.html:46 — entrada da tela.
app/templates/core/config/aplicacoes.html:67 — contador de empates.
app/templates/core/config/aplicacoes.html:84 — badge de cada linha.
app/core/regua_cct.py:433 — seleção da convenção pela régua.
app/core/regua_cct.py:541 — consumo pelo motor CCT.
app/ponto/calculador/cadastro.py:51 — consumo pelo calculador.
app/folha/export.py:441 — parâmetro convencional da exportação.
```

Consumo adicional pelo aplicativo nativo e uso efetivo de cada tela em produção [nao verificado].

### escritores:

```text
app/pautas/services.py:176 — criação e autoria da pauta.
app/pautas/services.py:274 — marcar feita pelo destinatário.
app/pautas/services.py:297 — marcar feita pelo sistema.
app/pautas/services.py:322 — cancelar e gravar trilha.
app/pautas/views.py:118 — POST de cancelamento.
app/colaboradores/services/vinculo.py:178 — guarda da porta do vínculo.
app/colaboradores/views.py:516 — entrada da vinculação.
app/colaboradores/management/commands/corrigir_escala_retroativa.py:185 — correção retroativa.
app/core/services/aplicacao_convencao.py:101 — cadastro de aplicação.
app/core/services/aplicacao_convencao.py:138 — desativação.
app/core/views_config.py:394 — entrada do formulário.
app/core/views_config.py:275 — edição da vigência do sindicato.
app/core/management/commands/semear_aplicacao_convencao.py:102 — delegação à porta.
```

### decisoes:

- PA10 — pauta própria, aberta e não cancelada oferece Cancelar e permite o ato. (`app/pautas/services.py:329-339`)
- PA10 — pauta feita ou de outro autor recebe a recusa correspondente do service. (`app/pautas/services.py:329-332`)
- PA10 — repetir o cancelamento autorizado preserva o carimbo e a trilha anteriores. (`app/pautas/services.py:333-339`)
- NE2 — em 02/01/2027, vínculo iniciado antes de hoje admite âncora até 02/01. (`app/escala/models.py:1232-1243`)
- NE2 — vínculo agendado para 05/01 admite âncora em 05/01 e recusa 06/01. (`app/escala/models.py:1221-1236`)
- NK31 — uma CCT vigente e outra vencida em 30/11/2026, na mesma praça, produzem zero empates em 02/01/2027. (`app/core/regua_cct.py:279-294`)
- NK31 — duas aplicações ativas e vigentes do mesmo nível produzem um empate e dois badges. (`app/core/regua_cct.py:283-294`, `app/core/views_config.py:385-389`)
- NK31 — início ou fim ausente, vigência vencida ou futura excluem a linha do empate. Os extremos do intervalo são inclusivos. (`app/core/regua_cct.py:279-282`)

### RED primeiro

Todos os testes a seguir são propostas. A evidência do vermelho ainda deve ser produzida pelo construtor [nao verificado]. [nao verificado]

1. **PA10:** em `app/pautas/tests/test_selo_p2b_render.py:47`, forçar recusa pela função compartilhada em pauta própria aberta e exigir `pode_cancelar=False`, POST 403 e carimbo ainda vazio.
2. **NE2:** em `app/escala/tests/test_ancora_no_futuro.py:29`, substituir o teto compartilhado por uma data sentinela dois dias após hoje e exigir que marcação e recusa a respeitem, em dois subcasos.
3. **NK31:** em `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:91`, fixar hoje e verificar vencida, futura, início ausente, fim ausente, vigência no limite e terceiro registro vencido.
4. **NK31:** substituir o predicado compartilhado por recusa de vigência e exigir zero empates tanto na tela quanto no juiz, conferindo também a entrega da data pela view. (`app/core/regua_cct.py:279`, `app/core/views_config.py:381`)

Nos testes de ligação com funções ainda inexistentes, usar `patch` com `create=True` para que o vermelho demonstre a resposta antiga. [nao verificado]

### Defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| PA10 volta a calcular `not feito_em` na view | RED 1 |
| PA10 escritor ignora a recusa comum | RED 1 |
| PA10 perde autoria ou recusa de pauta feita | `app/pautas/tests/test_selo_p2b_vivas.py:147-163` |
| NE2 tela ou recusa volta a calcular o teto | RED 2, separadamente |
| NE2 teto vira sempre hoje ou passa a ser exclusivo | `app/escala/tests/test_ancora_no_futuro.py:29-54` |
| NK31 volta a contar vencidas ou admite data ausente | RED 3 |
| NK31 usa limites exclusivos ou marca a terceira linha vencida | RED 3 |
| NK31 copia o predicado ou ignora a data entregue | RED 4 |
| NK31 predicado volta a consultar a tabela de aplicações | `app/core/tests/test_regua_pela_empresa.py:324-340` |

### Estimativa de linhas que entram

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/pautas/services.py:322` | 9 | |
| `app/pautas/views.py:58` | 1 | |
| `app/escala/models.py:1208` | 5 | |
| `app/escala/services/fase_na_tela.py:23` | 2 | |
| `app/core/regua_cct.py:252` | 6 | |
| `app/core/services/aplicacao_convencao.py:51` | 4 | |
| `app/core/views_config.py:381` | 2 | |
| `app/docs/BACKLOG.md:1830` | 1 | |
| `app/pautas/tests/test_selo_p2b_render.py:47` | | 10 |
| `app/escala/tests/test_ancora_no_futuro.py:29` | | 9 |
| `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:91` | | 26 |
| `app/core/tests/test_o223_porta_humana_da_aplicacao.py:140` | | 3 |
| **Total estimado** | **30/30** | **48/50** |

Contagem efetiva do diff [nao verificado].

**Pronto para pouso:** fechar EMPATES-SEM-VIGENCIA no BACKLOG, registrar os três destinos no mapa, emitir o AVISO com a medida e obter a leitura final do opus. (`app/docs/BACKLOG.md:1830`, `x_1_aval.txt:10,17-20`)

**LEI-AKITA:** origem=três contas repetidas; testemunha=cancelar, recusa_ancora_futura e _aplicacao_vigente; RED=quatro casos acima; quem-mais-le=censo acima; juizes novos=0; padrao=Single Source of Truth. (`CLAUDE.md:62-69`, `app/docs/GLOSSARIO.md:11`)

A leitura foi realizada na cópia disponível. Os anexos foram tratados como dado fornecido no pedido. A confirmação independente do hash, o banco, os logs e a execução da suíte estão [nao verificado]. [nao verificado]

## 02/01 01:24 · sessao 991ca1bf6ee9 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: opus construtor do CF02 | onde: app/config/crons.py:2101

## 1. O lugar e o defeito

**CF02 continua aberto.** A produção e o ensaio percorrem a mesma declaração de elos por funções distintas. (`app/config/crons.py:2008-2028`, `app/config/crons.py:2101-2115`)

- Produção: `corrente(raiz)` escolhe o primeiro elo declarado cujo gatilho já foi alcançado e reinicia a busca após cada escolha. (`app/config/crons.py:1984-2028`)
- Ensaio: `bloco_da_manha()` percorre os pendentes, atribui minutos aos elos e ordena pelo minuto calculado. (`app/config/crons.py:2071-2115`)
- Caso que distingue as duas funções: declaração `raiz → A`, `A → A1`, `raiz → B`. A produção responde `A, A1, B`. O ensaio responde `A, B, A1`. (`app/config/crons.py:2008-2028`, `app/config/crons.py:2101-2115`)

A autoridade existente é **`corrente(raiz)`**, que devolve `(cmd, gatilho, empresas, args, log)`. (`app/config/crons.py:1984-2028`)

O caminho de produção passa por `corrente_com_prazos`, pelo comando `crons corrente` e por `encadeado.sh`, que executa os elos em série. (`app/config/orcamento_cron.py:32-49`, `app/core/management/commands/crons.py:42-48`, `bin/encadeado.sh:45-68`)

O ensaio deve consultar essa mesma autoridade em `bloco_da_manha()`. Uma exceção deve chegar ao comando `crons sombra`, fazendo `bin/sombra.sh` sair com código 1 antes de executar o bloco. (`app/core/management/commands/crons.py:49-54`, `bin/sombra.sh:86`, `bin/sombra.sh:472-480`)

**Atenção:** essa saída antecipada impede um novo carimbo verde. Um carimbo anterior do mesmo dia pode continuar existindo. (`bin/sombra.sh:472-473`, `bin/sombra.sh:527-568`)

## 2. Escopo

A cura cabe exclusivamente em `app/config/crons.py::bloco_da_manha` e nos testes do contrato da sombra. Zero alterações em `models.py`, motor, migrations ou registro de juízes. (`app/config/crons.py:2071-2115`, `app/chamados/tests/test_contract_crons.py:564-602`)

CF02 não tem entrada própria no passivo de recálculo da pirâmide. Na cópia examinada ainda consta FE05, pertencente ao lote 2. (`app/core/juizes.py:2127-2131`)

Construtor ativo concorrente para CF02: [nao verificado].

## 3. Quem mais lê

| Leitor | O que consome | Referência |
|---|---|---|
| Produção | Ordem, argumentos e prazos dos elos | `app/config/orcamento_cron.py:32-49` |
| Ensaio | Ordem, estágio, argumentos e minuto de apresentação | `app/core/management/commands/crons.py:49-54` |
| Placar | Dependências e empresas esperadas | `app/core/management/commands/pipeline_placar.py:113-140` |
| Diagrama | Nós, estágios e dependências declaradas | `app/core/management/commands/gerar_diagrama.py:163-205` |
| Papéis | Classificação dos crons e dívida de juízes por varredura | `app/config/crons.py:2515-2532` |
| Deploy | Carimbo do ensaio | `bin/deploy.sh:144-147` |
| Placar Code | Indicador de sombra verde | `bin/placar_code.sh:151-157` |
| Documentação | Ordem publicada da corrente | `app/docs/CRONS.md:59-71` |

Leitores diretos em telas, robô do chat e aplicativo não foram encontrados na busca da cópia. Consumo externo: [nao verificado].

### Testes existentes [nao verificado]

Nenhum exige alteração de expectativa pela cura proposta.

- `app/chamados/tests/test_contract_crons.py:572-602` cobra presença dos comandos, exclusões, expansão por empresa e minutos ordenados. É a classe que deve receber os novos casos.
- `app/chamados/tests/test_contract_crons.py:153-180` protege a corrente e o formato das cinco posições da tupla.
- `app/chamados/tests/test_cron_longo_sai_da_medida.py:437-490` protege a disponibilidade da corrente e do ensaio quando o horário da sombra não cabe.
- `app/chamados/tests/test_jv4a_elo_encadeado_tem_log.py:19-56` protege logs e argumentos.
- `app/core/tests/test_piramide_dos_juizes.py:166-172` verifica o passivo de recálculo.
- `bin/selos_pouso.json:414-424` inclui `crons.py` no selo de medição de duração.

Resultado de execução dos testes: [nao verificado]. [nao verificado]

## 4. Medida

| Indicador | Hoje | Esperado após a cura |
|---|---:|---:|
| Elos da corrente declarada | 16 | 16 |
| Elos com posição relativa diferente | 0 | 0 |
| Travessias que respondem pela ordem | 2 | 1 |
| Pessoas com alteração de folha | 0 | 0 |

Fontes: declaração em `app/config/crons.py:1672-1955`, anexo fornecido `x_2_lista_3112.md:58,123` e impacto declarado em `x_1_aval.txt:3`.

A raiz tem três disparos, às 06:27, 07:10 e 07:22. A proposta abaixo preserva inclusive os minutos de apresentação dos 16 elos atuais. (`app/config/crons.py:17,697,1632-1638,2101-2115`)

### Consulta de leitura para produção

Executar antes e depois, comparando as funções reais. A saída contém somente contagens e uma impressão do bloco completo. (`app/config/crons.py:1984,2071`)

```bash
docker exec saas_core python -B -c '
from config.crons import ENCADEADOS, corrente, bloco_da_manha
from itertools import zip_longest
from hashlib import sha256
import json

bloco = bloco_da_manha()
nomes = {e["cmd"] for e in ENCADEADOS}
prod = [(e[0], e[3]) for e in corrente("processar_cartorio")]
sombra = [(e["cmd"], e["args"]) for e in bloco if e["cmd"] in nomes]

print("elos_prod", len(prod))
print("elos_sombra", len(sombra))
print("posicoes_divergentes", sum(a != b for a, b in zip_longest(prod, sombra)))
print("total_bloco", len(bloco))
print("hash_bloco", sha256(json.dumps(bloco, sort_keys=True).encode()).hexdigest())
'
```

Esperado: 16, 16, 0 e a mesma contagem e impressão do bloco nos dois lados. Medição nova em produção: [nao verificado].

## 5. BRIEF — pronto para o construtor

**OBRA:** PIRAMIDE-DOS-JUIZES, lote 7, CF02.  
**ARQUIVOS:** `app/config/crons.py`, `app/chamados/tests/test_contract_crons.py`.  
**CONSTRUTOR:** opus, conforme `CLAUDE.md:331-333`.  
**TETO:** 15 linhas de produto, 25 de teste, duas voltas (`x_1_aval.txt:18`, anexo fornecido). [nao verificado]

leitores:

```text
app/config/crons.py:2065 — presença de corrente no render
app/config/orcamento_cron.py:36 — ordem da corrente para produção
app/core/management/commands/crons.py:45 — impressão da corrente
app/core/management/commands/crons.py:50 — impressão do bloco da sombra
bin/encadeado.sh:45 — execução da corrente
bin/sombra.sh:472 — obtenção do bloco para ensaio
bin/sombra.sh:480 — consumo do bloco
app/chamados/tests/test_contract_crons.py:564 — contrato do ensaio
```

escritores:

```text
app/config/crons.py:1669 — declaração dos elos, gatilhos e estágios
app/config/crons.py:1984 — composição da ordem canônica
app/config/crons.py:2071 — composição do bloco do ensaio, único sitio da cura
bin/sombra.sh:472 — arquivo bloco.txt
bin/sombra.sh:530 — carimbo do resultado
```

decisoes:

- Se houver dois irmãos e o descendente do primeiro estiver declarado antes do segundo, o ensaio respeita a sequência `A, A1, B` devolvida por `corrente`. (`app/config/crons.py:2008-2028`)
- Se a raiz rodar por empresa, o primeiro elo entra depois do último disparo da raiz. (`app/config/crons.py:2090-2109`)
- Se dois elos precisarem compartilhar um minuto de apresentação, prevalece a ordem devolvida por `corrente`. (`app/config/crons.py:1984`, `app/config/crons.py:2114`)
- Se a raiz estiver fora do bloco diário, seus elos ficam fora do ensaio. (`app/config/crons.py:2085-2089,2112-2113`)
- Se a corrente declarada falhar ou vier vazia, o ensaio acusa falha. (`bin/encadeado.sh:45-53`, `bin/sombra.sh:472-473`)

### Trecho exato de hoje

`app/config/crons.py:2099-2115`

```python
    # O ENCADEADO ENTRA NO BLOCO logo depois do ultimo disparo do gatilho: a sombra tem de ensaiar a MESMA
    # ordem que prod roda, e um encadeado ausente daqui faria a sombra provar um bloco que nao existe.
    _pend = list(ENCADEADOS)
    while _pend:
        _mexeu = False
        for _enc in list(_pend):
            _fim = [x['minuto'] for x in out if x['cmd'] == _enc['gatilho']]
            if not _fim:
                continue
            out.append({'minuto': max(_fim) + 1, 'cmd': _enc['cmd'], 'args': _enc['args'],
                        'estagio': _enc['estagio']})
            _pend.remove(_enc)
            _mexeu = True
        if not _mexeu:
            break        # elo cujo gatilho nao esta no bloco: nao se inventa posicao para ele
    out.sort(key=lambda x: x['minuto'])
    return out
```

### Colocar no lugar

```python
    # A ordem dos elos vem de corrente(); os minutos servem ao desenho do ensaio.
    # Nenhum minuto pode fazer um elo ultrapassar o anterior nessa ordem.
    estagios = {(e['cmd'], e['gatilho'], e['args']): e['estagio'] for e in ENCADEADOS}
    gatilhos = {e['gatilho'] for e in ENCADEADOS}
    for raiz in dict.fromkeys(e['cmd'] for e in out if e['cmd'] in gatilhos):
        minuto = max(e['minuto'] for e in out if e['cmd'] == raiz)
        elos = corrente(raiz)
        if not elos:
            raise ValueError('corrente vazia: %s' % raiz)
        for cmd, gatilho, _emps, args, _log in elos:
            minuto = max(minuto, 1 + max(e['minuto'] for e in out if e['cmd'] == gatilho))
            out.append({'minuto': minuto, 'cmd': cmd, 'args': args,
                        'estagio': estagios[cmd, gatilho, args]})
    out.sort(key=lambda x: x['minuto'])
    return out
```

Proposta para `app/config/crons.py:2099-2115`. A declaração continua fornecendo o estágio, enquanto a sequência vem de `corrente()`.

### Testes vermelhos [nao verificado]

Acrescentar à classe `ContratoBlocoDaSombraTest`, em `app/chamados/tests/test_contract_crons.py:564`.

- **RED 1.** Raiz com três disparos, dois irmãos, um descendente e um elo fora do bloco deve produzir `A, A1, B`, com os minutos, argumentos e estágios esperados.
- **RED 2.** Exceção ou resposta vazia da corrente declarada deve interromper a composição do ensaio.

```python
    def test_MORDE_sombra_le_a_ordem_da_corrente(self):
        from unittest.mock import patch
        from config import crons as c
        raiz = c.C('27 6 * * *', 'raiz', por_empresa=True, passo=(0, 43, 55), estagio='grade')
        elos = [c.ENC(cmd, gatilho, args='--' + cmd, estagio=estagio)
                for cmd, gatilho, estagio in [('a', 'raiz', 'cobranca'), ('a1', 'a', 'auditoria'),
                                              ('b', 'raiz', 'alerta'), ('fora', 'ausente', 'alerta')]]
        with patch.object(c, 'CRONS', [raiz]), patch.object(c, 'ENCADEADOS', elos):
            self.assertEqual([x[0] for x in c.corrente('raiz')], ['a', 'a1', 'b'])
            bloco = c.bloco_da_manha()
        self.assertEqual([(x['cmd'], x['minuto']) for x in bloco],
                         [('raiz', 387), ('raiz', 430), ('raiz', 442),
                          ('a', 443), ('a1', 444), ('b', 444)])
        self.assertEqual([(x['args'], x['estagio']) for x in bloco[3:]],
                         [('--a', 'cobranca'), ('--a1', 'auditoria'), ('--b', 'alerta')])

    def test_MORDE_sombra_propaga_falha_da_corrente(self):
        from unittest.mock import patch
        from config import crons as c
        with patch.object(c, 'corrente', side_effect=ValueError('elo falhou')):
            with self.assertRaisesRegex(ValueError, 'elo falhou'):
                c.bloco_da_manha()
        with patch.object(c, 'corrente', return_value=[]):
            with self.assertRaisesRegex(ValueError, 'corrente vazia'):
                c.bloco_da_manha()
```

RED previsto por leitura de `app/config/crons.py:2101-2115`. Execução do RED: [nao verificado].

### Defeitos a plantar

| Defeito | Teste que pega | [nao verificado]
|---|---|
| Restaurar a travessia antiga | RED 1 e RED 2 |
| Retirar o limite inferior do minuto do elo anterior | RED 1 |
| Ancorar no primeiro disparo da raiz | RED 1 |
| Perder argumentos ou estágio | RED 1 |
| Engolir exceção ou corrente vazia | RED 2 |

Referência dos comportamentos: `app/config/crons.py:1984-2028,2085-2115`, `bin/encadeado.sh:45-53`.

### Teto

| Arquivo | Linhas que entram | Teto |
|---|---:|---:|
| `app/config/crons.py` | 13 | 15 |
| `app/chamados/tests/test_contract_crons.py` | 25 | 25 |

Estimativa pelo trecho proposto. Antes do pouso, exigir RED evidenciado, defeitos plantados pegos, guarda da pirâmide, suíte do comboio, verificador Codex e leitura final opus com APROVA-DIFF. (`CLAUDE.md:20-21,331-333`, `.claude/skills/cura-e-selos/SKILL.md:43-56`, `x_1_aval.txt:17-20`)

## 6. Perguntas de lei

**Nenhuma.** A LEI-AKITA 2 manda o leitor consultar a autoridade existente. A L-110 manda certificar pelo caso da regra. A skill de crons estabelece a corrente por arquivo de conclusão. As três sustentam a cura. (`CLAUDE.md:14-16,38-45`, `app/docs/LEIS.md:138`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21-28`, `app/docs/LEIS-UI.md:23-25`)

Linha para o corpo do commit, conforme `CLAUDE.md:63-70` e `app/docs/GLOSSARIO.md:11`:

```text
LEI-AKITA: origem=config/crons.py::bloco_da_manha, testemunha=corrente, RED=ordem ramificada e falha da corrente, quem-mais-le=contrato da sombra e render, juizes novos=0, padrao=fonte unica
```

Os dois anexos foram consultados pelo texto fornecido. Os arquivos correspondentes estavam ausentes na raiz da cópia. A confirmação independente do hash e o estado vivo de produção ficam [nao verificado].

## 02/01 01:23 · sessao 23b6cc88f7d5 · - · - · origem=Ronald (tmux)

NK31 segue aberto. `empates()` considera todas as aplicações ativas, enquanto o juiz exige datas de vigência presentes e intervalo inclusivo. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:279-294`.

**Brief**

`leitores:`

- `app/core/views_config.py:377-390` — entrega o dia da consulta e recebe os empates.
- `app/templates/core/config/aplicacoes.html:67-84` — alerta e marca as linhas empatadas.
- `app/core/regua_cct.py:433-447` — preserva a seleção vigente para folha.

`escritores:`

- `app/core/services/aplicacao_convencao.py:100-157` — cadastro e desativação.
- `app/core/views_config.py:275-332` — grava as datas da convenção.

`decisoes:`

- Aplicação ativa vencida, futura ou sem uma das datas fica fora do empate.
- Duas aplicações ativas vigentes do mesmo nível geram um alerta, com as duas linhas marcadas.
- A view entrega hoje, pelo relógio local, ao serviço. Extrair o predicado puro do juiz, mantendo também seu uso original. `app/core/regua_cct.py:279-294`, `app/config/settings/base.py:95-97`.

RED na `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:91`: testar data vencida, futura, ausente e limites inclusivos. Plantar retirada do predicado, limites exclusivos, uso de data diferente de hoje e inclusão das linhas vencidas nos badges.

Os testes atuais dos alarmes O223 e O309 usam vigência fixa até 31/01/2028. Em 02/01/2027, devem preservar suas respostas. Fixar o relógio nos casos que dependem de hoje. `app/core/tests/test_o223_porta_humana_da_aplicacao.py:58,140-166`, `app/core/tests/test_o309_a_tela_da_aplicacao_diz_o_piso_legal.py:34,91-129`. Execução [nao verificado].

Estimativa de produto, 5 linhas em `regua_cct.py`, 4 no serviço, 3 na view e 1 no BACKLOG. Testes, 17–24 linhas. [nao verificado]. [nao verificado]

A sonda fornecida registra zero divergências e universo zero. A quantidade atual de pessoas permanece [nao verificado]. A consulta de produção proposta foi enviada ao agente principal, com contagem exclusiva de níveis, badges e pessoas associadas.

A pergunta sobre a data de referência do aviso de `app/docs/BACKLOG.md:1830` está respondida pelo aval fornecido. A seleção histórica da aplicação permanece objeto de outra obra bloqueada por lei, `app/docs/BACKLOG.md:1865`, `app/docs/RELATO.md:17810`.

## 02/01 01:22 · sessao 9e518fe9481f · O280 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 2 | proximo: corrigir a retenção quando a entrada excluída encobre uma saída recusada | onde: app/ponto/calculador/he_diaria.py:169

C = `app/ponto/calculador/`; T = `app/ponto/tests/`.

**BLOQUEIO 1 — Q-1 ainda permite que minutos recusados voltem pela semana**

- CLT, carga semanal de 2.520 min, quatro dias autorizados de 528 min. Segunda partida, grade 08–12/16–20, previsto 480, batidas 07–12/16:40–20:20, HE recusada.
- Pela L-097, os 60 min da entrada já saíram. Os 20 min após a saída continuam no trabalhado, mas não geram HE. Trabalho de segunda = 460. Semana: 460+4×528−2.520−20 = **32 autorizados**. `app/docs/LEIS.md:117`.
- Pelo código, base=440, fora=80, saldo=−40, sem_aval=40. Retido=max(0,40−60)=0. A semana responde **52 autorizados**, recuperando os 20 recusados. C/pausa_janela.py:121–126, C/he_diaria.py:129–151,169–171, C/ajustes_semanais.py:95–106.

**Q-1 a Q-5 — casos pedidos**

- Q-1: os casos originais fecham. 5×528−2.520=120; com saída tardia, 180−60=120; noite, 282,857−60=222,857; partida, 480+4×528−2.520=72. Contas da regra reproduzidas pelo código. C/he_diaria.py:169–171, T/test_v3_ajustes_semanais.py:126–142.
- Q-2: 5×480÷6=400. A entrada excluída deixa zero trecho físico pendente, preservando o descanso. C/noturno.py:117, C/ajustes_semanais.py:122–124,161, T/test_v3_ajustes_semanais.py:143.
- Q-3: 540−60=480 à espera da dobra, em ambas as rubricas, estado `consulta`. Com indenização indeterminada, valor vazio e consulta preservada. C/he_diaria.py:105–110, C/fechamento.py:59–67, T/test_o280_fechamento.py:193–199.
- Q-4: saída às 07h, 480−420=60, todos noturnos. Saída às 09h, 600−420=180, repartidos em 120/120 e 60/60. Sem trecho atribuível, sai `duvida`. C/he_diaria.py:172–177, C/fechamento.py:64–65, T/test_o280_fechamento.py:200–209.
- Q-5: 360 min na base ou 390 reais, piso de pausa 15 ou 60. A quantidade fica indeterminada e o reflexo conserva `consulta`. C/intrajornada.py:30–47, C/ajustes_semanais.py:81–85, C/fechamento.py:39,93.

**Tentativas adicionais de derrubar**

- Duas jornadas: a retenção recebe os blocos de cada jornada separadamente. Sem classificação individual, a porta mensal devolve dúvida. C/noturno.py:87–99, C/fechamento.py:138.
- Entrada tolerada: 07:57 e saída 17:52, grade 08–17:48. Dos sete minutos tolerados, só quatro existem no trabalho. Semana: 124−4=120. C/noturno.py:108–116, C/ajustes_semanais.py:35–37.
- Hora reduzida: CCT, partida 10–14/18–22, entrada 09h e saída 23h recusadas. Sem aval=60+60×8/7=128,571. Retido=68,571 legais, correspondentes a 60 de relógio. A subtração conserva a unidade usada na própria conta. C/he_diaria.py:129–151,169–171.
- Pontas: a segunda retenção trabalha sobre a diferença física; a pausa já saiu. Trechos encostados são unidos. A retenção não pode ultrapassar os trechos disponíveis. C/he_diaria.py:62–67,167–171, C/pausa_janela.py:22–26.
- Esperas: normal reparte HE50+HE100; folga comum concentra na própria rubrica; feriado e folga-feriado concentram em HE100. O subconjunto feriado é repetido deliberadamente. Nenhuma soma conjunta dessas duas chaves encontrada nos leitores desta volta. C/he_diaria.py:77–79, C/ajustes_semanais.py:118–124, C/fechamento.py:114.
- `hes[0]`: grupos vazios saem antes. Cada grupo restante acrescenta um HE. Quantidade indeterminada impede resposta definitiva do dia. C/noturno.py:65–72,96–119.
- Mês: a espera noturna indeterminada altera o estado de rubrica já sem valor. Nos caminhos examinados, nenhum valor anteriormente respondido desaparece. C/he_diaria.py:80,174–177, C/fechamento.py:59–67.
- 12x36 preservada: 14×660=9.240; dobra de 660 quando cadastrada. C/ajustes_semanais.py:19–23, T/test_o280_fechamento.py:86–91.

**Propriedades e teto**

- Conhecido e espera são somados por rubrica. Repetição, inversão dos insumos e independência do previsto têm controles escritos. C/fechamento.py:43–46, T/test_o280_fechamento.py:57–65,214–218, T/test_v3_noturno_dos_julgados.py:166–168.
- Teto conferido pelo patch fornecido: **35/35 produto, 43/45 testes**. Os dois hunks de testes apenas acrescentam casos, sem alterar expectativas antigas. Numstat independente [nao verificado]. [nao verificado]

**FILA 2**

1. Q-5: dois dias com consulta indeterminada repetem a causa literal na semana. As causas datadas permanecem, e o estado continua `consulta`. C/ajustes_semanais.py:81–93,163.
2. FAMILIA: parcela de espera inferior a um segundo pode desaparecer na passagem ao mês. C/fechamento.py:66–67.

Veredito por leitura e contas manuais. Execução da pista, hash independente e ocorrência em produção [nao verificado].

## 02/01 01:22 · sessao f7d37d6a5e3f · - · - · origem=Ronald (tmux)

**NE2 continua aberto.** `app/escala/services/fase_na_tela.py:25` repete a conta de `app/escala/models.py:1236`.

- Extrair `EscalaColaborador.teto_da_ancora(hoje, data_inicio=None)` junto de `recusa_ancora_futura` e fazer ambos os caminhos consultarem esse método. São 6–7 linhas de produto estimadas, com alteração necessária em `models.py`, sem alteração de campos ou motor. `app/escala/models.py:1208-1243`, `app/escala/services/fase_na_tela.py:23-38`.
- Preservar a leitura de relógio em `recusa_ancora_futura`, coberta pela catraca em `app/ponto/tests/test_cadastro_futuro_c5e.py:344,363`.
- A porta do vínculo e o comando retroativo já consultam esse juiz. `app/colaboradores/services/vinculo.py:178`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:185`.
- O chat também consulta a porta. `app/colaboradores/services/troca_pelo_chat.py:58,72`.
- Teste vermelho novo, estimado em 8–10 linhas, substitui o teto por uma data sentinela dois dias após hoje e verifica separadamente que `ancora_da_marcacao` a devolve e `recusa_ancora_futura` a aceita. As duas cópias atuais falham nesse experimento, por inspeção. `app/escala/services/fase_na_tela.py:23-38`, `app/escala/models.py:1232-1243`.
- Defeitos plantados voltando à fórmula independente em cada leitor devem ser detectados pelo teste novo. Teto sempre hoje e teto exclusivo são cobertos pelos casos existentes. `app/escala/tests/test_ancora_no_futuro.py:29-64`.
- Medida fornecida indica equivalência lógica, universo absoluto [nao verificado]. A consulta agregada e o censo detalhado foram enviados ao agente principal.
- Nenhuma pergunta de lei pendente. `app/docs/LEIS-UI.md:23-29`, `app/docs/LEIS.md:162`, `app/escala/models.py:1221-1230`.

## 02/01 01:21 · sessao 0aca378e1314 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: RED-CERTO pelo Code e segunda volta para T6 | onde: app/templates/colaboradores/partials/_gaveta_posto_script.html:43

Diff entregue na cópia, com HEAD em `4c8034c50d54daa982c3244e82ba6e58350415f7`.

### Decisões

| Decisão | Entrega |
|---|---|
| G1 | Moldura da ficha aplicada ao Posto, título, foco e rolagem. `app/templates/core/_drawer_generico.html:16,40,108` e `app/static/css/hasner-ponto.css:440,488`. |
| G2 | Editar no alto e Desativar/Reativar em Dados. `app/templates/colaboradores/partials/painel_posto.html:14,32,137`. |
| G3 | Equipe e Semana com `hx-table-modelo`. Dados com `colab-dados` e mapa. `painel_posto.html:57,108,125` e `_posto_semana.html:20`. |
| G4 | Atributos `data-*` conferidos contra a BASE. Escritores preservados em `app/colaboradores/views.py:799,857,1066,1094`. |
| G5 | T1 a T5 construídos. T6 fica na segunda volta. |
| G6 | Separação dos trechos para os dois commits indicada abaixo. | [nao verificado]

### Tetos

Contagem de linhas adicionadas por `git diff --numstat HEAD`.

| Grupo | Produto | Teste | [nao verificado]
|---|---:|---:|
| Peça visual | 59/90 | 110/110 |
| T1 a T5 | 20/20 | 30/30 |
| **Total** | **79/110** | **140/140** |

### Trechos do commit dos defeitos [nao verificado]

| Defeito | Produto | RED |
|---|---|---|
| T1 | `painel_posto.html:99` | `test_gaveta_do_posto.py:234` |
| T2 | `gaveta_posto.py:63`, `_posto_semana.html:13,15` | `test_gaveta_do_posto.py:527` |
| T3 | `_postos_tabela.html:24,25` | `test_gaveta_do_posto.py:197` |
| T4 | `painel_posto.html:2,32`, `views.py:927,935,940,1034,1061,1071,1072,1083`, `posto_form.html:8,17,134` | `test_gaveta_do_posto.py:201` |
| T5 | `_gaveta_posto_script.html:186` | `test_smoke_gaveta_do_posto.py:383` |

Em T4, usei `next_para` e o envelope da casa para Editar. O toggle resolve a origem pelo `destino_volta` com `da_pagina_pai=True` (`app/colaboradores/views.py:1083`).

### Dez mutantes para plantar

| Mutante | Teste que deve morrer | [nao verificado]
|---|---|
| 1. Retirar a rota do Posto da opção de moldura. | `test_smoke_gaveta_do_posto.py:112` |
| 2. Retirar o Posto da regra móvel. | `test_smoke_gaveta_do_posto.py:121` |
| 3. Devolver Editar à aba Dados. | `test_smoke_gaveta_do_posto.py:117` |
| 4. Retirar a condição de permissão de Editar. | `test_smoke_gaveta_do_posto.py:123` |
| 5. Remover `hx-table-modelo` da Equipe. | `test_smoke_gaveta_do_posto.py:119` |
| 6. Restaurar a promessa falsa sobre a escala. | `test_gaveta_do_posto.py:233` |
| 7. Restaurar as setas incondicionais. | `test_gaveta_do_posto.py:523` |
| 8. Aceitar GPS com latitude isolada. | `test_gaveta_do_posto.py:183,197` |
| 9. Restaurar o destino fixo de Editar e toggle. | `test_gaveta_do_posto.py:201` |
| 10. Apagar o `dizer` anterior à releitura. | `test_smoke_gaveta_do_posto.py:374,383` |

### AVISO — saldo da primeira volta

- **T6** ficou fora pelo teto adicional esgotado. `_gaveta_posto_script.html:43`.
- **T4** preserva os filtros presentes no endereço. A seleção exclusiva em memória da Gestão de campo ainda precisa de tratamento. `_supervisores_script.html:475`.
- A cena de 20/01/2027 cobre a aparência nas duas portas e cascas. As provas funcionais existentes de Pôr, Tirar e supervisor continuam disponíveis, mas a sequência inteira nessa nova data permanece [nao verificado].

A conferência estática de Python, dos atributos e dos blocos de template passou. JavaScript, navegador, suíte, RED e mutantes [nao verificado]. A certificação fica com o Code e o verificador. [nao verificado]

**LEI-AKITA:** origem=app/templates/colaboradores/partials/painel_posto.html:14, testemunha=app/templates/core/_drawer_generico.html:16 e app/core/respostas.py:80, RED=app/core/tests/test_smoke_gaveta_do_posto.py:79, quem-mais-le=Postos e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

## 02/01 01:21 · sessao 2b41d42813cc · - · - · origem=Ronald (tmux)

PA10 continua aberto. `app/pautas/views.py:58` repete a condição sobre pauta feita; o escritor decide autoria e estado em `app/pautas/services.py:329-334`.

Extrair a recusa para função comum no próprio service preserva as mensagens e o cancelamento idempotente. A view consulta essa função e o botão continua consumindo seu resultado em `app/templates/core/_copiloto.html:433-440`. Estimativa de 10 linhas de produto e 12 de teste [nao verificado].

Os testes existentes de autoria, estado, renderização e clique permanecem válidos. O RED novo deve forçar uma recusa pelo juiz compartilhado e provar que tanto a oferta quanto o POST a respeitam. `app/pautas/tests/test_selo_p2b_vivas.py:147-163`, `app/pautas/tests/test_selo_p2b_render.py:47-62`, `app/pautas/tests/test_smoke_clique_pauta_cancelar.py:147-167`.

A diferença lógica no universo oferecido é zero, pois a listagem já restringe às pautas próprias e não canceladas. Quantidade de pautas e pessoas em produção [nao verificado]. `app/pautas/services.py:368-372`.

A L2 e a L4 respondem à questão de lei, em `app/docs/LEIS-UI.md:23-29,39-49`. Nenhuma pergunta pendente para PA10.

_3337 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
