# CODEX-ESTADO

> Ultima resposta processada: **02/01/2027 01:45** · publicado em **02/01/2027 01:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 02/01 01:16 · sessao 8d8f445f3ee1 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor Codex, lote 4 | onde: mensageria/nucleo/ferramentas.py:176

## 1. Mapa dos quatro lugares

Os quatro lugares continuam abertos.

| Lugar | Conta atual | Juiz que deve consultar |
|---|---|---|
| NC4 2/3 — seleção do lote | `mensageria/nucleo/ferramentas.py:195-218` | `app/chamados/services/validacao.py:1586-1611` |
| NC4 3/3 — número do lote | `mensageria/nucleo/ferramentas.py:1533-1543` | `app/chamados/services/validacao.py:1604-1611` |
| AP20 — opções do aplicativo | `app/api/views.py:2520-2527` | `app/chamados/services/disputa_emissao.py:1616-1645` |
| AP28 — código do Domínio vazio | `app/api/views_mensageria.py:1297-1299` | `app/colaboradores/services/cadastro.py:84-97` |

**Já curados:**

- A Central consulta diretamente o juiz do lote em `app/chamados/views_cobrar.py:401-414,470-478`.
- A confirmação pelo copiloto recompõe o lote canônico antes de pedir o sim, respeitando as pessoas visíveis. `app/core/views_ia.py:143-162`.
- A porta separada de cadastro pendente também consulta o juiz de cadastro. `app/api/views_mensageria.py:1717-1735`.

O comando manual NC4 1/3 está fora deste lote pelo aval fornecido. Seu arquivo, `app/chamados/management/commands/validar_classe_a.py`, está ausente da cópia. O destino desse comando está [nao verificado].

Os anexos locais solicitados também estão ausentes. As referências a eles abaixo correspondem ao texto fornecido na pergunta. A confirmação independente do hash está [nao verificado], pois a cópia não contém o repositório Git.

## 2. NC4 — o lote e o número

### O erro

Há duas ordens distintas:

- Seleção do lote por chegada da resposta, usando `respondida_em, pk`. `app/chamados/juizes.py:1998-2003`.
- Apresentação das perguntas por dia do evento e ID. `app/chamados/services/ordem_perguntas.py:1-3`.

O juiz seleciona as primeiras 200 perguntas da classe A na ordem de chegada. A Central ordena visualmente as perguntas depois dessa seleção. `app/chamados/services/validacao.py:1583-1611`, `app/chamados/views_cobrar.py:470-478`.

A API entrega os itens na ordem de apresentação. O robô usa essa ordem para escolher seu lote e, em outra função, conta todas as perguntas A sem aplicar o limite. `app/api/views_mensageria.py:558-566`, `mensageria/nucleo/ferramentas.py:195-218,1533-1543`.

Exemplo com 201 perguntas A:

| Resposta | Hoje | Depois |
|---|---|---|
| Referências propostas pelo robô | Primeiras 200 por dia | Primeiras 200 por chegada |
| Número na proposta | 200 | 200 |
| Número quando perguntam quantas pode validar | 201 | 200 |

O caso de ordem invertida já existe em `app/chamados/tests/test_fila_validar_lote.py:465-520`.

### Contrato da API

Proposta de extensão aditiva do JSON de `app/api/views_mensageria.py:564-590`:

| Campo | Hoje | Depois |
|---|---|---|
| `total` | Número dos itens | Total do juiz |
| `resumo.por_classe` | `Counter` local | Contagem do juiz, omitindo classes vazias |
| `itens` | Lista por dia do evento | Mesma lista, mesma ordem |
| `lote.refs` | Ausente | `refs_lote` |
| `lote.elegiveis` | Ausente | Número de referências selecionadas |
| `lote.chamados` | Ausente | `chamados_lote` |
| `lote.rotulo` | Ausente | `rotulo_lote` |
| `lote.lote_parcial` | Ausente | Verdadeiro quando há mais perguntas A que as selecionadas |
| `lote.na_fila` | Ausente | Rótulo do total de perguntas e chamados |
| `lote.rotulos_fora` | Ausente | Rótulos por classe fora de A, pela contagem do juiz |
| `lote.sem_classificacao` | Ausente | Número de perguntas sem classificação, quando houver |

Fontes dos novos campos e rótulos: `app/chamados/services/validacao.py:1551-1554,1604-1611`.

Os campos atuais de cada item permanecem disponíveis com os mesmos significados:

`pergunta_id`, `disputa_id`, `colab_id`, `colaborador`, `motivo`, `pergunta`, `tipo_resposta`, `opcoes`, `resposta`, `data_evento`, `respondida_em`, `dias_esperando`, `classe`, `diferenca_min`, `hora_prevista` e `chamado_id`. `app/api/views_mensageria.py:561,574-590`.

Há um cuidado necessário com `hora_prevista`. Hoje uma escolha respondida pode devolver `null`. As respostas de hora legadas também podem trazer detalhe mesmo quando estão fora do lote. Preserve ambos os casos. `app/chamados/juizes.py:2165-2211,2271-2288`.

### Onde mora o robô

Está neste repositório, em serviço separado.

- Cliente HTTP — `mensageria/nucleo/core_client.py:42-53`.
- Proposta — `mensageria/nucleo/ferramentas.py:176-221`.
- Contagem — `mensageria/nucleo/ferramentas.py:1526-1545`.
- Serviço separado — `docker-compose.mensageria.yml:2-14`.

**Ordem de implantação.** API primeiro, robô depois. O robô antigo continua lendo `total` e `itens` e ignora as chaves novas. A confirmação continua pela porta canônica. `mensageria/nucleo/ferramentas.py:194-221,1532-1543`, `app/core/views_ia.py:153-162`.

No robô novo, se faltar o bloco canônico do lote, devolver erro, sem número inventado e sem referências de proposta. A resposta deve dizer que não sabe quantas entram agora. O ponto compartilhado das duas conversas está em `mensageria/nucleo/copiloto.py:640-660`.

Sem referências, o serviço não encaminha proposta de validação ao core. `mensageria/nucleo/views.py:154-158`.

## 3. Consultas com 200 perguntas

Hoje a API chama o classificador geral e o classificador do lote para cada pergunta. `app/api/views_mensageria.py:559-560`.

Para 200 perguntas de hora legível que precisam calcular a distância ao marco:

| Operação | Hoje | Depois |
|---|---:|---:|
| Leituras de `delta_da_resposta` | 400 | 200 |
| SQL desse trecho, quando depende de escala e tipo de escala | 800 | 400 |
| SQL desse trecho, quando procura escala e não encontra | 400 | 200 |
| SQL adicional da grade, quando o marco já está disponível no chamado | 0 | 0 |

Cálculo derivado de `app/chamados/juizes.py:2117-2141,2165-2185` e `app/chamados/services/validacao.py:1527`.

O total SQL do endpoint com 200 perguntas reais está [nao verificado]. Depende também da refundamentação de perguntas vivas, dos marcos e da consulta de batidas próximas. `app/chamados/juizes.py:1998-2003`, `app/chamados/services/validacao.py:1534-1548`.

O construtor deve registrar o antes e depois com uma fixture fixa de 200 perguntas.

## 4. AP20 — opções do aplicativo

A porta de resposta já consulta o juiz antes da trava e sobre a linha relida depois da trava. `app/chamados/services/disputa_emissao.py:1659,1686`.

| Tipo | Regra atual da porta de resposta | O aplicativo recebe hoje |
|---|---|---|
| `escolha` | String igual à opção, ou igual ao `valor` do dicionário | Todas as opções gravadas |
| `hora` | Escape admitido pelo catálogo ou formato `HH:MM`. Recusa `OUTRO_MOTIVO` | Tudo, exceto dicionário com `valor=OUTRO_MOTIVO` |
| `posto_dropdown` | ID convertido em inteiro e presente nas opções | Todas as opções gravadas |
| `escala_dropdown` | ID convertido em inteiro e presente nas opções | Todas as opções gravadas |
| `data_hora` | Prefixo de data e hora conforme a expressão regular atual | Todas as opções gravadas. O catálogo normalmente não oferece opções |

Fontes: `app/chamados/services/disputa_emissao.py:1621-1645`, `app/api/views.py:2520-2527`, `app/chamados/catalogo/respostas.py:21-25`, `app/chamados/catalogo/perguntas.py:118-121`.

Os quatro tipos com opções no catálogo são escolha, hora, posto e escala. `app/chamados/catalogo/perguntas.py:42-62,123-139`, `app/chamados/services/disputa_emissao.py:352-365`.

A cura cabe dentro de `_opcoes_servidas`. Extrair `id`, `valor` ou a string, normalizar como faz o POST e perguntar a `_resposta_invalida_para`. Devolver o objeto original de cada opção aceita, na ordem original. `app/api/views.py:2520-2527,2629-2639`.

A existência de listas legadas misturando dicionários e strings na produção está [nao verificado]. O juiz atual de escolha pressupõe a forma determinada pela primeira opção. `app/chamados/services/disputa_emissao.py:1621-1625`.

## 5. AP28 — código do Domínio

A API usa:

```python
base.filter(Q(codigo_dominio__isnull=True) | Q(codigo_dominio=''))
```

`app/api/views_mensageria.py:1297`.

O juiz usa ausência literal ou texto vazio depois de `strip()`. `app/colaboradores/services/cadastro.py:84-97`.

A solução enxuta é consultar `pendencias_do_colaborador(c)` para encontrar a pendência `codigo_folha`. Contar a lista resultante e exibir os primeiros 20 pela ordem atual de empresa e nome. O recorte continua sendo empregados ativos, não isentos de ponto, das empresas consultadas. `app/api/views_mensageria.py:1292-1310`.

| Código | Resultado esperado |
|---|---|
| `""` | Pendente |
| `"   "` | Pendente |
| Tabulação e quebra de linha | Pendente |
| `" 9001 "` | Preenchido |
| `"ABC"` | Preenchido |

A verificação de conteúdo numérico é outra pergunta já existente no cadastro. `app/colaboradores/services/cadastro.py:53-60,84-97`.

## 6. Compatibilidade e impacto

O contrato do aplicativo mantém as chaves JSON, tipos, IDs, rótulos e objetos das opções aceitas. A alteração está no conteúdo de `opcoes`. `app/api/views.py:2540`.

A versão antiga do aplicativo pode continuar usando esse contrato. O funcionamento no APK instalado está [nao verificado]. O código Android está em outro repositório, conforme `app/docs/CORTES.md:1959`.

**Medida do anexo fornecido:**

| Lugar | Comp. 12/2026 | Comp. 01/2027 |
|---|---:|---:|
| NC4 2/3 | 24 pessoas, 48 dias | 33 pessoas, 45 dias |
| NC4 3/3 | 16 pessoas, 47 dias | 47 pessoas, 71 dias |
| AP20 | 0 diferenças, 267 iguais | 0 diferenças, 279 iguais |

`x_2_lista_3112.md:20-21,35`.

AP28 teve zero diferenças em dois casos comparados. `x_2_lista_3112.md:38`.

A união das pessoas afetadas pelos dois lugares NC4 está [nao verificado].

Não é necessário editar `models.py`, `app/ponto` ou `app/folha`. As correções entram nos leitores da API e do robô, usando as autoridades já existentes. O aval limita este lote a essas mudanças. `x_1_aval.txt:9,19`.

## 7. Outros leitores e testes existentes [nao verificado]

| Teste ou selo | Resultado esperado na construção | [nao verificado]
|---|---|
| `mensageria/nucleo/tests/test_proposta_lote.py:30-88` | Atualizar fixtures que ainda entregam somente itens e retiram o teto do robô |
| `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22` | Atualizar fixture para o contrato canônico |
| `app/chamados/tests/test_fila_validar_lote.py:465-520` | Retirar o mock do classificador geral removido da API e conferir as referências devolvidas pela porta |
| `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:767-775` | Preservar a ordem de apresentação |
| `app/api/tests/test_api_mensageria_validar.py:47-98` | Preservar token, campos, classificação, privacidade e GET |
| `app/api/tests/test_hx_api_chamado_vivo.py:59-72` | Preservar FALTA_DIA e a retirada de OUTRO_MOTIVO |
| `app/chamados/tests/test_e3_app_orm.py:88-104` | Preservar a opção válida e as âncoras |
| `app/api/tests/test_responder_valor.py:37-55` | Preservar respostas de escolha em dicionário e string |
| `app/api/tests/test_f2_teto_consultas_app.py:48-60` | Preservar a igualdade do número de consultas com uma e cinco perguntas |
| `app/api/tests/test_api_mensageria_pend_cadastro.py:21-40,76-91` | Preservar o contrato de cadastro e o selo de adesão |

Os três primeiros grupos necessitam de atualização. Os resultados efetivos da execução estão [nao verificado].

Há testes AST isolados da função da API. Conservar o retorno imediato para opções vazias, antes do import local do juiz. Isso permite manter esses testes sem editar `app/ponto`. `app/chamados/tests/test_ordem_historico_resolver.py:20,29-45`, `app/ponto/tests/test_resolver_passa_na_frente.py:225-240,292`.

A guarda da pirâmide desta cópia tem apenas FE05 registrado no passivo de recálculo. Sua baixa pertence ao lote de férias. `app/core/juizes.py:2127-2131`, `app/core/tests/test_piramide_dos_juizes.py:166-172`.

---

# 8. BRIEF PARA O CONSTRUTOR

**OBRA:** PIRAMIDE-DOS-JUIZES  
**LOTE:** 4  
**PAPEL:** construir  
**PADRÃO:** juiz único  
**TETO:** 40 linhas de produto, 90 de teste, duas voltas. `x_1_aval.txt:18`. [nao verificado]

### Construção

1. Fazer `api_mensageria_validar` consultar `fila_validar_classificada` uma vez. Serializar os detalhes já classificados pelo juiz e acrescentar o bloco `lote`. Preservar a ordenação dos itens para apresentação. `app/api/views_mensageria.py:537-590`.
2. Para preservar os detalhes legados, permitir que o juiz complete o delta para a API nos retornos antecipados C e D, onde ele ainda não foi calculado. A Central mantém o cálculo sob demanda. Preservar também o `null` da hora prevista da escolha respondida. `app/chamados/services/validacao.py:1513-1548,1586-1599`.
3. Fazer as duas ferramentas do robô lerem os números, referências e rótulos recebidos, traduzindo apenas os nomes das classes. Sem contrato completo, devolver erro e responder que não sabe. Retirar o teto local. `mensageria/nucleo/ferramentas.py:53,176-221,1526-1545`.
4. Fazer `_opcoes_servidas` perguntar ao juiz da resposta pelo valor normalizado de cada opção. `app/api/views.py:2520-2527`.
5. Fazer `_cadastro_incompleto` consultar a pendência `codigo_folha` pelo juiz, preservando recorte, ordenação e limite. `app/api/views_mensageria.py:1289-1310`.

### leitores:

```text
app/api/views_mensageria.py:537 — fila de validação do robô
app/chamados/views_cobrar.py:387 — proposta da Central
app/chamados/views_cobrar.py:458 — prévia do lote
app/core/views_ia.py:131 — confirmação canônica da proposta
mensageria/nucleo/core_client.py:42 — cliente HTTP da fila
mensageria/nucleo/ferramentas.py:98 — consulta individual
mensageria/nucleo/ferramentas.py:176 — proposta de lote
mensageria/nucleo/ferramentas.py:1526 — contagem do lote
mensageria/nucleo/copiloto.py:216 — instrução da conversa
mensageria/nucleo/views.py:154 — encaminhamento da proposta
app/api/views.py:2492 — perguntas do aplicativo
app/api/views.py:2540 — opções de cada pergunta
app/chamados/views.py:1474 — resposta pela web
app/api/views_mensageria.py:1289 — pendências de cadastro
app/api/views_mensageria.py:1717 — cadastro pendente pelo juiz
app/colaboradores/views.py:1646 — pendências na tela de cadastro
mensageria/nucleo/core_client.py:419 — cliente das pendências
mensageria/nucleo/ferramentas.py:1361 — apresentação das pendências
app/folha/export.py:1066 — leitura do código do Domínio
app/folha/services/rescisao_txt.py:116 — leitura do código do Domínio
app/core/juizes.py:1014 — inventário histórico
app/core/tests/test_piramide_dos_juizes.py:166 — guarda de recálculo
app/api/tests/test_contract_mensageria_le_o_juiz.py:141 — selo de leitores
```

Documentos relacionados: `mensageria/nucleo/PROMPT_GERADO.md:23`, `app/docs/LEIS-UI.md:12-29`, `app/docs/BACKLOG.md:1979,2436,2744`.

### escritores:

```text
app/core/views_ia.py:245 — guarda da proposta na sessão
app/core/views_ia.py:186 — aplicação da proposta confirmada
app/chamados/views_cobrar.py:345 — validação em lote
app/chamados/views_cobrar.py:497 — validação pela tela
app/chamados/services/validacao.py:1269 — executor canônico
app/api/views.py:2591 — resposta pelo aplicativo
app/chamados/services/disputa_emissao.py:1648 — escritor da resposta
app/colaboradores/services/colaborador.py:140 — gravação de campos
app/colaboradores/services/colaborador.py:156 — gravação cadastral
```

### decisoes:

- R-1. Com 201 respostas A em ordem invertida de dia e chegada, o lote contém as primeiras 200 por chegada. `app/chamados/juizes.py:2003`, `app/chamados/services/validacao.py:1606`.
- R-2. O número informado é 200 e o rótulo conta os chamados distintos dessas mesmas 200 perguntas. `app/chamados/services/validacao.py:1606-1611`.
- R-3. Cada pergunta é classificada pelo juiz do lote uma única vez, preservando seus detalhes de apresentação. `app/chamados/services/validacao.py:1597-1599`.
- R-4. Sem resposta canônica do lote, o robô informa indisponibilidade e não apresenta proposta. `mensageria/nucleo/copiloto.py:133-136`, `mensageria/nucleo/views.py:154-158`.
- R-5. A pergunta de escolha oferece todas as opções aceitas pela guarda de escolha. `app/chamados/services/disputa_emissao.py:1621-1625`.
- R-6. A pergunta de hora retira OUTRO_MOTIVO inclusive legado e conserva horários e escapes admitidos. `app/chamados/services/disputa_emissao.py:1627-1634`.
- R-7. Posto e escala oferecem as opções cujos IDs são aceitos pela guarda. `app/chamados/services/disputa_emissao.py:1638-1645`.
- R-8. Opções legadas de data e hora seguem exatamente a expressão regular da porta. `app/chamados/services/disputa_emissao.py:1635-1637`.
- R-9. Código do Domínio composto somente de espaços aparece na quantidade e lista de pendências. `app/colaboradores/services/cadastro.py:84-97`.

### Testes vermelhos [nao verificado]

- **T1:** 201 perguntas A com ordem de chegada inversa à apresentação devem produzir as mesmas 200 referências e o mesmo rótulo da Central. `app/chamados/tests/test_fila_validar_lote.py:465-520`.
- **T2:** A classificação e o delta de uma hora legível são calculados uma vez, preservando os detalhes de escolha e hora legada. `app/api/tests/test_api_mensageria_validar.py:83-98`.
- **T3:** O robô recebe itens e um lote canônico propositalmente diferentes e repete apenas o lote recebido. `mensageria/nucleo/tests/test_proposta_lote.py:40-54`.
- **T4:** API antiga sem o bloco `lote` produz indisponibilidade nas duas ferramentas, sem pedido de sim. `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22`.
- **T5:** Escolha preserva opções textuais e dicionários válidos e retira opções cuja resposta normalizada é recusada. `app/api/tests/test_responder_valor.py:37-55`.
- **T6:** Hora retira OUTRO_MOTIVO em string e dicionário, conservando FALTA_DIA e horários legais pela guarda. `app/api/tests/test_hx_api_chamado_vivo.py:59-72`.
- **T7:** Posto preserva ID válido e retira opção sem ID ou ID recusado. `app/chamados/services/disputa_emissao.py:1638-1645`.
- **T8:** Escala preserva ID válido mesmo quando o nome ou rótulo é diferente. `app/chamados/services/disputa_emissao.py:1638-1645`.
- **T9:** Data e hora legada conserva opção aceita pelo formato atual e retira a recusada. `app/chamados/services/disputa_emissao.py:1635-1637`.
- **T10:** Código vazio, espaços e tabulação entram na pendência, enquanto códigos preenchidos ficam fora. `app/api/tests/test_api_mensageria_pend_cadastro.py:43-74`.

### Oito defeitos a plantar

| Defeito | Teste que deve pegar | [nao verificado]
|---|---|
| Escolher as referências pela ordem dos itens apresentados | T1 |
| Retornar 201 elegíveis quando o lote contém 200 | T1 e T3 |
| Reintroduzir o segundo classificador | T2 |
| Recalcular o lote quando faltar a resposta canônica | T4 |
| Voltar a filtrar somente OUTRO_MOTIVO em dicionário | T6 |
| Julgar dropdown pelo nome ou `valor` | T7 e T8 |
| Retirar também opções boas para simplificar o filtro | T5, T6 e T9 |
| Voltar a considerar vazio apenas `null` e `""` | T10 |

### Estimativa de linhas

Estimativa de planejamento, ainda [nao verificado] por diff real.

| Produto | Linhas que entram |
|---|---:|
| `app/chamados/services/validacao.py` | 4 |
| `app/api/views_mensageria.py` — NC4 e AP28 | 16 |
| `mensageria/nucleo/ferramentas.py` | 10 |
| `mensageria/nucleo/copiloto.py` | 2 |
| `app/api/views.py` | 8 |
| **Total** | **40/40** |

| Testes | Linhas que entram | [nao verificado]
|---|---:|
| `app/chamados/tests/test_fila_validar_lote.py` | 7 |
| `app/api/tests/test_api_mensageria_validar.py` | 12 |
| `mensageria/nucleo/tests/test_proposta_lote.py` | 15 |
| `mensageria/nucleo/tests/test_contagem_do_lote.py` | 13 |
| `app/api/tests/test_hx_api_chamado_vivo.py` | 28 |
| `app/api/tests/test_api_mensageria_pend_cadastro.py` | 15 |
| **Total** | **90/90** |

O orçamento está justo. Se estourar nas duas voltas, aplicar a saída prevista no aval para o lugar que não fechou. `x_1_aval.txt:18`.

RED primeiro, oito defeitos plantados, testes do `mensageria/`, guarda da pirâmide e suíte do comboio. Atualizar o mapa dos quatro destinos e emitir o AVISO AO RONALD. `x_1_aval.txt:17-20`, 

[truncado em 20000 de 20397 caracteres]

## 02/01 01:13 · sessao 6ffe09018fb9 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | proximo: construtor lote 3, com RED dos cinco lugares | onde: app/holerite/views.py:299

## 1. Mapa dos cinco lugares

Os cinco lugares continuam abertos na cópia.

| Lugar | Conta própria de hoje | Destino |
|---|---|---|
| HL07 — gaveta | Escolhe `desta[0]`. `app/holerite/views.py:299` | Escolha comum do recibo, em `matriz.py`, obedecendo à regra de `matriz.py:154-160`. |
| HL07 — barra | Escolhe `meus[0]`. `app/holerite/matriz.py:258-262` | A mesma escolha da gaveta. |
| HL26 — download web | Escreve diretamente na sessão. `app/holerite/views.py:1447-1449` | `_carimbar_entrega`, `app/holerite/views.py:1253`. |
| HL26 — download aplicativo | Escreve diretamente `visto_em`. `app/api/views.py:1280-1281` | O mesmo `_carimbar_entrega`, com a escrita de sessão desligada. |
| HL28 — ciência aplicativo | Repete recusas, gravação e trilha. `app/api/views.py:1314-1341` | Função comum extraída de `confirmar_ciencia`, `app/holerite/views.py:1497-1525`. |

**Já curados na vizinhança:**

- O juiz do estado individual já é comum à barra e à gaveta. `app/holerite/matriz.py:455-492`.
- A prova de entrega já é comum às duas portas de ciência. `app/holerite/views.py:1463-1480`, `app/api/views.py:1321`.
- A entrega física do PDF já usa `_entregar_pdf` na web, no aplicativo e no link temporário. `app/holerite/views.py:1368-1384,1409,1460`, `app/api/views.py:1283`.
- HL27 está curado. Meus holerites consulta `entrega_comprovada` e o botão nasce habilitado quando a prova existe. `app/holerite/views.py:1199-1200`, `app/templates/holerite/meus.html:26-35`.
- HL31 saiu por lápide. O CSV foi retirado e o PDF usa a seleção comum. `app/holerite/views.py:1070,996`.

Os anexos foram considerados pelo texto fornecido. Os arquivos `x_1_aval.txt` e `x_2_lista_3112.md` não estavam disponíveis diretamente na cópia. A identidade Git do conteúdo e a existência de construtores concorrentes estão [nao verificado].

## 2. HL07 — um recibo para a pessoa

A matriz já conta pessoas distintas que possuem pelo menos um recibo sem assinatura, dentro da empresa da folha e da competência. `app/holerite/matriz.py:154-160,203`.

A gaveta e a barra carregam os recibos em ordem de `seq`, mas entregam ao juiz somente o primeiro. Se ele estiver assinado, o juiz responde `assinado`, mesmo havendo outro sem ciência. `app/holerite/views.py:265-299`, `app/holerite/matriz.py:247-262,472`.

### Resposta pela regra do aval

| Seq. 1 | Seq. 2 | Recibo da linha | Resultado |
|---|---|---|---|
| Assinado | Sem ciência, ainda sem aviso, com canal | 2 | Novo, uma pessoa sem ciência |
| Assinado | Visto, sem ciência | 2 | Lido, uma pessoa sem ciência |
| Sem ciência | Assinado | 1 | Estado do recibo 1 |
| Avisado, sem ciência | Ainda sem aviso, sem ciência | 1 | Enviado, igual a hoje |
| Assinado | Assinado | 1 | Assinado |

A precedência individual vem de `app/holerite/matriz.py:472-492`. A escolha entre recibos vem do anexo do aval, `x_1_aval.txt:8`.

**Construção:** extrair em `matriz.py` uma função que receba a lista já ordenada, escolha o primeiro sem ciência usando `_tem_ciencia`, e devolva o primeiro quando todos estiverem assinados ou `None` quando a lista estiver vazia. Chamá-la nos dois lugares. `app/holerite/matriz.py:258-262,495-499`, `app/holerite/views.py:299`.

A barra precisa pendurar `_tem_webpush` no colaborador da **instância escolhida**. Cada recibo pode carregar uma instância diferente por `select_related`. Deixar o carimbo em `meus[0]` quando o escolhido for outro provoca consulta adicional ao banco. `app/holerite/matriz.py:250-262`, `app/core/canal.py:19-30`.

### Cada consumidor da escolha

- Estado, contagem e objeto `holerite` da linha. `app/holerite/views.py:305-312`.
- Data do filtro de aviso/publicação. `app/holerite/views.py:407-411`.
- Chips, quantidade filtrada e total a enviar. `app/holerite/views.py:455-472,501-528`.
- Data do próximo lembrete na linha que falhou. `app/holerite/views.py:320-333`.
- Datas, estado e botão de abrir PDF. `app/templates/holerite/_celula_lista.html:129-148`.
- Seleção de envio e reenvio. `app/holerite/views.py:553-584,614-618,739-746`.
- IDs gravados para envio em processo separado. `app/holerite/views.py:635-642`, `app/holerite/management/commands/enviar_holerites_em_lote.py:58-70`.
- Maço de PDFs. `app/holerite/views.py:927-938`.
- Relatório e lista de entrega, incluindo datas e QR do documento escolhido. `app/holerite/views.py:996-997,1013-1045`.
- Barra, quadrinhos e atualização depois do envio. `app/holerite/views.py:75-82,152-157,186-191,238-242,801-812`.

Todos esses consumidores recebem a cura mudando a escolha na origem.

### Texto exato para acrescentar à L3

Inserir após o parágrafo inicial de `app/docs/LEIS-UI.md:32-33`, conforme a emenda expressa do aval, `x_1_aval.txt:8`.

> A precedência da L3 vale dentro de cada recibo. Entre recibos da mesma pessoa,
> empresa da folha e mês civil, manda o primeiro sem ciência, na ordem de `seq`.
> Se todos estiverem assinados, manda o primeiro; se nenhum estiver assinado,
> também manda o primeiro. O estado, a linha, o envio e a conta de quem tem
> canal usam esse mesmo recibo.

## 3. HL26 — escritor único da entrega

Hoje existem dois fatos distintos:

| Fato | Escritores atuais | Significado |
|---|---|---|
| `SESSAO_ENTREGUES` | `views.py:1265-1267,1447-1449` | Entrega naquela sessão |
| `visto_em` | `views.py:1270-1274`, `api/views.py:1280-1281` | Primeira abertura pelo titular, persistente |

Referências completas em `app/holerite/views.py:1253-1274,1433-1449`, `app/api/views.py:1273-1281`, `app/holerite/models.py:134-137`.

A solução cabe em `_carimbar_entrega` acrescentando um parâmetro que controle a escrita na sessão. Visualizador e download web usam o comportamento de sessão existente. O download da API chama o mesmo escritor com esse parâmetro desligado. Preservar o teste de titularidade e o `UPDATE` condicionado a `visto_em__isnull=True`. `app/holerite/views.py:1265-1274,1315-1316`, `app/api/views.py:1277-1285`.

A API aceita JWT e autenticação por sessão já existente. O teste da mudança precisa incluir uma requisição JWT sem cookie, pois os selos atuais usam `force_login`. `app/config/settings/base.py:33-45,57`, `app/holerite/tests/test_selo_api_ciencia.py:80-85`.

### Quem lê os carimbos

| Leitor | Efeito esperado |
|---|---|
| `app/holerite/views.py:1478-1480` — prova de entrega | Download web do titular passa a sobreviver ao encerramento da sessão. |
| `app/holerite/views.py:1200` — Meus holerites | Botão de ciência continua disponível depois de novo login. |
| `app/holerite/views.py:1503` — ciência web | Aceita a prova persistente gravada pelo download. |
| `app/api/views.py:1321` — ciência aplicativo | Pode ler a entrega web do mesmo titular. |
| `app/holerite/matriz.py:474-475` — estado | Recibo baixado ainda sem ciência passa a `lido`. |
| `app/templates/holerite/_celula_lista.html:139` — linha | Passa a exibir a data do primeiro visto. |
| `app/holerite/servicos.py:103-105` — reenvio | Passa a pular o recibo já baixado. |

### O lembrete que efetivamente deixa de sair

**É o reenvio pelo DP, com `so_nao_lidos=True`.** A porta `reenviar_filtro` passa essa opção ao serviço e ao job. O serviço incrementa `ja_leu` e pula o recibo com `visto_em` preenchido. A trava restante é de 24 horas. `app/holerite/views.py:734-746`, `app/holerite/servicos.py:103-108`, `app/holerite/tests/test_selo_verbos.py:125-150`.

Há uma diferença relevante no aviso do aval. O lembrete automático de **ciência** continua elegível mesmo após a leitura, porque exige ausência de assinatura, intervalo, teto e token FCM. Também existe o caminho de recuperação do token que voltou. Nenhum dos dois consulta `visto_em`. `app/holerite/management/commands/lembrar_holerites.py:35-56,77-84`.

O catálogo ainda declara que esse comando roda sob ordem, aguardando definição de horário. Sua execução efetiva em produção está [nao verificado]. `app/config/crons.py:1517`.

Portanto, a frase comprovável para o AVISO é **“Quem baixou pelo site deixará de receber o reenvio de holerite não lido.”** `app/holerite/servicos.py:80-82,103-105`.

## 4. HL28 — ciência por uma função só

### Recusas atuais, na ordem

| Ordem | Site | Aplicativo |
|---|---|---|
| 1 | Login obrigatório. `app/holerite/views.py:1483` | Autenticado por DRF. `app/api/views.py:1288-1289` |
| 2 | Apenas POST. `app/holerite/views.py:1484` | Apenas POST. `app/api/views.py:1288` |
| 3 | Documento inexistente, `Http404`. `app/holerite/views.py:1496` | 404, `{"erro": "Holerite não encontrado."}`. `app/api/views.py:1311-1313` |
| 4 | 403, `A ciencia e ato do titular.` | Mesmo 403 e mesma frase |
| 5 | 409, `Abra o holerite antes de confirmar a ciencia.` | Mesmo 409 e mesma frase |

As recusas de titularidade e entrega estão em `app/holerite/views.py:1497-1506` e `app/api/views.py:1314-1324`. As diferenças de formato e autenticação pertencem às portas.

A função comum deve receber o holerite carregado, o request e a indicação da origem. Ela resolve titularidade, prova de entrega, IP, aparelho, `get_or_create` e a trilha. As portas continuam devolvendo seus próprios formatos de resposta. `app/holerite/views.py:1497-1526`, `app/api/views.py:1314-1343`.

Preservar os seguintes contratos:

- IP obtido e normalizado da mesma forma nos dois caminhos e User-Agent limitado a 240 caracteres. `app/holerite/views.py:1507-1514`, `app/api/views.py:1325-1331`.
- Site: `Ciencia do holerite %s (%02d/%s) confirmada pelo titular.` `app/holerite/views.py:1517-1522`.
- Aplicativo: `Ciencia do holerite %s (%02d/%s) confirmada pelo titular no app.`, incluindo `'via': 'api'` em `depois`. `app/api/views.py:1334-1341`.
- Sucesso AJAX web e API: `ok`, `criada`, `assinado_em`. Sucesso web comum: redirect para `holerite:meus`. `app/holerite/views.py:1523-1526`, `app/api/views.py:1342-1343`.

### Duas assinaturas simultâneas

A proteção já existe. `AssinaturaHolerite.holerite` é `OneToOneField`. A unicidade, combinada com `get_or_create`, permite uma única assinatura por recibo. Somente a chamada que recebe `criada=True` emite a trilha. `app/holerite/models.py:192-202`, `app/holerite/views.py:1510-1517`, `app/api/views.py:1328-1334`.

A prova concorrente precisa verificar uma assinatura, uma trilha e o mesmo instante retornado pelas duas portas. A trilha atualmente usa `evento` em regime de melhor esforço. A unicidade física no banco de produção e o comportamento diante de falha de auditoria estão [nao verificado]. `app/core/observ.py:94-110,137-153`.

## 5. Models, dinheiro e folha

**É possível fazer o lote sem tocar `models.py`, `app/folha/`, motor ou migrations.**

Os campos e a unicidade necessários já existem. `app/holerite/models.py:134-137,192-202`.

O juiz da competência fechada para a célula consulta a existência do holerite cujo lote foi publicado. Os carimbos de leitura e ciência ficam fora desse predicado. `app/folha/export.py:792-803`.

Apesar disso, o rito de pouso é de mão única por tocar holerites. `CLAUDE.md:163-164`. Vale a leitura final com APROVA-DIFF expressamente pedida pelo aval. [nao verificado]

## 6. Outros leitores, documentos e testes [nao verificado]

- Histórico individual do DP e listagem do aplicativo mostram recibos individualmente. A escolha da gaveta fica restrita à visão logística. `app/holerite/views.py:1101-1109`, `app/api/views.py:1222-1242`.
- Confirmação do DP conta assinaturas de documentos. Sua unidade continua sendo o documento. `app/holerite/views.py:1539-1550`, `app/templates/holerite/confirmacao.html:28-32`.
- Comprovante e verificação pública leem a assinatura específica. A assinatura mantém seu identificador, data, IP e aparelho. `app/holerite/views.py:849-868,894-913`, `app/holerite/models.py:192-202`.
- Link temporário entrega o PDF e deixa trilha própria. Sua utilização como prova de primeiro visto exige decisão específica. `app/holerite/views.py:1388-1409`.
- A substituição preserva a ciência antiga. `app/holerite/models.py:138-158`, `app/holerite/servicos.py:65-70`.
- Robô do chat consumidor destes campos e implementação do cliente nativo estão [nao verificado].

### Quais testes atuais caem? [nao verificado]

Pela leitura, não encontrei expectativa existente que deva cair com a regra aprovada. Execução dos testes [nao verificado]. [nao verificado]

Especialmente:

- `test_selo_badge_viaja.py:93-112` já possui dois recibos sem assinatura, o primeiro avisado e o segundo sem aviso. Seu resultado deve continuar exatamente igual, inclusive o total a enviar de 2 e o texto do botão. `app/holerite/tests/test_selo_badge_viaja.py:256-260`.
- O orçamento da barra permanece em três consultas. `app/holerite/tests/test_selo_barra_drawer.py:74-97`.
- A leitura pelo titular deve preservar o primeiro visto, e o gestor continua sem carimbar leitura alheia. `app/holerite/tests/test_selo_matriz_dp.py:203-225`.
- Os selos de ciência web e API continuam cobrando titularidade, prova, idempotência e trilha. `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:63-144`, `app/holerite/tests/test_selo_api_ciencia.py:63-120`.
- O reenvio continua pulando quem leu e respeitando a trava. `app/holerite/tests/test_selo_verbos.py:125-150`.

---

## 7. BRIEF pronto para o construtor

**OBRA** PIRAMIDE-DOS-JUIZES — lote 3.

**Padrão** Single Writer Principle, juiz único e escritor único. `app/docs/GLOSSARIO.md:12`, `CLAUDE.md:14-16,26-30`.

**Escopo** Cinco lugares HL07, HL26 e HL28, mais a emenda da L3. Teto de 50 linhas de produto, 90 de teste e duas voltas. Fonte: anexo `x_1_aval.txt:8,22`. [nao verificado]

### leitores:

```text
app/holerite/matriz.py:154 — matriz histórica, pessoas distintas sem ciência.
app/holerite/matriz.py:262 — estado escolhido para a barra.
app/holerite/matriz.py:472 — precedência dos fatos no recibo.
app/holerite/views.py:306 — estado e contagem da gaveta.
app/holerite/views.py:309 — recibo da linha.
app/holerite/views.py:409 — data do filtro.
app/holerite/views.py:583 — seleção dos recibos para ações.
app/holerite/views.py:635 — alvo e corte do job.
app/holerite/views.py:804 — atualização da barra.
app/holerite/views.py:931 — maço de PDFs.
app/holerite/views.py:1014 — relatório e lista de entrega.
app/holerite/views.py:1027 — QR do documento selecionado.
app/holerite/views.py:1200 — disponibilidade do botão de ciência.
app/holerite/views.py:1478 — prova de entrega.
app/holerite/views.py:1549 — relatório de assinaturas.
app/holerite/servicos.py:103 — dispensa de reenvio por visto.
app/holerite/management/commands/lembrar_holerites.py:77 — lembrete de ciência.
app/api/views.py:1229 — assinatura apresentada ao aplicativo.
app/api/views.py:1321 — prova de entrega na API.
app/core/canal.py:19 — juiz do canal de push.
app/templates/holerite/_celula_lista.html:138 — data, estado e PDF da linha.
app/templates/holerite/meus.html:30 — botão de ciência.
app/folha/export.py:797 — existência de holerite publicado.
```

### escritores:

```text
app/holerite/views.py:1253 — escritor existente dos carimbos, destino do HL26.
app/holerite/views.py:1447 — escritor de sessão a substituir.
app/api/views.py:1280 — escritor de visto a substituir.
app/holerite/views.py:1510 — gravação de ciência a extrair como função comum.
app/api/views.py:1328 — gravação duplicada de ciência a retirar.
app/core/observ.py:94 — escritor existente da trilha.
app/holerite/servicos.py:113 — aviso do recibo efetivamente selecionado.
```

### decisoes:

- **H-1.** Recibos seq. 1 assinado e seq. 2 sem ciência produzem uma pessoa sem ciência na matriz, barra e gaveta, com seq. 2 na linha. `app/holerite/matriz.py:154-160,262`, `app/holerite/views.py:299`.
- **H-2.** Com dois recibos sem ciência, permanece o estado do primeiro na ordem atual; com todos assinados, permanece o primeiro. `app/holerite/views.py:265-299`, anexo `x_1_aval.txt:8`.
- **H-3.** Se o segundo recibo escolhido pertence a uma pessoa com Web Push ativo, ela aparece como alcançável, e o envio carimba esse segundo recibo. `app/core/canal.py:12-30`, `app/holerite/views.py:305,583`, `app/holerite/servicos.py:113-114`.
- **H-4.** Abrir ou baixar pelo site como titular grava o primeiro visto e a entrega na sessão, preservando a data em nova abertura. `app/holerite/views.py:1253-1274`.
- **H-5.** Baixar pelo aplicativo autenticado como titular grava o mesmo primeiro visto sem criar sessão ou cookie. `app/api/views.py:1273-1285`, `app/holerite/views.py:1270-1274`.
- **H-6.** Gestor conferindo recibo alheio deixa `visto_em` vazio. `app/holerite/views.py:1270-1274`.
- **H-7.** Recibo já baixado pelo titular fica fora do reenvio de não lidos e soma um em `ja_leu`. `app/holerite/servicos.py:103-105`.
- **H-8.** Ciência exige titularidade e prova de entrega nas duas portas; faltando uma delas, devolve respectivamente 403 ou 409. `app/holerite/views.py:1497-1506`, `app/api/views.py:1314-1324`.
- **H-9.** Ciência simultânea ou repetida produz uma assinatura, preserva os dados da primeira e emite uma trilha com a frase da porta que criou a assinatura. `app/holerite/models.py:192-202`, `app/holerite/views.py:1510-1526`, `app/api/views.py:1328-1343`.

### Testes vermelhos [nao verificado]

Vermelhos previstos pela inspeção, a evidenciar antes da cura.

- **T1:** marcar o primeiro dos dois recibos da fixture como assinado e cobrar matriz, barra, gaveta e envio do segundo recibo, incluindo o canal Web Push e o custo fixo. Base em `app/holerite/tests/test_selo_badge_viaja.py:93-112,234-260`.
- **T2:** baixar diretamente pelo site, confirmar `visto_em` persistido, reiniciar a sessão e comprovar que a ciência continua disponível. Base em `app/holerite/tests/test_selo_hb_ciencia_e_ato.py:74-96`.
- **T3:** baixar pelo site e executar o reenvio de não lidos, esperando zero pushes para aquele recibo e `ja_leu=1`. Base em `app/holerite/tests/test_selo_verbos.py:125-138`.
- **T4:** selo estrutural que conte os escritores de `visto_em`, da sessão de entrega e de `AssinaturaHolerite.objects.get_or_create`, esperando um de cada. Locais atuais em `app/holerite/views.py:1265-1274,1447-1449,1510`, `app/api/views.py:1280,1328`.

**Testes de preservação:** primeiro visto imutável, gestor sem visto, API JWT sem cookie, duas portas com as recusas exatas, trilha com frase e origem exatas e concorrência entre web e API com conexões independentes. Base em `app/holerite/tests/test_selo_matriz_dp.py:203-225`, `app/holerite/tests/test_selo_api_ciencia.py:63-120` e precedente concorrente `app/core/tests/test_ia_botoes_da_proposta.py:166-186`.

### Oito defeitos a plantar

| Mutante | Teste que pega | [nao verificado]
|---|---|
| 1. Gaveta volta a escolher o primeiro recibo sempre. | T1 — estado e recibo da linha. |
| 2. Barra volta a escolher o primeiro recibo sempre. | T1 — barra contra matriz. |
| 3. Se ambos estiverem sem ciência, escolher o último. | `test_selo_badge_viaja.py:129-139,256-260`. |
| 4. Pendurar o Web Push no primeiro recibo mesmo escolhendo o segundo. | T1 — custo fixo no caso Web Push. | [nao verificado]
| 5. Mostrar o segundo, mas enviar pelo primeiro. | T1 — conferir os carimbos dos dois recibos. |
| 6. Download web volta a gravar somente a sessão. | T2 e T3. |
| 7. Download da API passa a escrever na sessão. | Teste JWT sem cookie. | [nao verificado]
| 8. Reintroduzir o `get_or_create` próprio da API. | T4 — escritor duplicado. |

### Estimativa de linhas que entram

Estimativa de planejamento, diff ainda [nao verificado].

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/holerite/matriz.py` | 8 | |
| `app/holerite/views.py` | 25 | |
| `app/api/views.py` | 7 | |
| `app/docs/LEIS-UI.md` | 5 | |
| `app/holerite/tests/test_selo_badge_viaja.py` | | 24 |
| `app/holerite/tests/test_selo_matriz_dp.py` | | 10 |
| `app/holerite/tests/test_selo_hb_ciencia_e_ato.py` | | 10 |
| `app/holerite/tests/test_selo_api_ciencia.py` | | 34 |
| `app/holerite/tests/test_selo_verbos.py` | | 10 |
| **Total** | **45/50** | **88/90** |

A economia vem de extrair o corpo existente de ciência, conservando suas linh

[truncado em 20000 de 24812 caracteres]

## 02/01 01:11 · sessao b9103a05f0be · - · - · origem=Ronald (tmux)

NC4 confirmado na cópia.

- A seleção canônica segue `respondida_em, pk`, com teto de 200. A apresentação segue `data_evento, pk`. A API deve preservar essa apresentação e devolver as referências canônicas separadamente. `app/chamados/juizes.py:1998-2003`, `app/chamados/services/validacao.py:1583-1611`, `app/chamados/views_cobrar.py:397-414,470-478`.
- Os dois lugares do robô ainda refazem a conta. `mensageria/nucleo/ferramentas.py:176-221,1526-1545`. O código está na cópia, embora o serviço tenha implantação própria. `docker-compose.mensageria.yml:2-14`.
- A proposta sem referências não chega ao executor. `mensageria/nucleo/views.py:154-158`, `app/core/views_ia.py:137-162`.
- Preservar o detalhe antigo usando delta previamente calculado uma única vez e apenas no caminho da API. A Central mantém o cálculo sob demanda. `app/chamados/services/validacao.py:1505-1548,1586-1599`, `app/chamados/juizes.py:2165-2211,2271-2288`.
- Para 200 perguntas de hora com fallback à grade, há 400 chamadas a delta hoje e 200 depois. Com escala e tipo acessados, o trecho faz 800 consultas hoje e 400 depois. Sem escala, 400 e 200. O total do endpoint depende das perguntas e da situação de cada uma, portanto está [nao verificado]. `app/chamados/juizes.py:2117-2141,2165-2185`.
- Estimativa NC4 de 24–30 linhas de produto [nao verificado]. Ajustar o teste de ordem existente e as duas famílias de testes de mensageria. `app/chamados/tests/test_fila_validar_lote.py:465-520`, `mensageria/nucleo/tests/test_proposta_lote.py:30-88`, `mensageria/nucleo/tests/test_contagem_do_lote.py:9-22`.

Nenhuma escrita realizada.

## 02/01 01:10 · sessao 5b44b90aa7c8 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs, mutantes e suíte, seguido do Opus verificador | onde: app/ponto/calculador/he_diaria.py:169

Diff entregue na cópia, dentro dos dois tetos. Sintaxe dos seis arquivos verificada. Resultado da suíte e dos mutantes [nao verificado]. [nao verificado]

## Q-1 a Q-8

| Decisão | Construção |
|---|---|
| Q-1 | Desconta a entrada já excluída e prioriza a retenção das pontas efetivamente trabalhadas. `app/ponto/calculador/he_diaria.py:169` |
| Q-2 | O descanso do horista recebe somente os trechos físicos retidos. `app/ponto/calculador/noturno.py:117` |
| Q-3 | Retira a pausa indenizada antes de calcular a espera do feriado. Conserva a causa da consulta quando a indenização é indeterminada. `app/ponto/calculador/he_diaria.py:105` |
| Q-4 | Transporta a espera por rubrica, incluindo a parte noturna e sua eventual indeterminação. `app/ponto/calculador/he_diaria.py:174`, `app/ponto/calculador/fechamento.py:63` |
| Q-5 | Conserva a causa literal `decisão indisponível` na semana. `app/ponto/calculador/ajustes_semanais.py:81` |
| Q-6 | Vizinhos examinados abaixo. |
| Q-7 | Cinco REDs acrescentados nas classes `TestCase` existentes. `app/ponto/tests/test_v3_ajustes_semanais.py:126`, `app/ponto/tests/test_o280_fechamento.py:193` |
| Q-8 | A retenção fracionada conserva a precisão já utilizada por `sobra`. `app/ponto/calculador/he_diaria.py:64`, `app/ponto/calculador/he_diaria.py:171` |

## RED-CERTO

Vermelhos esperados na BASE, conforme leitura do código e ensaio x_7. Execução nesta cópia [nao verificado].

| RED | Vermelho na BASE | Resultado pela regra |
|---|---|---|
| Q-1 | 60 autorizados | 5 × 528 − 2.520 = **120** |
| Q-1, saída tardia | 60 autorizados | 180 de excedente − 60 retidos = **120** |
| Q-1, noturno | 214,286 autorizados | 282,857 − 60 = **222,857** |
| Q-1, partido | 12 autorizados | 480 + 4 × 528 − 2.520 = **72** |
| Q-2 | 390 de descanso | 2.400 ÷ 6 = **400** |
| Q-3 | 540 à espera | 540 − 60 = **480** |
| Q-4 | Zero de espera noturna | **60**; na convenção, 120/120 e 60/60 |
| Q-5 | `duvida` | **`consulta`**, porque o piso pode ser 15 ou 60 |

Testemunhas dos REDs Q-1 e Q-2 em `app/ponto/tests/test_v3_ajustes_semanais.py:126` e `:143`. Q-3 a Q-5 em `app/ponto/tests/test_o280_fechamento.py:193`, `:200` e `:210`.

## Q-6 — Vizinhos

Contas conferidas por leitura. Execução [nao verificado].

| Vizinho | Conta e comportamento esperado |
|---|---|
| 12x36 | 14 × 660 = 9.240 minutos. Feriado com dobra de 660. Ciclo permanece fora da apuração semanal. `app/ponto/tests/test_o280_fechamento.py:86`, `app/ponto/calculador/ajustes_semanais.py:19` |
| Folga trabalhada recusada | 2.520 + 240 − 2.520 − 240 = **0** de HE semanal. `app/ponto/calculador/he_diaria.py:101` |
| Duas jornadas | Controle existente: 630 + 420 = 1.050 trabalhados, sendo 300 noturnos na segunda jornada. Em composição com 60 de HE noturna pendente e 240 de folga pendente, cada rubrica recebe sua própria quantidade. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:136`, `app/ponto/calculador/noturno.py:118` |
| Entrada recusada e saída sem decisão | 180 − 60 efetivamente retidos = **120** de HE semanal autorizável. A porta de origem fornece uma única decisão por dia. Se decisões distintas forem artificialmente injetadas na mesma jornada, permanece a limitação preexistente da espera diária agrupada. `app/ponto/calculador/pausa_janela.py:59`, `app/ponto/calculador/he_diaria.py:87` |
| Hora reduzida na convenção | Para 60 minutos noturnos adicionais, a régua legal retém 60 × 8/7 = 68,571 minutos legais, correspondentes a 60 de relógio. `app/ponto/calculador/he_diaria.py:136`, `app/ponto/calculador/he_diaria.py:174` |
| Espera zero | HE50 = HE100 = 0. A condição com `sobra` encerra a expressão antes da divisão. `app/ponto/calculador/he_diaria.py:174` |

Ajustei a troca ensaiada para transportar as esperas por rubrica desde a origem. Isso evita que, num dia com duas jornadas, a espera noturna normal seja transportada enquanto seu total fique atribuído à folga. `app/ponto/calculador/he_diaria.py:77`, `app/ponto/calculador/noturno.py:118`, `app/ponto/calculador/fechamento.py:63`.

## Mutantes a plantar

| Decisão | Arquivo:linha | Trecho literal → troca |
|---|---|---|
| Q-1 | `app/ponto/calculador/he_diaria.py:169` | `retido = max(0,sem_aval-sum(r.fora_entrada for r in rs if r.entrada_excluida))` → `retido = sem_aval` |
| Q-2 | `app/ponto/calculador/noturno.py:117` | `for t in h.retidos` → `for t in _retidos(trabalho,janela,h.pendente_min)` |
| Q-3 | `app/ponto/calculador/he_diaria.py:107` | `trechos = _fora(trabalho,_pausa(trabalho,intra.indenizado,janela)) if feriado else trabalho` → `trechos = trabalho` |
| Q-4 | `app/ponto/calculador/he_diaria.py:177` | `pendente_noturna=espera_noturna` → `pendente_noturna=(0,0)` |
| Q-5 | `app/ponto/calculador/ajustes_semanais.py:81` | Apagar o `if (n.semana is None or n.pendente_min is None) and any('decisão indisponível' in causa for causa in n.nao_decide.values()):` e seu `causas.append('decisão indisponível')`. |
| Q-6, prioridade das pontas | `app/ponto/calculador/he_diaria.py:170` | `pontas = _retidos(_dentro(livres,ponta),janela,retido,fator)` → `pontas = ()` |

Certificação da morte de cada mutante [nao verificado].

## Teto conferido pelo `git diff --numstat`

| Arquivo | Adições |
|---|---:|
| `he_diaria.py` | 22 |
| `noturno.py` | 5 |
| `fechamento.py` | 6 |
| `ajustes_semanais.py` | 2 |
| **Produto** | **35/35** |
| `test_v3_ajustes_semanais.py` | 22 |
| `test_o280_fechamento.py` | 21 |
| **Testes** | **43/45** | [nao verificado]

`git diff --check` limpo. Novos `except` e `fallback` no diff: **0 e 0**, conforme os quatro arquivos de produto acima.

Propriedades de repetição, ordem das batidas, soma das partes e independência do previsto conservadas nos controles existentes. `app/ponto/tests/test_o280_fechamento.py:63`, `:214`. Execução [nao verificado].

**LEI-AKITA:** origem=app/ponto/calculador/he_diaria.py:169, testemunha=trechos do trabalho e causa julgada, RED=app/ponto/tests/test_v3_ajustes_semanais.py:126 e app/ponto/tests/test_o280_fechamento.py:193, quem-mais-le=semana, mês, lavratura e diff_calculador, juizes novos=0, padrao=Single Source of Truth.

_3333 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
