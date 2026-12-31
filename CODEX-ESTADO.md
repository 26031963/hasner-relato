# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 22:12** · publicado em **30/12/2026 22:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 22:12 · sessao 45211b1bd07c · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus conferir o diff | onde: bin/selos_pouso.py:27

### Sete decisões entregues e defeitos a plantar

| Decisão | Cura | Mutante e caso que o pega |
|---|---|---|
| R-1 | Impressão compartilhada entre seletor e recibo, cobrindo as dependências executáveis. 61 impressões refeitas. `bin/selos_pouso.py:27,95` | Retirar as dependências da impressão. RED no segundo comboio. `bin/tests/test_selos_pouso.sh:61` |
| R-2 | Vermelho em anotação permanece obrigatório após mudar a impressão. `bin/selos_pouso.py:68` | Restaurar a comparação da impressão. RED em `bin/tests/test_selos_pouso.sh:90` |
| R-3 | Conjunto exato e motivo com conteúdo. `bin/selos_pouso.py:40` | Restaurar `<=` e retirar `strip()`. REDs em `bin/tests/test_selos_pouso.sh:72` |
| R-4 | Recibo válido por até sete dias, inclusive, recusando datas futuras. `bin/selos_pouso.py:112` | Retirar o limite de idade. RED aos 7,00001 dias. `bin/tests/test_selos_pouso.sh:52` |
| R-5 | Merge exclusivamente documental aceito sem recibo. `bin/selos_pouso.py:109` | Retirar a saída documental. RED em `bin/tests/test_selos_pouso.sh:43` |
| R-6 | Duas portas acrescentadas e ocasião de pouso encaminhada. `bin/selos_pouso.py:6`, `bin/suite.sh:269` | Retirar as portas ou o encaminhamento. REDs em `bin/tests/test_selos_pouso.sh:92,104` |
| R-7 | Dependência `app/config/__init__.py` registrada. `bin/selos_pouso.json:416` | Retirar a dependência. RED em `bin/tests/test_selos_pouso.sh:107` |

### Teto

Contagem pelo `git diff --numstat` contra `07dd177e2ad8cd3815def2cc0d1cc2a5b098fedd`.

- **Ferramenta e texto: 200/200.** `bin/selos_pouso.py:125`, `bin/suite.sh:269`.
- **Testes: 200/200.** `bin/tests/test_selos_pouso.sh:110`.
- **Mapa:** 761 linhas, excluídas da conta. `bin/selos_pouso.json:761`.

### Execução local

- `test_selos_pouso.sh` — rc 0. `bin/tests/test_selos_pouso.sh:109`.
- `test_suite_sh.sh` — rc 0. `bin/tests/test_suite_sh.sh:174`.
- `test_suite_motivo.sh` — rc 0, 44/44 itens verdes e 42 mutantes mortos. `bin/tests/test_suite_motivo.sh:401`.

O RED contra a BASE caiu pelo merge documental. As 12 variantes isoladas dos sete defeitos também caíram pelos motivos esperados, incluindo impressão do recibo, atalho e ocasião pre-opus. `bin/tests/test_selos_pouso.sh:43,64,71,104`.

Diff entregue na cópia, restrito aos quatro arquivos pedidos, com HEAD na BASE original. Certificação oficial pelo Code e aprovação final pelo opus [nao verificado].

## 30/12 22:10 · sessao d7b1dcfce434 · NUNCA-BATEU-NA-FOLHA · leitura · origem=Code

RESUMO: achado | proximo: marcar C5 na carga da Folha, antes do filtro | onde: app/folha/views_retrato.py:209

## 1. Caminho do dado

- **Escritor único:** `lavrar_retrato_folha` chama `montar_linhas` e grava a foto por `update_or_create`. app/folha/management/commands/lavrar_retrato_folha.py:65-77.
- A foto guarda o fio em `dono`. `fio_da_linha` o lê e `dono_da_linha` consulta `dono_e_acao_do_fio`. O fio `ninguem` produz `sem_acao_disponivel`. app/folha/retrato_folha.py:233-240,479-540; app/chamados/services/tarefa_do_dia.py:1258-1263.
- **Pílula:** `quadros_da_gestao` chama `_pilula`, que conta pelo mesmo `recortar` da lista. app/folha/retrato_folha.py:938-966,1074-1104.
- **Filtro:** o eixo `dono` lê `dono_da_linha`. app/folha/retrato_folha.py:710,751-784.
- **Responsável:** `responsavel_da_gestao` alimenta `_linha`, que entrega o texto ao HTML. app/folha/retrato_folha.py:1062-1065; app/folha/views_gestao.py:37-45; app/templates/folha/_gestao_lista.html:41.
- **PDF:** usa `_recorte_da_barra`, os mesmos quadros e `desenho_do_led` para texto, cor e ordenação. app/folha/views_retrato.py:418-491.
- **Gaveta:** relê a foto da competência e extrai a linha da pessoa. app/colaboradores/views.py:1230-1255.
- **Ponto único da carga principal:** imediatamente depois de `_linhas = _cadastro(_linhas)`. Ali os dicionários são cópias da foto. A marca chega ao filtro universal, ao recorte, à Folha, ao Retrato, ao PDF e ao Raio-X. app/folha/views_retrato.py:96-125,202-240,306,418,552.

## 2. Dias sem porta

- `dias_sem_porta` é uma lista de datas ISO (`AAAA-MM-DD`), formada pelas publicações cujo fio é `nada`. `nao_sei` alimenta `dias_sem_leitura`. app/folha/fora_da_folha.py:263-291; app/folha/portas_retencao.py:370-414.
- O lavrador copia essas listas para cada linha da foto. app/folha/retrato_folha.py:1467-1478.
- Passado significa data menor que `hoje`, recebido da borda da carga. Hoje e futuro ficam fora dessa seleção. app/folha/views_retrato.py:185-192; app/folha/retrato_folha.py:495-540.
- Linha sem datas gravadas tem `datas` ausente, `None` ou vazia. A marca exige pelo menos um dia passado em `dias_sem_porta`, evitando aprovação por conjunto vazio. app/folha/retrato_folha.py:1539-1591; x_1_aval.txt:5.

## 3. C5 e custo

- `colabs_nunca_bateu(empresas=None, hoje=None)` recebe IDs de empresas e uma data. Devolve `{colab_id: [date, ...]}` de células lavradas com veredito `nunca_bateu`. app/escala/services/cadastro_realidade.py:140-176.
- A janela começa na competência anterior e termina ontem. O desligado efetivado é excluído pelo juiz em lote. O afastado depende do veredito gravado, pois a C5 carece de uma exclusão própria por afastamento. app/escala/services/cadastro_realidade.py:140-176; app/colaboradores/services/desligamento.py:29-56.
- Custo de até **1 + 2E consultas**, sendo E o número de empresas consultadas. Uma empresa com candidatos custa três consultas. A busca é em lote por empresa. app/escala/services/cadastro_realidade.py:166-176.
- `acao('C5', {'colab_id': cid}, hoje)` devolve dois valores, sem consulta adicional. app/escala/services/cadastro_realidade.py:19,807-831.
  - Frase `Fazer a adesao ao app ou lancar a ausencia do dia`.
  - Endereço `/colaboradores/<id>/detalhe/`.
- O papel vem separadamente do juiz, em `dono_do_dia`. A apresentação como Admin está determinada pelo aval. app/escala/services/cadastro_realidade.py:243,1196-1215; x_1_aval.txt:5.

## 4. Leitura em lote proposta

- Selecionar as linhas atualmente em `sem_acao_disponivel`. Chamar C5 uma vez com as empresas da carga e o mesmo `hoje`. Comparar em memória os dias passados de cada linha com os dias devolvidos para seu ID. app/folha/views_retrato.py:174,188,209; app/escala/services/cadastro_realidade.py:140-176.
- Exigir conjunto passado não vazio e integralmente contido na C5. Aproveitar `acao` para guardar frase e endereço na marca transitória. x_1_aval.txt:5; app/escala/services/cadastro_realidade.py:829-831.
- A competência aberta já delimita as datas da foto. Competências anteriores à janela da C5 ficam sem cobertura pela lista existente. app/folha/views_retrato.py:202-209; app/escala/services/cadastro_realidade.py:140-176.
- Custo adicional proposto de até três consultas em uma empresa, independentemente da quantidade de pessoas. Sem candidatos, pode-se dispensar a chamada. app/escala/services/cadastro_realidade.py:166-176.

## 5. Vigia e contadores

- O vigia lê as fotos bloqueadas, seleciona `sem_acao_disponivel` e cruza os IDs com `colabs_nunca_bateu`. Basta a presença do ID na C5 para contar como roteado. app/folha/vigia_retido_calado.py:71-80.
- Com a marca restrita à carga visual, seguem iguais `bloqueados`, `calados`, `roteados`, `cego`, dias sem leitura, linhas sem campo e totais por empresa/competência. app/folha/vigia_retido_calado.py:84-118.
- Para N linhas marcadas, no universo sem filtro de responsável, Admin ganha N e Sem ação disponível perde N. A cor passa de vermelho para amarelo. app/folha/retrato_folha.py:352-358,1103-1104.
- A pílula Sem ação disponível pode desaparecer quando zerada e inativa. app/folha/retrato_folha.py:1103-1104.
- Com filtro de responsável ativo, mudam também os números condicionados ao recorte, incluindo Motivo, Dias, quantidade de linhas, paginação, Raio-X e cabeçalho do PDF. app/folha/retrato_folha.py:757-784,938-966,1074-1105; app/folha/views_gestao.py:103,182-194; app/folha/views_retrato.py:454-483,565-572.
- Permanecem os totais gerais de entradas, bloqueados, rescisões, dias e valores da folha. app/folha/retrato_folha.py:126-158,552-560.

## 6. Censo de leitores e escritores

| Leitor da foto | Efeito da proposta e referência |
|---|---|
| Folha, Retrato, PDF e Raio-X | Recebem a marca. app/folha/views_retrato.py:209,306,418,552 |
| Colunas da Folha | Recebem as pessoas do recorte. A causa e os valores continuam vindo do fechamento. app/folha/services/gestao_fechamento.py:53-98; app/templates/folha/_gestao_colunas.html:25-50 |
| Gaveta | Recebe a marca na própria carga. app/colaboradores/views.py:1237-1254 |
| Vigia | Lê a foto gravada. app/folha/vigia_retido_calado.py:77-98 |
| Cadastro x Realidade, A11 | Lê avisos da foto gravada. app/escala/services/cadastro_realidade.py:644-693 |
| Sonda de botões | Lê as linhas gravadas. app/folha/management/commands/sondar_botoes_do_retrato.py:54-69 |
| Frescor e placar ontem/hoje | Leem metadados ou existência da foto. app/folha/retrato_folha.py:842-849,1629-1662 |

Os demais caminhos pesquisados possuem fontes próprias e ficam fora da mudança:

- Central e Gestão de Campo leem chamados e verbos. app/chamados/views.py:846-880; app/core/views_gestao_campo.py:90-107.
- Resolver lê sua publicação e fila viva. app/chamados/views_resolver.py:433-448.
- Aplicativo lê `projecao_do_app`. app/chamados/services/pergunta_no_app.py:154-172; app/api/views.py:334-335.
- Chat e métricas leem snapshots e `classificar_export`. app/api/views_mensageria.py:166-181,262-292; app/inteligencia/calculadores.py:181-208.
- Exportação TXT e PDF de exportação têm caminho próprio. app/folha/views.py:170-271,961-1013.
- O único escritor de produção da foto encontrado é `lavrar_retrato_folha`. app/folha/models.py:398-399; app/folha/management/commands/lavrar_retrato_folha.py:77.

**Permissão:** quem possui `ver_folha` sem `ver_cadastro` vê a classificação Admin e a frase, mas deve receber a apresentação sem link para ficha. A ficha e a gaveta exigem `ver_cadastro`. app/folha/views_retrato.py:303; app/colaboradores/views.py:579-589,1132-1142,1174.

## 7. Gaveta

- Existem duas apresentações de Sem porta: junto às datas ISO e nos estados diários montados por `portas_e_dias_da_linha`. Ambas precisam respeitar a marca. app/templates/folha/_retrato_o_que_fazer.html:47,92-95; app/folha/retrato_folha.py:1214-1220.
- A abertura atual é outro GET, com mês e ano. A marca da página anterior não viaja nesse endereço. app/templates/folha/_gestao_lista.html:36; app/colaboradores/views.py:1230-1243.
- Reusar a mesma função de marcação uma vez na carga independente da gaveta, antes de montar `retrato_fazer` e os estados visíveis. A apresentação recebe os dias, frase e endereço prontos. É a emenda de tela autorizada em x_1_aval.txt:6.
- Eliminar também eventual texto contraditório de `O que destrava`, preservando os estados e botões publicados do juiz. app/folha/retrato_folha.py:1301-1344.

## 8. Testes e fábrica [nao verificado]

- Fábrica C5 pronta, com colaborador ativo e células por data. app/escala/tests/test_classe_d_c5_por_dia.py:53-58,97-109.
- Bancada Folha com login, foto e relógio controlável. Acrescentar os casos ali. app/folha/tests/test_gestao_folha.py:44-86,527-554.
- Já existem exemplos de teste de PDF, gaveta, consultas e foto intacta. app/folha/tests/test_gestao_folha.py:625-652,871-896,919-965.
- Regressões a preservar: vigia e desligado, LU-05 residual, Sem porta e Sem leitura dos demais casos. app/folha/tests/test_vigia_retido_calado.py:80-136; app/folha/tests/test_retrato_folha_dono_sao_tres.py:62-113; app/folha/tests/test_dono_cadastral_do_dia.py:1259-1273.

## 9. Arquivos e teto estimado

| Arquivo de produto | Linhas estimadas |
|---|---:|
| app/folha/retrato_folha.py | 18–25 |
| app/folha/views_retrato.py | 2 |
| app/folha/views_gestao.py | 3–4 |
| app/colaboradores/views.py | 3–5 |
| app/templates/folha/_gestao_lista.html | 3–4 |
| app/templates/folha/_retrato_o_que_fazer.html | 3–5 |

Produto estimado em **32–45 linhas**, teste em **65–85 linhas** em `app/folha/tests/test_gestao_folha.py`. Cabe em princípio. [nao verificado] em implementação. Para respeitar o teto, aproveitar a classificação e os quadros existentes, sem criar lista, rota ou botão do Resolver.

## 10. Decisões prontas

- **D-1** — Anotar somente cópias de linhas da tela. app/folha/views_retrato.py:96-125,209.
- **D-2** — Elegibilidade inicial pelo balde `sem_acao_disponivel`. app/folha/retrato_folha.py:511-540.
- **D-3** — Exigir dias passados gravados e cobertura integral pela C5. x_1_aval.txt:5.
- **D-4** — Usar o `hoje` da carga e ignorar hoje/futuro na conferência. app/folha/views_retrato.py:188.
- **D-5** — Uma chamada C5 por carga com candidatos. app/escala/services/cadastro_realidade.py:140-176.
- **D-6** — Frase e endereço exclusivamente de `acao`. app/escala/services/cadastro_realidade.py:829-831.
- **D-7** — A marca faz o leitor de dono visual devolver Admin. app/folha/retrato_folha.py:511,710.
- **D-8** — Endereço condicionado a `ver_cadastro`. app/colaboradores/views.py:581.
- **D-9** — A gaveta usa a marca preparada para sua carga e substitui Sem porta apenas nos dias marcados. x_1_aval.txt:6.
- **D-10** — Preservar foto, vigia, juiz, retenção, TXT e oferta do Resolver dia. x_1_aval.txt:7-12.

**Casos vermelhos, na ordem do aval**

1. Ativo, quatro dias passados na C5 → Admin, frase, endereço, gaveta, filtro, pílula e PDF. x_1_aval.txt:9.
2. Um dia passado fora da C5 → Sem ação disponível. x_1_aval.txt:9.
3. Linha sem dia gravado → Sem ação disponível. x_1_aval.txt:9.
4. Dias passados na C5 mais hoje → Admin, marca apenas nos passados. x_1_aval.txt:9.
5. Desligado → excluído da marca. x_1_aval.txt:9.
6. Várias pessoas elegíveis → uma chamada C5 por carga. x_1_aval.txt:9.

## 11. Obras em voo e produção

- VINCULAR-UI toca `app/colaboradores/views.py`, também necessário para a gaveta. app/docs/BACKLOG.md:3030.
- RETRATO-POR-EVENTO trata lavra e frescor da foto. Sobreposição efetiva de arquivos [nao verificado]. app/docs/BACKLOG.md:2845; app/docs/CORTES.md:3052.
- UNIFORMES e O280 constam no backlog. Sobreposição efetiva [nao verificado]. app/docs/BACKLOG.md:3129,1784.
- ACABAMENTO-DO-LAUDO-3012 e PILULA-UMA-MEDIDA — arquivos em voo [nao verificado].
- Produção fornecida: 19 colaboradores, zero minutos, competência 01/2027. Dos 13 abertos, 12 nunca bateram e o cadastro 304 pertence a outra obra. x_1_aval.txt:3.
- Quantos satisfazem a cobertura integral, quantos migrarão e os motivos individuais dos remanescentes [nao verificado]. O anexo não contém as listas de datas por cadastro.
- Suíte e confirmação independente do hash [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:09 · sessao 668205276838 · SMOKE-NAVEGADOR-ZUMBI-PISTA2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir verificação do teto | onde: app/core/tests/smoke_processo.py:147

**1. Decisões**

- Z-1 — Parcial. Prazo fixo e reavaliação a cada volta, mas `task` vazio concede tolerância sem evidência. `app/core/tests/smoke_processo.py:115-149`
- Z-2 — Bloqueia. A leitura das threads ocorre mesmo quando os 15 segundos já venceram. Uma consulta demorada pode ultrapassar o teto. `app/core/tests/smoke_processo.py:144-150`
- Z-3 — Preservada. Zumbi com múltiplas threads continua contando como vivo. `app/core/tests/smoke_processo.py:107`
- Z-4 — Atendida. Relógio monotônico. `app/core/tests/smoke_processo.py:141-148`
- Z-5 — Atendida. A exceção original prevalece. `app/core/tests/smoke_processo.py:152-155`

**2. Caminho até 5 segundos**

Preservado. A consulta das threads começa somente quando vence o prazo original. `app/core/tests/smoke_processo.py:144-151`

**3. Casos de fronteira**

- D sem SIGKILL pendente — falha na primeira avaliação após o prazo original. `app/core/tests/smoke_processo.py:128-150`
- Processo novo sem SIGKILL pendente — falha quando encontrado na próxima avaliação. `app/core/tests/smoke_processo.py:93-128`
- `task` vazio — retorna `terminando=True`, mas ainda depende do desaparecimento do membro vivo para obter sucesso. `app/core/tests/smoke_processo.py:115-144`

**4. Permissões no contêiner**

Leitura de processos de outro usuário [nao verificado]. Se houver `PermissionError` no status, a tolerância é recusada. `app/core/tests/smoke_processo.py:129-135`

**5. RED por inspeção da BASE**

- (a), (d) — falham aos 5 segundos, pelo motivo esperado. `app/core/tests/test_smoke_processo_prazo.py:320-354`
- (b), (c), (e) e leitura ilegível — falham pela ausência do diagnóstico `threads:`. Em (c) e (e), o tempo incorreto também faria falhar. `app/core/tests/test_smoke_processo_prazo.py:325-360`
- (f) — falha pela espera de 5 em vez de 15 segundos. `app/core/tests/test_smoke_processo_prazo.py:362-374`
- Execução dos REDs e testes anteriores [nao verificado]. [nao verificado]

**6. Fila — três defeitos que escapariam aos testes** [nao verificado]

- Aceitar D sem SIGKILL. `app/core/tests/test_smoke_processo_prazo.py:292-330`
- Examinar apenas o primeiro PID do grupo. `app/core/tests/test_smoke_processo_prazo.py:292-318`
- Conceder tolerância com `task` vazio. `app/core/tests/smoke_processo.py:115-135`

**7. Tetos**

Patch fornecido: auxiliar 29/30, testes 89/90, produto zero. Conferência independente por `git diff --numstat` [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:08 · sessao 638953faea7a · - · - · origem=Ronald (tmux)

- Censo de leitores da foto fora da tela: vigia (`app/folha/vigia_retido_calado.py:52–78`), gaveta (`app/colaboradores/views.py:1132–1142,1230–1255`), avisos A11 do Cadastro x Realidade (`app/escala/services/cadastro_realidade.py:644–693`), sonda de botões (`app/folha/management/commands/sondar_botoes_do_retrato.py:54–69`) e frescor (`app/folha/retrato_folha.py:1629–1662`). Escritor único: `app/folha/management/commands/lavrar_retrato_folha.py:2–5,45–77`.
- Central, Resolver, app, chat, métricas de prontidão e TXT têm fontes próprias (`app/chamados/views.py:846–880`, `app/chamados/views_resolver.py:433–448`, `app/chamados/services/pergunta_no_app.py:154–172`, `app/api/views_mensageria.py:166–181,262–292`, `app/inteligencia/calculadores.py:181–208`, `app/folha/views.py:271`). Marca exclusiva na carga não os alcança.
- Ficha exige `ver_cadastro`, Folha exige `ver_folha`, gaveta exige ambos para abrir a foto. RBAC editável em cada permissão. `app/colaboradores/views.py:579–589,1132–1175`, `app/folha/views_retrato.py:303,403,549`, `app/colaboradores/mixins.py:348–365,391–422`.
- Gaveta recebe hoje só competência via URL e relê foto. Transportar marca e datas da carga por endereço validado, sem nova consulta C5. `app/templates/folha/_gestao_lista.html:36`, `_gestao_colunas.html:18`, `_retrato_lista.html:61`, `app/colaboradores/views.py:1230–1243`.
- VINCULAR-UI toca o mesmo `app/colaboradores/views.py` em outras funções (`app/docs/BACKLOG.md:3030`). RETRATO-POR-EVENTO tem contato potencial com carga/frescor, pois atualiza foto por ato (`app/docs/BACKLOG.md:2845`, `app/docs/CORTES.md:3052`). UNIFORMES e O280 têm escopos distintos documentados (`app/docs/BACKLOG.md:3129,1784`), interseção efetiva de arquivos [nao verificado]. ACABAMENTO-DO-LAUDO-3012 e PILULA-UMA-MEDIDA [nao verificado].


## 30/12 22:08 · sessao f3f05fd3ff87 · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir passo 1 | onde: app/colaboradores/views.py:125

### 1. Decisões

- P-1 — Conforme. Quatro quadros, barra compartilhada e Painel Situacional. `app/colaboradores/views.py:54-59,134-136`.
- P-2 — Conforme por leitura. Aplicador único e busca opcional. `app/core/filtro.py:37,216`.
- P-3 — Bloqueia na combinação legada. `app/colaboradores/views.py:125-131`.
- P-4 — Bloqueia por perda do filtro de empresa em um caso legado. `app/templates/colaboradores/vincular.html:89-94`.
- P-5 — Marcas antigas traduzidas, inclusive interseção. Há ressalvas abaixo. `app/colaboradores/views.py:94-105`.
- P-6 — Conforme. Definições reunidas em `dados_vinculo`. `app/colaboradores/views.py:62-71`.
- P-7 — Conforme. Busca sem paginação e 25 por página sem busca. `app/colaboradores/views.py:117`.
- P-8 — SVGs, indicador e campos entregues. Rolagem merece ajuste. `app/templates/colaboradores/vincular.html:5-11,28-34`.
- P-9 — Renderização com contexto antigo prevista e testada no código. Execução [nao verificado]. `app/colaboradores/tests/test_vincular_ui_filtros.py:173`.
- P-10 — Teto de consultas constante por leitura. Medição [nao verificado]. `app/colaboradores/views.py:106-131`.
- P-11 — Imports no topo, patch sem migrations. `app/colaboradores/views.py:5-25`.

### Bloqueios

- B1 — Com `sem_posto=1&sem_escala=1`, a própria massa de teste contém 34 pessoas na interseção e 35 em cada pílula individual. Ambas aparecem acesas com 35. Corrigir a representação e contagem da seleção legada em `app/colaboradores/views.py:125-131`. O teste só confere a interseção e o endereço de troca. `app/colaboradores/tests/test_vincular_ui_filtros.py:122-124`.
- B2 — Abrir endereço antigo de empresa inativa ou de diagnóstico com colaboradores ativos. A lista é filtrada, mas a empresa não consta na caixa. Clicar numa pílula apaga silenciosamente `empresa_id`. Corrigir a preservação da seleção legada em `app/templates/core/_filtro_campos.html:161-162` e `app/templates/colaboradores/vincular.html:90-94`. Origem da divergência em `app/colaboradores/queries.py:83-91`.
- B3 — Falta a prova obrigatória do caso de origem no navegador. O teste nas três larguras começa com busca geral e troca somente a busca. Não percorre Sem posto, empresa, página 2 e busca cumulativa. Estender o roteiro em `app/colaboradores/tests/test_vincular_ui_filtros.py:188-221`.

### 2. Direito e empresa

Antes e agora, usuário ativo com `editar_cadastro`, inclusive superusuário, vê todos os colaboradores ativos do universo consultado. Sem essa ação, redireciona ao dashboard. `x_1_mudanca.patch` [nao verificado quanto à linha do anexo]; `app/colaboradores/views.py:89-110`, `app/colaboradores/mixins.py:348-364`.
A caixa exclui empresas inativas e de diagnóstico. A lista admite colaboradores dessas empresas, como na BASE. `app/colaboradores/queries.py:83-91`, `app/colaboradores/views.py:108-110,145`. Recortes efetivos dos usuários em produção [nao verificado].

### 3. Endereços antigos

- `pendentes=1` — falta posto ou escala. `app/colaboradores/views.py:49`.
- `sem_posto=1` — sem posto ou A DEFINIR. `app/colaboradores/views.py:50,67`.
- `sem_escala=1` — sem escala ativa. `app/colaboradores/views.py:51,68`.
- `completos=1` — ambos presentes. `app/colaboradores/views.py:52`.
- `revisar=1` — posto marcado para revisão. `app/colaboradores/views.py:83,101-102`.
- `empresa_id` — igualdade pelo identificador, com ressalva B2. `app/colaboradores/views.py:82,104-105`.
- `q` — seis campos preservados, agora em memória. `app/colaboradores/views.py:74-77`.
- Duas marcas antigas — interseção preservada, ressalva B1. `app/colaboradores/views.py:95-100`.
- Menu, ficha, Cadastro x Realidade e Resolver mantêm seus destinos. `app/templates/base.html:152`, `app/templates/colaboradores/partials/painel_colaborador.html:170`, `app/escala/services/cadastro_realidade.py:13,922`, `app/chamados/views_resolver.py:112`. Outro endereço vindo do painel [nao verificado].

### 4–5. Componentes compartilhados

Sem mudança identificada por leitura nos seguintes consumidores. Igualdade byte a byte [nao verificado].

- Gestão da Folha. `app/templates/folha/gestao.html:28`.
- Retrato da Folha. `app/templates/folha/retrato_folha.html:50`.
- Holerite. `app/templates/holerite/_drawer_celula.html:49`.
- Tipos de Escala. `app/templates/escala/tipos_lista.html:20,71`.
- Uniformes. `app/templates/colaboradores/uniformes/lista.html:6,10`.
- Contas e Setores. `app/templates/core/config/contas_setores.html:47,61`.
- Gestão de Campo. `app/templates/core/painel_campo.html:16`.
- Resolver. `app/templates/chamados/resolver.html:34-35`.
- Painel Situacional. `app/templates/colaboradores/partials/painel_situacional.html:228`.
- Painel Operacional. `app/templates/core/painel_operacional.html:139`.
- Painel de Chamados. `app/templates/chamados/painel_gestao.html:111`.

Os novos campos exigem leitor declarado. Não encontrei outro leitor com essas três chaves. `app/core/filtro.py:71,183`; novos ícones restritos aos valores acrescentados em `app/templates/core/_icone_barra.html:8`.

### 6–10. Demais verificações

- `refreshOnHistoryMiss` é global no documento e provoca recarga em falta de cache. Os acessos identificados usam navegação completa, que reinicia a configuração. `app/templates/base.html:19,152`, `app/core/tests/vendor/htmx-1.9.10.min.js:1`.
- `replaceState` preserva o estado do histórico, mas elimina parâmetros de posição e fragmento antes de a casca os ler. `app/templates/colaboradores/vincular.html:79`, `app/templates/core/_posicao_volta.html:40-44`.
- Clique, painel e escritores conservam suas portas. `app/templates/colaboradores/partials/vinculo_row.html:4`, `app/templates/colaboradores/vincular.html:102-127`, `app/colaboradores/views.py:224,395,481`.
- `#hx-search` e `.hx-table-wrapper` acionavam busca e paginação concorrentes. Sua retirada resolve esse conflito. Uso externo de `#sel-empresa` nesta tela [nao verificado]. `app/static/js/hasner-table.js:233-245,361-366`.
- Até seis consultas do recorte completo, cinco na resposta parcial, além de autenticação e casca. Oito pílulas × 500 pessoas = 4.000 passagens, mais 500 da lista. `app/colaboradores/views.py:106-151`. Tempo e total HTTP [nao verificado].
- Nenhum emoji literal encontrado na barra, lista ou linha novas. `app/templates/colaboradores/partials/vinculo_row.html:12,34-41`.
- Em 375, a tabela de 520 px rola internamente e o painel recebe aproximadamente metade da largura disponível. Impressão e usabilidade do painel aberto [nao verificado]. `app/templates/colaboradores/vincular.html:5-11,52`.

### 11. Seis defeitos ou lacunas silenciosas

- B1 — Contagem incorreta no legado composto. Correção acima.
- B2 — Perda da empresa fora da caixa. Correção acima.
- F1 — Preservar fragmento e parâmetros de retorno no `replaceState`. `app/templates/colaboradores/vincular.html:79`.
- F2 — Verificar equivalência da busca Unicode entre SQL da BASE e `upper()` Python. `app/core/filtro.py:217` [nao verificado].
- F3 — `data-fixed` também retira ordenação das duas colunas. Separar retirada dos links da ordenação. `app/templates/colaboradores/vincular.html:58-59`, `app/static/js/hasner-table.js:202`.
- F4 — Barra atualizada após filtro, porém desatualizada após gravação. Correção reservada ao passo 2. `app/colaboradores/views.py:472,506`.
- F5 — Conferir rolagens aninhadas e impressão com painel aberto. `app/templates/colaboradores/vincular.html:10-11`, `app/templates/colaboradores/partials/painel_vinculo.html:2`.

### 12. Tetos

Produto 188/190. Testes 240/240, contando 221 + 19 linhas acrescentadas no patch fornecido. Conferência independente contra Git [nao verificado]. Nenhuma suíte executada. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:08 · sessao b2d278a188c4 · - · - · origem=Ronald (tmux)

- Fábrica de origem: `_colab(emp, nome, cpf, dias)` cria ativo e uma célula `nunca_bateu` por data. `app/escala/tests/test_classe_d_c5_por_dia.py:53-58`.
- Bancada Folha: `BaseGestao` cria empresas, pessoas, foto e login. `RecolherTest` congela relógio, grava foto, abre parcial e gaveta. `app/folha/tests/test_gestao_folha.py:44-86,527-554`.
- Acrescentar os seis casos do aval em teste parametrizado, conferindo Admin, frase, endereço, marca diária, filtros, pílulas, PDF e foto intacta. Usar captura da tabela do PDF. `app/folha/tests/test_gestao_folha.py:625-652,871-896`.
- Regressões existentes a preservar: vigia encaminhado e desligado excluído, LU-05 do passado, hoje, fio gravado e soma dos donos. `app/folha/tests/test_vigia_retido_calado.py:80-136`; `app/folha/tests/test_retrato_folha_dono_sao_tres.py:62-113`.
- Contadores e leituras: manter recorte único, SQL independente do tamanho, foto e fechamentos intactos. `app/folha/tests/test_gestao_folha.py:493-521,919-965`.
- Preservar gaveta residual Sem porta, regra de botões publicados e ausência de motor na leitura. `app/folha/tests/test_dono_cadastral_do_dia.py:1259-1273`; `app/folha/tests/test_retrato_porta_pelo_motivo.py:496-516`; `app/folha/tests/test_retrato_folha_tela2.py:573-584`.
- Estimativa de 65–85 linhas de testes novos com a bancada existente. Nenhuma inversão obrigatória identificada para os testes de comportamento residual. [nao verificado] em execução. [nao verificado]

## 30/12 22:07 · sessao 1c78907965d2 · NUNCA-BATEU-NA-FOLHA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: dossie curto apos c61 | onde: app/docs/CORTES.md:2096
- A emenda (1b) autoriza expressamente a exceção de leitura na abertura da tela (app/docs/CORTES.md:2096).
- O juiz do dia permanece único, conforme o item (3) do aval e a L-129 (app/core/juizes.py:315; app/docs/LEIS.md:151).
- LU-05 permanece válida para dias sem caminho disponível (app/docs/CORTES.md:857).
- A C5 fornece as datas, exclui desligados e já fornece a frase e o endereço pedidos (app/escala/services/cadastro_realidade.py:140–175,829–831).
- O rito proposto atende à classificação de mão única (CLAUDE.md:163–179).
- Obs. 1. Preservar a contagem do vigia, que consulta a foto diretamente (app/folha/vigia_retido_calado.py:71–80).
- Obs. 2. Marcar antes do recorte comum à lista, às pílulas e ao PDF (app/folha/views_retrato.py:240,376).
- Obs. 3. A gaveta carrega sua própria linha da foto e precisa da mesma leitura C5 (app/colaboradores/views.py:1237–1242).
- Obs. 4. Conferir arquivos compartilhados com ESPERA-O-ATESTADO e RETRATO-POR-EVENTO no dossiê (app/docs/CORTES.md:4190–4191,4314).
- Obs. 5. Impacto exato, universo integral e competência anterior [nao verificado], conforme a exigência de estratificação (CLAUDE.md:263–269).

## 30/12 22:07 · sessao 0d6ec2ff5e1e · - · - · origem=Ronald (tmux)

- `colabs_nunca_bateu(empresas, hoje)` devolve `{colab_id: [date]}` de dias lavrados `nunca_bateu`, desde o início da competência anterior até ontem. Exclui desligados pelo juiz em lote. Afastados permanecem se tiverem esse veredito. `app/escala/services/cadastro_realidade.py:140-176`, `app/colaboradores/services/desligamento.py:29-56`.
- Custo de até `1 + 2E` consultas para E empresas, sendo três para uma empresa com candidatos. Consulta das células e consulta de desligados são em lote por empresa. `app/escala/services/cadastro_realidade.py:166-176`, `app/ponto/janelas.py:48-82`.
- `acao('C5', {'colab_id': cid}, hoje)` devolve frase e endereço `/colaboradores/%d/detalhe/`. O dono da assinatura C5 vem separadamente do juiz. `app/escala/services/cadastro_realidade.py:19,243,807-831,1196-1215`.
- A carga da Folha deve chamar C5 uma vez, converter datas para ISO e exigir conjunto não vazio de dias passados sem porta integralmente contido nos dias C5 daquela pessoa. Competência anterior à janela atual da C5 continuará sem cobertura. `app/escala/services/cadastro_realidade.py:140-176`.
- `dias_sem_porta` é lista de datas string das publicações cujo fio é `nada`. A foto conserva também `datas`, `dias_sem_leitura`, `por_fio`. Datas desconhecidas podem ser reconhecidas pela diferença entre total ordinal e datas conhecidas. `app/folha/fora_da_folha.py:263-291`, `app/folha/portas_retencao.py:173-209,370-414`.
- O vigia lê a foto bloqueada e classifica pelo `dono_da_linha`, depois verifica a presença do ID no conjunto C5. Conta roteados por pessoa/competência, independentemente dos dias específicos da C5. A marca exclusivamente na carga visual mantém todos os números do vigia. `app/folha/vigia_retido_calado.py:54-118`.

## 30/12 22:07 · sessao 0e6e8cccbac2 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: abrir construtor | onde: app/static/css/hasner-ponto.css:49
1. A regra geral de família da letra é compatível com as classes existentes (`hasner-ponto.css:352`).
2. O teste deve conferir família igual à do corpo e tamanho de 11 px nas pílulas. O corpo tem 13 px (`hasner-ponto.css:49–50`, `:535`). [nao verificado]
3. As duas cascas carregam o mesmo CSS, atendendo à abrangência exigida pela L-071 (`base.html:17`, `base_app.html:17`, `LEIS.md:100`).
4. O Painel Situacional usa um partial compartilhado pelas três telas, e a troca para SVG atende à L10 (`botao_painel_situacional.html:3–4`, `LEIS-UI.md:121`).
5. As emendas de Uniformes e O122 estão expressas no aval de origem (`CORTES.md:3823`, `:692`). A nova linha de UI tem autorização literal de Ronald, conforme L-117 (`LEIS.md:140`).
6. Os três anexos foram lidos pelo texto fornecido. Seus registros na cópia e os números de produção permanecem [nao verificado].

## 30/12 22:05 · sessao c8e2a4ad9a27 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 6 | proximo: corrigir a descoberta e a espera dos fatos | onde: app/folha/management/commands/lavrar_retrato_folha.py:71

### 1. Decisões

- R-1 — Conforme por leitura. Igualdade das 478 linhas em produção [nao verificado]. `app/folha/fora_da_folha.py:154`
- R-2 — Conforme. Escritor único e lavra matinal preservada. `app/folha/management/commands/lavrar_retrato_folha.py:183`
- R-3 — Conforme. Marcas individuais, apagadas pela manhã. `app/folha/management/commands/lavrar_retrato_folha.py:117`
- R-4 — Falha. Contagem igual pode esconder fato novo. `app/folha/management/commands/lavrar_retrato_folha.py:89`
- R-5 — Falha. Espera permanente e possibilidade de gravar conta vencida. `app/folha/management/commands/lavrar_retrato_folha.py:94`
- R-6 — Parcial. Descoberta em lote, mas há releituras na montagem e risco de perder decisão de HE. `app/folha/fora_da_folha.py:158`
- R-7 — Falha. Trava e teto corretos, recuperação da montagem somente no próximo múltiplo de cinco. `app/chamados/management/commands/consumir_eventos_celula.py:41`
- R-8 — Conforme. Somente competências da manhã com foto existente. `app/folha/management/commands/lavrar_retrato_folha.py:54`
- R-9 — Parcial. Gravação seletiva correta, transferência entre empresas incompleta. `app/folha/management/commands/lavrar_retrato_folha.py:82`
- R-10 — Conforme à comparação pedida, com pontos cegos durante a espera. `app/folha/retrato_folha.py:1681`
- R-11 — Conforme quanto às barras e aos contadores. `app/folha/views_gestao.py:285`, `app/folha/views_retrato.py:354`
- R-12 — Parcial. Espera medida até o início da rodada. `app/folha/management/commands/lavrar_retrato_folha.py:134`
- R-13 — Conforme. Os três fatos isolados aguardam a manhã. `app/folha/management/commands/lavrar_retrato_folha.py:91`
- R-14 — Publicação da foto de HE é uma causa possível. Causa individual [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:253`
- R-15 — Nenhuma alteração proibida no patch fornecido. Comparação Git com a base [nao verificado].

### 2. Sete bloqueios e reprodução

- **B1 — Evento antigo confirmado tarde.** Criado antes do corte de dez minutos, consumido depois da manhã, sem fechamento novo. Nunca entra por esse fato. Corrigir a seleção para reconhecer também a confirmação recente. `app/folha/management/commands/lavrar_retrato_folha.py:72-91`
- **B2 — Colisão da contagem.** Apagar um evento visto e inserir outro antes da próxima leitura mantém a mesma contagem. Reprocessar o mesmo registro também pode passar despercebido. Conservar identificação dos fatos vistos junto da contagem. `app/folha/management/commands/lavrar_retrato_folha.py:89-93`
- **B3 — Transferência.** Com fechamento antigo e sem evento novo, a empresa anterior perde a pessoa, mas a nova não a recebe até a manhã. Incluir a entrada no universo como mudança. `app/folha/management/commands/lavrar_retrato_folha.py:84-93`
- **B4 — Espera permanente.** Desligado fora do universo da derivação pode conservar `derivado_em=None` indefinidamente. Distinguir pelo universo existente quem aguarda recálculo e publicar aviso persistente para esperas sem solução. `app/ponto/services/fechamento.py:2233-2252`, `app/folha/management/commands/lavrar_retrato_folha.py:94`
- **B5 — Conta vencida durante a montagem.** Invalidar fechamento depois da leitura inicial e antes de `montar_linhas` permite gravar linha baseada na conta vencida. Revalidar os carimbos e a fila sob proteção antes da gravação. `app/ponto/services/fechamento.py:2185`, `app/folha/management/commands/lavrar_retrato_folha.py:117-131`
- **B6 — Decisão de HE sem relavra bem-sucedida.** A decisão fica gravada, o aviso é emitido e a relavra pode falhar. A Folha continua retendo até a manhã sem novo fechamento. Reconhecer o aviso desse ato e acompanhar a conclusão da conta. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/services/fechamento.py:2427-2431`
- **B7 — Recuperação incompleta.** Se a montagem falhar às 09:25, às 09:26 o consumidor roda sem tentar novamente a foto. Falta a recuperação no minuto seguinte pedida em R-7. `app/chamados/management/commands/consumir_eventos_celula.py:41-42`

### 3. Fato perdido e laço

- Evento criado antes da leitura e confirmado depois, dentro do corte e com contagem diferente, entra na próxima rodada. O caso antigo está em B1. `app/folha/management/commands/lavrar_retrato_folha.py:87-94`
- Evento apagado ou deslocado de competência, com `visto` anterior e contagem alterada, entra na próxima. Sem `visto` na origem ou com contagem compensada, aguarda a manhã. Escritor que altere a data do evento [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:86-93`
- Fechamento refeito sem evento entra na próxima quando o carimbo muda. Fechamento apagado retira a linha na próxima, salvo espera por evento pendente. `app/folha/management/commands/lavrar_retrato_folha.py:89-95`
- Transferência de empresa tem a lacuna B3. `app/folha/management/commands/lavrar_retrato_folha.py:91`
- Sem linha devolvida pela montagem, mas com fechamento ainda existente e elegível, a pessoa pode voltar em toda rodada. `app/folha/management/commands/lavrar_retrato_folha.py:117-131`

### 4. Teto, conta e trava

- Os 150 são pares pessoa/foto. Os excedentes conservam o `visto` anterior e voltam a concorrer. A gravação preserva as demais linhas. `app/folha/management/commands/lavrar_retrato_folha.py:111-131`
- `derivado_em` vazio é o sinal existente de projeção vencida. O vigia padrão examina a competência corrente. A anterior pode esperar sem alerta individual, conforme B4. `app/ponto/services/fechamento.py:2222-2229`
- Em 28/12 houve 224 ocorrências por empresa/competência. Refazer fotos inteiras nesses volumes custaria cerca de 92,7 minutos acumulados pelo tempo medido. `x_5_medidas.txt:4-12`, `x_5_medidas.txt:21-22`
- Uma passagem pelas oito fotos inteiras levou 104,7 s. Somada aos 45 s previstos para consumo, seriam aproximadamente 150 s de trava. O tempo real do recorte de 150 pessoas [nao verificado]. `app/chamados/reconciliador.py:1544`, `x_5_medidas.txt:12`
- Os eventos bem-sucedidos já receberam baixa antes da montagem. Uma falha posterior conserva essas baixas e libera a trava. `app/chamados/reconciliador.py:1574-1576`, `app/chamados/reconciliador.py:1724-1741`

### 5. Frescor, telas e leitores

- Três consultas por leitura estática. O SQL omite linhas sem `visto`, aceita fechamento nulo e converte agregado vazio em `{}`. `app/folha/retrato_folha.py:1656-1682`
- O aviso pode ficar verde com evento pendente sem fechamento posterior à manhã, inclusive após apagar o fechamento. `app/folha/retrato_folha.py:1680-1687`
- Hora da manhã preservada, hora das mudanças condicional, com data quando necessário. `app/templates/folha/_gestao_barra.html:6-7`, `app/templates/folha/_retrato_barra.html:23-24`
- Ação `ver_folha` protege as telas e o PDF. O PDF conserva sua apresentação e lê as linhas atualizadas. `app/folha/views_gestao.py:33`, `app/folha/views_retrato.py:309`, `app/folha/views_retrato.py:424-490`
- Vigia, gaveta e cadastro/realidade leem campos determinados. As duas chaves novas não alteram diretamente suas respostas. `app/folha/vigia_retido_calado.py:77-86`, `app/colaboradores/views.py:1237-1244`, `app/escala/services/cadastro_realidade.py:671-673`
- Importação compatível com L-129. O selo restringe `fora_da_folha.py`. No início, o escritor importa apenas `BaseCommand` e `timezone`. `app/folha/tests/test_l129_fora_da_folha_so_le_a_tarefa.py:14-19`, `app/folha/management/commands/lavrar_retrato_folha.py:29-30`

### 6. Fila

Os seis defeitos silenciosos sem cobertura específica são B1 a B6. A execução dos testes permanece [nao verificado]. [nao verificado]

- F1 — Teste do teto devolve lista vazia e termina na primeira rodada. Testar duas rodadas reais, incluindo o excedente. `app/folha/tests/test_retrato_por_fato.py:239-248`
- F2 — Ordenação por nome sem desempate. A fonte injetada usa ordenação Python. Uniformizar ordem e testar nomes empatados e acentuados. Fuso configurado e datas conscientes de fuso são compatíveis. `app/folha/export.py:867,983`, `app/config/settings/base.py:95-97`
- F3 — Teste de consultas substitui toda a montagem. Medir o custo real sob a trava. `app/folha/tests/test_retrato_por_fato.py:194-206`
- F4 — Seleção direta pela empresa na URL ignora o conjunto de empresas visíveis, condição preexistente. Restringir a seleção ao mesmo conjunto. `app/folha/views_retrato.py:170-177`
- F5 — A mudança individual de HE não está demonstrada pelo dado raspado. A publicação independente existe. `app/folha/export.py:1204-1222`, `app/ponto/services/he_pendente_lavrado.py:253`
- F6 — Medir a espera até a gravação efetiva. O contador atual inclui pessoas pedidas mesmo quando nenhuma linha foi devolvida. `app/folha/management/commands/lavrar_retrato_folha.py:132-136`

### 7. Tetos

Pelo patch e pela entrega, **156/160 produto e 260/260 teste**. `git diff --numstat` indisponível nesta cópia sem repositório Git [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:02 · sessao 526f49c0a36f · SMOKE-NAVEGADOR-ZUMBI-PISTA2 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED e mutantes | onde: app/core/tests/smoke_processo.py:138

**Cura entregue na cópia.**

| Decisão | Implementação |
|---|---|
| Z-1 | Tolerância de 10 segundos, reavaliada a cada volta. `smoke_processo.py:114-149` |
| Z-2 | Falha com diagnóstico das threads. `smoke_processo.py:123-150` |
| Z-3 | Zumbi com múltiplas threads continua vivo. `smoke_processo.py:107` |
| Z-4 | Relógio monotônico e prazo fixo. `smoke_processo.py:141-148` |
| Z-5 | Exceção original preservada. `smoke_processo.py:152-155` |

**Linhas acrescentadas**

- `app/core/tests/smoke_processo.py` — 29/30.
- `app/core/tests/test_smoke_processo_prazo.py` — 89/90.
- Produto — zero.

**Cinco defeitos a plantar**

| Mutante | Caso que o pega |
|---|---|
| Ignorar `ShdPnd` | (a) `test_smoke_processo_prazo.py:320` |
| Suprimir a condição de todas as threads estarem terminando | (b), leitura ilegível e (e), linhas 325, 332 e 356 |
| Renovar o prazo extra | (c), linha 344 |
| Tratar desaparecimento da thread como erro | (d), linha 350 |
| Substituir a exceção original pela da espera | (f), linha 362 |

**RED:** caso (a) falhou na base e passou após a cura, em execução isolada da classe devido à ausência de `freezegun`. `test_smoke_processo_prazo.py:320` [nao verificado]

Suíte, demais REDs e mutantes aguardam certificação pelo Code. [nao verificado] [nao verificado]

## 30/12 22:01 · sessao 35b6fb4c9e8f · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: achado | divergencias 1 | observacoes 2 | proximo: manter leitura final no opus | onde: app/docs/CORTES.md:4043

- **Divergencia:** o contrato do GPS exige leitura final no opus com APROVA-DIFF. Os cortes posteriores preservam esse rito, embora a regra geral permita Codex para mao dupla. (app/docs/CORTES.md:4043,4110,4263; CLAUDE.md:31,177).
- Clique depois do pouso autorizado expressamente, com precedente confirmado. (app/docs/LEIS.md:101; app/docs/CORTES.md:2548).
- Suite certificada, montagem elo a elo, deploy e reversao estao coerentes com as regras. (app/docs/CORTES.md:4077; .claude/skills/raias-e-pouso/SKILL.md:41,46,58).
- Observacao 1: aval novo ausente do CORTES.md e anexos fisicos ausentes. Usei o texto fornecido. [nao verificado].
- Observacao 2: diff real, classificacao e resultados das provas do c61. [nao verificado].

## 30/12 22:00 · sessao 92d3ab03d540 · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: registrar o aval e seguir o rito do c61 | onde: app/docs/CORTES.md:2548

- O corte emenda expressamente o momento do clique exigido pela L-072. app/docs/LEIS.md:101
- O precedente de 26/12 confirma o clique após o pouso. app/docs/CORTES.md:2548
- A leitura final pelo Codex é compatível com o rito de mão dupla. .claude/skills/cura-e-selos/SKILL.md:55
- A certificação, a bateria, a montagem elo a elo e o deploy seguem as regras vigentes. .claude/skills/suite-e-pistas/SKILL.md:46-48; app/docs/CORTES.md:4077; app/docs/LEIS.md:135
- A reversão isolada é compatível com a rede prevista. CLAUDE.md:174
- Observação 1: aval de 21:58 ausente na cópia; conferido pelo texto fornecido. [nao verificado]
- Observação 2: classificação do diff efetivo e resultados dos portões ficam para a leitura final. [nao verificado]

## 30/12 21:59 · sessao 31e8045c10a0 · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: revisão pelo responsável da fábrica | onde: bin/selos_pouso.py:104

A implementação e os testes permanecem pendentes [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 30/12 21:59 · sessao 359c2013094c · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e mutantes | onde: app/colaboradores/views.py:90

**Passo 1 construído na cópia, sem commit.** [nao verificado]

| Teto | Linhas adicionadas |
|---|---:|
| Produto | 188/190 |
| Testes | 240/240 | [nao verificado]

### Entrega P-1 a P-11

| Item | Alteração | Referência |
|---|---|---|
| P-1 | Barra da casa com quatro quadros e Painel Situacional | `app/colaboradores/views.py:54` |
| P-2 | Aplicador universal com campos e busca opt-in | `app/core/filtro.py:37`, `:216` |
| P-3 | Contagens condicionais pelo mesmo aplicador da lista | `app/colaboradores/views.py:116`, `:131` |
| P-4 | Filtros cumulativos, alternância, Limpar e histórico | `app/templates/colaboradores/vincular.html:77` |
| P-5 | Sete endereços antigos preservados, inclusive interseção das marcas legadas | `app/colaboradores/views.py:94` |
| P-6 | Projeção reutilizável dos estados de cada pessoa | `app/colaboradores/views.py:62` |
| P-7 | Paginação de 25 pessoas, busca sem paginação e remoção da paginação concorrente | `app/colaboradores/views.py:117` |
| P-8 | Campos na mesma linha, indicador, rolagem e SVGs | `app/templates/colaboradores/vincular.html:28`, `app/templates/core/_filtro_campos.html:156` |
| P-9 | Renderização prevista com contexto antigo | `app/templates/colaboradores/vincular.html:25` |
| P-10 | Carregamento em lote, com teste para 37 e 57 pessoas | `app/colaboradores/views.py:108`, `app/colaboradores/tests/test_vincular_ui_filtros.py:157` |
| P-11 | Imports novos no topo. Diff sem migrations | `app/colaboradores/views.py:5` |

### Dez defeitos a plantar

Testes abaixo em `app/colaboradores/tests/test_vincular_ui_filtros.py`, salvo o indicado.

| Mutante | Teste que deve detectá-lo | [nao verificado]
|---|---|
| Retirar `estado` da paginação | `test_busca_empresa_pagina_guardam_recorte:82` |
| Contar antes dos demais filtros | `test_todas_pilulas_sao_condicionais:101` |
| Acumular escolhas do quadro Vínculo | `test_um_quadro_troca_ou_apaga:116` |
| Retirar matrícula Nexti da busca | `test_sete_enderecos_e_seis_campos:126` |
| Ocultar Limpar quando Revisar está aceso | `test_limpar_e_voltar:142` |
| Classificar push sozinho como Parcial | `test_app_e_definir:151` | [nao verificado]
| Retirar prefetch dos blocos personalizados | `test_custo_fixo_com_escalas_personalizadas_distintas:157` |
| Duplicar o botão do Painel Situacional | `test_contexto_antigo_e_situacional:173` |
| Retirar `barra_quebra` | `test_barra_e_tabela_no_navegador:188` |
| Retirar os leitores opcionais do contrato | `app/core/tests/test_contract_filtro_universal.py:384` |

**Verificação realizada:** sintaxe Python por AST, `git diff --check` e comparação textual do caminho padrão do partial do Painel Situacional contra a BASE (`app/templates/colaboradores/partials/botao_painel_situacional.html:3`).

RED na BASE, mutantes, consultas executadas, suíte e navegador nas três larguras **[nao verificado]**, conforme instrução de construção. [nao verificado]

LEI-AKITA: origem=app/colaboradores/views.py:90, testemunha=core.filtro.aplicar, RED=test_vincular_ui_filtros e test_contract_filtro_universal, quem-mais-le=menu, ficha, Cadastro x Realidade, Resolver, juizes novos=0, padrao=Single Source of Truth.

PERGUNTAS DE LEI: 0

## 30/12 21:56 · sessao 5b961b50c2f4 · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED-CERTO e opus verificar | onde: app/folha/management/commands/lavrar_retrato_folha.py:33

**Entrega na cópia, sem commit.** Teto conferido pelo `git diff --numstat`, incluindo o arquivo novo. [nao verificado]

| | Entraram | Teto |
|---|---:|---:|
| Produto | 156 | 160 |
| Testes | 260 | 260 | [nao verificado]

Leitura estática dos oito arquivos Python concluída. Suite, RED e mutantes aguardam certificação pelo Code. [nao verificado] [nao verificado]

## R-1 a R-14

| Regra | Entrega |
|---|---|
| R-1 | Recorte por `colaborador_ids` antes de `classificar_export`. RED com três situações. `app/folha/fora_da_folha.py:158`, `app/folha/tests/test_retrato_por_fato.py:106` |
| R-2 | Rodada por fato no escritor original. Lavra matinal preservada. `app/folha/management/commands/lavrar_retrato_folha.py:33` e `:183` |
| R-3 | `refeita_em` e `visto` gravados na linha. `app/folha/management/commands/lavrar_retrato_folha.py:89` e `:117` |
| R-4 | Comparação por contagem e carimbo do fechamento, lidos antes da montagem. `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:91` |
| R-5 | Fila viva ou conta vencida adiam a pessoa. `app/folha/management/commands/lavrar_retrato_folha.py:94` |
| R-6 | Descoberta em lote, uma consulta por fonte. A montagem conserva as leituras do juiz existente. `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:71` |
| R-7 | Rodada dentro da trava, nos múltiplos de cinco minutos, com teto de 150 e prioridade por antiguidade. Erros propagam ao consumidor. `app/chamados/management/commands/consumir_eventos_celula.py:21` e `:41`, `app/folha/management/commands/lavrar_retrato_folha.py:111` |
| R-8 | Empresas visíveis, competências da manhã e fotos existentes. `app/folha/management/commands/lavrar_retrato_folha.py:54` |
| R-9 | Montagem fora da transação. Releitura travada, proteção contra a manhã concorrente e substituição seletiva. `app/folha/management/commands/lavrar_retrato_folha.py:117` a `:131` |
| R-10 | Frescor por pessoa, com projeção dos carimbos diretamente do JSON. Mantidas as três consultas previstas. `app/folha/retrato_folha.py:1665` e `:1680` |
| R-11 | Carimbo adicional nas duas barras. Os números continuam derivados das linhas gravadas. `app/templates/folha/_gestao_barra.html:7`, `app/templates/folha/_retrato_barra.html:24`, `app/folha/views_gestao.py:285`, `app/folha/views_retrato.py:354` |
| R-12 | Uma linha de saída com pessoas, fotos, espera e duração. `app/folha/management/commands/lavrar_retrato_folha.py:135` |
| R-13 | Os três fatos sem registro seguem aguardando a manhã. Fontes autorizadas em `app/folha/management/commands/lavrar_retrato_folha.py:63` e `:71`. |
| R-14 | Quarto fato identificado no código — publicação da foto de pendências de HE, detalhada abaixo. `app/ponto/services/he_pendente_lavrado.py:253` |

## R-14 — mudança sem fato

A retenção encontrada no anexo x_5 decorre do portão de HE. Ele combina os minutos da foto de pendências com as decisões vigentes e publica `he_sem_decisao`. `app/folha/export.py:1204`, `:1212` e `:1222`.

**Quarto fato sem gatilho:** a publicação integral da foto de pendências de HE grava `MetricaSnapshot` independentemente do fechamento mensal. `app/ponto/services/he_pendente_lavrado.py:235` e `:253`.

A execução específica que alterou a pendência de 364 minutos não consta do anexo. [nao verificado]

## Oito defeitos a plantar

Todos os resultados abaixo são REDs esperados, pendentes de execução.

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| 1 | `app/folha/fora_da_folha.py:158` — `if f.colaborador_id in ids` | Retirar o filtro | `test_recorte_igual_a_foto_com_tres_situacoes`:106 |
| 2 | `app/folha/management/commands/lavrar_retrato_folha.py:92` — `if not mudou and not (cid in linhas and cid not in fechos):` | `if False:` | `test_sem_fato_nao_monta_nem_grava`:116 |
| 3 | Mesmo escritor, `:91` — `visto != anterior` | `visto['fechamento'] != anterior['fechamento']` | `test_fato_confirmado_depois_da_leitura_com_hora_anterior`:159 |
| 4 | Mesmo escritor, `:94` — guarda de fila e conta vencida | `if False:` | `test_conta_vencida_e_frescor_por_pessoa`:132, `test_evento_na_fila_espera_e_morto_nao_espera`:148 |
| 5 | Mesmo escritor, `:123` — `if atual.lavrado_em != foto.lavrado_em:` | `if False:` | `test_manha_no_meio_descarta_e_pendente_volta`:171 |
| 6 | Mesmo escritor, `:128` — cálculo de `pos` | `pos = len(linhas)` | `test_universo_pessoa_nova_e_pessoa_que_saiu`:185 |
| 7 | `app/folha/retrato_folha.py:1681` — comparação com o fechamento visto | Comparar apenas com `_lav` | `test_refeita_em_nao_substitui_o_fechamento_visto`, `app/folha/tests/test_frescor_do_retrato.py:165` |
| 8 | `app/chamados/management/commands/consumir_eventos_celula.py:41` — `if timezone.localtime(agora).minute % 5 == 0:` | `if True:` | `test_consumidor_aciona_na_borda_de_cinco_minutos`:228 |

Os demais REDs estão em `app/folha/tests/test_retrato_por_fato.py`. Suas mutações pontuais são retirar `[:150]` do escritor (`:111`), trocar `max` por `min` na hora das mudanças (`app/folha/views_retrato.py:215`), alargar a janela dos eventos ou introduzir leitura de fechamento por pessoa (`escritor:67` e `:86`).

**Perguntas de lei — 0.**

## 30/12 21:55 · sessao 5e07cbea2b9d · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 9 | fila 3 | proximo: corrigir a cobranca e integrar os lancadores | onde: bin/selos_pouso.py:104

**1. Itens do aval**

- **b)** Parcial. Há 61 registros, todos com `anota: true`. Selos ausentes do mapa rodam sempre. Dependências incompletas, conforme item 10. `bin/selos_pouso.json:1-760`, `bin/selos_pouso.py:59-75`.
- **c)** Parcial. Compara o topo com o ar, incluindo exclusões e renomeações. Falta considerar alterações intermediárias dos elos e todas as peças da porta. `bin/selos_pouso.py:6,40-48`.
- **d)** Cumprido no seletor. Inteira obrigatória quando ausente ou vencida há mais de sete dias. `bin/selos_pouso.py:53-56`.
- **e)** Parcial. Grava resultados e motivos, mas a cobrança aceita recibos incompletos em relação ao elo efetivo. `bin/selos_pouso.py:78-114`.
- **f)** Cumprido para vermelhos dos selos no pouso. O laço continua após cada falha. `bin/suite_impacto_host.sh:481-503`.
- **g)** Os 61 necessariamente rodam na primeira subida, pois `anota: true` obriga `roda=True`, mesmo quando `dispensaria=True`. Os dois e cinco comboios efetivamente verdes estão [nao verificado]. `bin/selos_pouso.py:74`, `bin/selos_pouso.json:1-760`.

**2. Comboio de três elos**

- Base original no ar, árvores dos elos na cadeia registrada, recibo verde do topo: elo 1 = 0, elo 2 = 0, elo 3 = 0. `bin/selos_pouso.py:44,111-113`.
- Documentos intercalados, mantendo igualdade fora de `app/docs/`: os três devolvem 0. `bin/selos_pouso.py:108-113`.
- Elo 1 já no ar, inclusive com SHA de merge diferente: elo 2 e elo 3 devolvem 0 pela equivalência da árvore da base. A cobrança também aceitaria o elo 1 novamente. `bin/selos_pouso.py:111-113`.

**3. Bloqueios**

- **B1 — Primeira subida sem cobrança.** O wrapper executa o juiz do HEAD anterior. Sem o seletor naquele HEAD, a cobrança simplesmente não acontece. Exigir o recibo da primeira subida no lançador antes de abrir o merge. `bin/hooks.sh:87-88`, `bin/commit_msg.sh:51-60`.
- **B2 — Lançadores incompatíveis.** x_6 roda a ocasião antiga e x_7 exige pelo menos 140 verdes. Depois da instalação do juiz, o primeiro caso fica sem recibo. Quando houver dispensas suficientes, o segundo recusa uma bateria legítima. Corrigir ambos e a chamada de `suite.sh`. `x_6_lancador_da_bateria.sh:25-27`, `x_7_lancador_do_pouso.sh:27-28`, `bin/suite.sh:269`.
- **B3 — Documentos.** Alterar um documento efetivamente vigiado depois da bateria conserva o recibo verde. Um merge exclusivamente documental sem recibo equivalente também é recusado. Exigir igualdade nos documentos vigiados e escrever a saída mediante nova prova da árvore documental. `bin/selos_pouso.py:108-114`.
- **B4 — Prova dos elos.** Se um elo altera uma dependência e o seguinte desfaz a alteração, o diff final pode dispensar seu selo. Um selo apagado no topo também desaparece da prova dos elos inferiores. Considerar as alterações e os selos de cada elo certificado. `bin/selos_pouso.py:32-34,43-44,70,111`.
- **B5 — Recibo velho.** Um recibo verde antigo continua aceito enquanto a base e a árvore coincidirem, inclusive após tentativa posterior cuja gravação falhou. Fixar validade e registrar tentativa sem certificação que invalide a anterior. `bin/selos_pouso.py:112`, `bin/suite_impacto_host.sh:494-498`.
- **B6 — Conferência insuficiente.** `verde()` aceita nomes excedentes, motivo composto apenas de espaços e ignora o tipo Git do selo. Exigir conjunto exato, motivo após `strip()` e entradas regulares. `bin/selos_pouso.py:31-34`.
- **B7 — Mapa envelhecido.** A impressão cobre somente o selo. Alterar um módulo que ele executa para importar outra dependência faz o selo rodar nessa ocasião, mas a dependência nova pode ser dispensada no comboio seguinte. Vincular também as fontes transitivas e incluir as portas omitidas. `bin/selos_pouso.py:6,63-74`.
- **B8 — Vermelho em anotação esquecido.** Uma mudança na impressão permite liberar novamente um selo anteriormente vermelho. O próprio teste exige isso. Manter a obrigação até nova prova expressamente aprovada. `bin/selos_pouso.py:68`, `bin/tests/test_selos_pouso.sh:89-93`.
- **B9 — Import tardio com base errada.** Uma obra inferior acrescenta símbolo ainda ausente no ar e a superior o importa tardiamente. A volta pode ficar verde. Usar o commit efetivamente implantado. `bin/volta_intermediaria.sh:71`, `bin/import_tardio_contra_o_ar.py:45-56,169-198`.

**4. Emergência e documentos**

- `git revert -m 1` comum passa pela nova guarda sem cobrança, pois ela exige `MERGE_HEAD`. Os demais juízes continuam aplicáveis. `bin/commit_msg.sh:25-36,52-60`.
- Merge de documentos depende de recibo equivalente. Quando falta, `cobra` devolve 1. A saída própria para esse caso está [nao verificado]. `bin/selos_pouso.py:108-114`.

**5. Chamadas e leitores**

- `--somente-host <cópia>` conserva a execução antiga e sai antes de gravar recibo. x_6 precisa encaminhar `--pouso`. `bin/suite_impacto_host.sh:479`, `x_6_lancador_da_bateria.sh:25`.
- `suite.sh --volta ... --motivo "pouso OBRA"` precisa encaminhar a mesma ocasião. A volta completa com motivo pouso já o faz. `bin/suite.sh:266-269`, `bin/volta_intermediaria.sh:83`.
- x_6 procura qualquer contagem positiva e grava o retorno real. A linha verde pode aparecer em `r.rc` vermelho, mas o rc permanece vermelho. `x_6_lancador_da_bateria.sh:25-27`. [nao verificado]
- x_7 exige rc 0, censo integral e 140 verdes. Recusa dispensas legítimas abaixo desse mínimo. `x_7_lancador_do_pouso.sh:27-28`.
- `host_integral` exige rc verde da etapa, censo e total integral. Dispensas impedem renovar aquela prova, corretamente. `bin/tests/test_censo_antes_da_vaga.sh:242-267,325`.
- Os testes da porta antiga verificam a contagem e o diagnóstico. O pouso possui teste separado com o novo resumo. `bin/tests/test_suite_impacto.py:791-802,1118`, `bin/tests/test_suite_impacto_host_mundo.sh:454-456`.
- A última linha do pouso agora é `SELOS POUSO`. Outros leitores externos estão [nao verificado]. `bin/suite_impacto_host.sh:501-503`.

**6. Isolamento e tempo**

- **F1:** O MUNDO continua coletado uma vez e montado somente para leitura. Os tetos de 300/420 segundos e descontos permanecem. Cada selo ganha `/tmp`, `/run`, processos e montagem próprios. Resíduos desses espaços deixam de atravessar selos. O acréscimo de tempo por selo e dependências reais entre selos estão [nao verificado]. `bin/suite_impacto_host.sh:23-42,214-246,420-483`.

**7. Selos entre elos**

- Selo novo no topo tem execução obrigatória. Selo apagado no topo pode faltar na prova do elo inferior. Atalho no topo dá vermelho, mas atalho existente apenas num elo inferior pode escapar da conferência feita sobre o topo. `bin/selos_pouso.py:31-34,63-75,111`, `bin/suite_impacto_host.sh:24-27`.

**8. Import tardio**

- A base empilhada também pode produzir falso vermelho se removeu um símbolo que ainda existe no ar. O conferente examina todos os imports tardios da candidata. `bin/import_tardio_contra_o_ar.py:141-198`.
- Rc 1 dá `VOLTA_VERMELHA`. Rc 2 ou outro não zero dá `VOLTA_INFRA`, rc 71, salvo vermelho de outra etapa. Conferente ausente gera aviso. `bin/volta_intermediaria.sh:68-74,95-103`.
- **F2:** Exclusão isolada de `.py` pode pular o conferente porque `PY` inclui somente arquivos ainda existentes. `bin/volta_intermediaria.sh:50-55,68`.

**9. Recibos e falhas**

- JSON ilegível ou pasta com acesso recusado produzem rc 1 na cobrança. Pasta ausente também termina em recusa. `bin/selos_pouso.py:22-27,114,124-125`.
- Relógio atrasado pode fazer o recibo mais recente parecer futuro e recusar. Após acertar o relógio, uma tentativa vermelha com horário inferior ao verde anterior pode perder a precedência. `bin/selos_pouso.py:27,112`.
- Dois recibos no mesmo segundo têm nomes distintos por microssegundos e arquivo temporário. Empate de horário exato carece de desempate definido. `bin/selos_pouso.py:27,98-101`.

**10. Cinco selos examinados**

- `medicao_de_cron_nao_expira` importa o pacote `config`, cujo `__init__.py` falta no mapa. `bin/tests/test_medicao_de_cron_nao_expira.sh:117-118`, `bin/selos_pouso.json:414-423`.
- `pista_admissao` lê também `/proc`, incluindo identidade do boot e dos processos. São dependências do ambiente. `bin/tests/test_pista_admissao.sh:247-275`, `bin/selos_pouso.json:458-469`.
- `suite_pista_c16` lê histórico Git nos modos RED opcionais. Essa dependência não está representada. `bin/tests/test_suite_pista_c16.sh:286-311`, `bin/selos_pouso.json:661-669`.
- `suite_pouso_na_pista` também lê objetos históricos nos RED opcionais. `bin/tests/test_suite_pouso_na_pista.sh:1003-1110`, `bin/selos_pouso.json:671-679`.
- `placar_grade` admite fonte externa pelo ambiente `GRADE_MESTRA`. Dependência versionada adicional na execução padrão [nao verificado]. `bin/tests/test_placar_grade.sh:6-11`, `bin/selos_pouso.json:482-494`.

**11. Seis defeitos silenciosos fora das provas entregues**

- Primeira subida sem juiz, B1. Docs vigiados alterados após a bateria, B3. Dependência desfeita entre elos, B4. Recibo antigo após tentativa sem gravação, B5. Motivo só com espaços, B6. Import disponível somente no elo inferior, B9. Os testes usam casos mais estreitos e dublês da cobrança e do conferente. `bin/tests/test_selos_pouso.sh:72-93`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:149-154`, `bin/tests/test_volta_intermediaria_rc.sh:145-164`.

**12. Tetos e entregas**

- Pelo patch raspado, ferramenta **199/200** e teste **199/200**, contando somente acréscimos e excluindo o mapa. A conferência contra o diff Git real está [nao verificado], pois a cópia não dispõe dos metadados Git. [nao verificado]
- **F3:** Falha na preparação do MUNDO pode encerrar a bateria antes do laço. Falha de gravação também pode trocar vermelho por infra. Preservar o diagnóstico agregado. `bin/suite_impacto_host.sh:422-425,496`.
- O patch fornecido não mostra alteração de produto, deploy, pista, Docker ou rotina nova. Bateria integral, certificação oficial e aprovação final estão [nao verificado]. `x_5_mudanca.patch`, `x_4_entregas.md`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 21:49 · sessao 1014941a6bad · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 8 | proximo: corrigir os quatro casos e acrescentar REDs | onde: app/ponto/calculador/pausa_janela.py:21

### 1. Conferência dos números

- **01:** 364 + 290 = 654 trabalhados; 654 − 3 = 651 na base. Correto. L-097, Art. 71 §2. `app/ponto/tests/test_o280_bateria_da_lei.py:6627`
- **08:** 570 − 30 = 540 trabalhados; 540 − 20 = 520 na base. Correto para o contrato P-6, que distingue trabalho factual da base. `app/ponto/tests/test_o280_bateria_da_lei.py:6634`
- **13:** 241 − 60 = 181. Correto. Acima de quatro horas desconta-se a duração declarada. `app/docs/CORTES.md:983`
- **16:** 621 trabalhados, 20 de extra declarada, 61 fora da janela, base 560. Teto de 60 excedido. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6648`
- **19:** 733 + 11 = 744; base 720; fora 9 + 4 + 11 = 24. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6652`
- **20:** 60 trabalhados integralmente antes do marco, base zero. Correto. `app/ponto/tests/test_o280_bateria_da_lei.py:6653`
- **21:** duas pontas distantes mais de 180 minutos, 500 min 50,412 s integralmente na base. Uma ponta distante, 780 factuais, 540 na base. Ambos corretos. `app/docs/LEIS.md:118` e `app/ponto/tests/test_o280_bateria_da_lei.py:6654`

### 2. Decisões P-1 a P-11

- P-1. Atendida. Porta em memória e decisão carregada em lote. `app/ponto/calculador/dia_e_pares.py:85`
- P-2. Atendida. Soma delegada às duas autoridades. `app/ponto/calculador/pausa_janela.py:24`
- P-3. Parcial. Perde trabalho fechado dentro de bloco aberto. `app/ponto/calculador/pausa_janela.py:21`
- P-4. Parcial. Guarda da duração indenizável contraria corte posterior. `app/ponto/calculador/pausa_janela.py:77`
- P-5. Atendida na aritmética. Falha transacional na fila. `app/ponto/calculador/dia_e_pares.py:90`
- P-6. Atendida para blocos fechados. `app/ponto/calculador/pausa_janela.py:103`
- P-7. Atendida quando ambas as pontas existem. `app/ponto/calculador/pausa_janela.py:62`
- P-8. Parcial. Escala incerta pode liberar integralmente uma folga. `app/ponto/calculador/pausa_janela.py:68`
- P-9. Atendida. `app/ponto/management/commands/diff_calculador.py:75`
- P-10. Atendida no patch fornecido. `x_1_fatia.patch:1` [nao verificado] contra a base Git.
- P-11. Nenhum juiz novo registrado. Execução do censo [nao verificado]. `app/core/medida_turno_do_par.py:197`

### Bloqueios

**B1. Parte fechada perdida.** Bloco aberto E08:00, S12:00, E13:00, com pausa marcada. A fatia 2 entrega 240 minutos fechados, mas `_medir` devolve zero pela ausência de saída. Usar os pares fechados já julgados, conservando a pendência. `app/ponto/calculador/dia_e_pares.py:51`, `app/ponto/calculador/pausa_janela.py:21`, `app/docs/CORTES.md:1044`.

**B2. Duração com marca indenizável.** Repetir caso 13 com `intervalo_indenizavel=True`: devolve 241, deveria devolver 181 e registrar pergunta. Corrigir a guarda da duração. `app/ponto/calculador/pausa_janela.py:77`, `app/docs/CORTES.md:1047`.

**B3. Desconto no bloco noturno.** Escala 03–10, blocos 03–05 e 06–10, duração declarada 60. O código devolve líquidos 60 e 240. Pelo corte, devem ser 120 e 180, descontando primeiro do trecho diurno da base. Corrigir a distribuição. `app/ponto/calculador/pausa_janela.py:116`, `app/docs/CORTES.md:1044`.

**B4. Folga liberada silenciosamente.** Caso 22 com classificação `(False, False, False)` e decisão vazia entrega base 240 sem pendência. Registrar a incerteza e preservar o bloqueio da folga comum. `app/ponto/calculador/pausa_janela.py:56`, `app/ponto/calculador/pausa_janela.py:68`, `app/docs/LEIS.md:117`.

### 3 a 10. Contratos e fronteiras

- **3.** As somas fecham algebricamente. Exemplo, escala 12–15, blocos 07–10 e 10:30–12:30, duração 60. Inicialmente 300 = 30 base + 270 fora. Após desconto, 240 = 0 base + 240 fora. Cada desconto reduz igualmente o total e sua parcela. `app/ponto/calculador/pausa_janela.py:118`
- **4.** L-032 e o corte de jornada acima de quatro horas sustentam a duração declarada. A dispensa específica da célula fechada carece de confirmação [nao verificado]. Havendo desconto, sai a pendência de duração sem instante. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:983`, `app/ponto/calculador/pausa_janela.py:120`
- **5.** ATA e DNA são lidos. Os papéis são dicionários novos. O cache da relação geradora é preenchido na cópia. Nenhuma alteração dos campos JSON identificada. Sem consulta por dia nesse caminho. `app/ponto/juiz_batida.py:109`, `app/ponto/juiz_batida.py:211`, `app/ponto/juiz_batida.py:261`
- **6. Fila 1.** Uma falha SQL pode invalidar a transação externa. Isolar a consulta em `atomic()` com savepoint e capturar fora dele. `app/ponto/calculador/dia_e_pares.py:85`, `app/core/observ.py:130`
- **6. Fila 2.** Pendências do dia reaparecem em cada bloco e na saída principal. Consolidar a apresentação pelo identificador da ocorrência. `app/ponto/calculador/pausa_janela.py:53`, `app/ponto/management/commands/diff_calculador.py:76`
- **7.** Último bloco aberto deixa marco do dia vazio e L-084 sem confirmação. Pausa batida do primeiro bloco continua descontada; presumida fica suspensa. Correto para P-4 e L-088, ressalvado B1. `app/ponto/calculador/pausa_janela.py:60`
- **8.** Pela L-085, bloco iniciado no último dia entra inteiro; iniciado na véspera do começo fica fora. O filtro usa `data_turno`, inclusive para decisões. `app/ponto/calculador/dia_e_pares.py:37`, `app/ponto/calculador/dia_e_pares.py:87`
- **9.** Os cinco campos antigos permanecem nas mesmas posições e nomes. Desempacotamento em cinco variáveis quebraria, mas nenhum leitor assim foi encontrado. `app/ponto/calculador/dia_e_pares.py:12`
- **10.** O modo V3 imprime PKs, instantes, valores e pendências. Nenhum nome ou CPF identificado. `app/ponto/management/commands/diff_calculador.py:76`

### 11. Cinco mutantes silenciosos adicionais

Morte dos cinco [nao verificado].

- Fila 3. Zerar `pausa_devida` quando a fonte for duração declarada. `app/ponto/calculador/pausa_janela.py:111`
- Fila 4. Trocar a fonte da duração por `sem pausa julgada`, mantendo os minutos. `app/ponto/calculador/pausa_janela.py:89`
- Fila 5. Publicar `None` no campo decisão quando houver recusa. `app/ponto/calculador/pausa_janela.py:111`
- Fila 6. Retirar a pendência `HE fora da janela`. `app/ponto/calculador/pausa_janela.py:108`
- Fila 7. Retirar a pendência L-084, preservando seus efeitos numéricos. `app/ponto/calculador/pausa_janela.py:65`

### 12. Teto e prova

- Produto **150/150**. Teste **140/140**, pelas inserções do patch fornecido. Medição Git independente [nao verificado]. [nao verificado]
- Fila 8. Falta identificar nominalmente os casos guardados da DIA omitidos por cadastro incompleto. `app/docs/CORTES.md:3876` [nao verificado] quanto ao cadastro desses casos.
- Prova dos 26 mutantes relatada em x_4. Consultas reais, suíte e identidade dos valores pagos [nao verificado]. [nao verificado]
- Pergunta 1. Duração sem célula pode dispensar a prova de fechamento? Recomendo exigir fechamento julgado e ausência de marca em dúvida antes do desconto. `app/ponto/calculador/pausa_janela.py:81`

PERGUNTAS DE LEI: 1

## 30/12 21:46 · sessao 4f0fd41098e4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 4 | proximo: dossie e RED no mesmo construtor | onde: CLAUDE.md:175 [nao verificado]

- A fonte única respeita a LEI-AKITA e a troca do emoji cumpre a L10. CLAUDE.md:11; app/docs/LEIS-UI.md:121.
- Observação 1. Conferir família igual à do corpo e tamanho das pílulas de 11 px, conforme x_2. O corpo tem 13 px. app/static/css/hasner-ponto.css:50.
- Observação 2. O botão Painel Situacional também é compartilhado por Vincular e Painel Operacional. app/templates/colaboradores/vincular.html:27; app/templates/core/painel_operacional.html:139.
- Observação 3. O selo de navegador deve cobrir as duas cascas. .claude/skills/front-ui/SKILL.md:16.
- Observação 4. Registro dos dois avais no commit e aparência efetiva em produção [nao verificado]. Conferência feita pelos anexos colados. [nao verificado]

## 30/12 21:43 · sessao bbd07e33733b · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: conferencia do Code e APROVA-DIFF do opus | onde: bin/volta_intermediaria.sh:67

### Decisões cumpridas

- **V-1** — Conferente em paralelo com a suíte, condicionado à volta do meio e a `.py` tocado. `bin/volta_intermediaria.sh:68-95`
- **V-2** — Retorno 1 vence a infra, demais retornos não zero dão 71, com `tardio_rc` no log. `bin/volta_intermediaria.sh:95-103`
- **V-3** — Conferente ausente gera aviso e preserva o retorno da volta. `bin/volta_intermediaria.sh:67-69`
- **V-4** — A acompanha a decisão. B e C preservados. `bin/tests/test_volta_intermediaria_rc.sh:116,165,171`
- **V-5** — Cabeçalho atualizado. `bin/volta_intermediaria.sh:3`
- **S-1** — Comparação da impressão removida. Existência dos caminhos, 61 registros e anotação preservadas. `bin/tests/test_selos_pouso.sh:105-107`
- **S-2** — SHA256 atualizado e conferido. `bin/selos_pouso.json:756`

### Teto

| Arquivo | Linhas acrescentadas |
|---|---:|
| `bin/volta_intermediaria.sh:3` | 14 |
| `bin/selos_pouso.json:756` | 1 |
| `bin/tests/test_volta_intermediaria_rc.sh:116` | 3 |
| `bin/tests/test_selos_pouso.sh:107` | 1 |

**Ferramenta 15/15. Testes 4/4.** [nao verificado]

### Execuções locais

- RED na base, rc 1. Os três casos novos falharam pela ausência da chamada ao conferente. `bin/tests/test_volta_intermediaria_rc.sh:164`
- Após a cura, os dois selos retornaram 0. `bin/tests/test_volta_intermediaria_rc.sh:177`, `bin/tests/test_selos_pouso.sh:108`

### Quatro defeitos plantados em cópias temporárias

| Defeito | Caso que caiu |
|---|---|
| Pular o conferente | 0:0, pela ausência da chamada |
| Descartar seu retorno | 1:1 e 2:71 |
| Classificar infra como vermelho | 2:71 |
| Restaurar a comparação da impressão | Registro com SHA256 divergente |

Os quatro testes mutantados retornaram 1. `bin/tests/test_volta_intermediaria_rc.sh:164`, `bin/tests/test_selos_pouso.sh:107`

Diff entregue na cópia, com HEAD na base solicitada. Certificação pelo Code, bateria inteira e revisão final do opus pendentes [nao verificado].

_8988 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
