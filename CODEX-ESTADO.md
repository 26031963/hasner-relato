# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 22:23** · publicado em **11/12/2026 22:25** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 22:23 · sessao a75bebc732fd · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: disponibilizar leitura da copia para identificar a obra e conferir as colunas | onde: O277.py:[nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A saida fornecida contem 63, 113 e 125 para semanal_sem_flag_sdf, mas nao traz cabecalho; a ferramenta de leitura da copia falhou. [nao verificado]

## 11/12 22:23 · sessao b092f1a04618 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: disponibilizar leitura de O10.py | onde: O10.py:1 [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	16 [nao verificado]	18 [nao verificado]	33 [nao verificado]	36 [nao verificado]	nao-medido	[nao verificado]	A saída mostra os números, mas não foi possível ler O10.py para confirmar o ID ou o significado das colunas: a ferramenta de leitura não iniciou [nao verificado].

## 11/12 22:23 · sessao abf93a11dc59 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: disponibilizar leitura da copia e verificar dinheiro exportado | onde: JV1-MERGE-FILA.py:1 [nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	0 [nao verificado]	[nao verificado]	nao-medido	NAO-CONCLUSIVO	[nao verificado]

A saída fornecida registra `10+11 0`, mas a cópia do script não pôde ser lida porque a ferramenta de execução estava indisponível. Assim, não foi possível identificar a obra nem confirmar o significado das colunas ou se houve dinheiro errado exportado. [nao verificado]

## 11/12 22:22 · sessao 19d2f5e1ecf5 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: inspecionar a sonda e medir dinheiro exportado | onde: [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	1	1	1	5	nao-medido	SONDA-FALHOU	[nao verificado]: saída informa ERROR chamados.materializacao; não foi possível acessar a cópia para identificar a obra, verificar a causa ou propor correção segura do script.

## 11/12 22:22 · sessao f5623b0496c1 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: alinhar a leitura do DP à autoridade do cadastro e revisar o efeito do legado fora da lista | onde: app/relatorios/pendencias.py:171

Os dois bloqueios são o cálculo paralelo de jornada e pausa no relatório e a mudança de comportamento do cadastro e da grade no recorte de aviso ao DP. A guarda anterior do Art. 71 ficou intacta. `app/relatorios/pendencias.py:153–184`, `app/escala/models.py:671–723`, `app/escala/models.py:831–839`, `app/escala/models.py:578–618`.

### 1. Diff líquido contra a base

Reconstruí o blob de `models.py` da base em memória invertendo o patch. O hash bateu com `888b369b4`. `_validar_intervalo_piso_legal` e `piso_intervalo_art71` são idênticos byte a byte. A guarda continua julgando o turno **bruto** do par padrão e de cada entrada do mapa diário que chega ao juiz. Continua dispensando o padrão sem início ou fim, o modo fixo sem par completo e o override sem intervalo informado. Continua sem isenção por indenização ou SDF. A 157 sintética de 12 h e 0 min em modo duração já era recusada na base, inclusive numa edição que passa por `save()`. `x_diff_base_c21.patch:1`, `app/escala/models.py:6–21`, `app/escala/models.py:578–618`, `app/escala/models.py:690–699`, `app/escala/models.py:797–806`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13–24`.

A trava nova de intervalo rejeitada pelo LAÇO saiu do cadastro. O universo que **chega** à guarda mudou por validações anteriores do `clean()`. A base aceitava a chave HPD `'00'` por conversão com `int()` e aceitava semanal não vazio como `'0,1,'`. A c21 recusa ambos, inclusive ao salvar um cadastro existente por motivo alheio ao intervalo. Vazio semanal já era recusado na gravação. `x_diff_base_c21.patch:1`, `app/escala/models.py:347–353`, `app/escala/models.py:671–723`, `app/escala/models.py:805–806`.

### 2. Lista do DP

- **Autoridade.** O relatório lê os marcos do cadastro e compartilha a tabela de pisos. Ele recompõe o turno, escolhe as pausas, mede a união das janelas dentro do turno e subtrai o total. Em memória, 08h–14h30 com pausa de 30 min foi recusado pelo cadastro, que julga 390 min brutos, e omitido pelo DP, que julga 360 min líquidos. O leitor da L-032 também diverge. Com janela escalar de 60 e um único override de 30, `intervalo_cadastrado` devolveu 60 e o DP listou 30. `app/escala/models.py:603–618`, `app/relatorios/pendencias.py:135–184`, `app/ponto/juiz_batida.py:153–180`, `app/docs/LEIS.md:80`.
- **Vigência.** A lista usa `q_vinculo_cobre_a_data`, equivalente em SQL a `vinculo_cobre_a_data`, e consulta os tipos por PK, uma vez cada. A geradora da célula fica fora dessa seleção. A fixture cobre a inativa sem fim, a vencida, a sucessora, a encerrada com fim inclusivo e dois vínculos com o mesmo tipo. A view limita o universo aos colaboradores ativos da empresa selecionada, com os filtros de posto ou praça. `app/escala/alimentacao.py:213–237`, `app/relatorios/pendencias.py:194–197`, `app/relatorios/views_pend.py:16–34`, `app/relatorios/views_pend.py:87–90`, `app/escala/services/furos_diarios.py:240–254`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:98–140`.
- **157.** A fixture prova uma linha para a 157 obtida pelo cadastro e o template exibe código, ocorrência e link quando editável. O dado raspado relata 720 min e 0 min. A exibição em produção depende do vínculo vigente no universo da tela e dos campos lidos pelo relatório. Vínculo, isenções, exibição real e entrega ao DP [nao verificado]. `x_laco_c16_r.md:20`, `app/relatorios/pendencias.py:194–210`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:71–80`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:131–140`, `app/templates/relatorios/pendencias_cadastro.html:30–46`.
- **Semanal legado.** `'0,1,'` e `''` produzem `None` e uma linha de correção, sem atribuir dias de trabalho. A integração cobre `'0,1,'`. O vazio foi conferido pelo leitor em memória. `app/escala/models.py:701–708`, `app/relatorios/pendencias.py:200–205`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:85–87`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:131–140`.

### 3. B1 a B5

| Item | Veredito na c21 |
|---|---|
| **B1 · SDF** | Fora do aviso imediato por decisão do LAÇO. A lista exclui indenizáveis e exibe a conferência manual de SDF. A futura trava com a fonte O275 continua pendente. Na origem, duração omitida ainda pode deixar o default preexistente de 60. `x_laco_c16_r.md:3`, `app/docs/BACKLOG.md:238–246`, `app/escala/models.py:108–110`, `app/escala/services/cadastro_tipo.py:240–248`, `app/relatorios/pendencias.py:206–207`, `app/templates/relatorios/pendencias_cadastro.html:25`. |
| **B2 · Pausas** | Os exemplos de duplicata e janela fora do turno foram tratados na lista. A geometria geral ficou com a O87. A autoridade da medição continua aberta dentro da implementação da lista. Em memória, só o segundo par de 30, com duração gravada de 60, gerou aviso de 30 no DP e passou no juiz do cadastro. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:27–50`, `app/relatorios/pendencias.py:172–182`, `app/escala/models.py:608–618`, `app/escala/models.py:639–656`, `x_laco_c16_r.md:12`. |
| **B3 · Vigência** | Resolvido para o universo da tela. A consulta aplica a vigência inclusiva e deduplica por tipo. `app/escala/alimentacao.py:227–237`, `app/relatorios/pendencias.py:194–197`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:104–138`. |
| **B4 · Legado** | Resolvido para a renderização de `'0,1,'` e vazio. O efeito fora da lista continua aberto. O semanal indeterminado passa ao vínculo e pode chegar à geração da célula. `app/escala/models.py:703–708`, `app/escala/models.py:837–839`, `app/escala/models.py:1381–1387`, `app/relatorios/pendencias.py:200–205`, `app/ponto/portas/celula.py:1038–1044`. |
| **B5 · Modo gravado** | Resolvido. Só o segundo par mantém `duracao`. O teste relê o valor persistido e exige `intervalo_livre=True` no DNA, ata de 60 min e nenhuma pausa fixa. `app/escala/models.py:797–806`, `app/escala/tests/test_intervalo_piso_art71_cadastro.py:37–53`. |

### 4. Escopo literal e leitor semanal

O diff fornecido deixa intactos `fabrica_da_celula.py`, o mecanismo de pautas, `motor_calculo_v2.py`, `GUARDA_COMPETENCIA`, a exportação e `core/juizes.py`. A lista acrescenta consultas e renderização. O `except` do validador HPD converte erro de formato em `ValidationError`. O caminho novo ainda usa comportamentos de substituição preexistentes. `marcos_do_dia` usa o escalar quando faltam marcos no override, e 5x2/6x1 capturam `ValueError` de folga e seguem pelo padrão do ciclo. Na própria lista, `None` do 12x36/24x48 deixa passar os sete rótulos da semana, sem determinar a fase do vínculo. `x_diff_base_c21.patch:1`, `app/ponto/services/fechamento.py:39`, `app/escala/models.py:335–345`, `app/escala/models.py:682–685`, `app/escala/models.py:831–866`, `app/relatorios/pendencias.py:158–182`, `app/relatorios/views_pend.py:76–90`.

Para dias válidos, a resposta semanal se mantém. Para `''`, muda de `True` para `None`. Para `'0,1,'`, muda de `ValueError` para `None`. Para `'00,1'` ou `'0,7'`, muda de uma resposta booleana para `None`. `dias_trabalho_semanais()` é compartilhado pelos caminhos novos, mas o campo ainda tem leitores próprios no rótulo canônico e no motor. `x_diff_base_c21.patch:1`, `app/escala/models.py:394–408`, `app/escala/models.py:455–459`, `app/escala/models.py:701–723`, `app/escala/models.py:837–839`, `app/ponto/motor_calculo_v2.py:2584–2592`.

### 5. Testes e mutante [nao verificado]

- **157 recusada e HPD de 9 h com 15 min recusado.** Os dois conferem a mensagem integral do Art. 71. A 157 exige a origem `duracao` em `clean()`. O HPD exige `horarios_por_dia[0]` em `save()`, com 9 h brutas. Erros de formato, código ou outro campo não satisfazem essas asserções. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:13–24`, `app/escala/tests/test_hpd_art71.py:17–25`, `app/escala/models.py:593–601`, `app/escala/models.py:693–699`.
- **Fixture do DP.** `bulk_create` prepara o legado e permite testar a lista. Ela prova os tipos selecionados e um único link da 157. O texto de 0 min é cobrado na página inteira, então pode vir de outra linha. A asserção de SDF cobra o texto de conferência. O teste separado do HPD legado exige exatamente `('Seg', 15, 60)`. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:71–87`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:131–140`, `app/escala/tests/test_hpd_art71.py:27–43`.
- **Mutante sobrevivente.** Em `app/relatorios/pendencias.py:182`, trocar por `if piso == 60 and declarado < piso - 1:`. Uma segunda-feira de 08h–17h com pausa de 12h–12h59 some da lista. Executei os seis testes de pausas em memória com o original e o mutante. Todos passaram nas duas versões, e o caso de 59 min mudou de `[('Seg', 59, 60)]` para `[]`. As fixtures de integração exercitam 0 e 15 min, que o mutante preserva. Execução Django e suíte inteira com este mutante [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:17–60`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:71–80`, `app/escala/tests/test_hpd_art71.py:27–43`.
- O recorte fornecido registra 94 OK, m1/m2/m3 com 1/10/1 falhas e suíte de 19.949 testes OK, com 95 *skips* e 43 falhas esperadas. As asserções específicas dos três logs e a execução independente da suíte [nao verificado]. `x_recorte_c21.txt:1–19`. [nao verificado]

### 6. Quem mais lê e o que muda

- **Admin, wizard e demais gravações.** O admin e o wizard passam pela validação do tipo. O wizard devolve a mensagem ao usuário. Os novos vetos de semanal e chave HPD também alcançam cópia de tipo, reclassificação com `update_fields` e aceite de folga via chamado quando o tipo tem dado atingido. O importador AEJ encontrado está em `.disabled`. Seu `get_or_create` reaproveita pelo código e, na criação, os campos fornecidos não incluem semanal nem HPD. Uso em produção [nao verificado]. `app/escala/admin.py:11–15`, `app/escala/views_wizard.py:98–112`, `app/escala/services/cadastro_tipo.py:135–136`, `app/escala/services/cadastro_tipo.py:308–309`, `app/escala/services/cadastro_tipo.py:376–406`, `app/chamados/services/limbo_folgas.py:87–94`, `app/ponto/legacy/aej_importer.py.disabled:93–106`, `app/escala/models.py:805`.
- **Cron e `gerar_celulas`.** O cron das 05h50 chama a geração, que calcula pelo vínculo e persiste `CelulaDia`. No caminho sem foto de folgas, um semanal vazio que antes produzia trabalho pode agora gerar `trabalha=None`, sem os marcos de trabalho no DNA. `'0,1,'` pode seguir por esse caminho sem a exceção anterior. Leitores de previsão, inclusive o cálculo semanal no motor, recebem o novo valor quando consultam esse caminho do vínculo. Incidência na frota ou em valores apurados [nao verificado]. `app/config/crons.py:426`, `app/ponto/management/commands/gerar_celulas.py:345–350`, `app/escala/models.py:837–839`, `app/escala/models.py:1381–1387`, `app/ponto/portas/celula.py:1038–1044`, `app/ponto/management/commands/gerar_celulas.py:85–103`, `app/ponto/motor_calculo_v2.py:3743–3747`.
- **Telas existentes.** A rota de Cadastro ganha a tabela e também pode classificar como `LIMBO` o legado que agora responde `None`. A própria integração exige essa classificação na lista por colaborador. A rota de Espelho repassa a data à mesma `_base` e continua usando `pendencias_espelho`. `app/relatorios/views_pend.py:76–101`, `app/escala/services/furos_diarios.py:300–321`, `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:131–138`.

## 11/12 22:21 · sessao b1f394cf43bf · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: disponibilizar leitura do script para conferir a medicao | onde: [nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	[nao verificado]	A saida fornecida nao tem cabecalhos; a leitura da copia falhou porque o executavel do ambiente nao foi encontrado [nao verificado].

## 11/12 22:18 · sessao 416676c3f516 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: verificar script e medir colaboradores distintos e exportacao | onde: [nao verificado]

```tsv
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	[nao verificado]	nao-medido	INDETERMINADO	[nao verificado]
```

A saída fornecida apresenta contagens por categoria, mas não mostra a união de colaboradores distintos nem identifica dinheiro errado já exportado [nao verificado]. Não há erro de sonda visível no dado fornecido [nao verificado].

A ferramenta de leitura da cópia falhou ao iniciar; por isso não foi possível conferir a primeira linha do script, interpretar suas colunas ou fornecer referências `arquivo:linha` [nao verificado].

## 11/12 22:18 · sessao bac08032f351 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a sonda e medir dinheiro exportado errado | onde: [nao verificado]
[nao verificado]	9	8	9	464 [nao verificado]	nao-medido	INCONCLUSIVO	contagens fornecidas no dado raspado; obra, significado de 464 e dinheiro exportado nao verificados; acesso a copia indisponivel [nao verificado]

## 11/12 22:18 · sessao 82e5abaa13f7 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a primeira linha da sonda e medir dias e dinheiro exportado errado | onde: FIO-E0-V4-E3-LEITORES.py:[nao verificado]

id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	1	3	4	[nao verificado]	nao-medido	[nao verificado]	divergencia_lista_contador: 10=1, 11=3, 10+11=4 [dado raspado; arquivo:linha nao verificado]

A leitura da cópia falhou porque o executor de comandos estava indisponível; por isso, não foi possível identificar a obra no comentário da primeira linha nem conferir o código da sonda. [nao verificado] Os dados fornecidos não informam os dias nem se houve dinheiro errado exportado; o corte exige ambas as condições para concluir SAIDA-SIMPLES. [x_aval.txt: linha nao verificada]

## 11/12 22:17 · sessao 11c37e1d8d95 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir a sonda na copia | onde: ESMERIL-SEM-DIAS-PREVISTOS.py:1 [nao verificado]
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	180 [nao verificado]	174 [nao verificado]	283 [nao verificado]	2932 [nao verificado]	nao-medido	[nao verificado]	Executavel de leitura indisponivel; significado das colunas e nome da obra nao conferidos [nao verificado]

## 11/12 22:17 · sessao 77985975a32f · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: verificar o script e identificar a obra | onde: [nao verificado]
[nao verificado]	26	30	42	1112	nao-medido	OBRA	prova: saída raspada informa 42 colabs na união; pelo corte fornecido, 10 ou mais implica OBRA. Não foi possível acessar a cópia para conferir o ID, as linhas e o significado de 1112. [nao verificado]

## 11/12 22:17 · sessao d918e9319c5c · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado bloqueia 1 | proximo: tratar como OBRA após os cortes (1) e (3) | onde: x_aval.txt:2
id	colabs_10	colabs_11	colabs_10+11	dias	dinheiro_exportado_errado(sim/nao/nao-medido)	veredito	prova
[nao verificado]	216	218	293	1306	nao-medido	OBRA	sonda_leitura: dado raspado, sem linha verificável [nao verificado]; corte de 10 colabs: x_aval.txt:2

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

_12275 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
