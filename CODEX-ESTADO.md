# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 19:42** · publicado em **19/12/2026 19:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 19:42 · sessao 9ac5ce2cee3b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | fatias prontas 6 de 6 | perguntas de lei: 0 | proximo: pousar dna1, abrir JANELAS pelo x_3 e seguir para DISPUTA-EMISSAO | onde: app/docs/CORTES.md:834-839

## 1. Delimitação da fila

Dos 16 sítios externos do censo, nove precisam dos seis dossiês abaixo. Os outros sete têm destino definido pelos anexos anteriores.

| Sítios | Destino |
|---|---|
| 8 | PROPOSITOR, prop4 e dna1. Baixa pendente no rebase informado em `x_5_proximo.txt:1`. |
| 5 e 11 | Cura conjunta desenhada em x_2. `app/ponto/calculador/nucleo.py:141`, `app/ponto/services/dia_pago.py:132`. |
| 6 | Retirada na APOSENTA-ORACULO, desenhada em x_2. `app/docs/BACKLOG.md:2925`. |
| 7, 15 e 16 | Separação das perguntas civil e de jornada, desenhada em x_3. `app/ponto/janelas.py:96`, `app/ponto/services/fechamento.py:1958`. |
| 1–4, 9, 10, 12–14 | Dossiês desta entrega. |

**Correção de ordem importante.** O aval MOTOR-VIRA-FATIA-V4 substituiu o caminho do comboio presente nos desenhos anteriores. A INTERVALO pousa sozinha. A MOTOR tornou-se fatia da própria DIA, com entrada única do juiz para espelho, fechamento e C9 antecedendo os 14 sítios do motor. Os seis desenhos anteriores continuam válidos. (`app/docs/CORTES.md:834-839`, `app/docs/BACKLOG.md:1929,2553,2923`)

A cópia examinada ainda contém o filtro civil e a leitura do template vivo no PROPOSITOR. O estado posterior de prop4/dna1 é o informado em x_4 e x_5. Seu conteúdo efetivamente commitado e o pouso [nao verificado]. (`app/ponto/propositor.py:341-368`)

### Contratos comuns aos seis construtores

- L-002, L-020, L-025 e L-085 regem, respectivamente, leitura da autoridade, DNA congelado, universo apurável e dia da jornada. (`app/docs/LEIS.md:60,71,76,119`)
- A PK identifica a marca. O juiz devolve também o dia da marca viva sem turno reclamante. (`app/ponto/turnos.py:3027-3054,3105-3114`)
- Falta de resposta exige declaração de desconhecimento quando o leitor depende dela. A lavra de dinheiro exige cobertura íntegra. (`app/docs/LEIS.md:60,115,119`)
- Todo pouso destas fatias é **MÃO ÚNICA**, inclusive DISPUTA e ESCALA, pela alteração da catraca em `ponto/tests`. Exige RED, contraexemplo, mutantes, conferência e opus final. (`CLAUDE.md:159-174`) [nao verificado]
- A baixa deve ocorrer no mesmo commit nas duas catracas. J registra expressões individuais por escopo e ordinal. B1 registra funções e quantidades de ocorrências. (`app/ponto/tests/test_contract_no_batida_date.py:391-456`, `app/core/tests/test_medida_turno_do_par.py:518-550`)
- Em cada fatia, matar também os mutantes estruturais de ocorrência nova, registro obsoleto e baixa antecipada. (`app/ponto/tests/test_contract_no_batida_date.py:439-456`, `app/core/tests/test_medida_turno_do_par.py:564-607`)
- A medida de impacto deve partir da base já pousada, com GRAVADO, HOJE e NOVO, pelo escritor real. A certificação vem dos casos pela regra. Competência exportada permanece protegida. (`app/ponto/services/diff_frota.py:4-12,45-99`, `CLAUDE.md:34-46`, `app/docs/LEIS.md:127`)

Os REDs seguintes são especificações para reprodução pelas portas reais. Execução, mortes de mutantes, consultas medidas e impacto contemporâneo em produção [nao verificado].

---

## 2. DISPUTA-EMISSAO — sítios 1 e 2

### 2.1. Fato

`_orfao_resolvido_cross_meianoite` responde se o turno denunciado pelo chamado foi fechado na virada. Os dias civis da entrada e saída constituem hoje seu predicado. O juiz já entrega `data_turno`, `cross_meianoite`, estado e composição do turno. (`app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/turnos.py:319-331`)

### 2.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Escritor da resposta de turno | `app/ponto/turnos.py:255-331,1864-1878` | Dia da jornada, estado e instantes das pontas. |
| Dia de referência do chamado | `app/chamados/juizes.py:90` | Dia do fato. |
| Predicado de resolução | `app/chamados/services/disputa_emissao.py:786-814` | Booleano sobre o turno denunciado. |
| Causa de impedimento da cobrança | `app/chamados/services/disputa_emissao.py:845-894` | Motivo de exclusão da fábrica. |
| Emissores | `app/chamados/services/disputa_emissao.py:1180-1237` | Regularização e perguntas. |
| Ações administrativas | `app/chamados/services/acoes_disputa.py:226` | Consumo do motivo. |
| Painel | `app/chamados/services/pergunta_no_app.py:38,176` | Causa apresentada. |
| Alertas | `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/detectar_ausencias.py:815`, `app/ponto/management/commands/processar_alertas_avancados.py:189` | Consumo da decisão de cobrança. |

### 2.3. Decisões

1. Reconhecer a resolução quando o turno fechado tiver `data_turno` igual à referência e `cross_meianoite` verdadeiro. L-085 e L-002. (`app/docs/LEIS.md:119,60`, `app/ponto/turnos.py:329-331`)
2. Reaproveitar o turno já carregado. A cura exige zero consulta adicional para ler esses atributos. (`app/chamados/services/disputa_emissao.py:802-813`)
3. Conservar exigência das duas pontas, limite de 26 horas, tratamento da referência inválida e precedência dos marcos nomeados pela ata. (`app/chamados/services/disputa_emissao.py:792-813,817-882`)
4. Retirar as duas derivações civis e eventual import que perder finalidade, pela L-111. (`app/docs/LEIS.md:139`, `app/chamados/services/disputa_emissao.py:810-811`)

Perguntas de lei — **0**. (`app/docs/LEIS.md:60,119`)

### 2.4. Recorte do brief

- `app/chamados/services/disputa_emissao.py:786-894,1180-1237`
- `app/ponto/turnos.py:255-331,1864-1878`
- `app/chamados/juizes.py:90`
- Leitores e testes indicados neste dossiê. [nao verificado]

### 2.5. Casos RED

| Cadastro e batidas | Resposta da regra | Falha atual |
|---|---|---|
| D 23:50–D+1 07:50, E00:02/S07:50 em D+1. Referência D. | Turno D fechado na virada. | As duas datas civis iguais produzem falso. |
| D 19:00–D+1 07:00, E19:00/S07:00. Referência D+1. | Falso para D+1. O par resolveu D. | O predicado aceita também a referência D+1. |
| D 22:00–06:00, pausa 00:30–01:30, saída final ausente. | Turno permanece aberto. | Controle contra reconhecer a pausa como fechamento. |

Fundamentos em `app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123,137-148`, `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`.

### 2.6. Mutantes, testes e baixas [nao verificado]

| Mutante | Controle |
|---|---|
| Restaurar comparação civil E/S. | Primeiro RED. |
| Absolver também D+1. | Segundo RED. |
| Aceitar turno aberto ou diurno. | Terceiro caso e controles de virada. |
| Suprimir limite de duração ou precedência da ata. | Casos adversariais da fábrica. |

Preservar `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/chamados/tests/test_c5_fabrica.py:33-41`, `app/chamados/tests/test_pergunta_no_app_causas.py:33-53`.

- **J −2:** retirar registros de `app/ponto/tests/test_contract_no_batida_date.py:173-174`.
- **Turno do par:** retirar a identidade B1 de `_orfao_resolvido_cross_meianoite` e suas duas ocorrências. (`app/core/tests/test_medida_turno_do_par.py:202,260`)

### 2.7. Mão e abertura

**MÃO ÚNICA.** Arquivos a escrever `disputa_emissao.py`, testes da fábrica e ambas as catracas. (`CLAUDE.md:159-174`) [nao verificado]

O censo x_1 informa conflito com COMPETENCIA-PAGA e possível interseção com ORFAS-VOLTOU. As obras constam em `app/docs/BACKLOG.md:2546,2261`. Ocupação efetiva de `disputa_emissao.py` após dna1 [nao verificado].

**Portão:** liberação dos selos, arquivo próprio livre e prova de que os chamados dos dois dias recebem as respectivas decisões. (`app/chamados/services/disputa_emissao.py:879-894`, `app/core/tests/test_medida_turno_do_par.py:518-550`)

---

## 3. ESCALA-UTILS — sítio 3

### 3.1. Fato

A pergunta é em qual linha da grade deve aparecer uma marca ainda não consumida. `locs[_k][0].date()` determina hoje a linha pela data civil. A resposta deve vir do mapa por PK do juiz que julgou os turnos daquela montagem. (`app/escala/utils.py:1960-1983`, `app/ponto/turnos.py:3027-3054`)

### 3.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Carga das marcas | `app/escala/utils.py:1452-1466,1536-1544` | Instante, tipo e identidade da marca. |
| Pré-passagem do juiz | `app/escala/utils.py:1582-1604` | Turnos julgados. |
| Escritor do mapa de dias | `app/ponto/turnos.py:3105-3114,3220-3235` | Dia do turno por PK. |
| Destino da sobra | `app/escala/utils.py:1960-2001` | Linha, intervalo ou órfã. |
| Ata da montagem e passagem final | `app/escala/utils.py:2013-2049` | Composição oferecida ao juiz. |
| Reconciliação de ponta e sobra | `app/escala/utils.py:2070-2197` | Destino da ocorrência. |
| Razões das sobras | `app/escala/utils.py:1028-1059,2229-2232` | Identificação da ocorrência. |
| Lavra do cartório | `app/ponto/services/cartorio.py:763-811,1361-1385,1616-1623,2192` | Ata e veredito da célula. |
| Vigia de divergência | `app/ponto/services/vigia_pareador_celula.py:69-114` | Concordância entre ata e turno. |

Os demais leitores incluem espelho, PDF, calendário, fechamento e exportação. (`app/ponto/services/espelho.py:512`, `app/relatorios/pdf_espelho.py:280`, `app/colaboradores/services/calendario.py:437-449`, `app/ponto/services/fechamento.py:600`, `app/folha/export.py:1482`)

### 3.3. Decisões

1. Transportar o mapa por PK produzido pela mesma passagem que fornece `_turnos_pre`. O carregador já retorna `(turnos, dias)`. As interfaces atuais descartam o mapa ao retornar somente os turnos. (`app/ponto/turnos.py:1864-1878,3140-3235,3363-3372`)
2. Usar a resposta do juiz para o destino de cada sobra, preservando multiplicidade e consumo único. A marca sem reclamante continua com o dia que T1 lhe atribuiu. L-085. (`app/ponto/turnos.py:3030-3054,3105-3114`, `app/escala/utils.py:1962-1983`, `app/docs/LEIS.md:119`)
3. Oferecer a ata da montagem corrente à passagem final e transportar também seu mapa. Grade, realizado e ata lavrada precisam concordar. Provar convergência e idempotência das duas passagens. L-020 e L-099. (`app/escala/utils.py:2013-2049,2198-2232`, `app/docs/LEIS.md:71,124`)
4. A reconciliação posterior também precisa migrar. Atualmente procura a saída órfã pela aritmética do dia seguinte. Localizar a ocorrência por identidade e linha julgada, conservando as guardas de pontas, marco apagado e cadastro. (`app/escala/utils.py:2070-2197`, `app/docs/LEIS.md:118,158`)
5. Preservar a distinção entre exibição crua e apuração. O cartório já fornece o universo apurável. A projeção das retratadas para exibição pertence à autoridade existente. L-025. (`app/ponto/services/cartorio.py:1361-1379`, `app/ponto/turnos.py:3117-3139`, `app/docs/LEIS.md:76`)
6. Adaptar o vigia à localização da sobra na linha julgada, conservando sua capacidade de denunciar divergências das atas históricas. (`app/ponto/services/vigia_pareador_celula.py:69-114`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`)
7. Falta de PK no mapa exige declaração de cobertura incompleta antes da lavra. O mecanismo concreto de recusa disponível nesta montagem [nao verificado]. (`app/docs/LEIS.md:60,115,119`)

**Achado:** a troca isolada de `:1965` deixaria a reconciliação dependente da antiga localização da sobra. O recorte inclui seus consumidores imediatos. (`app/escala/utils.py:2102-2128,2145-2158`)

Perguntas de lei — **0**. A convergência das passagens é obrigação de implementação definida pelas L-002, L-020 e L-085. (`app/docs/LEIS.md:60,71,119`)

### 3.4. Recorte do brief

- `app/escala/utils.py:666-717,1028-1059,1405-1466,1536-1604,1733-1780,1849-1900,1950-2001,2013-2049,2070-2197,2198-2232,2484-2504`
- `app/ponto/turnos.py:1864-1878,3027-3054,3105-3139,3140-3235,3363-3372`
- `app/ponto/services/vigia_pareador_celula.py:69-114`
- Trechos do cartório, leitores e testes enumerados neste dossiê. [nao verificado]

### 3.5. Casos RED

| Cadastro e batidas | Resposta e falha atual |
|---|---|
| D 23:50–07:50 sem pausa fixa. E00:02/S08:00 em D+1. Grade de um dia, D, com `tol_min=1` e carga do pad. | Confirmar que o juiz reclama ambas para D e que a S sobrou na montagem. Hoje a saída pode desaparecer porque D+1 está fora de `_idx_por_data`. Deve ocupar D uma vez, como ponta se admitida pelas guardas ou como sobra. |
| Dois plantões D e D+1, E/S de 00:02–07:50 e 00:10–07:50 nas respectivas madrugadas seguintes. | As sobras reclamadas pertencem a D e D+1. Matar deslocamento de ambas pela data civil. |
| Plantão 21:00–06:00, S09:00 de D+1 sem entrada. | A marca sem reclamante permanece D+1. Controle contra puxar indiscriminadamente as madrugadas à véspera. |
| Duas marcas coincidentes. | Ambas as identidades e respectivas razões permanecem presentes. |
| Duas montagens/lavras sucessivas dos mesmos fatos. | Mesmas atribuições, ata e minutos. |

Fundamentos em `app/escala/utils.py:666-717,1849-1852,1962-1983,2070-2197`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/escala/tests/test_razao_sobra_fonte.py:101-131`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`. Reivindicação integral do primeiro RED e passagem efetiva pelo ramo de sobra [nao verificado].

### 3.6. Mutantes, testes e baixas [nao verificado]

Matar destino civil, identificação por timestamp, perda da marca na borda, leitura de mapa incompatível com a ata corrente, reconciliação fixa em D+1, perda de identidade das sobras e inclusão de retratadas na apuração. (`app/escala/utils.py:1452-1466,1962-2049,2070-2197`, `app/ponto/turnos.py:2992-3054`)

Controles existentes:

- `app/escala/tests/test_razao_sobra_fonte.py:87-131`
- `app/escala/tests/test_saida_valida_vira_orfa.py:80-165`
- `app/ponto/tests/test_bateria_lavratura.py:501-557,633-691`
- `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`
- `app/escala/tests/test_cobertura_parcial_periodo.py:342-350`
- `app/escala/tests/test_grade_fuzz.py:75-110`
- `app/ponto/tests/test_vigia_pareador_celula.py:77-88`

**Baixas**

- J −1, registro `locs[_k][0].date()`. (`app/ponto/tests/test_contract_no_batida_date.py:238`)
- B1 de `montar_grade_prevista_periodo_por_turno` de cinco para quatro ocorrências, mantendo a identidade da função e as projeções físicas restantes. (`app/core/tests/test_medida_turno_do_par.py:210,268`)

### 3.7. Mão e abertura

**MÃO ÚNICA.** Arquivos previstos `escala/utils.py`, interfaces de `turnos.py`, vigia, testes e catracas. (`CLAUDE.md:159-174`)

x_1 identifica `escala/utils.py` em ABONO-LE-O-CATALOGO. Há também interseção potencial em `turnos.py` com a entrada única da própria DIA. (`app/docs/BACKLOG.md:2326`, `app/docs/CORTES.md:834-838`) Disponibilidade efetiva [nao verificado].

**Portão:** liberação dos arquivos, demonstração da concordância entre as passagens e preservação da lavra histórica. (`app/escala/utils.py:2013-2049`, `app/docs/LEIS.md:71,127`)

---

## 4. FOLHA-EXPORT — sítio 4

### 4.1. Fato

`dias_ferias_com_batida` responde se há marca física apurável em férias agendadas dentro da competência. A autoridade do agendamento é `ferias_na_janela`. A resposta sobre o dia da jornada já sai de `dia_das_batidas`, em campo próprio. (`app/folha/export.py:478-530`, `app/ferias/services.py:49-67`)

**Achado que resolve o desenho.** Existe controle explícito da virada exigindo retenção pela data física de 07/11 e endereço de Calendário em 06/11. A lei específica está selada. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:9-11,76-85`)

### 4.2. Leitores e escritores

| Papel | Endereço | Significado |
|---|---|---|
| Agendamento | `app/ferias/services.py:273,588` | Datas administrativas. |
| Registro da marca | `app/ponto/registro_batida.py:171-283` | Instante e PK. |
| Cruzamento férias × marca | `app/folha/export.py:501-524` | Datas civis. |
| Mapa de turnos das marcas retidas | `app/folha/export.py:526-530` | Dia da jornada por PK. |
| Classificação do TXT | `app/folha/export.py:910-911,999-1010` | Retenção e endereço do turno. |
| Contagem de dias retidos | `app/folha/fora_da_folha.py:181-188` | Dias civis. |
| Publicação da ação | `app/folha/fora_da_folha.py:230-235,301-315` | Dia do turno. |
| Lavra do retrato | `app/folha/retrato_folha.py:1335-1369` | Ambos os campos. |
| Endereço no retrato | `app/folha/portas_retencao.py:170-198,269-279` | Turnos publicados. |

### 4.3. Decisões

1. Conservar a retenção por presença física em férias vigentes. (`app/folha/tests/test_ferias_com_batida.py:8-21`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)
2. Aplicar L-085 ao endereço da jornada, inclusive quando anterior ao intervalo civil das férias. (`app/docs/LEIS.md:119`, `app/folha/export.py:526-530`)
3. Preservar as exclusões de férias canceladas, marcas retratadas e fatos externos à competência. (`app/docs/LEIS.md:76`, `app/folha/export.py:489-524`)
4. Provar que a retenção civil subsiste quando falta a resposta de turno, deixando a ação diária sem endereço conhecido. O leitor já trata a ausência desse campo mediante conjunto vazio. (`app/folha/export.py:528-530,1009`, `app/folha/portas_retencao.py:170-198`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`)
5. Após a prova integrada, reclassificar J→P. A expressão civil participa da guarda física e o código já publica o dia julgado separadamente. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

Perguntas de lei — **0**. O controle específico responde à hipótese discriminante levantada em x_1. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)

### 4.4. Recorte do brief

- `app/folha/export.py:478-531,870-911,990-1010`
- `app/ferias/services.py:49-67`
- `app/ponto/turnos.py:2992-3062`
- `app/folha/fora_da_folha.py:181-188,228-236,301-315`
- `app/folha/retrato_folha.py:1335-1369`
- `app/folha/portas_retencao.py:170-198,269-279`

### 4.5. Casos discriminantes

| Cadastro e batidas | Resposta da regra |
|---|---|
| D 19h–D+1 07h. Férias começam D+1. E19h/S07h. | Reter por D+1 civil. Publicar D como endereço do turno. |
| Mesmo plantão, férias canceladas. | Ausência de retenção por férias. |
| Saída retratada ou externa à competência. | Exclusão da marca do cruzamento cabível. |
| Duas marcas em férias reclamadas pelo mesmo turno. | Preservar datas físicas pertinentes e um endereço de ação por turno. |
| Marca retida sem resposta por PK. | Retenção preservada, endereço de turno desconhecido. |

Fundamentos em `app/folha/tests/test_ferias_com_batida.py:74-108`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`, `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`.

**Precisão do RED:** o defeito funcional atual no primeiro caso [nao verificado]. O achado demonstrável é a classificação J da expressão cujo fluxo já responde à pergunta física. A fatia é de reclassificação comprovada, com mutantes discriminantes. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

### 4.6. Mutantes, testes e baixas [nao verificado]

| Mutante | Caso que deve matá-lo |
|---|---|
| Fazer retenção exclusivamente pelo dia do turno. | Plantão anterior ao início das férias. |
| Publicar calendário pela data civil. | Mesmo plantão. |
| Inventar endereço civil quando faltar resposta T1. | Mapa sem a PK. |
| Incluir férias canceladas ou retratadas. | Controles de cancelamento e universo. |
| Duplicar ações por quantidade de batidas. | Duas marcas do mesmo turno. |

Controles existentes:

- `app/folha/tests/test_ferias_com_batida.py:74-108`
- `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`
- `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`
- `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`
- `app/folha/tests/test_retrato_porta_pelo_motivo.py:218-219`
- `app/folha/tests/test_codigo_dominio_invalido.py:152-156`

**Baixas**

- J −1, reclassificação para P da expressão em `app/ponto/tests/test_contract_no_batida_date.py:244`.
- B1 bruto conserva uma função e uma ocorrência. Vincular a ocorrência à classificação P individ

[truncado em 20000 de 44521 caracteres]

## 19/12 19:38 · sessao d680e25726dc · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | contratos 3 de 3 | dependem da a13: 7 itens | proximo: colher a13 e conferir as garantias do registro antes de abrir a etapa 3 | onde: app/docs/CORTES.md:754

## 0. O corte que governa os três contratos

O aval RUNNER-ORQUESTRADOR-1812-1345 recupera o objetivo da antiga fatia 3b sobre o **registro do job**, com prioridade sobre o isolamento. A construção espera o pouso do registro. A política permanece nos juízes. (`app/docs/CORTES.md:754–758`)

O quadro fornecido registra 13 defeitos plantados e pegos na a13, com a volta ainda aguardando a VM. Pouso e efeito real da etapa 1 [nao verificado]. (`x_2_RUNNER.md:4–8`) [nao verificado]

A divisão proposta é:

| Etapa | Responsabilidade | Fundamento |
|---|---|---|
| 3 | Despachar, esperar, reconciliar e consumir jobs autorizados. | `app/docs/CORTES.md:754–758` |
| 4 | Prover ambiente próprio por tentativa da volta. | `app/docs/CORTES.md:778` |
| 5 | Prover ambiente próprio por tentativa da inteira. | `app/docs/CORTES.md:778` |
| 6 | Desligar os leitores substituídos. | `app/docs/CORTES.md:778` |
| 7 | Concentrar a política nos juízes. | `app/docs/CORTES.md:778` |

Os contratos abaixo especificam o comportamento pretendido. Sua implementação e seus resultados permanecem [nao verificado].

## 1. Etapa 3 — Orquestrador

### 1.1 Objetivo e medida

A sessão acorda por lei, laço, divergência ou pouso. Toda obra com passo autorizado e recurso disponível deve avançar. (`app/docs/CORTES.md:754–758`)

| Indicador | Antes | Pronto proposto |
|---|---:|---|
| Turnos COLHE-AUTO em 99 min | 276 | Redução em janela comparável |
| Pontos de cota em 99 min | 1,208 | Redução em janela comparável |
| Turnos por hora | 167,27 | Abaixo da referência |
| Pontos de cota por hora | 0,7321 | Abaixo da referência |
| Passos elegíveis parados com vaga livre | [nao verificado] | 0 |
| Despacho real pelo orquestrador | [nao verificado] | Pelo menos uma volta completa comprovada |

Fonte dos valores e da conversão por hora: `logs/ESMERIL-DA-FABRICA/fatia3b_contrato/r.md:51`, reproduzido em x_3, e `app/docs/CORTES.md:756`.

A comparação conserva fuso, régua de cota, duração, universo de sessões e carga de trabalho comparável. Registra também RETOMA-VAGA, turnos totais e acordadas. A janela original contém trabalho intercalado e 18 turnos SUB. A parcela de cota atribuída exclusivamente à colheita [nao verificado]. (`x_3_contrato_3b.md`, seção 5)

### 1.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | A sessão entrega o plano autorizado. O orquestrador consulta a ORDEM VIVA e as portas de admissão. (`bin/acorda.py:85–105,147–245`) |
| Quem espera | O supervisor acompanha os jobs pelo registro e coleta seus resultados em segundo plano. A sessão conserva sua porta única de espera pelas decisões que exigem sua participação. (`CLAUDE.md:249–265`) |
| Falha e limite | Preservar prazos de admissão, execução e coleta de cada instrumento. Reserva incerta, perda de identidade ou resultado contraditório impedem novo GO e devolvem divergência. (`bin/codex_admissao.py:224–295`; `bin/rc_sem_colher.py:351–411`) |
| Medida | Veraval antes/depois, passos elegíveis parados, tempo entre elegibilidade e GO, disparos duplicados e acordadas por motivo. (`app/docs/CORTES.md:756–758`) |
| Quem desliga | Operador autorizado pela porta de pausa. Após pouso e substituição comprovada, desligar o cron antigo da ACORDA mediante o corte vigente. (`bin/pausar.sh:48–92`; `app/docs/CORTES.md:787`) |

O contrato de cinco linhas deve integrar o RELATO e passar pela conferência única prevista na PISTA antes da construção. (`app/docs/PISTA.md:175–180`)

### 1.3 Entradas, saídas e estados

**Entrada proposta:** obra, volta, SHA, etapa, tipo de job, identidade de seus insumos, dependências, aceites exigidos, recurso pedido, limite de espera, limite de execução e retomadas autorizadas. A política fornece a autorização e sua referência. (`app/docs/CORTES.md:748,754–758`; `bin/acorda.py:44–105`)

**Saída proposta:** identidade da tentativa, resultado terminal com evidência, consumo do resultado e próximo passo autorizado, ou evento de decisão destinado à sessão. (`bin/acorda.py:109–115,215–245`; x_5, `bin/registro_job.py:1`, funções `reserva` e `termina`)

| Estado | Escritor único proposto |
|---|---|
| Plano autorizado | Porta que autoriza a cadeia |
| Passo aguardando, elegível, reservado, em voo, consumido ou devolvido | Orquestrador |
| Tentativa `reservado → rodando → terminado` | `registro_job.py` |
| Veredito e evidência | Porta competente, com publicação pelo registro |
| Aceite RED, laudo, triagem, B3 e autorização final | Juízes e sessão conforme o rito |
| Ocupação do recurso | Titular da reserva efetiva, incluindo os locks do recurso |

Fundamento: `CLAUDE.md:26–28,212–218`; `bin/codex_admissao.py:224–295`; `bin/disjuntor.py:1678–1733,2587–2688`; x_5, `bin/registro_job.py:1`, funções `rodando`, `termina` e `_trava`.

A chave lógica do despacho deve vincular obra, volta, SHA, etapa, gatilho autorizado e geração. Cada execução tem seu próprio ID de tentativa. Isso permite consumir um resultado uma vez, mesmo após reinício do supervisor. (`bin/acorda.py:215–245`; `bin/rc_sem_colher.py:351–404`)

#### Morte e recuperação

| Momento da morte | Ação proposta |
|---|---|
| Antes de GO, com prova de que o executor ficou sem nascer | Encerrar a tentativa e liberar a reserva |
| Entre reserva e confirmação de GO | Reconciliar titular, executor e recurso antes de qualquer repetição |
| Durante execução | Preservar a reserva enquanto houver executor, descendente ou job remoto vivo ou incerto |
| Depois da execução, antes do resultado terminal | Recuperar o resultado da autoridade competente ou devolver divergência |
| Depois do resultado terminal, antes do próximo despacho | Consumir o mesmo resultado de forma idempotente |
| Depois do despacho seguinte, antes da confirmação | Reconciliar pela chave lógica e pela identidade da tentativa |

Fundamento: `bin/acorda.py:147–245`; `bin/rc_sem_colher.py:735–763`; x_5, `bin/registro_job.py:1`, funções `vida`, `_pode_recuperar`, `recupera` e `executa`.

#### Tratamento dos resultados

- **Verde:** avançar somente após o aceite exigido pelo passo seguinte. [nao verificado]
- **Código:** abrir cura previamente autorizada. Aplicar LAÇO antes de construtor novo quando couber.
- **Sem vaga:** preservar a posição e reconsiderar quando houver recurso.
- **LIMITE:** usar o motivo confirmado e somente a alternativa autorizada para o papel.
- **Ambiente:** retomar dentro das condições autorizadas, preservando a identidade da tentativa anterior.
- **Superado:** cancelar a cadeia correspondente, preservar a trilha e confirmar liberação dos recursos.
- **Sem causa ou evidência contraditória:** devolver divergência.

Fundamento: `CLAUDE.md:212–218,284–287`; `bin/volta_intermediaria.sh:85–109`; `bin/codex_pergunta.sh:529–535`; `app/docs/PROMPTS.md:3906–3907`; x_5, `bin/registro_job.py:1`, constante `CAUSAS`.

### 1.4 Peças atuais

| Destino | Peça |
|---|---|
| Absorve | Reserva e lançamento da ACORDA, `_registra`, `_admissao`, `_executa`, `_passagem`. `bin/acorda.py:109–245` |
| Absorve | Publicação atômica de estado. `bin/colher_rc.py:66–85` |
| Reutiliza | Titular, lease, confirmação de vaga, pausa e geração. `bin/codex_admissao.py:224–295`; `bin/pausar.sh:48–92` |
| Fica | Censo, classificação mão única, triagem, LAÇO, B3 e aceites finais. `bin/mao_unica.py:254`; `bin/disjuntor.py:1678–1733,2587–2688`; `CLAUDE.md:212–218` |
| Fica | Portas de construção, volta, verificação e inteira, durante a transição. `bin/acorda.py:85–105`; `bin/volta_intermediaria.sh:34–109` |
| Morre após substituição | Plano textual e gatilho por zero de `r.rc`, `_plano`, `_zero`. `bin/acorda.py:44–84` |
| Morre após substituição | Prazo contado pelo mtime do plano, reconstrução de consumo e vida por logs e `ps`. `bin/rc_sem_colher.py:351–411,465–484,576–603` |
| Morre após substituição | Marcas manuais de colheita dos jobs absorvidos. `bin/colher_rc.py:126–168` |

A etapa recebe o saldo da ACORDA-FATIA2 e da CUSTO-DE-COORDENACAO-TURNOS, conforme o corte de estoque. O cron vigente permanece até o orquestrador pousar. (`app/docs/CORTES.md:787`; `app/docs/BACKLOG.md:2409,2977`)

A adaptação do despertador externo requer conferir seu consumo da decisão única. Sua implementação [nao verificado]. (`app/config/crons.py:345–347`)

### 1.5 Pétrea

Os pontos de contato previsíveis são:

- `bin/disjuntor.py::triagem`, `b1_do_agente`, `espera_nega` e `aprovacao_do_guardado`. (`bin/disjuntor.py:699,1678,2654,4268`)
- `bin/hook_stop_fila1.py::_prova_pid`, `_prova_arquivo`, `_prova_censo` e `_esperando_com_prova`. (`bin/hook_stop_fila1.py:715,765,867,974`)
- `bin/codex_admissao.py::titular` e as interfaces de reserva do wrapper. (`bin/codex_admissao.py:224–295`; `bin/codex_pergunta.sh:683–793`)
- Selos que nomeiam itens da lista fechada na base ou na candidata. (`bin/codex_pergunta.sh:338–359`)

Aplica-se o rito pétreo detalhado na seção 4. A mudança de cron também toca a competência de construção da sessão Opus. (`CLAUDE.md:279–283,293–307`)

### 1.6 Fatias de construção

| Ordem | RED que deve existir | Mutantes que devem morrer |
|---|---|---|
| 3.1 Declaração e consumo do registro | Resultado de outro SHA, tentativa ou etapa é recusado. Zero sem decisão final impede avanço. | Aceitar pelo zero, pelo nome do arquivo ou pelo mtime |
| 3.2 Reserva e recuperação | Duas passagens concorrentes produzem um GO. Queda em cada fronteira da seção 1.3. Job que dura mais de 180 s ainda abre o próximo passo. | Expirar reserva por idade, omitir gatilho da chave, ignorar lease ou geração |
| 3.3 Cadeia autorizada | RED incorreto, laudo alheio, bloqueio, LAÇO e aceite ausente seguram o próximo elo. Mutantes executados no ponto final exigido. | Promover pelo rc, pular aceite, repetir mutantes toda volta, disparar Opus final ou pouso | [nao verificado]
| 3.4 Acordadas e substituição | Fluxo normal segue em segundo plano. Cada exceção acorda uma vez. Falha do registro e morte sem resultado ficam visíveis. | Dois despachantes, polling pela sessão, ocultar divergência, ignorar filho vivo |

Fundamento dos RED propostos: `bin/acorda.py:85–105,215–245`; `bin/rc_sem_colher.py:351–411`; `CLAUDE.md:212–218`; `.claude/skills/cura-e-selos/SKILL.md:42–57`; `app/docs/CORTES.md:739,754–758`.

**Depende da a13:** D1 a D6 da seção 5. A regra de ordem, a chave lógica de despacho, os portões, os casos RED e o procedimento de transição já podem ser definidos. (`app/docs/CORTES.md:754–758`)

---

## 2. Etapa 4 — Isolamento da volta

### 2.1 Objetivo e medida

Cada tentativa deve executar contra uma fotografia identificável da candidata, com área descartável e recursos próprios ou devidamente reservados. A montagem, os caches, os insumos e a vida de uma tentativa ficam vinculados à sua identidade. (`bin/volta_intermediaria.sh:43–84`; `bin/suite.sh:104–184`; `bin/arvore_do_push.sh:35–104`)

**Antes medido:** 341 minutos de ambiente em sete dias, relativos a 14 registros de volta, um deles sem duração informada. Desses minutos, 129 foram atribuídos à jaula sem Docker. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:67`, x_1 e x_2)

A medida posterior deve abranger sete dias comparáveis:

- Minutos e tentativas de ambiente, por causa.
- Minutos de fila, execução e recuperação.
- Quantidade de voltas, selos e testes realmente executados. [nao verificado]
- Tentativas sem final, sem causa ou descobertas pelo registro.
- Ocorrências comprovadas de interferência entre tentativas.

O pronto proposto é reduzir a referência de 341 minutos e zerar a interferência demonstrável entre áreas de execução. O resultado posterior e o percentual de redução alcançável [nao verificado]. (`app/docs/CORTES.md:778`; x_5, `bin/registro_job.py:1`, função `medida`)

Os 211 minutos atribuídos à bateria de host em x_1 devem ser apresentados separadamente até haver identificação dos jobs pais e filhos. A sobreposição com os 341 minutos [nao verificado]. (`x_1_mapa_runner.md`, tabela de classificação)

### 2.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | Orquestrador, pelo passo autorizado de volta, usando a interface da porta atual. (`bin/volta_intermediaria.sh:34–40`) |
| Quem espera | Supervisor da tentativa, que acompanha Ruff, seleção de impacto, host e suite. (`bin/volta_intermediaria.sh:43–84`) |
| Falha e limite | Preservar precedência dos resultados, prazo de fila e limites dos selos. Teto total da volta [nao verificado]. (`bin/volta_intermediaria.sh:85–103`; `bin/suite_impacto_host.sh:16–68`) |
| Medida | Minutos de ambiente por tentativa em sete dias e contraprovas de isolamento. (`app/docs/CORTES.md:778`) |
| Quem desliga | Supervisor cancela a tentativa autorizadamente superada. Operador desliga a rota mediante corte e após equivalência medida. (`app/docs/PROMPTS.md:3906`; `.claude/skills/raias-e-pouso/SKILL.md:67–72`) |

### 2.3 Entradas, saídas e estados

**Entradas propostas:**

- SHA da candidata, base da obra e identidade do mapa de impacto.
- Lista de arquivos examinados, configuração da régua e decisão de executar ou dispensar host.
- Imagem identificada, montagem de staticfiles, ambiente, recursos de teste e prazos. [nao verificado]
- Dados do MUNDO necessários aos selos de host, obtidos pela porta competente e vinculados à tentativa.

Fundamento: `bin/volta_intermediaria.sh:43–84`; `bin/suite_impacto.py:181–233,240–325`; `bin/suite_impacto_host.sh:376–431`; `bin/arvore_do_push.sh:35–83`.

O montador cria uma área exclusiva com Git, temporários e saídas próprios. Cada filho recebe os insumos fixados para sua execução. O supervisor agrega os resultados. O juiz vigente determina a composição final. (`bin/suite_impacto_host.sh:147–249`; `bin/volta_intermediaria.sh:85–109`)

| Resultado | Regra preservada |
|---|---|
| `0` | Provas exigidas verdes |
| `1` | Vermelho da volta tem precedência sobre a ausência de veredito de outra perna |
| `75` | Vez indisponível |
| `3` | Run ficou sem nascer |
| `2` | Uso recusado |
| `71` | Infraestrutura |

Fonte: `bin/volta_intermediaria.sh:85–103`. A causa precisa da falha exige evidência própria. Em particular, o rc 1 da bateria também pode decorrer de ausência de selos ou recusa de montagem. (`bin/volta_intermediaria.sh:16–28`)

**Escritores e morte:** o montador escreve o manifesto da área, cada executor escreve sua evidência, o titular mantém a reserva do recurso e o registro publica o estado da tentativa. Se o supervisor morrer, a área permanece reservada até prova de término dos filhos, containers e eventual job remoto. Uma retomada usa nova identidade e área própria. (`CLAUDE.md:26–28`; `bin/trava_teste.sh:21–42`; x_5, `bin/registro_job.py:1`, funções `rodando`, `vida`, `recupera`)

### 2.4 Peças atuais

| Destino | Peça |
|---|---|
| Absorve | Execução e composição da volta. `bin/volta_intermediaria.sh:43–82` |
| Absorve | Jaula, montagem somente leitura e namespace. `bin/suite_impacto_host.sh:147–249,282–435` |
| Reutiliza | Coleta confiável dos insumos para os selos MUNDO. `bin/suite_impacto_host.sh:376–431` |
| Reutiliza | Montagem, archive e revalidação da árvore. `bin/arvore_do_push.sh:35–104`; `bin/suite.sh:104–184` |
| Fica | Seleção de impacto, decisão de host e ampliação conservadora da seleção. `bin/suite_impacto.py:181–233,240–325` |
| Fica | Precedência de rc, política de rota e trava do banco compartilhado. `bin/volta_intermediaria.sh:85–103`; `bin/suite.sh:366–410`; `bin/trava_teste.sh:21–42` |
| Morre após equivalência | Limpeza compensatória da candidata e reutilização das mesmas saídas das tentativas absorvidas. `bin/suite.sh:43–103`; `bin/volta_intermediaria.sh:42–109` |

**Correção do mapa x_1:** a cópia atual exige `bwrap` e possui execução isolada com verificação da montagem. O fallback direto descrito no mapa está defasado. O isolamento da etapa 4 deve aproveitar essa implementação e tratar as dependências externas que ainda restam. (`bin/suite_impacto_host.sh:294,433`)

O aval fornecido das 18:08 permite VM exclusiva durante a bateria de host da volta da a13. A autorização para exclusividade permanente de toda volta [nao verificado]. (`x_6_backlog.txt:1`)

### 2.5 Pétrea

As portas `volta_intermediaria.sh`, `suite_impacto_host.sh`, `suite_impacto.py`, `suite.sh` e `arvore_do_push.sh` são comuns segundo a lista fechada atual. Atingir `pista_certifica.sh`, leis em `CLAUDE.md` e `.claude/`, ou selos que nomeiem itens fechados, exige o rito pétreo. (`bin/codex_pergunta.sh:338–359`)

Pontos de contato específicos:

- `bin/pista_certifica.sh::unica`, quando uma mudança afetar a certificação. (`bin/pista_certifica.sh:42–84`)
- `bin/codex_pergunta.sh::fechada` e `petrea`, ao julgar os selos modificados. (`bin/codex_pergunta.sh:348–358`)
- A definição da volta em `CLAUDE.md:146–150`, caso seja necessário alterar seu comportamento obrigatório.

### 2.6 Fatias de construção

| Ordem | RED que deve existir | Mutantes que devem morrer |
|---|---|---|
| 4.1 Fotografia | Duas tentativas do mesmo SHA, alteração posterior da WT, mapa ou staticfiles. Cada resultado corresponde aos insumos originalmente declarados. Mapa indisponível conserva seleção conservadora. | Montar árvore viva, usar HEAD móvel, consultar mapa posterior |
| 4.2 Ruff e host | Montagem recusada ou ausência de bwrap gera infra. Escopo considera renomeação e os caminhos exigidos. Ruff 125 gera infra. Ruff vermelho vence ausência de veredito de outra perna. | Bind gravável, retirar jaula, suprimir seleção de host, considerar Ruff 125 verde | [nao verificado]
| 4.3 Recursos e recuperação | Duas voltas concorrentes, disputa de banco, TERM/KILL antes e depois de GO, descendente ainda vivo, saída incompleta. | Soltar recurso pela morte do PID pai, compartilhar diretório, converter trap interrompido em verde | [nao verificado]
| 4.4 Equivalência e efeito | Mesma candidata e política produzem seleção, argv, rc e evidência equivalentes. Nova rota executa volta real e mede seu resultado. | Zero selos como verde, sobrescrever prova anterior, desligar rota antiga antes da equivalência | [nao verificado]

Fundamento: `bin/tests/test_suite_impacto.py:700–858,957–1035`; `bin/tests/test_volta_intermediaria_rc.sh`; `bin/suite_impacto_host.sh:16–68,147–249`; `.claude/skills/raias-e-pouso/SKILL.md:67–72`.

**Depende da a13:** D1 a D6 da seção 5. Fotografia, montagem, jaula, seleção, precedência e provas adversariais podem ser definidos independentemente do pouso. (`bin/volta_intermediaria.sh:43–109`; `bin/suite_impacto_host.sh:147–249`)

---

## 3. Etapa 5 — Isolamento da inteira

### 3.1 Objetivo e medida

Executar a inteira em ambiente exclusivo por tentativa, preservando a identidade da árvore, a fonte única de LABELS e a certificação vigente do pouso. (`.claude/skills/suite-e-pistas/SKILL.md:13–25,46`)

**Antes medido:** 166 minutos de ambiente em sete dias, distribuídos em 12 registros demonstrados. O conjunto inclui 29 minutos de fila excessiva e 14 minutos de poluição entre testes. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:68`, x_1 e x_2)

O pronto proposto é reduzir os 166 minutos em janela comparável, com zero interferência comprovada entre tentativas e zero certificações de árvore alheia. Medir também esperas, execução, tentativas sem causa, volume, carga e resultados de cada rota. Resultado posterior [nao verificado]. (`app/docs/CORTES.md:778`; `.claude/skills/suite-e-pistas/SKILL.md:46`)

Há uma dependência complementar já decidida pela PISTA-PESO. Em 18/12, a pista3 de dez núcleos recebeu simultaneamente duas inteiras com `parallel 8`. O corte estabeleceu admissão pela soma dos trabalhadores em voo, mantendo o paralelo da certificação, e mandou versionar o servidor da pista no repositório. Essa medida tem janela própria de duas horas antes e depois. (`app/docs/CORTES.md:793`)

### 3.2 Contrato de instrumento

| Item | Contrato proposto |
|---|---|
| Quem chama | Orquestrador para inteira pré-Opus após aceite

[truncado em 20000 de 36238 caracteres]

## 19/12 19:38 · sessao 492052e1fef9 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: achado | leis rascunhadas 1 | ja respondidas por lei escrita 3 | proximo: corte literal da matriz de camadas | onde: app/docs/RELATO.md:417

## 1. O que o P0 sustenta

O aval PIRAMIDE-DOS-JUIZES-0612-1820 já determina as quatro camadas e estabelece que ninguém pula camada. Falta definir precisamente quais dependências a guarda aceitará. `app/docs/PROMPTS.md:3602`

| Universo | Faces | Fichas |
|---|---:|---:|
| P0 fechado | 1.031 | 623 |
| Com dinheiro | 216 | 124 |
| Demais | 815 | 499 |
| Financeiras com pelo menos um leitor R | 57 | 34 |

Fontes: anexo x_2, `leitura_c14/r.md:198-450`, `p0_c15.md:28-190`, `app/docs/RELATO.md:2130,2139,2158`. A última linha resulta da contagem das fichas com coluna R preenchida no x_3, cruzada com suas faces no x_2.

Os 51 recalculadores são sítios de leitura dentre 1.311 pares ficha × sítio. A classificação exaustiva das violações por camada permanece [nao verificado]. `app/docs/RELATO.md:2139`

## 2. Os quatro enunciados de camada

### 0 — Fato cru e propriedade da escrita

**Já respondido por lei escrita.**

**Enunciado:** o fato entra pela porta canônica. Juízes consultam os fatos e publicam suas decisões. Consumidores solicitam alterações pela porta do escritor responsável. `app/docs/LEIS.md:65,71,76,78`

- **Leis e cortes.** L-007, escritor único. L-020, célula soberana. L-030, porta da batida. O contrato estrutural exige também idempotência. `app/core/contratos_estruturais.py:32-38`
- **Juízes e entidades ordenados.** Batida, camada 0 (`app/ponto/models.py:12-35`), com escritor em `app/ponto/registro_batida.py:171`. A célula possui porta própria para geração, lavra e carimbo (`app/core/portas.py:99-121`).
- **Violação demonstrada.** Duas operações possuem dois escritores cada. O primeiro visto do holerite é gravado por `app/api/views.py:1229` e `app/holerite/views.py:1296`. A assinatura é criada por `app/api/views.py:1277` e `app/holerite/views.py:1533`.

**Alcance P0:** quatro fichas relacionadas, somando cinco faces financeiras de AP12, AP13, HL26 e HL28. Quatro sítios de escrita demonstrados na cópia. O total exaustivo de escritores irregulares é [nao verificado]. `p0_c15.md:74-132`

**Selo:** censo de escrita por entidade e campo, exigindo uma porta canônica, seguido de teste de idempotência pelos dois canais. Escritas indiretas sem atribuição resolvida permanecem fora da prova estática. `app/core/censo_escritas.py:8-46`

### 1 — Juiz de fato

**Já respondido por lei escrita.**

**Enunciado:** uma pergunta elementar tem uma autoridade. Ela lê seus insumos e publica o predicado que os demais consultam. A persistência passa pela porta declarada. A fronteira geral das dependências fica na decisão da camada 2. `app/core/juizes.py:3-16`, `app/docs/LEIS.md:60,65`

| Juiz | Camada | Fonte |
|---|---:|---|
| `batidas_apuraveis` | 1 | `app/ponto/turnos.py:2992` |
| `tem_gps` | 1 | `app/ponto/services/geofence.py:126` |
| `codigo_dominio_e_numerico` | 1 | `app/colaboradores/services/cadastro.py:53` |
| `recusa_ancora_futura` | 1 | `app/escala/models.py:1085` |

**Leis e cortes:** L-002, L-025, L-011, L-111 e o precedente JUIZ-TEM-GPS-NASCE, que manda todos os leitores consultar o mesmo predicado. `app/docs/LEIS.md:60,69,76,139`, `app/docs/CORTES.md:572`

**Violação demonstrada:** NE2, uma ficha financeira com duas faces. O limite da âncora é calculado pela mesma expressão em `app/escala/models.py:1113` e `app/escala/services/fase_na_tela.py:25`. Há dois respondedores e um excedente.

**Selo:** mutar o predicado canônico e exigir que seus leitores acompanhem a mudança. Complementar com censo AST das expressões equivalentes. Equivalência semântica geral e despachos dinâmicos permanecem [nao verificado]. `app/core/juizes.py:8-16,1408-1441`

### 2 — Juiz composto e direção das dependências

**Único rascunho para corte.**

**Enunciado candidato:** o juiz composto obtém os vereditos das perguntas componentes nas respectivas autoridades. Publica uma decisão própria e, quando houver persistência, utiliza a porta responsável. A matriz deve fixar quais leituras entre camadas são permitidas. `app/docs/PROMPTS.md:3602`, `app/docs/LEIS.md:60,65`

**Já parcialmente respondido:**

- L-024 e L-095 proíbem derivar novamente o previsto e o dinheiro do dia. `app/docs/LEIS.md:75,115`
- O corte K9 determina explicitamente uma composição de competência entregue com holerite publicado. `app/docs/CORTES.md:87`
- O corte FIO-E0-V4 estabelece `tarefa_do_dia` como juiz composto puro, com zero escritores. `app/docs/CORTES.md:569`

| Juiz | Camada | Fonte |
|---|---:|---|
| `par_completo` | 2 | `app/ponto/turnos.py:2182-2202` |
| `competencia_fechada_para_celula` | 2 | `app/folha/export.py:709-741` |
| `tarefa_do_dia` | 2 | `app/chamados/services/tarefa_do_dia.py:1264` |
| `classificar_export` | 2 | `app/folha/export.py:879-897` |

**Achado que exige corte:** K9 consulta outro juiz e também consulta diretamente o fato publicado em `Holerite.objects.filter`. Uma guarda de adjacência estrita acusaria uma composição expressamente autorizada. `app/folha/export.py:730-741`, `app/docs/CORTES.md:87`

**Faces P0 candidatas à guarda:** IN07 contém duas faces em uma ficha financeira, com quatro sítios R nas fórmulas de VA e VT. Os cálculos e a apresentação estão nas próprias views. `app/inteligencia/views.py:152,160,460,481`

A contagem definitiva de saltos proibidos depende do corte sobre a matriz. [nao verificado]

**Selo:** declarar camada por pergunta e função, resolver chamadas por AST e reprovar arestas proibidas ou ciclos de dependência entre autoridades. Um mutante que substitua a consulta ao juiz pelo predicado cru deve ficar vermelho. `app/core/juizes.py:8-16`, `app/core/mapa/contrato.py:91-113`

### 3 — Consumidor

**Já respondido por lei escrita.**

**Enunciado:** tela, API, PDF, TXT, contador e vigia consultam a decisão publicada pela autoridade. Podem formatar a saída e encaminhar atos às portas canônicas. `app/docs/LEIS.md:60,65,88,96-97,115`

**Leis e cortes:** L-002, L-038, L-060, L-061, L-095 e FIO-MORTO-E-ESTRUTURAL. `app/docs/CORTES.md:64`

**Violações demonstradas:**

| Ficha | Autoridade e camada | Consumidor, camada 3 |
|---|---|---|
| FE05 | `pode_agendar`, 2 (`app/ferias/models.py:233`) | Template repete o predicado (`app/templates/ferias/saldo.html:46`) |
| IN07 | `custo_mensal`, 2 (`app/colaboradores/models.py:821`) | Views reproduzem a fórmula de VT (`app/inteligencia/views.py:152,460`) |
| HL31 | Filtro da célula, 2 (`app/holerite/views.py:395-411`) | CSV aplica predicado próprio (`app/holerite/views.py:1079`) |

**Alcance demonstrado:** duas fichas financeiras com três faces associadas, mais HL31, fora do financeiro. Em HL31, para uma linha `lido` sob o filtro `sem_ciencia`, o P0 obteve gaveta **1**, CSV **0**. O predicado divergente continua presente na cópia. `app/docs/RELATO.md:2139`, `app/holerite/matriz.py:379-380`, `app/holerite/views.py:434,1079`

**Selo:** comparar os IDs selecionados pelos consumidores para o mesmo universo e filtro. Para dinheiro, comparar as rubricas publicadas, com caso que morde pela regra. `app/docs/LEIS.md:99,138,159`

Cliente móvel, leitores externos de arquivos e efeito financeiro efetivo em produção permanecem [nao verificado].

## 3. O que o grafo prova

O x_4 informa 97 arestas entre 38 bolhas. O x_5 informa 81 chamadas não declaradas e uma declaração decorativa. São medidas de dependências entre módulos. `app/docs/BACKLOG.md:2402`, `bin/gerar_mapa.py:67-81`

Exemplo concreto de dependência circular entre módulos: `turnos.py` importa `cartorio.marcos_com_teto`, enquanto o cartório consulta `turnos.batidas_apuraveis`. As funções correspondem a perguntas distintas. `app/ponto/turnos.py:3392-3398`, `app/ponto/services/cartorio.py:1374`

A obrigação de declarar chamadas já existe desde o corte de 22/09. A cobertura de camada deverá alcançar funções, perguntas e suas autoridades. `app/core/mapa/contrato.py:15-30`

Os 81 vazamentos ficam como dívida de declaração. Quantos deles representam saltos ou ciclos proibidos entre juízes é [nao verificado].

## 4. Pergunta para o corte

1. **PIRAMIDE P1 — qual matriz de leitura deve virar guarda?** `app/docs/PROMPTS.md:3602`  
   **A)** Adjacência estrita 3→2→1→0, ressalvadas as leituras expressamente autorizadas em lei.  
   Alcance: 1.031 faces, 623 fichas. Custo nominal: até 623 fatias de migração, mais ADR e guarda. `app/docs/BACKLOG.md:2402`  
   Risco: exigir intermediários para dependências legítimas como K9. `app/folha/export.py:709-741`  
   **B)** Autorizar leitura direta da autoridade de fato quando ela responde integralmente à pergunta, composição declarada e acíclica, preservando a proibição de recalcular.  
   Alcance final: 1.031 faces, 623 fichas. Primeiro lote: 34 fichas financeiras, 57 faces associadas, mais HL31. `p0_c15.md:28-205`  
   Custo inicial nominal: 35 fatias de triagem e eventual migração, mais ADR e guarda. Custo efetivo [nao verificado].  
   Risco: uma classificação equivocada permitir esconder um segundo juiz. `app/core/juizes.py:8-16`  
   **Recomendo B**, por preservar as composições autorizadas e atacar a duplicidade demonstrada pelo P0. `app/docs/CORTES.md:87,569`

As duas opções são rascunhos submetidos ao corte literal de Ronald, conforme L-117. `app/docs/LEIS.md:140`

## 19/12 19:37 · sessao d3a1cf79b89d · - · - · origem=Ronald (tmux)

**CREDITO-PARCIAL — sítio 10**

- **Fato e autoridade.** `atraso_por_dia` deriva a chave diária pela entrada civil. O chamador dispõe do mapa de identidade dos períodos publicado pelo motor. (`app/ponto/services/credito_parcial.py:73-88`, `app/ponto/services/fechamento.py:1261-1268`, `app/ponto/motor_calculo_v2.py:313,3011`)
- **Leitores e escritores.** A ausência parcial sem ponta fornece crédito em sua data declarada. O período fornece minutos apurados no dia da jornada. O abatimento alimenta `FechamentoMensal.horas_atraso` e ambas as versões de `DiaPago`. (`app/ponto/services/credito_parcial.py:15-69,91-102`, `app/ponto/services/fechamento.py:1265-1268,1465-1478,1528-1544`, `app/ponto/services/dia_pago.py:293-298`)

Decisões:

1. Transportar o mapa por identidade, reaproveitando o leitor estrito do sítio 11 quando disponível. Retirar o derivador civil conforme L-111. (`app/docs/LEIS.md:139`, `app/ponto/services/credito_parcial.py:73-88`)
2. Ausência de dia em período com atraso impede afirmar o abatimento e sua lavratura integral. (`app/docs/LEIS.md:115,119`, `app/ponto/services/fechamento.py:1098-1160,1499-1508`)
3. Preservar crédito sem ponta, limite do atraso do próprio dia e descarte do saldo excedente. (`app/ponto/services/credito_parcial.py:35-69,91-102`, `app/docs/TICKETS.md:1108`)

**RED:** cadastro D 23:50–D+1 07:50, E00:20/S07:50 em D+1, período com 30 minutos de atraso já apurado e mapa D. Declaração sem ponta de 30 minutos em D zera atraso. Hoje a chave D+1 impede abatimento. Contraexemplo com declaração em D+1 conserva 30 minutos de atraso. A prova pela geometria está em `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`. A reprodução integral pelo motor [nao verificado].

**Recorte:** `app/ponto/services/credito_parcial.py:15-102`, `app/ponto/services/fechamento.py:1098-1160,1261-1268,1462-1498,1525-1544`, `app/ponto/services/dia_pago.py:292-305`.

**Testes e mutantes:** matar fallback civil, chave por timestamp, crédito de outro dia, descarte silencioso de período sem dia, dupla contabilização de parcial com ponta e transferência de crédito excedente. Preservar `app/ponto/tests/test_credito_no_proprio_dia.py:70-94`, `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:134-171,231-268`, `app/ponto/tests/test_h12h06b_parcial_pelo_juiz.py:108-119`, `app/ponto/tests/test_dia_pago_soma.py:78-87`.

**Baixa:** J −1 em `app/ponto/tests/test_contract_no_batida_date.py:323-324`. B1 −1 função e −1 ocorrência, `app/core/tests/test_medida_turno_do_par.py:232,290`.

**Mão única.** Compartilha `fechamento.py` com COMPETENCIA-PAGA, ABONO e as curas 5, 11, 12–16. Estado contemporâneo dos arquivos em voo [nao verificado]. (`CLAUDE.md:159-165`, `app/docs/BACKLOG.md:2326,2546`)

**FECHAMENTO — sítios 12–14**

- **12:** pertencimento da batida à fatia usa `_data_local(b.timestamp)`. A seleção deve receber a jornada julgada por PK. A projeção física permanece necessária para alimentar a geometria e os juízos da virada. (`app/ponto/services/fechamento.py:253-264,355-415`)
- **13:** descoberta de dia órfão usa data civil em vez do conjunto de dias julgados menos dias cobertos. (`app/ponto/services/fechamento.py:998,1030-1035`)
- **14:** apropriação dos períodos da passada órfã usa data civil da entrada em vez do mapa publicado pela própria apuração. (`app/ponto/services/fechamento.py:1065-1084`)

Leitores e escritores:

- Vínculo e célula determinam a titularidade da fatia. (`app/escala/alimentacao.py:213,240`, `app/ponto/services/fechamento.py:229-245,277-333`)
- T1 fornece a atribuição por PK e data da jornada. (`app/ponto/turnos.py:3027-3062,3105-3114`)
- Motor publica o dia por identidade do período e fechamento compõe o mapa. (`app/ponto/motor_calculo_v2.py:313,3011`, `app/ponto/services/fechamento.py:424-444`)
- Espelho e fechamento consomem a mesma porta de apuração. (`app/ponto/services/espelho.py:1223-1249`, `app/ponto/services/fechamento.py:991-1002`)
- O mapa órfão alimenta o total mensal e a lavra diária nas duas versões. (`app/ponto/services/fechamento.py:1076-1084,1245-1253,1464-1478,1528-1544`, `app/ponto/services/dia_pago.py:300-303`)

Decisões:

1. Receber atribuição por PK pela entrada única prevista no aval V4, com a mesma autoridade de célula, DNA e universo apurável. Preservar o eixo físico de carga e os juízos da virada, garantindo as marcas reclamadas pela jornada. (`app/docs/CORTES.md:834-838`, `app/docs/LEIS.md:71,76,119`, `app/ponto/turnos.py:3140-3235`, `app/ponto/services/fechamento.py:319-415`)
2. Descobrir dias órfãos pelos dias julgados das PKs apuráveis, descontada a cobertura. A marca sem reclamante conserva o dia devolvido pelo próprio T1. Preservar o escopo O85 de colaboradores com algum vínculo na janela. (`app/ponto/turnos.py:3030-3034,3105-3114`, `app/ponto/services/fechamento.py:1004-1035`)
3. Na passada órfã, apropriar períodos normais e FT pelo mapa de identidade, restringindo ao alvo efetivo. Preservar consulta de objetos frescos, pad físico e soma do mapa comum à lavra mensal e diária. (`app/ponto/services/fechamento.py:1035-1084,1245-1253`, `app/ponto/services/dia_pago.py:300-303`)
4. Declarar ausência de cobertura para minutos sem dia. Preservar gravado íntegro, adicionais vigentes e competências exportadas. (`app/docs/LEIS.md:115,119`, `app/docs/CORTES.md:770-774,834-839`)

**REDs e contraexemplos**

| Sítio | Caso discriminante | Contraexemplo |
|---|---|---|
| 12 | Sobreposição com célula A em D e D+2 e B em D+1. Plantão D 23:50–07:50, E/S D+1 00:02–07:50 julgadas em D. A deve receber 468 minutos uma vez. D+1 está no interior do span A e fora dos dias de A, pelo que o predicado civil elimina ambas as marcas. | Jornada diurna D+1 09h–13h realmente pertence a B. Preservar ainda dois pares no mesmo dia civil atribuídos a dias diferentes. (`app/ponto/services/fechamento.py:277-333,384-390`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-449`) |
| 13 | Último dia de vínculo D e plantão D 23:50–07:50 com E/S na madrugada D+1. T1 responde D, coberto. A descoberta civil cria candidatura órfã D+1 indevida. | Par real 07h–11h em dia sem vínculo deve conservar 240 minutos. (`app/ponto/services/fechamento.py:1030-1035`, `app/ponto/tests/test_o85_buraco_de_vinculo.py:103-148`) |
| 14 | Órfãos D−1 e D+1, jornada D coberta no intervalo da passada. Resultado contém período com entrada D+1 02h e mapa D. O período fica fora do alvo. A chave civil o soma indevidamente. | Par verdadeiro de 240 minutos do dia D+1 permanece no mapa órfão, sem duplicar a jornada D. (`app/ponto/services/fechamento.py:1065-1084`, `app/ponto/motor_calculo_v2.py:2713-2715`) |

A execução dos REDs integrais [nao verificado].

**Recortes:** `app/ponto/services/fechamento.py:121-165,167-276,277-339,340-446,985-1084,1245-1253,1464-1498,1528-1544`, `app/ponto/services/espelho.py:1223-1249`, `app/ponto/turnos.py:3027-3062,3105-3114,3140-3235,3295-3385`, `app/ponto/services/dia_pago.py:300-303`.

**Mutantes e selos:** matar seleção civil, perda de pad, dia UTC cru, perda de PK coincidente, vigência que desrespeita célula, dupla apropriação, descarte de órfão verdadeiro, inclusão de retratada, soma integral do pad, perda de FT, período sem mapa silencioso. Preservar os controles `app/ponto/tests/test_composicao_de_fatias_e_total.py:71-224,233-329`, `app/ponto/tests/test_ramo2_heranca_vao.py:350-465,559-610,896-904,942-982`, `app/ponto/tests/test_o85_buraco_de_vinculo.py:82-157`, `app/ponto/tests/test_o89_motor_nao_escreve_na_batida.py:103-131`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:122-163`, `app/ponto/tests/test_dia_pago_soma.py:78-87`.

**Baixas confirmadas pelo detector AST**, executado em memória com Python 3 `-B`, sem importar Django.

| Sítio | J | B1 |
|---|---|---|
| 12 | −1, conservar registro P físico com ordinal correspondente à expressão sobrevivente | `apurar_por_fatia` atualmente 2 ocorrências, linhas 253 e 255. Se consolidada a projeção física, 2→1. Se mantidas ambas como P, preservar as duas contagens brutas, conforme desenho x3. |
| 13 e 14 | −2 | `recalcular_fechamento_mes` 14→12. As 12 sobreviventes são limites administrativos da competência. |

Registros `app/ponto/tests/test_contract_no_batida_date.py:337-345`, `app/core/tests/test_medida_turno_do_par.py:236-237,294-295`. Resolução de aliases e contagem em `app/core/medida_turno_do_par.py:100-116,197-228,391-401`. Sítios 15 e 16 preservados para desenho x3.

**Mão única.** Abertura depende da entrada comum da obra DIA, prescrita no V4, e dos arquivos compartilhados com COMPETENCIA-PAGA, ABONO e demais fatias. Pouso depende de DIFF das competências 10, 11 e 12, preservação das exportadas e selos atualizados no mesmo commit. (`CLAUDE.md:159-165`, `app/docs/CORTES.md:770-774,834-839`, `app/core/tests/test_medida_turno_do_par.py:518-550`) Estado contemporâneo de arquivos em voo e valores produtivos [nao verificado].

Perguntas de lei destes quatro sítios: **0**, conforme L-020, L-025, L-085, L-095 e o corte do crédito do próprio dia. (`app/docs/LEIS.md:71,76,119,115`, `app/docs/TICKETS.md:1108`)

## 19/12 19:37 · sessao 9db581855eb5 · - · - · origem=Ronald (tmux)

## FOLHA-EXPORT — sítio 4

**1. Fato.** `dias_ferias_com_batida` decide se existe marca física apurável dentro de férias agendadas naquela competência. A autoridade das férias é `ferias_na_janela`, e a do dia da jornada das marcas retidas é `dia_das_batidas`. Existem duas perguntas distintas, já previstas pela lei específica de retenção. (`app/folha/export.py:478-530`, `app/ferias/services.py:49-67`, `app/folha/tests/test_ferias_com_batida.py:1-21`)

**2. Leitores e escritores.**

| Papel | Endereço e significado |
|---|---|
| Escritor do agendamento | `app/ferias/services.py:273,588` — datas administrativas. |
| Escritor da marca | `app/ponto/registro_batida.py:171-283` — instante. |
| Cruzamento das marcas e férias | `app/folha/export.py:501-524` — datas civis. |
| Dia das marcas retidas | `app/folha/export.py:526-530` — dia do turno por PK. |
| Classificador do TXT | `app/folha/export.py:910-911,999-1010` — retenção civil e publicação do endereço do turno. |
| Contagem dos dias retidos | `app/folha/fora_da_folha.py:181-188` — dias civis. |
| Publicação da ação por turno | `app/folha/fora_da_folha.py:230-235,301-315` — dia do turno. |
| Lavra do retrato | `app/folha/retrato_folha.py:1335-1369` — guarda os dois campos. |
| Endereço no retrato | `app/folha/portas_retencao.py:170-198,269-279` — turnos publicados, sem fallback civil. |

**3. Decisões.**

1. Conservar a retenção pelo instante físico dentro do agendamento vigente. A regra específica está escrita em `app/folha/tests/test_ferias_com_batida.py:8-21`. O controle da virada estabelece expressamente data retida 07/11, com Calendário de 06/11. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:9-11,76-85`)
2. A L-085 governa a atribuição da jornada, que chega separadamente por PK. O código já publica a resposta de T1 exclusivamente para as marcas retidas. Preservar o endereço julgado, inclusive quando anterior à janela civil. (`app/docs/LEIS.md:119`, `app/folha/export.py:526-530`)
3. Conservar as exclusões de cancelamento, retratação e fatos de outras competências. (`app/docs/LEIS.md:76`, `app/folha/export.py:489-524`)
4. Provar que a falta de PK no mapa conserva a retenção civil e deixa a ação diária desconhecida. `classificar_export` publica somente o campo vindo de T1, e `datas_da_fonte` utiliza conjunto vazio quando o turno das férias não foi publicado. O controle da ausência de turno já existe. (`app/folha/export.py:528-530,1009`, `app/folha/portas_retencao.py:170-198`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`)
5. Após prova integrada das duas perguntas, reclassificar J→P pelo desenho x_3. A expressão civil responde à guarda física. Nenhuma fuga civil para o dia do turno foi encontrada nesse fluxo, portanto uma mudança funcional adicional depende de RED que a justifique. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

**Perguntas de lei — 0.** O caso específico de cruzamento da meia-noite já tem gabarito escrito. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`)

**4. Recorte.** `app/folha/export.py:478-531,870-911,990-1010`; `app/ferias/services.py:49-67`; `app/ponto/turnos.py:2992-3062`; `app/folha/fora_da_folha.py:181-188,228-236,301-315`; `app/folha/retrato_folha.py:1335-1369`; `app/folha/portas_retencao.py:170-198,269-279`. Testes e catracas abaixo.

**5–6. Casos e mutantes.**

| Caso sintético | Regra e mutante |
|---|---|
| Cadastro D 19h–D+1 07h, férias iniciadas D+1, E19h/S07h. | Retém por D+1 civil, registra D como endereço do turno. Matar troca da retenção pelo dia T1 e troca do endereço pela civil. A execução integrada atual [nao verificado]. O contrato já está selado em `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-85`. |
| Mesmo plantão, férias canceladas. | Não retém por férias. Matar inclusão de cancelada. (`app/folha/tests/test_ferias_com_batida.py:94-100`) |
| Férias D+1, saída retratada ou fora da competência. | Marca retratada fica fora do universo, e o fato fora da janela não retém. Matar ORM cru e alargamento da competência. (`app/folha/export.py:489-518`, `app/folha/tests/test_ferias_com_batida.py:102-108`) |
| Duas marcas físicas em férias, um turno reclamante. | Duas datas físicas quando distintas, um endereço por turno. Matar duplicação de ações. (`app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`) |
| Marca retida sem PK respondida por T1. | Retenção permanece, seção de férias disponível, campo de turno vazio e sem endereço civil inventado. Matar fallback civil. (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:102-115`) |

O primeiro caso é uma prova discriminante de reclassificação. Defeito funcional atual nesse caso [nao verificado]. A falha comprovada é a classificação J existente de uma expressão cujo resultado alimenta o cruzamento físico, enquanto o turno sai por campo próprio. (`app/ponto/tests/test_contract_no_batida_date.py:244`, `app/folha/export.py:517-530`)

Preservar `app/folha/tests/test_ferias_com_batida.py:74-108`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76-115`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:357-401`, `app/folha/tests/test_os6_botao_do_dia_c3.py:249-265`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:218-219`, precedência do código Domínio em `app/folha/tests/test_codigo_dominio_invalido.py:152-156`.

- **J:** −1 semântico por reclassificação da expressão em `app/ponto/tests/test_contract_no_batida_date.py:244`.
- **Turno do par:** conservar uma ocorrência B1 bruta e vincular sua classificação P, conforme desenho x_3, nos registros `app/core/tests/test_medida_turno_do_par.py:211,269,518-550`. Mutantes de ocorrência nova, omitida, troca pela civil e classificação ampla da função.

**7. Mão única.** A regra textual inclui qualquer alteração em `folha/` e `ponto/`. (`CLAUDE.md:159-160,173`) O censo x_1 informa ocupação por COMPETENCIA-PAGA e ABONO-LE-O-CATALOGO. Liberação atual [nao verificado]. Esperar ambos os selos e garantir preservação dos TXTs exportados no corte desta obra. (`app/docs/CORTES.md:829,834-835`)

## CARTORIO — sítio 9

**1. Fato.** `_julgar_colab_corpo` seleciona a primeira marca viva da vida e deriva seu dia pela localização civil. Deve ler o dia da primeira PK apurável, respondido por T1. (`app/ponto/services/cartorio.py:1419-1434`, `app/ponto/turnos.py:3027-3096`)

Há precedente implementado com o mapa histórico completo em `app/ponto/management/commands/emitir_furo_retroativo.py:54-65` e `app/ponto/management/commands/supra_juiz.py:101-115`. O juiz de adesão já está documentado em `app/ponto/services/adesao.py:23-37`, com autorização para consumo pelo cartório em `app/docs/TICKETS.md:357`.

**2. Leitores e escritores.**

| Papel | Endereço |
|---|---|
| Escrita da batida | `app/ponto/registro_batida.py:171-283` — instante e PK. |
| Universo apurável | `app/ponto/turnos.py:2992-3024` — marcas vivas. |
| Escrita da resposta de dia | `app/ponto/turnos.py:3105-3114,3140-3174,3220-3235` — mapa jornada por PK. |
| Coletor atual | `app/ponto/services/cartorio.py:1426-1428` — dia civil. |
| Leitor adesão ausência de marca na vida | `app/ponto/services/cartorio.py:1434-1550`. |
| Leitor normal do piso | `app/ponto/services/cartorio.py:1732-1740` — dia da jornada. |
| Supra-juiz | `app/ponto/supra_juiz.py:314,365-385,505-508` — classificação pré-adoção. |
| Emissão e lavra | `app/ponto/services/cartorio.py:2119-2163,2192-2227`, `app/ponto/portas/celula.py:1646,1817` — chamados, veredito, ata e carimbo. |

**3. Decisões.**

1. Obter o histórico julgado sem recorte, usando a primeira resposta correspondente à primeira PK em ordem `(timestamp, pk)`. A carga já preserva essa ordem. Utilizar a mesma estratégia aplicada aos dois comandos, evitando selecionar previamente uma PK sujeita a desaparecer entre duas leituras. (`app/ponto/turnos.py:3105-3114,3140-3174`, `app/ponto/management/commands/supra_juiz.py:114-115`)
2. A L-025 elimina retratadas, e a L-085 atribui a jornada. Marca viva sem reclamante mantém o dia civil devolvido pelo próprio T1. (`app/docs/LEIS.md:76,119`, `app/ponto/turnos.py:3030-3034`)
3. Preservar ramo `nunca_bateu`, cobertura de ausência, emissores, idempotência e guardas da competência. A ausência real de marcas vivas é distinta de falha técnica durante a carga. (`app/ponto/services/cartorio.py:1434-1550,1650-1675,2192-2227`)
4. Verificar o efeito no carimbo em passagem normal, sem `forcar=True`. A impressão atual utiliza marcas da vizinhança e outros insumos, porém não codifica o piso normal de adesão. A necessidade de mudança do hash para esta cura [nao verificado]. (`app/ponto/services/cartorio.py:500-539,576-584,1597-1599,1640-1675`)

Achado adjacente, fora dos 16. `data_de_adesao` ainda contém derivação civil em `app/ponto/services/adesao.py:39-45`, e os chamadores estáticos encontrados são testes em `app/chamados/tests/test_orfa_sem_candidato.py:27,49`, `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:27,57`, `app/chamados/tests/test_emissao_reata_orfa.py:21,65` e `app/ponto/tests/test_cobparc_v4_procedentes.py:221,237`. Não foi localizado leitor produtivo estático, leitores dinâmicos [nao verificado]. Conferir a L-111 na abertura antes de incluir eventual retirada no recorte. (`app/docs/LEIS.md:139`)

**Perguntas de lei — 0.** A pergunta de atribuição está resolvida pelas L-025/L-085 e pelos controles F5. (`app/docs/LEIS.md:76,119`, `app/ponto/tests/test_pisos_adesao_f5.py:123-174`)

**4. Recorte.** `app/ponto/services/cartorio.py:500-539,576-584,1271-1388,1419-1550,1592-1694,1732-1768,2192-2227,2406-2437`; `app/ponto/supra_juiz.py:308-315,365-419,505-508`; `app/ponto/turnos.py:2992-3096,3105-3114,3140-3235`; `app/ponto/management/commands/emitir_furo_retroativo.py:54-65`; `app/ponto/management/commands/supra_juiz.py:101-115`.

**5–6. Casos e mutantes.**

| Caso sintético | Regra e mutante |
|---|---|
| Primeira jornada da vida D 23:50–D+1 07:50, E00:02/S07:50 em D+1. | T1 devolve D para ambas as PKs. Observar a chamada real ao supra-juiz pelo cartório e exigir `em_operacao_desde=D`, `batidas_no_dia=2`. Hoje o argumento é D+1. Matar retorno à data civil e omissão do piso. (`app/ponto/services/cartorio.py:1428,1735`, `app/ponto/tests/test_pisos_adesao_f5.py:79-84,98-115,123-140`) |
| Primeira marca D−2 retratada, primeira viva D+2, célula de trabalho D encerrada e sem marca. | Piso D+2, protesto `FURO_PRE_ADOCAO`, sem `FURO_SEM_COBRANCA`. Matar universo cru. (`app/ponto/tests/test_pisos_adesao_f5.py:143-166`, `app/ponto/supra_juiz.py:365-385`) |
| Primeira marca distante, diurna, ou nenhuma viva. | Ler a primeira da vida, preservando no segundo caso o ramo `nunca_bateu`. Matar recorte de adesão à janela e fabricação de piso. (`app/ponto/services/cartorio.py:1419-1434`, `app/ponto/tests/test_pisos_adesao_f5.py:169-193`) |
| Primeira PK retratada ou substituída entre leituras. | Toda resposta usada para o piso deve corresponder à mesma carga histórica. Matar seleção de PK seguida de leitura incompatível. (`app/ponto/tests/test_pisos_adesao_f5.py:195-272`, `app/ponto/turnos.py:3140-3174`) |

Criar o cadastro e as marcas do primeiro caso pelas portas reais, usando a geometria já demonstrada no F5 e observando o classificador sem substituir sua resposta. (`app/ponto/portas/celula.py:1415-1468`, `app/ponto/registro_batida.py:171`, `app/ponto/tests/test_pisos_adesao_f5.py:42-115`)

**Precisão do RED.** No caso principal, a divergência do argumento é demonstrável estaticamente. Mudança de cobrança [nao verificado]. Com o dia corretamente casado e duas marcas, o bloco de `FURO_PRE_ADOCAO` exige ausência de fato e, portanto, não basta observar o par completo para afirmar alteração da cobrança. Uma célula que não integra `cels` nem chega à classificação. (`app/ponto/supra_juiz.py:365-385`, `app/ponto/services/cartorio.py:1593-1596,1675-1685`) Usar o RED de fronteira junto dos controles de veredito.

Controles existentes: `app/ponto/tests/test_pisos_adesao_f5.py:123-193,195-272`, `app/ponto/tests/test_supra_juiz.py:92-116`, `app/ponto/tests/test_cartorio_nb_readesao.py:10-23`, `app/ponto/tests/test_x1_folga_sem_adesao.py:83-118,225-256`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:56-57,81-153`.

- **J:** retirar apenas `_tz.localdate(_p.timestamp)` do registro `app/ponto/tests/test_contract_no_batida_date.py:320`. Conservar a projeção física `bj` de `app/ponto/services/cartorio.py:1599`, registrada P em `app/ponto/tests/test_contract_no_batida_date.py:321`.
- **Turno do par:** contagem B1 `_julgar_colab_corpo` 2→1, mantendo a identidade da função e sua ocorrência P. (`app/core/tests/test_medida_turno_do_par.py:231,289,518-550`)

**7. Mão única.** Inclui os arquivos de ponto e a lavra da célula, conforme `CLAUDE.md:159-160,173`. Ocupação de `cartorio.py` por COMPETENCIA-PAGA e ABONO-LE-O-CATALOGO informada pelo censo x_1. Liberação efetiva [nao verificado]. A abertura exige a base posterior ao pouso de dna1, a disponibilidade dos selos e a conferência do arquivo comum. (`app/docs/CORTES.md:834-835`, `app/ponto/tests/test_contract_no_batida_date.py:320-321`, `app/core/tests/test_medida_turno_do_par.py:231,289`)

Execução dos casos, mutantes, consultas e efeito medido em produção [nao verificado]. Nenhum arquivo alterado.

## 19/12 19:36 · sessao 849085a47340 · - · - · origem=Ronald (tmux)

## DISPUTA-EMISSAO — sítios 1 e 2

**Fato.** `_orfao_resolvido_cross_meianoite` responde se a jornada correspondente ao chamado foi fechada na virada. Hoje compara as datas civis da entrada e saída. O juiz já publica `Turno.data_turno`, `cross_meianoite`, bordas e estado. (`app/chamados/services/disputa_emissao.py:786-814`, `app/ponto/turnos.py:329-331`)

**Leitores e escritores.**

- `turnos_do_colab` fornece os turnos julgados, utilizando histórico apurável e cadastro. (`app/ponto/turnos.py:1864-1878,3140-3235`)
- `dia_do_fato` fornece a data de referência do chamado. (`app/chamados/juizes.py:90`, `app/chamados/services/disputa_emissao.py:879-882`)
- `motivo_fora_da_fabrica` transforma a resposta em causa de impedimento da regularização. (`app/chamados/services/disputa_emissao.py:845-894`)
- O repasse utiliza essa decisão antes de criar ou complementar perguntas. (`app/chamados/services/disputa_emissao.py:921,1180-1237`)
- Demais leitores em `app/chamados/services/acoes_disputa.py:226`, `app/ponto/management/commands/processar_alertas_turno.py:382`, `app/ponto/management/commands/detectar_ausencias.py:815`, `app/ponto/management/commands/processar_alertas_avancados.py:189`, `app/chamados/services/pergunta_no_app.py:38,176`.

**Decisões propostas.**

1. Reconhecer a virada exclusivamente quando o turno fechado tiver `data_turno` igual à referência e `cross_meianoite` verdadeiro. L-085, L-002. (`app/docs/LEIS.md:60,119`, `app/ponto/turnos.py:329-331`)
2. Conservar as duas bordas, turno fechado, limite de 26 horas, data inválida retornando falso e a precedência das cobranças por marcos nomeados na ata. (`app/chamados/services/disputa_emissao.py:792-813,817-882`, `app/docs/LEIS.md:97`)
3. Retirar a derivação civil e o import que perder finalidade. L-111. (`app/docs/LEIS.md:139`, `app/chamados/services/disputa_emissao.py:792-813`)

**REDs.**

| Cadastro/batidas | Resposta pela regra e falha atual |
|---|---|
| D 23:50–07:50, E00:02/S07:50 D+1 | Jornada D resolvida. Hoje as duas datas civis iguais produzem falso. |
| D 19:00–07:00, E19:00 D/S07:00 D+1, referência D+1 | Falso. O par pertence a D. Hoje o predicado aceita D+1. |
| D 22:00–06:00, pausa 00:30–01:30, sem saída final | Falso. Turno aberto e intervalo não resolvem o chamado. |

Fundamentos `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123,137-148`, `app/chamados/services/disputa_emissao.py:786-814`, `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`. Execução [nao verificado].

**Mutantes e controles.** Reintroduzir discriminação civil, aceitar referência D+1, eliminar guarda de turno aberto, tratar turno diurno como virada, retirar precedência da ata. Controles `app/chamados/tests/test_cross_meianoite_nucleo.py:30-52`, `app/chamados/tests/test_c5_fabrica.py:33-41`, `app/chamados/tests/test_pergunta_no_app_causas.py:33-53`.

**Recorte do brief.** `app/chamados/services/disputa_emissao.py:786-814,817-894,1180-1237`, `app/ponto/turnos.py:255-331,1864-1878`, testes e leitores acima. Baixar dois J em `app/ponto/tests/test_contract_no_batida_date.py:173-174`, retirar a identidade B1 e suas duas ocorrências em `app/core/tests/test_medida_turno_do_par.py:202,260`, conservando os controles de registro.

**Mão única**, pela alteração simultânea da catraca em `ponto/tests` (`CLAUDE.md:159-174`). Conflito indicado no x_1 com COMPETENCIA-PAGA e possível ORFAS-VOLTOU. As obras constam de `app/docs/BACKLOG.md:2546,2261`. Arquivos candidatos efetivamente ocupados [nao verificado]. Aguardar dna1 e liberação dos selos.

## ESCALA-UTILS — sítio 3

**Fato.** O destino das marcas não consumidas pela montagem é decidido pela data civil de `locs[_k][0]`. A resposta de jornada por PK pertence ao juiz, incluindo a marca sem turno reclamante. (`app/escala/utils.py:1960-1983`, `app/ponto/turnos.py:3027-3054,3105-3114`)

**Leitores e escritores.**

- `locs_brutas` conserva timestamp, tipo, indicação de intervalo e objeto da batida. A grade controla consumo e sobras por linha. (`app/escala/utils.py:1452-1466,1536-1544,1569-1604,1894-1900,1962-1983`)
- A sobra participa do preenchimento de `I`, lista de órfãs, overlays e razões por ocorrência. (`app/escala/utils.py:1969-2001,1028-1059,2229-2232`)
- O cartório consome a grade apurável, escreve a ata e lavra o veredito da célula. (`app/ponto/services/cartorio.py:763-811,1361-1385,1616-1623,2192`)
- Leitores de grade em `app/ponto/services/espelho.py:512`, `app/relatorios/pdf_espelho.py:280`, `app/colaboradores/services/calendario.py:437-449`, `app/ponto/services/fechamento.py:600`. Exportação lê o veredito em `app/folha/export.py:1482`.

**Decisões propostas.**

1. Transportar o mapa por PK produzido pela mesma chamada que fornece `_turnos_pre`. O carregador entrega `(turnos, dias)`, porém `turnos_do_colab` e `turnos_para_grade` descartam o mapa. Expor essa resposta conjunta, mantendo os contratos dos outros leitores. L-002/L-085. (`app/ponto/turnos.py:1864-1878,3140-3235,3363-3372`, `app/docs/LEIS.md:60,119`)
2. Usar também esse destino julgado para a marca efetivamente sem reclamante. Preservar ordenação, consumo único, multiplicidade e identidade. (`app/ponto/turnos.py:3043-3054,3105-3114`, `app/escala/utils.py:1452-1466,1962-1983`)
3. Conservar a ata da montagem corrente como insumo da passagem final e transportar junto o mapa dessa passagem. A grade, sua reconciliação, o realizado e as razões das sobras precisam concordar com a resposta do juiz usada para lavrar. Acordo entre mapas após troca da ata deve ser provado pelos REDs de convergência. (`app/escala/utils.py:2013-2049,2198-2232`, `app/docs/LEIS.md:71,124`)
4. Remover a dependência da reconciliação de saída órfã em `data_turno + 1`. Consultar a ocorrência pela mesma identidade e linha decidida. Preservar as guardas de ponta fechada, marco apagado, cadastro L-084 e marco mais próximo. (`app/escala/utils.py:2070-2197`, `app/docs/LEIS.md:118,158`)
5. Preservar o universo apurável e o cru da exibição. O cartório já filtra retratadas e documenta a diferença da exibição. A autoridade prevê projeção crua com reapresentação das retratadas. (`app/ponto/services/cartorio.py:1361-1379`, `app/ponto/turnos.py:3117-3139`, `app/docs/LEIS.md:76`)
6. Atualizar o vigia da divergência ata × turno para reconhecer sobras nas linhas julgadas das atas novas, conservando a detecção nas atas históricas. Hoje o vigia procura a borda na ata do dia civil. (`app/ponto/services/vigia_pareador_celula.py:69-114`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`)

A forma existente de declarar recusa da grade quando não há resposta para uma PK está [nao verificado]. L-002/L-085 impedem resolver tal ausência pela conversão civil local.

**REDs.**

| Cadastro/batidas | Resposta e falha atual |
|---|---|
| D 23:50–07:50 sem pausa fixa, E00:02/S08:00 D+1. Grade com dia único D, tolerância de 1 minuto e marcas do pad | Provar antes que o juiz atribuiu ambas a D. A S fica fora do envelope do alinhamento, e hoje é descartada por D+1 não estar em `_idx_por_data`. Deve aparecer uma vez em D, como ponta quando cabível ou sobra. |
| Dois plantões, E/S D+1 00:02–07:50 e D+2 00:10–07:50 | Destinos D e D+1, respectivamente. Exercitar a passagem das marcas pelo ramo de sobra. |
| Cadastro 21:00–06:00, S09:00 D+1 sem entrada | Marca residual pertence a D+1. Atribuir todas as madrugadas à véspera viola o controle existente. |
| Duas ocorrências no mesmo minuto | Preservar as PKs e multiplicidade, inclusive no carimbo de razões. |
| Duas lavras consecutivas com os mesmos fatos | Mesma ata, mesmos turnos e minutos, sem inversão do papel causada pela ata anterior. |

Fundamentos `app/escala/utils.py:666-717,1849-1852,1962-1983,2070-2197`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/escala/tests/test_razao_sobra_fonte.py:101-131`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`. Alcance e execução dos novos REDs [nao verificado].

**Mutantes e controles.** Matar destino civil, destino por timestamp coincidente, descarte do pad que pertence à janela, leitura do mapa da ata antiga na passagem final, aritmética D+1 da reconciliação, alteração de cadastro incoerente, perda de ocorrência e perda do cru da exibição. Controles em `app/escala/tests/test_razao_sobra_fonte.py:87-131`, `app/escala/tests/test_saida_valida_vira_orfa.py:80-165`, `app/ponto/tests/test_bateria_lavratura.py:501-557,633-691`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:175-193,301-346`, `app/escala/tests/test_cobertura_parcial_periodo.py:342-350`, `app/escala/tests/test_grade_fuzz.py:75-110`, `app/ponto/tests/test_vigia_pareador_celula.py:77-88`.

**Recorte do brief.**

- `app/escala/utils.py:1028-1059,1405-1466,1536-1604,1733-1780,1849-1900,1950-2001,2013-2049,2070-2197,2198-2232,2484-2504`.
- `app/ponto/turnos.py:1864-1878,3027-3054,3105-3139,3140-3235,3363-3372`.
- `app/ponto/services/vigia_pareador_celula.py:69-114`.
- Cartório, leitores e testes citados acima. [nao verificado]
- Baixar um J, `app/ponto/tests/test_contract_no_batida_date.py:238`. B1 de `montar_grade_prevista_periodo_por_turno` passa de cinco para quatro ocorrências, preservando a identidade da função em `app/core/tests/test_medida_turno_do_par.py:210,268`.

**Mão única.** A fatia alcança célula, catracas em `ponto/tests` e as interfaces de turno. (`CLAUDE.md:159-174`). Espera ABONO-LE-O-CATALOGO conforme x_1, obra registrada em `app/docs/BACKLOG.md:2326`, além da liberação dos selos e da autoridade entregue pela INTERVALO. Ocupações efetivas dos arquivos [nao verificado].

**Perguntas de lei.** Zero nas duas fatias. A atribuição está determinada pela L-085, L-020 e L-002. (`app/docs/LEIS.md:60,71,119`) Coerência da passagem de mapas, existência de recusa da grade e cobertura dos REDs exigem conferência de construção [nao verificado]. Nenhum arquivo criado, editado ou apagado.

## 19/12 19:35 · sessao 1ccf38488b4b · - · - · origem=Ronald (tmux)

## Etapa 4 — isolamento da volta

**Objetivo e medida.** Reduzir os 341 minutos de ambiente registrados em sete dias, correspondentes a 14 registros, um deles sem duração conhecida. Medir novamente em janela equivalente, por tentativa única, distinguindo espera, execução, causa, cobertura do registro e quantidade de testes executados. Os 211 minutos dos selos de host não devem ser somados automaticamente, pois a sobreposição permanece [nao verificado]. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:67`, x_1, x_2)

**Contrato do instrumento.** O orquestrador despacha uma tentativa com árvore, base, mapa, recursos, versão dos instrumentos e saídas identificadas. A porta conserva Ruff, seleção de impacto, contratos estruturais e selos de host pelo escopo vigente. A seleção conservadora de inteira continua válida. São preservadas as precedências dos rc e os limites vigentes de espera e execução, inclusive 300 segundos por selo, 420 para o censo e desconto das leituras do MUNDO. O teto total da volta fica [nao verificado]. (`bin/volta_intermediaria.sh:38–109`, `bin/suite_impacto.py:34–71,181–233,289–325`, `bin/suite_impacto_host.sh:16–68`, `CLAUDE.md:142–150`)

**Estados e morte.** A tentativa tem área descartável e manifesto próprios. O registro é escritor único dos estados reservado, rodando e terminado, o juiz mantém a decisão, o titular mantém os recursos até prova de encerramento. Morte sem veredito exige reconciliação do executor, grupo, contêiner e pedido remoto. Incerteza impede novo GO e promove divergência à sessão. Cancelamento de volta superada pertence ao orquestrador, com execução mecânica pelo supervisor. (`app/docs/CORTES.md:748,754–758`, `app/docs/PROMPTS.md:3906`, x_5, `registro_job.py::recupera`)

**Peças.**

- Absorver execução, montagem, jaula, coleta e publicação mecânica. (`bin/volta_intermediaria.sh:43–82`, `bin/suite_impacto_host.sh:147–220,282–435`, `bin/arvore_do_push.sh:35–83,94–104`)
- Preservar seleção de escopo, consumidor do mapa, fonte única dos labels, prioridade dos vereditos, trava do banco e regras da pista. (`bin/suite_impacto.py:181–233,289–325`, `bin/suite.sh:255–347,366–410`, `bin/trava_teste.sh:21–42`)
- Eliminar, nos jobs migrados, compensações por resíduos de montagem e reutilização da saída. Desligar leitores X na etapa 6, conforme o quadro. (`bin/suite.sh:43–103`, `bin/volta_intermediaria.sh:42,105–109`, x_2)

**Pétrea.** Os executores comuns da volta não integram diretamente a lista fechada. Leis, configuração protegida e selos que nomeiem arquivos da lista na base ou candidata exigem mão única, Opus final e `APROVA-DIFF`. A cópia já incorpora a distinção entre a lista pétrea e os resíduos exclusivamente Opus. (`bin/codex_pergunta.sh:338–359`, `bin/mao_unica.py:155–169,254–268`, `CLAUDE.md:293–307`)

**Fatias propostas.**

1. Materialização e identidade. RED para duas tentativas concorrentes com alteração posterior de HEAD, mapa e montagem. Mutantes usando HEAD móvel, mapa corrente ou árvore viva. (`bin/tests/test_suite_impacto.py:837–858`)
2. Jaula, Ruff e host. RED de escrita externa, alias Git errado, rename/ignorado no escopo, falha de montagem, timeout comprovado e rc124 sem disparo. Mutantes desligando jaula, montando RW, omitindo origem de rename ou classificando por rc isolado. (`bin/suite_impacto_host.sh:16–68,147–249`, `bin/tests/test_suite_impacto.py:774–819,957–1035`)
3. Recursos, morte e veredito. RED de TERM/KILL antes/depois do GO, executor remoto ainda vivo e conclusão divergente. Mutantes liberando recurso cedo, aceitando zero do trap ou repetindo após aceite na pista. (`bin/suite.sh:659–789`, x_5, `registro_job.py::executa`, `::termina`, `::recupera`)
4. Equivalência e efeito real. RED comparando saídas, seleção, argv, identidade e vereditos. Mutantes omitindo selos ou reutilizando recibo de outra tentativa. (`bin/volta_intermediaria.sh:38–109`, `bin/suite_impacto.py:289–325`)

**Dependências a13.** Identidade, parentesco e estados via `reserva/rodando/anota`; fecho único e separação de `rc_executor`/`rc_job` via `termina` e `fecha --decidido`; medição via `medida`, `_cobertura` e `_perdas`. Faltam no diff garantias de associação da volta ao SHA, digest da evidência, identificação do contêiner e recuperação de execução externa. Abertura do registro é fail-open. As medições por duração e janela fechada exigem extensão explícita. (x_5, `bin/registro_job.py`, hunk `+1,742`; `bin/volta_intermediaria.sh`, hunk `+13,37`)

**Pergunta de lei.** Se o isolamento exigir alterar a fonte das leituras confiáveis do MUNDO ou impor exclusividade permanente da VM, qual o alcance autorizado? As leis lidas preservam seleção, rota e trava por banco. O aval específico fornecido restringe a exclusividade da VM à bateria de host da ESMERIL. Eles não autorizam essa alteração geral. A materialização por tentativa preservando a porta confiável pode ser decidida desde já. (`CLAUDE.md:142–150`, `.claude/skills/suite-e-pistas/SKILL.md:13–26,47–54`, `bin/suite_impacto_host.sh:376–431`, x_6)

Leitura concluída sem execução de instrumentos ou alteração de arquivos.

## 19/12 19:35 · sessao 4ac1619099d1 · - · - · origem=Ronald (tmux)

**Etapa 5 — isolamento da inteira. Contrato entregue ao consolidador.**

Dependências da a13 identificadas em quatro grupos:

1. Identidade, ciclo de vida, publicação exclusiva e recuperação conservadora.
2. RC bruto, RC julgado, causa, evidência e declaração explícita de encerramento.
3. Identidade dos pedidos remotos, recursos declarados e vínculo entre tentativas.
4. Medida de cobertura, causas e tentativas sem conclusão.

A admissão por peso e o servidor versionado das pistas constituem dependência distinta, autorizada pelo corte PISTA-PESO. (`app/docs/CORTES.md:793`)

A referência é de 166 minutos desperdiçados por ambiente em sete dias. O isolamento precisa preservar a certificação pelas três provas vigentes e a execução na pista do aceite. (`logs/ESMERIL-DA-FABRICA/mapa_runner/r.md:68`, `bin/pista_certifica.sh:2–25`)

A13 ainda não pousou e sua implementação remota, seu efeito real e a medida posterior permanecem [nao verificado]. [nao verificado]

Nenhum arquivo foi alterado.

## 19/12 19:35 · sessao 43a3a41df44e · - · - · origem=Ronald (tmux)

**Etapa 3 — contrato definido, condicionado ao pouso da etapa 1.** [nao verificado]

O corte vigente determina o orquestrador sobre o registro do job, proíbe construí-lo sobre o `--encadeia` antigo e exige zero passos elegíveis parados com vaga livre. (`app/docs/CORTES.md:754-758`)

- **Medida:** 276 turnos e 1,208 ponto de cota em 99 minutos, equivalentes a 167,27 turnos/h e 0,732 ponto/h. Comparar as mesmas janelas COLHE-AUTO, carga, RETOMA-VAGA e uso total. Exigir também um LANCADO real e ausência de passos elegíveis ociosos. (`x_3`, `logs/ESMERIL-DA-FABRICA/fatia3b_contrato/r.md:51`, `app/docs/CORTES.md:756`)
- **Estado:** declaração imutável, chave lógica do passo, identidade distinta por tentativa, aceite do juiz vinculado à identidade e evidência. O orquestrador é escritor do despacho e consumo. O registro da a13 é escritor da tentativa. A porta fornece o veredito. Juízes decidem política. (`app/docs/CORTES.md:748`, `754-758`)
- **Morte e concorrência:** reserva recuperável somente com prova de ausência de execução. Depois de GO, conciliar executor, lease e recurso externo antes de repetir. Morte comprovada sem resultado devolve divergência. A janela de despacho começa no aceite elegível. (`bin/acorda.py:147-245`, `bin/rc_sem_colher.py:351-411`)
- **Dependências a13:** cinco grupos, identificados em `x_5`, `bin/registro_job.py:1-742`. Identidade e publicação (`reserva`, `rodando`), terminal imutável (`termina`, `_resultado`, `--decidido`), vida e recuperação (`vida`, `_pode_recuperar`, `recupera`), abertura perdida e prazo (`abre_porta`, `executa`, `_abertura_perdida`, R4/R14/R15/R16), cobertura e medida (`medida`, `_cobertura`). A colisão explícita de ID ainda permite executar sem registro, demonstrada por R16. O registro requer um mecanismo de exclusão de despacho. (`x_5`, `bin/tests/test_registro_job.sh:1-621`)
- **Fatias:** declaração e recibo; reserva, concorrência e recuperação; encadeamento autorizado e aceites; exceções, despertador e troca de autoridade. Casos RED e mutantes enviados ao agente principal.
- **Pétrea:** aplicar a lista atual de `bin/codex_pergunta.sh:345-358` e o rito de `CLAUDE.md:293-307`. O pouso da mudança está registrado em `app/docs/BACKLOG.md:2986`. Cron antigo permanece até o pouso do orquestrador. (`app/docs/CORTES.md:787`)
- **Correções no x_3:** preservar a matriz de eventos, provas, limites, LAÇO e medida. Substituir PROXIMO/r.rc/mtime como autoridade pelo registro e pela declaração de despacho. Respeitar mutantes uma vez antes do final. A cura do corte de anexos permanece registrada, sem construtor. (`app/docs/CORTES.md:739`, `754-758`, `app/docs/BACKLOG.md:3368`)

**Pergunta de lei 1.** Qual autoridade pode substituir a conferência da sessão no RED-CERTO e na triagem de achados novos? As regras exigem a conferência do motivo e mutante, aprovação do RED e triagem de todo achado. O corte posterior modifica o momento dos mutantes e fixa o objetivo de reduzir acordadas, sem definir a delegação dessas decisões. (`.claude/skills/codex-e-agentes/SKILL.md:21-23`, `.claude/skills/cura-e-selos/SKILL.md:42-57`, `app/docs/CORTES.md:739`, `754-758`)

Nenhuma execução ou alteração de arquivo efetuada.

## 19/12 19:31 · sessao c70d72ae2ba4 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a prioridade das vagas e a abrangencia do bloqueio de obras novas | onde: app/docs/CORTES.md:822, app/docs/RELATO.md:6456-6457

## DIVERGENCIA

1. **Prioridade das três leituras.** O item (2) dá preferência às leituras quando houver espera de pista superior a 30 minutos. A ORDEM-VIVA-1912-1012 reserva a primeira vaga à cadeia SELOS-LENTOS → B3 → ESMERIL e à PISTA-PESO, quando houver passo andável. O aval altera essa precedência sem declarar `corte Ronald`. (`app/docs/CORTES.md:822`, `CLAUDE.md:208-212`, `.claude/skills/fila-e-dossie/SKILL.md:16-35`)

2. **Bloqueio indiscriminado de obras novas.** O item (2) retém qualquer obra nova admitida pela ENTRADA-DE-OBRA. PECA-E-PISTA restringe esse bloqueio à fila livre, preservando o topo da ORDEM VIVA. A definição vigente de pista cheia exige ocupação confirmada nas duas pistas. A espera de um job por 30 minutos é um critério diferente. (`app/docs/PROMPTS.md:3906`, `app/docs/RELATO.md:6456-6457`, `app/docs/BACKLOG.md:3389`)

## NOTA — conferência dos estados

| Item do aval | Conferência |
|---|---|
| DIA-DA-BATIDA | Confere. dna1 está verificada sem bloqueio, aguardando INTERVALO, rebase, baixa da catraca, inteira e opus final. (x_2, PROXIMO, 19/12 18:11) |
| Seis desenhos do censo_16 | Já entregues. O V4 preserva expressamente os desenhos colhidos. (`app/docs/RELATO.md:1494-1496`, `app/docs/CORTES.md:836`) |
| ESMERIL, a13 em voo | Confere. Treze mutantes mortos, volta aguardando VM. Pouso ainda pendente. (x_2, PROXIMO e RUNNER, 19/12 19:17) | [nao verificado]
| Congelamento da 3b | Confere para o construtor sobre o wrapper antigo. O corte das 13:45 autorizou o objetivo do orquestrador sobre o runner, condicionado ao pouso do registro do job. (`app/docs/CORTES.md:754-757`) |
| Etapas 3, 4 e 5 | Confere. Orquestrador, isolamento da volta e isolamento da inteira. Todas ainda sem início registrado. (x_2, RUNNER.md, 19:17) |
| PIRAMIDE P0 fechado | Confere. 1.031 faces, diferença zero, 124 fichas com dinheiro correspondentes a 216 faces. O PROXIMO está desatualizado. (x_2, RELATO:424, leitura_c19 e PROXIMO) |
| Dial 2 | Confere. (`bin/codex_vagas.conf:1`, `app/docs/CORTES.md:790`) |
| Espera superior a 30 minutos e custo de 0,1 a 0,25% por rodada | [nao verificado] |

## NOTA — conformidade com as demais leis

- **L-117 e PARADA 3.** O rascunho solicitado para P1 é compatível com a moratória. Cada pergunta publicada precisa demonstrar a lacuna real, citar as leis candidatas e explicar por que elas não respondem. Questão resolvida pela lei escrita recebe `DECIDIDO PELA LEI`. (`app/docs/LEIS.md:140`, `CLAUDE.md:193-203,219-228`)
- **PARADA 2, 4 e 5.** As leituras são permitidas. Eventual ampliação do `!`, pergunta de desenho ou liberação de B3 segue seu rito próprio. O encaixe técnico cabe ao Code. (`CLAUDE.md:190-192`, `.claude/skills/paradas-e-avais/SKILL.md:20-44`)
- **ENTRADA-DE-OBRA.** Incluir a quarta pergunta sobre peça padrão de mercado. O x_2 também registra ENTRADA-E-LACO-POR-CLASSE-1912-1600, cujo texto integral está [nao verificado]. (`app/docs/PROMPTS.md:3906`, x_2 CORTES:852)
- **DOSSIE-ANTES-DO-CONSTRUTOR.** O objetivo de abrir a fatia seguinte imediatamente exige dossiê completo, conferido, pré-requisitos pousados e vaga disponível. (`.claude/skills/fila-e-dossie/SKILL.md:32-35`)
- **Registros.** A atualização do PROXIMO e as perguntas no RELATO cabem ao Code na colheita. (`.claude/skills/codex-e-agentes/SKILL.md:16-21`, `CLAUDE.md:204-207`)

## O que entregar às três leituras

### A. DIA-DA-BATIDA-JUIZ-UNICO

- **censo_16 integral**, com as dez fatias, autoridades, leitores, REDs e as duas catracas compartilhadas. O trecho fornecido termina no sítio 4. (x_2, censo_16 resumo)
- Laudos **desenho_a e desenho_b**, cobrindo os sítios 5, 6, 7, 11, 15 e 16. (`app/docs/RELATO.md:1483,1494-1496`)
- Dossiês e laudos da prop4 e dna1, inventário dos arquivos em voo na INTERVALO e situação atual das duas catracas. A lista exata das fatias ainda sem construtor está [nao verificado]. (x_2, PROXIMO, 14:03-18:11)
- V4 integral, casos de origem da MOTOR, contraexemplos n1v/n1y e quatro invariantes. (`app/docs/CORTES.md:829,834-839`)

**Entrega esperada:** dossiê por fatia restante, com trechos de código, censo fechado, contrato de entrada, matriz RED, padrão, dependências e perguntas de lei. (`.claude/skills/fila-e-dossie/SKILL.md:32-35`, x_2, CONSTRUTOR-COM-RECORTE)

### B. ESMERIL-DA-FABRICA

- **mapa_runner/r.md integral**, **fatia3b_contrato/r.md**, dossiê do registro do job e RUNNER.md atualizado. (`app/docs/BACKLOG.md:2985`, `app/docs/RELATO.md:6933`, x_2, RUNNER.md)
- Cortes do registro, orquestrador, ESTOQUE-PARADO e V2 da volta. Incluir diff e laudos da a13 disponíveis na colheita. (`app/docs/CORTES.md:748,754-757,787`, x_2, CORTES:860 e PROXIMO)
- Referências já medidas para os contratos: 276 turnos e 1,208 ponto de cota em 99 minutos, 341 minutos perdidos na volta e 166 na inteira. (x_2, RUNNER.md)

**Entrega esperada:** três contratos com responsáveis, dependências, falhas, limites, medidas de aceite e desligamento, preservando a política nos juízes. (`.claude/skills/fila-e-dossie/SKILL.md:36`, `app/docs/CORTES.md:748,754-757`)

### C. PIRAMIDE-DOS-JUIZES

- Aval original com as quatro camadas e etapas P0–P4. (`app/docs/PROMPTS.md:3602`)
- **leitura_c19 integral**, manifesto c16 e deltas c5/c14, fichas da c15 e mapa consolidado das perguntas, juízes e consumidores. (x_2, leitura_c19)
- RELATO:424 vivo e leis existentes sobre autoridade, célula soberana e escritor único. (x_2, RELATO:424, `CLAUDE.md:12-28`, `app/docs/LEIS.md:71`)

**Entrega esperada:** perguntas de lei de camada com juízes identificados, lacuna demonstrada, duas opções e seus custos. Preservar as ressalvas existentes sobre leitores exaustivos, despachos dinâmicos, cliente móvel e produção [nao verificado]. (x_2, leitura_c19, `CLAUDE.md:199-203,220-221`)

**Cuidado comum aos três despachos:** entregar recortes completos em lotes. O wrapper limita o conjunto dos anexos raspados a 300.000 bytes, com possibilidade de truncamento da evidência. (`bin/codex_pergunta.sh:948-952`)



## 19/12 19:25 · sessao 7db0c16f31d5 · O38 · leitura · origem=Code

RESUMO: achado | proximo: medir os desfechos e corrigir o retorno na origem | onde: app/chamados/services/validacao.py:912

## 1. JÁ FAZ?

**Parcialmente. O38 continua procedente.** A casca web já informa recusas, mas o serviço ainda termina com “Pergunta validada e ponto gravado no espelho” mesmo quando a resposta pertence ao ramo `escolha`, cuja resolução ocorre sem criar Batida. `app/chamados/services/acoes_disputa.py:42-74`, `app/chamados/services/validacao.py:912-913`, `app/chamados/services/materializacao.py:1865-1884`.

Os outros dois requisitos continuam pendentes. O fio informa quantas respostas aguardam validação, sem identificar explicitamente cada marco e PK, e cada toast cria uma nova caixa. `app/chamados/services/explicador.py:193-195`, `app/templates/chamados/partials/modal_fio.html:473-489`, `app/templates/core/_dialogo.html:35-43`.

## 2. QUANTO AFETA?

O registro histórico encontrou 105 perguntas validadas sem `materializada_em`, das quais 90 em disputas abertas. Eram 52 do universo-alvo do materializador e 53 fora dele. `app/docs/BACKLOG.md:1499`.

A incidência atual em produção está [nao verificado].

### Consulta somente leitura

Primeiro, reproduzir a contagem histórica e medir o universo vigente pela sequência de decisões. Campos confirmados em `app/chamados/models.py:3020-3052`, `:3170-3173`, `:4165-4227`, `:4295-4320` e `app/ponto/models.py:45-49`, `:72`.

```python
from django.db.models import Exists, OuterRef, Count
from chamados.models import PerguntaDisputa as P
from ponto.models import Batida

historico = P.objects.filter(
    validada_em__isnull=False,
    materializada_em__isnull=True,
)
print(historico.count())
print(historico.filter(disputa__fechada_em__isnull=True).count())

vigentes = P.objects.filter(P.q_validada_pelo_ato()).annotate(
    tem_batida=Exists(
        Batida.objects.filter(
            pergunta_origem_id=OuterRef('pk'),
            retratada_em__isnull=True,
        )
    )
)

print(list(vigentes.values(
    'tipo_resposta', 'motivo', 'via_resolucao',
    'tem_batida', 'recusa_motivo',
).annotate(
    perguntas=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
)))
```

A ausência de FK é um indicador de investigação. O vínculo poderá faltar em registros históricos, e a batida pode ter sido registrada anteriormente. `app/ponto/models.py:45-49`, `app/chamados/services/materializacao.py:1567-1581`.

Para medir o lastro efetivo, já existe um censo somente leitura que distingue ausência de plantio, plantio fora do slot e slot não derivável. `app/chamados/services/vigia_carimbo.py:52-79`, `:114-144`.

```python
from chamados.services.vigia_carimbo import censo

print(censo())
```

Para contar tentativas recusadas, cruzar a trilha existente com as perguntas. `app/core/models.py:295-307`, `app/chamados/services/validacao.py:872-889`, `app/chamados/services/acoes_disputa.py:29-32`.

```python
from core.models import LogAuditoria

print(list(LogAuditoria.objects.filter(
    modelo='PerguntaDisputa',
    acao__in=[
        'val_perg_disp',
        'val_perg_nao_gravou',
        'validacao_devolvida',
        'validar_pergunta_plantio_mudou',
        'veto_competencia_do_fato',
    ],
).values('acao').annotate(
    tentativas=Count('pk'),
    perguntas=Count('objeto_id', distinct=True),
)))
```

Para o caso nominal 25092, consultar também `FechamentoMensal` pelo mês e ano retornados por `janela_atual(data_evento, empresa)`, `PeriodoFechado` da mesma empresa e as Batidas do slot. A guarda de plantio consulta o status mensal, enquanto a tranca do dia consulta o período da empresa. `app/ponto/models.py:403-415`, `:956-985`, `app/ponto/janelas.py:72-75`, `:87-104`, `app/chamados/juizes.py:2337-2355`.

Quantidade de toasts efetivamente apresentados ao DP [nao verificado]. A trilha registra operações e recusas, e o toast é produzido no navegador. `app/core/model​s.py:295-307`, `app/templates/core/_dialogo.html:78-86`.

## 3. CABE NA ORIGEM?

**Sim, para o defeito de comunicação.** O materializador já conhece a Batida retornada, a criação naquele toque, o reuso e o motivo da recusa. A validação descarta parte dessas informações antes de compor sua mensagem. `app/ponto/registro_batida.py:171-230`, `app/chamados/services/materializacao.py:1576-1581`, `:1685-1708`, `app/chamados/services/validacao.py:835-865`.

A cura proposta é devolver o desfecho efetivo por pergunta e fazer todas as cascas consumirem esse resultado. Juízes novos previstos = 0. `app/docs/BACKLOG.md:1499`, `app/docs/LEIS.md:59-61`.

## 4. DEPENDE DE JUIZ EM OBRA?

**Consome autoridades envolvidas em obras vivas. A correção do aviso pode ser construída preservando essas autoridades.** `app/chamados/services/materializacao.py:509-565`, `:856-931`, `:1683-1689`.

| Obra viva | Interseção com O38 |
|---|---|
| ROTULO-APLICADA-SEM-BATIDA | Sobreposição direta. A testemunha ainda devolve `aplicada` pelo carimbo. A obra registrou 361 perguntas de 88 colaboradores. `app/chamados/services/materializacao.py:970-975`, `app/docs/BACKLOG.md:2520`. |
| COMPETENCIA-PAGA-UM-JUIZ | A validação consome K6 e F6. Preservar as guardas e seus retornos durante a correção textual. `app/chamados/services/validacao.py:214-240`, `app/docs/BACKLOG.md:2546`. |
| INTERVALO-PRE-ASSINALADO-CONTRATO / DIA-DA-BATIDA-JUIZ-UNICO | O plantio consome o juiz do par, os marcos da célula e o dia do turno. `app/chamados/services/validacao.py:657-688`, `app/chamados/services/materializacao.py:509-565`, `:1683-1689`, `app/docs/BACKLOG.md:1929`, `:2923`. |
| VINCULO-DE-HOJE-FORA-DO-CENSO / O50-CELULA-APOS-DESLIGAMENTO / BUG-ORFAO-COM-PAR | A declaração consome a grade e a identidade do fato. A validação verifica o encerramento por desligamento. `app/chamados/services/declaracao_texto.py:87-113`, `app/chamados/services/validacao.py:761-763`, `app/docs/BACKLOG.md:1513`, `:1953`, `:3448`. |
| ABONO-LE-O-CATALOGO / AVISO-ABONO-EM-DIA-TRABALHADO | Interseção pelos efeitos de ausência. A escolha pode declarar falta pela porta existente. `app/chamados/services/materializacao.py:1064-1087`, `:1873-1884`, `app/docs/BACKLOG.md:2326`, `:2920`. |
| FOLGA-TRABALHADA-RESOLVE | O aceite de folga já decide o dia por porta própria e tem mensagens próprias. `app/chamados/services/validacao.py:514-541`, `:577-587`, `app/docs/BACKLOG.md:1159`. |
| A4-PUSH-E-BOTAO-DA-ESPERA | Pertence à comunicação das esperas de ausência. Dependência direta da validação de resposta [nao verificado]. `app/docs/BACKLOG.md:3485`. |

**Classe parcialmente curada em outras obras.** O39 absorveu o item (a) de O38, mas O44 suspendeu O39 e alterou a regra da tranca. O199 curou o aceite de folga. O261 devolve a validação de horário recusada quando a pergunta continua pendente. `app/docs/BACKLOG.md:1500`, `:1505`, `:1654`, `app/chamados/services/validacao.py:243-265`.

---

## 5. As portas até o aviso

| Porta | Caminho e resultado visível |
|---|---|
| Web, detalhe do chamado | Exige pergunta pertencente ao cartão e disputa aberta. Chama `acao_validar_pergunta`, que traduz a recusa e devolve mensagem por HX-Trigger ou redirect. `app/chamados/views.py:407-452`, `:516-535`, `app/chamados/services/acoes_disputa.py:13-74`. |
| Modal e fio | Compartilham `processar_post_fio`. Aceitam inclusive pergunta viva em disputa fechada, com `sem_reabrir`. Usam o mesmo adaptador do serviço. `app/chamados/views.py:694-709`, `:904-989`, `app/chamados/services/fio.py:845-889`. |
| Lote classe A | Conta validações pelo ato persistido. Contudo, usa o tipo do aviso para determinar `nao_gravados`. Uma gravação bem-sucedida com aviso de irmã travada pode entrar nessa lista. `app/chamados/services/validacao.py:1208-1226`, `app/chamados/services/acoes_disputa.py:68-74`. |
| Tela do lote | Mostra motivos dos recusados, mas somente referências dos `nao_gravados`. O copiloto ignora esta última lista e pode anunciar “Todos entraram”. `app/templates/chamados/partials/_lote_preview.html:6-10`, `app/templates/core/_copiloto.html:248-258`. |
| Validação inline | Conta pelo tipo `sucesso`. Quando há sucesso parcial, o texto final omite avisos dos demais itens. `app/chamados/views_cobrar.py:204-232`, `app/templates/chamados/partials/_lista_chamados.html:150-172`. |
| Veredito da célula | `resolver_horario` consulta as guardas de competência, chama `validar_pergunta` com `somente_pergunta=True` e devolve `ok` mais os erros concatenados ou `msg`. `app/ponto/services/veredito_celula.py:259-315`, `app/ponto/views.py:3550-3553`. |
| Declaração por texto | O serviço chama `validar_pergunta`, mas descarta `erros`, `devolvida` e `irmas`. O detalhe mostra somente `msg`. Uma recusa cujo motivo esteja em `erros` perde a explicação. `app/chamados/services/declaracao_texto.py:745-749`, `app/chamados/views.py:510-514`. |
| Declaração pelo modal | **Botão sem ação correspondente.** O formulário posta `aplicar_declaracao_texto`, mas o roteador do fio não trata essa ação e cai em “Nada a fazer.” `app/templates/chamados/partials/modal_fio.html:138-145`, `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:760-819`, `:981-1019`. |
| Correção de resposta | Também chama a validação central, mas substitui o sucesso pela frase fixa de horário corrigido e gravado, perdendo a informação de reuso. `app/chamados/services/acoes_disputa.py:439-455`. |

Há ainda dois consumidores sem toast do DP. A API de foto conta `r.ok`, e o comando `validar_classe_a` agrega resultados e exige autor existente. `app/api/foto_recebida.py:92-99`, `app/chamados/management/commands/validar_classe_a.py:105-138`.

## 6. Cada desfecho do serviço

| Desfecho | Serviço e aviso atual | Corresponde ao fato? |
|---|---|---|
| Batida nova | `ok=True`, `estado=validada`, “ponto gravado no espelho”. `app/chamados/services/validacao.py:912-913`. | Sim, quando a Batida foi efetivamente criada. `app/ponto/registro_batida.py:223-230`. |
| Batida reaproveitada | `ok=True`, `ja_no_espelho`, mensagem de que a batida já existia. `app/chamados/services/validacao.py:903-907`. | Geralmente sim. Há risco de atribuir à principal o primeiro reuso de uma irmã, pois a lista é agregada. `app/chamados/services/validacao.py:863-864`. |
| Escolha sem Batida | Materializador retorna `True` por resolução da escolha, podendo declarar ausência. A validação anuncia ponto gravado. `app/chamados/services/materializacao.py:1865-1884`, `app/chamados/services/validacao.py:912-913`. | **Não. Defeito confirmado por desenho.** |
| Pergunta previamente materializada | A unidade e o lote pulam o plantio. A validação pode chegar ao sucesso genérico. `app/chamados/services/validacao.py:829-835`, `app/chamados/services/materializacao.py:2479-2488`. | O carimbo sozinho é insuficiente para afirmar gravação. |
| Competência trancada, `PeriodoFechado` | O44 permite o toque humano na validação geral. O Resolver dia, por sua vez, retorna `False, 'Competência trancada.'` pela guarda própria. `app/chamados/services/materializacao.py:2178-2180`, `app/ponto/services/veredito_celula.py:262-267`. | A regra atual distingue os caminhos. Os testes expressamente exigem que a tranca isolada permita a validação geral. `app/chamados/tests/test_validacao_respeita_tranca.py:57-80`. |
| Competência aprovada/exportada, F6 | `registrar_batida` retorna `(None, motivo)` com “reabra antes de ajustar”. A validação devolve `nao_gravou`, podendo desfazer o carimbo. `app/ponto/janelas.py:100-104`, `app/ponto/registro_batida.py:205-210`, `app/chamados/services/validacao.py:881-896`. | A recusa aparece, mas o catálogo afirma “a validacao existe” inclusive quando o prefixo diz que a validação foi devolvida. `app/chamados/catalogo/recusa.py:54-59`, `app/chamados/services/acoes_disputa.py:45-51`. |
| Competência entregue, K6 | Retorno `ok=False`, `bloqueada_competencia_entregue`, motivo e indicação de Pauta DP. Guarda específica das metades de intervalo na validação geral. `app/chamados/services/validacao.py:214-240`, `app/chamados/services/materializacao.py:872-894`. | Sim, a guarda fala expressamente e precede o carimbo. |
| Colisão | O registro recusa com motivo. O materializador pode encerrar pela via `fato_ocupado` quando o carimbo é aceito, ou manter a pergunta pendente. `app/ponto/registro_batida.py:213-220`, `app/chamados/services/materializacao.py:1921-1933`, `app/chamados/models.py:3846-3852`. | A tela informa a colisão. A instrução “depois valide novamente” é inadequada quando a pergunta ficou terminal e já validada. `app/chamados/catalogo/recusa.py:85-89`, `app/chamados/services/validacao.py:781-783`. |
| Disputa fechada | Detalhe local recusa. Fio e Resolver podem validar uma pergunta ainda viva. O retorno do materializador contém `disputa_fechada`, que a validação central não propaga. `app/chamados/services/validacao.py:765-772`, `app/chamados/services/fio.py:845-889`, `app/ponto/services/veredito_celula.py:278-315`, `app/chamados/services/materializacao.py:2495-2501`. | A mensagem pode informar corretamente a validação, porém omite a situação final da disputa. |
| Sem autor | `validar_pergunta` admite `autor=None` no carimbo. Os dois campos de autoria são anuláveis. `Disputa.fechar()` exige autor e pode levantar `ValueError` depois da validação/materialização. `app/chamados/services/validacao.py:165-180`, `app/chamados/models.py:4295-4301`, `:4852-4857`, `:2240-2241`. | Falta retorno específico `sem_autor` na porta central. A execução sem autor pelas telas autenticadas está [nao verificado]. O comando já recusa autor inexistente. `app/chamados/management/commands/validar_classe_a.py:105-109`. |
| Recusa genérica do registro | Exceções e reprovações viram `erros`; `_carimbar_recusa` registra o motivo. A web traduz pelo catálogo, a célula mostra o erro cru e a declaração perde o detalhe. `app/chamados/services/materializacao.py:2249-2265`, `app/chamados/catalogo/recusa.py:96-107`, `app/ponto/services/veredito_celula.py:315`, `app/chamados/services/declaracao_texto.py:749`. | Parcial. A informação existe na origem e se perde em consumidores. |
| Projeção adiada | A validação grava ato e coluna juntos e emite `EventoCelula`. O consumidor roda pelo cron a cada minuto e pode deixar o evento pendente para nova passada. `app/chamados/models.py:5328-5355`, `:4043-4064`, `app/config/crons.py:429`, `app/chamados/reconciliador.py:1722-1732`. | A validação não informa o estado da projeção ao DP. Falhas do recálculo mensal também ficam em log. `app/ponto/services/fechamento.py:2285-2299`, `app/chamados/services/validacao.py:912-913`. |

O RED original precisa distinguir **tranca da empresa, aprovação mensal e competência entregue**, conforme as guardas vigentes. `app/docs/BACKLOG.md:1499`, `app/ponto/janelas.py:87-104`, `app/chamados/services/materializacao.py:872-894`.

## 7. Fio e toasts

- **Marco faltante:** o item já possui `pergunta_id`, texto, dia e estado `aguarda_validacao`. A gaveta mostra “Resposta aguardando decisão”, mas deixa o PK fora do texto visível. `app/chamados/services/explicador.py:96-109`, `app/templates/chamados/partials/modal_fio.html:473-489`.
- **Quem impede o fechamento:** já existe `DisputaSupervisao.respostas_sem_veredito`, consumida por `pode_fechar`. O marco tem identidade persistida em `instancia_marco`. `app/chamados/models.py:2082-2146`, `:3030-3037`.
- **Empilhamento:** sim. Cada chamada cria um `div`, acrescenta ao contêiner e espera dez segundos para removê-lo. Nove avisos rápidos podem ocupar nove caixas. Ambas as cascas usam o componente. `app/templates/core/_dialogo.html:26-43`, `app/templates/base.html:405`, `app/templates/base_app.html:145`.

## 8. Desenho mínimo para construção

Proposta de alterações, derivada dos pontos acima.

| Trecho | Mudança |
|---|---|
| `app/chamados/services/materializacao.py:1576-1581`, `:1685-1698`, `:2098-2113` | Transportar o desfecho por PK, identificando Batida criada ou reaproveitada, decisão sem batida, recusa e eventual efeito pendente. |
| `app/chamados/services/validacao.py:705`, `:835-913` | Fazer o resultado final consumir o desfecho da própria pergunta. Preservar erros e reusos por dono. Verificar autor antes do carimbo. |
| `app/chamados/catalogo/recusa.py:54-59`, `:85-89` | Ajustar a mensagem para respeitar se a validação ficou, se a pergunta encerrou e qual recusa ocorreu. |
| `app/chamados/services/acoes_disputa.py:33-74`, `:439-455` | Compartilhar a apresentação do resultado com as demais portas. |
| `app/chamados/services/validacao.py:1208-1226`, `app/chamados/views_cobrar.py:204-232` | Contabilizar o resultado de negócio por pergunta, exibindo os motivos de todas as recusas. |
| `app/chamados/services/declaracao_texto.py:747-749`, `app/chamados/services/fio.py:818-827` | Preservar o retorno integral e religar a ação do formulário do modal pela guarda existente. |
| `app/ponto/services/veredito_celula.py:310-315` | Usar a mesma apresentação do resultado. |
| `app/chamados/services/explicador.py:96-109`, `app/templates/chamados/partials/modal_fio.html:473-489` | Exibir `falta validar: <marco> (<pk>)`, consumindo a lista existente que o C7 consulta. |
| `app/templates/core/_dialogo.html:26-43` | Uma caixa por conjunto de avisos consecutivos, total acumulado e motivos distintos preservados. |

### Campos envolvidos

| Campo | Escritor e leitor existentes |
|---|---|
| `validada_em`, `validada_por` | `_carimbar_validacao` e `devolver_validacao_recusada` pela sequência. Leitores `DecisaoPergunta.composta`, validação e lote. `app/chamados/services/validacao.py:165-180`, `:301-313`, `:773-783`, `:1216-1226`. |
| `materializada_em`, `materializada_por`, `via_resolucao` | `_escrever_carimbo` e `carimbar`. Leitores materializador, testemunha e juiz do lastro. `app/chamados/models.py:3796-3816`, `app/chamados/services/materializacao.py:958-975`, `:2484-2488`. |
| `recusa_motivo` | `_carimbar_recusa` e a pendência de tipo. Leitores devolução e apresentação da recusa. `app/chamados/services/materializacao.py:1555-1559`, `:1925-1933`, `app/chamados/services/validacao.py:286-291`. |
| `Batida.pergunta_origem`, `retratada_em` | Porta de registro/anotação. Leitores vigia e juiz do slot. `app/chamados/services/materializacao.py:1745-1749`, `app/ponto/registro_batida.py:392-398`, `app/chamados/juizes.py:809-817`. |
| `EventoCelula.processado_em`, `tentativas`, `erro` | Consumidor do outbox. A emissão nasce na porta de célula. `app/ponto/portas/celula.py:1503-1514`, `app/chamados/reconciliador.py:1723-1732`. |

O desenho pode usar somente o envelope de retorno em memória. Migração de model [nao verificado como necessária].

## 9. Casos de teste e mutantes [nao verificado]

Casos propostos, execução [nao verificado].

| Caso e resposta da regra | Mutante que deve morrer | Arquivo de teste | [nao verificado]
|---|---|---|
| Competência aberta, horário válido. Batida correta presente e aviso de gravação. | Sucesso pelo carimbo sozinho. | `app/chamados/tests/test_service_validar_puro.py:56-74` |
| Tranca isolada versus FM aprovado e K6 entregue. Cada guarda produz seu efeito e motivo vigente. | Confundir tranca da empresa com aprovação da linha. | `app/chamados/tests/test_validacao_respeita_tranca.py:57-80` |
| Colisão terminal e colisão que devolve a pergunta. Avisos distintos, zero Batida nova. | Afirmar nova gravação ou mandar validar de novo uma terminal. | `app/chamados/tests/test_o261_recusa_fala.py:87-110` |
| Escolha resolvida, zero Batida criada. Aviso de decisão realizada. | Retorno fixo “ponto gravado”. | `app/chamados/tests/test_service_validar_puro.py:56` |
| Principal gravada, irmã recusada ou reaproveitada. A principal mantém sua verdade. | Primeiro erro/reuso de outra pergunta vence o desfecho próprio. | `app/chamados/tests/test_validar_diz_o_seu.py:51-105` |
| Autor ausente, tentativa por serviço. Recusa antes de qualquer carimbo. | Gravar primeiro e falhar no fecho. | `app/chamados/tests/test_service_validar_puro.py:67` |
| Lote misto, preservar contagens e causas em HTML e JSON. | Inferir Batida pelo tipo `sucesso`. | `app/chamados/tests/test_e4c_f5_voltaD_portas

[truncado em 20000 de 25225 caracteres]

## 19/12 19:24 · sessao ed61e54cd3ea · A4-FILA-DO-OPUS · leitura · origem=Code

RESUMO: achado | proximo: fechar tripwire, corrigir comentario e unificar oferta de anexo | onde: app/ponto/services/dia_decidido.py:144,479; app/api/views.py:1033

## 1. JA FAZ? QUANTO AFETA? CABE NA ORIGEM? DEPENDE DE JUIZ?

| Ponto do BACKLOG:2158 | Situação no hash | Quanto afeta | Cabe na origem? | Dependência |
|---|---|---|---|---|
| 1. Estado aberto novo derruba leitores | **Defeito latente.** As duas chaves atuais coincidem, mas o acesso direto continua vulnerável. | Zero estados abertos atuais sem palavra. | Sim, tripwire de igualdade dos conjuntos. | Nenhuma para essa correção. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149,479` |
| 2. Comentário desatualizado | **Sim.** A descrição diverge da implementação. | Zero efeito funcional direto. | Sim, corrigir duas linhas de comentário. | Nenhuma. `app/ponto/services/dia_decidido.py:144-145,479,674` |
| 3. Histórico com prefixo contraditório | **Curado.** O Histórico já usa o compositor da palavra. | Registro anterior de 21 lançamentos, 12 pessoas. Volume atual [nao verificado]. | Já resolvido pela A4-HISTORICO-UMA-ESPERA. | Nenhuma nova intervenção. `app/docs/BACKLOG.md:2159`, `app/ponto/services/dia_decidido.py:668-674` |
| 4. API oferece anexo para férias abertas | **Sim.** A oferta existe e a porta recusa a ação. | Estoque em produção [nao verificado]. | Sim, compartilhar a guarda de férias entre oferta e execução. | HJ-091 já protege a escrita. Falta o leitor. `app/api/views.py:1033-1039,3073-3081`, `app/ponto/services/ausencia.py:139-145` |

A obra pode ser reduzida aos pontos 1, 2 e 4. O ponto 3 tem código e teste específicos da cura já presentes. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166`

## 2. Caminho concreto dos quatro pontos

### 2.1 Estado aberto novo sem palavra

A autoridade dos estados abertos é `ABERTAS`, registrada como juiz em `app/core/juizes.py:267`. Atualmente contém `aguardando_documento` e `aguardando_decisao`, ambos presentes em `ESPERA`. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`

**Entrada que demonstra o defeito latente:** uma declaração em dia passado da janela, sem ausência aprovada concorrente, com um hipotético estado `aguardando_revisao` acrescentado a `ABERTAS` e `STATUS_CHOICES`, sem acrescentar sua palavra a `ESPERA`. O estado é hipotético, mas o caminho da exceção está demonstrado. `app/ponto/models.py:706-710`, `app/ponto/services/dia_decidido.py:475-480`

1. `cobertura_ausencia_periodo` para cobrança admite a ausência não rejeitada. A cobertura de folha admite somente aprovadas. `app/ponto/turnos.py:2604-2608,2867-2918`
2. O espelho transporta o lançamento em `_pendente_do_dia` porque seu estado pertence a `ABERTAS`. `app/ponto/services/espelho.py:601-611,915-917`
3. `aplicar_palavra_do_dia` entrega a ausência pendente a `do_dia`. `app/ponto/services/espelho.py:314-334`
4. `ESPERA[status]` levanta `KeyError` antes de montar a palavra. `app/ponto/services/dia_decidido.py:475-480`

Os três caminhos atingidos são:

| Leitor | Caminho |
|---|---|
| Espelho web | Chama o serviço e posteriormente renderiza o crachá de ausência. `app/ponto/views.py:161-163,211-218`, `app/templates/ponto/espelho.html:206-208` |
| PDF | Consome o mesmo espelho e imprime `palavra_dia` na observação. `app/relatorios/pdf_espelho.py:239-243,641-643,681-692` |
| API v2 | Consome o mesmo espelho e publica `palavra_dia` no JSON. `app/api/views.py:1335-1340,1373,1499,1567` |

A exceção antecede a apresentação nos três leitores. A reprodução HTTP efetiva e a renderização no aplicativo nativo estão [nao verificado].

Não localizei o tripwire de igualdade pedido pelo BACKLOG [nao verificado]. O selo existente verifica o acesso ao mapa e a recusa de estados inválidos, usando exemplos fixos. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35-65`

### 2.2 Comentário de `dia_decidido.py`

O comentário afirma que a palavra sai de `get_status_display` quando existe. O caminho do dia consulta diretamente `ESPERA`. O Histórico prefere o mapa e usa o texto do cadastro quando falta uma chave. `app/ponto/services/dia_decidido.py:144-149,479,674`

**Entrada concreta:** `status='aguardando_documento'`. O modelo oferece `Aguardando documento do colaborador`, enquanto o mapa oferece `aguardando documento`. `do_dia` usa a segunda expressão. `app/ponto/models.py:706`, `app/ponto/services/dia_decidido.py:147,479`

A correção é documental e pode declarar o contrato entre `ESPERA` e `ABERTAS`. `app/docs/BACKLOG.md:2158`

### 2.3 Histórico

**Curado no hash.** A obra A4-HISTORICO-UMA-ESPERA consta como fechada em 17/12, commit `763d2aefc`. `app/docs/BACKLOG.md:2159`

Entrada concreta:

| Lançamento | Texto produzido atualmente |
|---|---|
| Atestado sem anexo, `aguardando_documento` | `Atestado aguardando documento` |
| Atestado com anexo, `aguardando_decisao` | `Atestado aguardando decisao do DP` |

Os dois resultados estão explicitamente cobertos pelo teste. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:151-166`

A sequência é `Ausencia.status` → `veredito_do_lancamento` → `linha_do_tempo` → `palavra_do_dia` → `h.rotulo` no template. `app/ponto/services/dia_decidido.py:498-509,646-674,259-267`, `app/templates/ponto/partials/painel_ausencia.html:198`

O lote também consome essas linhas, inclusive para o CSV. `app/ponto/services/atestados_lote.py:46-65,128`

### 2.4 Oferta de anexo para férias

**Entrada concreta reproduzível em fixture:**

- Colaborador C.
- Ausência `pk=7`, `tipo='ferias'`, `status='aguardando_decisao'`, documento vazio.
- Chamado visível de C com `modulo_origem='ausencia_colab'` e `contexto_json={'ausencia_id': 7}`.

Os campos existem em `app/ponto/models.py:748-755,782-785,814-815` e `app/chamados/models.py:52,60-61`.

O GET `/api/chamados/v2/` encontra a ausência e oferece o bloco:

```json
{
  "ausencia_id": 7,
  "url": "/api/ausencias/7/documento/",
  "rotulo": "Anexar comprovante",
  "ajuda": "Anexe a foto do atestado ou declaracao."
}
```

`app/api/urls.py:73,83`, `app/api/views.py:1023-1039,1123`

O POST do mesmo colaborador com arquivo válido passa pela condição de estado aberto, chega a `anexar_documento` e recebe **409, `ferias_derivada`**, com orientação para corrigir férias na Gestão de Férias. `app/api/views.py:3042-3047,3073-3081`, `app/ponto/services/ausencia.py:117,126-145,1200-1207`

O defeito está provado no contrato HTTP. O botão no cliente nativo está [nao verificado].

O caso é de passivo potencial. A criação avulsa de férias é vetada e o espelho regular do agendamento nasce aprovado. A guarda protege férias com ou sem FK de origem. `app/ponto/services/ausencia.py:139-145,421-426,1615-1620`

Existe ainda um leitor irmão da mesma ação no card web, que oferece anexo pelo valor histórico `contexto_json.tem_documento`. Ele também precisa consumir a ausência atual para garantir a classe inteira. `app/templates/chamados/partials/_card_atendimento.html:67-73`

## 3. Consultas somente leitura em produção

Resultados atuais de produção [nao verificado]. As seguintes consultas usam campos confirmados nos models.

### Pontos 1 e 2

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS
from ponto.services.dia_decidido import ESPERA

abertas = Ausencia.objects.filter(status__in=ABERTAS)

sem_palavra = abertas.exclude(status__in=tuple(ESPERA))

list(sem_palavra.values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))

list(abertas.values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))
```

Campos em `app/ponto/models.py:748-755,814-815`. A primeira consulta é necessariamente vazia pelos conjuntos atuais. A segunda mede a população que depende da existência da palavra. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`

Para medir dias efetivamente expostos numa janela, ler `cobertura_ausencia_periodo` nos dois efeitos, contar as chaves `(colaborador, dia)` cuja cobertura de cobrança tem estado aberto sem palavra e cuja cobertura de folha está ausente. Isso respeita o desempate e o alcance dos intervalos originais. `app/ponto/turnos.py:2867-2918`, `app/ponto/services/espelho.py:601-611`

O comentário do ponto 2 não possui população própria de registros afetados. `app/ponto/services/dia_decidido.py:144-149`

### Ponto 3

```python
list(Ausencia.objects.filter(
    documento_referencia__isnull=True,
    status__in=ABERTAS,
).values('status').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
))
```

Mede as linhas pertencentes à classe anteriormente afetada, respeitando o filtro de raízes do Histórico. `app/ponto/models.py:806-815`, `app/ponto/services/dia_decidido.py:646-654`

### Ponto 4

```python
from django.db.models import Q
from chamados.services.janela_colab import chamados_visiveis_colab

candidatas = Ausencia.objects.filter(
    tipo='ferias',
    status__in=ABERTAS,
).filter(
    Q(documento__isnull=True) | Q(documento='')
).select_related('colaborador')

ofertas = set()

for a in candidatas:
    chamados = chamados_visiveis_colab(a.colaborador).filter(
        modulo_origem='ausencia_colab',
        contexto_json__ausencia_id=a.pk,
    )
    for chamado_id in chamados.values_list('pk', flat=True):
        ofertas.add((chamado_id, a.pk, a.colaborador_id, a.data))

len(ofertas)
len({x[1] for x in ofertas})       # ausências
len({x[2] for x in ofertas})       # pessoas
len({(x[2], x[3]) for x in ofertas})  # pessoas-data de início
```

A consulta reproduz o cruzamento da oferta da API e usa a autoridade da janela visível. Campos em `app/ponto/models.py:748-755,782-785,814-815`, `app/chamados/models.py:52,60-61`, `app/chamados/services/janela_colab.py:49-74`.

Para dias cobertos dentro de uma janela explícita, expandir cada ausência com `dias_da_ausencia`. `app/ponto/turnos.py:2922-2938`

A medição deve consultar o banco diretamente, pois o GET da API também marca mensagens como lidas. `app/api/views.py:1015`

## 4. Cruzamento com obras vivas

A intervenção mínima proposta preserva o julgamento do dia, da cobertura, do pareamento e do pagamento. O corte da A4 autoriza expressamente a distinção textual das esperas. `app/docs/PROMPTS.md:2954`

| Obra viva | Relação com esta fatia |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO e DIA-DA-BATIDA-JUIZ-UNICO | Tratam de períodos e geometria. O tripwire é independente desses cálculos. `app/docs/BACKLOG.md:2923,1929` |
| ABONO-LE-O-CATALOGO | Trata do efeito financeiro do tipo. A oferta de documento consulta tipo e estado. `app/docs/BACKLOG.md:2326`, `app/api/views.py:1033` |
| COMPETENCIA-PAGA-UM-JUIZ | Trata da autoridade de competência paga. `app/docs/BACKLOG.md:2546` |
| AVISO-ABONO-EM-DIA-TRABALHADO | Possível concorrência de edição nas portas de ausência e API. O aviso depende de trabalho apurável, pergunta distinta da oferta de anexo. `app/docs/BACKLOG.md:2920` |
| VINCULO-DE-HOJE-FORA-DO-CENSO | Possível cruzamento no espelho, cuja seleção de vínculo é objeto dessa obra. `app/docs/BACKLOG.md:1953` |
| ROTULO-APLICADA-SEM-BATIDA e BUG-ORFAO-COM-PAR | Tratam da materialização de perguntas e da existência de par. `app/docs/BACKLOG.md:2520,3448` |
| O50-CELULA-APOS-DESLIGAMENTO e FOLGA-TRABALHADA-RESOLVE | Tratam da geração da célula e do Resolver dia. `app/docs/BACKLOG.md:1513,1159` |

**Conclusão sobre dependência:** nenhuma alteração proposta exige aguardar a unificação desses juízes. A interseção efetiva com os diffs em construção está [nao verificado].

### A4-PUSH-E-BOTAO-DA-ESPERA [nao verificado]

Existe coincidência direta na **palavra da espera**, sobretudo com os pontos 2 e 3.

- O push ao DP ainda diz `Aguarda validacao do DP.` quando a ausência recém-lançada tem `aguardando_documento`. O título inclusive contém `SEM DOCUMENTO`. O registro da obra informa 25 chamados em 90 dias, 12 pessoas, medidos na sombra. `app/ponto/services/ausencia.py:954-987`, `app/docs/BACKLOG.md:3485`
- O lote de atestados já oferece somente CSV e ZIP no template do hash. Sua view exporta esses dois formatos. `app/templates/relatorios/atestados_lote.html:43-48`, `app/relatorios/views.py:385-398`
- O botão PDF do drawer Histórico continua apontando para uma view que renderiza HTML. `app/templates/ponto/partials/painel_ausencia.html:258`, `app/ponto/views.py:2035,3055`
- A reversão de rejeição ainda afirma `o DP (o anexo ja esta la)` até para tipos que podem aguardar decisão sem documento. O painel ainda contém texto de espera escrito diretamente no template. Ambos constam na fila associada à obra viva. `app/ponto/views.py:2739-2742`, `app/ponto/services/ausencia.py:1097-1103`, `app/templates/ponto/partials/painel_ausencia.html:341`, `app/docs/BACKLOG.md:3486`
- A A4-FILA-TEXTO também pede a apresentação da fonte `ESPERA` e a acentuação de `decisão` na origem. `app/docs/BACKLOG.md:2160`

O cruzamento com o ponto 4 é de coerência do botão com a porta. O BACKLOG da obra viva descreve outro botão, o de PDF. Alteração do bloco `anexo_pendente` na obra em prova [nao verificado]. `app/docs/BACKLOG.md:3485`

## 5. Desenho mais curto

Padrão **Single Source of Truth**, conforme o vocabulário da obra. `app/docs/GLOSSARIO.md:11`

1. Em `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28`, acrescentar selo que compare `set(ESPERA)` com `set(ABERTAS)` e exija todas as palavras preenchidas.
2. Em `app/ponto/services/dia_decidido.py:144-145`, documentar a autoridade da espera curta e o contrato de cobertura de estados abertos.
3. Em `app/ponto/services/ausencia.py:139-145`, permitir que o leitor consulte a mesma condição de veto que a porta de férias já usa.
4. Em `app/api/views.py:1033`, incluir essa guarda compartilhada na oferta de anexo. Preservar a revalidação sob trava na escrita. `app/ponto/services/ausencia.py:1200-1213`
5. Preservar a cura do Histórico e seus selos. `app/ponto/services/dia_decidido.py:668-674`, `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166`

O card web pode consumir a mesma projeção de oferta para encerrar a classe dos leitores dessa porta. `app/templates/chamados/partials/_card_atendimento.html:67-73`

### Escritores e leitores dos campos envolvidos

| Campo | Escritores canônicos no caminho | Leitores envolvidos |
|---|---|---|
| `Ausencia.status` | Criação por `estado_inicial`, transição por `mudar_estado`, materialização e rejeição específicas de férias. `app/ponto/services/ausencia.py:618-637,1085-1103,1132-1174,1615-1620,1715-1722` | `esta_aberta`, espelho, Histórico, API. `app/ponto/models.py:716-725`, `app/ponto/services/espelho.py:915-917`, `app/ponto/services/dia_decidido.py:506-508,674`, `app/api/views.py:1033` |
| `Ausencia.tipo` | Criação e edição, com veto de/para férias. `app/ponto/services/ausencia.py:616-640,776-778,801-813` | Catálogo, guarda de férias, palavra do dia. `app/ponto/services/ausencia.py:139-145,1099-1103`, `app/ponto/services/dia_decidido.py:247-267` |
| `Ausencia.documento` | Criação e `anexar_documento`. `app/ponto/services/ausencia.py:616-640,1200-1213` | Histórico e oferta da API. `app/ponto/services/dia_decidido.py:682`, `app/api/views.py:1033` |
| `ChamadoColaborador.contexto_json` e `modulo_origem` | `abrir_chamado_ausencia_colab`, atualização do contexto após entrega. `app/ponto/services/ausencia.py:964-983`, `app/api/views.py:3084-3097` | Oferta da API e card web. `app/api/views.py:1023-1039`, `app/templates/chamados/partials/_card_atendimento.html:67-73` |

## 6. Casos de teste e mutantes [nao verificado]

Casos propostos, execução [nao verificado].

| Caso | Resposta exigida | Mutante que mata |
|---|---|---|
| Estado aberto novo sem entrada em `ESPERA` | Selo vermelho | Acrescentar estado e esquecer palavra |
| Chave em `ESPERA` fora de `ABERTAS` ou palavra vazia | Selo vermelho | Chave órfã ou esvaziamento de palavra |
| Atestado aguardando documento e esperando DP | Cada um produz sua própria espera | Fusão das duas frases, inversão dos donos |
| Férias sem documento nos dois estados abertos, com e sem origem vinculada | GET sem oferta, POST 409 `ferias_derivada` | Retirar veto ou baseá-lo somente na FK |
| Atestado aberto sem documento | GET com oferta, POST aceita documento, estado passa a decisão quando necessário | Suprimir toda oferta ou excluir `aguardando_decisao` |
| Falta aguardando decisão sem documento | Oferta disponível pela regra existente | Substituir a condição por `exige_documento` |
| Ausência com documento ou decidida | Oferta ausente | Retirar as guardas de documento e estado |
| Chamado aponta ausência de outro colaborador | Oferta ausente | Retirar o filtro de propriedade |

Arquivos de teste para aproveitar: [nao verificado]

- `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28-65,110-166`
- `app/api/tests/test_a4_ausencia_aberta_api.py:42-91`
- `app/ponto/tests/test_hj091_ferias_derivadas.py:506-523`
- `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47`
- `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:97-119`

Os selos de espera já existentes também verificam os estados finais e a composição pelo mapa compartilhado. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:125-166`

## 7. Leis que respondem

- **L-001** — cura na origem. `app/docs/LEIS.md:59`
- **L-002** — todos os leitores consultam a mesma autoridade. `app/docs/LEIS.md:60`
- **L-003** — medida pela função real. `app/docs/LEIS.md:61`
- **L-007** — estado com escritor canônico e tripwire. `app/docs/LEIS.md:65`
- **L-037 e L-038** — espelho e cartão compartilham a regra do dia. `app/docs/LEIS.md:87-88`
- **L-070** — selo com caso que morde. `app/docs/LEIS.md:99`
- **L-110 e L-123** — prova pela regra e cura da classe. `app/docs/LEIS.md:138,146`
- **UI L2 e L4** — tela e ação consultam a mesma função, botão só existe se age. `app/docs/LEIS-UI.md:23-55`
- **Corte A4-ESPELHO-ESCOPO-2511** — distinguir as esperas pela autoridade. `app/docs/PROMPTS.md:2954`
- **HJ-091** — férias são derivadas do agendamento e as portas genéricas recusam sua alteração. `app/ponto/services/ausencia.py:114-145`, `app/docs/PROMPTS.md:2231`

**Perguntas de lei sem resposta escrita: 0**, para os quatro pontos registrados, conforme os cortes e guardas acima.

Leitura efetuada na árvore fornecida, sem criação ou alteração de arquivos. A confirmação independente do SHA por Git e a execução dos testes estão [nao verificado]. Uma janela de leitura do teste excedeu as 120 linhas prescritas (`app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:1-166`).

## 8. Trechos existentes para o construtor

**`app/ponto/services/ausencia.py:1071`**

```python
ABERTAS = ('aguardando_documento', 'aguardando_decisao')
```

**`app/ponto/services/dia_decidido.py:144-149`**

```python
# O que o STATUS do lancamento diz, em lingua de admin. Sai do `get_status_display` quando existe;
# este mapa e so o encurtamento para caber na linha do tempo.
ESPERA = {
    'aguardando_documento': 'aguardando documento',
    'aguardando_decisao': 'aguardando decisao do DP',
}
```

**`app/ponto/services/espelho.py:915-917`**

```python
'_pendente_do_dia': (
    _aus_por_data.get(data)
    if getattr(_aus_por_data.get(data), 'status', None) in _ABERTAS_AUS else None),
```

**`app/ponto/services/dia_decidido.py:474-480`**

```python
if cobertura is None and pendente is not None:
    return {'veredito': v,
            'palavra': palavra_do_dia(PENDENTE, tipo=getattr(pendente, 'tipo', None),
                                      minutos=getattr(pendente, 'minutos', 0) or 0,
                                      sem_anexo=not getattr(pendente, 'documento', None),
                                      espera=ESPERA[getattr(pendente, 'status', None)]),
            'cor': CORES[PENDENTE], **_ninguem}
```

**`app/ponto/services/dia_decidido.py:669-674` — Histórico já curado**

```python
v = veredito_do_lancamento(a)
if v != c

[truncado em 20000 de 22129 caracteres]

## 19/12 19:22 · sessao 0ff95fca3227 · - · - · origem=Ronald (tmux)

**Achado O38** — o erro de sucesso falso permanece no retorno `validada` para resposta `escolha`, que materializa sem criar Batida por lei. A correção da competência trancada já existe parcialmente. [app/chamados/services/validacao.py:912-913; app/chamados/services/materializacao.py:1865-1885; app/chamados/services/acoes_disputa.py:53-64]

- **Web** — detalhe local exige disputa aberta e pergunta listada pelo chamado. A casca HTMX re-renderiza o cartão e envia `HX-Trigger`. Formulário comum usa `resposta_acao`. [app/chamados/views.py:407-452,516-535]
- **Modal e fio** — compartilham `processar_post_fio`, cuja validação usa `_resp_parcial`, re-renderizando o modal. Uma pergunta viva em disputa fechada é admitida com `sem_reabrir`; pergunta fechada sem vida ou alteração concorrente recebe “Pergunta invalida.” [app/chamados/views.py:694-709,904-989; app/chamados/services/fio.py:754-759,845-889]
- **Aviso** — `acao_validar_pergunta` lê `ok/msg`, traduz a recusa, informa se a validação foi devolvida e acrescenta aviso de irmãs. Porém o catálogo de competência aprovada ainda diz “a validacao existe” mesmo quando o prefixo informa que ela foi desfeita. [app/chamados/services/acoes_disputa.py:13-75; app/chamados/catalogo/recusa.py:50-58]
- **Correção da resposta** — também chama `validar_pergunta`, porém substitui a mensagem de sucesso por “Horario corrigido para ... e gravado no espelho”, perdendo reuso e mensagem de par. [app/chamados/services/acoes_disputa.py:439-455]
- **Marco faltante** — o fio mostra pergunta e data, e a gaveta explica “Resposta aguardando decisão”, sem exibir o PK ao leitor. A identidade `instancia_marco` já existe, e o C7 possui `respostas_sem_veredito`, fonte apta a identificar os marcos que impedem fechar. [app/templates/chamados/partials/modal_fio.html:159-187,473-489; app/chamados/services/explicador.py:96-109,177-212; app/chamados/models.py:3029-3037,2082-2146]
- **Empilhamento** — cada toast cria e acrescenta um elemento ao contêiner em coluna, removido após dez segundos mais 300 ms. Não há agrupamento ou contagem. Ambas as cascas incluem o componente. [app/templates/core/_dialogo.html:24-53,78-86; app/templates/base.html:405; app/templates/base_app.html:145]

**Desenho proposto** — adequar resultado do serviço ao desfecho efetivo, deixar tradutor de recusa independente do estado da validação, consumir o resultado pelas cascas e exibir os marcos pendentes com PK usando o C7. Agrupar notificações no componente único preservando motivos distintos e total. [app/docs/BACKLOG.md:1499; app/docs/LEIS.md:59-65; app/templates/core/_dialogo.html:24-53]

**Medida somente leitura** — utilizar `vigia_carimbo.classificar` para contar perguntas de hora sem registro pelo juiz canônico, agregando por colaborador/dia e classe. Para respostas não-hora, cruzar `tipo_resposta`, `motivo`, `materializada_em`, `via_resolucao` e logs `val_perg_disp`/`val_perg_nao_gravou`. A reprodução de toasts efetivamente vistos em produção fica [nao verificado]. [app/chamados/services/vigia_carimbo.py:62-146; app/chamados/models.py:3012-3051,3170-3174; app/core/models.py:285-307]

**Casos RED propostos** — resposta escolha sem Batida não anuncia gravação; competência aprovada recusada com devolução não diz validação existente; reuso mantém mensagem específica; pergunta viva em disputa fechada não reabre em lote; duas perguntas, uma sem resposta e outra aguardando validação, exibem apenas a segunda como falta validar com seu PK; nove avisos preservam motivos em uma apresentação com contagem. [app/docs/BACKLOG.md:1499; app/chamados/services/materializacao.py:1865-1885; app/chamados/services/validacao.py:243-329,904-932; app/chamados/services/fio.py:845-889; app/chamados/models.py:2082-2146; app/templates/core/_dialogo.html:24-53]

Nenhuma alteração de arquivo executada.

## 19/12 19:21 · sessao 8beb1c149f0b · - · - · origem=Ronald (tmux)

**Lote e célula — achado.** O serviço central ainda pode anunciar ponto gravado para uma resposta de escolha, cuja materialização é explicitamente sem batida. `app/chamados/services/materializacao.py:1865-1884`, `app/chamados/services/validacao.py:912-913`.

- **Lote da Central:** `validar_lote_classe_a` conta a validação pela decisão persistida, mas infere a ausência de gravação pelo tipo do aviso. Uma gravação acompanhada de aviso sobre irmãs pode ser classificada como não gravada. A tela mostra os IDs sem o motivo de `nao_gravados`. `app/chamados/services/validacao.py:1208-1226`, `app/chamados/services/acoes_disputa.py:66-72`, `app/templates/chamados/partials/_lote_preview.html:6-10`.
- **Copiloto:** o JSON entrega `nao_gravados`, mas o JS ignora o campo e pode dizer “Todos entraram”. O chat IA mostra contagens, omitindo os motivos individuais. `app/chamados/views_cobrar.py:279-285`, `app/templates/core/_copiloto.html:248-258`, `app/core/views_ia.py:191-207`.
- **Validação inline:** conta sucessos pelo tipo, ignora erro/info e recolhe avisos. Num resultado misto, a tela omite todos os avisos quando houve algum sucesso. Se nenhum sucesso, mostra apenas o primeiro. `app/chamados/views_cobrar.py:204-232`, `app/templates/chamados/partials/_lista_chamados.html:150-172`.
- **Resolver dia:** barra competência trancada previamente e competência entregue. Chama o serviço com `somente_pergunta=True`, devolvendo `ok` e erros concatenados ou `msg`. A view conserva esse texto; não traduz a recusa como o fio, não inclui avisos das irmãs e herda o sucesso falso da origem. `app/ponto/services/veredito_celula.py:249-315`, `app/ponto/views.py:3550-3553`, `app/core/respostas.py:151-170`.

**Desenho:** produzir o recibo de gravação na unidade materializadora, preservá-lo até `validar_pergunta` e consumir o resultado por pergunta nas agregações. Separar erro da pergunta e das irmãs, mantendo o motivo retornado. Adaptar os templates citados. Não inferir pela coluna `materializada_em`, pois já existe abertura explícita para escolha sem batida e colisão terminal. `app/chamados/services/materializacao.py:1865-1884,1890-1933`, `app/chamados/services/validacao.py:865-913`.

**Testes/mutantes propostos:** misto sucesso/recusa por competência/irmã travada, assertindo a Batida por pergunta e aviso apresentado. Mata o mutante `tipo == sucesso` como prova de batida, descarte de motivos, erro da irmã atribuído à principal e fallback “gravou”. Ampliar os testes existentes `app/chamados/tests/test_e4c_f5_voltaD_portas.py:351-375`, `app/chamados/tests/test_fila_validar_lote.py:155-163`, `app/ponto/tests/test_resolver_f1a.py:464-489`. Execução [nao verificado].

**Dependência:** não usar a testemunha `estado_aplicacao_pergunta` para provar a gravação, pois ela ainda declara aplicada pelo carimbo, classe da obra ROTULO-APLICADA-SEM-BATIDA. A mudança de critério de competência pertence à COMPETENCIA-PAGA-UM-JUIZ. O recibo da operação pode conservar as autoridades existentes. `app/chamados/services/materializacao.py:948-972`, `app/docs/BACKLOG.md:2520,2546`, `app/chamados/services/validacao.py:214-240`.

**Medição:** vigia existente `vigiar_carimbo_sem_registro`, que conta pelo juiz do lastro as perguntas validadas de hora/data_hora sem registro correto. `app/chamados/services/vigia_carimbo.py:68-84,113-145`, `app/chamados/management/commands/vigiar_carimbo_sem_registro.py:10-15,59-71`. Número atual [nao verificado].

**Leis:** L-002, L-007, L-011, L-060, L-061, L-092, L-130. `app/docs/LEIS.md:60,65,69,96,97,127,153`. Pergunta de lei nova identificada nesta fatia: 0 [nao verificado quanto às demais portas].

**Trechos iniciais**

`app/chamados/services/validacao.py:1216-1226`

```python
if DecisaoPergunta.composta(perg).validada_em:
    validadas += 1
    if resultado.get('tipo') != 'sucesso':
        nao_gravados.append(
            {'ref': ref,
             'motivo': resultado.get('msg') or 'Ponto nao gravado.'})
else:
    recusados.append({'ref': ref,
                      'motivo': resultado.get('msg') or 'Nao validada.'})
return {'validadas': validadas, 'recusados': recusados,
        'nao_gravados': nao_gravados, 'erros': []}
```

`app/ponto/services/veredito_celula.py:310-315`

```python
resultado = validar_pergunta(
    p.pk, request.user, request=request, disputa=p.disputa, somente_pergunta=True,
    confirmar_implausivel=request.POST.get('confirmar_implausivel') == '1',
    sem_reabrir=p.disputa.fechada_em is not None,
)
return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
```

`app/chamados/services/validacao.py:912-913`

```python
return {'ok': True, 'estado': 'validada',
        'msg': 'Pergunta validada e ponto gravado no espelho.', 'erros': [], 'irmas': irmas}
```

## 19/12 19:21 · sessao 3e7ca03f13d4 · O-OUTBOX-PUSH-ANTES-DO-COMMIT · leitura · origem=Code

RESUMO: achado | proximo: centralizar a expedicao pos-commit, preservar recibos sincronos e curar a recusa C3 na porta | onde: app/chamados/services/disputa_emissao.py:780, app/chamados/models.py:2279

## 1. JA FAZ?

**O-OUTBOX-PUSH-ANTES-DO-COMMIT: defeito confirmado e maior que o registro.** [nao verificado]

Os três fluxos registrados continuam alcançáveis. Também existem os bloqueios de batida sem posto e em férias, o envio de holerite e duas notificações do Resolver dia executadas dentro de transação. `app/chamados/services/disputa_emissao.py:718,780,1458,1560,2025`; `app/ponto/services/cartorio.py:2215`; `app/ponto/utils.py:9,70,81,149`; `app/holerite/servicos.py:144`; `app/ponto/services/veredito_celula.py:259,300,333`.

**PORTA-CONFERE-TRAVA-C3: defeito confirmado.**

A porta ainda levanta `RecusaDaPorta`, subclasse de `ValueError`, ao encontrar resposta sem veredito. A exceção interrompe o encerramento das disputas seguintes e impede a chamada que produz a pauta do DP. `app/chamados/models.py:1936,2279,2336`; `app/chamados/services/competencia_trancada.py:221-237`.

## 2. QUANTO AFETA?

### Push [nao verificado]

Quantidade de notificações efetivamente enviadas por atos desfeitos: **[nao verificado]**.

O registro confirma a ausência de trilha capaz de contar esse fenômeno. O Firebase registra tipo, identificador da mensagem e parte do token no logger. O Web Push devolve contadores ao chamador. `app/docs/BACKLOG.md:2248`; `app/chamados/fcm_utils.py:85-94`; `app/chamados/push_utils.py:59-61`.

A consulta possível em produção mede a exposição dos atos sobreviventes. Exemplo parametrizado para 90 dias:

```python
from datetime import timedelta
from django.utils import timezone
from chamados.models import DisputaSupervisao, ChamadoColaborador
from chamados.models import FollowupChamado
from core.models import LogAuditoria

desde = timezone.now() - timedelta(days=90)

def contar(qs):
    return {
        'atos': qs.count(),
        'pessoas': qs.order_by().values(
            'colaborador_id'
        ).distinct().count(),
    }

disputas = DisputaSupervisao.objects.filter(aberta_em__gte=desde)

print('disputas', contar(disputas))
print('repasse', contar(disputas.filter(contexto__origem='manual_orfaos')))
print('ancora', contar(disputas.filter(contexto__origem='ancora_limbo')))

recobras = LogAuditoria.objects.filter(
    criado_em__gte=desde,
    acao='recobrar_questionario',
    modelo='DisputaSupervisao',
)
print('recobras', recobras.count())
print('pessoas recobradas', DisputaSupervisao.objects.filter(
    pk__in=recobras.values('objeto_id')
).order_by().values('colaborador_id').distinct().count())

for origem in ('batida_ausente',
               'colaborador_sem_posto',
               'colaborador_em_ferias'):
    print(origem, contar(ChamadoColaborador.objects.filter(
        criado_em__gte=desde, modulo_origem=origem
    )))

print('agrupamentos em disputa existente', FollowupChamado.objects.filter(
    criado_em__gte=desde,
    conteudo__startswith='Novos orfaos agrupados:',
).count())
```

Campos conferidos em `app/chamados/models.py:50-99,1894-1900,1973-1993`; `app/core/models.py:295-308`. Valores dos filtros conferidos em `app/chamados/services/disputa_emissao.py:1274-1278,1536,2031`; `app/ponto/management/commands/detectar_ausencias.py:29`; `app/ponto/utils.py:36-57,126-136`.

Os números representam nascimentos, agrupamentos e recobranças registrados. Um mesmo ato pode enviar para vários aparelhos, e um rollback elimina seus registros transacionais. `app/chamados/push_utils.py:25-61`; `app/docs/BACKLOG.md:2248`.

### C3

Quantidade histórica de interrupções do laço: **[nao verificado]**.

Existe um leitor próprio para medir a exposição atual, `competencia_trancada.medir`. `app/chamados/services/competencia_trancada.py:66-186`.

```python
from django.contrib.auth.models import User
from ponto.models import PeriodoFechado
from chamados.models import DisputaSupervisao
from chamados.services.competencia_trancada import medir
from pautas.models import Pauta

assert User.objects.filter(username='sistema').exists()

for emp, mes, ano in PeriodoFechado.objects.filter(
    reaberto_em__isnull=True
).values_list('empresa_id', 'mes', 'ano'):
    r = medir(emp, mes, ano)

    candidatas = DisputaSupervisao.objects.filter(
        pk__in=r['disputas']
    )

    respostas_latentes = [
        d.pk for d in candidatas
        if d.respostas_sem_veredito(ignorar_tranca=True)
    ]

    pauta = Pauta.objects.filter(
        ancora_tipo='competencia',
        ancora_id=f'{emp}:{ano}-{mes:02}',
        texto__startswith='[TRANCA]',
    )

    print(emp, mes, ano, {
        'disputas_candidatas': len(r['disputas']),
        'candidatas_com_resposta_latente': respostas_latentes,
        'respostas_para_dp': len(r['decidir_pelo_dp']),
        'pauta_existente': pauta.exists(),
    })
```

Executar em conexão de leitura. A conferência prévia do usuário sistema evita o caminho de criação do `get_user_sistema`. Campos e leitores conferidos em `app/ponto/models.py:956-982`; `app/pautas/models.py:83-115`; `app/chamados/models.py:2114-2146`; `app/core/utils.py:6-17`.

A consulta mede candidatas expostas à mudança de situação da resposta e eventuais pautas ausentes. A ocorrência histórica da corrida permanece [nao verificado].

## 3. CABE NA ORIGEM COM VALIDACAO OU AVISO SIMPLES?

| Obra | Resposta |
|---|---|
| Push | Sim, mediante expedição posterior ao commit na origem. A própria aplicação já emprega esse mecanismo. `app/colaboradores/services/desligamento.py:267`; `app/colaboradores/services/vinculo.py:460`. |
| C3 | Sim. A porta já possui o protocolo `False` acompanhado de `RECUSA_COMPETENCIA`. Falta empregá-lo quando reaparece a resposta sem veredito. `app/chamados/models.py:2279-2294,2304-2307,2336-2341`. |

**As duas curas temporais cabem sem migration.** A obra integral O-OUTBOX, conforme registrada, prevê tabela durável e consumidor idempotente. `app/docs/BACKLOG.md:2248`; `app/docs/PLANO-PADROES.md:10,15-21`.

## 4. DEPENDE DE JUIZ EM OBRA?

**Nenhuma dependência funcional exige aguardar a conclusão das obras vivas para realizar essas duas curas.** A expedição recebe a decisão já tomada. A C3 utiliza a resposta dos juízes existentes e modifica o tratamento da recusa. `app/chamados/services/disputa_emissao.py:2054-2086`; `app/chamados/models.py:2274-2294`.

| Obra viva | Relação |
|---|---|
| INTERVALO-PRE-ASSINALADO-CONTRATO, DIA-DA-BATIDA-JUIZ-UNICO | Podem modificar o fato julgado a montante. O agendamento do aviso independe desse julgamento. `app/docs/BACKLOG.md:2923,1929`. |
| ABONO-LE-O-CATALOGO, AVISO-ABONO-EM-DIA-TRABALHADO | Tratam cálculo e apresentação da ausência. `app/docs/BACKLOG.md:2326,2920`. |
| COMPETENCIA-PAGA-UM-JUIZ | A C3 consulta competência **trancada**, autoridade já existente. `app/docs/BACKLOG.md:2546`; `app/ponto/services/fechamento.py:1835-1851`. |
| VINCULO-DE-HOJE-FORA-DO-CENSO, O50-CELULA-APOS-DESLIGAMENTO | Alteram insumos do julgamento. A C3 utiliza a releitura existente do dono e da pergunta sob a trava. `app/docs/BACKLOG.md:1953,1513`; `app/chamados/models.py:2323-2339`. |
| ROTULO-APLICADA-SEM-BATIDA | C3 já consome `materializada_em` pela leitura composta. Essa obra trata o rótulo de aplicação. `app/docs/BACKLOG.md:2520`; `app/chamados/models.py:2127-2134`. |
| BUG-ORFAO-COM-PAR, FOLGA-TRABALHADA-RESOLVE | Possível sobreposição em emissores e Resolver dia. A cura do push preserva seus vereditos e entradas. `app/docs/BACKLOG.md:3448,1159`; `app/ponto/services/veredito_celula.py:259-333`. |
| A4-PUSH-E-BOTAO-DA-ESPERA | Sobreposição direta de sítio, pois muda a frase enviada ao DP. Pode utilizar a mesma expedição pós-commit. `app/docs/BACKLOG.md:3485`; `app/ponto/services/ausencia.py:986`. |

A C3 consome transitivamente C6, C7, C20 e dados da célula. O predicado desses juízes permanece sob sua autoridade existente. `app/chamados/models.py:2114-2146`; `app/chamados/juizes.py:1595-1624`.

A O-OUTBOX original foi concluída para eventos da célula. A fatia de push continua registrada, assim como a C3. `app/docs/BACKLOG.md:821,2140,2248`.

---

# O-OUTBOX-PUSH-ANTES-DO-COMMIT [nao verificado]

## 5. Censo dos emissores

### Transportes reais

Há cinco implementações, com seis sítios de envio à rede.

| Transporte | Sítio | Comportamento |
|---|---|---|
| Web Push de chamados | `app/chamados/push_utils.py:40` | Imediato. |
| Firebase/FCM | `app/chamados/fcm_utils.py:85` | Imediato. |
| Web Push de holerite | `app/ponto/webpush.py:50` | Imediato. |
| Alertas de turno | `app/ponto/management/commands/processar_alertas_turno.py:288` | Imediato. |
| Alertas avançados, nível 3 | `app/ponto/management/commands/processar_alertas_avancados.py:225` | Imediato. |
| Alertas avançados, DP | `app/ponto/management/commands/processar_alertas_avancados.py:260` | Imediato. |

**A porta única de transporte ainda não existe.** `push_dp`, `push_supervisao` e `push_colaborador` compartilham `_enviar_push_usuario`. Os demais transportes possuem implementações próprias. `app/chamados/push_utils.py:12,64,89,114`; `app/chamados/fcm_utils.py:49`; `app/ponto/webpush.py:24`.

### Emissores com envio dentro de atomic comprovado

| Emissor | Transação e envio |
|---|---|
| Disputa automática, varredura | `app/chamados/services/disputa_emissao.py:718,780,782`. |
| Repasse de órfãos | `app/chamados/services/disputa_emissao.py:1174,1458`. |
| Âncora | `app/chamados/services/disputa_emissao.py:1492,1560`. |
| Recobrança de questionário | `app/chamados/views.py:1468-1486` → `app/chamados/services/disputa_emissao.py:2025`. |
| Supervisão pela batida ausente | `app/ponto/services/cartorio.py:2215-2229` → `app/ponto/management/commands/detectar_ausencias.py:792`. |
| Bloqueio por colaborador sem posto | `app/ponto/utils.py:9,70`. |
| Bloqueio por colaborador em férias | `app/ponto/utils.py:81,149`. |
| Validação e envio de holerite | `app/holerite/views.py:617` → `app/holerite/servicos.py:144-157,109`. |
| Resolver dia, devolver resposta | `app/ponto/services/veredito_celula.py:259,300` → `app/chamados/services/validacao.py:1052`. |
| Resolver dia, aprovar justificativa | `app/ponto/services/veredito_celula.py:259,333` → `app/ponto/services/justificativa.py:430,437`. |

A supervisão pelo cron `detectar_ausencias` também possui caminho direto, sem a transação externa do cartório. `app/ponto/management/commands/detectar_ausencias.py:444`.

### Emissores já protegidos por on_commit

| Emissor | Sítio |
|---|---|
| Desligamento | `app/colaboradores/services/desligamento.py:267`. |
| Vínculo | `app/colaboradores/services/vinculo.py:460`. |
| Rejeição de justificativa em lote | `app/ponto/views.py:1854,1859,1893`. |
| Aprovação de ausência | `app/ponto/views.py:2799,2806,2810`. |
| Rejeição de ausência | `app/ponto/views.py:2870,2877,2881`. |

### Demais emissores diretos

Nestes sítios o envio é síncrono, fora de um bloco atomic local ativo. A presença de transação externa em todos os possíveis chamadores permanece [nao verificado], salvo os caminhos adicionais comprovados acima.

| Arquivo | Sítios de emissão direta |
|---|---|
| `app/chamados/views.py` | 1027, 1109, 1133, 1145, 1399, 1400, 1506 |
| `app/chamados/views_regularizacao.py` | 175, 182, 213 |
| `app/chamados/views_cobrar.py` | 44, 123 |
| `app/chamados/services/fio.py` | 954, 961, 1002, 1010 |
| `app/chamados/services/acoes_disputa.py` | 157, 163, 296, 307 |
| `app/chamados/services/acoes_chamado.py` | 72, 115, 160, 310, 318 |
| `app/chamados/services/abertura.py` | 77, 84 |
| `app/chamados/services/cobranca.py` | 107, 112, chamados após o atomic de 176-187 |
| `app/chamados/services/validacao.py` | 1052, após atomic próprio em 1007-1034 |
| `app/api/views_mensageria.py` | 508, 519 |
| `app/api/views.py` | 1906, 2109, 2116, 2362, 2760 |
| `app/api/views_core.py` | 960, 1095 |
| `app/ponto/views.py` | 325, 2695, 3198 |
| `app/ponto/services/triagem_batida.py` | 297, 386 |
| `app/ponto/services/ausencia.py` | 986, 1431 |
| `app/ponto/services/geofence.py` | 333 |
| `app/ponto/services/justificativa.py` | 430, 437, 654, 661 |
| `app/ponto/services/cobertura.py` | 165, 176, após atomic de 102-143 |
| `app/ferias/views.py` | 963, 970, 1010 |
| `app/colaboradores/views.py` | 2155, 2250, 2546 |
| `app/holerite/views.py` | 1762 |
| `app/holerite/servicos.py` | 38, 42, 109 pelo reenvio de `app/holerite/views.py:744` e pelo comando `app/holerite/management/commands/enviar_holerites_em_lote.py:66` |

Demais comandos com emissão direta:

| Arquivo | Linhas |
|---|---|
| `app/chamados/management/commands/alertar_chamados_sla.py` | 48 |
| `app/ferias/management/commands/alertar_ferias_vencendo.py` | 50, 57, 64, 85 |
| `app/ferias/management/commands/alertar_retornos.py` | 45 |
| `app/inteligencia/management/commands/gerar_alertas.py` | 16 |
| `app/ponto/management/commands/processar_alertas_turno.py` | 267, 288, 361 |
| `app/ponto/management/commands/processar_alertas_avancados.py` | 225, 260 |
| `app/ponto/management/commands/alertar_justificativas_sla.py` | 32 |
| `app/ponto/management/commands/tripwire_tipo_batida.py` | 73 |
| `app/ponto/management/commands/alertar_disputas_pendentes.py` | 59, 103 |
| `app/ponto/management/commands/escalonar_chamados_supervisao.py` | 99, 115, 173, 189 |
| `app/ponto/management/commands/flip_automatico.py` | 89 |

## 6. Um on_commit na porta fecha a classe inteira?

**Um `on_commit` indiscriminado quebraria contratos reais de retorno.**

| Consumidor do resultado | Uso |
|---|---|
| Cobrança | Fallback FCM → Web Push, canal e motivo do resultado. `app/chamados/services/cobranca.py:98-119,176-196`. |
| Tela de cobrança | Contadores e feedback conforme `ok` e `motivo`. `app/chamados/views_cobrar.py:44-57,123-141`. |
| API mensageria | Fallback e resposta JSON. `app/api/views_mensageria.py:508-533`. |
| Holerite | Carimba sucesso, falha ou ausência de canal pelo resultado real. `app/holerite/servicos.py:109-133`. |
| Holerite por lote | Atualiza `avisado_em` e `avisados_n`. `app/holerite/views.py:1762-1778`. |
| Cobertura | Persiste `push_status`, `push_enviado_em` e devolve motivo. `app/ponto/services/cobertura.py:183-199`. |
| API ausência | Usa `ok` na trilha. `app/api/views.py:1906-1909`. |
| Escalonamento | O envio deve preceder o carimbo de escalada. `app/chamados/models.py:649-664`; `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-105`. |

A recobrança devolve `{'pendentes': N, 'push': enviou}`, mas a view descarta esse retorno. Seu `enviou=True` é atribuído mesmo quando o FCM devolve um resultado negativo sem exceção. `app/chamados/services/disputa_emissao.py:2023-2035`; `app/chamados/views.py:1486-1491`.

## 7. Desenho mínimo

Proposta derivada dos contratos existentes:

1. **Criar uma porta comum de agendamento** em `app/chamados/push_utils.py`, usando `transaction.on_commit` com o callable e os argumentos do envio. Empregá-la nos emissores sem recibo, inclusive quando executados por chamadores externos em atomic.
2. Preservar os transportes síncronos para quem consome o resultado. Deslocar esses envios para depois da conclusão da transação proprietária do ato. O caso explícito a corrigir é `validar_e_enviar`. `app/holerite/servicos.py:144-157`.
3. Em disputa, avaliar o silêncio e registrar `previstos` no momento do ato. Agendar apenas o efeito de rede. `app/chamados/services/disputa_emissao.py:2038-2086`.
4. Na recobrança, renovar prazo e gravar trilha no ato. A mensagem da tela e a trilha devem declarar aviso programado, conservando o significado real do resultado. `app/chamados/services/disputa_emissao.py:2015-2035`; `app/chamados/views.py:1486-1491`.
5. Usar uma guarda de expedição que impeça o envio síncrono antes do commit nos caminhos de escrita e selar os seis sítios de rede identificados. [nao verificado]

A implementação comum precisa preservar as diferenças existentes de payload, TTL e tratamento de canal expirado. `app/chamados/push_utils.py:28-61`; `app/ponto/webpush.py:44-76`; `app/chamados/fcm_utils.py:55-98`; `app/ponto/management/commands/processar_alertas_turno.py:264-288`.

O padrão `on_commit` já está explicitamente empregado para cancelar efeitos, inclusive push, quando o ato é desfeito. `app/ponto/portas/celula.py:791-810`.

A garantia obtida é que o envio depende do commit. A entrega durável após queda do processo e a retentativa pertencem ao contrato O-OUTBOX registrado, com tabela e consumidor. `app/docs/PLANO-PADROES.md:15-21`.

### Escritores e leitores envolvidos

Nenhum campo novo é necessário no recorte temporal proposto.

| Campo existente | Escritor | Leitor |
|---|---|---|
| `ChamadoColaborador.prazo_sla` | `models.py:627-645` | `app/chamados/catalogo/motor.py:54-68`; `app/chamados/services/cobranca.py:86,256` |
| `FollowupChamado.conteudo` | `app/chamados/services/nota.py:75-109` | `app/chamados/views.py:938`; `app/chamados/models.py:1894-1900` |
| `LogAuditoria.acao`, `descricao` | `app/core/observ.py:149-152`, via `auditoria.py:8-25` | Consulta histórica acima |
| `Holerite.avisado_em`, `falha_em`, `falha_motivo` | `app/holerite/servicos.py:109-133`; `app/holerite/views.py:1772` | `app/holerite/matriz.py:476-489`; `app/holerite/views.py:634,1019` |
| `OrdemSubstituicao.push_enviado_em`, `push_status` | `app/ponto/services/cobertura.py:190-192` | Mesma porta, resposta em `app/ponto/services/cobertura.py:194-199` |
| `escalonado_para_dp`, `escalonado_em` | `app/chamados/models.py:648-669` | `app/ponto/management/commands/escalonar_chamados_supervisao.py:99-105` |
| `Colaborador.fcm_token`, campos de remoção | `app/colaboradores/fcm.py:61-64` | `app/chamados/fcm_utils.py:101-106` |
| `PushSubscription.ativa` | `app/ponto/views.py:1987`; `app/ponto/webpush.py:65-66` | `app/chamados/push_utils.py:25`; `app/ponto/webpush.py:35` |

Os escritores dos recibos e do estado do canal devem continuar recebendo o resultado da expedição efetiva.

### Testes e mutantes [nao verificado]

Casos propostos para o construtor.

| Caso | Resposta esperada | Mutante |
|---|---|---|
| Disputa nova, repasse e âncora dentro de atomic externo | Zero envios antes do commit; Web Push e FCM após commit | Envio direto dentro do savepoint | [nao verificado]
| Rollback após emissão programada | Zero envios, inclusive após sair do atomic externo | Envio antes do commit | [nao verificado]
| Rollback apenas do savepoint interno | Cancelar apenas seus callbacks | Fila fora da vida do savepoint |
| Recobrança | Prazo e trilha gravados, aviso após commit, respostas intactas | Push síncrono; recobrança apagando respostas | [nao verificado]
| Cartório, batida ausente e bloqueios de batida | Notificação somente depois de confirmado o chamado | Corrigir apenas `disputa_emissao.py` |
| Modo `push_disputa_silenciado` | Zero envio; `previstos` preenchido | Consultar o ContextVar tardiamente no callback | [nao verificado]
| FCM falha e Web Push funciona | Resultado real de sucesso pelo Web Push | Retorno fictício ou perda do fallback | [nao verificado]
| Holerite sem token ou com falha | Placar e carimbos correspondem ao resultado recebido | Carimbar sucesso ao agendar |
| Falha em um callback | Os avisos independentes restantes são executados | Callback interrompendo toda a fila |

Arquivos de teste existentes que podem servir de base: [nao verificado]

- `app/chamados/tests/test_recobrar_questionario.py:81-142`.
- `app/chamados/tests/test_porta_disputa_emissao.py:223-231`.
- `app/chamados/tests/test_push_fcm.py:106-227`.
- `app/chamados/tests/test_e4d_contrato_rota_b_reabrir.py:253-267`.
- `app/colaboradores/tests/test_desligamento_liquida_fio.py:289`, exemplo de `captureOnCommitCallbacks`.

Há uma particularidade do ensaio de backfill. Ele mantém a previsão de push e a fila de callbacks sob controle explícito de savepoints. Deve-se preservar esse protocolo. `app/chamados/management/commands/backfill_fio_morto_e4b.py:467,490-491,543-575`.

---

# PORTA-CONFERE-TRAVA-C3

## 8. Caminho do produtor real

Cenário alcançável pela compo

[truncado em 20000 de 29511 caracteres]

## 19/12 19:21 · sessao 353552cce67c · - · - · origem=Ronald (tmux)

**Declaração por texto — dois defeitos confirmados.**

- O formulário do modal posta `aplicar_declaracao_texto`, mas o roteador não reconhece essa ação e devolve “Nada a fazer.” `app/templates/chamados/partials/modal_fio.html:140-145`, `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:818-819`, `:981-1019`.
- O POST direto do detalhe local realmente aplica a declaração. O serviço chama `validar_pergunta`, mas descarta `erros`, `irmas` e `devolvida`. A view mostra somente `msg`, com cor por `ok`. Assim a recusa cuja causa está em `erros` perde a explicação. `app/chamados/services/declaracao_texto.py:745-749`, `app/chamados/views.py:510-514`, `app/chamados/services/validacao.py:867-896`.
- O caminho de pergunta antiga já validada sem batida está curado. Retorna `validada_sem_registro`, `ok=False`, manda refazer pela supervisão e o botão é substituído por esse aviso. `app/chamados/services/declaracao_texto.py:713-731`, `app/templates/chamados/partials/modal_fio.html:138-150`.

**Fio e toasts.**

- O explicador conta respostas aguardando validação e já fornece `pergunta_id`, dia e texto. A gaveta mostra data, pergunta truncada e “Resposta aguardando decisão”, sem PK visível. Falta a indicação explícita pedida pelo backlog. `app/chamados/services/explicador.py:96-109`, `:193-195`, `app/templates/chamados/partials/modal_fio.html:473-488`.
- As duas cascas incluem `_dialogo.html`. Cada chamada cria e acrescenta um novo elemento, removido após dez segundos. Nove chamadas rápidas produzem nove caixas. `app/templates/base.html:405`, `app/templates/base_app.html:145`, `app/templates/core/_dialogo.html:26-43`.

**Desenho proposto.**

- Religação da declaração no `processar_post_fio`, com a guarda de colaborador/RBAC já existente em `app/chamados/services/fio.py:823-827`. Preservar retorno completo de `validar_pergunta` e reutilizar a tradução de `app/chamados/services/acoes_disputa.py:33-74`.
- Incluir nome do marco e PK nos itens já classificados como `aguarda_validacao`. A identidade está nos campos `motivo`, `instancia_marco` e PK, e o catálogo dispõe de `label_motivo`. `app/chamados/models.py:3020-3037`, `app/chamados/catalogo/query.py:34-41`, `app/chamados/services/explicador.py:96-109`.
- Agrupar chamadas de `showToast` em um elemento com contagem, preservando cada razão distinta. `app/templates/core/_dialogo.html:26-43`, `app/docs/BACKLOG.md:1499`.

**RED e mutantes propostos.**

| Caso | Mutante que deve morrer |
|---|---|
| POST HTMX da declaração com competência aberta, nova Batida e aviso verdadeiro | Rota omitida, retorno “Nada a fazer” |
| Recusa de plantio pela declaração, nenhuma Batida e motivo traduzido | Descartar `erros`, usar apenas `ok` |
| Duas perguntas pendentes de validação e uma já validada | Mostrar apenas contagem, PK errado, incluir a validada |
| Nove toasts rápidos nas duas cascas, um elemento com contagem nove | `appendChild` por evento |
| Razões distintas no mesmo intervalo | Perder motivo por sobrescrita |

O teste existente de declaração chama o serviço diretamente, por isso não detecta a rota HTTP perdida. `app/chamados/tests/test_declaracao_texto.py:69-78`. O teste JS existente já exercita ambas as cascas. `app/core/tests/test_toast_le_o_motivo.py:100-103`.

**Leis aplicáveis.** Origem, testemunha, escritor único e medida na fonte. `app/docs/LEIS.md:59-65`. Tela e ação consultam o mesmo juiz, botão somente se age, feedback obrigatório e texto compartilhado. `app/docs/LEIS-UI.md:23-25`, `:39-41`, `:56-65`, `:77-80`.

**Trechos para o construtor.**

`app/chamados/services/declaracao_texto.py:747-749`

```python
r = validar_pergunta(perg.pk, autor, confirmar_implausivel=True, disputa=d, request=request,
                     resposta_esperada=aceita)
return {'ok': bool(r.get('ok')), 'estado': r.get('estado'), 'msg': r.get('msg') or '', 'pergunta_id': perg.pk}
```

`app/chamados/services/fio.py:1018-1019`

```python
# Fix F8-1A: POST sem acao reconhecida (era UnboundLocalError no fio)
return resp_final('aviso', 'Nada a fazer.')
```

`app/chamados/services/explicador.py:105-109`

```python
if est == PerguntaDisputa.RESPONDIDA:
    base.update(estado='aguarda_validacao', dono='admin',
                acao='Resposta aguardando decisão.',
                motivo='colaborador respondeu %s' % (p.resposta_colab or ''))
    return base
```

`app/templates/core/_dialogo.html:35-43`

```javascript
var box = document.createElement('div');
// ...
box.textContent = msg;
document.getElementById('hx-toast-container').appendChild(box);
setTimeout(function(){
  box.style.transition = 'opacity .3s ease';
  box.style.opacity = '0';
  setTimeout(function(){ box.remove(); }, 300);
}, 10000);
```

Execução em navegador e incidência atual em produção [nao verificado].

## 19/12 19:21 · sessao ea3c86b322fe · - · - · origem=Ronald (tmux)

### Pontos 1 e 2

**(1) Achado estrutural ainda existente, sem caso atual.** As duas chaves de `ESPERA` coincidem com `ABERTAS` hoje. Um novo estado aberto sem correspondência no mapa derrubaria os três leitores, pelo acesso direto `ESPERA[status]`. Não localizei a guarda que compara os conjuntos. `app/ponto/services/ausencia.py:1071`, `app/ponto/services/dia_decidido.py:146-149`, `:475-480`, `app/docs/BACKLOG.md:2158`.

Entrada concreta para reproduzir futuramente o defeito: declaração em dia passado da janela, sem cobertura aprovada concorrente, com estado hipotético `aguardando_revisao` acrescentado a `ABERTAS` e `STATUS_CHOICES`, mas sem entrada em `ESPERA`. A cobertura da cobrança selecionaria a ocorrência, o espelho a transportaria como pendente e `do_dia` levantaria `KeyError`. `app/ponto/turnos.py:2604-2608`, `app/ponto/services/espelho.py:601-611`, `:910-917`, `:314-334`, `:1388`, `app/ponto/services/dia_decidido.py:479`.

Os leitores atingidos:

- Espelho web, antes de renderizar o crachá de ausência. `app/ponto/views.py:161-163`, `:211-218`, `app/templates/ponto/espelho.html:206-208`.
- PDF, antes de alcançar a coluna Obs. `app/relatorios/pdf_espelho.py:239-243`, `:641-643`, `:681-692`.
- API v2, antes de montar `palavra_dia` no JSON. `app/api/views.py:1295-1304`, `:1335-1340`, `:1493-1501`, `:1561-1569`, `app/api/urls.py:81`. Renderização no aplicativo compilado [nao verificado].

Consulta de exposição, somente leitura, com campos existentes no modelo (`app/ponto/models.py:748-760`, `:814-815`):

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS
from ponto.services.dia_decidido import ESPERA

Ausencia.objects.filter(
    status__in=ABERTAS,
).exclude(
    status__in=tuple(ESPERA),
).values('status', 'tipo').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador_id', distinct=True),
)
```

O resultado é necessariamente vazio com os conjuntos atuais. Contagens de produção [nao verificado].

**(2) Comentário ainda desatualizado.** Afirma que a palavra sai de `get_status_display` quando existe e que o mapa apenas encurta. O compositor do dia efetivamente consulta o mapa diretamente, enquanto o Histórico prefere o mapa e aceita o texto do cadastro na ausência de chave. `app/ponto/services/dia_decidido.py:144-149`, `:479`, `:671-674`. Impacto funcional do comentário isolado: zero.

### Desenho curto

1. Acrescentar ao teste existente `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:28-65` a igualdade `set(ESPERA) == set(ABERTAS)` e a verificação de palavras não vazias. Mutantes: acrescentar estado aberto sem palavra, remover palavra, acrescentar chave órfã, substituir texto por vazio.
2. Preservar os casos existentes que distinguem documento e DP, exigem `KeyError` para estado fechado/inválido e verificam consumo do mapa por substituição controlada. `app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:35-65`.
3. Corrigir exclusivamente o comentário `app/ponto/services/dia_decidido.py:144-145` para descrever o mapa como fonte da espera curta e seu contrato de cobertura dos estados abertos.
4. Preservar os casos PDF `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47` e web `app/ponto/tests/test_a4_espelho_ausencia_aberta.py:97-119`.

Nenhum campo persistido precisa mudar. O status nasce de `estado_inicial`, é gravado na criação após validação e posteriormente escrito por `mudar_estado`. `app/ponto/services/ausencia.py:618-637`, `:674-679`, `:1085-1103`, `:1132-1173`. `ABERTAS` já consta como autoridade registrada. `app/core/juizes.py:262-267`.

Não há dependência de um juiz em unificação para esses dois reparos, pois a proposta conserva o veredito e suas entradas. Existe coincidência textual com `A4-PUSH-E-BOTAO-DA-ESPERA` e `A4-FILA-TEXTO`, cuja fila já pede texto único e acentuação de decisão. `app/docs/BACKLOG.md:2160`, `:3485-3486`. O push atual ainda contém a frase fixa `Aguarda validacao do DP.` em `app/ponto/services/ausencia.py:986`.

Leis aplicáveis: L-001, L-002, L-003, L-007, L-037 e L-110. `app/docs/LEIS.md:59-65`, `:87`, `:138`. O corte específico autoriza distinguir as duas esperas pela autoridade, sem regra nova do dia. `app/docs/PROMPTS.md:2948`, `:2954`, `:2982`. Perguntas de lei sem resposta para pontos 1 e 2: **0**.

### Recortes para o construtor

`app/ponto/services/ausencia.py:1071`

```python
ABERTAS = ('aguardando_documento', 'aguardando_decisao')
```

`app/ponto/services/dia_decidido.py:144-149`

```python
# O que o STATUS do lancamento diz, em lingua de admin. Sai do `get_status_display` quando existe;
# este mapa e so o encurtamento para caber na linha do tempo.
ESPERA = {
    'aguardando_documento': 'aguardando documento',
    'aguardando_decisao': 'aguardando decisao do DP',
}
```

`app/ponto/services/espelho.py:915-917`

```python
'_pendente_do_dia': (
    _aus_por_data.get(data)
    if getattr(_aus_por_data.get(data), 'status', None) in _ABERTAS_AUS else None),
```

`app/ponto/services/dia_decidido.py:474-480`

```python
if cobertura is None and pendente is not None:
    return {'veredito': v,
            'palavra': palavra_do_dia(PENDENTE, tipo=getattr(pendente, 'tipo', None),
                                       minutos=getattr(pendente, 'minutos', 0) or 0,
                                       sem_anexo=not getattr(pendente, 'documento', None),
                                       espera=ESPERA[getattr(pendente, 'status', None)]),
            'cor': CORES[PENDENTE], **_ninguem}
```

`app/ponto/services/dia_decidido.py:671-674`

```python
# ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
cartao = dict(cartao, veredito=v, cor=CORES[v],
              rotulo=palavra_do_dia(v, tipo=a.tipo,
                                    espera=ESPERA.get(a.status, a.get_status_display())))
```

Nenhum arquivo foi alterado.

## 19/12 19:21 · sessao bca3fdca4ea1 · - · - · origem=Ronald (tmux)

**Ponto 4 permanece no hash.** A API oferece `Anexar comprovante` em qualquer ausência aberta sem documento, inclusive férias. O POST recusa essa ação com 409 e `ferias_derivada`. A escrita já foi protegida pelo HJ-091, mas a oferta ainda ignora essa guarda. `app/api/views.py:1018-1039,1123,3073-3081`; `app/ponto/services/ausencia.py:139-145,1190-1213`.

A entrada concreta é uma ausência `tipo='ferias'`, `status='aguardando_decisao'` ou `'aguardando_documento'`, documento vazio, associada a um chamado visível do mesmo colaborador por `contexto_json.ausencia_id`. O problema é demonstrável pelo contrato HTTP. A renderização nativa [nao verificado]. `app/chamados/services/janela_colab.py:49-74`; `app/api/tests/test_api_chamado_anexo_pendente.py:3-5`.

**Alcance:** contar os cruzamentos de férias abertas sem documento com chamados visíveis `modulo_origem='ausencia_colab'`, comparando seus identificadores e colaboradores. A consulta deve usar `chamados_visiveis_colab`, pois o GET grava marcações de leitura. Volume em produção [nao verificado]. `app/ponto/models.py:716-725,751-755,782-785,812-814`; `app/chamados/models.py:52,60-61`; `app/api/views.py:1015-1039`.

**Desenho:** compartilhar a consulta à guarda de férias entre o leitor API e a porta de anexo. Preservar a oferta para ambos os estados abertos dos demais tipos. O card web também tem um leitor independente que usa `contexto_json.tem_documento`, em vez da ausência atual, e oferece essa mesma porta. `app/ponto/services/ausencia.py:139-145,1071,1200-1207`; `app/templates/chamados/partials/_card_atendimento.html:67-73`.

**Leis:** L-001, L-002, L-003, L-007, UI L2/L4 e a exclusão expressa de férias da A4. Zero perguntas de lei pendentes para ocultar a oferta ilegal. `app/docs/LEIS.md:59-65`; `app/docs/LEIS-UI.md:23-26,39-49`; `app/ponto/services/ausencia.py:114-145,1053-1057`.

**Dependência:** a obra A4-PUSH-E-BOTAO-DA-ESPERA tem a mesma classe de incoerência na apresentação, mas o BACKLOG descreve mudança no push e nos formatos oferecidos pelo lote, sem indicar alteração no bloco `anexo_pendente`. `app/docs/BACKLOG.md:3485-3486`. Detalhes da obra em prova [nao verificado].

Os recortes, escritores, leitores e casos de teste com mutantes foram encaminhados ao agente principal. [nao verificado]

## 19/12 19:20 · sessao 0e849502a99d · - · - · origem=Ronald (tmux)

**Ponto 3 — curado.** O BACKLOG registra a baixa pela A4-HISTORICO-UMA-ESPERA em 17/12, após identificar 21 lançamentos de 12 pessoas. (app/docs/BACKLOG.md:2159)

- A entrada com `tipo='atestado', status='aguardando_documento', documento=None` tem veredito `PENDENTE`; a função `linha_do_tempo` usa `ESPERA` no compositor único, que devolve `Atestado aguardando documento`. A guia Histórico imprime `h.rotulo`. (app/ponto/services/dia_decidido.py:146-149,259-267,498-509,668-674; app/templates/ponto/partials/painel_ausencia.html:198)
- O relatório em lote usa as mesmas linhas e imprime o mesmo rótulo na tabela e no CSV. (app/ponto/services/atestados_lote.py:46-65,128; app/templates/relatorios/atestados_lote.html:79)
- O selo existente cobre ambos os estados abertos, todos os tipos, presença de anexo, minutos, status fora do mapa e os estados finais. (app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:110-166)
- Nenhuma nova cura necessária. O aval autoriza exclusivamente alterar texto da autoridade, sem regra de dia. (app/docs/PROMPTS.md:2954)

**Consulta somente leitura** para quantificar lançamentos atualmente pertencentes à classe anteriormente afetada, respeitando as raízes do Histórico:

```python
from django.db.models import Count
from ponto.models import Ausencia
from ponto.services.ausencia import ABERTAS

Ausencia.objects.filter(
    documento_referencia__isnull=True,
    status__in=ABERTAS,
).values('status').annotate(
    lancamentos=Count('pk'),
    pessoas=Count('colaborador', distinct=True),
)
```

Campos confirmados em app/ponto/models.py:748-750,806-815. Resultado em produção [nao verificado].

**Sobreposição A4-PUSH** [nao verificado]

- O push ainda tem corpo fixo `Aguarda validacao do DP.`, inclusive na entrada cujo estado é `aguardando_documento`. O título já informa `SEM DOCUMENTO`. Cabe corrigir a frase na origem lendo o estado escrito por `estado_inicial`. (app/ponto/services/ausencia.py:954-987,1085-1103)
- O lote no hash só oferece CSV e ZIP. Um GET manual com `formato=pdf` cai em HTML, porém o botão PDF do lote já desapareceu do template. (app/templates/relatorios/atestados_lote.html:43-48; app/relatorios/views.py:385-398)
- O botão PDF do drawer Histórico continua encaminhando a uma view HTML. (app/templates/ponto/partials/painel_ausencia.html:258; app/ponto/views.py:2035,3055)
- O texto de reversão ainda afirma que o anexo está presente quando o estado é `aguardando_decisao`, inclusive para tipos que podem começar nesse estado sem documento. O painel também escreve literalmente `Aguardando o documento`. (app/ponto/views.py:2739-2742; app/ponto/services/ausencia.py:1097-1103; app/templates/ponto/partials/painel_ausencia.html:341)
- Esses textos estão registrados como fila conjunta da A4-PUSH. (app/docs/BACKLOG.md:3485-3486)

**Leis** L-001, L-002, L-003, L-007 e L-123. (app/docs/LEIS.md:59-65,146) A ordem específica determina o mesmo compositor para o Histórico e a distinção dos dois estados no espelho e PDF. (app/docs/PROMPTS.md:123,2948,2954) Perguntas de lei sem resposta escrita para o ponto 3: 0.

**Trecho central já curado** (app/ponto/services/dia_decidido.py:669-674)

```python
v = veredito_do_lancamento(a)
if v != cartao['veredito']:
    # ainda em espera: a palavra diz o TIPO e o estado, nunca o efeito que ele teria
    cartao = dict(cartao, veredito=v, cor=CORES[v],
                  rotulo=palavra_do_dia(v, tipo=a.tipo,
                                        espera=ESPERA.get(a.status, a.get_status_display())))
```

**Trecho do push ainda pendente** (app/ponto/services/ausencia.py:985-988)

```python
if criado:
    push_dp(titulo=titulo, corpo='Aguarda validacao do DP.', [nao verificado]
            url='/ponto/ausencias/?registro=%s' % ausencia.pk)
return chamado
```

Testes do Histórico já existentes verificam os mutantes de prefixo duplicado, fusão ou troca dos estados, compositor paralelo, ausência de alternativa textual para estado novo e alteração indevida dos estados finais. (app/ponto/tests/test_a4_palavra_espera_da_ausencia.py:125-166) Execução nesta leitura [nao verificado].

## 19/12 19:20 · sessao df199dbfbcc7 · A-TELA-PARTE-2 · leitura · origem=Code

RESUMO: achado | proximo: unificar a palavra e o predicado pelo D4, corrigindo a lavra na origem | onde: app/ponto/status_dia.py:201

## 1. Respostas da entrada

| Pergunta | Resposta |
|---|---|
| **Já faz?** | **Parcialmente. O defeito permanece.** O calendário lê o status do D4, mas calcula a palavra por `datas_em_aberto`. O PDF recebe essa palavra pelo espelho. `app/colaboradores/services/calendario.py:834-849`, `app/ponto/services/espelho.py:1388` |
| **Quanto afeta?** | A última medida registrada, de 17/12, encontrou **79 dias de 55 pessoas** com divergência calendário/PDF e **101 dias de 66 pessoas** com aberto e ok simultaneamente, na competência 11. `app/docs/BACKLOG.md:2186`. Remedição no hash fornecido [nao verificado]. |
| **Cabe na origem com validação ou aviso simples?** | **Não.** Existe um defeito de classificação na lavra e uma duplicidade de autoridade na leitura. A correção exige os dois pontos. `app/ponto/supra_juiz.py:343-356`, `app/docs/CORTES.md:705` |
| **Depende de juiz em obra?** | **Sim.** Consome a geometria e o dia da batida, a célula e a guarda da competência entregue. Compartilha diretamente o juiz do botão com FOLGA-TRABALHADA-RESOLVE. `app/ponto/status_dia.py:282-300`, `app/ponto/services/cartorio.py:1660`, `app/docs/BACKLOG.md:1159,1929,2546` |

A primeira parte está registrada como pousada em `4bac7b0f9`. A parte 2 continua registrada e perdeu a dependência da PAR em 17/12. `app/docs/BACKLOG.md:2141,2186`.

## 2. Onde nasce a contradição

Existem três respostas no mesmo dia.

| Resposta | Autoridade atual |
|---|---|
| Status, como `ok`, `irregular`, `aberto` | D4, lendo a coluna lavrada ou o relógio. `app/ponto/status_dia.py:201-217,282-300` |
| Palavra, como `Em aberto`, `Trabalhou`, `Falta` | `do_dia`, alimentado pela lista derivada em `folha_manda`. `app/ponto/services/dia_decidido.py:358-434`, `app/relatorios/cartao_pela_celula.py:469-472` |
| Botão Resolver dia | Status D4, pergunta aberta ou último recurso, dia passado e ausência de recusa. `app/colaboradores/services/calendario.py:93-104` |

A lista antiga de abertos reúne:

- Turnos abertos descontadas as sobras.
- Saídas órfãs.
- Furos apurados pelo motor, respeitando o teto temporal e a isenção.
- Subtração das faltas decididas e do turno vivo.

`app/ponto/services/espelho.py:371-386`, `app/ponto/services/dia_decidido.py:346-355`.

Portanto, uma célula lavrada `ok` pode coexistir com um candidato a aberto produzido pelo motor. O calendário publica ambos no mesmo dicionário. `app/colaboradores/services/calendario.py:782-849`.

**A lei de 24/11 já determina a autoridade de destino, o D4.** `app/docs/CORTES.md:705`.

## 3. Censo dos leitores

O registro original enumera nove sítios. `app/docs/RELATO.md:12735`. O caminho atual é este.

| Leitor ou produtor | O que responde | Autoridade atual |
|---|---|---|
| API do espelho | Palavra, cor e veredito | Espelho. O status vem separadamente do D4. `app/api/views.py:1364-1385,1454-1466` |
| Espelho, compositor | Palavra individual | `do_dia` e lista de abertos. `app/ponto/services/espelho.py:301-334` |
| Espelho, montagem final | Aplica palavra aos dias | `folha_manda`. `app/ponto/services/espelho.py:1369-1388` |
| Pauta do DP | Pessoas e dias com passivo aberto | Lista do cartão. `app/ponto/services/dias_em_aberto.py:115-129` |
| `folha_manda` | Datas e quantidade de dias abertos | Motor, geometria, decisões e fechamento mensal. `app/relatorios/cartao_pela_celula.py:393-395,469-472` |
| PDF, cabeçalho | Quantidade de dias a decidir | `dias_em_aberto`. `app/relatorios/pdf_espelho.py:490-491` |
| PDF, linha | Palavra do dia | Espelho. `app/relatorios/pdf_espelho.py:238-259,641-643` |
| Painel de furos | Dias a cobrar | D4, status `irregular`. Abre o calendário com `NAO_PERGUNTADO`. `app/relatorios/furos.py:146-188` |
| Diff PDF/espelho | Divergência entre resumos | Compara cardinalidade das listas. `app/relatorios/management/commands/diff_pdf_x_espelho.py:36,80-92` |

O censo atual ainda inclui os seguintes consumidores.

- **Calendário:** status D4, palavra pela lista antiga e botão pelo predicado próprio da oferta. `app/colaboradores/services/calendario.py:719-725,832-849,897-901`.
- **Tarefa do dia:** consome a oferta plural de Resolver dia. `app/chamados/services/tarefa_do_dia.py:760-766`.
- **Placar da folha e vigias:** agregam `dias_em_aberto`. `app/folha/porta_export.py:647,762-763`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:64,78`.

## 4. Em que entradas calendário e PDF divergem

**O PDF atual é uma projeção do espelho. Ambos os caminhos apuram fatos vivos e consultam dados gravados.** `app/relatorios/pdf_espelho.py:238-259`, `app/ponto/services/espelho.py:390-404`, `app/relatorios/cartao_pela_celula.py:347-351`.

| Entrada concreta | Calendário | PDF |
|---|---|---|
| Ausência aguardando documento | Omite `pendente` | Recebe `pendente` e escreve `Atestado aguardando documento` |
| Ausência aguardando decisão | Mesma omissão | Escreve `Atestado aguardando decisao do DP` |
| Geometria | `CargaDaJanela.turnos(ate=agora)` | `turnos_do_colab` sem esse corte explícito |
| Janela de apuração | Até hoje | Período exato, até ontem |
| Alimentação da precedência A2 | Pode fornecer o vínculo ativo e sua foto de folgas | Consulta A2 sem esses argumentos |

Fontes, respectivamente, `app/colaboradores/services/calendario.py:357-361,634-647,834-839`, `app/ponto/services/espelho.py:329-332,634-637,665-668,915-918,1295-1302`, `app/ponto/services/dia_decidido.py:474-480`.

### O leitor que não migrou

**O calendário ficou fora da migração da palavra de ausência pendente.** Ele já carrega `_aus_map` pela autoridade da cobertura para cobrança, mas omite esse insumo ao chamar `do_dia`. O espelho entrega o insumo e o PDF imprime sua resposta. `app/colaboradores/services/calendario.py:619-623,834-839`, `app/ponto/services/espelho.py:915-918,329-332`.

Há também o painel de furos, cujo código declara expressamente que ainda deixa de perguntar a palavra, esperando poder lê-la pela lavra. `app/relatorios/furos.py:170-188`.

### Casos nominais registrados

- Col945, 24, 26 e 28/10, estava entre os casos de `ok` com texto Em aberto. `app/docs/PROMPTS.md:2814`.
- Col94, 719/720 minutos, col438, 659/660, col220, 418/420, e col922, 474/480, motivaram a lei da tolerância de dia cheio. `app/docs/RELATO.md:12735`.
- Col941, 16–19/11, tinha uma falta aprovada de 1.920 minutos. A palavra repetia 32h por dia, embora o rateio fosse 480 minutos por dia. Esse defeito permanece no compositor usado pelos dois leitores. `app/docs/RELATO.md:12825`, `app/ponto/services/dia_decidido.py:543-556`, `app/folha/export.py:113-141`.

A identificação individual dos 79 e dos 101 dias de 17/12, assim como sua distribuição entre essas causas, está [nao verificado].

## 5. Consulta de produção, somente leitura

A medida precisa chamar os produtores reais. `em_aberto`, `palavra_dia` e `resolver_dia_oferecido` são chaves de respostas em memória. `CelulaDia.status_dia` e `DiaPago.furo_apurado` são campos persistidos. `app/colaboradores/services/calendario.py:840-849,900`, `app/escala/models.py:1976-1977`, `app/ponto/models.py:374-376`.

Consulta proposta, com transação explicitamente de leitura, seguindo o precedente de `app/chamados/management/commands/medir_passivo_slot_celula.py:184`. Universo pela porta existente em `app/ponto/services/fechamento.py:505-566`.

```python
from collections import defaultdict
from django.db import connection, transaction
from django.utils import timezone
from ponto.services.fechamento import universo_da_competencia
from ponto.janelas import janela_fechamento
from colaboradores.services.calendario import contexto_calendario
from relatorios.pdf_espelho import _coletar_dados_espelho

achados = defaultdict(set)
erros = []

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()
    colabs = universo_da_competencia(11, 2026).select_related('empresa')

    for c in colabs:
        try:
            with transaction.atomic():
                di, df = janela_fechamento(11, 2026, c.empresa)
                cal = contexto_calendario(c, {
                    'modo': 'competencia', 'mes': '11', 'ano': '2026',
                }, agora=agora)
                pdf = _coletar_dados_espelho(c, di, df, agora=agora)

                C = {x['data']: x for x in cal['dias']}
                P = {x['data']: x for x in pdf['dias']}

                for d in C.keys() ^ P.keys():
                    achados['sem_linha'].add((c.pk, d))

                for d in C.keys() & P.keys():
                    x, y = C[d], P[d]
                    par = (c.pk, d)

                    if not x['em_aberto_perguntado']:
                        achados['nao_medido'].add(par)
                        continue

                    aberto = x['veredito_dia'] == 'em_aberto'

                    if aberto != (y['veredito_dia'] == 'em_aberto'):
                        achados['predicado_diverge'].add(par)
                    if x['palavra_dia'] != y['palavra_dia']:
                        achados['texto_diverge'].add(par)
                    if aberto and x['status'] == 'ok':
                        achados['aberto_e_ok'].add(par)
        except Exception as e:
            erros.append((c.pk, str(e)))

for classe, pares in achados.items():
    print(classe, len(pares), len({p for p, _ in pares}))
    print(sorted(pares))

print('erros', erros)
```

As assinaturas e chaves existem em `app/ponto/janelas.py:66-69`, `app/colaboradores/services/calendario.py:293-316,840-849` e `app/relatorios/pdf_espelho.py:176-259`.

Para cada par divergente, complementar a consulta com:

- `CelulaDia.colaborador_id`, `data`, `ata`, `veredito`, `protestos`, `status_dia`.
- `DiaPago.colaborador_id`, `data`, `mes`, `ano`, `tipo`, `versao`, `furo_apurado`.
- `FechamentoMensal.colaborador_id`, `mes`, `ano`, `turnos_abertos`.

`app/escala/models.py:1839-1859,1930-1977`, `app/ponto/models.py:320-328,374-376,410-434`.

A consulta está proposta, sem execução em produção. O universo exato da medição anterior está [nao verificado].

## 6. Dependência das obras vivas

| Obra | Relação comprovada |
|---|---|
| DIA-DA-BATIDA-JUIZ-UNICO | **Direta.** D4 consome turnos e encerramento. `app/ponto/status_dia.py:282-295`, `app/docs/BACKLOG.md:1929` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | **Entrada compartilhada.** Muda períodos e realizado, que alimentam a classificação de dia cheio. `app/ponto/supra_juiz.py:343`, `app/docs/BACKLOG.md:2923` |
| FOLGA-TRABALHADA-RESOLVE | **Direta.** Mesmo juiz `resolver_dia_oferecido`. `app/docs/BACKLOG.md:1159` |
| COMPETENCIA-PAGA-UM-JUIZ | **Direta na cura da lavra.** A ponta sem par passa pela guarda de competência entregue. `app/ponto/services/cartorio.py:1660`, `app/docs/BACKLOG.md:2546` |
| O50-CELULA-APOS-DESLIGAMENTO | **Entrada compartilhada.** Corrige `CelulaDia.trabalha`, lida pela precedência e pelo D4. `app/ponto/precedencia.py:415-434`, `app/docs/BACKLOG.md:1513` |
| VINCULO-DE-HOJE-FORA-DO-CENSO | **Entrada compartilhada.** O calendário alimenta A2 com vínculo ativo em determinado ramo. `app/colaboradores/services/calendario.py:634-647`, `app/docs/BACKLOG.md:1953` |
| BUG-ORFAO-COM-PAR | Consome a mesma geometria. Cura própria do emissor. `app/docs/BACKLOG.md:3448` |
| ABONO-LE-O-CATALOGO | Corrige rubrica de abono. O D4 já consulta o catálogo. `app/ponto/status_dia.py:324-325`, `app/docs/BACKLOG.md:2326` |
| AVISO-ABONO-EM-DIA-TRABALHADO | Consome fato de trabalho para aviso. `app/ponto/services/ausencia.py:260-285`, `app/docs/BACKLOG.md:2920` |
| ROTULO-APLICADA-SEM-BATIDA | Atua sobre estado da materialização da pergunta. `app/docs/BACKLOG.md:2520` |
| A4-PUSH-E-BOTAO-DA-ESPERA | Compartilha o significado da espera. Sua fila trata frase do push e formato de documento. `app/docs/BACKLOG.md:3485` |

A troca dos leitores pode consumir o D4 existente. A correção da origem precisa coordenar as entradas do turno, a proteção da competência e a extensão do botão. `app/docs/CORTES.md:705`, `app/ponto/status_dia.py:201-217`, `app/docs/BACKLOG.md:1159,1929,2546`.

## 7. Desenho mínimo

1. **Corrigir a lavra da ponta sem par.** Aplicar a lei de dia cheio com lacuna de até dez minutos em `app/ponto/supra_juiz.py:343-356`. Hoje a comparação é estrita, `real < prev`.

2. **Publicar a resposta comum pelo D4.** Estender a composição existente com a decisão lavrada, a fonte, o andamento e a informação de ausência necessária. O predicado `status in STATUS_QUE_PEDEM_DECISAO` sozinho falha nos casos registrados de turno vivo e isento sem certidão. `app/ponto/status_dia.py:201-217`, `app/docs/RELATO.md:12735`.

3. **Migrar os produtores de palavra e lista.** Substituir a classificação antiga de `folha_manda` pela resposta comum, alimentando calendário e espelho. PDF, app e Pauta herdam a publicação. `app/relatorios/cartao_pela_celula.py:469-472`, `app/ponto/services/espelho.py:301-334`, `app/colaboradores/services/calendario.py:834-849`.

4. **Completar o insumo da ausência pendente e do rateio diário.** Reutilizar `_aus_map`, `ABERTAS`, `ESPERA` e a autoridade de rateio. `app/colaboradores/services/calendario.py:623`, `app/ponto/services/dia_decidido.py:146-149,474-480,543-556`, `app/folha/export.py:113-141`.

5. **Migrar painel e vigia.** Comparar identidade das datas e resposta da regra por dia. `app/relatorios/furos.py:170-188`, `app/relatorios/management/commands/diff_pdf_x_espelho.py:80-92`.

### Escritores e leitores dos campos envolvidos

| Campo | Escritor | Leitor relevante |
|---|---|---|
| `CelulaDia.veredito`, `protestos`, `ata`, `status_dia`, `status_rotulo` | Porta P13 `lavrar_veredito`, inclusive decisão humana | D4 e consumidores da célula. `app/ponto/portas/celula.py:1622-1659`, `app/ponto/services/cartorio.py:2192`, `app/ponto/status_dia.py:297-300` |
| `DiaPago.furo_apurado` | Lavratura diária | Vigia da folha. `app/ponto/services/dia_pago.py:378,710-712`, `app/folha/porta_export.py:488-504` |
| `FechamentoMensal.turnos_abertos` | Fechamento mensal | `folha_manda`, que hoje usa zero como veto sobre candidatos. `app/ponto/services/fechamento.py:1272-1278`, `app/relatorios/cartao_pela_celula.py:48-70,393-395` |
| `Ausencia.status`, `minutos` | Serviço de ausência | Cobertura, compositor e rateio. `app/ponto/services/ausencia.py:629,1132-1159`, `app/ponto/services/dia_decidido.py:474-486,543-556` |
| `datas_em_aberto`, `dias_em_aberto` | Publicação em `folha_manda` | Espelho, PDF, Pauta e placar. `app/relatorios/cartao_pela_celula.py:469-472`, `app/ponto/services/espelho.py:1388`, `app/ponto/services/dias_em_aberto.py:115` |

## 8. Casos de teste e mutantes [nao verificado]

Proposta de bateria pela regra, com valores esperados explícitos.

| Caso | Resposta esperada | Mutante que deve morrer | Arquivo |
|---|---|---|---|
| E sem S, dia encerrado, marcos acesos, 320/480 | FURO_PARCIAL, aberto | Lavrar concorde | `app/ponto/tests/test_atela_pergunta_sem_par.py:77` |
| S órfã com realizado positivo | FURO_PARCIAL, falta entrada | Ignorar saída órfã | Mesmo arquivo, linha 79 |
| Lacunas 0, 1, 6 e 10 min, ponta sobrando | Dia cheio | `real < prev` ou excluir exatamente 10 | Mesmo arquivo, linha 86. Lei em `app/docs/PROMPTS.md:2868` |
| Lacuna 11 min, ponta sem par | FURO_PARCIAL | Tolerar 11 | Mesmo arquivo, linha 77. `app/docs/PROMPTS.md:2868` |
| Turno vivo às 10h | Andamento, sem palavra de furo | Usar simplesmente o status `aberto` | `app/relatorios/tests/test_o197_futuro_nao_e_em_aberto.py:339` |
| Isento sem batidas, inclusive sem célula | Sem acusação de furo | Todo `sem_certidao` vira aberto | Mesmo arquivo, linha 272 |
| Isento com entrada sem saída, turno vencido | Aberto | Excluir todo isento | Mesmo arquivo, linha 306 |
| Aguardando documento e aguardando decisão | Frases distintas e iguais nos leitores | Omitir `pendente` ou fundir esperas | `app/relatorios/tests/test_a4_pdf_espera_da_ausencia.py:36-47` |
| Falta aprovada, quatro dias, 1.920 minutos | 8h por dia | Repetir total do lançamento | `app/folha/tests/test_bug8792_rateio_da_falta_por_dia.py`, autoridade em `app/folha/export.py:125-141` |
| Status lavrado concorde versus apuração viva acusando | Palavra e oferta coerentes com a lavra | Restaurar lista do motor no leitor | `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:241` |
| Dia com pergunta aberta e status elegível | Resolver disponível, respeitando guardas | Exigir ausência de pergunta aberta | `app/colaboradores/tests/test_calendario_ultimo_recurso_le_o_c6.py`, regra em `app/colaboradores/services/calendario.py:96-104` |
| Competência entregue | Gravado preservado | Relavrar unicamente pela cura | `app/ponto/tests/test_atela_pergunta_sem_par.py:132-134` |

## 9. Leis e perguntas pendentes

- **L-002 e L-061:** testemunhas leem a mesma autoridade e a lâmpada. `app/docs/LEIS.md:60,97`.
- **L-039 e L-088:** falta decidida e furo em aberto têm significados distintos. `app/docs/LEIS.md:89,122`.
- **L-099:** coerência estrutural entre leitores. `app/docs/LEIS.md:124`.
- **L-092 e L-095:** proteção do gravado exportado e autoridade do dinheiro lavrado. `app/docs/LEIS.md:115,127`.
- **L-102:** palavra própria para ata com minuto e sem turno pareável. `app/docs/LEIS.md:130`.
- **ADR 0002, D1–D5:** escritor único, precedência humana, D4 e relógio. `app/docs/ADR/0002-celula-e-o-dia.md:8-36`.
- **RESPOSTA-LEI-A-TELA-2411-0050:** texto, aberto e botão pelo D4, com correção prévia da lavra. `app/docs/CORTES.md:705`.
- **RESPOSTAS-1-11-2411-0815, item 11:** parte 2 separada e lacuna de até dez minutos considerada dia cheio. `app/docs/PROMPTS.md:2868`.

**Perguntas de lei substantivas sem resposta confirmadas: 0.** Resta uma pendência de autoridade para a espúria de dia cheio. A classificação de cluster continua registrada em `SEM_JUIZ`, com dois sítios de decisão. A exclusão do FURO_PARCIAL está autorizada pela lei, enquanto o tratamento definitivo da espúria precisa respeitar essa pendência. `app/docs/RELATO.md:12735`, `app/core/juizes.py:1236-1241`.

## 10. Trechos para o construtor

**`app/ponto/supra_juiz.py:343-346` — defeito na origem.**

```python
if (dia_encerrado and dia_de_cobranca and 0 <= real < prev
        and not (dia.get('justificado') or sem_ancora or sem_vinculo)
        and insumo.get('trabalha') is not False):
```

**`app/ponto/status_dia.py:297-300` — autoridade lavrada.**

```python
if not em_curso and cel is not None and cel.status_dia:
    out[(_pk, data)] = {'status': cel.status_dia,
                        'rotulo': cel.status_rotulo or ROTULO_STATUS[cel.status_dia], 'fonte': 'lavrado'}
    continue
```

**`app/ponto/services/dia_decidido.py:346-355` — derivador antigo.**

```python
universo = set(resumo.get('datas_turno_aberto') or [])
universo |= set(resumo.get('datas_saida_orfa') or [])
if not isento:
    universo |= {d for d in (resumo.get('datas_furo_apurado') or []) if d <= ate}
fora = set(decididas or ())
if em_curso is not None:
    fora.add(em_curso)
return sorted(universo - fora)
```

**`app/relatorios/cartao_pela_celula.py:469-472` — publicação a migrar.**

```python
_aberto = datas_em_aberto_de(resumo, ate=_ate, isento=_isento_fn(colaborador),
                             decididas=_decididas, em_curso=_em_curso)
resumo['dias_em_aberto'] = len(_aberto)
resumo['datas_em_aberto'] = _aberto
```

**`app/colaboradores/services/calendario.py:834-839` — leitor com insumo ausente.**

```python
_dd = _do_dia(_fd, houve_trabalho=bool(entradas or saidas),
              em_aberto=data in _em_aberto,
              cobertura=_aus_folha_map.get(data), decisao=_decididos.get(data),
              ata_sem_turno=_ata_sem_turno(ata_minutos=ata_min_map.get(data),
                                           sem_turno=not turnos_dia),
              falta_marcos=falta_map.get(data))
```

**`app/ponto/services/espelho.py:329-332` — leit

[truncado em 20000 de 20782 caracteres]

_5221 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
