# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 01:29** · publicado em **28/12/2026 01:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 01:29 · sessao 4948c08b120e · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | produto 169 de 200, teste 200 de 200 | proximo: certificar RED-CERTO e completar prova de download no navegador | onde: app/folha/tests/test_rescisao_gaveta_he.py:162

## Construção

| Decisão | Implementação |
|---|---|
| E3b-1 | HE por dia, minutos, motivo e decisão vigente. `app/folha/services/rescisao_txt.py:22-51` |
| E3b-2 | POST individual com acesso relido, travas existentes, recorte, limite, minutos e competência protegida. `app/folha/views_rescisao.py:116-219` |
| E3b-3 | Chamada à porta `decidir_he`, repetição sem novo ato e prévia refeita. Preservação do motivo da correção. `app/folha/views_rescisao.py:214-234`, `app/templates/folha/_rescisao_previa.html:34-54` |
| E3b-4 | Marca de correção pela autorização posterior à emissão vigente, com leitura em lote. `app/folha/services/rescisao.py:49-73` |
| E3b-5 | Provas de custo em 10 e 200 pessoas. `app/folha/tests/test_rescisao.py:841-879`, `app/folha/tests/test_rescisao_gaveta_he.py:144-160` |
| E3b-6 | Cliques preparados nas duas cascas, em 1920, 1366 e 375 px, incluindo conta leitora. `app/folha/tests/test_rescisao_gaveta_he.py:162-199` |

## Inclusões

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/folha/views_rescisao.py` | 107 | |
| `app/folha/services/rescisao.py` | 24 | |
| `app/folha/services/rescisao_txt.py` | 14 | |
| `app/folha/urls.py` | 1 | |
| `app/templates/folha/_rescisao_previa.html` | 22 | |
| `app/templates/folha/_rescisao_colaborador.html` | 1 | |
| `app/folha/tests/test_rescisao_gaveta_he.py` | | 199 |
| `app/folha/tests/test_rescisao.py:876` | | 1 |
| **Total** | **169/200** | **200/200** |

## Consultas

Contagens esperadas pelos testes, com execução [nao verificado]. [nao verificado]

| Leitura | Antes | Depois |
|---|---:|---:|
| Lista sem acervo | 1 | 2 |
| Lista com exclusões guardadas | 1 | 3 |
| Histórico | 1 | 1 |

`app/folha/tests/test_rescisao.py:841-879`, `app/folha/tests/test_rescisao_gaveta_he.py:144-160`.

## RED-CERTO

Mutantes propostos. Motivo do RED e morte de cada mutante [nao verificado]. Os nomes abaixo pertencem a `app/folha/tests/test_rescisao_gaveta_he.py`.

| Teste que deve cair | Mutante literal | [nao verificado]
|---|---|
| `test_duas_pontas_um_dia_e_ciencia` | `p['minutos_do_dia']` → `sum(x['minutos_do_dia'] for x in pontas if x['dia'] == p['dia'])`. `app/folha/services/rescisao_txt.py:29` |
| `test_bordas_e_competencia_protegida` | `campos['minutos'] != pendencia['minutos']` → `False`. `app/folha/views_rescisao.py:214` |
| `test_bordas_e_competencia_protegida` | `if (competencia.month, competencia.year) in GUARDA_COMPETENCIA:` → `if False:`. `app/folha/views_rescisao.py:123` |
| `test_permissoes_e_csrf` | `if not tem_acao(ator, 'autorizar_he'):` → `if False:`. `app/folha/views_rescisao.py:210` |
| `test_autoriza_relavra_e_corrige_na_porta` | `decidir_he(pessoa, campos['dia'], campos['estado'], minutos=campos['minutos'], autor=ator, motivo=campos['motivo_he'], request=request)` → `pass`. `app/folha/views_rescisao.py:217-218` |
| `test_autoriza_relavra_e_corrige_na_porta` | `if decisao.estado != DecisaoHE.AUTORIZADO:` → `if True:`. `app/folha/services/rescisao_txt.py:40` |
| `test_marca_e_custo_com_acervo` | `if gerado is not None and autorizada > gerado:` → `if gerado is not None:`. `app/folha/services/rescisao.py:62` |
| `test_marca_e_custo_com_acervo` | Envolver a consulta de decisões em `for pessoa_id in por_pessoa:`, substituindo `colaborador_id__in=por_pessoa` por `colaborador_id=pessoa_id`. `app/folha/services/rescisao.py:58-63` |
| `test_autoriza_relavra_e_corrige_na_porta` | `hx-target="#rescisao-conteudo"` → atributo removido na decisão HE. `app/templates/folha/_rescisao_previa.html:34` |

## Pendências

- Validação estática por AST dos seis arquivos Python e `git diff --check` realizada.
- O teste de origem exercita a cópia guardada pelo cliente Django e verifica a conservação do link no navegador. A transferência efetiva pelo navegador e o duplo clique concorrente ficaram pendentes pelo teto de testes. `app/folha/tests/test_rescisao_gaveta_he.py:103-199`.
- RED, mutantes, suíte, execução Chromium, medidas de consultas e prova na sombra [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=`app/folha/views_rescisao.py:184`, testemunhas=`app/ponto/portas/he.py:178` e `app/folha/services/rescisao_veredito.py:226`, RED=`app/folha/tests/test_rescisao_gaveta_he.py`, quem-mais-le=lista de rescisão e Gestão HE, juízes novos=0, padrão=Single Source of Truth.

## 28/12 01:22 · sessao 36a39d935238 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: execução pela sessão e conferência da cobertura de quedas | onde: bin/runner_bancada/teste.py:574

**AVISO AO RONALD:** 424 linhas de código e 625 de teste. Os 12 casos foram escritos, com 0 destinados à etapa 3. Pontos efetivamente derrubados, casos aprovados, mutantes mortos e duração da rodada [nao verificado]. [nao verificado]

### Entrega

| Arquivo novo | Linhas |
|---|---:|
| [orquestrador.py](../bin/runner_bancada/orquestrador.py) | 320 |
| [trabalho.py](../bin/runner_bancada/trabalho.py) | 104 |
| [teste.py](../bin/runner_bancada/teste.py) | 625 |

### Decisões

1. SQLite da biblioteca padrão. `orquestrador.py:8,17`
2. Raiz temporária e banco parametrizados. `orquestrador.py:61`
3. Transações, chaves históricas e índices de exclusividade. `orquestrador.py:29-57,117-148`
4. Intento anterior ao Popen e abertura com consumo atômico. `orquestrador.py:241`, `trabalho.py:12`
5. Recuperação por vencimento e confirmação tardia. `orquestrador.py:206,267`
6. Prazos de 1, 3 e 1 segundo. `orquestrador.py:15`
7. Trabalhos fictícios com interrupção efetiva prevista. `trabalho.py:51-92`
8. Avisos individuais e códigos próprios de erro de banco. `orquestrador.py:150,299`
9. Instrumentação, descoberta e SIGKILL. `orquestrador.py:77`, `teste.py:80-107,455` [nao verificado]
10. Doze casos e quatro classes de rodadas extras, com duas corrupções independentes. `teste.py:186-335,599` [nao verificado]
11. Processos Python com `-B` e `PYTHONDONTWRITEBYTECODE=1`. `teste.py:21,60`, `orquestrador.py:255` [nao verificado]
12. Teste entregue para execução pela sessão [nao verificado quanto ao resultado]. [nao verificado]

### Casos escritos

| Caso | Teste | [nao verificado]
|---|---|
| 01 | `caso01_verde_na_chegada` — `teste.py:186` | [nao verificado]
| 02 | `caso02_confirmacao_tardia` — `teste.py:203` | [nao verificado]
| 03 | `caso03_obra_estragada` — `teste.py:214` | [nao verificado]
| 04 | `caso04_colheita_posterior` — `teste.py:222` | [nao verificado]
| 05 | `caso05_pausa` — `teste.py:243` | [nao verificado]
| 06 | `caso06_lancador_recusado` — `teste.py:253` | [nao verificado]
| 07 | `caso07_vaga` — `teste.py:259` | [nao verificado]
| 08 | `caso08_sem_resposta` — `teste.py:275` | [nao verificado]
| 09 | `caso09_vaga_presa` — `teste.py:288` | [nao verificado]
| 10 | `caso10_verde_consumido` — `teste.py:297` | [nao verificado]
| 11 | `caso11_nova_autorizacao` — `teste.py:311` | [nao verificado]
| 12 | `caso12_vermelho_encoberto` — `teste.py:319` | [nao verificado]

### Defeitos plantados

| Mutante | Troca literal | RED exigido |
|---|---|---|
| M01 | `return` após `if aberta is None:` → `aberta = a` | F1 — `teste.py:508` | [nao verificado]
| M02 | `elif agora >= a['prazo']:` → `elif agora >= a['prazo'] and a['estado'] != 'INTENTO':` | F2 — `teste.py:510` | [nao verificado]
| M03 | `SELECT * FROM resultados ORDER BY rowid` → seleção pelo `max(rowid)` de cada obra | F3 — `teste.py:512` | [nao verificado]
| M04 | `AND NOT EXISTS(SELECT 1 FROM consumos c WHERE c.resultado=r.id)` → condição que readmite consumo quando existe registro inválido da obra | F4 — `teste.py:514` | [nao verificado]
| M05 | `continue` após aviso de registro inválido → `return False` | F5 — `teste.py:516` | [nao verificado]
| M06 | `or verdes.get(a['entrada']) != a['obra']:` → mesma condição acrescida de busca por recusa histórica do passo | F6 — `teste.py:518` | [nao verificado]
| M07 | `if pausa:` → `if False:` e retirada da pausa e geração da condição de abertura | F7 — `teste.py:520-522` | [nao verificado]
| M08 | `timeout=BANCO` → `timeout=5` | D1 — `teste.py:523` | [nao verificado]
| M09 | Após `agora = time.monotonic()`, inserir atualização de `prazo` para `agora+RESERVA` | D2 — `teste.py:524-525` | [nao verificado]
| M10 | `signal.setitimer(signal.ITIMER_REAL, max(.000001, limite - time.monotonic()))` → `signal.setitimer(signal.ITIMER_REAL, 0)` | Teto — `teste.py:526-527` | [nao verificado]

Os dez trechos completos estão em `teste.py:508-527`. A conferência estática encontrou uma ocorrência de cada trecho original e sintaxe válida nas substituições. A morte efetiva dos mutantes permanece [nao verificado]. [nao verificado]

### Teto e instrumento

- Quem chama — teste da bancada. [nao verificado]
- Quem espera — ninguém.
- Falha e limite — duas voltas e 600 segundos por rodada. `x_1_aval.txt:8`, `teste.py:20,614` [nao verificado]
- Medida — pontos, falhas, casos e duração por lote. `teste.py:552,616` [nao verificado]
- Quem desliga — recolhimento dos processos pelo teste. `teste.py:164` [nao verificado]

### Pendência

A descoberta automática utiliza cenários operacionais próprios, com respostas previamente fixadas, enquanto os 12 casos A têm funções específicas. Falta demonstrar a cobertura de todas as fronteiras particulares desses 12 casos pela máquina de quedas. `teste.py:186-335,449-490` [nao verificado]

A execução, o RED-CERTO, a contagem de pontos e o cumprimento do teto permanecem [nao verificado]. A certificação cabe à sessão e ao verificador.

## 28/12 01:14 · sessao a9c4c4bd9ced · TXT-RESCISAO-DOMINIO · construtor · origem=Code

RESUMO: achado | produto 200 de 200, teste 200 de 200 | proximo: certificação RED-CERTO e E3b no mesmo pouso | onde: app/folha/services/rescisao_veredito.py:143-146

## Entrega E3a

| Decisão | Implementação |
|---|---|
| E3a-1 | Prévia pelo veredito, integrada à posição existente. `app/folha/views_rescisao.py:107-131` |
| E3a-2 | Tradutor recebe a pessoa identificada pelo cadastro e a empresa correspondente. `app/folha/pdf_export.py:69,145-153` |
| E3a-3 | Acervo guardado, autoria, exclusões, substituição e download. `app/templates/folha/_rescisao_previa.html:5-18` |
| E3a-4 | Preparação em leitura e comparação responsiva entre versões. `app/templates/folha/_rescisao_previa.html:4-50` |
| E3a-5 | Envelope assinado, autorização e chamada ao escritor existente. `app/folha/views_rescisao.py:113-158` |
| E3a-6 | Tratamento dos retornos do escritor e nova confirmação quando exigida. `app/folha/views_rescisao.py:158-169` |
| E3a-7 | Download com conteúdo literal, nome guardado e escopo individual. `app/folha/views_rescisao.py:220-229` |
| E3a-8 | Atalho e título **Gerar rescisão**. `app/folha/views_gestao.py:131` |
| E3a-9 | Exibição dos dias a acertar e do arquivo anterior. `app/templates/folha/_rescisao_previa.html:9-22` |

**Caso de origem:** abrir, conferir a prévia, gerar, baixar, repetir e corrigir integralmente, com conservação da primeira cópia. Teste de cliente escrito em `app/folha/tests/test_rescisao_gaveta_txt.py:62-94`. Execução [nao verificado].

## Inclusões

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/folha/views_rescisao.py` | 122 | |
| `app/folha/pdf_export.py` | 5 | |
| `app/folha/urls.py` | 3 | |
| `app/folha/views_gestao.py` | 1 | |
| `app/templates/folha/_rescisao_posicao.html` | 1 | |
| `app/templates/folha/_rescisao_previa.html` | 59 | |
| `app/templates/folha/_rescisao_txt_linhas.html` | 5 | |
| `app/templates/folha/_rescisao_mensais.html` | 4 | |
| `app/folha/tests/test_rescisao_gaveta_txt.py` | | 199 |
| `app/folha/tests/test_smoke_gestao_folha.py:243` | | 1 |
| **Total** | **200** | **200** |

## RED-CERTO — mutantes literais

Os testes novos estão escritos. O RED executado na BASE e a morte dos mutantes permanecem [nao verificado]. [nao verificado]

As referências abreviadas da tabela correspondem a `app/folha/views_rescisao.py` e `app/folha/tests/test_rescisao_gaveta_txt.py`.

| Teste que deve cair | Antes → depois | [nao verificado]
|---|---|
| `test_parcial_e_final_na_porta` — teste:95 | `if edita and v['pode_gerar'] and not reconfirmar:` → `if edita and v['montagem'] and not reconfirmar:`. View:113. | [nao verificado]
| `test_porta_previa_baixa_repete_e_corrige` — teste:62 | `traduzir_texto(conteudo_do_txt(linhas), v['empresa_id'], len(linhas), pessoa=colaborador)` → `traduzir_texto(conteudo_do_txt(linhas), v['empresa_id'], len(linhas))`. View:129. | [nao verificado]
| `test_acervo_e_permissoes` — teste:178 | `linhas = p.arquivo.conteudo.splitlines()` → `linhas = conteudo_do_txt(montagem.get('linhas', [])).splitlines()`. View:119. | [nao verificado]
| `test_motivos_e_competencia_anterior` — teste:122 | `motivos=[_rotulo(m) for m in v['motivos']]` → `motivos=[]`. View:128. | [nao verificado]
| `test_confirmacao_preparada_sem_escrita` — teste:139 | `foto if foto is not None else fotografia_rescisao(v)` → `foto if foto is not None else fotografia_rescisao(_ler(colaborador, agora))`. View:114. | [nao verificado]
| `test_envelope_adulterado_alvo_ator_e_opcoes` — teste:149 | `(ator, pessoa, assinadas) != (request.user.pk, colaborador_id, opcoes)` → `(ator, assinadas) != (request.user.pk, opcoes)`. View:154. | [nao verificado]
| `test_mudou_exclusao_e_confirmacao` — teste:159 | `mudou = resultado['status'] == 'previa_mudou'` → `mudou = False`. View:166. | [nao verificado]
| `test_porta_previa_baixa_repete_e_corrige` — teste:62 | `foto_apresentada=foto` → `foto_apresentada=fotografia_rescisao(_ler(colaborador, agora, **opcoes))`. View:158. | [nao verificado]
| `test_acervo_e_permissoes` — teste:178 | `pk=registro_id, colaborador_id__in=colabs.values('pk')` → `pk=registro_id`. View:224. | [nao verificado]
| `test_confirmacao_preparada_sem_escrita` — teste:139 | `return _render_posicao(request, colaborador, agora, opcoes=opcoes)` → `emitir_rescisao(colaborador_id, ator_id=request.user.pk, foto_apresentada=fotografia_rescisao(_ler(colaborador, agora, **opcoes)), agora=agora, **opcoes); return _render_posicao(request, colaborador, agora, opcoes=opcoes)`. View:149. | [nao verificado]

## Consultas e guardas

- A posição passa a consultar o veredito atual e, havendo data de saída, o anterior. A tradução de cada arquivo guardado lê o catálogo de rubricas. `app/folha/views_rescisao.py:107-131`, `app/folha/pdf_export.py:84-103`.
- Contagens e duração de consultas antes/depois [nao verificado].
- Guardas do escritor, fotografia, mensal e PDF aguardam execução. `app/folha/tests/test_rescisao_emissao.py:46-197`, `app/folha/tests/test_rescisao_previa.py:42-160`, `app/folha/tests/test_lista_do_mensal.py:240-271`.
- Conferências estáticas realizadas por AST, contagem de inclusões e `git diff --check`. A execução Django e a certificação permanecem [nao verificado].

## Pendências para fechar a fatia

- **Identidade do episódio efetivo.** A unicidade atual é por pessoa e competência. Dois desligamentos efetivos distintos nessa competência podem ser confundidos. Exige conferência na certificação. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:143-146`. Ocorrência em produção [nao verificado].
- E3b, decisões de HE, marca de correção e navegador nas duas cascas [nao verificado].
- Certificação do escritor pelo Code, opus final e remissão DINHEIRO pela sessão. `app/docs/CORTES.md:2216`.

**LEI-AKITA:** origem=app/folha/views_rescisao.py:107, testemunha=app/folha/services/rescisao_veredito.py::veredito_rescisao, RED=app/folha/tests/test_rescisao_gaveta_txt.py, quem-mais-le=acervo da rescisão e PDF do TXT, juizes novos=0, padrao=Single Source of Truth (`app/docs/GLOSSARIO.md:11`).

## 28/12 01:10 · sessao 0e3cfc304e87 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | piora 2 | escopo 2 | fila 6 | commit c684cede9c5c58c3dd99a00c54a5cadd5d03a080 | proximo: corrigir na volta 2 | onde: app/ponto/turnos.py:1310

As contagens representam defeitos demonstráveis por leitura estática. Quantidade de dias afetados na frota e certificação do candidato [nao verificado].

## 1. Escopo do motor

| Trecho | Veredito |
|---|---|
| `motor_calculo_v2.py:271-277,2062-2080` | Dentro do escopo. Representa as duas pontas financeiras. |
| `motor_calculo_v2.py:1149` | **Escapa do escopo.** Pode mudar a repartição da HE noturna quando o excedente acumulado supera a duração do último par. |
| `motor_calculo_v2.py:1170-1188` | Preserva a elegibilidade anterior da pausa para o teto da pontualidade. |
| `motor_calculo_v2.py:2054-2059` | Alcance correto, condicionado à entrada recortada e à classe autorizada. |
| `motor_calculo_v2.py:3205-3262,3676-3734` | `_bruto_anterior` preserva o gatilho financeiro anterior. Sem recuperação da entrada, é igual ao bruto integral. |
| `motor_calculo_v2.py:3782` | Correto. Conserva a entrada financeira na pontualidade. |
| `calculador/alimentacao.py:127,182-187` | Transporta a base financeira, mas altera também a repartição da HE noturna. |
| `calculador/periodo.py:778-785` | Recorte necessário. Entretanto, a representação nova aciona indevidamente `com_cauda` para outros pares do dia. |

**Piora 1 — pausa de outro par, sem entrada antecipada.** Considere dois pares do mesmo dia no calculador. O primeiro tem 300 minutos brutos e 30 de pausa interna, o segundo recupera apenas a entrada. Antes, sem cauda, a releitura do primeiro reconhecia 270 minutos. Agora, a base explícita do segundo aciona `com_cauda` para todo o dia, podendo produzir 300 no primeiro quando o motor deixou `intra_descontada=0`. Mudança fora da entrada recuperada, contra a L-032. `app/ponto/calculador/periodo.py:622,761-791`, `app/ponto/calculador/alimentacao.py:35-39`, `app/docs/LEIS.md:82`.

A constante de tolerância permanece igual nos dois motores. `app/ponto/motor_calculo_v2.py:3245,3716`.

## 2. Caso de origem — col922

**O candidato ainda permite perder a jornada depois de reuni-la.**

- O juiz pode reunir 23:36:18 E → 06:05:33 S → 07:05:05 E → 09:21:02 S. `app/ponto/turnos.py:1298-1340`.
- O adaptador entrega o par fechado e a pausa. `app/ponto/adaptador_motor.py:79-81`.
- Se a ata legítima declarar saída às 06:05:33, com duas luzes correspondentes, `_periodos_pelo_marco` conta duas batidas dentro desse intervalo. As duas posteriores ficam fora da verificação. `app/ponto/motor_calculo_v2.py:693-735`.
- O motor elimina o par reunido e seu intervalo, acrescentando 23:36:18–06:05:33. Resultado possível de **389:15 trabalhados e 60 minutos indenizados**. `app/ponto/motor_calculo_v2.py:744-748,3705-3724`.
- Se conservar o par integral, serão 584:44 − 59:32 = **525:12**, base HE 389:15, indenização zero pela tolerância. `app/ponto/motor_calculo_v2.py:3676-3725`, `app/docs/LEIS.md:80`.

A fixture mensal utiliza `ata=None`. Portanto, não exercita a substituição acima. `app/ponto/tests/test_cirurgia_juiz_do_turno.py:136-150`.

A origem com essa ata é causa demonstrada no motor, fora da entrada antes do marco. A ata efetiva de col922 está [nao verificado].

## 3. Junção das pausas

Sequências hipotéticas para conferir as guardas pela regra da casa, conforme `app/docs/PROMPTS.md:2852` e `app/docs/LEIS.md:119,155`.

| Sequência | Resposta da regra e do candidato |
|---|---|
| 08 E, 12 S, 13 E, 17 S | Base, uma jornada. Vão de 1 h cabe no separador. Correto. `turnos.py:1318-1332`. |
| 06 E, 10 S, 15 E, 19 S | Base, duas jornadas, vão de 5 h. `separa` protege com papéis E/S regulares. `turnos.py:1352-1362`. |
| D 07 E, 19 S, 20 E, D+1 07 S | Dobra contínua no mesmo vínculo, vão de 1 h, extensão de 24 h. Uma jornada pela regra vigente. `turnos.py:1314-1332`. |
| D 20 E, D+1 04 S, 05 E, 08 S | Mesmo vínculo, uma jornada do dia D. `turnos.py:1318-1332`. |
| D 20 E, D+1 00 S, 01 E, 05 S, vínculo novo à meia-noite | **Duas jornadas, 240 minutos cada.** O candidato pode reuni-las. `turnos.py:1310-1332,1936-1954`. |
| Partido, 08 E, 12 S, 18 E, 22 S | Dois blocos. O separador zero impede a junção nova, mas a ata com `Xi` ainda pode absorver os marcos internos. `turnos.py:1286-1298,1351`, `motor_calculo_v2.py:3339-3340`. |
| Intermitente, 08 E, 11 S, 13 E, 16 S | 360 minutos efetivamente trabalhados. O separador herdado permite reunir, e o gatilho do motor determina o desconto. A preservação de todos os casos intermitentes está [nao verificado]. `motor_calculo_v2.py:4059-4074,3226-3243`. |
| D 07 E, 19 S, D+1 07 E, 19 S | Duas jornadas, descanso de 12 h. A junção regular rejeita o vão. `turnos.py:1314-1319,1352-1362`. |

**Piora 2 — troca de vínculo.** O conjunto `propriedade` identifica dias reivindicados pela ata. Sem ata do segundo vínculo, o conjunto pode ter um único dono e a junção passa. Os segmentos usam batidas com sobreposição de dias, permitindo que a jornada reunida seja atribuída inteiramente ao vínculo antigo. Isso viola a L-132. `app/ponto/turnos.py:1310-1318,1924-1954`, `app/docs/LEIS.md:155`.

Além disso, `segue` aceita a quinta marca E seguida de outra E como prova de continuidade, pois não exige que a sexta seja saída. A consequência concreta na frota está [nao verificado]. `app/ponto/turnos.py:1340-1347`.

## 4. Teto que vira aviso

- Fecho principal e duas pós-passagens passam corretamente a 26 h. `app/ponto/turnos.py:1048,1139,1444`.
- **Sobrou previsto + 4 h** em `_cabe_na_jornada_da_vespera`. Tanto a saída órfã quanto a entrada mais próxima de `hf` continuam sujeitas ao limite cadastral para atribuição do dia. `app/ponto/turnos.py:209-213,279-285`.
- Sobram 14 h na detecção de eco. Esse limite interfere no reconhecimento das marcas, embora já não governe diretamente o fechamento. `app/ponto/turnos.py:326-352`.
- A inversão posicional exige saída até 90 minutos do marco e noite estritamente `hi > hf`. Exclui inclusive a forma de 24 h reconhecida pela autoridade existente. `app/ponto/turnos.py:1322-1329`, `app/escala/servico_jornada.py:104-111`.
- O aviso C9 usa também os marcos de fallback quando falta cadastro do dia. A correção do universo de avisos está [nao verificado]. `app/ponto/turnos.py:1474-1477`.

## 5. Entrada e dinheiro

- **Base HE:** preservada aritmeticamente no motor para o par ordinário. `_bruto_anterior` conserva o gatilho antigo de desconto. `app/ponto/motor_calculo_v2.py:3220-3243,3700-3713`.
- **HE noturna:** igualdade refutada para a portadora de excedente acumulado. Com entrada crua 22:30, financeira 23:00, saída 23:40 e 70 minutos de HE atribuídos ao par, o split antigo alcança 70 e o novo 40. `app/ponto/motor_calculo_v2.py:410-438,1149,3902-3906`. O V2 autoriza recuperação de trabalhado e noturno, conforme `app/docs/CORTES.md:916`.
- **Pontualidade:** a compensação de `minutos_fora_janela` conserva a soma anterior usada pela L-093, inclusive o resíduo de uma inversão. `app/ponto/motor_calculo_v2.py:1410-1411,3255-3262`.
- **Indenização:** o gatilho do Comercial após desconto permanece, assim como a possibilidade de considerar somente o gozo dentro da base. São dívidas anteriores. `app/ponto/motor_calculo_v2.py:3708-3717`, `app/docs/LEIS.md:80`.
- **Dados anteriores:** campos ausentes ou `None` têm leituras compatíveis. Entretanto, `com_cauda` muda a interpretação de períodos de outro par, conforme a piora 1. `app/ponto/calculador/alimentacao.py:183-187`, `app/ponto/calculador/periodo.py:622,779-785`.
- Igualdade dos 27 leitores, rubricas efetivamente gravadas e pendências de HE [nao verificado].

## 6. Testes que mudaram [nao verificado]

| Teste, em `app/ponto/tests/` | Resposta pela regra | [nao verificado]
|---|---|
| `test_col129_par_separado_pelo_teto.py:58-124` | Fechar e avisar, inclusive as duas pontas distantes. `CORTES.md:911`. |
| `test_col129_teto_vira_lista.py:210-252` | Fechar é devido. ESTRUTURA é conclusão do juiz para aqueles insumos, conforme `app/ponto/management/commands/e6_oraculo.py:101-115`. Execução [nao verificado]. |
| `test_h_portao_teto_do_dia.py:32-36` | 1287 minutos brutos cabem nas 26 h. Fecho correto. `CORTES.md:911`. |
| `test_o280_bateria_da_lei.py:2290` | A6 fecha, 1020 minutos brutos sem pausa marcada. `CORTES.md:911`, `LEIS.md:80`. |
| `test_saida_pela_posicao_entre_turnos.py:286` | Fecho posicional correto, satisfeitas as demais condições. `LEIS.md:158`, `CORTES.md:911`. |
| `test_ultimo_dia_da_competencia.py:289-303` | Fechar é correto. Os 570 minutos são da rubrica de dobra, descontado o suprimido, conforme `motor_calculo_v2.py:2092-2103`. |
| `test_janela_he_saida.py:90,103` | 675 e 669, HE zero. Correto. `CORTES.md:916`. |
| `test_ramo2b_turno_que_cruza.py:110-121,301` e `test_noturno_v4_janela_dia_do_turno.py:83-108` | 720, 748 e 725, respectivamente. Correto. `CORTES.md:916`. |
| `test_ramo2b_c2h_saida.py:256-284` | 790 trabalhados, 30 de pausa factual e base 700. Correto. `CORTES.md:916`. |
| `test_ramo2b_c2u_escopo.py:38-58` | 730 no segundo caso é correto. **340 no primeiro é resposta do motor:** 340 brutos − 30 de pausa real = 310. Defeito anterior do gatilho. `LEIS.md:82`, `motor_calculo_v2.py:3226`. |
| `test_ramo2b_c2_base_da_he.py:492` e `test_ramo2b_c2x_janela.py:41` | Ajustes de representação, sem nova resposta financeira. `motor_calculo_v2.py:2059`. |
| `test_o280_bateria_da_lei.py:5017` | Trabalho 60 e base zero corretos. Antecipada 570 conserva o número anterior; pelo trabalhado real de 60, o teto aritmético seria 600. Dívida anterior que a fatia deve preservar. `PROMPTS.md:14`, `CORTES.md:916`. |

**O95, 20 h abertas:** deve fechar a jornada de 20 h e manter separada a entrada seguinte, após 12 h de descanso. A asserção antiga de aberto foi superada pelo teto de 26 h. `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:111-119`, `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:911`.

## 7. Catracas

- Composição 54→59 e civil 164→165 são números informados em x_4, reprodução [nao verificado]. Ambas exigem identidade dos sítios, além da contagem. `app/core/tests/test_medida_turno_do_par.py:502-506,539-577`, `app/ponto/tests/test_contract_no_batida_date.py:425-433`.
- A comparação civil nova pode ser retirada da decisão posicional, aproveitando a autoridade de cruzamento e o fechamento posicional existentes. `app/ponto/turnos.py:1322,953-989`, `app/escala/servico_jornada.py:104`.
- A composição cresce pela chamada da fábrica dentro do pareador histórico. O caminho do motor já recebe a classe resolvida. Aproveitar essa alimentação. A igualdade exata para os demais leitores históricos está [nao verificado]. `app/ponto/turnos.py:1495-1498,1944`, `app/ponto/motor_calculo_v2.py:561-565`.

## 8. Fila fechada da volta 2, por risco ao dinheiro

1. Impedir a reunião através de vínculos e respeitar os separadores, inclusive nos papéis da ata. `app/ponto/turnos.py:1310-1362`, `app/docs/LEIS.md:155`.
2. Impedir que a recuperação da entrada altere a pausa de outro par do dia. `app/ponto/calculador/periodo.py:622,761-785`.
3. Preservar a classificação financeira anterior da HE noturna e conferir todos os leitores da entrada. `app/ponto/motor_calculo_v2.py:1149`, `app/ponto/calculador/alimentacao.py:127`.
4. Eliminar os limites cadastrais residuais que decidem continuidade e conferir a atribuição do dia. `app/ponto/turnos.py:209-213,279-285`.
5. Provar a origem com a ata declarando saída às 06:05. Se houver substituição, registrar a causa do motor. `app/ponto/motor_calculo_v2.py:744-748`.
6. Resolver as divergências das catracas pelo código e certificar os RED e as guardas existentes. `app/core/tests/test_medida_turno_do_par.py:502-577`, `app/ponto/tests/test_contract_no_batida_date.py:425-433`.

**Lista do motor já errada anteriormente:** col263, col911, col788, gatilho da pausa curta, resíduo aritmético do N12 e substituição pela ata. `app/ponto/motor_calculo_v2.py:3234-3243,3713-3717,3258-3262,744-748`. Valores efetivos individuais [nao verificado].

**Veredito:** candidato bloqueado para aprovação. A medida ainda precisa estabelecer quantos dias realmente pioram e confirmar os quatro acertos. [nao verificado].

## 28/12 01:08 · sessao 25f3d0adc3ed · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | produto 12 de 25, teste 10 de 25 | proximo: Code executar os 11 testes e mutantes | onde: app/chamados/services/fio.py:887

## Seis decisões aplicadas [nao verificado]

**V7-1 — AvisoResolver.** Importação deslocada para seu único consumidor e dublês completados. (`app/chamados/services/fio.py:1287`, `app/chamados/tests/test_e4b_c6_memoria.py:162`)

```diff
-            from chamados.models import AvisoResolver
...
                 if origem:
+                    from chamados.models import AvisoResolver
```

RED e mutante: devolver a importação ao início faz cair `test_RED_fio_entra_no_runtime_pela_acao_real`. (`app/chamados/tests/test_e4b_c6_memoria.py:159`)

**V7-2 — FollowupChamado.** Importação deslocada para o ramo de aplicação da declaração. (`app/chamados/services/fio.py:254`, `:1082`)

```diff
-from chamados.models import ChamadoColaborador, FollowupChamado
+from chamados.models import ChamadoColaborador, PerguntaDisputa
...
         if estado_primeiro and acao == 'aplicar_declaracao_texto':
+            from chamados.models import FollowupChamado
```

RED e mutante: devolver `FollowupChamado` à importação global faz cair `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte`. (`app/chamados/tests/test_os6_relogio_memoria.py:336`)

**V7-3 — Custo da gaveta.** Leitura em lote e reaproveitamento na guarda existente. (`app/chamados/services/fio.py:887`, `app/chamados/services/disputa_emissao.py:860`)

```diff
-    return [ch for ch in ChamadoColaborador.objects.filter(colaborador=colaborador).order_by('pk')
+    campos = PerguntaDisputa.objects.only('chamado_destino_id', 'materializada_em')
+    chamados = (ChamadoColaborador.objects.filter(colaborador=colaborador).select_related('celula', 'colaborador')
+                .prefetch_related(Prefetch('perguntas_que_resolvem', queryset=campos, to_attr='_perguntas_do_lote'))
+                .order_by('pk'))
+    return [ch for ch in chamados
```

```diff
-    if chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists():
+    perguntas = getattr(chamado, '_perguntas_do_lote', None)
+    if (any(p.materializada_em is not None for p in perguntas) if perguntas is not None
+            else chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists()):
```

`Prefetch` e `PerguntaDisputa` foram importados no módulo para respeitar a restrição de imports locais. (`app/chamados/services/fio.py:251`)

Mutante: restaurar o `exists()` incondicional. RED esperado nos dois testes originais, com igualdade e teto preservados. [nao verificado]

- `test_a_gaveta_custa_o_mesmo_com_1_e_com_9_casos` (`app/chamados/tests/test_resolver.py:688`)
- `test_uma_leitura_e_custo_constante_com_1_e_9_casos` (`app/chamados/tests/test_resolver_decide.py:448`)

**Custo residual:** órfãos `orfao_14h` e `saida_sem_entrada` ainda podem consultar turnos individualmente. A guarda `dia_na_lista_do_admin` também consulta a célula por caso elegível. (`app/chamados/services/disputa_emissao.py:880`, `:1044`, `app/ponto/turnos.py:3171`)

**V7-4 — E08.** Registro atualizado de 39 para 47 espaços. Conferida uma ocorrência textual da nova chamada. (`app/chamados/tests/e4b_c12_sitios.json:441`, `app/chamados/services/fio.py:1332`)

Mutante: restaurar o recuo antigo. RED esperado em:

- `test_RED_base_acusa_cada_sitio_S_pelo_id` (`app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:36`)
- `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` (`app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:46`)
- `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` (`app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54`)
- `test_RED_um_subTest_por_sitio` (`app/chamados/tests/test_e4b_c12_selo.py:22`)

**V7-5 — Conversa.** Restaurada a sessão administrativa após a prova de CSRF. Mutante: retirar o novo `force_login`. RED esperado em `test_R3_guarda_metodo_csrf_e_vinculo`. (`app/chamados/tests/test_resolver_conversa.py:74`, `:82`)

**V7-6 — Mais.** Emissão automática suspensa durante o preparo, com asserção de ausência de perguntas antes da confirmação. (`app/chamados/tests/test_resolver_mais_fio.py:50`, `:64`)

Mutante: retirar o `patch`, mantendo a asserção. RED esperado em:

- `test_M4_pergunta_pelos_dois_atendimentos_da_pessoa` (`app/chamados/tests/test_resolver_mais_fio.py:67`)
- `test_M17_proposta_recusada_e_marco_preenchido_sem_oferta` (`app/chamados/tests/test_resolver_mais_fio.py:183`)

## Conferência pendente

Os seis arquivos têm o diff aplicado, com validação estática de sintaxe e JSON. Foram preservadas as asserções e os tetos originais. Os resultados dos 11 testes, dos mutantes e a nova contagem de consultas estão **[nao verificado]**, conforme o rito de certificação pelo Code. [nao verificado]

LEI-AKITA: origem=app/chamados/services/fio.py:882, testemunha=app/chamados/models.py:5622::chamado_orfao_e_regularizavel, RED=11 testes de x_2, quem-mais-le=previa e releitura e fio (app/chamados/services/resolver_caso.py:361, app/chamados/services/fio.py:1055, app/chamados/views.py:801), juizes novos=0, padrao=Single Source of Truth.

## 28/12 01:02 · sessao 80cea8252871 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO, mutantes e certificação | onde: app/chamados/services/resolver_caso.py:313

Construção concluída dentro do teto, com **270/338 linhas de produto e 445/457 linhas de teste**. Análise sintática Python e `git diff --check` concluídos. Certificação funcional [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D-1 | Reenviar conserva autorização alternativa, disputa e contagem, com confirmação do alcance sob trava. `app/chamados/views.py:68,1555,1591` |
| D-2 | Conferência reutiliza a porta existente e o envelope `resposta_acao`. `app/chamados/views.py:1437`, `app/chamados/services/fio.py:920` |
| D-3 | Encerramento preserva perguntas selecionadas e discrimina o resultado efetivo. `app/chamados/views_disputa_admin.py:86,98,128` |
| D-4 | Regularizar batidas usa o endereço e a guarda existentes. `app/chamados/services/resolver_caso.py:356`, `app/chamados/views_regularizacao.py:19` |
| D-5 | Reconhecimento das duas portas compartilhadas e avisos para os donos atingidos pela escrita em lote. `app/chamados/services/lista_resolver_lavrada.py:303`, `app/chamados/models.py:4121` |
| D-6 | Imports e leitores das portas incorporados à gaveta. `app/chamados/services/resolver_caso.py:18,317` |
| D-7 | Origem Resolver exige a guarda completa de acesso existente. `app/chamados/views.py:56,60` |
| D-8 | Autorização TI, elegibilidade e eleição da fechada compartilhadas entre oferta e porta. `app/chamados/services/acoes_disputa.py:265`, `app/chamados/models.py:2636`, `app/chamados/services/fio.py:221` |
| D-9 | PK e instante do fechamento confirmados sob trava. `app/chamados/services/acoes_disputa.py:304` |
| D-10 | Guardas de gestor e área preservadas e cobertas por M27. `app/chamados/services/resolver_caso.py:314,368` |

## REDs e mutantes

Quedas na BASE e mordidas descritas abaixo são esperadas. Execução [nao verificado].

| RED e teste | Queda esperada na BASE | Defeito literal antes → depois | [nao verificado]
|---|---|---|
| M1 — `app/chamados/tests/test_resolver_mais_fio.py:227` | Oferta ausente | `max(fechadas, key=lambda d: (d.fechada_em, d.pk), default=None)` → `min(fechadas, key=lambda d: (d.fechada_em, d.pk), default=None)`. `app/chamados/services/fio.py:210` |
| M2 — `app/chamados/tests/test_resolver_mais_fio.py:260` | Oferta ausente | Mutantes independentes `if not pode_admin_disputa(request.user):` → `if False:` e `return user.is_staff or user.groups.filter(name='admin_ti').exists()` → `return True`. `app/chamados/services/acoes_disputa.py:265,279` |
| M2 — mesma prova | Oferta ausente | `if aberta_do_container(aberta, ch.pk):` → `if False:`. `return None if confirmar and not disputa_do_colaborador(ch, eleita) else eleita` → `return eleita`. `app/chamados/services/fio.py:226,229` |
| M2 — mesma prova | Oferta ausente | Substituir individualmente por `if False:` as condições `if desligado:`, `if self.fechada_em is None:`, `if (self.reaberturas_admin or 0) >= 2:` e `if not user:`. `app/chamados/models.py:2641-2647` |
| M2 — mesma prova | Oferta ausente | Substituir individualmente `if motivo not in motivos_validos:` e `if len(justificativa) < 20:` por `if False:`. `app/chamados/services/acoes_disputa.py:284,286` |
| M3 — `app/chamados/tests/test_resolver_mais_fio.py:301` | Confirmação ausente | Substituir a condição composta que compara `disputa_anunciada` e `fechada_em_vista` por `if d_fec is None:`. `app/chamados/services/acoes_disputa.py:306` |
| M27 — `app/chamados/tests/test_resolver_mais_fio.py:315` | Guarda já prevista na BASE | `if not gestor:` → `if False:`. Separadamente, `if recusa_de_area(usuario, chamado):` → `if False:`. `app/chamados/services/resolver_caso.py:314,368` |
| M7 — `app/chamados/tests/test_resolver_mais_portas.py:55` | Controle ausente | `if n:` → `if True:` no despacho de reabertura e recobrança. `app/chamados/views.py:1602` |
| M8 — `app/chamados/tests/test_resolver_mais_portas.py:80,98` | Oferta positiva ausente | `if alcance:` → `if True:`. Separadamente, `if propria and pode_reenviar_questionario(...)` → `if disputa and pode_reenviar_questionario(...)`. `app/chamados/services/resolver_caso.py:323,326` |
| M8 — autorização alternativa | Oferta ausente | `tem_acao(user, 'gerir_chamados') or pode_agir_chamado(user, chamado)` → `tem_acao(user, 'gerir_chamados') and pode_agir_chamado(user, chamado)`. `app/chamados/views.py:69` |
| M9 — `app/chamados/tests/test_resolver_mais_portas.py:119` | Confirmação Resolver ausente | `if str(n) != corrigiveis_anunciadas:` → `if False:`. Retirar separadamente `or str(fresca.pk) != disputa_anunciada` e `or request.POST.get('alcance_visto') != previa_perguntas(alcance)`. `app/chamados/views.py:1591,1600`, `app/chamados/services/acoes_disputa.py:123` |
| M13 — `app/chamados/tests/test_resolver_mais_portas.py:136,149` | Controle ausente | `p.save(update_fields=['data_conferida_em', 'data_conferida_por'])` → `pass`. `app/chamados/services/validacao.py:1182` |
| M14 — `app/chamados/tests/test_resolver_mais_portas.py:158` | Oferta positiva ausente | Substituir individualmente `if not just:`, `if p.encerrada_no_desligamento():` e `if not diverge:` por `if False:`. `app/chamados/services/validacao.py:1164,1172,1175` |
| M15 — `app/chamados/tests/test_resolver_mais_portas.py:181` | Controle ausente | `if p.data_conferida_em is not None:` → `if False:`. `app/chamados/services/validacao.py:1178` |
| M19 — `app/chamados/tests/test_resolver_mais_portas.py:200` | Controle ausente | `perguntas=request.POST.getlist('perguntas')` → `perguntas=None`. `app/chamados/views_disputa_admin.py:98` |
| M20 — `app/chamados/tests/test_resolver_mais_portas.py:217` | Fluxo Resolver ausente | Substituir individualmente `if not _escolhidas:`, `if _alheias:`, `if _pend:` e `if not texto:` por `if False:`. `app/chamados/models.py:2223,2227,2287,2426`. Separadamente, `if not pode_admin_disputa(user):` → `if False:`. `app/chamados/views_disputa_admin.py:46` |
| M21 — `app/chamados/tests/test_resolver_mais_portas.py:238` | Confirmação ausente | Retirar `or request.POST.get('alcance_visto') != previa_perguntas(mudas)` da guarda. `app/chamados/views_disputa_admin.py:96` |
| M22 — `app/chamados/tests/test_resolver_mais_portas.py:250` | Link ausente | `reverse('chamados:regularizacao_painel', ...)` → `reverse('chamados:regularizacao_criar', ...)`. `app/chamados/services/resolver_caso.py:358` |
| M23 — `app/chamados/tests/test_resolver_mais_portas.py:264` | Oferta positiva ausente | `if _gate(SimpleNamespace(user=usuario)):` → `if True:`. `app/chamados/services/resolver_caso.py:356` |
| M24 — `app/chamados/tests/test_resolver_mais_portas.py:250` | Link ausente | `ato['link'] = True` → `ato['link'] = False`. `app/chamados/services/resolver_caso.py:359` |
| M25 — `app/chamados/tests/test_resolver_mais_portas.py:275` | Retorno legado | `if resolver:` → `if False:` nos envelopes finais de reenviar e encerrar. Na conferência, usar `reverse('chamados:painel_gestao')` incondicionalmente, conservando a chamada de guarda. `app/chamados/views.py:1455,1555`, `app/chamados/views_disputa_admin.py:139` |
| M26 — `app/chamados/tests/test_resolver_mais_portas.py:304` | Avisos ausentes | `for pid, dono, dono_disputa in afetadas:` → `for pid, dono, dono_disputa in afetadas[:1]:`. Separadamente, retirar cada uma das duas novas rotas compartilhadas. `app/chamados/models.py:4131`, `app/chamados/services/lista_resolver_lavrada.py:303` |

## Linhas que entram

| Arquivo | Linhas |
|---|---:|
| `app/chamados/models.py` | 30 |
| `app/chamados/services/acoes_disputa.py` | 19 |
| `app/chamados/services/fio.py` | 57 |
| `app/chamados/services/lista_resolver_lavrada.py` | 1 |
| `app/chamados/services/resolver_caso.py` | 58 |
| `app/chamados/views.py` | 46 |
| `app/chamados/views_disputa_admin.py` | 39 |
| `app/templates/chamados/partials/_js_resolver.html` | 1 |
| `app/templates/chamados/partials/_resolver_pessoa.html` | 19 |
| **Produto / teto** | **270 / 338** |
| `app/chamados/tests/test_resolver_mais_fio.py` | 123 |
| `app/chamados/tests/test_resolver_mais_portas.py` | 322 |
| **Teste / teto** | **445 / 457** | [nao verificado]

## Imports e testes vizinhos [nao verificado]

- Imports de topo de guardas, modelos e envelope em `app/chamados/views.py:29-35`, `app/chamados/views_disputa_admin.py:1-19`, `app/chamados/services/resolver_caso.py:10-26` e `app/chamados/services/fio.py:256`.
- Imports locais nas dependências entre modelos, serviços e views, seguindo os ciclos existentes. `app/chamados/models.py:2637,4121`, `app/chamados/services/resolver_caso.py:317`, `app/chamados/services/fio.py:221,897,908,920`.
- Acrescentados M1–M3 e M27 ao arquivo do pedido anterior. `app/chamados/tests/test_resolver_mais_fio.py:227`.
- Os demais REDs estão no arquivo novo. `app/chamados/tests/test_resolver_mais_portas.py:1`.

## Conferência pendente

- Análise sintática dos nove arquivos Python modificados ou novos e conferência de espaços no diff concluídas.
- Suíte, motivo efetivo dos REDs, mutantes, Ruff, mypy, navegador e desempenho [nao verificado]. [nao verificado]
- Uso de Regularizar batidas informado no anexo x_4. Medição independente [nao verificado].
- Commit 5 e certificação ficam com a sessão. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver_caso.py:313, testemunha=app/chamados/services/validacao.py:1131 e app/chamados/models.py:2418,2652, RED=M1–M3/M27/M7–M9/M13–M15/M19–M26, quem-mais-le=Central, conferência, tela da disputa e Regularizar batidas, juizes novos=0, padrao=Single Source of Truth.

## 28/12 01:01 · sessao a862cb925587 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: certificar RED-CERTO, tratar os registros das catracas e medir a frota | onde: app/ponto/turnos.py:1322

## Entrega da volta 1

Os quatro acertos estão escritos na cópia, na ordem encomendada: A1, A3, A2 e A4. O candidato parte de `3935de20b16474e7781a46296672be8d99656c94`.

[Diff integral do candidato, incluindo os testes novos](/tmp/tmp.NRemD0pr8x/candidato-volta1.patch) [nao verificado]

| Orçamento | Entram | Saem | Total | Teto |
|---|---:|---:|---:|---:|
| Produto | 223 | 189 | 412 | 420 |
| Testes | 286 | 93 | 379 | 380 | [nao verificado]

`git diff --check` passou. A execução dos testes e a certificação financeira permanecem [nao verificado]. [nao verificado]

## 1. Os quatro acertos

| Acerto | Implementação |
|---|---|
| A1 | Retirada da publicação indevida de recusas por luz interna sem batida. Preservada a recusa por reivindicação concorrente. `app/ponto/turnos.py:1638,1782` |
| A3 | Reconhecimento da continuidade pelas marcas, separador da classe, propriedade da ata e verificação de nova pausa ou saída posterior. `app/ponto/turnos.py:1298-1364` |
| A2 | Fechamento limitado a 26 h e publicação do aviso cadastral no par fechado. Os consumidores C9 passam a apresentar o par e seu aviso. `app/ponto/turnos.py:172,1048,1139,1440,1471`; `app/ponto/services/teto_na_lista.py:100`; `app/escala/services/cadastro_realidade.py:438` |
| A4 | Entrada factual recuperada no turno contínuo que cruza a meia-noite, com a entrada financeira explícita, recorte da pausa na base e conservação do insumo da pontualidade. `app/ponto/motor_calculo_v2.py:2031-2080,3220-3262,3699-3734`; `app/ponto/calculador/alimentacao.py:177-185`; `app/ponto/calculador/periodo.py:778-785` |

**Juízes novos: 0.** A classificação da escala é consumida pela fábrica existente. `app/ponto/turnos.py:1480-1500`; `app/ponto/motor_calculo_v2.py::get_motor`.

## 2. Caso de origem

Para col922, em 20/12, o gabarito aritmético é:

| Medida | Resultado |
|---|---:|
| Jornada bruta | 584:44 |
| Pausa batida | 59:32 |
| Trabalhado | **525:12** |
| Pausa paga | **0** |

O teste do juiz exige uma jornada do dia 20 com as quatro marcas. Há também um teste de fechamento mensal em leitura exigindo 525,2 minutos trabalhados e indenização zero. `app/ponto/tests/test_cirurgia_juiz_do_turno.py:58-67,117-150`.

**Resultado efetivamente executado no candidato: [nao verificado].** A fixture mensal é sintética. A ata concreta da origem e a eventual substituição do par reunido por `_periodos_pelo_marco` continuam pendentes de prova. `app/ponto/motor_calculo_v2.py:673-745`.

## 3. RED-CERTO e mutantes

Arquivo novo: `app/ponto/tests/test_cirurgia_juiz_do_turno.py`.

Os defeitos abaixo estão descritos para plantio pela sessão certificadora. A queda na BASE e a morte dos mutantes estão [nao verificado].

| RED | Teste, resposta exigida e defeito literal | [nao verificado]
|---|---|
| R1 | Linha 58. Restaurar `and not borda_ata and not papeis[_i + 1][1]` na condição de continuidade. Deve voltar a impedir a reunião da origem. |
| R2 | Linha 69. Acrescentar `and _dist_marco(b.timestamp, bm) > 90` ou o equivalente para `volta`. Deve partir a jornada cuja pausa toca a borda. |
| R3 | Linhas 77 e 84. Restaurar `and not _absorvivel(fim)` no reconhecimento da saída, ou retirar `or inversa`. Deve impedir o fechamento comprovado. |
| R4 | Linha 98. Trocar `ENVELOPE_FECHO_SEGUNDOS` pelo resultado de `_teto_da_jornada(...)[0]` como limite do fecho. Deve separar o par de 780 minutos. |
| R5 | Linha 107. Suprimir o ramo `if (...) > ENVELOPE_FECHO_SEGUNDOS:` do fecho S. Deve permitir fechar 26 h e 1 minuto. |
| R6 | Linha 28. Restaurar `_pausa_sem_batida.add(_d)`, `out.atas_recusadas |= _pausa_sem_batida` e o `__bool__` de x_2. Deve voltar a publicar a recusa indevida. |
| R7 | Linhas 167 e 209. Retirar `e, fe = entrada, 0.0`. Deve voltar ao recorte da entrada, perdendo trabalhado factual. |
| R8 | Linha 187. Retirar `and turno_cruza_meia_noite(j['hi'], j['hf'])`. Deve recuperar indevidamente a entrada diurna. |
| R9 | Linha 167. Trocar `if s_he is None or (s_he == s and e_he == e):` por `if s_he is None or s_he == s:`. Deve perder a base explícita de 330 minutos. |
| R10 | Linha 198. Trocar a compensação de `periodo.minutos_fora_janela += (...)` por `periodo.minutos_fora_janela += 0`. Deve perder o resíduo de 30 minutos da base invertida. |
| R11 | Linha 91. Trocar `if not segue and not saida_posterior:` por `if not saida_posterior:`. Deve permitir o fechamento na quarta marca de uma jornada com seis marcas. |

Sítios dos mutantes: `app/ponto/turnos.py:1298-1370,1440,1638,1782`; `app/ponto/motor_calculo_v2.py:2031-2080,3258-3262,3730-3734`.

R5, R6, R8 e R11 incluem guardas de comportamento existente ou de defeitos dos candidatos anteriores. A queda artificial na BASE seria inadequada. `app/docs/PROMPTS.md:3225`.

## 4. Testes existentes atualizados [nao verificado]

Respostas esperadas escritas nas asserções, com execução [nao verificado].

| Arquivo em `app/ponto/tests/` | Antes → depois |
|---|---|
| `test_col129_par_separado_pelo_teto.py:58-124` | Pares longos separados → fechados com C9, incluindo 780, 918 e 972 min. |
| `test_col129_teto_vira_lista.py:71-80,210-252` | Aviso de fragmentos → aviso do par fechado, com dono consultado pelo juiz existente. |
| `test_h_portao_teto_do_dia.py:32-36` | Par de 1287 min recusado → fechado. |
| `test_o280_bateria_da_lei.py:2290` | A6 pinado com zero → 1020 min trabalhados. |
| `test_saida_pela_posicao_entre_turnos.py:286` | Candidata acima do teto cadastral recusada → fechamento posicional. |
| `test_ultimo_dia_da_competencia.py:289-303` | Aberto → par fechado, com 570 min líquidos esperados. |
| `test_janela_he_saida.py:90,103` | 666 → 675 e 660 → 669, HE zero. |
| `test_ramo2b_turno_que_cruza.py:110-121,301` | 710 → 720 e 746 → 748, com atualização da soma do dia. |
| `test_noturno_v4_janela_dia_do_turno.py:83-108` | 720 → 725 e 746 → 748. |
| `test_ramo2b_c2h_saida.py:256-284` | Trabalhado 780 → 790, pausa factual 20 → 30, base HE 700. |
| `test_ramo2b_c2u_escopo.py:38-58` | 320 → 340 sem desconto da pausa pelo gatilho vigente. Segundo caso 720 → 730, pausa 30. |
| `test_ramo2b_c2_base_da_he.py:492` | Fixture passa a transmitir ambas as pontas da base. |
| `test_ramo2b_c2x_janela.py:41` | Contrato com base passa de cinco para seis valores. |
| `test_o280_bateria_da_lei.py:5017` | Par factual invertido com trabalho zero → factual 60, base financeira invertida e antecipada 570. |

Fundamento das alterações: `app/docs/CORTES.md:911,916`.

**Achado adicional para a sessão:** o teste antigo que exige manter aberto o par de 20 h pode conflitar com a regra nova quando a volta seguinte está separada por 12 h. O caso precisa de classificação pela prova de continuidade. `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:111-119`; `app/ponto/turnos.py:1351-1364`. Execução [nao verificado].

## 5. Os 14 leitores que mudam

Exemplo do contrato com turno 23h–05h e batidas 22h30–04h30. Respostas esperadas pela leitura do código, em minutos.

| Nº | Leitor | Antes → depois | Onde |
|---:|---|---|---|
| 3 | Janela do par | Entrada 23h → 22h30 | `motor_calculo_v2.py:2031-2059` |
| 4 | 12x36 | T/N 330 → 360 | `motor_calculo_v2.py:3208-3266` |
| 5 | Comercial | T/N 330 → 360 | `motor_calculo_v2.py:3687-3738` |
| 8 | Carimbo factual | Entrada 23h → 22h30 | `motor_calculo_v2.py:2222` |
| 13 | Segmentos do calculador | T 330 → 360, H 330 | `calculador/alimentacao.py:99,177-185` |
| 14 | Rubricas diárias | T/N 330 → 360 | `calculador/alimentacao.py:625-635` |
| 15 | Releitura | T/N 330 → 360, H/P preservados | `calculador/periodo.py:778-797` |
| 17 | Recortes | 30 → 0 | `janela_he.py:214-231` |
| 18 | Pontas exteriores | Riscado 30 → 0 | `janela_he.py:293-310` |
| 20 | Espelho | Recorte 30 → 0 | `services/espelho.py:405-408,444` |
| 21 | Horas do espelho | 5,5 h → 6 h | `services/espelho.py:99-139` |
| 22 | Calendário | Riscado 30 → 0 | `app/colaboradores/services/calendario.py:837-853` |
| 26 | Tela e PDF | Riscado 30 → 0 | `app/templates/ponto/espelho.html:204,254`; `app/relatorios/pdf_espelho.py:647-668` |
| 27 | Folha e eventos | T 5,5 h → 6 h | `services/fechamento.py:1233-1269`; `app/folha/export.py:461` |

Os caminhos relativos desta tabela partem de `app/ponto/`, salvo os iniciados por `app/`.

Também estão preservadas como respostas esperadas a base HE de 330, HE zero, pendência de 30 e desconto de pontualidade zero. A igualdade efetiva dos 27 leitores e das rubricas financeiras está [nao verificado].

## 6. Catracas

Os detectores estáticos existentes foram executados sobre a BASE e o candidato, sem execução da suíte. [nao verificado]

| Catraca | BASE | Candidato |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações de dia | 45 | 45 |
| Composição | 54 | 59 |
| Sítios do contrato civil | 164 | 165 |

Referências: `app/core/tests/test_medida_turno_do_par.py:487-577`; `app/ponto/tests/test_contract_no_batida_date.py:111-133,425-433`.

**Dois registros exigem apreciação.**

- A composição passa a alcançar `_limites_da_classe`, `get_motor`, `eh_turno_partido_do_tipo`, `eh_turno_partido` e `_minuto_do_dia`.
- Em `app/ponto/turnos.py:1322`, entram `data_local(ent.timestamp)` e `data_local(fim.timestamp)`. Sai o sítio anterior `timezone.localdate(cur["entrada"].timestamp)`.

As catracas permanecem intactas. Seus testes têm divergências registráveis pela comparação estática, cuja execução fica para a sessão. [nao verificado]

## 7. Pendências da prova

- Queda correta na BASE, mutantes, recorte e inteira.
- Origem com ata efetiva, 174 casos deduplicados, nove vãos e frota das quatro competências.
- Col263, col911 e col788 permanecem na lista do motor pelos mecanismos de gozo recortado, mínimo cadastrado e gatilho da indenização. `app/ponto/motor_calculo_v2.py:2146,3235-3240,3715-3724`.
- Par contínuo atravessando vínculo, caso 185. `app/docs/LEIS.md:155`.
- Eventual substituição do par reunido pela ata no motor. `app/ponto/motor_calculo_v2.py:673-745`.

Todos os resultados de produção, contagem de dias acertados ou piorados e impacto por competência estão [nao verificado].

A publicação do aviso no RELATO com números certificados, `refs/rescaldo`, PROXIMO e BACKLOG fica a cargo da sessão, conforme x_1. A cópia contém a intervenção e os testes dentro do orçamento. [nao verificado]

## 28/12 00:57 · sessao 5a6fd7a80500 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | quedas 11 distintas, 14 ocorrências | produto 13+/5− | teste 10+/4− | proximo: aplicar sobre o pedido 6 | onde: app/chamados/services/fio.py:861

A cópia permite conferir o pedido 5. A atribuição por pedido considera a primeira ocorrência em x_1 e as alterações de x_2/x_3. A história individual dos pedidos 1–3 está [nao verificado].

### 1. E08 — quatro testes, um conserto [nao verificado]

| Teste | Rastro | [nao verificado]
|---|---|
| `test_RED_base_acusa_cada_sitio_S_pelo_id` | test_e4b_c12_base_sitio_mudou.py:41 |
| `test_base_nao_acusa_como_escritor_novo_o_arquivo_de_onde_um_sitio_saiu` | test_e4b_c12_base_sitio_mudou.py:51 |
| `test_fora_da_base_a_identidade_segue_a_arvore_de_hoje` | test_e4b_c12_base_sitio_mudou.py:57 |
| `test_RED_um_subTest_por_sitio` | test_e4b_c12_selo.py:25 |

**Causa — pedido 4, registro do código antigo.** Na cópia do pedido 5, o escritor continua em `processar_post_fio`. O savepoint mudou o recuo da segunda linha da chamada de 39 para 47 espaços. O selo compara função e texto literal, daí encontrar zero chamadas. (`fio.py:1274-1275`, `e4b_c12_sitios.json:436-442`, `e4b_c12_verificar.py:87-98`).

**Cerca e trilha preservadas.** Vínculo com a pessoa, RBAC, releitura sob trava, transição pela porta de pauta e auditoria estrita `responder_admin`. (`fio.py:1209,1221-1224,1254-1290`, `fecho_runtime.py:146-188`).

**Conserto — atualizar o registro**, `e4b_c12_sitios.json:441-442`.

```diff
-    "original_atual": "chamado.transicionar(novo_status, request.user,\n                                       motivo=request.POST.get('motivo_reabertura'))",
-    "novo": "transicionar_com_pauta(chamado, novo_status, request.user,\n                                       motivo=request.POST.get('motivo_reabertura'))"
+    "original_atual": "chamado.transicionar(novo_status, request.user,\n                                               motivo=request.POST.get('motivo_reabertura'))",
+    "novo": "transicionar_com_pauta(chamado, novo_status, request.user,\n                                               motivo=request.POST.get('motivo_reabertura'))"
```

Conservar identidade E08, função e linha-base. Os quatro testes mantêm as asserções. Outros leitores são o mutante por sítio e a instrumentação ORM. (`e4b_c12_verificar.py:139-160,199-207`). Produto 0, teste 2+/2−. [nao verificado]

### 2. `test_R3_guarda_metodo_csrf_e_vinculo`

**Causa — pedido 4, preparo contraditório.** O segundo `force_login(self.admin)`, no cliente CSRF, derruba a sessão administrativa do primeiro cliente pela regra de sessão única. A falha ocorre no POST seguinte, antes do teste da conta sem alcance. (`test_resolver_conversa.py:79-85`, `core/signals.py:46-53`, `core/views.py:29-39`).

**Conserto**, imediatamente após a asserção de CSRF em `test_resolver_conversa.py:81`.

```diff
         self.assertEqual(csrf.post(url, dados).status_code, 403)
+        self.client.force_login(self.admin)
         alheio = self.chamado(self.bia, 'beneficio')
```

Nenhuma porta ficou mais frouxa por essa alteração. A conversa exige POST, autenticação, ambas as permissões, envelope íntegro e vínculo com o chamado. A conta autenticada sem alcance recebe 404 pelo juiz de acesso. (`views_resolver.py:43-46,515-525`, `views.py:47-54`, `colaboradores/mixins.py:315-325`).

As recusas permanecem cobradas no próprio R3, inclusive ausência de carimbo e aviso, e o acesso compartilhado continua coberto nas outras portas da Resolver. (`test_resolver_conversa.py:85-94`, `test_resolver.py:135-148`). A sessão única continua cobrada em `core/tests/test_sessao_unica.py:24-39`. Produto 0, teste 1+.

### 3. `test_RED_fio_entra_no_runtime_pela_acao_real`

**Causa — pedido 4, dublê anterior às novas dependências.** O corpo real é executado com módulos substituídos. A importação incondicional de `AvisoResolver` falha mesmo no fio legado, que só precisa desse modelo diante de uma origem Resolver. (`test_e4b_c6_memoria.py:159-174`, `e4_apoio.py:14-20`, `fio.py:1214,1226-1231`).

**Conserto**, `fio.py:1214,1230`, mover a importação para seu único consumidor.

```diff
-            from chamados.models import AvisoResolver
...
                 if origem:
+                    from chamados.models import AvisoResolver
                     lavra.avisar_ato_resolver(origem, AvisoResolver.TipoAto.NOTA, chamado.colaborador_id, chamado_id=chamado.pk)
```

Completar também os dublês, pois a nova exceção é necessária no `except` e o módulo de lavra identifica a origem. (`fio.py:1213-1215,1280-1282`, `test_e4b_classe_e_memoria.py:337-345`).

```diff
+        self.a.mods['chamados.services.materializacao'].AtoDoPlantioMudou = type('AtoDoPlantioMudou', (RuntimeError,), {})
         self.a.mods.update({
+            'chamados.services.lista_resolver_lavrada': NS(requisicao_resolver=lambda: None,
+                avisar_ato_resolver=Mock(side_effect=AssertionError('Aviso fora da Resolver'))),
```

Asserções de pauta e pushes intactas (`test_e4b_c6_memoria.py:175-177`). A nota, o aviso e a trilha reais continuam cobrados em `test_resolver_conversa.py:166-219`. Leitores da mudança são fio/modal e Resolver (`views.py:785,1079`, `views_resolver.py:571,578`). Produto 1+/1−, teste 3+. [nao verificado]

### 4. `test_RED_reapontar_ignora_validacao_da_concorrente_posterior_ao_corte`

**Causa — pedido 5, dependência nova na carga do módulo.** O teste executa o arquivo inteiro com `chamados.models` substituído. `FollowupChamado` é necessário exclusivamente no ramo de aplicar declaração. (`test_os6_relogio_memoria.py:359-372`, `fio.py:234,1024-1029`). [nao verificado]

```diff
-from chamados.models import ChamadoColaborador, FollowupChamado
+from chamados.models import ChamadoColaborador
...
         if estado_primeiro and acao == 'aplicar_declaracao_texto':
+            from chamados.models import FollowupChamado
```

A costura histórica mantém seu teste integral, incluindo retratação no corte e ausência de leitura do relógio atual. (`test_os6_relogio_memoria.py:373-380`). O único consumidor do import é a guarda da nota, coberta por M16 e M18 (`test_resolver_mais_fio.py:164-177,199-213`). Produto 2+/1−, teste 0. [nao verificado]

### 5. Custo da gaveta — dois testes [nao verificado]

**Causa — produto do pedido 5.** `test_a_gaveta_custa_o_mesmo_com_1_e_com_9_casos` (`test_resolver.py:688-713`) e `test_uma_leitura_e_custo_constante_com_1_e_9_casos` (`test_resolver_decide.py:448-468`).

O Mais percorre todos os chamados da pessoa. Cada chamado paga um `EXISTS` de perguntas materializadas antes de ser rejeitado pela categoria. Oito chamados adicionais explicam as oito consultas adicionais, 62 → 70. (`resolver_caso.py:313,407`, `fio.py:861-867`, `disputa_emissao.py:860,873-885`, `test_resolver.py:69-82`).

**Conserto**, `fio.py:862-867`.

```diff
-    from chamados.models import chamado_orfao_e_regularizavel
+    from django.db.models import Prefetch
+    from chamados.models import PerguntaDisputa, chamado_orfao_e_regularizavel
...
-    return [ch for ch in ChamadoColaborador.objects.filter(colaborador=colaborador).order_by('pk')
+    campos = PerguntaDisputa.objects.only('chamado_destino_id', 'materializada_em')
+    chamados = (ChamadoColaborador.objects.filter(colaborador=colaborador).select_related('celula', 'colaborador')
+                .prefetch_related(Prefetch('perguntas_que_resolvem', queryset=campos, to_attr='_perguntas_do_lote'))
+                .order_by('pk'))
+    return [ch for ch in chamados
             if chamado_orfao_e_regularizavel(ch) and not dia_na_lista_do_admin(colaborador, ch)]
```

Em `disputa_emissao.py:860`, aproveitar a leitura em lote na mesma guarda.

```diff
-    if chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists():
+    perguntas = getattr(chamado, '_perguntas_do_lote', None)
+    if (any(p.materializada_em is not None for p in perguntas) if perguntas is not None
+            else chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists()):
```

O lote paga uma consulta pelas perguntas, com somente os campos necessários. Preservam-se a lâmpada, o motivo de recusa, o selo de vitalidade, a igualdade 1/9 e o teto de 75. (`test_o261_fabrica_le_a_lampada.py:59-83`, `test_contract_leitores_vitalidade.py:68,363-367`, os dois testes acima). [nao verificado]

Leitores afetados são prévia e releitura antes/depois da trava. A execução continua consultando novos objetos. (`fio.py:994,998`, `resolver_caso.py:313`, `acoes_disputa.py:249-252`). Previsão de 62/62 [nao verificado]. Custo constante para outros tipos de órfãos que consultam turno e dia [nao verificado]. Produto 10+/3−, teste 0. [nao verificado]

### 6. M4 e M17 — pedido 5, preparo contraditório

- **`test_M4_pergunta_pelos_dois_atendimentos_da_pessoa`**. O preparo já abre perguntas pelo cartório. A confirmação reaproveita a identidade existente, enquanto o teste espera aviso de nascimento. (`test_resolver_mais_fio.py:44-49,63-77`, `disputa_emissao.py:921-951`, `signals.py:429-438`). [nao verificado]
- **`test_M17_proposta_recusada_e_marco_preenchido_sem_oferta`**. O mesmo preparo deixa a pergunta existente. O helper tenta inserir outra pela mesma identidade e o banco recusa corretamente. (`test_resolver_mais_fio.py:180-185`, `test_resolver.py:76-81`, `models.py:4442-4447`).

**Conserto comum**, `test_resolver_mais_fio.py:48-49,61`.

```diff
-        gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
-        call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
+        with patch('chamados.services.fabrica_da_celula.perguntar_pela_celula', return_value=[]):
+            gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
+            call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
...
+        self.assertFalse(PerguntaDisputa.objects.filter(colaborador=self.ana, data_evento__in=dias).exists())
         return chamados
```

A fábrica real volta antes da confirmação. Sua emissão automática e idempotência permanecem cobradas em `test_fabrica_por_evento.py:34-43,60-74`. Todas as asserções de M4 e M17 permanecem. Outros leitores do preparo são M5, M6, M16 e M18 (`test_resolver_mais_fio.py:79-99,164-213`). Produto 0, teste 4+/2−. [nao verificado]

### Lista fechada, na ordem de aplicação

| Ordem | Sítio | Produto +/− | Teste +/− | [nao verificado]
|---|---|---:|---:|
| 1 | fio.py:1214,1230 + test_e4b_c6_memoria.py:162 | 1/1 | 3/0 |
| 2 | fio.py:234,1024 | 2/1 | 0/0 |
| 3 | fio.py:862 + disputa_emissao.py:860 | 10/3 | 0/0 |
| 4 | e4b_c12_sitios.json:441-442 | 0/0 | 2/2 |
| 5 | test_resolver_conversa.py:81 | 0/0 | 1/0 |
| 6 | test_resolver_mais_fio.py:48-61 | 0/0 | 4/2 |
| **Total** | | **13/5** | **10/4** |

O pedido 6 pode ter mexido em `fio.py:234,861,1024,1214,1230,1274`, nos testes M4/M17 e nas portas que eles exercitam em `acoes_disputa.py` e `models.py`. Estado do pedido 6 e resultado dos consertos [nao verificado]. [nao verificado]

## 28/12 00:56 · sessao fcaf88b809c0 · - · - · origem=Ronald (tmux)

**Causa das duas quedas de custo:** produto do pedido 5. `_mais` consulta todos os chamados do colaborador (`app/chamados/services/resolver_caso.py:313`, `app/chamados/services/fio.py:861-867`) e paga um `.exists()` por chamado (`app/chamados/services/disputa_emissao.py:860`). A fixture tem categoria e subcategoria `x`, rejeitadas somente depois dessa consulta (`app/chamados/tests/test_resolver.py:69-82`, `app/chamados/services/disputa_emissao.py:873-886`).

Correção mínima proposta, em `fio.py:862-867`:

```diff
-    from chamados.models import chamado_orfao_e_regularizavel
+    from django.db.models import Prefetch
+    from chamados.models import PerguntaDisputa, chamado_orfao_e_regularizavel
-    return [ch for ch in ChamadoColaborador.objects.filter(colaborador=colaborador).order_by('pk')
+    campos = PerguntaDisputa.objects.only('chamado_destino_id', 'materializada_em')
+    chamados = (ChamadoColaborador.objects.filter(colaborador=colaborador).select_related('celula', 'colaborador')
+                .prefetch_related(Prefetch('perguntas_que_resolvem', queryset=campos, to_attr='_perguntas_do_lote'))
+                .order_by('pk'))
+    return [ch for ch in chamados
             if chamado_orfao_e_regularizavel(ch) and not dia_na_lista_do_admin(colaborador, ch)]
```

Em `disputa_emissao.py:860`:

```diff
-    if chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists():
+    perguntas = getattr(chamado, '_perguntas_do_lote', None)
+    if (any(p.materializada_em is not None for p in perguntas) if perguntas is not None
+            else chamado.perguntas_que_resolvem.filter(materializada_em__isnull=False).exists()):
```

Produto 11 linhas novas/substitutas e 4 retiradas. Teste 0. O prefetch paga uma consulta por lote, preservando o juízo original e a guarda da lâmpada. Previsão 62/62, execução [nao verificado]. Permanecem os tetos de 75 e a leitura única (`test_resolver.py:688-713`, `test_resolver_decide.py:448-468`), o selo de vitalidade (`test_contract_leitores_vitalidade.py:68,347-367`) e os testes de lâmpada (`test_o261_fabrica_le_a_lampada.py:59-83`). [nao verificado]

Os leitores do lote são a gaveta e as releituras antes/depois da trava (`resolver_caso.py:313`, `fio.py:994,998`). O fecho usa PKs (`disputa_emissao.py:1064-1093`). O executor consulta novos objetos (`acoes_disputa.py:249-252`), portanto mantém a leitura viva.

Órfãos efetivamente elegíveis também podem consultar turno e célula (`disputa_emissao.py:806,1040`), com custo constante geral [nao verificado].

## 28/12 00:55 · sessao 201ce4e86745 · - · - · origem=Ronald (tmux)

- E08, quatro testes, regressão de registro do pedido 4. O escritor permanece em `processar_post_fio`, com 47 espaços na continuação da chamada, contra 39 no manifesto. Atualizar `original_atual` e `novo`, sem mudar `funcao`, `original` ou `linha_base`. A comparação literal e a mutação explicam a quebra, inclusive sob a base congelada. `app/chamados/services/fio.py:1274-1275`, `app/chamados/tests/e4b_c12_sitios.json:436-442`, `app/chamados/tests/e4b_c12_verificar.py:87-98,139-160`.
- A cerca e trilha seguem presentes em vínculo, RBAC, releitura, coletor e evento estrito. `app/chamados/services/fio.py:1209,1222,1253-1275,1290`, `app/chamados/services/fecho_runtime.py:146-185`. Os leitores são fio/modal e Resolver. `app/chamados/views.py:785,1079`, `app/chamados/views_resolver.py:571,578`.
- C6, pedido 4, dublês anteriores às novas dependências. Mover `from chamados.models import AvisoResolver` de `fio.py:1214` para dentro de `if origem:` em `fio.py:1230`; acrescentar dublês de `AtoDoPlantioMudou` e `lista_resolver_lavrada` ao preparo em `test_e4b_c6_memoria.py:162`. As provas de pauta e pushes permanecem em `test_e4b_c6_memoria.py:175-177`; aviso real e trilha em `test_resolver_conversa.py:166-219`. [nao verificado]
- OS6, pedido 5, import de `FollowupChamado` dispensável na carga do módulo. Retirá-lo do import de `fio.py:234` e importá-lo no ramo de aplicação de declaração em `fio.py:1024`, onde tem uso exclusivo em `1029`. O teste histórico permanece integral em `test_os6_relogio_memoria.py:336-380`; a aplicação da nota segue cobrada em `test_resolver_mais_fio.py:164,199`. [nao verificado]

Total proposto para estes seis testes, 4 linhas de produto e 5 de teste tocadas. O pedido 6 pode ter mexido nos três locais de `fio.py`. [nao verificado]

## 28/12 00:55 · sessao 4e9401798128 · - · - · origem=Ronald (tmux)

**M4 e M17 — preparo contraditório introduzido no pedido 5.** `furos()` executa o cartório com `--apply` antes da confirmação, e o cartório já chama a fábrica de perguntas. [test_resolver_mais_fio.py:44–61] [ponto/management/commands/processar_cartorio.py:69–71] [ponto/services/cartorio.py:1172–1191]

- M4 espera aviso `ABRIR_PERGUNTA`, mas a pergunta existente é reutilizada. O sinal distingue nascimento (`created=True`) de alteração. [test_resolver_mais_fio.py:75–77] [models.py:3587–3590,3673–3675] [signals.py:429–438]
- M17 tenta inserir outra pergunta para a mesma identidade. O helper usa `.create()` e a restrição de unicidade corretamente recusa a duplicata. [test_resolver_mais_fio.py:184–185] [test_resolver.py:76–81] [models.py:4442–4447]

**Correção comum**, em `test_resolver_mais_fio.py:48–49`, mantendo todas as asserções:

```diff
-        gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
-        call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
+        with patch('chamados.services.fabrica_da_celula.perguntar_pela_celula', return_value=[]):
+            gerar_celulas_periodo(min(dias), max(dias), hoje=timezone.localdate(), colaborador_id=self.ana.pk)
+            call_command('processar_cartorio', '--empresa', str(self.sul.pk), '--apply', verbosity=0)
```

Antes de `return chamados`, acrescentar:

```python
self.assertFalse(PerguntaDisputa.objects.filter(colaborador=self.ana, data_evento__in=dias).exists())
```

A fábrica volta ao funcionamento real antes do POST. Sua emissão automática e idempotência continuam cobradas em `test_fabrica_por_evento.py:34–43,60–74`. Outros leitores da fixture são M5, M6, M16 e M18. [test_resolver_mais_fio.py:79–99,164–177,199–213]

**Tamanho:** zero linhas de produto, quatro linhas no trecho novo de teste, duas substituídas. Resultado de execução [nao verificado]. [nao verificado]

## 28/12 00:52 · sessao 762abdabf137 · HAIKU-OPERADOR-PERGUNTA · leitura · origem=Code

RESUMO: achado | blocos 6 | produto 3170 testes 5020 | perguntas ao Ronald 0 | proximo: fechar o contrato e aguardar a vez | onde: app/docs/BACKLOG.md:3090

## 1. Contrato consolidado

O desenho está aprovado. Os achados desta leitura são dependências do código guardado ausentes na main, o censo incompleto dos arquivos guardados e uma prova adicional registrada posteriormente. Nenhum exige nova decisão de Ronald. app/docs/CORTES.md:2892-2912; app/docs/BACKLOG.md:3090.

- **RESPONDIDA por TRES-RESPOSTAS-2712-2125.** A medida aceita é 29/30, mediana 1,47 s, prazo 2,9 s. A terceira conferência verde encerra D1 e D2. app/docs/RELATO.md:14,26194; app/docs/CORTES.md:2977.
- A construção espera F4, TXT, chave das Contas, F5 e Folha etapa 3. Miolo e tela das Contas seguem independentemente. app/docs/CORTES.md:2906,2944,2965.
- A main registra ainda 50 perguntas reais do DP e da supervisão, sem nomes, que Ronald fornecerá para prova antes do pouso. Seus textos estão [nao verificado]. app/docs/BACKLOG.md:3090; app/docs/RELATO.md:26372.
- A cópia recebida é um arquivo exportado, sem `.git`. HEAD, limpeza da árvore e conteúdo integral de `refs/guardado/haiku-operador-pergunta` estão [nao verificado].

### As 15 observações incorporadas

| Nº | Obrigação do contrato |
|---|---|
| 1 | Haiku interpreta intenção. Autoridades de domínio permanecem as existentes. CLAUDE.md:14-16,74-76. |
| 2 | Preservar intake, proposta, lembrete e tratamento de `capacidade_ausente`. app/core/views_ia.py:129,292,347,912-950; mensageria/nucleo/views.py:149. |
| 3 | Retirar os classificadores guardados. Recuperar seletivamente o restante. app/docs/CORTES.md:2896. |
| 4 | Escolha com escritor único, código, referência e conferência no servidor. CLAUDE.md:26-28; app/docs/CORTES.md:2899. |
| 5 | Abertura pelo pedido validado, declarando também o universo somado. app/docs/CORTES.md:2148,2900. |
| 6 | Dia da resposta para todos os assuntos, auditoria de recusa uniforme. app/docs/CORTES.md:2268,2901. |
| 7 | Chamada curta com modelo configurado e prazo aceito. mensageria/nucleo/ia.py:79-99; app/docs/RELATO.md:26194. |
| 8 | Exame por entrada no contêiner, sem diário, nomes reais ou chave exposta. CLAUDE.md:158-159; app/docs/CORTES.md:2903. |
| 9 | RED, mutantes, volta intermediária, verificador, inteira, host, Opus e árvore certificada. CLAUDE.md:150-153; .claude/skills/raias-e-pouso/SKILL.md:42-49. |
| 10 | Quatro origens, três combinações inéditas, tipo médico cadastrado, raízes, períodos inteiros e tempos antes/depois. app/docs/CORTES.md:2145-2160,2265-2281. |
| 11 | Dispensa específica da ENTRADA-DE-OBRA, impacto zero informado, duas voltas. CLAUDE.md:255-283; app/docs/CORTES.md:2143,2905. |
| 12 | Escritores atuais, confirmação recebida, auditoria estrita e smoke das duas cascas. app/core/views_ia.py:894-907; .claude/skills/front-ui/SKILL.md:15-17. |
| 13 | Diário com confirmação efetiva, idempotência e hora original. Dispensa apenas para mensageria antiga/inacessível. mensageria/nucleo/diario.py:128-147; app/docs/CORTES.md:2977. |
| 14 | Compatibilidade nas duas ordens de deploy, com mensageria preparada primeiro. bin/deploy.sh:335-351; app/docs/CORTES.md:2156. |
| 15 | F5 e Folha etapa 3 acrescentadas à vez. app/docs/CORTES.md:2944,2965. |

### Arquivos em comum e precedência

| Obra | Arquivos identificados ou previstos pelo corte |
|---|---|
| F4 | `app/chamados/views_resolver.py:251`, `app/chamados/services/resolver.py:64,128`, novo `resolver_lavrado.py`, cron e testes. app/docs/RELATO.md:26308-26311. |
| TXT | `app/folha/export.py:54,1391`, `app/folha/views_rescisao.py:90`, `app/folha/services/rescisao.py:91`, `app/folha/urls.py:13-19`, `app/colaboradores/admin.py:27`, cadastro de empresa. app/docs/RELATO.md:26315,26336,26376. |
| Chave | `app/core/views_usuarios.py:191,239,309,324,356`, `app/core/views_setores.py:16`, `app/core/views_quadro.py:13`, `app/core/credenciais.py:126`, `app/colaboradores/views.py:1727`, administração Django e respectivos templates/testes. app/docs/CORTES.md:2875. |

O conjunto exato dos diffs futuros das três obras está [nao verificado]. Particular atenção a `core/urls.py`, administração de contas e leitores de permissão. Repetir o censo sobre o HEAD de abertura. app/core/urls.py:18,82-101.

Também conferir `eval/golden.py` com CONTADOR-ELEGIVEIS-DA-11 e `app/relatorios/views.py` com O30-F3-CONSTRUIR. São os dois cruzamentos já identificados anteriormente. app/docs/RELATO.md:24817.

## 2. O que fica e o que sai do guardado

As referências desta tabela marcadas **G** são posições da tentativa guardada, demonstradas pelo anexo x_a1 ou pelo laudo x_7. Os demais apontamentos são da cópia atual.

| Arquivo | Funções e decisão |
|---|---|
| `app/core/busca.py` | **Ficam** `parecidos` e `qs_colaborador` com universo `visiveis` opcional. Busca geral conserva o comportamento atual. Catálogo aceita nome ou CPF, veta matrícula/ref digitada. app/core/busca.py:93-149; G:116-157. |
| `app/core/ia_acoes.py` | **Fica** `ACOES_CATALOGO`, seis entradas correspondentes aos quatro direitos. Preservar `pode_usar_a_ia` atual. app/core/ia_acoes.py:69-71; G:50-62. |
| `app/core/ia_catalogo.py` | **Ficam** `resolver_periodo`, `_periodo_json`, `_periodos_json`, `_situacao`, `_texto_valor`, `_valor_da_tabela`, `_projetar`, `_pessoa`, `_quem`, `_quando`. G:45-179. |
| Mesmo arquivo | **Ficam** `_projetar_ausencia`, `_ler_ausencias`, `_ler_ferias`, `_nome_escala`, `_ler_escalas`, `_ler_cadastro`. G:180-484. |
| Mesmo arquivo | **Ficam** `_conselho_escala`, `_colegas_por_dia`, `_conselho_ferias`, `_tipos_de_ausencia`, `CATALOGO`, `descritor`. G:485-780. |
| Mesmo arquivo | **Ficam** `marca_da_consulta`, `_tabela_saldos`, `texto_da_consulta`, `formatos_da_consulta`, `tabelas_da_consulta`. Acrescentar abertura pelo pedido validado. G:781-824; app/docs/CORTES.md:2900. |
| Mesmo arquivo | **Ficam, corrigidos**, `_recusa`, `_lista_de_textos`, `_validar`, `_auditar`, `_reconhecidos`, `_recorte_auditavel`, `recusar`, `_recusar_pedido_invalido`, `_pedido_canonico`, `faltam_acoes`, `_buscar_pessoas`, `consultar`. Separar validação de execução, corrigir B04, identidade e `dia_leitura`. G:825-1141. |
| `app/core/intake.py` | **Fica** extração compartilhada `defaults_ferias`. **Saem** `_FLEXOES_COM_ANEXO`, `pede_relatorio` e sua chamada em `intencao_da_frase`. app/core/intake.py:191-210; app/core/views_ia.py:502-532; G:193-249. |
| `app/core/views_ia.py` | **Ficam, adaptados**, envelopes de catálogo, guarda dos parâmetros do arquivo, pedido anterior e referência resolvida. **Sai** `_escolher_pessoa_catalogo` nominal. Guardas de sim e intake provêm da main. G:906-1140; app/core/views_ia.py:881-950. |
| `app/templates/core/_copiloto.html` | **Saem** armazenamento, retirada por índice e remendos B02 do guardado. Usa-se o painel atual com botões de escolha e arquivo. G:142-164,228-252; main:130-251. |
| `app/relatorios/views.py` e `app/core/urls.py` | Recuperar porta de arquivo autorizada e apresentação compartilhada. G:1551-1573; main app/relatorios/views.py:1431,1539-1561; app/core/urls.py:18. Implementação integral guardada [nao verificado]. |
| `app/core/censo_pergunta2.py` | Aplicar troca singular/plural somente se a refatoração do leitor oficial for recuperada. app/core/censo_pergunta2.py:52. |
| `mensageria/nucleo/catalogo.py` | **Saem** `e_do_catalogo`, todas as listas de destino, extração de nome da frase, `diz_os_assuntos`, `continua_o_pedido`. Recuperar apenas transporte/interpretação estruturada aproveitável. G:22-272; app/docs/CORTES.md:2896. |
| `mensageria/nucleo/views.py`, `copiloto.py` | Aproveitar integração com diário e contrato do pedido. A porta curta será separada. app/mensageria/nucleo/views.py [nao verificado]; mensageria/nucleo/views.py:122-149; mensageria/nucleo/copiloto.py:624-640. |
| `eval/` | Aproveitar quatro pedidos esperados e validação determinística de período. A prova agora mede destino e descritor. Cura do exame noturno permanece em obra própria. G:eval/juiz.py:252-318; app/docs/BACKLOG.md:1422. |
| Testes guardados | `test_ia_catalogo.py` (1524 linhas), `test_ia_catalogo_arquivo.py` (626), `test_ia_catalogo_chat.py` (935 no cabeçalho do patch). Preservar provas de domínio; substituir as de roteamento lexical, escolha nominal e histórico armazenado. G:x_a1; os últimos trechos estão [nao verificado]. | [nao verificado]

**Achado de integração.** O catálogo guardado importa `situacoes_de_ferias`, `avisos_de_agendamentos` e `celulas_do_periodo(..., campos=...)`. A main tem os leitores singulares e a assinatura sem `campos`. Também possui CSV inline e `_pdf_colaboradores`, enquanto o guardado usa geradores genéricos. app/ferias/situacao.py:138,309; app/escala/alimentacao.py:54; app/relatorios/views.py:1431,1539-1561.

Recuperar a implementação guardada desses auxiliares, se identificada, ou adaptar pelos leitores existentes, com provas de equivalência e carga. A implementação integral desses auxiliares está [nao verificado].

**Mudança do painel:** o copiloto atual apaga armazenamento legado, vive na página, limpa no encerramento e exige `respondeu=1` para confirmar. Preservar os comportamentos dos testes R1–R10. app/templates/core/_copiloto.html:130-200; app/core/views_ia.py:894-907; app/core/tests/test_copiloto_nao_guarda.py:103-283.

## 3. Entrada e transições

Porta atual: POST `core:ia_perguntar`, autenticação, `pode_usar_a_ia`, proposta, intake, mensageria e envelope de resposta. app/core/urls.py:18; app/core/views_ia.py:879-950.

A seguinte é a tabela contratada para a construção. Os testes são pedidos futuros [nao verificado]. [nao verificado]

| Estado/entrada | Destino e resposta esperada | Teste | [nao verificado]
|---|---|---|
| Sem autorização | Recusa antes de qualquer serviço. | T01, POST sem gate. views_ia.py:885. |
| Sim, proposta viva, resposta recebida | Escritor atual executa uma vez. | T02, sim repetido. views_ia.py:894-907. |
| Sim sem recebimento | Recusa; zero escrita. | T03, omitir `respondeu`. views_ia.py:897-899. |
| Cancelar ação | Cancela pela porta atual. | T04. views_ia.py:919-924. |
| Botão válido | Consulta pela referência oferecida. | T05, Haiku não chamado. CORTES.md:2899. |
| Número sozinho com escolha aberta | Resolve a lista, se foi a última pergunta. | T06, escolha posterior à ação. CORTES.md:2899. |
| Número, CPF ou data sozinho com ação aberta | Completa intake se a ação pediu por último. | T07. views_ia.py:347-384. |
| Demais frases, inclusive com ação aberta | Chamada curta com estado aberto informado. | T08, chamada obrigatória. CORTES.md:2896. |
| `consultar`, pedido válido | Core consulta, abre assunto/pessoas/período, lista e arquivos. | T09. CORTES.md:2897,2900. |
| Consulta inválida | Segunda tentativa; persistindo erro, esclarecimento e assuntos. | T10, nenhuma chamada ao chat. CORTES.md:2897. |
| Consulta sem permissão ou pessoa invisível | Recusa terminal auditada. | T11, leitor não chamado. CORTES.md:2904. |
| Consulta mais ação | Consulta responde, pede ação em outra frase, preserva ação aberta e lembrete. | T12. CORTES.md:2897; intake_conversa.py:70. |
| `acao` com ação aberta | Tenta completar a existente; segue prévia e sim atuais. | T13. views_ia.py:347,438. |
| `acao` sem complemento reconhecido | Intake atual; se recusar, chat atual. | T14. views_ia.py:292-310,930-937. |
| `chat`, intake completa ou reconhece | Prevalece ação atual. | T15, proposta e nenhuma escrita. CORTES.md:2897. |
| `chat`, intake recusa | Chat atual; se `capacidade_ausente`, acrescentar assuntos. | T16. mensageria/nucleo/views.py:149. |
| Chamada curta inicial falha ou prazo acaba | Diário da queda na mensageria nova; intake/chat atuais. | T17, timeout controlado. CORTES.md:2977. |
| IA desligada ou sem chave | Mesmo caminho anterior, motivo próprio no diário. | T18. mensageria/nucleo/copiloto.py:643-650. |
| Mensageria antiga ou inacessível | Log core com hora/motivo; segue caminho anterior. | T19, 404, conexão e prazo. CORTES.md:2977. |
| Nova frase com escolha aberta | Encerra escolha, leva pedido pendente como anterior. | T20, nome digitado vira nova pergunta. CORTES.md:2899. |

Uma consulta já escolhida conserva esse destino durante a correção. Erro na segunda chamada não autoriza fuga ao chat. app/docs/CORTES.md:2897.

## 4. Chamada curta e diário

**Contrato proposto da porta** `POST /api/escolher/`, em `mensageria/nucleo/catalogo.py`, autenticada pela mesma autoridade de `/api/perguntar/`. mensageria/nucleo/views.py:111-149; mensageria/config/urls.py:14-15. Implementação [nao verificado].

- `consultar` recebe o descritor do core. Campos `assunto`, `pessoas`, `recorte`, `periodo`, `saida`, `colunas` opcional, indicador explícito de mesmas pessoas e indicador de ação também pedida. Referências internas permanecem no core. G:app/core/ia_catalogo.py:750-889; app/docs/CORTES.md:2896-2897.
- `acao` e `chat` têm objetos vazios. API exige exatamente uma ferramenta, por `tool_choice` obrigatório. O modelo permanece o configurado. mensageria/nucleo/ia.py:79-99; app/docs/CORTES.md:2896,2907.
- Enviar pergunta, descritor, estado de ação aberta, pedido anterior e últimas frases do admin. Reusar o limite do fio de seis turnos de até 400 caracteres, mascarando CPF anterior independentemente da bolha vizinha. app/core/views_ia.py:69-83; G:views_ia.py:92-108.
- CPF da frase atual pode identificar a pessoa conforme os testes guardados. Pedido canônico, histórico seguinte, diário e auditoria ficam sem CPF cru. G:test_ia_catalogo_chat.py:404-426; mensageria/nucleo/diario.py:68.
- Core verifica nomes palavra por palavra, sem acento e caixa, nas fontes admitidas. Usa `palavras_do_nome`. A busca parcial oficial entra depois dessa prova textual. app/core/busca.py:59-64,143.
- Mesma pessoa exige última resposta de catálogo naquele fio e referência resolvida, com recorte atual. Nome inventado termina em pergunta de quem se trata; nunca vira consulta geral. app/docs/CORTES.md:2896.
- Prazo absoluto de 2,9 s na mensageria por chamada, com folga de rede proposta de 0,5 s no core. A segunda tentativa tem prazo próprio. Manter os 60 s do chat atual. app/docs/CORTES.md:2977; app/core/views_ia.py:37-47. Folga proposta [nao verificado].

**Diário:** uma chave por POST, reutilizada na segunda tentativa e no chat que sucede a queda. O escritor continua `diario.gravar`. Consulta grava assuntos e metadados seguros; queda grava motivo antes do ACK. O chat subsequente conserva essa linha e a hora original. mensageria/nucleo/diario.py:128-147; mensageria/nucleo/copiloto.py:624-640.

Decisão técnica proposta sem migration: identificador de correlação na faixa negativa da PK inteira existente, por POST, com unicidade da PK, conferência do cliente e `get_or_create` transacional no escritor. Atualização de metadados da mesma linha preserva `em`. A confirmação ocorre após escrita efetiva. Colisão é erro explícito. mensageria/nucleo/migrations/0012_conversadochat.py:17; mensageria/nucleo/models.py:217,237-240. Implementação e prova concorrente [nao verificado].

Provar perda do ACK, reenvio, duas perguntas textualmente iguais, retry inválido/válido e timeout. Consulta legítima repetida não pode contar como falha do digest. mensageria/nucleo/diario.py:89-125,150-211.

## 5. Os seis bloqueios e os botões

| Bloqueio | Guarda e prova determinística pela porta | Defeito literal a plantar |
|---|---|---|
| Pessoa errada | Referência exata ofertada, consulta sempre restrita ao universo atual. Mover candidata de nome curto para fora do alcance, manter nome longo. G:app/core/ia_catalogo.py:1072-1115. | Trocar `escolhida = next((p for p in candidatos if p.pk == escolhas[chave]), None)` por `escolhida = candidatos[0] if candidatos else None`. |
| Vazamento | `tem_acao` para todos os assuntos antes de leitores; `get_colaboradores_visiveis` antes do nome. app/colaboradores/mixins.py:238,322. | `visiveis = Colaborador.objects.all()`. |
| Conta divergente | Congelar dia da resposta para todos os assuntos; reconferir PDF/CSV na virada com mesmos dados. G:app/core/ia_catalogo.py:1128-1133. | Restaurar `dia_leitura = (dia_da_resposta if dia_da_resposta and (a == 'ausencia' or (a == 'escala' and periodos[a] is None)) else hoje)`. |
| Arquivo sem auditoria | Falha de `observ.evento` impede qualquer bytes/attachment. app/core/observ.py:94-110. | `estrito=False`. |
| Saúde | Projeção de tipo, dias, situação e existência de documento. Sentinelas de CID, texto e nome de arquivo ausentes no JSON/PDF/CSV. G:app/core/ia_catalogo.py:180-188,252-296. | `'documento': lambda: representante.documento.name`. |
| Ação sem sim | Modelo, prévia e clique de pessoa jamais escrevem ação; sim recebido e proposta viva escrevem uma vez. app/core/views_ia.py:894-907; app/core/tests/test_ia_escreve_com_sim.py:73-195. | `if proposta and _e_um_sim(pergunta):` → `if proposta:`. |

A exceção cadastral permite dado novo no download quando a origem mudou. app/docs/CORTES.md:2268.

**Botões.** Cada oferta tem código opaco e referências, vinculados ao usuário, sessão e identificador da página. A página guarda sua identidade em memória. Cada nova oferta invalida o código anterior. O servidor mantém somente o estado necessário do pedido. app/docs/CORTES.md:2899,2901; app/templates/core/_copiloto.html:130-200.

| Prova | Resultado escrito antes do código |
|---|---|
| 2 a 8 candidatos | Botões com nome e posto, sem CPF. |
| 9 candidatos | Pedir nome completo. |
| Código anterior, outra aba, ref adulterada ou clique repetido | Recusa auditada, nenhum modelo ou leitor de resultado. |
| Candidata saiu do alcance | Recusa, nenhuma substituição pela outra. |
| Número isolado | Mesma referência do botão, inclusive recusa de zero e fora da lista. |
| Escolha e ação abertas | Número atende a última pergunta. |
| Nome digitado ou frase com ordinal | Nova pergunta, pendência anterior segue no descritor. |

Todos esses resultados decorrem de app/docs/CORTES.md:2899. Implementação [nao verificado].

## 6. Prova das aproximadamente 150 frases

| Fonte disponível | Quantidade e situação |
|---|---|
| `eval/golden.py:5-347` | 68 entradas, preservar antigos destinos corretos. |
| x_7, último laudo | 4 frases explícitas dos contraexemplos B01/B07; demais são cenários temporais e de estado. |
| V2 | 4 origens. app/docs/CORTES.md:2145. |
| Testes guardados | 13 bases de relatórios e 20 entradas da matriz de ações, antes da deduplicação. G:test_ia_catalogo_chat.py:115-185. | [nao verificado]
| Medida das 30 frases | Contagem e resultado disponíveis. Textos [nao verificado]. app/docs/RELATO.md:26194. |
| Outros dois laudos | Conteúdo integral e quantidade [nao verificado]. |
| Fernando | Frases ainda não fornecidas [nao verificado]. app/docs/CORTES.md:2903. |
| Ronald | 50 reais prometidas; textos [nao verificado]. app/docs/BACKLOG.md:3090. |

Com as 68 do golden, 4 do último laudo e 4 origens, há 76 entradas brutas. Com as 50 de Ronald, 126. Completar com 24 casos distintos derivados das matrizes, continuidade e contraexemplos; deduplicar e completar eventual diferença. Sem as 50, seriam necessárias 74 entradas adicionais. Quantidade efetivamente distinta [nao verificado].

**Gabarito prévio:** `id | fonte:linha | frase | fio | pedido_anterior | acao_aberta | escolha_aberta | ferramenta_esperada | destino_final | pessoas | periodo | assuntos | saida`. Fixar antes das rodadas. Resultado acrescenta rodada, observado, duração e erro. app/docs/CORTES.md:2903.

Execução futura pela sessão, usando a fonte nova de escolha e o gabarito enviados pela entrada:

```bash
docker exec -i -e PYTHONDONTWRITEBYTECODE=1 mensageria python -B -c '<executor de eval/escolha.py>' < pacote-escolha.json
```

O executor inicializa Django, lê a configuração do cliente em memória, carrega a função nova recebida por stdin e chama exclusivamente o intérprete. Nenhum POST de produto, diário, arquivo publicado, impressão de cliente/chave ou traceback com credenciais. docker-compose.mensageria.yml:2-24; mensageria/nucleo/ia.py:79-99. O harne

[truncado em 20000 de 32442 caracteres]

## 28/12 00:49 · sessao 4f2041aa9a55 · - · - · origem=Ronald (tmux)

- 68 entradas em `eval/golden.py:5-347`, quatro origens no V2, quatro frases explícitas no laudo x_7, 13 consultas e 20 casos de ação no patch x_a1, além de 50 perguntas prometidas pelo Ronald, registradas em `app/docs/BACKLOG.md:3090`. Textos das 50, dos laudos anteriores e das 30 chamadas medidas [nao verificado]. A amostra precisa ser deduplicada antes de completar aproximadamente 150 casos.
- Chamada curta em `/api/escolher/`, com as três ferramentas obrigatórias, prazo absoluto de 2,9 s e o modelo configurado hoje. Reutilizar a autenticação de `mensageria/nucleo/views.py:111-119` e credencial de `mensageria/nucleo/ia.py:79-99`.
- Diário pelo escritor oficial `mensageria/nucleo/diario.py:128-147`, com correlação idempotente por POST, confirmação de escrita e preservação da hora. A PK existente permite propor uma faixa de identificadores separada da sequência, sem migration (`mensageria/nucleo/migrations/0012_conversadochat.py:17`). Implementação e compatibilidade concorrente [nao verificado].
- Prova futura por `docker exec -i ... python -B`, recebendo código e gabarito pela entrada, chamando a função de escolha diretamente. O `eval/harness.py:13-27,67-83` atual dispara POST de produto e grava, portanto sua execução é inadequada para este exame.
- Teto proposto da sessão: 220 linhas de produto e 320 de testes para mensageria, 90 de produto e 100 de testes para eval. Duas rodadas com `100*certas >= 95*N`, contabilizando destino após intake. Resultado futuro [nao verificado]. [nao verificado]

Nenhum arquivo criado ou modificado.

## 28/12 00:49 · sessao 315aca489f35 · - · - · origem=Ronald (tmux)

Apuração da entrada e do painel entregue ao agente principal, com referências, transições, testes e mutantes. [nao verificado]

Achado que afeta o desenho da prova: os testes proibidos de alterar em `ponto/` exigem que a ação não chame `_chamar_servico`. A chamada curta deve ter adaptador próprio, compartilhando o transporte HTTP com o chat. `app/ponto/tests/test_aviso_abono_dia_trabalhado.py:44-51`; `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:131-139`; `app/core/views_ia.py:37-47`.

O painel vigente guarda o fio apenas na página, já remove o armazenamento legado e exige aviso de recebimento para confirmar propostas. `app/templates/core/_copiloto.html:130-200`; `app/core/views_ia.py:894-907`.

A main também registra a prova adicional de 50 perguntas reais trazidas por Ronald e a precedência de F5 e Folha etapa 3. `app/docs/BACKLOG.md:3090`; `app/docs/RELATO.md:26372`.

## 28/12 00:48 · sessao 604d4f241db3 · - · - · origem=Ronald (tmux)

**Catálogo e arquivos:** reaproveitar os leitores, validação, projeção, formatação, auditoria e testes do material guardado. Adaptar identidade, data de referência e colunas das recusas. CORTES.md:2896-2902. [nao verificado]

**Achados da main**

- Os leitores plurais de férias usados no código guardado não estão na cópia. Existem os leitores singulares em app/ferias/situacao.py:138,309. A implementação guardada dos plurais está [nao verificado].
- `celulas_do_periodo` ainda não aceita `campos=`. O carregador oficial de vínculos está em app/escala/alimentacao.py:54,346.
- PDF e CSV hoje são produzidos pelo Gerador em app/relatorios/views.py:1431,1495,1539-1561. Os auxiliares genéricos guardados não aparecem integralmente no anexo.
- A permissão e visibilidade permanecem nos leitores de app/colaboradores/mixins.py:238,322.
- O escritor estrito permanece em app/core/observ.py:94-110.

**Teto proposto:** catálogo 1.650 linhas de produto e 1.900 de teste, arquivos 350 de produto e 800 de teste, incluindo as duas voltas. Estimativa de planejamento [nao verificado]. [nao verificado]

Inventário dos símbolos, censo de arquivos, seis guardas e mutantes literais enviados ao agente principal. A verificação independente da referência guardada não foi possível [nao verificado].

## 28/12 00:48 · sessao 18e60baa279a · TXT-RESCISAO-DOMINIO · leitura · origem=Code

RESUMO: achado | lotes 2 | produto 400 testes 400 | perguntas ao Ronald 0 | proximo: despachar E3a | onde: app/folha/services/rescisao_emissao.py:35-101

Os números do resumo são tetos de inclusões. Estimativa E3a de 190/190 e E3b de 170/185 [nao verificado].

## 1. Mapa da gaveta

A entrada atual já serve às duas telas. Falta ligá-la ao veredito e ao escritor.

| Componente | Situação atual |
|---|---|
| Abertura, lista e busca | Escopo de pessoas visíveis, permissão `ver_folha`. `app/folha/views_rescisao.py:26-47` |
| Posição individual | Empresa e estado do desligamento carregados. `app/folha/views_rescisao.py:49-57` |
| Lista | 20 pessoas por página, mais sentinela. `app/folha/services/rescisao.py:35-51` |
| Espelho, faltas, férias, banco | Leitura existente conservada. `app/folha/services/rescisao.py:91-139` |
| Histórico | Emissões de PDF, com escopo individual. `app/folha/services/rescisao.py:54-70` |
| Prévia TXT | Acrescentar bloco próprio à posição existente. `app/templates/folha/_rescisao_posicao.html:1-21` |

### O que cada resposta mostra

Nos caminhos abaixo, `V` significa `app/folha/services/rescisao_veredito.py` e `M` significa `app/folha/services/rescisao_txt.py`.

| Estado | Conteúdo da gaveta | Autoridade |
|---|---|---|
| Parcial | “Parcial, até dd/mm”, motivo, linhas disponíveis e exclusões | `momento`, `motivos`, `montagem.data_final`, `montagem.linhas`. V:42-53,208-219 |
| Agendada ou somente data registrada | Estado cadastral, prévia parcial, indisponibilidade dos dias sem decisão quando aplicável | `app/colaboradores/services/desligamento.py:104-121`, M:70-71 |
| Nenhum dia encerrado | Mensagem explícita | `montagem.recusas`, M:87-89 |
| Final | Linhas traduzidas e Gerar TXT quando autorizado | `momento`, `pode_gerar`, V:209-219 |
| Já gerada | Arquivo, data, autor, conteúdo guardado e download | `rescisao_vigente`, `historico`, V:133-146,195-202 |
| Não gera | Motivos e diagnósticos disponíveis | `motivos`, `montagem.recusas`, V:127-132,176-192,217 |
| Confirmação | Mensal identificado ou incerteza, confirmação e motivo escrito | `exige_confirmacao`, `mensais`, `transferencia_empresa`, V:173-186 |
| Corrigir | Cópia anterior, prévia nova, motivo e aviso de retirada do lançamento anterior na Domínio | V:195-219, `app/folha/services/rescisao_emissao.py:79-95` |
| Outra saída na competência | Data anterior, arquivo guardado e intervalo a acertar | `rescisao_vigente`, `dias_a_acertar`, V:143-145,195-201 |
| Nada a pagar | “Não há evento a lançar”, sem geração | `sem_evento_a_lancar`, M:123-124 |
| Competência anterior | Encaminhamento ao mensal ou identificação do mensal vigente | `destino`, `mensais`, V:139-142,192-194 |
| Reativada | Aviso de rescisão anterior existente, mesmo sem data atual de saída | `historico`, V:127-136 |

A prévia mostra também `he_de_fora`, `dias_sem_decisao`, `avisos` e diagnósticos com data. O informativo da saída sem célula já chega pela leitura existente. `app/folha/services/rescisao_txt.py:101-110`, `app/folha/export.py:1409-1422,1480-1490`.

### Achados que precisam entrar no pedido

1. **Confirmação altera a fotografia.** O veredito sem confirmação ou motivo difere do veredito autorizado. Um formulário que simplesmente acrescentasse esses campos no clique final receberia `previa_mudou`. `app/folha/services/rescisao_veredito.py:72-98,184-185,205-219`, `app/folha/services/rescisao_emissao.py:51-70`.

2. **O download TXT ainda não tem rota.** A rota rescisória existente entrega PDF. A mensal consulta outra entidade. `app/folha/urls.py:13-19,28-29`, `app/folha/views_rescisao.py:105-111`, `app/folha/views.py:665-680`.

3. **O episódio efetivo continua indistinguível em determinados casos.** A unicidade atual é pessoa/competência e há fallback para outra data nessa competência. A correção de data é expressamente testada, mas dois desligamentos efetivos distintos após reativação não têm discriminador. A ocorrência em produção está [nao verificado]. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:143-146`, `app/folha/tests/test_rescisao_emissao.py:84-94`.

4. A remissão específica ao corte da rescisão continua faltando ao lado do DINHEIRO item 3. É pendência do fechamento da fatia, pela porta própria da sessão. `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, `app/docs/CORTES.md:2216`.

## 2. Tradução da linha

O menor encaixe é acrescentar `*, pessoa=None` a `traduzir_texto`. Quando fornecida, preencher o nome com `pessoa.nome`, dispensando a consulta de matrícula. Preservar o caminho padrão do PDF. `app/folha/pdf_export.py:63-69,144-153`.

- Prévia nova: `conteudo_do_txt(montagem['linhas'])`, empresa da pessoa e pessoa já carregada. `app/folha/export.py:557-570`, `app/folha/services/rescisao_txt.py:115-127`.
- Já gerada: linhas do conteúdo guardado pelos `indices_linhas`, empresa usada na participação e pessoa do cadastro. `app/folha/models.py:261-283`.
- Exibir rubricas, quantidades, datas e diagnósticos do tradutor. Conservar registros 11 posicionais e linhas sem interpretação. `app/folha/pdf_export.py:111-142,159-169`.

## 3. Fotografia e POST

O precedente exato é `signing.dumps`/`signing.loads` do Resolver, com sal próprio e conferência do alvo. `app/chamados/views_resolver.py:124-137`.

Proposta de envelope:

```python
[ator_id, colaborador_id, opcoes, fotografia_rescisao(veredito)]
```

Assinar com `salt='folha.rescisao.previa'`, verificar assinatura, ator, pessoa e opções. A rota fornece seu próprio `agora` e delega ao escritor. `app/folha/services/rescisao_veredito.py:72-105`, `app/folha/services/rescisao_emissao.py:35-70`.

Para confirmação ou correção, usar um passo de preparação sem gravação. Recebe motivo e confirmação, apresenta a prévia produzida com essas opções e assina o conjunto. O clique Gerar TXT transmite o envelope daquela prévia. `app/folha/services/rescisao_veredito.py:108-116,184-219`.

| Resposta do escritor | Tratamento |
|---|---|
| `previa_mudou` | Renderizar foto/veredito devolvidos na própria gaveta, com “A prévia mudou. Confira novamente antes de gerar.” |
| `recusa` | Exibir os motivos devolvidos |
| `emissao` / `copia` | Exibir arquivo guardado e link de download |
| `PermissionDenied` | Recusar acesso, sem conteúdo da pessoa |

Autoridade dessas respostas: `app/folha/services/rescisao_emissao.py:35-101`. O precedente de comparação transacional está em `app/ponto/services/autorizacao_he_periodo.py:330-357`.

## 4. HE na própria gaveta

O leitor já entrega uma entrada por dia, com minutos e motivo. A autorização posterior ainda sem lavratura também já aparece. `app/folha/services/rescisao_txt.py:22-43`.

A rota Folha deve conferir, antes da decisão:

- Pessoa visível, efetivamente desligada e abrangida pela data inicial da empresa. `app/colaboradores/mixins.py:231-259`, `app/folha/services/rescisao_veredito.py:117-132`.
- Dia dentro do recorte encerrado, com pendência relida e minutos iguais aos exibidos. `app/folha/services/rescisao_txt.py:50-82,106-107`.
- Acima do limite pela função existente e competência fora da guarda. `app/ponto/portas/he.py:297-314`, `app/ponto/services/fechamento.py:39-53,2010-2017`.
- `ver_folha` e `autorizar_he` conferidos separadamente. `tem_acao` com duas ações responde OU. `app/colaboradores/mixins.py:315-340`.

A porta HE aceita os minutos fornecidos e não os mede novamente. A validação pelo leitor relido é indispensável. `app/ponto/portas/he.py:178-229`.

Reaproveitar `veredito_rescisao_travado` no ato HE, com callback de acesso e modo de correção para obter a montagem inclusive quando já existe arquivo. A trava da pessoa é reentrante. `app/folha/services/rescisao_veredito.py:203-219,226-247`, `app/chamados/models.py:3246-3263`.

Após `decidir_he`, concluir a transação e refazer a prévia. A porta já agenda o recálculo. Enquanto não houver lavratura correspondente, a HE continua entre as exclusões, com o motivo existente. `app/ponto/portas/he.py:230-251`, `app/folha/services/rescisao_txt.py:32-41`.

## 5. Marca na lista

A leitura pertence a `rescisao.lista`, aplicada aos IDs efetivamente paginados. `app/folha/services/rescisao.py:35-51`.

| Consulta | Conteúdo |
|---|---|
| 1, existente | Página de desligados |
| 2 | Participações vigentes dessas pessoas, exclusões e `arquivo.gerado_em` |
| 3 | Decisões HE vigentes, autorizadas, dos pares pessoa/dia pertinentes |

Cruzar em memória por pessoa e dia, verificando autorização posterior à emissão e dia presente nas exclusões guardadas. O template recebe `precisa_correcao`. `app/folha/models.py:261-289`, `app/ponto/models.py:1301-1320,1342-1369`.

Teto proposto: duas consultas quando não há participações pertinentes, três quando há. Histórico conserva uma. O custo efetivo está [nao verificado]. A guarda atual exige exatamente uma por lista e histórico, em 10 e 200 pessoas. `app/folha/tests/test_rescisao.py:841-879`.

## 6. Nome, cascas e download

Alterar somente `gaveta('Rescisão', 'folha:rescisao_drawer')` para `gaveta('Gerar rescisão', ...)`. A função usa o mesmo texto no rótulo e título. `app/folha/views_gestao.py:127-132`.

O clique de navegador correto está em `app/folha/tests/test_smoke_gestao_folha.py:243`. Os cliques em :548-554 são da pílula Rescisão, conservada. A tela antiga mantém seu atalho. `app/templates/folha/index.html:14-16`.

As duas cascas incluem o drawer genérico, que limita a largura e processa HTMX. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:4-40`.

Usar formulários com CSRF, `hx-post`, alvo `#rescisao-conteudo`, desabilitação do submit durante a requisição e resultado na própria gaveta. Download por GET normal. O JavaScript mensal existente intercepta exclusivamente seu próprio formulário. `app/templates/folha/gestao.html:78-127`.

A extensão mínima da rota de arquivo rescisório é um caminho TXT explicitamente tipado, com PK da participação, reutilizando `ver_folha` e o filtro por pessoas visíveis da view atual. Conteúdo e nome vêm do registro guardado. `app/folha/views_rescisao.py:105-111`, `app/folha/models.py:261-289`.

Duplo clique e resposta perdida devem repetir o mesmo envelope. A garantia de cópia está no escritor, inclusive após mudança para `ja_gerada`. `app/folha/services/rescisao_emissao.py:51-77`, `app/folha/services/rescisao_veredito.py:147-159`.

---

## 7. Pedido pronto — E3a

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1f, E3a — prévia, emissão, correção e cópia.

APETITE: até 200 linhas de produto e 200 de teste, somente inclusões. Estimativa 190/190 [nao verificado]. [nao verificado]

BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).

x_1 contrato aprovado; x_2 emenda da prévia; x_3 decisões da sessão; x_4 entrega E2b; x_5 seção “O que fica para B1f”.

CASO-DE-ORIGEM: desligado elegível fora do mensal vigente → prévia final → Gerar TXT → arquivo guardado → mesma cópia ao repetir → correção motivada integral, com anterior preservado. `app/folha/tests/test_rescisao_emissao.py:54-94`.

ARQUIVOS:

- `app/folha/views_rescisao.py:49-57,105-111`.
- `app/folha/urls.py:13-19`.
- `app/folha/pdf_export.py:69-169`.
- `app/templates/folha/_rescisao_posicao.html:1-101`.
- `app/templates/folha/_rescisao_previa.html` (novo, proposto).
- `app/folha/views_gestao.py:127-132`.
- `app/folha/tests/test_rescisao_gaveta_txt.py` (novo, proposto).
- `app/folha/tests/test_smoke_gestao_folha.py:243`.

leitores:

- Veredito e fotografia — `app/folha/services/rescisao_veredito.py:56-219`.
- Montagem única — `app/folha/services/rescisao_txt.py:46-127`.
- Tradutor e serialização — `app/folha/pdf_export.py:69-169`, `app/folha/export.py:557-584`.
- Arquivo e participação — `app/folha/models.py:261-289`.
- Escopo e permissões — `app/colaboradores/mixins.py:231-259,315-340`.

escritores:

- Único escritor do TXT individual — `app/folha/services/rescisao_emissao.py:35-101`.
- Travas chamadas pelo escritor — `app/folha/services/rescisao_veredito.py:226-247`.

decisoes:

- E3a-1. Abrir prévia pelo veredito, mantendo espelho e PDF existentes. Apresentar os estados, razões, exclusões e competência anterior pelos campos mapeados. `app/folha/views_rescisao.py:53-57`, `app/folha/services/rescisao_veredito.py:120-219`.
- E3a-2. Traduzir a pessoa pronta, com empresa correspondente. Preservar assinatura compatível e comportamento do PDF atual. `app/folha/pdf_export.py:69-153`.
- E3a-3. Ler já gerada pelo acervo, incluindo nome, autor, data, linhas, exclusões e substituição. Exibir acervo também após reativação. `app/folha/models.py:261-289`, `app/folha/services/rescisao_veredito.py:127-136`.
- E3a-4. Preparar confirmação/correção em leitura, mostrando cópia anterior e prévia nova lado a lado, responsivas. Exigir opções reais para assinar a fotografia emitível. Avisar sobre retirada do lançamento anterior na Domínio. `app/folha/services/rescisao_veredito.py:184-219`, `app/folha/services/rescisao_emissao.py:51-95`.
- E3a-5. Envelope assinado, vinculado a ator, pessoa, opções e foto integral. POST de geração exige edição e delega ao escritor, com relógio da borda. `app/chamados/views_resolver.py:124-137`, `app/folha/services/rescisao_emissao.py:35-70`.
- E3a-6. Tratar `recusa`, `previa_mudou`, `emissao` e `copia` na própria gaveta. Reassinar a foto devolvida. Se a mudança atingir condição que exige confirmação, colher nova confirmação. `app/folha/services/rescisao_emissao.py:61-101`.
- E3a-7. Download TXT pela extensão tipada da view de arquivo rescisória, com escopo individual relido. Entregar literal guardado e nome original. Rota PDF preservada. `app/folha/views_rescisao.py:105-111`, `app/folha/models.py:261-289`.
- E3a-8. Renomear atalho/título no literal único. Manter pílula, História e tela antiga. `app/folha/views_gestao.py:127-132`, `app/folha/tests/test_smoke_gestao_folha.py:243,548-554`.
- E3a-9. Exibir outra saída e dias a acertar segundo a autoridade existente. Registrar a lacuna de identidade do episódio e exigir sua conferência na certificação da fatia. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:143-146,195-206`.

RED:

Os trechos a seguir são âncoras propostas para os mutantes do código novo [nao verificado].

| Resposta pela regra | Defeito a plantar |
|---|---|
| Parcial no dia da saída, agendamento e turno vivo: sem gerar; final em folga ou dia sem célula/batida: pode gerar. `app/folha/services/rescisao_veredito.py:42-53,208-219` | `if veredito['pode_gerar']` → `if veredito['montagem']` |
| Prévia e TXT têm as mesmas linhas; rubrica e pessoa corretas mesmo com código duplicado. `app/folha/pdf_export.py:144-153` | Retirar `pessoa=colaborador` da chamada |
| Arquivo já gerado continua igual após mudança cadastral ou de lavratura. `app/folha/models.py:261-283` | `arquivo.conteudo` → `conteudo_do_txt(montagem['linhas'])` |
| Mensal vigente, legado, paga fora, corte inicial e vazio mostram motivos; anterior segue mensal. `app/folha/services/rescisao_veredito.py:127-219` | `veredito['motivos']` → `[]` |
| Confirmação e motivo são exigidos; prévia preparada gera sem falsa mudança. `app/folha/services/rescisao_emissao.py:51-70` | Assinar foto anterior à preparação |
| Token adulterado, outra pessoa, ator ou modo são recusados. `app/chamados/views_resolver.py:124-137` | Retirar `pessoa_id != colaborador_id` da validação |
| Mudança só nas exclusões ou situação retorna prévia nova e zero emissão. `app/folha/tests/test_rescisao_emissao.py:104-111` | Ignorar `status == 'previa_mudou'` e exibir sucesso |
| Clique repetido entrega mesmo PK e bytes. `app/folha/services/rescisao_emissao.py:72-77` | Substituir o envelope apresentado por uma prévia relida no POST |
| Conta sem edição não gera; download alheio recusa. `app/folha/views_rescisao.py:105-111`, `app/folha/services/rescisao_emissao.py:43-49` | Remover escopo individual do queryset de download |
| Abrir ou preparar prévia grava zero. `app/folha/tests/test_rescisao_veredito.py:315-320` | Chamar `emitir_rescisao` na preparação |

GUARDA: provas do escritor, veredito, fotografia, montagem única, PDF do TXT, bytes mensais, escopo individual e Histórico. `app/folha/tests/test_rescisao_emissao.py:46-197`, `app/folha/tests/test_rescisao_previa.py:42-160`, `app/folha/tests/test_lista_do_mensal.py:240-271`.

perguntas de lei: 0

PROIBIDO: motor_calculo_v2, escala/, conta ou alteração em ponto/, competência exportada, mudar linha ou byte do mensal, segunda montagem, conta na tela ou template, segunda porta de emissão, identificar pessoa pelo código Domínio, alterar regra de vigência, várias pessoas, py_compile, criar __pycache__, except que engula erro, afrouxar ou pular teste, relógio solto, import novo dentro de função, rodar suíte ou migrate, commit. [nao verificado]

ENTREGA: decisões com arquivo:linha e RED pela regra, mutantes literais, inclusões separadas, consultas antes/depois, pendências [nao verificado]. Manter E3a e E3b no mesmo pouso. Certificação do escritor e remissão DINHEIRO pela sessão antes de fechar a fatia. `app/docs/CORTES.md:2216`, `app/folha/tests/test_rescisao_emissao.py:104-197`.

---

## 8. Pedido pronto — E3b

PAPEL: construir

OBRA: TXT-RESCISAO-DOMINIO, fatia 1, lote B1f, E3b — decidir HE, marca de correção e navegador.

APETITE: até 200 linhas de produto e 200 de teste, somente inclusões. Estimativa 170/185 [nao verificado]. [nao verificado]

BASE: @H@ (E3a aceito). COPIA: @W@ (HEAD = BASE, limpa).

x_1 contrato; x_2 P-12; x_3 aval GAVETA-E-RESCISAO-2712-0700; x_4 escritor; entrega E3a.

CASO-DE-ORIGEM: HE de 30 minutos excluída → decisão individual na gaveta → lavratura pela porta existente → prévia refeita → correção integral ou primeira emissão. `app/folha/tests/test_rescisao_emissao.py:71-83`.

ARQUIVOS:

- `app/folha/views_rescisao.py:49-57`.
- `app/folha/urls.py:13-19`.
- `app/folha/services/rescisao.py:19-51`.
- `app/templates/folha/_rescisao_previa.html` (E3a).
- `app/templates/folha/_rescisao_lista.html:7-13`.
- `app/templates/folha/_rescisao_busca.html:1-4`.
- `app/folha/tests/test_rescisao_gaveta_he.py` (novo, proposto).
- `app/folha/tests/test_rescisao.py:841-879`.
- `app/folha/tests/test_smoke_gestao_folha.py:1186-1197`.

leitores:

- Exclusões por dia — `app/folha/services/rescisao_txt.py:22-43`.
- Espelho e predicado de limite — `app/folha/porta_export.py:157-220`, `app/ponto/portas/he.py:297-314`.
- Intervalo/travas — `app/folha/services/rescisao_veredito.py:226-247`.
- Competência protegida — `app/ponto/services/fechamento.py:39-53,2010-2017`.
- Decisões vigentes e acervo — `app/ponto/models.py:1301-1369`, `app/folha/models.py:261-289`.

escritores:

- `decidir_he` — `app/ponto/portas/he.py:177-251`.
- Recálculo acionado pela porta — `app/ponto/services/fechamento.py:2318-2430`.
- Emissão/correção conservada — `app/folha/services/rescisao_emissao.py:35-101`.

decisoes:

- E3b-1. Exibir dias, minutos, motivo e decisão diária. Controle HE somente para pendência decidível e conta autorizada. Na já gerada, decisões novas aparecem na prévia de correção. `app/folha/services/rescisao_txt.py:22-43`, `app/folha/services/rescisao_veredito.py:195-219`.
- E3b-2. POST com CSRF, acesso de folha e autorização HE. Sob travas existentes, reler pessoa, empresa, situação, data inicial, recorte, competência protegida e pendência. Exigir igualdade dos minutos e limite estrito. `app/folha/services/rescisao_veredito.py:226-247`, `app/ponto/portas/he.py:178-229,297-314`.
- E3b-3. Chamar somente `decidir_he`, com ator e motivo. Repetição sem pendência devolve prévia atual sem novo ato. Tratar recusa específica da porta. Refazer prévia depois da transação, mantendo aviso de autorização ainda sem lavratura. `app/ponto/portas/he.py:193-251`, `app/folha/services/rescisao_txt.py:32-41`.
- E3b-4. Marcar necessidade de correção com leitura de participações e decisões em lote. Cruzar pessoa, dia excluído e autorização posterior à emissão vigente. Não carregar conteúdo dos arquivos na lista. `app/folha/services/rescisao.py:35-51`, `app/folha/models.py:261-289`, `a

[truncado em 20000 de 25984 caracteres]

## 28/12 00:46 · sessao 28a69bfb8323 · - · - · origem=Ronald (tmux)

**HE e marca de correção — achados para E3b.**

- A montagem já fornece os minutos por dia, exclui pontas duplicadas e distingue autorização sem lavratura. A gaveta pode exibir diretamente `montagem.he_de_fora`. `app/folha/services/rescisao_txt.py:22-41,106-107`.
- Para decidir HE, reutilizar `veredito_rescisao_travado` em modo correção, dentro de `atomic`. Conferir pessoa visível, desligamento efetivo, data de início, recorte encerrado, competência fora da guarda, minutos relidos e limite. O modo correção permite obter a montagem inclusive quando existe arquivo anterior. `app/folha/services/rescisao_veredito.py:194-219,226-247`.
- A porta `decidir_he` confere autorização, motivo, estado, minutos positivos, trava e idempotência. A igualdade dos minutos com o espelho e o limite são responsabilidades da rota da Folha. `app/ponto/portas/he.py:178-251,297-314`.
- A reativação utiliza a mesma trava da pessoa, permitindo recusar após releitura caso ela tenha vencido a corrida. `app/colaboradores/services/colaborador.py:72-83,184-202`.
- A lista deve marcar pessoa com participação vigente, dia excluído no arquivo e autorização vigente posterior à emissão. Carregar participantes e decisões em lote, acrescentando até duas consultas por página. `app/folha/models.py:261-289`, `app/ponto/models.py:1315-1320,1342-1369`, `app/folha/services/rescisao.py:35-51`.
- Atualizar expressamente a guarda de consultas que hoje exige uma por lista e histórico, provando custo constante com 10 e 200 pessoas e preservando uma consulta no histórico. `app/folha/tests/test_rescisao.py:841-879`.

Apetite sugerido para E3b — até 175 linhas de produto e 190 de teste [nao verificado]. Nenhuma pergunta ao Ronald. As decisões de HE foram respondidas em x_3 e são compatíveis com `app/docs/LEIS.md:60,65,115,117,138,140` e `app/docs/CORTES.md:723`.

## 28/12 00:45 · sessao 983a41642c50 · - · - · origem=Ronald (tmux)

**Dois lotes recomendados**, E3a prévia, geração, correção, download e nome; E3b decisões HE, indicador de correção e provas de navegador. Estimativas 190/190 e 170/185 linhas de produto/teste [nao verificado]. [nao verificado]

Achados que condicionam E3a:

- Foto e consentimento são interdependentes. Preparar a prévia com as mesmas opções do clique, incluindo confirmação/motivo, pois o escritor compara fotografia antes de verificar autorização de geração. `app/folha/services/rescisao_veredito.py:72-98,178-206`, `app/folha/services/rescisao_emissao.py:51-70`.
- Download TXT rescisório ainda não tem rota. A rota mensal consulta outro modelo. A rescisão precisa GET explícito, escopo individual e conteúdo guardado, seguindo o controle do PDF atual. `app/folha/urls.py:13-28`, `app/folha/views.py:665-680`, `app/folha/views_rescisao.py:105-111`.
- O cadastro fornece diretamente a pessoa ao tradutor por argumento opcional, preservando a chamada e procura por matrícula atuais para o PDF mensal. `app/folha/pdf_export.py:63-69,145-150`, `app/folha/tests/test_lista_do_mensal.py:305-310`.
- O nome muda em um único literal compartilhado pelo atalho e título. O smoke que efetivamente clica no atalho está em `app/folha/tests/test_smoke_gestao_folha.py:243`. A pílula Rescisão continua com o mesmo nome. `app/folha/views_gestao.py:127-132`, `app/folha/tests/test_smoke_gestao_folha.py:548-554`.
- A outra saída na mesma competência expõe o arquivo anterior, dias a acertar e correção motivada da competência inteira. Os testes da cópia definem esse comportamento. `app/folha/tests/test_rescisao_veredito.py:161-178`, `app/folha/tests/test_rescisao_emissao.py:84-94`.
- Ambas as cascas incluem o drawer genérico com processamento HTMX. O formulário mensal interceptado por JavaScript é específico para `folha:gerar_txt`. A rescisão deve usar fragmento HTMX, resposta na gaveta e GET autenticado para baixar. `app/templates/base.html:416`, `app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:13-40`, `app/templates/folha/gestao.html:78-111`.

Mapa detalhado e testes vizinhos enviados ao pai. Nenhuma gravação ou execução de teste efetuada. [nao verificado]

## 28/12 00:45 · sessao ecc507610c33 · - · - · origem=Ronald (tmux)

- **Fotografia:** `signing.dumps([ator_id, colaborador_id, anterior, correcao, foto], salt='folha.rescisao.previa', compress=True)` é o encaixe proposto. Conferir assinatura, ator e alvo antes de chamar o escritor. Usar `fotografia_rescisao` sem transformação; relógio da borda, permissões relidas pelo escritor. `app/chamados/views_resolver.py:124-137`, `app/folha/services/rescisao_veredito.py:59-105`, `app/folha/services/rescisao_emissao.py:35-77`.
- **Confirmação:** o veredito sem motivo/confirmado gera fotografia diferente da emitível. A tela precisa de prévia condicional pelo veredito com opções satisfeitas, mantendo confirmação e motivo reais obrigatórios no POST, ou etapa explícita de prévia da decisão. `app/folha/services/rescisao_veredito.py:184-185,205-220`, `app/folha/services/rescisao_emissao.py:61`.
- **Retorno:** `previa_mudou` e `recusa` devolvem veredito/foto; renderizar diretamente na posição, com aviso e novo envelope. `emissao` e `copia` devolvem o arquivo e participante guardados; link GET separado. O escritor3 reconhece repetição mesmo após a primeira resposta perdida. `app/folha/services/rescisao_emissao.py:61-101`, `app/folha/services/rescisao_veredito.py:147-159`.
- **Download:** inexiste rota TXT rescisória. A atual `rescisao_arquivo` serve PDF; `baixar_exportacao` consulta apenas o mensal e verifica `ver_folha`, sem escopo individual. Criar rota irmã ou extensão explicitamente tipada da rescisória, reutilizando autorização por pessoa visível e `ver_folha`, lendo conteúdo e nome guardados. `app/folha/urls.py:13-19,28-29`, `app/folha/views_rescisao.py:105-111`, `app/folha/views.py:665-680`, `app/folha/models.py:261-289`.
- **RED:** alterar token, trocar pessoa/ator/modo, retirar permissão, recusar parcial e vazio, validar confirmação e motivo, preservar mesma cópia em replay, retornar nova prévia quando só exclusões mudam, bloquear download alheio e provar bytes. `app/folha/tests/test_rescisao_emissao.py:46-111`, `app/folha/tests/test_rescisao_previa.py:44-87`.
- **Guardas vizinhas:** testes do PDF e permissões `app/folha/tests/test_rescisao.py:803-837`; orçamento lista/histórico `:841-879`; smoke antigo por ID `app/core/tests/test_smoke_clique_rescisao.py:35-46,112-145`; histórico mensal `app/folha/tests/test_gestao_folha.py:311-313`.
- **Pendências verificadas:** remissão específica ao corte ainda ausente em `.claude/skills/dinheiro-e-exportacao/SKILL.md:46-50`, exigida por `app/docs/CORTES.md:2216`. Vigência rescisória usa pessoa/competência, sem discriminador do desligamento efetivo. `app/folha/models.py:285-290`, `app/folha/services/rescisao_veredito.py:133-146`. A correção de outra data na mesma competência está expressamente coberta por `app/folha/tests/test_rescisao_emissao.py:84-94`; a tela deve delegar essa decisão à autoridade.
- **Perguntas ao Ronald:** nenhuma necessária para assinatura, autorização e cópia. A escolha é técnica, resolvida por `app/docs/LEIS.md:60,65,109,115,117,763-764`, `CLAUDE.md:197-207`. Execução e produção [nao verificado].

## 28/12 00:42 · sessao d010f4428dae · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: verde | casos aqui 12 | casos etapa 3 0 | codigo 550 linhas | teste 650 linhas | proximo: construtor da bancada em vaga livre | onde: x_1_aval.txt:7 [nao verificado]

## A. Os 12 casos

Contrato de desenho novo. Os tamanhos são tetos propostos. A implementação e a execução das provas estão [nao verificado].

| Caso | Sequência na bancada | Resposta certa e conferência do teste | [nao verificado]
|---|---|---|
| 01 — Verde na chegada | O orquestrador começa a leitura; o trabalho termina verde durante a recuperação. | Reconhecer o fechamento e abrir o sucessor uma vez. Conferir ausência de divergência. `x_3`, `bin/acorda.py:547-559` |
| 02 — Confirmação tardia | Sucessor abre e termina antes de o orquestrador confirmar o lançamento. | Reconhecer a abertura já gravada. Conferir um lançamento e resultado preservado. `x_3`, `bin/acorda.py:582-589` |
| 03 — Obra estragada | A recebe registro inválido; B tem vermelho; C tem verde autorizado. | Avisar A e B, despachar C. Conferir os três destinos. `x_3`, `bin/rc_sem_colher.py:997-1026` |
| 04 — Colheita posterior | Verde sem sucessor; posteriormente surge autorização sobre aquele resultado. | Aceitar a autorização e consumir o verde uma vez. Colheita equivale à publicação da autorização pelo teste. `x_3`, `bin/colher_rc.py:106-113` |
| 05 — Pausa entre lançamento e abertura | Reserva lançada; pausa gravada antes do primeiro sinal do trabalho. | Recusa 71, zero aberturas e reserva encerrada. Conferir também trabalho retardado. `x_3`, `bin/acorda.py:433-449` |
| 06 — Lançador recusado | A criação do processo devolve erro efetivo. | Encerrar a reserva com motivo e aviso. Conferir destino finito e zero aberturas. `x_3`, `bin/acorda.py:529-545` |
| 07 — Vaga antes da hora | Orquestrador morre enquanto trabalho independente continua vivo; outra autorização aguarda. | Conservar a vaga até o destino final. Conferir exclusividade e liberação posterior. `x_3`, `bin/tentativa.py:154-168` |
| 08 — Sem resposta | Processo criado, nenhum sinal de abertura; orquestrador religa. | Vencer a reserva no prazo, avisar e impedir abertura tardia. `x_4`, `bin/acorda.py:434-442,558-591` |
| 09 — Vaga presa | Trabalho abriu; registro inválido, resultado contraditório ou término inconclusivo. | Nos três subcasos, escrever destino finito e liberar vaga. Conferir que outra obra abre. `x_4`, `bin/acorda.py:444-451` |
| 10 — Verde ressuscitado | Verde consumido; tentativa posterior estraga o registro da mesma obra; diagnóstico reconhecido. | Avisar o estrago e manter o consumo histórico. Conferir que o verde usado jamais reaparece. `x_4`, `bin/rc_sem_colher.py:482-491,628-638` |
| 11 — Nova autorização | Primeira autorização recusada; segunda autorização para o mesmo passo. | A segunda abre uma vez; a primeira conserva a recusa. `x_4`, `bin/acorda.py:536-542,579-581` |
| 12 — Vermelho encoberto | Vermelho seguido de resultado mais novo na mesma obra; reconhecimento do mais novo. | O vermelho anterior continua avisando com sua evidência. `x_4`, `bin/rc_sem_colher.py:276-278,628-638` |

**Equivalentes:** colheita = publicação/reconhecimento pelo teste; vaga Codex = uma vaga exclusiva no SQLite; unidade systemd = subprocesso Python de mentira, independente do orquestrador, com abertura e resultado gravados por ele próprio. [nao verificado]

**Conta contratada: 12 casos aqui, 0 casos adiados.** A equivalência cobre os defeitos de recuperação. O comportamento das portas reais permanece matéria da etapa 3. `x_1_aval.txt:5-7,9`

## B. O estado

SQLite próprio, `BEGIN IMMEDIATE`, `foreign_keys=ON`, `synchronous=FULL`. Uma transação por alteração lógica. Datas de vencimento pelo relógio monotônico, válidas durante a rodada e suas religadas. Desenho proposto conforme `x_1_aval.txt:5-7`.

| Tabela | Conteúdo e restrições |
|---|---|
| `controle` | Linha única, pausa e geração. |
| `resultados` | ID único, obra, origem, código, evidência e conteúdo validável. |
| `autorizacoes` | ID imutável, obra, passo, resultado de entrada, geração, estado, prazo e destino. |
| `lancamentos` | Autorização como chave primária, token único, confirmação opcional. |
| `aberturas` | Autorização como chave primária, token do lançamento, instante da abertura. |
| `consumos` | Resultado como chave primária e autorização única. |
| `avisos` | Chave única por fato, obra, motivo, código, evidência e reconhecimento opcional. |

Índices únicos parciais garantem exclusividade do resultado reservado, do passo ativo e da vaga única enquanto a autorização estiver em `RESERVADA`, `INTENTO` ou `ABERTA`.

`lancamentos`, `aberturas` e `consumos` conservam suas chaves históricas. Restrições e gatilhos impedem apagar ou substituir essas chaves, reabrir estado final e alterar identidade.

| De | Para | Quem grava | Gravação única |
|---|---|---|---|
| — | NOVA | Teste | Publicação da autorização. | [nao verificado]
| NOVA | RESERVADA | Orquestrador | Validação do verde, geração, vaga e prazo. | [nao verificado]
| NOVA | FINAL | Orquestrador | Entrada inválida, destino `RECUSADA`, aviso. |
| RESERVADA | INTENTO | Orquestrador | Inserção única do lançamento e token. |
| RESERVADA | FINAL | Orquestrador | Recusa, pausa ou vencimento, com destino e aviso. |
| INTENTO | INTENTO | Orquestrador | Confirmação do processo criado, sem mudar prazo. |
| INTENTO | ABERTA | Trabalho | Inserção de abertura e consumo, na mesma transação. |
| INTENTO | FINAL | Orquestrador | Recusa, erro de lançamento ou abertura incerta vencida, com aviso. |
| ABERTA | ABERTA | Orquestrador | Confirmação tardia, sem retroceder estado. |
| ABERTA | FINAL | Trabalho | Resultado e destino `VERDE`, `VERMELHO` ou `TETO`; aviso quando devido. | [nao verificado]
| ABERTA | FINAL | Orquestrador | Ausência de fechamento no prazo, destino `SEM_FIM` e aviso. |
| FINAL | FINAL | Orquestrador | Somente confirmação tardia do lançamento; destino imutável. |

A pausa grava geração nova e recusa 71 de todas as reservas ainda sem abertura, atomicamente. Trabalho já aberto pode terminar. Autorizações novas aguardam enquanto pausado.

A abertura exige inserção em `aberturas`, protegida pela chave primária. O consumo exige inserção em `consumos`, protegida pela chave primária do resultado. O trabalho somente começa após ambas serem confirmadas. Uma recusa anterior à abertura libera o verde para autorização nova. [nao verificado]

Assim, mesmo dois concorrentes tentando inserir a mesma abertura encontram a restrição do banco. O desenho das restrições ainda precisa ser provado. `x_1_aval.txt:7`

## C. A queda no lançamento

Ordem contratada (`x_1_aval.txt:6-7`):

1. Gravar a reserva e seu vencimento.
2. Gravar o intento irreversível de lançamento, com token único.
3. Somente o vencedor dessa inserção chama `subprocess.Popen`.
4. Confirmar a criação do processo, caso a resposta chegue.
5. Ao nascer, o trabalho abre sua própria conexão SQLite e, numa transação, valida token, estado, pausa, geração e prazo; insere abertura e consumo.
6. Somente depois desse commit começa o trabalho de mentira. Seu fechamento também é atômico. [nao verificado]

Os passos 4 e 5 podem ocorrer em qualquer ordem.

| Momento da queda | Ao religar |
|---|---|
| Antes da gravação do intento | A reserva pode prosseguir dentro do prazo. |
| Depois do intento, antes do lançamento | Aguardar o prazo; encerrar como `ABERTURA_INCERTA` com aviso. |
| Depois do lançamento, antes do primeiro sinal | Aguardar abertura ou vencimento. Trabalho atrasado encontra a reserva finalizada e sai. |
| Depois do primeiro sinal | Reconhecer a abertura existente. Aguardar fechamento ou escrever `SEM_FIM`. |

**Limite inevitável:** a queda após gravar o intento e antes de chamar o processo é indistinguível da queda imediatamente posterior à chamada sem resposta. Vence o máximo de uma abertura. A reserva termina com aviso explícito e permite autorização nova quando nenhum consumo ocorreu. O orquestrador jamais relança o mesmo intento. `x_1_aval.txt:7`

## D. Prazos e orçamento

| Prazo | Segundos | Motivo |
|---|---:|---|
| Banco ocupado | 1 | Aguardar contenção breve, depois sair com erro próprio. |
| Reserva | 3 | Prazo absoluto desde a reserva, incluindo criação, abertura e fechamento. |
| Trabalho de mentira | 1 | Limite de execução, com interrupção efetiva e margem para recuperação. |

O prazo da reserva nunca é renovado. Trabalho que excede o prazo recebe destino mesmo que o orquestrador tenha precisado ser religado. O processo atrasado perde a possibilidade de abrir. Valores propostos antes do código, conforme `x_1_aval.txt:6`.

Orçamento máximo de uma rodada, com quatro filas locais de testes em raízes independentes: [nao verificado]

| Lote | Conta | Segundos |
|---|---|---:|
| Até 300 pontos de queda | 300 × 6 ÷ 4 | 450 |
| Até 20 cenários e controles de descoberta | 20 × 6 ÷ 4 | 30 |
| Até 12 ensaios adicionais | 12 × 6 ÷ 4 | 18 |
| 10 defeitos plantados | 10 × 6 ÷ 4, arredondado | 15 |
| Margem de preparação e encerramento | | 60 |
| Total | | **573** |

Prazo global de 600 segundos. Ultrapassar quantidade ou duração faz a rodada reprovar, sem omitir pontos. Desempenho efetivo em quatro núcleos com carga [nao verificado]. `x_1_aval.txt:8`

## E. A máquina que procura a queda

- Um único caminho de transação e um único caminho de lançamento, ambos instrumentados. Enumerar automaticamente antes do commit, depois do commit, antes do lançamento e depois dele. [nao verificado]
- Rodar os cenários sem queda, descobrir os pontos e recriar cada cenário em banco próprio. O teste seleciona cada ocorrência descoberta e mata o processo por `SIGKILL`. Confirmar morte real. [nao verificado]
- Instrumentar também as gravações do trabalho para controlar a corrida com o orquestrador. O teste pode suspender o trabalho por barreira e matar o orquestrador naquele ponto. [nao verificado]
- Religar sobre o mesmo banco. Descobrir também pontos próprios da recuperação e incluí-los na fila de provas, deduplicados por cenário, operação, fronteira e estado lógico.
- Depois de cada queda, esperar a quiescência dentro do teto, conferir F, consultar integridade e comparar com o resultado contratado em A.
- O teste registra independentemente cada criação de processo e cada entrada efetiva no trabalho. Essa evidência serve à conferência, enquanto o estado operacional permanece no SQLite. [nao verificado]

Prova proposta conforme `x_1_aval.txt:6-7`.

| Rodada extra | Injeção e resposta exigida |
|---|---|
| Concorrência | Dois orquestradores reais disputam as mesmas autorizações. Uma abertura e um consumo por identidade. |
| Sem espaço | `PRAGMA max_page_count` aplicado às conexões do ensaio; provocar alocação que devolva `SQLITE_FULL` durante gravação anterior à abertura. | [nao verificado]
| Ocupado | Outra conexão conserva transação de escrita além de 1 segundo. Exigir `BANCO_OCUPADO`. |
| Estragado | Duas cópias independentes, uma truncada e outra com bytes estruturais alterados. Exigir `BANCO_ILEGIVEL`. |

Nas três últimas, exigir zero novas aberturas durante a condição de erro, código de saída próprio e diagnóstico em stderr. O teste captura esse diagnóstico fora do banco. [nao verificado]

Executar `integrity_check` e `foreign_key_check` antes de admitir abertura. Restaurar o último banco bom com os processos do ensaio recolhidos e conferir de novo F, inclusive o consumo histórico já presente na imagem restaurada. A recuperação de informação perdida com o estrago fica fora da promessa do aval. `x_1_aval.txt:7`

## F. Conferências depois de toda queda

| Regra | Conferência |
|---|---|
| Abre no máximo uma vez | Contagem de aberturas por autorização ≤ 1 e comparação com observação independente do trabalho. |
| Reserva termina | Nenhuma reserva vencida permanece ativa; destino escrito e vaga liberada. |
| Vermelho sempre avisa | Todo resultado vermelho possui aviso próprio com código e evidência, inclusive após resultado posterior reconhecido. |
| Verde consumido não volta | Todo consumo histórico permanece; o resultado consumido fica ausente da lista utilizável. | [nao verificado]
| Registro estragado de uma obra não cala outras | Avisos e autorizações válidas das demais obras continuam disponíveis. |
| Recusa seguida de autorização nova abre | Destino antigo preservado; nova identidade válida abre exatamente uma vez. |
| Parado de propósito nada abre | Zero aberturas durante a geração pausada, inclusive processos lançados anteriormente. |

**Aviso** é uma linha persistida em `avisos`, identificada pelo fato que a produziu, consultável até reconhecimento individual pelo teste. Falhas do banco inteiro usam stderr. `x_1_aval.txt:7` [nao verificado]

## G. Defeitos a plantar

| Mutante | Defeito | Conferência que deve pegar |
|---|---|---|
| M01 | Permitir trabalho após inserção de abertura recusada. | F1 |
| M02 | Pular vencimento de reserva sem resposta. | F2 |
| M03 | Selecionar somente o resultado mais recente para avisar. | F3 |
| M04 | Invalidar consumo antigo quando aparece registro estragado. | F4 |
| M05 | Abortar avaliação das outras obras diante de registro individual inválido. | F5 |
| M06 | Impedir autorização por existir reserva histórica recusada do mesmo passo. | F6 |
| M07 | Ignorar pausa e geração na abertura do trabalho. | F7 |
| M08 | Esperar banco ocupado além de 1 segundo. | D1 |
| M09 | Renovar prazo a cada recuperação. | D2 |
| M10 | Retirar o limite do trabalho de mentira. | Teto do trabalho em D |

Nove defeitos exigidos pelas sete regras e dois prazos, mais a prova do teto do trabalho. Cada mutante roda pela mesma entrada usada na bancada e precisa falhar pelo motivo identificado. `x_1_aval.txt:6-7`; `.claude/skills/cura-e-selos/SKILL.md:17-19`

## H. O que falta

- Etapa 2: medida das acordadas devidas pelo REGISTRA-TRES e autorização própria. `app/docs/BACKLOG.md:3029`; `x_1_aval.txt:9,11`
- Etapa 2: sombra sobre cópia dos resultados reais e comparação das decisões. `x_1_aval.txt:9`
- Etapa 3: autorização própria, porta por porta, tarefas do Codex primeiro, equivalentes reais de vaga, execução e colheita. `x_1_aval.txt:9`
- Etapa 3: conta final contra 276 turnos e 1,208 de cota. `x_1_aval.txt:9`

## I. Brief do construtor

```text
PAPEL: construir
OBRA: ESMERIL-DA-FABRICA, bancada do orquestrador, etapa 1 de 3, volta 1 de 2
APETITE: até 550 linhas de código e 650 de teste, 2 voltas, 10 min por rodada. [nao verificado]
BASE: @H@. COPIA: @W@ (HEAD = BASE, limpa).
CASO-DE-ORIGEM: 27/12/2026, comp nenhuma: verde abre sucessor uma vez; [nao verificado]
outra tentativa estraga seu registro -> verde consumido não retorna e outras obras seguem. [nao verificado]
IMPACTO: 0 colabs, 0 min, comp nenhuma. x_1_aval.txt:3-4
ARQUIVOS:
bin/runner_bancada/orquestrador.py
bin/runner_bancada/trabalho.py
bin/runner_bancada/teste.py
leitores: exclusivamente o teste como chamador externo; orquestrador e trabalho leem SQLite próprio. [nao verificado]
escritores: exclusivamente o ensaio; internamente, orquestrador grava reservas,
intentos e recuperação; trabalho grava abertura, consumo e fechamento;
teste publica entradas, pausa e reconhecimentos através das portas da bancada. [nao verificado]
decisoes:
1. Implementar integralmente A-H deste contrato. SQLite3 da biblioteca padrão.
2. Raiz e banco por parâmetro, obrigatoriamente em diretório temporário do teste. [nao verificado]
3. Toda mutação operacional é transacional. Identidade e consumo têm restrições SQL.
4. Intento durável antes de Popen; abertura e consumo atômicos dentro do trabalho.
5. Intento jamais relançado; confirmação tardia preserva abertura e resultado.
6. Banco ocupado 1 s, reserva 3 s, trabalho 1 s.
7. Trabalhos reais de mentira: verde, vermelho, morte, estouro de teto e ausência de resposta. [nao verificado]
8. Avisos individuais duráveis; erro fatal de banco em stderr com código próprio.
9. Descoberta automática das fronteiras e morte efetiva por SIGKILL.
10. Teste único em Python, sem Django, com os 12 casos e quatro rodadas extras. [nao verificado]
11. PYTHONDONTWRITEBYTECODE=1 em todos os processos; usar também Python -B.
12. O construtor escreve código e teste. NÃO executa o teste. [nao verificado]
RED:
Caso       Defeito plantado                       Resultado exigido
M01        Abertura duplicada                     F1 falha
M02        Reserva eterna                         F2 falha
M03        Vermelho substituído pelo novo          F3 falha
M04        Consumo histórico invalidado            F4 falha
M05        Erro individual silencia outras obras   F5 falha
M06        Recusa bloqueia autorização nova        F6 falha
M07        Pausa ignorada                          F7 falha
M08        Banco espera além do prazo              D1 falha
M09        Prazo da reserva renovado               D2 falha
M10        Trabalho excede o teto                  Teto falha
perguntas de lei: 0
PROIBIDO:
Alterar arquivo existente, importar ou chamar bin/ vivo, ler ou escrever árvore
viva, abrir trabalho real, cron, unidade, timer, pouso, deploy e decisões de política. [nao verificado]
Copiar código antigo. Deixar banco, diário SQLite ou __pycache__ na cópia.
Usar pgrep, rm recursivo sem guarda, os nomes registro.jsonl, confere.rc,
logs/raias ou cpuset fixado à mão, inclusive no teste.
ENTREGA:
Somente os três arquivos novos e o relato da construção com tamanhos.
O teste imprime uma linha por ponto de queda e resultados dos casos e mutantes. [nao verificado]
Fecha exatamente com:
PONTOS=<n> FALHARAM=<n> CASOS_OK=<n> CASOS_FALHA=<n> ETAPA3=<n> SEGUNDOS=<n>
CASOS_OK + CASOS_FALHA + ETAPA3 = 12.
Qualquer falha de ponto, caso, rodada extra, mutante ou teto dá saída não zero.
Quem executa é a sessão, conforme o aval. Bloqueio na volta 2 volta ao Ronald.
```

**Contrato de instrumento — cinco linhas** (`x_1_aval.txt:8`; `.claude/skills/fila-e-dossie/SKILL.md:36`)

- Quem chama — somente o teste da bancada. [nao verificado]
- Quem espera — ninguém.
- Falha e limite — duas voltas, dez minutos por rodada.
- Medida — pontos testados, falhas e casos demonstrados.
- Quem desliga — ninguém precisa, pois nada permanece ligado.

**Conferência do aval.** O novo desenho corresponde ao encaminhamento registrado em `app/docs/CORTES.md:2993`. As exceções para esta bancada estão expressas em `x_1_aval.txt:11-12`. Escopo, apetite e papel do construtor conferidos contra `CLAUDE.md:166-177,277-284,327-332`. Textos integrais dos cortes adicionais e execução futura [nao verificado].

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

_7787 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
