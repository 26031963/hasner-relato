# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 22:59** · publicado em **11/12/2026 23:00** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 22:59 · sessao 1ecbfe96f922 · CANARIO-MODELO · sonda · origem=Code

RESUMO: verde | proximo: corrigir cadastro ou enviar lista ao DP | onde: [nao verificado] [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA-[nao verificado]	0	0	0	832	nao	SAIDA-SIMPLES	sonda raspada: 10=0 colabs/406 dias/{}; 11=0 colabs/426 dias/{}; corte do aval [nao verificado]; codigo da sonda nao localizado na copia [nao verificado]

## 11/12 22:55 · sessao e442e0c5e1c2 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: identificar a sonda e medir colabs e dias | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA [nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	NAO CONCLUIR	INTERVALO-DECLARADO.py e a saida estao no dado fornecido; o arquivo da sonda e o comentario da primeira linha nao foram localizados na copia [nao verificado]

## 11/12 22:54 · sessao 81e0a839856d · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar SAIDA-SIMPLES como lista ao DP | onde: [nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA [nao verificado]	9	8	9	[nao verificado]	nao-medido	SAIDA-SIMPLES	sonda_leitura informa 9, 8 e 9 distintos nas competencias; abaixo do corte de 10; dinheiro errado exportado não medido; sondagem: dado raspado fornecido, regra do aval x_aval.txt [nao verificado]

## 11/12 22:54 · sessao d133f9334bec · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: localizar o script da sonda e confirmar a obra VIVA | onde: [nao verificado]
[nao verificado]	1	3	4	[nao verificado]	nao-medido	[nao verificado]	[nao verificado]

A saída informada não contém traceback, erro ou falha explícita, então não há base para declarar SONDA-FALHOU. A cópia não contém o arquivo `FIO-E0-V4-E3-LEITORES.py` nem o anexo `x_aval.txt`; sem o comentário inicial do script, não consigo confirmar qual obra VIVA foi sondada. [nao verificado]

Os números fornecidos indicam 1 colaborador na competência 10, 3 na 11 e 4 no conjunto; a saída não informa dias nem mede dinheiro exportado errado. [nao verificado]

## 11/12 22:53 · sessao c882f25383de · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: tratar como OBRA | onde: [não verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[não verificado]	180	174	283	[não verificado]	nao-medido	OBRA	10: 1690 dias_delta_absoluto; 11: 1212; arquivo da sonda e nome da obra: [não verificado]

## 11/12 22:53 · sessao 64a3c28febc8 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | proximo: tratar como OBRA pelo corte de impacto | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	26	30	42	1112	nao-medido	OBRA	sonda_leitura: 10+11 = 42 colabs e 1112 dias; aval: abaixo de 10 colabs e sem dinheiro errado exportado vira saida simples [nao verificado]

## 11/12 22:52 · sessao e859cf871c80 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c25 parou no censo fechado. O veto único exige alterar `DisputaSupervisao.fechar`, cuja guarda roda sob trava em `app/chamados/models.py`, fora da lista de escrita. A única entrega foi o [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1), com os quatro itens pendentes e os leitores excluídos da volta. [models.py:2192](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/models.py:2192)

Os 42 testes D2 sem banco passaram na base. O A27 parou no import de `django.contrib`. Na sonda com as duas saídas à mesma distância da âncora, a base distinguiu a véspera do próprio dia. O mutante `return bool(opostas)` caiu com `AssertionError: True is not False`, então esse par mata o mutante, mas já passa na base. [r.md:14](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:14) · [r.md:18](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:18) [nao verificado]

## 11/12 22:51 · sessao 56700059b514 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | proximo: avaliar a pergunta (3) do aval | onde: app/docs/BACKLOG.md:1432
O10	16	18	33	36	nao-medido	OBRA	O10 consta em app/docs/GRADE-MESTRA.md:204. Primeira linha de O10.py [nao verificado]. A saída fornecida registra `pedido_sem_par 16 17` em outubro, `pedido_sem_par 18 19` em novembro e `10+11 33 36` (execução em bin/sonda_leitura.sh:240). Os 33 colabs distintos atingem o corte da pergunta (2) (x_aval.txt:2). Erro no TXT entregue [nao verificado] (app/folha/models.py:86).

## 11/12 22:50 · sessao 9be5f812147b · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: achado | proximo: encaminhar a invalidacao ao dono do fechamento e manter o FURO4 no censo | onde: app/ponto/services/fechamento.py:2006

**DECIDIDO PELA LEI L-113 × DINHEIRO 2 e LEI-AKITA 7 — opção (iii) para a invalidação | contestável.** O censo da COMPETENCIA-PAGA-UM-JUIZ fica fechado para `ausencia.py`. A obra é dona do juiz e de seus consumidores declarados, incluindo o FURO4: ler as faltas congeladas no TXT da guardada e avisar o DP com os dois números quando uma ausência é criada ou aprovada em competência entregue. O aviso na porta «Decidir o dia» pertence à RESOLVER-PASSA-NA-FRENTE. `CLAUDE.md:26` · `CLAUDE.md:191` · `app/docs/PROMPTS.md:2328` · `app/docs/PROMPTS.md:3341` · `app/docs/BACKLOG.md:2504`

**O que a f22 provou.** Na cópia, criação e aprovação chamam `_acordar_projecao`, que delega a `invalidar_fechamento`. Os 14 subcasos da f22 param na asserção `regravacoes == []`. O SQL capturado tem como alvo o colaborador de teste `id=2`, em 09/2026, com `derivado_em IS NOT NULL`, e põe `derivado_em=NULL` e avança `atualizado_em`. Linhas efetivamente alteradas e estado em produção [nao verificado]. `app/ponto/services/ausencia.py:597` · `app/ponto/services/ausencia.py:1123` · `app/ponto/services/ausencia.py:195` · `app/ponto/services/fechamento.py:2000` · `x_candidata_f22.log:529` · `x_candidata_f22.log:1010`

**O carimbo faz parte da linha gravada.** `derivado_em` informa o frescor da projeção e `atualizado_em` registra o toque. O `UPDATE` preserva rubricas e status, mas muda a linha se houver correspondência. O hash individual da REGEN exclui os dois carimbos. O hash de frota de `lavrar_dias_pagos` inclui `derivado_em`. Por isso, trocar a asserção por igualdade apenas do hash individual daria verde mesmo diante da escrita observada. O corte desta obra exige prova da 09 intacta por hash. `app/ponto/models.py:457` · `app/ponto/models.py:482` · `app/ponto/services/fechamento.py:2006` · `app/ponto/portas/regen_exportada.py:35` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` · `app/docs/CORTES.md:581`

**O precedente decide o destino.** DINHEIRO 2 reserva a mudança do `FechamentoMensal` guardado à porta REGEN com `!`. No caso análogo de `previsto_em`, Ronald liberou uma árvore específica após a prova de zero mudança de dinheiro, exigiu `!` para restaurar os dois carimbos e mandou tratar a invalidação na porta que escreve. Encaminho `invalidar_fechamento` ao dono do fechamento, para triagem junto à **PREVISTO-ZERADO-SEM-GUARDA**. O aval dessa obra nomeia `invalidar_previsto`. Sua extensão a `invalidar_fechamento` [nao verificado]. Os textos integrais de EC141-PA9-PA10-1112-1250 e COMBOIO-PELA-REGRA-1012-2130 [nao verificado]. Pelas vedações informadas, o encaminhamento preserva 09/2026 e a declaração `GUARDA_COMPETENCIA`. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` · `app/docs/LEIS.md:156` · `app/docs/PROMPTS.md:3554` · `app/docs/BACKLOG.md:1521` · `app/ponto/services/fechamento.py:39`

Pela MENOS-E-MAIS e pela ENTRADA-DE-OBRA, a saída para o DP é o aviso já cortado no FURO4. O BACKLOG registra 73 ausências pós-entrega na sombra, 50 aprovadas na 09. Quantos colaboradores e dias tiveram carimbos efetivamente alterados [nao verificado]. Esses números sustentam o universo do aviso, e a triagem da escrita fica com o dono da porta existente. A prova de integridade da 09 continua como condição de aceite. `CLAUDE.md:162` · `CLAUDE.md:220` · `app/docs/BACKLOG.md:2504` · `app/docs/CORTES.md:581`

**Outras seis pendências.** A correspondência exata com a régua de sete do `x_laco_f20_r.md:28` [nao verificado]. O anexo permite atribuir estas frentes. `x_f23_r.md:12`

1. **Fixture dos 12 erros de trava** — fica nesta obra como prova da ordem Empresa → Colaborador nas portas que consomem a lavra. Reexecução em PostgreSQL [nao verificado]. `x_f23_r.md:5` · `x_candidata_f22.log:126` · `x_candidata_f22.log:161`
2. **Abertura da lavra por motivo, mutantes 01–03** — fica nesta obra. O selo deve provar veto e DNA preservado sem motivo, além da escrita e do motivo integral na trilha quando houver ato. `x_f23_r.md:6` · `x_f23_r.md:18` · `app/ponto/portas/celula.py:239` · `app/ponto/portas/celula.py:436`
3. **FURO4, foto e aviso, mutante 04** — fica nesta obra, inclusive a rubrica configurada e a ausência persistida. O verde integrado dos dois atos [nao verificado]. `app/docs/BACKLOG.md:2504` · `x_f23_r.md:8` · `x_f23_r.md:21`
4. **Callback robusto, mutante 05** — sai do escopo do juiz e vai ao Cartório, dono do adiamento. A propagação da exceção em commit real [nao verificado]. `app/ponto/services/cartorio.py:2427` · `x_f23_r.md:22`
5. **Precedência após veto, mutante 06** — fica como prova do consumidor de K9. A cópia já condiciona a publicação ao resultado da lavra, e o laudo registra controle verde na sobreposição da f20. `app/ponto/services/cartorio.py:1290` · `app/ponto/services/cartorio.py:2486` · `x_f23_r.md:14` · `x_f23_r.md:23`
6. **Certificação da árvore** — fica nesta obra para o recorte PostgreSQL, migração, concorrência/D3, RED-CERTO, selos, sombra e opus. O laudo local registra feriado e OS6 como controles do recorte. A certificação integrada da f23 [nao verificado]. `x_f23_r.md:12` · `x_f23_r.md:14` · `x_f23_r.md:29` · `app/docs/PROMPTS.md:3225`

## 11/12 22:50 · sessao 0a8b8a66cfdb · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: obter O58.py e conferir o cabecalho e as colunas | onde: [nao verificado]
[nao verificado]	100 [nao verificado]	31 [nao verificado]	131 [nao verificado]	3961 [nao verificado]	nao-medido	OBRA se 131 for o total de colabs distintos [nao verificado]	Saida fornecida: 10 100 3000; 11 31 961; 10+11 131 3961; significado das colunas e ID da obra sem o script [nao verificado]

## 11/12 22:49 · sessao 03417a1e1b2a · JUIZ-VE-AVAIS-1112-2245 · censo · origem=Code

RESUMO: achado 1 | proximo: obter o recorte vivo dos RCs e das marcas de aval para fechar a contagem e reproduzir o RED | onde: bin/rc_sem_colher.py:218

## leitores

- `_obras_vivas` enumera os filhos diretos de `logs/`, exige nome de obra em maiúsculas, exclui prefixos de coordenação e aplica a janela de 24 h. `avais` cai no filtro de nome antes de `os.walk`. Nas obras aceitas, o juiz percorre as subpastas recentes, lê os `.rc` regulares sem seguir symlinks e escolhe o mais novo entre os que a ACORDA ainda não colheu. `bin/rc_sem_colher.py:144–151`, `:169–170`, `:205–252`.
- A ACORDA conta como colheita de um RC zero quando há `LANCADO` válido desde o segundo do mtime ou um passo pendente cujo plano tem menos de 180 s. Depois dessa seleção, `sem_colher` descarta o candidato por idade mínima, escrita posterior da obra com folga de 5 s, fim da obra ou marca no RELATO. A marca é `colhido|superado <OBRA> <caminho> (HH:MM` logo após o `- HH:MM ` inicial da linha. A chave usa o ID, o caminho relativo à pasta e a hora local do mtime. `bin/rc_sem_colher.py:145–151`, `:179–192`, `:362–386`, `:463–477`.
- A linha **320** é `Acorda._planos`: lê `logs/*/PROXIMO.md` para montar os planos armados e as pendências da ACORDA. A enumeração de RCs fica nas linhas 214–249. `bin/rc_sem_colher.py:214–249`, `:319–346`.
- `bin/acorda.py` importa `Acorda` e usa `pendentes` e `vai_consumir` para decidir se chama a admissão e executa o lançador. `bin/acorda.py:215–245`.
- `bin/colher_rc.py` importa a validação do ID, `marcas_datadas`, `_trilha`, `Acorda` e `proximo_colhido` para validar a marca e o plano antes de publicar. `bin/colher_rc.py:16`, `:94–121`, `:137–168`.
- `bin/rito.py` usa `_rc_de` na colheita e `_OBRA_RE` na abertura. `estado` devolve o comando do juiz com `--resumo` e `vercodex`. `espera` executa `ESPERA_UNICA` e grava a saída como prova. `bin/rito.py:16`, `:41–54`, `:86–101`.
- `bin/disjuntor.py::ESPERA_UNICA` chama a CLI na entrada e no laço e decide pelo código de saída. O hook `PreToolUse` chama o disjuntor, que valida a forma da espera. O `Stop` chama `hook_stop_fila1.py`, do qual **o juiz** importa os predicados de parada e censo. A docstring registra que o `vercodex` externo chama sem flags e imprime até 15 linhas do stdout. A versão instalada do `vercodex` está [nao verificado]. `.claude/settings.json:3–9`, `:62–68`, `bin/disjuntor.py:3902–3915`, `:4144–4159`, `:4221`, `bin/rc_sem_colher.py:3–8`, `:139–142`, `:751–755`.

## escritores

- O contrato da esteira atribui o `r.rc` da etapa ao `lanca.sh` da sessão. O disjuntor encaminha a conferência para Codex **verificador**, com resposta `logs/avais/<ID>/r.md`, e distingue o RC do lançador de `confere.rc`. O wrapper publica `<resposta>.rc` pelo ramo de **construtor**. O escritor efetivo dos `r.rc` de aval, tanto na raiz quanto em `v*/`, e o `lanca.sh` da HOOK-9G estão [nao verificado]. `bin/codex_pergunta.sh:94–100`, `:800–820`, `bin/disjuntor.py:3792–3806`.
- `disjuntor.py --grava-confere` escreve `logs/avais/<ID>/confere.rc` a partir da primeira linha de `r.md` e da prova de autoria quando o resultado é verde. Esse recibo fica fora dos dois padrões do aval. `bin/disjuntor.py:3564–3580`, `:3590–3612`, `x_aval.txt:1`.
- A busca literal por `avais/HOOK-9G-FINALIZA` retornou zero na cópia do RELATO. A convenção V6 aparece, por exemplo, em `- 16:37 colhido DIA-DA-BATIDA-JUIZ-UNICO f33/r.rc (16:34)`. A grafia das marcas de aval no RELATO vivo está [nao verificado]. A porta `colher_rc.py` publica marcas de RCs sob `logs/<OBRA>/`. `app/docs/RELATO.md:191`, `bin/colher_rc.py:35–42`, `:137–168`.

## identidade

- A opção mínima é usar o nome literal de `<AVAL>` no campo de ID da marca, apenas para esse recibo. Pela convenção V6 de caminho relativo à pasta do recibo, a chave proposta para o RED é `("HOOK-9G-FINALIZA", "v2/r.rc", "20:10")`. Se o recorte vivo mostrar o caminho grafado como `avais/HOOK-9G-FINALIZA/v2/r.rc`, é essa grafia que precisa casar. A chave histórica está [nao verificado]. `bin/rc_sem_colher.py:149–151`, `:179–192`, `:472–475`, `x_aval.txt:1`.
- Existe vínculo aval–obra no disjuntor. `_id_do_aval` extrai o ID e `_vinculo` verifica se o cabeçalho do PROMPTS nomeia a obra ou traz `<OBRA>-DDMM-HHMM`. `_prova_conferencia` aceita `CODEX_OBRA` igual ao aval ou comprovadamente vinculado pelo PROMPTS. Esse vínculo prova a autoria da conferência. O mapeamento em `PROXIMO.md` para a HOOK-9G está [nao verificado]. `bin/disjuntor.py:3433–3462`, `:3514–3525`, `app/docs/PROMPTS.md:3469`.

## efeito colateral

- **Total de hoje e lista completa [nao verificado].** A cópia veio sem `logs/` e sem `.git`. A regra de ignore cobre `logs/` e a identidade do HEAD Git está [nao verificado]. O anexo documenta **1 caso**, `logs/avais/HOOK-9G-FINALIZA/v2/r.rc`, reconferência com `rc=0` às `20:10`, nunca colhida segundo o aval. A presença atual do arquivo, seu mtime e a lista dos demais recibos estão [nao verificado]. `.gitignore:53–54`, `bin/disjuntor.py:3797–3802`, `x_aval.txt:1`.
- **ACORDA e vagas, diretamente: não.** A saída do juiz não publica plano nem executa admissão. A ACORDA admite e lança a partir de `pendentes`, derivados dos planos de obra. O alarme de sessão na cópia lê painel, fila e Stop. O `~/despertador/acorda_code.sh` do host é citado como externo ao repositório. Seu comportamento está [nao verificado]. `bin/rc_sem_colher.py:319–346`, `:854–872`, `bin/acorda.py:232–245`, `bin/alarme_sessao_ociosa.py:120–156`, `app/docs/RELATO.md:5174`.
- **Espera da sessão: pode acordar.** Com raias válidas, a linha nova entra no veredito `rc=3`. A espera já consulta o juiz na entrada e, no laço, seu `find logs -mindepth 2 -name '*.rc'` já alcança os avais. Depois de acordar, a sessão pode despachar uma vaga livre pelo rito existente. `bin/rc_sem_colher.py:864–872`, `bin/disjuntor.py:3902–3915`, `CLAUDE.md:237–247`.

## selos

| Selo | O que lê do juiz | JUIZ-FECHADA |
|---|---|---|
| `bin/tests/test_rc_sem_colher.sh` | CLI, marcas, escrita posterior, as quatro listas, espera e ACORDA. O controle de pastas de coordenação usa `ORDEM-VIVA-*` e afins. `bin/tests/test_rc_sem_colher.sh:2–27`, `:867–890`, `:968–1000`, `:1048–1093`. | **Pétreo**. Nomeia `disjuntor.py`, `hook_stop_fila1.py`, `codex_admissao.py` e `mao_unica.py`. `bin/tests/test_rc_sem_colher.sh:3`, `:84`. |
| `bin/tests/test_acorda.sh` | CLI antes e depois da cadeia mecânica. `bin/tests/test_acorda.sh:313–317`, `:750–777`. | **Pétreo**. Nomeia `codex_vagas.conf`, `codex_admissao.py` e `codex_pergunta.sh`. `bin/tests/test_acorda.sh:59–61`. |
| `bin/tests/test_raias_viva.sh` e `bin/tests/test_parei_estaciona_so_a_obra.sh` | `defeito_raias` e `ociosas`, respectivamente. `bin/tests/test_raias_viva.sh:60–66`, `bin/tests/test_parei_estaciona_so_a_obra.sh:157–171`. | **Pétreos**. Ambos nomeiam `hook_stop_fila1`. `bin/tests/test_raias_viva.sh:11`, `bin/tests/test_parei_estaciona_so_a_obra.sh:6`, `:26`. |
| `bin/tests/test_agente_no_modelo.sh` | Lê a docstring do juiz e confere a frequência e a saída do laço com `ESPERA_UNICA`. `bin/tests/test_agente_no_modelo.sh:397–425`. | **Pétreo**. Nomeia `disjuntor.py` e `codex_pergunta.sh`. `bin/tests/test_agente_no_modelo.sh:7–8`. |
| `bin/tests/test_rc_sem_colher_trava_vencida.sh`, `bin/tests/test_colher_rc.sh` e `bin/tests/test_rito.sh` | Chamam `main` para trava vencida, exercitam as marcas e `Acorda` na colheita, ou usam um juiz simulado para provar o rito. `bin/tests/test_rc_sem_colher_trava_vencida.sh:9`, `:95–125`, `bin/tests/test_colher_rc.sh:112`, `:152–163`, `:330–331`, `bin/tests/test_rito.sh:61–68`, `:200–220`. | **Comuns** pelo `fechada()` executado sobre o texto da cópia. `bin/codex_pergunta.sh:293–302`. |

`bin/rc_sem_colher.py` sozinho é comum e cabe ao **Codex**. A menor volta proposta toca também o selo principal para reproduzir o caso HOOK-9G. Esse diff é do **opus**. O wrapper julga o texto do selo na cópia e na base. `bin/codex_pergunta.sh:293–302`, `:347–357`, `bin/disjuntor.py:4084–4099`, `CLAUDE.md:280–289`. Resultado dos selos completos [nao verificado].

## DECISOES

1. Acrescentar a leitura dos dois padrões exatos no caminho de `RC SEM COLHER`, antes da impressão e **depois** de calcular `paradas` com a lista de obras original. Isso evita que um ID de aval suprima uma `OBRA PARADA` de mesmo nome. Manter os recibos fora de `_obras_vivas`, `sem_proxima` e `ociosas`. O ponto de inserção é `main`, junto da montagem da saída, com o mesmo relógio da chamada. `bin/rc_sem_colher.py:843–872`, `app/docs/PROMPTS.md:3469`, `x_aval.txt:1`.
2. Por recibo regular, reaproveitar a janela de 24 h, `--min-idade`, a leitura de mtime e conteúdo pelo mesmo descritor, `_rc_de` e a chave de `marcas()`, inclusive `superado`. Para o ramo de aval, o critério de colheita do aval é a marca por recibo no RELATO. A escrita de outros arquivos, o fim da obra e o consumo pela ACORDA continuam no ramo de obras. `bin/rc_sem_colher.py:144–151`, `:179–198`, `:229–237`, `:247–252`, `:463–477`, `x_aval.txt:1`.
3. No selo principal, reproduzir a falta de `v2/r.rc` às `20:10` com `rc=0`, cobrir `r.rc` na raiz e demonstrar que a marca exata tira só o recibo correspondente. O controle mantém `confere.rc` fora da lista. Verde do selo e pouso com a trava de teste livre são os critérios do aval. `bin/tests/test_rc_sem_colher.sh:867–878`, `bin/disjuntor.py:3564–3580`, `x_aval.txt:1`.

## perguntas de lei

perguntas de lei: nenhuma

A regra da espera da sessão já está escrita, assim como o critério para escolher o construtor. O que falta é evidência do vivo para fechar a contagem e confirmar a grafia da marca de aval. `CLAUDE.md:237–247`, `:280–289`, `bin/disjuntor.py:3797–3802`.

## 11/12 22:49 · sessao 283f7eb9f1b1 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: revalidar a colisão sob a trava do plantio, unificar o veto de fecho e selar o rollback pelo lote | onde: app/chamados/services/materializacao.py:2563

Conferi 13 blobs da cópia pelos identificadores finais dos diffs fornecidos. O vínculo com a árvore Git inteira de `3692c0657`, a cadeia de pais e o delta de `app/docs/` ficam [nao verificado]. O anexo registra **395 testes OK** na candidata. Na execução local sem banco, os dois selos E4B dirigidos passaram. A rodada local mais ampla teve 120 testes concluídos sem falha e um módulo que parou no import de `django.contrib`. Suíte inteira, Opus e estado de produção de `#51467`, `#56641` e do contador ficam [nao verificado]. `diff_c24.patch:1` · `diff_c21_c24_so.patch:1` · `x_red_c24.txt:2` · `app/chamados/tests/test_e4_backfill_porta_c3.py:294` · `app/chamados/tests/test_e4b_c4v7_memoria.py:263` · `app/chamados/tests/test_varredura_becos_evento_pergunta.py:11` · `app/docs/BACKLOG.md:2581`

## 1. Os seis bloqueios da c21

| Item | Veredito na origem |
|---|---|
| **1. Antecipação de pronta que não colide** | **Parcial.** O contraexemplo fixo da c21 foi coberto. F6, espera, paridade, mesmo dia, instante igual e dedup excluem a pronta antes da seleção. Resta uma janela entre seleção e plantio. A validação escolhe a S de D+1, solta a trava e chama o lote estrito. Se nesse intervalo entrar uma E reutilizável para a âncora, o registrador da âncora passa a sair antes de S148. O lote relê a saída e a planta sem reconfirmar se ela ainda pode produzir a colisão da âncora. A foto sob trava verifica o escopo da pergunta, e a releitura da âncora vem só depois do plantio. Contraexemplo por leitura, execução concorrente [nao verificado]. `app/chamados/services/materializacao.py:2330–2334,2485–2506,2563–2585` · `app/chamados/services/validacao.py:822–838` · `app/ponto/registro_batida.py:206–221` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:540–586` |
| **2. Fecho com irmã pronta** | **Parcial.** Cauda, callback do beco e Vigia do beco passaram a compartilhar o veto. Com carimbo D2 e irmã distante pronta, o veto mantém o acesso ao Regularizar. Com fila vazia, ou pronta comum sem choque nem carimbo D2, o beco volta ao C7. A porta canônica ainda ignora o veto. Se o evento da célula encerrar uma terceira pergunta da mesma disputa, o reconciliador chama `fechar` direto pelo C7. A irmã validada e sem batida pode ficar em disputa que o Regularizar já não encontra. Caminho demonstrado por leitura, execução Django [nao verificado]. `app/chamados/services/materializacao.py:2303–2304,2464–2482` · `app/chamados/services/becos.py:25–36,54–66` · `app/chamados/management/commands/fechar_becos_disputa.py:36–57` · `app/chamados/reconciliador.py:1371–1396` · `app/chamados/models.py:2208–2235,2271–2272` · `app/chamados/services/fio.py:121–134,826–832` |
| **3. Escopo e colisão parcial** | **Parcial.** Na fila mista, a saída próxima é antecipada uma por vez, e a distante segue para o lote. No par, colisão só com as metades revertidas continua `PARIDADE_METADES`. Com E alheia, o par volta inteiro, a E permanece e a recusa é `COLISAO`. Ainda há efeitos fora do recorte. Em sonda em memória com a saída de S148 fornecida por dublê, a c24 classificou como D2 uma S às 08:00:30 que o predicado de dia do par atribuiu ao próprio dia pela E real às 07:20. O turno previsto da véspera terminava às 07:10. A classificação c24 usa o envelope previsto de 90 minutos para atribuir a marca real à véspera. Também mudou a quitação da avulsa **comum** com irmã pronta. `app/chamados/services/validacao.py:822–838,889–893` · `app/chamados/services/materializacao.py:1727–1745,2444–2461` · `app/chamados/juizes.py:331–348` · `app/ponto/turnos.py:292–331,3079–3105` · `app/chamados/tests/test_bug_par_projetado.py:930–941,956–980` · `app/ponto/tests/test_resolver_f1a.py:308–319` |
| **4. Erro técnico de plantio** | **Resolvido na unidade.** Um `RuntimeError` do registrador sobe como a mesma exceção, sem virar recusa. `_EsperaNaCriacao` e `_Reprovada` mantêm seus tratamentos de negócio. A lavra de colisão é estrita e, se a escrita da recusa da irmã sem destino falhar, a exceção sobe, a recusa volta no banco e a instância é restaurada. `app/chamados/services/materializacao.py:1913–1946,2263–2280` · `app/chamados/models.py:3766–3780` · `app/chamados/veredito_lavrado.py:263–282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:588–614` · `app/chamados/tests/test_a27_recusa_com_dono.py:150–204` |
| **5. Commit independente da saída anterior** | **Corrigido no POST do Fio selado, parcial na origem.** O Fio solta seu `atomic` quando encontra a candidata e a validação relê o cartão sob trava. O A27 de `modal_fio` injeta falha depois de gravar a ocorrência e exige que só a saída anterior sobreviva. O lote web de classe A ainda chama a mesma validação dentro de outro `atomic`. Uma âncora `data_hora` com E 07:00 prevista no cartão, espelho vazio e S 07:01 pronta pode passar pela classe A. Nessa porta, a mesma falha da âncora desfaz também a saída, pois `escopo_do_plantio.close()` libera um savepoint. A CLI também conserva o `atomic` por item. Reprodução por lote web ou CLI [nao verificado]. `app/chamados/services/fio.py:869–894` · `app/chamados/services/validacao.py:833–837,1232–1244,1362–1380` · `app/chamados/management/commands/validar_classe_a.py:117–132` · `app/chamados/tests/test_a27_recusa_com_dono.py:565–615` |
| **6. Selo E4B** | **Resolvido.** O extrator inclui `_plantar_perguntas_prontas`. Rodei o selo sem banco. A guarda barra o plantio e o fecho para setembro protegido, inclusive pela irmã alcançável no fecho. O controle sem guarda passa pelas duas perguntas e chama o fecho. `app/chamados/tests/test_e4_backfill_porta_c3.py:354–387` |

**O317.** A devolução ficou na origem da recusa nova sem terminal. O passivo chama o escritor existente dentro do ato do dia, com `reabrir=False`. A porta relê sob trava, limpa validação e autor pelo ato `DEVOLUCAO` e preserva resposta e motivo. O selo exige `RESPONDIDA`, balde `recusa:COLISAO` e a mesma batida alheia. Carimbo antigo já terminal fica fora dessa guarda. `app/chamados/services/passivo_validado.py:606–630` · `app/chamados/services/validacao.py:290–333` · `app/chamados/tests/test_a27_recusa_com_dono.py:206–217,318–332`

## 2. A27, c23 e c24

**A fixture mudou pelo motivo do LAÇO.** Montar o vínculo antes da disputa fornece o turno 19:10–07:10 e evita que o cadastro da âncora retire `ancora_ausente` da disputa que o POST vai validar. O `post_save` do vínculo novo trata `None → valor` como calibração. `remover_motivo` retrata a pergunta e fecha quando acaba o último motivo. O `detalhe_local` exige disputa aberta para encaminhar o POST. Essa é a cadeia que explica o zero de tentativas na c23 por leitura. O estado daquela execução fica [nao verificado]. `x_laco_c23_r.md:3` · `app/chamados/tests/test_a27_recusa_com_dono.py:289–305,334–341,419–434` · `app/escala/signals.py:18–23,154–182` · `app/chamados/models.py:2491–2508` · `app/chamados/views.py:483–502`

A c23 trocou a prova de chamada ao beco pelo veto de C7. C7 sustenta a asserção de disputa aberta diante da resposta devolvida sem veredito. A c24 exige **ambas**. Também mantém uma tentativa de plantio, cauda com zero, os mesmos savepoints em validar, plantar e devolver, recibo HTTP, ato de devolução, resposta e espelho preservados e uma ocorrência. A igualdade dos savepoints observa a unidade do ato, e a aquisição da trava se confirma pelo código. `diff_c21_c24_so.patch:1` · `app/chamados/tests/test_a27_recusa_com_dono.py:350–388` · `app/chamados/services/validacao.py:767–773,870–888` · `app/chamados/models.py:2072–2086` · `app/chamados/signals.py:241–252`

## 3. Escopo e leitores

- **A escrita D2 está na origem.** A recusa relê a célula e usa `carimbar` com autor. A lâmpada do próprio marco precisa ser `True`. O carimbo, a lavra estrita, o motivo e a ocorrência aplicável ficam no ato da colisão. A via é recusada por `carimbar_identidade`. Os escritores de carimbo, decisão, devolução e fecho continuam canônicos. `app/chamados/services/materializacao.py:1901–1946` · `app/chamados/models.py:3684–3697,3766–3780,3810` · `app/chamados/services/validacao.py:310–322` · `CLAUDE.md:26`
- **O acumulado vai além da escrita.** Muda a política de erro técnico para todos os tipos de plantio, muda o fecho da avulsa comum e duplica no Fio a decisão de antecipar que a validação toma. O `except BaseException` novo relança. A inferência nova do recibo recompõe `devolvida` a partir da coluna vazia e do texto do erro, sem consumir o retorno da devolução do lote. O predicado de preservação é um veto adicional de fecho fora de C7, e a atribuição da batida real à véspera diverge de T1. Nenhum registro de juiz novo aparece nos hunks fornecidos. Escrita em `app/docs/` [nao verificado]. `app/chamados/services/materializacao.py:2195–2203,2263–2280,2444–2482` · `app/chamados/services/fio.py:882–894` · `app/chamados/services/validacao.py:889–913` · `app/chamados/models.py:2077–2086` · `x_decisao_1855_r.md:3` · `x_aval_menos_e_mais.txt:1`
- **Opções e chamadores.** Só a validação envia `tentadas_na_validacao` e `plantadas_na_validacao`. O lote exclui os PKs tentados e soma o total antecipado. Regularizar no admin e no Fio e backfill E4B usam os defaults, preservando a assinatura anterior. O O317 usa a unidade e a cauda por fora. O Resolver usa `somente_pergunta=True`, sem lote, e conta zero para o carimbo terminal D2. Ainda prioriza `erros` sobre `msg`, de modo que, em `nao_gravou` com devolução, a mensagem específica de que a validação voltou ao admin fica na casca do Fio. `app/chamados/services/validacao.py:889–906,937–943` · `app/chamados/services/materializacao.py:2594–2595,2625–2638` · `app/chamados/services/acoes_disputa.py:42–51,146–150` · `app/chamados/services/fio.py:948–959` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/services/passivo_validado.py:481,618` · `app/ponto/services/veredito_celula.py:310–315`
- **Leitores antigos ainda divergem.** O explicador anuncia que a disputa pode fechar só pelo C7, inclusive quando a cauda veta para preservar a irmã. O recibo de aplicação dá `recusada_fato_ocupado` pela via gravada. C6 e lastro ainda leem identidade, e relavra e Vigia ainda excluem esse acervo. Os efeitos em produção ficam [nao verificado]. `app/chamados/services/explicador.py:177–186` · `app/chamados/services/desenlace.py:62–82` · `app/chamados/services/materializacao.py:979–985,2303–2304` · `app/chamados/models.py:3031,4533` · `app/chamados/juizes.py:774–787,1657–1666` · `app/chamados/services/relavra_via.py:171–184` · `app/chamados/services/vigia_fio.py:819–834`

## 4. Mutantes

**m1 morreu pela asserção certa no A27.** O anexo registra `fechar_beco_da_disputa(7) call not found`, na asserção restaurada. Ela vem depois das provas de tentativa e cauda. O mesmo ensaio teve um erro colateral de fixture no E4B, que reproduzi isoladamente. O dublê só fornece `disputa_id`, e o mutante passou a ler `instance.motivo`. Portanto o A27 matou m1 por efeito, e o ensaio agregado teve uma falha e um erro. `x_red_c24.txt:5–28` · `app/chamados/signals.py:241–252` · `app/chamados/tests/test_a27_recusa_com_dono.py:367–376` · `app/chamados/tests/test_e4b_c4v7_memoria.py:263–282`

**Sobrevivente reproduzido.** Troquei só a prova da véspera no ramo `data_hora` de `_colisao_no_espelho` por `return bool(opostas)`, em memória. Os **42 testes D2 sem banco passaram**. A mutação deixa uma colisão com saída civil do próprio dia entrar no caminho especial da âncora e no veto do beco. O par de casos que falta no selo é a mesma distância de S148 com uma S cujo turno pertence à véspera e outra cujo turno pertence ao próprio dia. A sobrevivência no recorte Django de 395 fica [nao verificado]. `app/chamados/services/materializacao.py:2444–2461,2475–2482` · `app/chamados/services/validacao.py:819–823,870–880` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:540–586,710–727,1106–1168`

## 11/12 22:48 · sessao c5d0009a5a8a · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir o ID em O10.py:1 e seguir para a pergunta (3) | onde: x_aval.txt:2
[nao verificado]	16	18	33	36	nao-medido	OBRA	Saída fornecida, linhas 5, 8 e 9 a partir de `sonda_leitura`. Os 33 colabs distintos atingem o corte de `x_aval.txt:2`. Valor exportado errado [nao verificado]. Leitura da cópia indisponível, ID em `O10.py:1` [nao verificado].

## 11/12 22:47 · sessao 45f2fde4d2bf · - · - · origem=Ronald (tmux)

O host de leitura está indisponível. O ID no comentário de `O10.py:1` fica `[nao verificado]`. A saída fornecida sustenta 16 colaboradores em outubro, 18 em novembro, 33 distintos e 36 dias no total. `sonda_leitura:5`, `sonda_leitura:8` e `sonda_leitura:9`, contando do cabeçalho do trecho. O veredito da pergunta (2) é `OBRA` pelo corte de 10 colaboradores. `x_aval.txt:2`. Dinheiro exportado errado fica `nao-medido` `[nao verificado]`.

## 11/12 22:46 · sessao a4ccfe4eee27 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei as três curas da c77 e os três reversores. A projeção do selo cai de **255/320 para 252/317**, diante dos tetos **254/318**. A medição com ORM segue [nao verificado]. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:5)

| Cura | Consulta eliminada no cenário do selo | Projeção acumulada |
|---|---|---|
| Q122 | Releitura dos campos da lavra, agora carregados nas buscas por PK e por colaborador/dia. O reversor restaura a projeção mínima e falha na comparação da foto inicial. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:19) | **254/319** |
| Q129 | Segunda leitura das perguntas no pré-fecho. O reversor faz o pré-fecho consumir a segunda leitura simulada e a asserção recebe `[]` em vez de `[True]`. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:20) | **253/318** |
| Q116 | Leitura separada do corte quando a cerca carrega o dono. Chamadas posteriores com o dono memoizado ainda consultam o corte por PK. O reversor entrega só o ID e a asserção recebe `None` em vez de `5`. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:21) | **252/317** |

Os três testes focados passaram em memória e falharam por asserção de valor com os respectivos reversores. A rodada de 118 testes em memória passou. Em uma rodada adicional, três erros do módulo OS6 também se reproduziram com a base. [Testes e limitações](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:13) [nao verificado]

## 11/12 22:45 · sessao 6cf4444d88a7 · PAR-PELO-TURNO · construtor · origem=Code

**p26 entregue, com cinco bloqueios registrados.** Corrigi a leitura da tolerância no calculador avulso, a publicação do dia no aviso da L-084 e a alimentação do DNA da cauda no espelho. As fixtures passaram a declarar a pausa e o dia julgado exigidos por cada cenário. As asserções antigas foram preservadas. [r.md:14](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:14)

**56 testes passaram em memória com dublês de Django e ORM.** O recorte de 20 módulos parou na importação de `django.core`. A porta integrada, o DIFF na sombra e a certificação pelo Code e pelo Opus estão [nao verificado]. [r.md:20](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:20) [nao verificado]

Os oito mutantes falharam por asserção nas verificações em memória. [r.md:22](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:22)

- **Pausa.** Zerar o desconto deu **720/0/0** em vez de **660/60/0**. Ignorar o cadastro do dia deu **90/60/60** em vez de **60/30/30**. Apagar a publicação no C9 do Partido zerou devido, suprimido e indenizado. [r.md:28](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:28)
- **L-084.** Apagar o veredito das duas pontas fez o segundo par ganhar C9 **1.440/480**. Descartar o dia recebido no avulso fez o aviso publicar `None`. [r.md:31](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:31)
- **Lavra, tolerância e espelho.** Usar a data civil com mapa vazio ou nulo criou linha de **21/11**. Repor a F0 zerou **9 min** de atraso. Cortar o DNA da cauda eliminou o C9 **540/480** na sonda parcial. [r.md:33](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:33)

**PAREI** na atribuição de dia e herança, na conferência de HE do export, na tolerância dos demais leitores e na indenização do calculador avulso. O quinto bloqueio é a execução da pista com Django. [r.md:37](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:37)

## 11/12 22:44 · sessao 51a89c655a80 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

**Entrega parcial da f23. Seguem 7 bloqueios.** O [r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1) contém o comando do recorte para o Code, a mensagem de commit proposta e o mapa dos mutantes. [nao verificado]

Corrigi a origem da ordem invertida na fixture. A matrícula automática travava Colaborador durante o `setUpTestData`. A fixture agora declara as matrículas, deixando a aquisição de Empresa para a porta da célula. Troquei a inspeção de código por um teste que exige veto sem motivo, regeneração com motivo e o motivo gravado na trilha. A repetição dos 12 erros no PostgreSQL está [nao verificado]. [Contrato de lavra](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/ponto/tests/test_contract_competencia_lavrada.py:30) · [Cadastro de matrícula](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/colaboradores/models.py:427) [nao verificado]

**PAREI nos 14 FAILs de ausência.** O `UPDATE` já existia na f20. A f22 passou a capturá-lo no teste da criação e da aprovação. A cura exige liberar `app/ponto/services/ausencia.py`, fora do censo, para barrar na origem a invalidação da competência guardada. A asserção de zero escritas segue no teste. [Origem da chamada](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/ponto/services/ausencia.py:195) · [Escritor do UPDATE](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/ponto/services/fechamento.py:2005) · [Asserção SQL](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/folha/tests/test_competencia_ja_paga.py:296)

- **28 casos passaram sem banco.** Três mutantes caíram por suas asserções. Fixar a rubrica em `8792` perdeu a data e retornou zero faltas em `8793`. Restaurar `robust=True` retornou `[True]` onde se exige `[False]`. Ignorar o veto publicou precedência uma vez onde se exige zero. [Recibo local](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/mutantes_f23/recibo-sem-banco.txt:34) · [Resultados dos mutantes](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/mutantes_f23/recibo-sem-banco.txt:115)
- **Três mutantes de lavra aguardam PostgreSQL.** Apagar o veto deve quebrar o retorno zero sem motivo. Forçar o veto deve quebrar o retorno um com motivo. Apagar o motivo da trilha deve quebrar a igualdade do motivo persistido. O recorte completo e os demais mutantes ficam [nao verificado]. [Asserções de lavra](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/ponto/tests/test_contract_competencia_lavrada.py:285) · [Recorte do Code](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:27)

## 11/12 22:41 · sessao f08314262299 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: acessar O54.py e conferir o corte | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A leitura de O54.py ficou indisponível: o executor de comandos não iniciou; a saída fornecida contém “10+11 4 5”, mas o significado dos números não foi conferido no código. [nao verificado]

## 11/12 22:37 · sessao f5af45425f3b · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Entreguei o [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md). Parei a c76 no censo fechado. Q205 precisa dos PKs de origem e destino para invalidar só as conversas atingidas. A chamada atual recebe apenas dados de célula e limpa o memo inteiro. [chamados/models.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/models.py:3872) · [ponto/supra_juiz.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/supra_juiz.py:712)

O relatório lista os pontos fora do censo e as projeções por cura. As quatro curas, os testes e os mutantes ficaram pendentes. A nova contagem do selo está **[nao verificado]**. [Lista de sítios](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:11) · [Projeções](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:21) [nao verificado]

## 11/12 22:37 · sessao 7650140ab41d · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c24 em [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1). O A27 monta o turno antes da disputa, preserva as 13 asserções existentes e repõe `fechador.assert_any_call(disp.pk)`. A alteração Python ficou restrita ao teste. [A27](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:334) [nao verificado]

O RED da c23 foi `plantio.assert_called_once()`, com zero chamadas na linha 372 da base. O mutante m1 suprime a chamada ao fechador para `ancora_ausente`. O patch aplica à base e, no callback isolado, provocou `AssertionError` por falta da chamada. `x_falha_c23.txt:52` · [m1.patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c24/m1.patch:9)

Os 42 testes do recorte sem banco passaram. O A27 integrado, com e sem m1, ficou **[nao verificado]** porque a volta veda acesso ao banco. [Resultado local](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:9) [nao verificado]

_12303 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
