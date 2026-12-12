# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 22:11** · publicado em **11/12/2026 22:12** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 22:11 · sessao f3d7b9fe81ac · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**bloqueia 1.** O RED da c72 registrou **255 queries para teto 254** com um chamado fechado e **320 para teto 318** com três. O commit `403ca82e6` acrescentou um `SELECT` de `CelulaDia` por publicação, logo após o save parcial. A atribuição dos dois deltas por SQL e pilha fica **[nao verificado]**. [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:5) · [celula.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/portas/celula.py:1330)

A releitura é necessária no escritor atual para publicar o hash da foto gravada. Em memória, o mutante `gravada = cel` eliminou a consulta e publicou um hash incorreto quando `julgada_em` havia sido alterado por outra instância. A entrega ficou restrita ao relatório. [test_o_outbox_celula.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_o_outbox_celula.py:264) · [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:13)

**130 testes em memória passaram.** O recorte ORM parou no import de `django.core`. O comando para a pista do Code está no relatório. [manage.py](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/manage.py:11) · [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:17) [nao verificado]

## 11/12 22:11 · sessao b7f54742e040 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: tratar como OBRA e verificar dinheiro exportado | onde: O58.py:[nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA [nao verificado]	100	31	131	3961	nao-medido	OBRA	saida raspada: 10=100/3000, 11=31/961, total=131/3961; dinheiro nao informado; linhas do codigo [nao verificadas]

## 11/12 22:10 · sessao 583ac88cb27f · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

Entreguei a candidata f22 em [app/r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1), com o estado dos sete itens do delta, os 15 patches de mutação, o comando do recorte e a mensagem de commit proposta. [nao verificado]

Os 27 casos restaurados passaram na execução local sem banco. A prova adicional da foto `8793` também passou, e quatro mutantes falharam nas asserções registradas. [Recibo local](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/mutantes_f22/candidata-sem-banco.txt:20) · [Contrato de feriado](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/mutantes_f22/feriado-sem-banco.txt:14) · [RED-CERTO](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:17) [nao verificado]

**Bloqueia 7.** O recorte Django/PostgreSQL, os REDs pendentes e a sombra de produção seguem [nao verificado]. [Comando para o Code](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:43)

## 11/12 22:08 · sessao 44d438cb1053 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: corrigir cadastro ou enviar lista ao DP | onde: [nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA	4	0	4	[nao verificado]	nao-medido	SAIDA-SIMPLES	sonda_leitura: 10 candidatos 4 5 sem_txt 4; 11 candidatos 0 0 sem_txt 0; 10+11 4 5. O limite de 10 colabs distintos não é atingido; exportação de dinheiro errado não foi medida nos dados apresentados.

## 11/12 22:06 · sessao 689c9ad2dc74 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

Entreguei a c23 em [app/r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:1).

- **A27.** A colisão envolve a saída de D+1. Como a resposta é devolvida sem veredito, C7 mantém a disputa aberta. Substituí a exigência de chamada ao beco pela verificação de C7 e mantive a prova de que validação, plantio e devolução ocorrem sob a mesma trava. [A27](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_a27_recusa_com_dono.py:334) · [C7](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/models.py:2077)
- **m08.** O patch remove o filtro de colisão e antecipa uma saída que deveria seguir no lote. Com `AtoDoPlantioMudou` importável, o processo pai recebeu a asserção esperada e sua causa. Foram 42 testes, uma falha de asserção e zero erros. [Patch](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/mutantes_c23/m08-antecipa-todas.patch:3) · [Asserção](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:803) [nao verificado]

**114 testes sem banco passaram.** O comando dos seis módulos parou na importação de `django.core`. O A27, o evento/Vigia e o m08 no runner paralelo do Django ficam **[nao verificado]**. [Recorte executado](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:17) · [Importação](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/manage.py:11) [nao verificado]

## 11/12 22:04 · sessao 8c09a2cc21df · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entreguei a volta A14 em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1).

- **Catraca e C8c.** Registrei as 49 derivações medidas. A única baixa foi `_plantio_na_hora_do_slot`, que na A12 passou a ler o dia pela porta existente. As duas entradas de `migrar_data_evento_dia_do_turno.py` continuaram no censo. A A13 acrescentou zero derivações e o selo C8c passou. [Censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:5) [nao verificado]
- **Cartório.** A fixture agora fornece `cob_status=None`, o valor que o corpo de produção calcula quando não há cobertura. A asserção original passou. [Teste](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a3.py:127) [nao verificado]
- **RED-CERTO.** `m02_p13_dia` apaga a exigência de que a PK pertença ao dia cobrado e falhou em seis asserções. `m03_p13_teto` retira o limite do ato da busca e do mapa por PK, fazendo a saída das 06h servir de prova às 05h. Falhou em duas asserções. Ambos aplicaram na A13 e rodaram em memória com zero erros. [Mutantes e provas](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:12)

**Execução:** 92 testes passaram no recorte A13 e 307 testes distintos passaram em memória na lista L. Os dois comandos Django pararam por falta de `django.core`. Os oito testes ORM e a certificação do recorte integral ficam pendentes para o Code e o opus verificador. [Execução](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:19) [nao verificado]

## 11/12 21:57 · sessao 48fe041ae489 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

A c21 está entregue em [app/r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1), com os comandos de teste e a mensagem de commit. O diff se limita aos três arquivos de teste autorizados e ao relato. `app/r.md:5`, `app/r.md:21`, `app/r.md:40`.

No ensaio em memória, as duas recusas falharam na c19 com `ValidationError not raised` e passaram na c20 com as mensagens esperadas. O leitor do legado retornou `[('Seg', 15, 60)]` nas duas bases. `app/r.md:11`.

Mutantes esperados por teste: 157, **m1 e m2**. Recusa do horário diário, **m3 e m2**. Aviso do legado ao DP, **m2**. `app/r.md:15`, `app/r.md:16`, `app/r.md:17`.

Suite Django, persistência das fixtures e morte dos mutantes na suite **[nao verificado]**. `app/r.md:19`.

## 11/12 21:55 · sessao b98071448bce · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

Ajustei o selo c42 para contar pedidos com `autor_id`, `motivo` e `ator`. As asserções de zero e um pedido, autoria do veto, gravado e rollback foram preservadas. [Selo c42](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_e4b_c42_recalculo_regen.py:82)

O M19 volta a contar todo JSON não nulo como pedido financeiro. Com o dublê da consulta, a asserção de **zero pedidos na regeneração sem cobrança** matou o mutante. O patch ficou sem aplicação na cópia. [M19](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/mutantes_c72/M19-json-preenchido-como-pedido.patch:5) · [Asserção](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_e4b_c42_recalculo_regen.py:133)

Passaram 130 testes em memória. O recorte ORM c71 + c42 e a certificação Code/opus ficam **[nao verificado]**. O comando completo e a mensagem de commit estão em [app/r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1). [nao verificado]

## 11/12 21:53 · sessao 76c04b1b1fad · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

PAREI no censo fechado. Os 7 bloqueios seguem abertos, e os itens 1 a 7 do delta ficam pendentes. [app/r.md](/home/ronald/wt-codex-competencia-paga-um-juiz-091131/app/r.md:1)

O censo precisa admitir três caminhos para concluir o corte da cobrança individual:

- `app/chamados/models.py` ainda declara o campo, a constraint e o predicado da origem tipada. Apagar a `0061` isoladamente deixaria o ORM esperando uma coluna ausente. `app/chamados/models.py:4725` · `app/chamados/models.py:4772` · `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py:16`
- `app/templates/chamados/disputa_admin.html` ainda mostra o prazo e envia `cobrar_pergunta`. `app/templates/chamados/disputa_admin.html:29`
- `app/chamados/templatetags/chamados_tags.py` ainda define a tag e o filtro dessa interface e importa o serviço individual que o delta manda retirar. `app/chamados/templatetags/chamados_tags.py:17`

O relatório traz os mutantes planejados, o comando do recorte para o Code e a mensagem de commit proposta. A correspondência com os 27 casos históricos e a execução do RED-CERTO estão [nao verificado]. `app/r.md:11` · `app/r.md:25` · `app/r.md:57`

## 11/12 21:53 · sessao a5268ed9817c · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Restaurei a guarda anterior do piso do Art. 71 no `TipoEscala`, com a assinatura e as mensagens da main. O par padrão e os horários por dia voltaram a chamar o mesmo juiz. [models.py:347](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:347) · [models.py:578](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:578) · [models.py:697](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/models.py:697)

**Bloqueia 3.** Dois testes da obra esperam aceitar cadastros que a guarda anterior recusa. O terceiro cria a escala 157 com pausa zero no `setUpTestData` e encontra a recusa antes de testar a lista do DP. O ajuste exige editar esses três arquivos fora do censo de escrita. [Teste da 157:13](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/tests/test_intervalo_piso_art71_cadastro.py:13) · [Teste do override:16](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/escala/tests/test_hpd_art71.py:16) · [Fixture do DP:71](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:71) [nao verificado]

Em memória, os três mutantes falharam por `ValidationError not raised`. O `m1` remove a chamada em `clean()`, o `m2` baixa o piso de 60 para 30 min e o `m3` remove a chamada do validador diário. Os patches foram entregues sem aplicação na cópia. [r.md:15](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:15)

A suíte Django e a inteira da c20 ficam **[nao verificado]**. Os comandos para o Code e a mensagem de commit estão no [r.md:27](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:27). [nao verificado]

## 11/12 21:51 · sessao 3f28706efc0c · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: registrar o impacto como OBRA | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
O277	63	113	125	281	nao-medido	OBRA	[nao verificado] Saída raspada informa 63 e 113 colaboradores por competência e 125 distintos no total; os campos de horas não comprovam dinheiro exportado errado. O corte do aval diz que, fora do caso abaixo de 10 colaboradores e sem dinheiro errado exportado, o resultado é OBRA.

## 11/12 21:50 · sessao 54f2d60d95f5 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | proximo: registrar corte | onde: O10.py:[nao verificado]
[nao verificado]	16	18	33	36	nao-medido	OBRA	sonda_leitura O10.py; x_aval.txt: abaixo de 10 colabs e sem dinheiro errado exportado = SAIDA-SIMPLES [nao verificado]

## 11/12 21:50 · sessao cae90abdd26b · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar pareamento antes de medir | onde: JV1-MERGE-FILA.py:[nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA	0	0	0	0	nao-medido	SONDA-FALHOU	sem_par_mensal nas competências 10 e 11; código da cópia não pôde ser lido [nao verificado]

## 11/12 21:50 · sessao 33a1bd3d9a6c · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: bloqueia 7 | proximo: registrar a reducao e integrar f21 com a espinha completa | onde: app/chamados/services/cobranca.py:329

**DECIDIDO PELA LEI, CLAUDE.md 7b, L-001, L-002 e L-007 — (ii) REDUZIR ESCOPO | contestável.** A f21 deve integrar K10, o cadastro pela tela com trilha e todos os leitores previstos. O BACKLOG exige que guarda, recálculo, Fio, exportação/K9, vigia e célula migrem na mesma obra e diz expressamente “meia migracao nao pousa”. As fatias podem ser preparadas em separado, com um único commit de integração para a troca da espinha. K6 continua respondendo pela entrega do TXT, e K9 conserva a lavra individual pelo holerite. `CLAUDE.md:199–206` · `app/docs/LEIS.md:59–65` · `app/docs/BACKLOG.md:2504` · `app/docs/CORTES.md:426–427`

O LAÇO disparou em `cobranca.py`, com **6 → 5 → 7** bloqueios e alta de **2** na comparação que aciona o rito. Os laudos registram **15 caminhos no diff f12→f16 e 15 no f16→f20**. O recorte passou de **224 para 316 testes**, mais 92, e a f20 ainda registrou **8 falhas e 4 erros** nos 27 casos exercitados fora dele. A obra divergiu no escopo: a adaptação do botão passou a envolver prazo próprio, classificação na pauta, migração de origem e adiamento de julgamento ordinário. O crescimento líquido em arquivos e linhas entre f12 e f20 está **[nao verificado]**. A cópia de leitura traz K9 com TXT ou holerite e a pauta em `cobranca.py:221–283`. As referências à candidata vêm dos anexos, e a identidade Git da árvore está **[nao verificado]**. `x_verif_f12_r.md:1` · `x_verif_f12_r.md:11` · `x_verif_f16_r.md:1` · `x_verif_f16_r.md:19` · `x_verif_f20_r.md:1–15` · `x_verif_f20_r.md:27` · `x_red_f20.txt:1` · `app/folha/export.py:702` · `app/chamados/services/cobranca.py:221–283`

### MENOS-E-MAIS e ENTRADA-DE-OBRA

- **Cobrança individual e pauta.** A ação existente já manda o aviso e tem RBAC, recusa por área e limite diário. O corte manda usar esse botão. Encaminho a interação de silêncio aberto com o admin à fatia já registrada `E4C-F5-SILENCIO-ADMIN`, em série com a integração e usando K10 para o destino. Nessa fatia cabe o botão existente na âncora canônica, com devolutiva fiel ao envio. Sem âncora, cabe aviso simples na decisão do admin. Saem da obra o SLA individual, a inscrição na pauta por esse SLA e a origem tipada criada para sustentá-los, inclusive `0061`. Na integração ficam a classificação por K10, a fila da F2 e a lista textual ao DP. A incidência real da cobrança individual e das duas perguntas no mesmo pai, em colaboradores e dias, está **[nao verificado]**. `CLAUDE.md:162–167` · `CLAUDE.md:220–225` · `app/chamados/views_cobrar.py:24–57` · `app/chamados/services/fio.py:98–118` · `app/docs/RELATO.md:5927–5928` · `app/docs/PROMPTS.md:2696` · `app/docs/BACKLOG.md:2202` · `x_verif_f20_r.md:3`
- **K9 e D3.** Cabe trava na origem: usar a trava de Empresa já compartilhada com a marca, antes de Colaborador, e reler K9 no `atomic` de escrita. Isso fecha a corrida nas três portas existentes. Validação cadastral ou aviso simples deixam aberta a janela entre a leitura da lavra e a escrita. Em D3 e no cartório, corrigir a aquisição na entrada do ato e retirar a ampliação do adiamento à lavra ordinária. A incidência real das corridas está **[nao verificado]**. `CLAUDE.md:162–167` · `app/folha/export.py:599–649` · `app/ponto/portas/celula.py:247` · `app/ponto/portas/celula.py:685–701` · `app/ponto/portas/celula.py:919–929` · `x_verif_f20_r.md:5–7` · `x_f19_r.md:7–16`
- **FURO4.** Fica nesta obra pelo aval que o enfileirou aqui. A leitura usa a foto congelada e o aviso simples ao DP traz os dois números. A fixture `8793` demonstra a classe do defeito, e a rubrica usada na 09 real está **[nao verificado]**. Uma validação no cadastro atual, sozinha, é insuficiente para ler o TXT histórico. `app/docs/PROMPTS.md:3341` · `app/docs/LEIS.md:155–156` · `app/folha/export.py:215–220` · `x_verif_f20_r.md:9`

### Delta do contrato f21

1. **Cobrança.** Em `views_cobrar.py`, `cobranca.py` e `tarefa_do_dia.py`, remova a extensão de SLA/pauta individual. Prove **2 perguntas, 1 pai**: `sem_token` e sucesso do aviso simples deixam prazo e pauta intactos, com **0 falso aviso**. O prazo legado vencido segue com **1** pessoa. Mate o mutante que volta a gravar prazo individual no pai. `app/chamados/views_cobrar.py:44–57` · `app/chamados/services/cobranca.py:241–258` · `x_verif_f20_r.md:3`
2. **Destino e resposta.** Preserve sem ato → colaborador, silêncio aberto → admin e entregue ou pago → DP. Prove pagamento posterior e veto de POST por PK em HTML/API/PWA, com **0 respostas novas** após veto e rollback integral após falha de resgate. Mate os mutantes que pulam K10 ou deixam a resposta fora da transação. `app/docs/RELATO.md:5927` · `app/docs/CORTES.md:598` · `x_verif_f16_r.md:23–25` · `x_verif_f20_r.md:21`
3. **D3 e cartório.** Em `relavra_via.py` e `cartorio.py`, prove Empresa tardia recusada com estado e trilha intactos, lote de **2 empresas** em `celula_veredito_velho` e `RuntimeError` propagado na rota que adia em commit real, se necessária. Mate `mx23` na asserção explícita da precedência, com a ordem real e sem limpeza manual de sentinelas. `app/folha/export.py:643` · `x_verif_f20_r.md:5` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:157` · `x_red_f20.txt:14`
4. **K9.** Em `ponto/portas/celula.py`, prove com **2 conexões** que a marca confirmada veta editar, regenerar e reverter, com **0 escritas** quando falta `apesar_da_lavra`. Mate o mutante que volta a ler só antes do `atomic`. Preserve o RED com marca isolada, **0 TXT e 0 holerite**, que derruba o mutante K10→K6 na asserção do veredito `True`. Inclua 10 sem TXT e sem marca como controle. `x_verif_f20_r.md:7` · `x_f20b_r.md:24–26` · `app/ponto/tests/test_guarda_10_b.py:163`
5. **FURO4.** Em `folha/export.py` e `vigia_txt.py`, prove **1 falta** na foto com `8792` e `8793`, data recuperada, aviso com **2 números** e **0 regravações** da 09. Mate o mutante da rubrica fixa pela igualdade da data recuperada e dos valores do aviso. `app/folha/export.py:215–220` · `app/folha/services/vigia_txt.py:91` · `x_verif_f20_r.md:9`
6. **Migrações.** Retire `chamados/0061` com a extensão de cobrança. Em `folha/0014`, prove ida aditiva, carga idempotente até **08/2026** e volta após uso com restauração integral de marcas, inativações e trilha. Exija **0 linhas alteradas na 09**. Mate o mutante que inclui setembro pela igualdade do estado anterior da 09. `app/docs/PROMPTS.md:2416` · `app/ponto/services/fechamento.py:39–53` · `x_verif_f20_r.md:15`
7. **RED-CERTO.** Restaure os **27 casos** de cartório, C13, feriado e OS6 com as asserções de efeito. Para cada caso novo, guarde patch, teste, asserção e traceback no HEAD, candidata e mutante. Identifique os controles já verdes no HEAD. O recibo de **316 OK e 15/15 com `rc=1`** indexa as execuções. `mx23` teve **7 erros** e a causa de cada um está **[nao verificado]**. `x_verif_f20_r.md:11` · `x_red_f20.txt:1–16` · `app/docs/PROMPTS.md:3224–3225`
8. **Queda dos bloqueios.** O **1** cai pela regressão do falso aviso, **2–4** pelas provas de efeito, **5** pelos casos restaurados e recibos por asserção, **6** pelos selos e pela sombra na árvore de pouso e **7** pela retirada de `0061` e restauração provada de `0014`. A contagem segue **7** até colher essas evidências. `x_verif_f20_r.md:3–15` · `CLAUDE.md:199–206` [nao verificado]

### Pouso e pós-deploy [nao verificado]

**Pré-requisitos do pouso.** A frase `corte Ronald: juiz competencia_ja_paga nasce` está ausente de `CORTES.md` e consta literalmente em `PROMPTS.md:2328`. Registre esse corte já dado no commit de integração e regenere `MAPA-JUIZES.md` e `MAPA.md`, com K10 e o enunciado vigente de K9. Exija os selos verdes, a inteira e o opus final da mesma árvore, além da vaga e da precedência da espinha nos dois pontos nomeados pelo corte. O laudo f20 registra também a ausência do juiz de dia aberto no mapa desde a base. `app/docs/PROMPTS.md:2328` · `CLAUDE.md:70–72` · `CLAUDE.md:155–161` · `app/docs/LEIS.md:69` · `bin/tests/test_juiz_novo_tem_corte.sh:39–45` · `app/docs/CORTES.md:581` · `app/docs/MAPA.md:215` · `x_verif_f20_r.md:13`

**Sombra antes do pouso.** Com a candidata e cadastro real em leitura, publique o primeiro mês confirmado, o DRY por empresa e tripla até **08/2026**, saídas da cobrança por destino, colaboradores que mudam de estado, lista DP por `pk`/`colNN`, estoque novo do admin por colaborador/dia/empresa, DIFF da 10 por colaborador/rubrica e igualdade antes/depois dos hashes do gravado e do TXT da 09. Surpresa frente a **1.134 chamados ou 620 colaboradores** pede **PAREI com a tabela**. O estoque do admin é informativo. Os resultados da candidata, o primeiro mês e os hashes reais estão **[nao verificado]**. `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/PROMPTS.md:2416` · `app/docs/PROMPTS.md:2970` · `x_verif_f20_r.md:13`

**Pós-deploy.** Ronald marca **10/2026 das empresas 2, 3 e 4** pela tela, com trilha e desfazimento pela mesma porta. O apply histórico usa a relação aprovada no DRY e a reversão já provada. A lista da 10 leva ao DP o DIFF do devido por colaborador e rubrica. A **09/2026 permanece sob `GUARDA_COMPETENCIA`**, fora da carga, do backfill e de qualquer apply desta obra. O literal de `EC141-PA9-PA10-1112-1250` está **[nao verificado]**. `app/docs/BACKLOG.md:2504` · `app/docs/CORTES.md:581` · `app/docs/PROMPTS.md:2967–2970` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/services/fechamento.py:1079–1105` · `app/ponto/services/fechamento.py:1674`

## 11/12 21:49 · sessao a56328427f8e · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 0 | proximo: fornecer acesso ao script da sonda | onde: [nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
VIVA-[nao verificado]	1	1	1	[nao verificado]	nao-medido	SONDA-FALHOU?	[nao verificado]

A saída fornecida contém contagens, mas não inclui traceback, erro de execução ou saída vazia que demonstre falha da sonda; também não permite vincular a obra VIVA nem comprovar dias ou dinheiro exportado errado. Não posso concluir `SONDA-FALHOU` nem aplicar o corte sem ler o script da sonda e os arquivos locais. [nao verificado]

## 11/12 21:49 · sessao 239585fb8dd2 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: confirmar o nome da obra e se houve dinheiro errado exportado | onde: JANELA-DO-NOTURNO-CRAVADA.py:1 [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	0	0	0	[nao verificado]	nao-medido	[nao verificado]	Saída raspada mostra zero colaboradores; não permite confirmar dias, o nome da obra no comentário inicial nem dinheiro errado exportado.

## 11/12 21:48 · sessao 9a7130c49b73 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c71 entregue parcialmente.** Os itens 1–4 estão na cópia, sem commit. O item 5 precisa de autorização para editar o filtro do selo c42, único ponto fora do censo fechado. [Laudo r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) · [Filtro do selo c42](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_e4b_c42_recalculo_regen.py:82) [nao verificado]

**130 testes passaram em memória.** Os quatro REDs novos do C27 falharam por asserção em `403ca82e6` e passaram na candidata. A regressão C5/C15N era dos dublês. O laudo registra a comparação com a c42 e os comandos do recorte. ORM e certificação Code/opus **[nao verificado]**. [REDs e recorte](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:13)

Os cinco mutantes reprovaram seus selos por asserção:

- **M14** volta a permitir a baixa silenciosa quando falta a origem esgotada. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:172)
- **M15** autoriza o legado de A quando o despertar válido pertence a B. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:193)
- **M16** move a catraca para fora da captura e deixa a falha de A interromper o dreno. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:225)
- **M17** volta a aceitar zero da invalidação sem conferir o carimbo e a guarda. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_folha_online_defasagem_c27_fila.py:421)
- **M18** faz o dublê devolver a instância do save na releitura. [Selo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:273)

O M13 reconstituído também reprovou em memória. A reexecução dos patches originais M01–M13 fica **[nao verificado]**. [Laudo](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:27)

## 11/12 21:45 · sessao 1de7ab29551d · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 2 | proximo: conferir script e distinguir colabs e dinheiro exportado | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A saída fornecida tem linhas para as competências 10 e 11, mas não identifica colabs distintos nem dinheiro errado exportado; nome da obra e código da sonda: [nao verificado]

## 11/12 21:45 · sessao 5334ae8899b6 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 7 | proximo: corrigir a pauta, a ordem das travas e a leitura da 09, depois repetir os REDs e fechar a sombra | onde: app/chamados/services/cobranca.py:329

1. **F12.1 — Faltando na origem da pauta.** A nota do ato conserva o limite diário, e painel e placar usam a evidência gravada após sucesso do FCM. Ainda há um caminho para falso aviso. Se A é cobrada no chamado-pai com `sem_token` e B segue viva e calada na mesma disputa, B faz o ramo legado ler o prazo vencido que A gravou no pai. Reproduzi em memória com os corpos reais da pauta e dublês de leitura. Com uma pergunta, zero avisados. Com as duas, um avisado, com zero notas de envio. O teste atual monta uma pergunta. **Acréscimo exato:** use a origem do prazo já registrada na trilha para impedir que o ramo legado conte como aviso um prazo aberto pela cobrança individual. Cubra duas perguntas no mesmo pai com `sem_token`, sucesso e prazo de cobrança legada. `app/chamados/views_cobrar.py:79` · `app/chamados/views_cobrar.py:116` · `app/chamados/services/cobranca.py:102` · `app/chamados/services/cobranca.py:111` · `app/chamados/services/cobranca.py:329` · `app/chamados/tests/test_competencia_paga_f7_fila.py:574`

2. **F12.4 — Faltando na ordem e no caminho adiado.** O dono do reuso já exige Empresa antes de Colaborador. D3 ainda aceita Empresa registrada tarde, pois só chama a guarda quando a Empresa está ausente. O cartório passou a adiar também a lavra ordinária com entrada em `cods`, inclusive quando os códigos do dia estão vazios. Essa nova rota usa o `on_commit(robust=True)` legado, que retém erros inesperados do julgamento após o commit. **Acréscimo exato:** faça D3 conferir a precedência com a mesma guarda do reuso. Restrinja o adiamento aos atos que precisam da Empresa e faça a nova rota propagar erro inesperado, tratando explicitamente a recusa esperada de reuso. Prove Empresa tardia em D3 com estado e trilha intactos e injete `RuntimeError` no callback de um commit real. Cubra também o lote de duas empresas em `celula_veredito_velho`, que chama o cartório sob um único `atomic` ordenado por colaborador. A recusa nesse lote em execução está [nao verificado]. `app/chamados/models.py:3353` · `app/chamados/services/relavra_via.py:232` · `app/ponto/services/cartorio.py:1158` · `app/ponto/services/cartorio.py:1752` · `app/ponto/services/cartorio.py:2438` · `app/ponto/services/cartorio.py:2498` · `app/ponto/management/commands/celula_veredito_velho.py:155`

3. **K9 — Feito no juiz, faltando serialização nas portas de célula.** K9 lê K10 e o holerite publicado do próprio colaborador. O RED da f20b grava a marca pela porta, com fixture sem TXT nem holerite, e exige o veredito real. Editar, regenerar e reverter consultam a lavra antes do `atomic` de escrita. A marca pode confirmar depois dessa leitura e a escrita prosseguir com o resultado anterior. **Acréscimo exato:** releia K9 no ato de escrita sob a mesma trava de Empresa que `marcar` usa, respeitando Empresa → Colaborador. Prove, em duas conexões, que uma marca confirmada antes da escrita veta as três portas sem `apesar_da_lavra`. Ocorrência em produção [nao verificado]. `app/folha/export.py:721` · `app/folha/tests/test_k6_competencia_entregue.py:33` · `app/folha/tests/test_k6_competencia_entregue.py:65` · `app/folha/services/competencia_paga.py:83` · `app/ponto/portas/celula.py:247` · `app/ponto/portas/celula.py:680` · `app/ponto/portas/celula.py:714` · `app/ponto/portas/celula.py:909`

4. **FURO4 — Faltando compatibilidade entre o TXT emitido e a leitura congelada.** Reproduzi em memória com as funções reais. Um bloco sintético de uma falta na rubrica configurada `8793` passa no validador, no hash e na contagem. A leitura congelada levanta `ValueError` porque o leitor só aceita `8792`. Com `8792`, recupera a data. O mesmo defeito pode deixar o aviso ao DP com o número do TXT indeterminado. **Acréscimo exato:** faça a montagem, a validação e a leitura compartilharem a regra de pertencimento dos registros de falta da foto. Cubra rubrica configurada diferente de `8792` e prove a reconstrução e o aviso a partir do mesmo TXT congelado. Rubricas usadas na 09 real [nao verificado]. `app/folha/models.py:48` · `app/folha/export.py:215` · `app/folha/export.py:266` · `app/folha/export.py:798` · `app/folha/export.py:840` · `app/folha/export.py:852` · `app/folha/export.py:931` · `app/folha/services/vigia_txt.py:91`

5. **F12.5 — Faltando RED-CERTO e há testes já vermelhos fora do recorte.** Em execução local sem banco, os **27 casos** de adiamento, C13, feriado e OS6 ficaram verdes na cópia da main. Na candidata houve **8 falhas e 4 erros**. Adiamento e C13 param nos dublês dos imports novos de trava. OS6 já falhava na f16 e ainda alcança dublês sem a autoridade de pagamento. **Acréscimo exato:** atualize esses dublês para o contrato atual, mantendo as asserções de adiamento, releitura da célula, carimbo e retenção de setembro. Depois junte, para cada mutante, teste, asserção e traceback da base, da candidata e da mutação, identificando os controles já verdes na base. `app/ponto/tests/test_cartorio_adiamento.py:28` · `app/ponto/tests/test_cartorio_adiamento.py:56` · `app/ponto/tests/test_cartorio_c13_sem_banco.py:32` · `app/ponto/tests/test_os6_turno_aberto_saida.py:481` · `app/chamados/models.py:379` · `app/ponto/services/cartorio.py:2424` · `app/docs/PROMPTS.md:3224`

6. **F12.6 — Faltando prova de pouso.** O enunciado de K9 foi corrigido no registro. Rodei o selo do mapa em leitura e ele rejeitou a ausência de K10 e do juiz de dia aberto, este último já ausente na base. `MAPA.md` também traz o enunciado antigo de K9. O DRY só imprime o total e o anexo traz as referências de 1.134 chamados e 620 colaboradores, com a medição da candidata [nao verificado]. **Acréscimo exato:** na árvore de pouso, registre o literal e regenere os mapas. Junte primeiro mês confirmado e DRY por empresa e tripla até 08/2026, saídas da cobrança por destino, colaboradores que mudam de estado, lista DP por `pk`/`colNN`, estoque novo do admin por colaborador/dia/empresa, DIFF da 10 por colaborador/rubrica e hashes antes/depois do gravado e do TXT da 09. Surpresa frente a 1.134 ou 620 pede **PAREI com a tabela**. Vaga, precedência da espinha, inteira e opus da mesma árvore [nao verificado]. `app/core/juizes.py:188` · `app/core/juizes.py:222` · `app/core/juizes.py:365` · `bin/tests/test_mapa_juizes.sh:45` · `app/docs/MAPA.md:215` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/docs/PROMPTS.md:2970` · `app/folha/management/commands/carregar_competencias_pagas.py:73`

7. **Migrações — Ida aditiva no esquema, volta com perda após uso.** `folha/0014` derruba o cadastro e seu histórico na volta. `chamados/0061` derruba a origem tipada e seu backfill na ida alcança atos pelo texto literal em qualquer competência, inclusive 09 se houver atos elegíveis. A guarda manual da 09 está ativa e a prova sintética compara gravado, conteúdo e hash. Linhas reais atingidas pela migração e integridade da 09 em produção [nao verificado]. **Acréscimo exato:** delimite o backfill aos atos autorizados e prove que ele preserva a 09. Antes de baixar o esquema após uso, preserve a tabela e os valores da origem tipada, com prova de restauração. `app/folha/migrations/0014_competenciapagaforadosistema.py:14` · `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py:4` · `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py:16` · `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py:28` · `app/ponto/services/fechamento.py:39` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:206`

### Opção A e mão única

- **Opção A feita na entrada.** O botão posta na rota existente com PK da pergunta e âncora canônica, escolhida pelo destino ou pelo pai. O POST preserva RBAC, área e limite diário. Sem âncora, o silêncio permanece na decisão do admin. O controle positivo de resposta pela API após a cobrança e antes do pagamento voltou. O item F12.1 segue parcial pelo vazamento da pauta do bloqueio 1. `app/templates/chamados/disputa_admin.html:29` · `app/chamados/services/fio.py:118` · `app/chamados/views_cobrar.py:43` · `app/chamados/views_cobrar.py:73` · `app/chamados/views_cobrar.py:104` · `app/chamados/tests/test_competencia_paga_f7_fila.py:342` · `app/chamados/tests/test_competencia_paga_f7_fila.py:394`
- **F12.2 feito na cobrança individual.** A mesma exceção da consulta a `TemplatePush` é relançada antes do FCM. O transporte inesperado também sobe. `sem_token` continua resultado esperado. O texto padrão continua para cadastro ausente ou incompleto, e os outros chamadores conservam o tratamento legado. Há prova de rollback externo com zero toque. O alcance adicional que engole erro está no cartório, no bloqueio 2. **F12.3 segue feito** na transação comum, com prova de rollback após o resgate real. `app/comunicados/services.py:85` · `app/comunicados/services.py:97` · `app/chamados/fcm_utils.py:89` · `app/chamados/fcm_utils.py:108` · `app/chamados/tests/test_competencia_paga_f7_fila.py:632` · `app/chamados/tests/test_competencia_paga_f7_fila.py:686` · `app/chamados/services/disputa_emissao.py:1534` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:361`
- **LEI-AKITA 7 e 2.** `marcar` e `desfazer` concentram a escrita do cadastro com trava e trilha estrita. Admin e carga delegam a eles. Os leitores de pagamento conferidos passam pelo singular ou pelo lote de K10. `gerar_celulas` usa a tabela para enumerar candidatas e deixa o veredito a K9. Guarda e comparação do TXT leem a entrega por K6. A lacuna encontrada no consumo de K9 é o momento da leitura, no bloqueio 3. `app/folha/services/competencia_paga.py:12` · `app/folha/services/competencia_paga.py:83` · `app/folha/services/competencia_paga.py:104` · `app/folha/admin.py:52` · `app/folha/management/commands/carregar_competencias_pagas.py:87` · `app/chamados/services/tarefa_do_dia.py:415` · `app/chamados/services/fio.py:1648` · `app/ponto/management/commands/gerar_celulas.py:169` · `app/ponto/services/fechamento.py:1845` · `app/folha/services/vigia_txt.py:244`

### Mutantes, sentinela e asserções

O recibo registra **316 OK e 15 mutantes com `rc=1`**. Os 15 blobs da cópia conferem com os prefixos de destino do patch f16→f20. Comparei as árvores locais identificadas pelos hashes. Identidade Git e ancestralidade [nao verificado]. O recibo permite localizar as testemunhas abaixo. A asserção que efetivamente derrubou cada execução da pista está [nao verificado], salvo a reexecução isolada de C7 descrita na tabela. `x_red_f20.txt:1` · `x_red_f20.txt:16` · `diff_f16_f20.patch:1` · `app/chamados/tests/test_c7_tela_admin_encerra.py:802`

| Mutantes | Regra que a testemunha verifica |
|---|---|
| `envio`, `pauta`, `prefixo` | Placar e painel após commit, zero avisados após `sem_token`, zero envio com apenas a nota do ato. `app/chamados/tests/test_competencia_paga_f7_fila.py:598` · `app/chamados/tests/test_competencia_paga_f7_fila.py:607` · `app/chamados/tests/test_competencia_paga_f7_fila.py:627` |
| `antecipado`, `transporte`, `leitura-template-individual` | Zero toque no rollback, exceção real do transporte e mesma exceção da consulta com zero FCM. `app/chamados/tests/test_competencia_paga_f7_fila.py:648` · `app/chamados/tests/test_competencia_paga_f7_fila.py:662` · `app/chamados/tests/test_competencia_paga_f7_fila.py:686` |
| `cartorio`, `ordem`, `veto` | Devolução ao dono antes de esperar pela Empresa, recusa da Empresa tardia e veto de reuso após confirmar o pagamento. `app/chamados/tests/test_competencia_paga_cartorio.py:33` · `app/chamados/tests/test_competencia_paga_cartorio.py:102` · `app/chamados/tests/test_e1_v15d.py:258` |
| `correcao`, `localtime`, `k9`, `mx25` | Nota e projeção corrigidas, hora e offset locais, veredito real de K9 com marca isolada, botão com campo e destino corretos. `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:105` · `app/chamados/tests/test_competencia_paga_f7_fila.py:371` · `app/folha/tests/test_k6_competencia_entregue.py:70` · `app/chamados/tests/test_competencia_paga_f7_fila.py:302` |
| `mx23` | A testemunha isolada agora assevera a presença da Empresa antes da primeira trava do Colaborador. A mutação antecipa essa trava e os **7 errors** são compatíveis com a recusa explícita `EntregaNaoTravada` já relatada na f18. Os sete tracebacks da f20 e a causa individual de cada erro estão [nao verificado]. Os totais sozinhos não fecham essa prova. `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:157` · `app/chamados/services/relavra_via.py:232` · `app/folha/export.py:649` · `x_red_f20.txt:14` |
| `mx43-c7` | Reexecutei a asserção AST em memória. A candidata passou e o mutante caiu acusando exatamente `cobrar_colaborador` e `frase_da_cobranca` no encerramento. `app/chamados/tests/test_c7_tela_admin_encerra.py:802` |

**Sentinela e relógio.** A f19 limpa sentinelas de Colaborador na preparação, deixando os de Empresa e as travas reais na transação do teste. Isso simula parte do commit. Vazamento entre commits reais [nao verificado]. O teste concorrente observa uma espera real no PostgreSQL, mas injeta a classificação da célula e o episódio do acervo. Passa `agora=INSTANTE` ao cartório, enquanto o emissor ainda lê `_tz.now()`. Dependência do resultado desse teste no relógio real [nao verificado]. Falta a prova do chamador real, sem limpeza manual da fila de callbacks. `app/chamados/tests/test_f5_v3_guarda_sob_trava.py:28` · `app/chamados/tests/test_competencia_paga_cartorio.py:70` · `app/chamados/tests/test_competencia_paga_cartorio.py:77` · `app/chamados/tests/test_competencia_paga_cartorio.py:95` · `app/chamados/services/disputa_emissao.py:569`

### MENOS-E-MAIS

- **A mais.** O sininho comum agora segura Colaborador durante a chamada de rede, o lote continua fora dessa trava, e o FCM estrito relança token inválido antes da limpeza que o transporte legado faz. O escopo que só quer `exportada` chama o marco inteiro, que consulta o TXT duas vezes. O filtro da pauta também muda o universo de `calados_sem_canal`. A tarefa em lote usa K10 para suprimir exposições administrativas gerais, inclusive `fato_em_ausencia` sem pergunta, além de usar K10 para o destino específico da ressuscitada. `app/chamados/views_cobrar.py:64` · `app/chamados/views_cobrar.py:91` · `app/chamados/views_cobrar.py:214` · `app/chamados/fcm_utils.py:89` · `app/ponto/services/fechamento.py:1823` · `app/ponto/services/fechamento.py:1845` · `app/chamados/services/cobranca.py:320` · `app/chamados/services/tarefa_do_dia.py:385` · `app/chamados/services/tarefa_do_dia.py:652`
- **A menos.** Sumiu o controle explícito da 10 sem TXT **e sem marca**. Os selos AST de lavra para o arquivo inteiro foram substituídos por provas comportamentais em ramos de regeneração e edição, reduzindo o universo verificado. As duas inspeções posicionais de correção deram lugar a nota integral e projeção, com os recibos da API preservados. O POST HTML da cobrança com `Accept: text/html` permanece sem prova. A lista DP tem função e prova por PK, mas sua emissão operacional ainda precisa constar da sombra. `app/ponto/tests/test_guarda_10_b.py:163` · `app/ponto/tests/test_contract_competencia_lavrada.py:151` · `app/ponto/tests/test_contract_competencia_lavrada.py:217` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:104` · `app/chamados/tests/test_e4c_f5_voltaB_sitios.py:118` · `app/chamados/tests/test_competencia_paga_f7_fila.py:272` · `app/chamados/views_cobrar.py:132` · `app/chamados/services/fio.py:298`

## 11/12 21:44 · sessao adf4c7a46f4c · - · - · origem=Ronald (tmux)

- **K10 e K9.** As escritas do cadastro ficam em `marcar` e `desfazer`, ambos com trava de Empresa e trilha estrita. Admin e carga delegam. O pagamento consulta K6 e a marca da tripla. Marco, reuso, D3, cobrança e destinos consultam K10. `gerar_celulas` enumera candidatas e deixa a decisão ao K9. O RED K9 grava uma marca real pela porta, numa fixture sem TXT ou holerite, e exige `True` do juiz. `app/folha/services/competencia_paga.py:12`, `:35`, `:83`, `:104` · `app/folha/admin.py:49` · `app/folha/management/commands/carregar_competencias_pagas.py:87`, `:112` · `app/ponto/services/fechamento.py:1847` · `app/chamados/services/fio.py:1652` · `app/chamados/services/relavra_via.py:254` · `app/chamados/services/cobranca_folha.py:62` · `app/chamados/services/tarefa_do_dia.py:415`, `:656` · `app/chamados/services/vigia_fio.py:832` · `app/ponto/management/commands/gerar_celulas.py:171`, `:184` · `app/folha/export.py:723` · `app/folha/tests/test_k6_competencia_entregue.py:65`.

- **FURO4 bloqueia.** Reproduzi em memória um TXT com uma falta na rubrica configurável 8750. Emissão, validador, hash e contagem passaram, e a leitura da foto lançou `ValueError` por falta inconferível. O controle 8792 devolveu a data. A nova leitura usa um literal e o escritor usa o cadastro da empresa. Faça a leitura da foto reconhecer o bloco emitido pela autoridade do layout, conserve a rubrica da foto no ramo guardado e cubra o mesmo caso por exportação e aviso. Configuração efetiva da 09 [nao verificado]. `app/folha/models.py:48` · `app/folha/export.py:215`, `:266`, `:798`, `:818`, `:840`, `:852`, `:931`, `:1188` · `app/folha/services/vigia_txt.py:91`.

- **Janela concorrente nas células.** Editar, regenerar e reverter leem K9 antes de adquirir as travas de escrita. A marca externa pode confirmar depois dessa leitura. A edição toma somente Colaborador, enquanto `marcar` toma Empresa. Regenerar toma Empresa apenas no ramo com cobrança e reaproveita a resposta anterior de K9. Tome Empresa → Colaborador nas portas que escrevem e releia K9 antes da escrita. Cubra o commit concorrente com duas conexões. Ocorrência real [nao verificado]. `app/ponto/portas/celula.py:247`, `:263`, `:274`, `:680`, `:690`, `:714`, `:909`, `:918` · `app/folha/services/competencia_paga.py:83`, `:89`.

- **09 e migrações.** A linha manual continua ativa, a guarda depende de K6 e a prova sintética compara hash do gravado, conteúdo e hash do TXT. Igualdade real [nao verificado]. A ida das migrações é aditiva. `0061` atualiza metadado pelo literal em qualquer competência e pode atingir atos elegíveis da 09. Na volta, `0061` remove a origem tipada e `0014` derruba o cadastro e seu histórico. Faça o recorte explícito da 09 no backfill ou confirme que a interseção é vazia e preserve os dados novos antes de qualquer rollback de esquema, com restauração provada. `app/ponto/services/fechamento.py:39`, `:1873` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:206`, `:218` · `app/chamados/migrations/0061_decisao_origem_cobranca_individual.py:4`, `:16`, `:28` · `app/folha/migrations/0014_competenciapagaforadosistema.py:14`.

- **Pouso.** Rodei o selo de mapa em leitura. Na candidata ele retornou `rc=1` por K10 e pelo juiz de dia aberto, cuja ausência já provoca falha na base. `MAPA.md` e `MAPA-JUIZES.md` trazem K9 antigo. Regenere os mapas e o diagrama junto com o literal a partir de `CORTES.json`. O DRY imprime total, e o formatador da lista DP só tem chamadas em testes. Faltam primeiro mês, triplas por empresa, sombra com destino das saídas e mudanças de estado, lista DP por `pk`/`colNN`, estoque novo do admin, DIFF da 10 e hashes da 09. Vaga e precedência na árvore de pouso [nao verificado]. `bin/tests/test_mapa_juizes.sh:45` · `app/docs/MAPA.md:215` · `app/docs/MAPA-JUIZES.md:126` · `app/core/management/commands/gerar_diagrama.py:923` · `app/docs/PROMPTS.md:2328` · `app/docs/CORTES.md:581`, `:598` · `app/folha/management/commands/carregar_competencias_pagas.py:73`, `:81` · `app/chamados/services/fio.py:298` · `app/chamados/tests/test_competencia_paga_f7_fila.py:53`.

- **MENOS-E-MAIS.** A mais, o escopo de só exportadas chama o marco inteiro, inclui segunda consulta ao TXT via K10 e carrega o conteúdo dos TXT quando só precisa da vigência. A menos, o controle anterior de recálculo da 10 sem TXT e sem marca foi substituído pelo caso com marca. Os selos AST que vigiavam todo o arquivo das portas de célula e uma terceira derivação deram lugar a testes comportamentais de edição e regeneração em ramos específicos, com instrumentação real e um dublê marcador da origem. `app/ponto/services/fechamento.py:1823`, `:1845` · `app/folha/services/competencia_paga.py:39` · `app/ponto/tests/test_guarda_10_b.py:163` · `app/ponto/tests/test_contract_competencia_lavrada.py:97`, `:186`, `:217`, `:311`.

_12263 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
