# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 22:53** · publicado em **11/12/2026 22:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 11/12 22:33 · sessao c555ad51b3f6 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei a c22 em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1), com o comando de teste, os três mutantes e a mensagem de commit. [nao verificado]

A lista do DP passou a exibir o veredito do cadastro pelo turno bruto. A leitura semanal e a validação de HPD voltaram ao comportamento da base, com os erros de cadastro exibidos na tela do DP. [Cura de B1 e B2](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:3) [nao verificado]

Em memória, os 11 testes passaram na c22 e os três mutantes provocaram 5, 4 e 1 falhas por asserção. A execução Django, a suíte e a certificação seguem [nao verificado]. [Resultados do RED](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:19) [nao verificado]

## 11/12 22:32 · sessao 6ae11498350a · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: B montar a escala antes da disputa no A27 e repetir o recorte | onde: app/chamados/tests/test_a27_recusa_com_dono.py:339

**DECIDIDO PELA LEI L-061, C7 e contrato D2: B — ajustar a fixture do A27 e preservar a prova da mesma trava | contestavel.** Na c23, a própria montagem retrata a pergunta antes do POST. A correção de menor diff é mover `_configurar_turno_noturno()` para antes de `_ancora_em_colisao(validada=False)`, só neste teste. A fixture corrigida exercita a devolução sem lastro diante de uma saída da véspera. `app/chamados/tests/test_a27_recusa_com_dono.py:289–305,334–341,417–431` · `app/escala/signals.py:154–182` · `app/docs/LEIS.md:95` · `app/docs/CORTES.md:423` · `app/docs/BACKLOG.md:2581`

### Por que o POST fez zero tentativas

1. O teste cria a disputa aberta com o único motivo `ancora_ausente`, cria a pergunta respondida e só então cadastra um vínculo com `data_ancora_colaborador` preenchida. O `pre_save` do vínculo novo registra a âncora anterior como `None`. O `post_save` trata `None → valor` como calibração, inclusive na criação, e chama `remover_motivo` na disputa recém-criada. `app/chamados/tests/test_a27_recusa_com_dono.py:289–305,339–341,421–431` · `app/escala/signals.py:18–23,154–182`
2. `remover_motivo` registra `RETRATACAO`, carimba `VIA_MOTIVO_RETRATADO` e chama `fechar` ao esgotar os motivos. A rota testada, `detalhe_local`, só encaminha perguntas de disputa aberta a `acao_validar_pergunta`. Essa sequência explica por leitura o zero de `_materializar_uma` da c23. O log para em `plantio.assert_called_once()`, antes de o teste inspecionar a resposta HTTP. O estado da fixture e o conteúdo da resposta naquela execução ficam [nao verificado]. `app/chamados/models.py:2466–2508,3793–3826` · `app/chamados/views.py:483–502` · `app/chamados/tests/test_a27_recusa_com_dono.py:367–379` · `x_falha_c23.txt:52–63`
3. Com a escala montada primeiro, o cenário pretendido é uma entrada civil às 07:00 diante de uma saída às 07:00:30 do turno de 19:10–07:10 iniciado na véspera. A diferença de 30 segundos cabe até no menor envelope do S148, e o marco previsto de entrada está fora da tolerância de cinco minutos. Sob a trava, a validação relê o cartão e consulta S148 pelo caminho de `_colisao_no_espelho`. A tentativa pela porta real é o que produz a recusa. Sem a lâmpada do **próprio** marco acesa, o carimbo terminal é recusado, a validação é devolvida no mesmo ato e C7 conserva a disputa aberta. `app/chamados/tests/test_a27_recusa_com_dono.py:294–304,421–431` · `app/escala/servico_jornada.py:69–94` · `app/ponto/registro_batida.py:54–80,124–155,220–228` · `app/chamados/services/materializacao.py:1822–1841,1930–1947,2444–2461` · `app/chamados/services/validacao.py:767–786,819–822,843–888` · `app/chamados/models.py:2072–2086,3692–3697` · `app/docs/RELATO-ARQUIVO.md:46564`

### Asserções e censo

- **Ficam todas as asserções atuais do A27.** Uma tentativa de `_materializar_uma`, uma chamada à cauda com zero materializações e os mesmos savepoints em `validar`, `plantar` e `devolver`. Ficam também HTTP 200, aviso de colisão com validação devolvida, ato `DEVOLUCAO`, resposta e instante preservados, espelho intacto, uma ocorrência `[COLISAO]`, disputa aberta e veto de C7. `app/chamados/tests/test_a27_recusa_com_dono.py:206–216,350–386`
- **Repor a asserção antiga `fechador.assert_any_call(disp.pk)`.** A c23 trocou a prova de que o callback foi exercitado pela prova de que C7 veta o fecho. As duas verificações cobrem efeitos distintos. O `post_save` agenda a entrada do beco e essa entrada só executa o fecho se a classificação liberar. Com os callbacks executados no teste e o pai resolvido, observar a chamada evita que o selo passe sem exercitar esse caminho. A remoção da asserção foi declarada no laudo, mas o corte C7 fundamenta o veto ao fecho, não a perda da prova do evento. `x_c23_r.md:9` · `app/chamados/signals.py:241–252` · `app/chamados/services/becos.py:25–36,85–97` · `app/chamados/tests/test_a27_recusa_com_dono.py:250–259,359–386` · `app/docs/CORTES.md:423`
- **No diff fornecido, os oito blobs finais conferem com a cópia.** O laudo c23 declara a mudança do A27 e a promoção do dublê `AtoDoPlantioMudou` a classe de módulo. A asserção do m08 continua reprovando se a pronta sem colisão interromper a validação. No acumulado, a inversão do teste avulso comum tem fundamento em C7 e no contrato RESOLVER-F1, e o E4B conserva as provas de bloqueio e de plantio. Censo integral, delta isolado c22→c23 e vínculo da cópia inteira ao SHA [nao verificado]. `x_diff_c21_c23.patch:1` · `x_c23_r.md:9–15` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:30–31,800–808` · `app/ponto/tests/test_resolver_f1a.py:308–319` · `app/docs/BACKLOG.md:1680,2522` · `app/chamados/tests/test_e4_backfill_porta_c3.py:354–387`

O contrato publicado delimita D2 ao marco de D+1 e exige lastro para `fato_ocupado`. A inversão das duas linhas de montagem resolve a causa identificada neste A27, com zero lei, juiz ou escritor novo. O próximo passo é repetir o A27 e o recorte após esse ajuste. A c23 tem 395 testes e uma falha no recibo. A causa da falta de callback na c22, o resultado após o ajuste, a suíte inteira, o contrato avulso integral e o estado em produção ficam [nao verificado]. `app/docs/BACKLOG.md:2581` · `app/docs/PROMPTS.md:2161` · `app/chamados/tests/test_a27_recusa_com_dono.py:339–340` · `x_c23_r.md:9` · `x_falha_c23.txt:61–76` · `CLAUDE.md:193–200`

## 11/12 22:32 · sessao 201a7377cf24 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: eliminar as releituras redundantes e medir o selo novamente | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:218

### 1. Fechamento da c75

O delta fecha em **`n=1: 3 + 19 − 1 − 4 = +17`** e **`n=3: 3 + 20 − 1 − 4 = +18`**. A candidata mede **255/320**, acima dos tetos **254/318**. O mutante sem a releitura de `salvar_e_emitir` mede **254/319**. `x_red_medida_c74.txt:4`, `x_red_medida_c74.txt:9`, `app/ponto/tests/test_selo_chokepoint_escrita.py:218`, `app/ponto/tests/test_selo_chokepoint_escrita.py:254`.

`Q` indica a posição no SQL normalizado da candidata. Os sítios das leituras indiretas foram atribuídos pela sequência SQL e pelo código. A pilha de execução e a parte do SQL além dos 500 caracteres ficam **[nao verificado]**. A coluna de blame identifica a linha indicada. A coluna de classe indica **A** para custo por item com cura proposta e **B** para custo fixo justificável no ato observado. **A\*** indica um laço por pergunta, célula, dia ou disputa no código, com **+1/+1** nesta fixture. O crescimento com o número de chamados que de fato acionam esse ramo fica **[nao verificado]**. O selo varia o número de chamados para o mesmo colaborador, dia e marco. `app/ponto/tests/test_selo_chokepoint_escrita.py:462`, `app/ponto/tests/test_selo_chokepoint_escrita.py:484`.

#### Leituras diretas

| Q | n=1 | n=3 | Sítio e causa | Blame | Classe |
|---|---:|---:|---|---|---|
| 53 | +1 | +1 | `app/ponto/portas/celula.py:1330` `salvar_e_emitir` relê por PK a foto efetivamente gravada após o save parcial | `403ca82e6c` | B, por publicação |
| 68 | +1 | +1 | `app/chamados/reconciliador.py:87` `_origens_da_celula` busca a publicação pendente da foto, chamada dentro do laço em `app/chamados/reconciliador.py:833` | `60fcf576d3` nos dois sítios | A*, por pergunta admitida pelo seletor do E2 |
| 122 | +1 | +1 | `app/ponto/portas/celula.py:1160` `identidade_da_lavra` carrega os campos deferidos após a projeção mínima de `app/chamados/models.py:3886` | `60fcf576d3`; projeção `d224a2bdc2`, anterior ao range | A*, por célula que emite com a foto deferida |

#### Leituras indiretas e instruções removidas

O E2 encontra a publicação pendente e pula o carimbo quando a unidade não o admite. O S143 encontra a pergunta ainda pendente e o S128 grava o carimbo junto com a relavra. Na sequência observada, o `UPDATE` Q119 é seguido pela carga de perguntas e da célula e pelo `INSERT` do evento. Essa sequência corresponde ao `post_save` do carimbo sem atos na sequência de decisões, que também invalida o lote CSF. `app/chamados/reconciliador.py:99`, `app/chamados/reconciliador.py:833`, `app/chamados/services/disputa_emissao.py:2184`, `app/chamados/models.py:5127`, `app/chamados/signals.py:287`, `app/chamados/signals.py:295`, `app/chamados/models.py:3881`.

| Q | n=1 | n=3 | Sítio e causa | Blame anterior ao range | Classe |
|---|---:|---:|---|---|---|
| 103 | +1 | +1 | `app/chamados/services/disputa_emissao.py:2105` `_resolver_perguntas_por_chamado_resolvido` faz prefetch de decisões da carga S128 agora não vazia | `7a9ef36014` | B, prefetch em lote daquele S128 |
| 105 | +1 | +1 | `app/chamados/juizes.py:2029` `via_pelo_fato` consulta a ausência que pode dar a via do carimbo. SQL em `app/ponto/turnos.py:2649` | `3254871005` e `9c2379596d` | A*, por carimbo |
| 106 | +1 | +1 | `app/chamados/juizes.py:2033` `via_pelo_fato` lê o turno materializado para a via do carimbo | `7a94a2cb3e` | A*, por carimbo |
| 107 | +1 | +1 | `app/escala/servico_jornada.py:349` `classificar_falta` projeta ausências ao relavrar. Entrada em `app/chamados/juizes.py:789` | `4aa0a00fbc` e `04c6c3b6c7` | A*, por classificação sem carga |
| 108 | +1 | +1 | `app/escala/servico_jornada.py:47` `escala_vigente` lê a célula do dia para resolver o vínculo | `ac7e1a590e` | A*, por vínculo sem carga |
| 109 | +1 | +1 | `app/escala/servico_jornada.py:64` `escala_vigente` busca as escalas candidatas | `00e94b2c0c` | A*, por vínculo sem carga |
| 110 | +1 | +1 | `app/ponto/turnos.py:3169` `_carregar_dias_das_batidas` lê o histórico para o pareador chamado por `app/escala/servico_jornada.py:403` | `e97c187b4d` e `4aa0a00fbc` | A*, por pareamento sem carga |
| 111 | +1 | +1 | `app/escala/alimentacao.py:54` `celulas_do_periodo` carrega as células da janela do pareador, chamada em `app/ponto/turnos.py:3209` | `4ad4a0869a`; blame da chamada [nao verificado] | A*, por pareamento sem carga |
| 112 | +1 | +1 | `app/escala/alimentacao.py:150` `escalas_do_periodo_por_colab` carrega as escalas da janela do pareador, chamada em `app/ponto/turnos.py:3222` | `d4af46e8dc`; blame da chamada [nao verificado] | A*, por pareamento sem carga |
| 114 | +1 | +1 | `app/chamados/services/fio.py:1686` `dias_das_perguntas` lê PK, conversa e dia gravado para a cerca da escrita | `4346eddae3` | A*, uma projeção por save individual |
| 115 | +1 | +1 | `app/chamados/services/fio.py:1704` `_empresa_da_pergunta` lê `empresa_id` do dono | `4346eddae3` | B, memoizado por dono na cerca |
| 116 | +1 | +1 | `app/ponto/janelas.py:61` `corte_da_empresa` relê a empresa pelo ID para a cerca acionada em `app/chamados/services/fio.py:1729` | `9e1194a5e2` e `afda61fbd6` | A*, o corte é lido antes do memo da competência |
| 117 | +1 | +1 | `app/chamados/services/vigia_fio.py:860` `competencia_do_dia_entregue` lê a exportação vigente para o veto de `app/chamados/services/fio.py:1652` | `22c08b8e5d` e `29527010aa` | B, uma leitura por chave no memo da cerca |
| 126 | +1 | +1 | `app/chamados/services/disputa_emissao.py:2062` `pais_da_reabertura_no_s128` carrega o chamado-pai pela FK | `1897440688` | A*, por disputa candidata à reabertura |
| 128 | +1 | +1 | `app/chamados/services/disputa_emissao.py:2270` `_resolver_perguntas_por_chamado_resolvido` relê a disputa no fecho | `0a65a5d64a` | B, revalidação da disputa naquele ato |
| 129 | +1 | +1 | `app/chamados/services/disputa_emissao.py:2277` `_resolver_perguntas_por_chamado_resolvido` carrega as perguntas para a guarda de materialização em curso | `0a65a5d64a` | A*, por disputa, com nova carga em `app/chamados/models.py:2083` |
| 133 | +1 | +1 | `app/chamados/juizes.py:1109` `dia_da_pergunta_trancado` toca a FK `Disputa.colaborador` ao avaliar o fecho de `app/chamados/models.py:2086` | `e7e090ff0e` e `57796e4606` | A*, por disputa com FK fria |
| 134 | +1 | +1 | `app/chamados/juizes.py:1175` `dias_trancados` carrega a empresa da FK fria, detectada em `app/chamados/juizes.py:1117` | `e7e090ff0e` em `:1117`; blame de `:1175` [nao verificado] | A*, por escopo de fecho com empresa fria |
| 135 | +1 | +1 | `app/ponto/services/fechamento.py:1898` `periodo_trancado` lê `PeriodoFechado` pelo C7 com memo frio de `app/chamados/services/disputa_emissao.py:2269`. Chamada em `app/chamados/juizes.py:1197` | `8c4104361f`, `0a65a5d64a` e `e7e090ff0e` | B, revalidação da competência no escopo do fecho |
| 205 | 0 | +1 | `app/ponto/supra_juiz.py:673` `_linhas_da_conversa_csf` recarrega em lote perguntas e atos antes do segundo gate | `02323526d4` | A, recarga por invalidação seguida de outro gate |
| Base 77 | −1 | −1 | `app/chamados/reconciliador.py:859` sai a releitura só de `fechada_em` no fecho do E2 | `c2e8ce6480` | LEITURA |
| Par do E2 | −2 | −2 | `app/chamados/reconciliador.py:837` sai o `SAVEPOINT`/`RELEASE` do carimbo externo do E2. Permanecem os blocos da porta em `app/chamados/models.py:3759` e `app/chamados/models.py:4165` | `:837` tem blame `60fcf576d3` no range pela associação com `_efeito_da_lavra`. O par já existia na base. `:3759` é `6f0fe72aef`. Blame de `:4165` [nao verificado] | SAVEPOINT |
| Par da cerca | −2 | −2 | `app/chamados/services/disputa_emissao.py:2026` sai o `SAVEPOINT`/`RELEASE` da cerca do S143 do pai, que usa a cerca externa pelo ramo de `app/chamados/services/fio.py:1748` | `acd0e673c4` e `afda61fbd6` | SAVEPOINT |

No `n=3`, o diff bruto tira uma sequência do fecho do cartório da posição antiga e a põe antes do carimbo. Pareei as instruções deslocadas e os savepoints pelo bloco que protegem. A sonda `SELECT 1` muda de posição e vale zero. O `UPDATE` do carimbo ganha três campos, os dois `INSERT` do outbox ganham JSON, e a busca de pais passa de `EXISTS` a projeção de PK. Cada substituição conserva uma instrução. O saldo de **ESCRITA é zero**. `app/chamados/reconciliador.py:882`, `app/chamados/models.py:3754`, `app/ponto/portas/celula.py:1186`, `app/chamados/signals.py:400`, `app/chamados/models.py:3146`.

### 2. O diferencial de um para três chamados

**A hipótese de `supra_juiz.py:673` confere pela posição da consulta.** A base acrescenta **64** instruções e a candidata **65**. Após o mesmo `UPDATE` de relavra e os quatro `RELEASE`, a base entra no segundo gate com o `SAVEPOINT` em Q188. A candidata executa primeiro o `SELECT` de `chamados_perguntadisputa` em **Q205**, depois entra no gate em Q206. Os dois blocos de fecho e seus dois `INSERT` de follow-up adicionais explicam as outras 64 instruções nos dois lados. `x_q_base_3.norm:188`, `x_q_cand_3.norm:205`, `x_q_cand_3.norm:206`, `app/ponto/services/cartorio.py:1066`, `app/ponto/services/cartorio.py:1072`.

A instrução ORM é `_perguntas_da_conversa_csf('in', chamados_ids).annotate(_ato_csf=FilteredRelation('decisoes')).select_related('disputa', '_ato_csf').order_by('pk')`, avaliada no `for linha in linhas`. Ela seleciona por chamado de origem **ou** de destino. O novo carimbo ocorre dentro do lote, `acordar_celulas` limpa o memo inteiro, e o próximo gate chama o carregador com o lote completo. O terceiro gate observado reaproveita essa carga. O SQL integral e os PKs efetivamente atingidos ficam **[nao verificado]**. `app/ponto/supra_juiz.py:652`, `app/ponto/supra_juiz.py:673`, `app/ponto/supra_juiz.py:677`, `app/ponto/supra_juiz.py:712`, `app/ponto/supra_juiz.py:735`, `app/chamados/models.py:3881`, `x_q_cand_3.norm:237`.

### 3. MENOS-E-MAIS e efeito nos tetos

- **Q122, Q129 e Q116 têm as curas locais mais diretas.** Em Q122, acrescentar à projeção inicial, tanto por PK quanto pelo par colaborador/dia, os campos que `identidade_da_lavra` já exige. Em Q129, usar a mesma lista fresca de perguntas para a guarda de materialização e para `d.pode_fechar(perguntas=...)`, preservando a releitura própria de `d.fechar()`. Em Q116, trazer o corte da empresa junto com o dono em Q115 e entregá-lo ao juiz da janela, preservando o fallback de corte e a consulta da exportação vigente. Menos viagens, com os mesmos dados exigidos pelas três guardas. `app/chamados/models.py:3886`, `app/ponto/portas/celula.py:1156`, `app/chamados/services/disputa_emissao.py:2269`, `app/chamados/services/disputa_emissao.py:2277`, `app/chamados/models.py:2083`, `app/chamados/models.py:2148`, `app/chamados/services/fio.py:1704`, `app/ponto/janelas.py:48`, `app/chamados/services/vigia_fio.py:855`.
- **Q68 e Q205.** Em Q68, agrupar publicações pela identidade completa da foto e pela conexão no E2 sob a trava, com invalidação se mudar a foto ou a pendência da publicação. O E2 ainda precisa ler a única publicação deste selo. Em Q205, invalidar por PK de chamado, usando a origem e o destino da conversa alterada, inclusive os vínculos antigos e novos se a escrita os mover. Recarregar sob a mesma trava e no mesmo `agora` apenas quando o próximo gate precisar de uma entrada invalidada. A eliminação de Q205 nesta fixture depende dos vínculos concretos e fica **[nao verificado]**. `app/chamados/reconciliador.py:80`, `app/chamados/reconciliador.py:87`, `app/chamados/reconciliador.py:830`, `app/chamados/models.py:3857`, `app/ponto/supra_juiz.py:690`, `app/ponto/supra_juiz.py:712`, `app/ponto/supra_juiz.py:735`, `app/chamados/juizes.py:1259`.
- **Q105–Q112, Q114, Q126 e Q133–Q134.** Para a via e a relavra, compartilhar sob a trava a carga canônica de ausências, turnos, células e escalas pelas chaves do fato, usando os mesmos predicados e recortes. Para Q114, usar em lote a projeção do dia gravado, atualizada a cada escrita que mude esse dado. Para Q126, alimentar a FK do pai na carga do S128 quando a foto ainda valer no momento da decisão, com releitura se a cascata a invalidar. Para Q133–Q134, trazer o colaborador na releitura da disputa e carregar a empresa no próprio escopo fresco do C7. A equivalência e a economia dessas mudanças ficam **[nao verificado]**. `app/chamados/juizes.py:2029`, `app/chamados/juizes.py:2033`, `app/chamados/services/carga_pergunta_viva.py:146`, `app/escala/servico_jornada.py:403`, `app/chamados/services/fio.py:1686`, `app/chamados/services/disputa_emissao.py:2062`, `app/chamados/services/disputa_emissao.py:2270`, `app/chamados/juizes.py:1175`.

**Abaixo de ambos os tetos é possível na projeção, ainda sem medida.** Só Q205, se eliminado, dá **255/319**. Q122 + Q129, a uma consulta a menos por cenário em cada cura, dão **253/318**. Com Q116 também absorvida em Q115, a projeção é **252/317**, abaixo de ambos. O mutante fornecido mede apenas a economia de Q53 e chega a **254/319**. As três curas propostas juntas e seu efeito real ficam **[nao verificado]**. `x_red_medida_c74.txt:6`, `x_red_medida_c74.txt:9`, `app/chamados/models.py:3886`, `app/chamados/services/disputa_emissao.py:2277`, `app/chamados/services/fio.py:1704`, `app/ponto/janelas.py:61`.

### 4. C8

- **255 (`n=1`)** — há cura na origem para leituras comuns aos dois cenários. O C8 final deve usar a medida após a cura e o saldo por sítio acima. `app/ponto/tests/test_selo_chokepoint_escrita.py:218`, `app/ponto/tests/test_selo_chokepoint_escrita.py:348`.
- **320 (`n=3`)** — além das mesmas curas, há a recarga da conversa em Q205. O C8 final deve registrar o custo residual dela se a nova medição ainda o mostrar. `app/ponto/tests/test_selo_chokepoint_escrita.py:254`, `app/ponto/supra_juiz.py:673`, `app/ponto/supra_juiz.py:735`.

## 11/12 22:31 · sessao fcd292f0a33d · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: corrigir Cartório, sonda P13 e foto da grade e retirar as cargas redundantes | onde: app/ponto/services/cartorio.py:1638

Conferi os **35 blobs** do patch contra a cópia. Rodei **93 testes em memória**, com `SimpleTestCase` adaptado, e reapliquei os oito mutantes em recortes dirigidos. Os **315 OK** são do recibo fornecido. A cópia veio sem `.git` e a execução local via `manage.py` parou na importação de `django.core`. Identidade Git independente, resultado da inteira em voo, incidência em produção e efeito financeiro [nao verificado]. `diff_resto35.patch:1` · `x_red_a14.txt:1` · `app/manage.py:11` · `app/chamados/tests/e4_catracas.py:5`

## 1. Os cinco bloqueios de A11

| Obrigação | Veredito e contraexemplo |
|---|---|
| **Cartório** | **Aberto, bloqueio 1.** A folga real recuperou o hash histórico e o trabalho sem vínculo com zero previsto ainda recebe `PREVISTO_COM_DIA_INDEFINIDO`. O filtro novo continua duplicando parte da classificação. Reproduzi uma célula de 07/11 com parcial aprovada e todos os marcos dispensados. Mudar o piso de 04/11 para 10/11 manteve `concorde` e a lista de protestos vazia, mas trocou a impressão e provocou nova lavra com `pulados=0`. O classificador já sabe que a parcial ficou sem resto. `app/ponto/services/cartorio.py:1635` · `app/ponto/services/cartorio.py:1658` · `app/ponto/supra_juiz.py:358` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:344` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:368` |
| **P13, dia** | **Resolvido no juiz.** A única S de 20/11 às 06h, julgada em 19/11, deixa a pergunta de 20/11 em `slot_sem_lastro`. A vinculada legada sem `data_evento` usa o dia do contexto. Quando a primeira viva sem vínculo pertence a outro dia, o juiz segue até a PK 3. O caminho `data_hora` conserva o instante declarado. `app/chamados/juizes.py:276` · `app/chamados/juizes.py:302` · `app/chamados/juizes.py:894` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:451` · `app/chamados/tests/test_c6_p13_sem_banco.py:37` · `app/chamados/tests/test_c6_p13_sem_banco.py:58` |
| **P13, teto** | **Resolvido no juiz.** Às 05h, a S das 06h fica fora da prova com ou sem vínculo. Às 06h, a vinculada entra. O mesmo instante recorta as candidatas e a alimentação do mapa por PK. `app/chamados/juizes.py:269` · `app/chamados/juizes.py:299` · `app/ponto/turnos.py:3167` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:466` |
| **DIFF, diagnóstico** | **Resolvido na apuração exibida.** A sonda oferece previsto `123` na primeira leitura e `456` na segunda. O comando imprime `123` e `dia_trab=False`, com uma consulta a cada fonte. O detalhe também publica os pares recebidos pela regra. `app/ponto/calculador/alimentacao.py:602` · `app/ponto/calculador/regras.py:766` · `app/ponto/management/commands/diff_calculador.py:229` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:332` |
| **O111** | **Resolvido no consumidor e no selo.** Dois objetos com a mesma entrada preservam dias diferentes pela identidade do período. A falta da segunda chave levanta `KeyError`. Resultado sem períodos tem contador próprio. `app/ponto/management/commands/diff_calculador.py:162` · `app/ponto/management/commands/diff_calculador.py:180` · `app/ponto/tests/test_dia_da_jornada_e_legivel.py:74` |

**Bloqueio 2 — a sonda TSV do P13 aborta no caminho sem vínculo.** Reproduzi uma S viva sem origem, no slot e no dia certos. O juiz devolve `slot_janela`, mas o rastreador guarda o último filtro, `timestamp__lte=agora`. O renderizador procura `timestamp__gte` nesse filtro e levanta `KeyError`, abortando o lote. A prova existente percorre a vinculada. `app/chamados/juizes.py:272` · `app/chamados/juizes.py:895` · `app/chamados/management/commands/medir_ramo_slot_celula.py:75` · `app/chamados/management/commands/medir_ramo_slot_celula.py:160` · `app/chamados/management/commands/medir_ramo_slot_celula.py:280` · `app/chamados/tests/test_medir_ramo_slot_celula.py:79`

## 2. O que os testes provam [nao verificado]

- **P13 e C6.** A8 usa o juiz real do dia, mas fornece o instante do slot. As provas C6 montam a carga e exercitam a seleção com o mapa por PK dublado. A prova legada entrega a pergunta com `data_evento=None` diretamente à carga. Os chamadores normais partem do recorte por `data_evento`, portanto esse teste cobre a montagem interna, enquanto a seleção de legado pelo lote normal fica fora da prova. Mover a fixture antiga para o instante da saída corrige a cronologia do caso positivo. A8 preserva a consulta negativa anterior à saída. `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:466` · `app/chamados/tests/test_c6_p13_sem_banco.py:45` · `app/chamados/tests/test_e3_c8b_sem_banco.py:432` · `app/chamados/services/tarefa_do_dia.py:576` · `app/chamados/services/tarefa_do_dia.py:676` · `app/colaboradores/services/calendario.py:197`
- **Cartório e censo.** Os casos de folga e zero previsto cobram efeitos distintos de lavra. C7 calcula o hash esperado com o serializador real e dubla o classificador. A3 injeta `cob_status=None` porque extrai um trecho abaixo da atribuição. Esse ajuste mantém a fixture sem cobertura e deixa a leitura da cobertura fora da prova. A14 compara o registro de 49 derivações e 8 pareadores com o censo executado da fonte. `app/ponto/tests/test_dia_da_batida_resto35a8.py:344` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:368` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:128` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:145` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:127` · `app/core/tests/test_medida_turno_do_par.py:137` · `app/core/tests/test_medida_turno_do_par.py:480`
- **DIFF e O111.** O teste de diagnóstico distingue uma leitura de duas. O111 fornece um mapa deliberadamente divergente por identidade e cobra o efeito no comando. A fixture fixa o mapa de pontualidade vazio, deixando sem prova a impressão dos pares. `app/ponto/tests/test_dia_da_batida_resto35a8.py:77` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:332` · `app/ponto/tests/test_dia_da_jornada_e_legivel.py:80`

## 3. Mutantes

| Mutante | Motivo da falha reproduzida |
|---|---|
| `a13_m01_c6_dia_legado` | O dia nulo causa `TypeError` na composição da janela, convertido pelo teste em falha de asserção. Prova a quebra dessa implementação, com alcance sobre a montagem. `app/chamados/tests/test_c6_p13_sem_banco.py:49` |
| `a13_m02_c6_candidatas_slot` | A primeira viva de outro dia esconde a PK 3, no lote e no avulso. `app/chamados/tests/test_c6_p13_sem_banco.py:58` |
| `m01_cartorio` | A impressão indiscriminada muda o hash da folga dos dois lados do piso e da folga com sobra em C7. `app/ponto/tests/test_dia_da_batida_resto35a8.py:344` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:162` |
| `m02_p13_dia` | Pertencer ao mapa basta para aceitar a PK de outro dia, com ou sem vínculo. `app/ponto/tests/test_dia_da_batida_resto35a8.py:430` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:451` · `app/chamados/tests/test_c6_p13_sem_banco.py:74` |
| `m03_p13_teto` | A S das 06h prova o slot às 05h. A mutação composta cai no filtro da candidata futura. `app/ponto/tests/test_dia_da_batida_resto35a8.py:466` |
| `m04_diff_insumos` | O relatório afirma `dia_trab=True` quando a apuração recebeu `False`. `app/ponto/tests/test_dia_da_batida_resto35a8.py:332` |
| `m05_o111_mapa` | A impressão usa a identidade do primeiro período duas vezes. A asserção que cai é a do mapa impresso. `app/ponto/tests/test_dia_da_jornada_e_legivel.py:83` |
| `m06_diff_nao_decide` | O relatório perde a exclusão de atraso e saída antecipada e mantém só a noturna. `app/ponto/tests/test_dia_da_batida_resto35a8.py:325` |

**Sobreviventes confirmados nos recortes.** Retirar só `ate=agora` das duas consultas do mapa passou **47/47**. Com escala 22–06, uma E de 21/11 às 05h pertence a 20/11 no ato das 05h. Deixar a S das 14h entrar no mapa desloca a E para 21/11, e a pergunta perde a testemunha. Fixar `_pont=None` no DIFF passou **28/28** e apagaria `PARES` do relatório. Tirar `or parcial` do Cartório passou **130/130** e deixaria de invalidar a impressão de uma parcial aprovada **com** marco faltante quando o piso cruza o dia. `app/chamados/juizes.py:299` · `app/ponto/turnos.py:3167` · `app/ponto/management/commands/diff_calculador.py:229` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:77` · `app/ponto/services/cartorio.py:1639` · `app/ponto/supra_juiz.py:364`

## 4. Limites do diff

O patch fornecido preserva `motor_calculo_v2.py` e o registro de juízes. O novo recorte do hash do Cartório ainda duplica decisão do supra-juiz, já contado no bloqueio 1. O patch estreita a captura existente do P13 e retira o fallback civil dos caminhos centrais do DIFF. Restam capturas anteriores na grade e no DIFF, além do fallback da porta compartilhada que converte erro de `eh_dia_trabalho` em `True`. O controle de setembro guardado lê só o mensal. O diff independente de `app/docs` e zero escrita efetiva na competência guardada ficam [nao verificado]. `diff_resto35.patch:1` · `app/ponto/services/cartorio.py:1638` · `app/chamados/juizes.py:834` · `app/ponto/management/commands/reconciliar_grade.py:136` · `app/ponto/management/commands/diff_calculador.py:104` · `app/ponto/management/commands/diff_calculador.py:143` · `app/ponto/calculador/alimentacao.py:512` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:281`

## 5. A6 e A9

O DIFF padrão de A6 manteve **2 h × 2 h** no dia julgado. A autópsia manteve **120/120 min**, ou **120/0 min** ao retirar a saída final, com abertura só em 21/11. Em A9, o DIFF ainda inclui o dia colapsado e exclui as rubricas sem decisão. O P13 escolhe a PK pelo dia julgado. O Cartório conserva o caso de zero previsto, com a falha de impressão descrita no bloqueio 1. A autópsia ficou **neutra à lei A9** e consome os turnos e minutos do juiz. `app/ponto/tests/test_dia_da_batida_resto35a8.py:142` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:190` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:291` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:368` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:430` · `app/ponto/management/commands/e6_piso_autopsia.py:67` · `x_laco_a9_r.md:3`

**Bloqueio 3 — a grade intermitente ainda mistura duas fotos no mesmo ato.** No `handle` real em memória, a primeira leitura trouxe E 02h e S 08h de 21/11. Uma E retroativa de 20/11 às 19h, visível só na releitura da âncora, consumiu a marca das 02h. A grade de 21/11 passou a ter uma saída faltante e o plano mudou de vazio para `MARK_UNMAPPED=1`. A sonda A8 dubla justamente a montagem. `app/ponto/management/commands/reconciliar_grade.py:85` · `app/ponto/management/commands/reconciliar_grade.py:168` · `app/escala/utils.py:1638` · `app/escala/utils.py:1694` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:247`

## 6. MENOS-E-MAIS

**Bloqueio 4 — retirar a alimentação que ficou sem consumidor.** No C6, o `OR` por `pergunta_origem_id` já carrega todas as vinculadas e a busca sem vínculo só usa `ts ±20 min`. Compor D/D+1 alarga a consulta global sem alimentar uma seleção adicional. Retirar esse bloco passou **47/47** no recorte. No DIFF, a consulta extra de `Batida` alimenta somente `brutas` do oráculo, campo que a porta de rubricas descarta. No Cartório, `Batida` ainda é importada e repassada ao corpo após perder seu consumidor. `app/chamados/services/carga_pergunta_viva.py:110` · `app/chamados/services/carga_pergunta_viva.py:130` · `app/chamados/juizes.py:246` · `app/ponto/management/commands/diff_calculador.py:199` · `app/ponto/calculador/nucleo.py:106` · `app/ponto/calculador/alimentacao.py:520` · `app/ponto/calculador/alimentacao.py:543` · `app/ponto/services/cartorio.py:1039` · `app/ponto/services/cartorio.py:1102`

## 7. Despacho

**Ainda sem despacho para opus final.** Fechar as quatro obrigações e repetir os REDs pela lavra da parcial dispensada, pelo TSV sem vínculo e pela montagem intermitente com a mesma foto. Isolar também o RED do mapa P13 com a candidata presente e outra marca posterior ao ato. A inteira de aceite segue no rito de mão única. Separadamente, o inventário da obra-mãe ainda lista **35 sítios `J`** e a célula estrutural segue vermelha. `app/ponto/services/cartorio.py:1638` · `app/chamados/management/commands/medir_ramo_slot_celula.py:167` · `app/escala/utils.py:1639` · `app/chamados/juizes.py:299` · `CLAUDE.md:153` · `app/ponto/tests/test_contract_no_batida_date.py:413` · `app/core/contratos_estruturais.py:225`

_12299 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
