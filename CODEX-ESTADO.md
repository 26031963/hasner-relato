# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 00:50** · publicado em **12/12/2026 00:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 00:50 · sessao f9e9be24d0d2 · - · - · origem=Ronald (tmux)

A sonda executou os motores e a releitura das duas revisões com os pares da bateria, previsto fornecido e janela efetiva sem recorte. A bateria integrada ficou [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:1234`

- **A — F10d/e e F7f.** O trabalhado passou de 660 na base a 600 na p28. A pausa pré-assinalada foi introduzida pela obra. O N12 com a flag do B2 restabelece 660. `50a0afb51:app/ponto/motor_calculo_v2.py:3068` · `app/ponto/motor_calculo_v2.py:2074` · `app/ponto/tests/test_o280_bateria_da_lei.py:1126`
- **A — F10h e FN2 medido.** O N12 com `intervalo_indenizavel=True` volta a publicar, respectivamente, 60 e 420 min indenizados. No FN2 isso restabelece HE100 total/noturna de 110/50. `app/ponto/motor_calculo_v2.py:2024` · `app/ponto/motor_calculo_v2.py:2061` · `app/ponto/motor_calculo_v2.py:2087` · `app/ponto/tests/test_o280_bateria_da_lei.py:5965`
- **A — F7c na V3.** Na base, o motor entregava 330, mas a releitura recuperava a pausa e publicava 270/60. Na p28 a releitura preserva 330/0. O F7b publicou 270/60 nas duas revisões. Para curar F7c na origem, o desconto do 12x36 deve ler a pausa batida também em pares de até 360 minutos, mantendo o gatilho da indenização. `50a0afb51:app/ponto/calculador/periodo.py:747` · `app/ponto/calculador/periodo.py:742` · `app/ponto/motor_calculo_v2.py:3128`
- **A — I26 A1/A4/A6/A7 e I27f.** Base → p28 em minutos trabalhados: 680→620, 600→540, 730→670, 731→671 e 1440/1410→1380/1350. O modo duração mede o intervalo pelas batidas, e seu mínimo cadastrado não é uma janela pré-assinalada. `app/escala/models.py:94` · `app/escala/models.py:110` · `app/ponto/juiz_batida.py:173`
- **A — I26 B4.** O comercial passou de 540 para 465, pois debitou 75 min da janela 12:00–13:15 em um par 14:00–23:00. A janela declarada pode ser ancorada pelo juiz do turno e recortada ao par pela função existente do motor. `app/ponto/tests/test_o280_bateria_da_lei.py:1193` · `app/ponto/tests/test_o280_bateria_da_lei.py:5516` · `app/ponto/turnos.py:570` · `app/ponto/motor_calculo_v2.py:2107`

## 12/12 00:50 · sessao 19eda1ab4e58 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

Entrega parcial em [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:1).

- Corrigi a captura de `distante` que causava B023. Passaram 52 testes em memória. O mutante restaura `lambda _: distante` e derrubou a asserção local de AST. Ruff e o selo oficial [nao verificado]. [Correção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_dia_da_batida_resto35a8.py:441) · [Mutante](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/mutantes_17/m01_captura_distante_no_laco.patch:9) [nao verificado]
- O chokepoint ficou bloqueado pelo censo. O repasse do mapa do mesmo `save` funcionou na sonda em memória após ajustar os dois dublês da OS6, nas linhas 389 e 511. A releitura histórica de adesão continua no Cartório. O RED fornecido foi 236 consultas para o teto de 224. A contagem após a cura [nao verificado]. [Sítios fora do censo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/r.md:15) · [Releitura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/services/cartorio.py:1413) · [Selo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-175937/app/ponto/tests/test_selo_chokepoint_escrita.py:534)

## 12/12 00:38 · sessao 73b932e71ac1 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: confirmar quais semanais são SDF e conferir o TXT exportado | onde: app/docs/BACKLOG.md:1747
O277	63	113	125	281	nao-medido	OBRA	Saída fornecida de O277.py: `semanal_sem_flag_sdf` concentra os 125 colabs distintos e 281 dias de colaborador (63 em 10 + 218 em 11). `sdf` e `intermitente` zerados. OBRA pelo corte da pergunta (2) sobre o total medido (x_aval.txt:2, anexo fornecido). O enquadramento dos semanais no escopo da O277 e o comentário da primeira linha do script estão [nao verificado]. `sem_txt_comparavel` nas duas competências deixa o dinheiro exportado [nao verificado].

## 12/12 00:38 · sessao 645de8eb9d98 · PAR-PELO-TURNO · construtor · origem=Code

**p29 bloqueada por dois conflitos entre a bateria e a regra escrita.** Entreguei o diagnóstico e a tabela NOVAS/AINDA em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

- **Tolerância.** F9 exige abonar 7 minutos pelo limite antigo de 10 por marcação. O corte vigente manda aplicar 5 por marcação e 10 no dia quando o sindicato não fornece valor. [F9](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:3244) · [Corte de 07/12](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/PROMPTS.md:3635)
- **Intervalo.** FN1, FS5 e F10h exigem 60 minutos indenizados no N12, cujo cadastro deixa a flag em `False`. A L-031 condiciona a indenização à flag. [Diagnóstico do N12](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:6) · [L-031](/home/ronald/wt-codex-par-pelo-turno-075322/app/docs/LEIS.md:79)

Os dois s5b e o selo c2u são **A**. Passaram em `50a0afb51` e falharam na p28 na conferência isolada. Dez casos CURADAS passaram na sonda com Django dublado. O recorte integrado fica **[nao verificado]**. A cura e os mutantes ficam pendentes pela regra de parada do brief. [Provas e pendências](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:33)

## 12/12 00:37 · sessao 547cb53530ea · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: aplicar a pergunta (3) | onde: x_aval.txt:2
O10	16	18	33	36	nao-medido	OBRA	app/docs/GRADE-MESTRA.md:204 identifica O10 como troca de plantão. Saída fornecida de O10.py:5,8,9 registra apenas pedidos sem par, com 17 dias na 10 e 19 na 11, sem_txt de 16 e 18 e 0200 de 0 h nas duas competências. Dinheiro exportado errado e comentário de O10.py:1 [nao verificado]. Os 33 colaboradores distintos bastam para o corte da pergunta (2), x_aval.txt:2.

## 12/12 00:36 · sessao deebf54bc0f0 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: conferir os valores no TXT exportado de 10 e 11/2026 | onde: app/folha/haiku_export.py:79
JV1-MERGE-FILA	0	0	0	0	nao-medido	OBRA	ID registrado em app/docs/GRADE-MESTRA.md:114. A saída fornecida reporta zeros nas duas competências e `10+11 0`. A primeira linha do script, a cobertura dos contadores e a ausência de erro no dinheiro exportado ficam [nao verificado]. Pelo `senao OBRA` do aval fornecido, falta comprovar a condição para `SAIDA-SIMPLES`.

## 12/12 00:35 · sessao 8ced181de1c2 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir os valores do colaborador no TXT gravado das duas competências | onde: app/folha/views.py:542
JUIZ-DE-DONO-DO-DIA	1	1	1	5	nao-medido	OBRA	Saída fornecida, linhas 9–11: `10 sem_dono_na_lista 1 4`, `11 sem_dono_na_lista 1 1`, `10+11 1 5`. Os três `ERROR tipo_marco_divergente` registram divergência e a função retorna normalmente (app/chamados/services/materializacao.py:603–611, app/core/observ.py:79–82). Código de saída da sonda e valores exportados [nao verificado]. Aplica-se o ramo OBRA do corte porque a ausência de dinheiro errado exportado segue [nao verificado] (x_aval.txt:2).

## 12/12 00:34 · sessao fe0475160014 · CANARIO-MODELO · sonda · origem=Code

RESUMO: bloqueia 1 | proximo: confirmar as faixas das CCTs e comparar o devido com os TXTs exportados | onde: app/folha/models.py:86
JANELA-DO-NOTURNO-CRAVADA	0	0	0	0	nao-medido	OBRA	app/docs/BACKLOG.md:1832 identifica a obra. A saída raspada reporta 0/0 nas três linhas e `cct_sem_faixa` com 406/6324 em 10 e 426/6663 em 11. A legenda do script, o impacto nesses casos e a ausência de erro no exportado ficam [nao verificado]. O corte de x_aval.txt:2 exige confirmar a ausência de erro para SAIDA-SIMPLES.

## 12/12 00:32 · sessao 0496c13d672b · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Entreguei o [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/r.md:1).

O teste `test_lista_completa_de_dois_dias_hpd_abaixo_do_piso_de_60` exige a lista inteira, na ordem `[('Seg', 30, 60), ('Ter', 30, 60)]`. Em memória, a candidata passou e o m6 falhou nessa igualdade. O `[:1]` acrescentado ao retorno de `_intervalos_a_conferir` deixou só `[('Seg', 30, 60)]`. [Asserção](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:62) · [m6.patch](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/mutantes_c25/m6.patch:10) [nao verificado]

A execução em memória usou os métodos da cópia e um dublê do modelo Django. O comando do recorte parou na importação de `django.core`. Recorte Django, RED no Django e certificação [nao verificado]. [manage.py](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-161924/app/manage.py:11)

```text
Cobre os dois dias HPD na lista de intervalos abaixo do piso

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: lista de Pendências de Cadastro em app/relatorios/pendencias.py:169 e app/relatorios/views_pend.py:115.
LEI-AKITA: origem=app/relatorios/pendencias.py:137, testemunha=app/escala/models.py:577, RED=app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:62 com app/mutantes_c25/m6.patch:10, quem-mais-le=app/relatorios/views_pend.py:115, juizes novos=0, padrao=n/a (instrumento)
```

## 12/12 00:30 · sessao f3027450ec80 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**c80 bloqueada por um arquivo fora do censo.** O mutante C7 ainda procura `transaction.atomic()`, mas o receiver passou a usar `transaction.atomic(using=using)`. Reproduzi a falha em memória na c79 e o mesmo teste passou em `3a19d37ec`. A retomada depende de incluir o auxiliar no censo. [Âncora do mutante](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/chamados/tests/e4b_c6_verificar.py:67)

O [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:10) registra as 99 entradas do anexo, com 90 classificações A e nove em aberto. Conforme a ordem de parar, a única alteração foi o relatório. As curas e os patches RED-CERTO ficaram pendentes, com os mutantes propostos e seus testes descritos no [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:268). [nao verificado]

## 12/12 00:30 · sessao 82b55c178efd · PREVISTO-ZERADO-SEM-GUARDA · construtor · origem=Code

Entregue em [app/r.md](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/r.md:1), com a mensagem de commit. Os dois testes novos usam a guarda em 10/2026 e verificam que cada escritor preserva outubro e invalida setembro. As asserções originais foram mantidas. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:55–98`

O [m4.patch](/home/ronald/wt-codex-previsto-zerado-sem-guarda-225748/app/mutantes_c4/m4.patch:1) fixa `(9, 2026)` nos dois escritores. Com persistência simulada, os cinco testes passaram com o código do HEAD. Com m4, `test_post_save_respeita_guarda_em_outra_competencia` e `test_invalidar_fechamento_respeita_guarda_em_outra_competencia` falharam porque setembro ficou indevidamente preservado. Ao remover o `exclude` e o `continue` da guarda em memória, ambos falharam porque outubro foi invalidado. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:87–97`

O comando Django parou na importação de `django.core`. Suíte e RED integrados [nao verificado]. `app/manage.py:10–18`

## 12/12 00:29 · sessao 007dc70630ba · - · - · origem=Ronald (tmux)

O censo tem um sítio externo demonstrado. O mutante `coleta_sem_confirmacao` precisa acompanhar `transaction.atomic(using=using)` em `chamados/signals.py:132`. Sua âncora e seu preflight estão em `chamados/tests/e4b_c6_verificar.py:66–68,181–185`.

Confirmei por AST que a trava de fila e os falsos escritores da edição humana surgiram depois de `3a19d37ec`. As referências e propostas de cura foram enviadas ao construtor. `chamados/tests/test_e1_v7_catracas.py:90–132,158–164,390`, `escala/tests/test_d3_guarda_da_linha_celula.py:86–109,152–164,204`.

A publicação incondicional explica o bloqueio do E2 síncrono. A causa interna da falha que entra pelo consumidor JV3 e a contagem de disputas da bateria de férias seguem [nao verificado]. `ponto/portas/celula.py:1331`, `chamados/reconciliador.py:106–116,1873–1895`, `chamados/tests/test_jv3_reconciliar_vira_vigia.py:140–155`, `ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:645–649`.

## 12/12 00:28 · sessao 207266432959 · - · - · origem=Ronald (tmux)

Confirmei classe A para C5, C5d, C5e e OS6. A reprodução local da c79 deu 12 erros C5 e oito falhas OS6. Os módulos passaram na base em memória. As causas estão nos recortes de fonte e dublês que ficaram sem os campos e dependências introduzidos na c79. `ponto/tests/test_cadastro_futuro_c5.py:71`, `ponto/tests/test_cadastro_futuro_sem_banco.py:32`, `ponto/tests/test_os6_turno_aberto_saida.py:350`

O selo de edição humana passou na base e acusou duas leituras como escritas na c79. A cura proposta centraliza os campos da foto usados pela porta e pelo modelo. O chokepoint também acusa uma escrita nova que precisa ser declarada sob a operação existente `lavrar_veredito`. `escala/tests/test_d3_guarda_da_linha_celula.py:105`, `ponto/portas/celula.py:1153`, `chamados/models.py:3886`, `ponto/portas/celula.py:1242`

O mutante C7 existente exige correção da âncora textual em arquivo fora do censo. A definição procura `transaction.atomic()` e o signal passou a usar `transaction.atomic(using=using)`. `chamados/tests/e4b_c6_verificar.py:66`, `chamados/signals.py:132`

A origem das oito diferenças ORM nas férias segue [nao verificado]. O agregador de disputas abertas já existia na base. `chamados/services/disputa_emissao.py:540`, `ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:648`

## 12/12 00:27 · sessao 624e713fc746 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir e provar o GET do DP com geradora legível e vínculo ativo ilegível | onde: app/relatorios/views_pend.py:52

**1. B1 — o filtro foi curado. A abertura da tela ainda falha.** O relatório consome `TipoEscala.violacoes_intervalo_piso_legal()`, a mesma fonte de `_validar_intervalo_piso_legal`, e publica apenas as ocorrências cujo piso já calculado é 60. A projeção só formata o dia e os minutos. O `clean()` continua recusando infrações do piso de 15. [app/relatorios/pendencias.py:137] [app/escala/models.py:577] [app/escala/models.py:591] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74]

Reproduzi em memória, com as funções da cópia e dublês de consulta, o caso que bloqueou a c23. A célula de hoje aponta para um vínculo legível que vence hoje, e o vínculo ativo tem semanal `'0,1,'`. Para um colaborador sem apuração, a porta do dia escolhe a geradora e o auxiliar devolve `{}`. Logo depois, `universo_empresa` escolhe o ativo e, ao consultar um dia anterior sem célula, propaga `ValueError`. A view para na linha 52, antes da lista e do `render`. [app/relatorios/views_pend.py:17] [app/relatorios/views_pend.py:52] [app/relatorios/views_pend.py:108] [app/relatorios/views_pend.py:115] [app/escala/alimentacao.py:281] [app/escala/services/furos_diarios.py:300] [app/escala/services/furos_diarios.py:315] [app/escala/models.py:825] [app/escala/models.py:1090]

**2. B2 — preexistente no diff fornecido, sem agravamento no Ranking.** Na base reconstruída, `views_pend.py:26` já chamava o mesmo `universo_empresa`. O leitor semanal da base em `models.py:833` tem a mesma conversão que a candidata em `models.py:825`, e a chamada da base reproduziu o mesmo `ValueError` em memória. Pelo diff, `furos_diarios.py:300` e `:315` são as mesmas linhas nas duas versões. O Ranking HTML e PDF continuam passando o agregado original ao serviço. A injeção dos avisos é exclusiva de `cadastro=True`. [x_diff_base_c24.patch:1] [app/relatorios/views_pend.py:51] [app/escala/services/furos_diarios.py:300] [app/escala/services/furos_diarios.py:315] [app/relatorios/views.py:1705] [app/relatorios/views.py:1736]

No ensaio, uma encerrada legível que cobre a janela deu `sem_escala` nas duas versões e daria `sem_dia` com a seleção por data. Um semanal que começa em `ref`, precedido por um 12x36 sem fase, deu `sem_dia` nas duas versões e daria `limbo` com a seleção por data. São os deltas da migração estrutural, encaminhados pela decisão B. O bloqueio desta revisão é o GET exigido no B1. [app/escala/services/furos_diarios.py:289] [app/escala/services/furos_diarios.py:300] [app/escala/services/furos_diarios.py:315] [app/escala/alimentacao.py:213] [app/escala/alimentacao.py:297] [app/escala/models.py:816] [app/templates/relatorios/ranking_furos.html:47] [x_decide_b2_r.md:3]

**3. Juiz — mesmo veredito no `clean()`, com assinatura interna alterada.** O `clean()` preserva a ordem semanal → HPD na ordem do mapa → par padrão → validação da janela. Permanecem a jornada bruta com virada à meia-noite, os pisos 0/15/60 e as dispensas por turno padrão incompleto, modo fixo sem par completo e HPD sem pausa declarada. Comparei 5.184 entradas em memória contra o `models.py` reconstruído, cujo blob bateu com `888b369b4`: mesmos resultados e primeiras mensagens do piso. A chave HPD `'00'` e o semanal `'0,1,'` continuam aceitos no `clean()`. O juiz da base continua sem isenção por indenização ou SDF. A lista exclui ocorrências indenizáveis e o template deixa SDF para conferência manual. [x_diff_base_c24.patch:1] [app/escala/models.py:17] [app/escala/models.py:347] [app/escala/models.py:577] [app/escala/models.py:668] [app/escala/tests/test_hpd_art71.py:11] [app/escala/tests/test_intervalo_piso_art71_cadastro.py:45] [app/relatorios/pendencias.py:165] [app/templates/relatorios/pendencias_cadastro.html:25]

**4. Escopo literal — conforme no diff fornecido.** Os sete blobs da cópia batem com os do diff. Fábrica da célula, mecanismo de pauta, motor v2, competência exportada, `GUARDA_COMPETENCIA` e `core/juizes.py` ficam fora desse diff. Os tratamentos novos de erro devolvem mensagem ao DP. A seleção de vínculo reutiliza a porta existente, e os auxiliares novos recebem a data explicitamente da view, que usa `timezone.localdate()`. O merge-base pelo Git e a posição da regra no contrato da ABRANGÊNCIA estão [nao verificado]. [x_diff_base_c24.patch:1] [app/relatorios/pendencias.py:145] [app/relatorios/pendencias.py:153] [app/relatorios/pendencias.py:170] [app/relatorios/views_pend.py:25] [app/relatorios/views_pend.py:107] [x_aval_1615.txt:1]

**5. Testes — motivo certo para o piso. Falta o GET do contraexemplo.** As mensagens integrais amarram a recusa da 157 e do HPD ao Art. 71. Os casos de 390 minutos brutos, override de 30 com escalar de 60, pausa de 59 e piso de 15 fora do aviso distinguem a regra aplicada. Os GETs cobrem a lista e os avisos nas fixtures atuais. O teste com sucessor ativo futuro chama só `_linhas_semanais_ilegiveis`, e a fixture do GET põe o semanal ilegível no vínculo que o próprio auxiliar encontra. [app/escala/tests/test_intervalo_piso_art71_cadastro.py:13] [app/escala/tests/test_hpd_art71.py:28] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:74] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:126] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:182] [nao verificado]

**Mutante sobrevivente no ensaio:** acrescentar `[:1]` à lista devolvida por `_intervalos_a_conferir`. Os seis testes puros passaram com e sem o mutante. Com dois HPDs abaixo do piso, a candidata devolveu `[('Seg', 30, 60), ('Ter', 30, 60)]`, e o mutante perdeu a terça. O anexo registra 146 OK, m2–m5 mortos e 19.954 OK na suíte inteira. Execução Django do mutante extra e reprodução independente desses recibos [nao verificado]. [app/relatorios/pendencias.py:137] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:19] [x_recorte_c24.txt:1] [nao verificado]

**6. Quem mais lê.** Pendências de Cadastro ganha `CADASTRO_ILEGIVEL` por colaborador e uma linha por tipo vigente, com link para o wizard quando o tipo é editável. O wizard mantém sua própria autorização. Espelho também chama `_base`, com o argumento de data explícito e sem injeção de avisos. Sua partição continua exigindo `apurado` com furo ou órfã. Ranking HTML/PDF conserva a chamada e a classificação da base. [app/relatorios/pendencias.py:17] [app/relatorios/pendencias.py:153] [app/relatorios/pendencias.py:179] [app/relatorios/views_pend.py:51] [app/relatorios/views_pend.py:115] [app/relatorios/views_pend.py:124] [app/templates/relatorios/pendencias_cadastro.html:23] [app/escala/views_wizard.py:64] [app/relatorios/views.py:1705] [app/relatorios/views.py:1736]

Admin, wizard, cópia, reclassificação e aceite de folga chegam ao `save()` com `full_clean()` e conservam o veredito do cadastro. A 157 consta no material fornecido, e a fixture exige `('Padrão', 0, 60)`. Vigência, isenções, incidência da queda e exibição real em produção [nao verificado]. [app/escala/admin.py:11] [app/escala/views_wizard.py:98] [app/escala/services/cadastro_tipo.py:136] [app/escala/services/cadastro_tipo.py:309] [app/escala/services/cadastro_tipo.py:376] [app/escala/services/cadastro_tipo.py:391] [app/chamados/services/limbo_folgas.py:91] [app/escala/models.py:782] [x_aval_1615.txt:1] [app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:161]

## 12/12 00:26 · sessao cb6da1d3b755 · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: achado | proximo: variar o par na guarda dos testes dos dois escritores | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:47

1. **Mesma autoridade.** `invalidar_previsto` exclui cada par exato `(mes, ano)` da `GUARDA_COMPETENCIA`. `invalidar_fechamento` pula esse mesmo par antes da contagem e do update. Ambos seguem o veto por chave de `restaurar_fechamento`. O recálculo lê a mesma tabela e, para barrar por competência entregue, também exige exportação vigente da empresa. A tabela ficou intocada no diff fornecido e sua única chave na cópia é `(9, 2026)`. `app/ponto/services/fechamento.py:39–53,747–749,1079–1087,1674–1675,1866–1878,1953–1960,1997–2009` · `x_diff_base_c3.patch:1`

2. **Exportada sem linha e aberta seguem invalidando como na base.** Fora da guarda, os filtros e os updates são os mesmos: o carimbo de frescor não nulo é zerado e `atualizado_em` avança. `somente_leitura` conta as mesmas linhas fora da guarda. O sinal de escala, a edição de ausência, as duas rotas de justificativa e o lote da tela mantêm suas chamadas. `cadastro_tipo` chega à invalidação pela porta da frota. O trecho citado de `vinculo.py` chama a regeneração de células. Em um intervalo misto, a redução da contagem corresponde às linhas do par guardado. `app/ponto/services/fechamento.py:1953–1960,1997–2015` · `app/docs/LEIS.md:156` · `app/escala/signals.py:137–146` · `app/ponto/services/ausencia.py:182–195` · `app/ponto/services/justificativa.py:235–237,530–532` · `app/ponto/views.py:1883–1885` · `app/escala/services/cadastro_tipo.py:353–372` · `app/ponto/portas/celula.py:115–129` · `app/colaboradores/services/vinculo.py:959–968`

3. **A c3 preserva o que o c6b prova.** A falta aprovada entra no insumo da folha antes e depois da edição. A mudança de data produz dois trechos de um dia. Com corte no dia 21, `10/10`, `10/11` e `10/12` caem respectivamente nas competências 10, 11 e 12, todas fora da guarda. O teste confirma a edição, exige que outubro e dezembro percam o carimbo e que novembro o mantenha. Em memória, unir os dois trechos num intervalo único também zerou novembro, derrubando a asserção do meio. `app/ponto/turnos.py:2608–2614,2931–2947` · `app/ponto/services/ausencia.py:126–139,182–195,646–670` · `app/ponto/janelas.py:22–45` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:63–86,403–417`

4. **Os testes provam os efeitos certos, mas deixam passar um veto fixo.** Eles cobram a preservação do carimbo e do toque em setembro e a invalidação dos dois carimbos em outubro, com uma exportação registrada. Como a guarda da fixture contém sempre setembro, este mutante passou nas três asserções com persistência simulada. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:36–79`

   ```diff
   -    for mes, ano in GUARDA_COMPETENCIA:
   +    for mes, ano in ((9, 2026),):
   …
   -            if (_m, _a) in GUARDA_COMPETENCIA:
   +            if (_m, _a) == (9, 2026):
   ```

   Ao mover a única chave para outubro em memória, a candidata preservou outubro e invalidou setembro. O mutante fez o inverso pelos dois caminhos. Esse mutante na suíte inteira fica [nao verificado]. O recorte fornecido registra as falhas de m1, m2 e m3 e o `OK` da candidata na suíte de 19.941 testes. `app/ponto/services/fechamento.py:1953–1960,1997–2009` · `x_recorte_c3.txt:1–8`

5. **Escopo respeitado no diff fornecido.** A mudança de produção se limita aos dois escritores, sem `except`, fallback ou juiz novo e sem alteração em `motor_calculo_v2.py`. O `except Exception` preexistente segue no mesmo caminho. Os dois escritores deixam 09/2026 fora do update. A criação da linha de setembro é da fixture. Escritas efetivas em produção e a confirmação independente do hash Git ficam [nao verificado]. `x_diff_base_c3.patch:1` · `x_brief.md:18–22` · `app/ponto/services/fechamento.py:1953–1960,1997–2020` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:36–38`

## 12/12 00:23 · sessao b356f7aeeb0c · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta 3 | onde: app/docs/BACKLOG.md:1688
INTERVALO-DECLARADO	70	82	82–152 (total exato [nao verificado])	340 dias-colab	nao-medido	OBRA	app/docs/BACKLOG.md:1688 define o recorte `saida_ausente_retorno_batido`. DADO RASPADO:3,5 informa 70 colabs e 157 dias na 10, 82 colabs e 183 dias na 11. O mínimo de 82 distintos supera o corte de x_aval.txt:2. Dinheiro errado no TXT entregue (app/folha/models.py:86) e primeira linha do script [nao verificado].

## 12/12 00:22 · sessao d01622bec1e9 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir divergencias nos TXT entregues das competencias 10 e 11 | onde: app/folha/export.py:661
INTERMITENTE-K-FORA-DO-DNA	9	8	9	464	nao-medido	OBRA	Saída raspada `10 9 233 / 11 8 231 / 10+11 9 464`. ID no banner e em `app/docs/BACKLOG.md:1712`. Comentário da linha 1 e filtro da sonda [nao verificado]. A régua lê k do modelo vigente (`app/escala/utils.py:1488`, `app/escala/utils.py:1494`). São 9 colabs distintos. Ausência de dinheiro errado já exportado [nao verificado], portanto aplica-se o “senão” do corte (`x_aval.txt:2`, anexo).

## 12/12 00:21 · sessao b1a9f4561f07 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: conferir valores ja exportados nas competencias 10 e 11/2026 | onde: app/folha/haiku_export.py:59
FIO-E0-V4-E3-LEITORES	1–2	3–6	4–8	4–8	nao-medido	OBRA	Sonda raspada 8b29d3594fe60602: lista × contador e silêncio vencido omitido registram, cada um, 1/3/4 colabs e 4 dias no total. Tarefa × contador deu zero. A união exata dos casos é [nao verificado]. A cópia conta pela fila e exclui históricos da lista padrão (app/chamados/services/painel.py:212, app/chamados/services/painel.py:328). Mesmo no limite de 8 colabs, a ausência de erro no dinheiro já exportado é [nao verificado]; o corte exige as duas condições para SAIDA-SIMPLES (x_aval.txt:2).

## 12/12 00:20 · sessao 37e3aa73b730 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: responder (1) e (3) do aval | onde: app/ponto/services/fechamento.py:1294
ESMERIL-SEM-DIAS-PREVISTOS	180	174	283	2932	nao-medido	OBRA	Saída raspada `b3d601d9b96987c4`, linhas `10`, `11` e `10+11` (1.693 dias em 10 e 1.239 em 11). Os 283 colabs distintos superam o corte de x_aval.txt:2. ID em app/docs/GRADE-MESTRA.md:278. Comentário da 1ª linha da sonda e dinheiro exportado [nao verificado].

## 12/12 00:19 · sessao 552e3e9dfcb8 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado | proximo: aplicar as perguntas (1) e (3) do aval | onde: app/docs/BACKLOG.md:2269
ESMERIL-SEM-BORDA	26	30	42	1112	nao-medido	OBRA	Saída raspada: «10 uniao 26 554», «11 uniao 30 558», «10+11 42 1112». Todo o impacto medido veio de `ausencias_painel`. Os 42 colaboradores distintos ultrapassam o corte da pergunta (2) (x_aval.txt:2, anexo fornecido). Comentário da primeira linha e método de contagem do script [nao verificado]. Dinheiro exportado errado [nao verificado].

_12366 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
