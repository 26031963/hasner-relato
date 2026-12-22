# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 20:14** · publicado em **22/12/2026 20:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 20:14 · sessao 7013433496d5 · O121 · censo · origem=Code

RESUMO: achado | proximo: medir a parcela removivel por T1 e T2, fechar o RED e construir na ordem da obra | onde: app/colaboradores/services/calendario.py:201-237

## 1. ENTRADA-DE-OBRA

**(1) Já faz ou é produção?**

É uma regressão de desempenho do produto. A fatia 1/3 passou a ensaiar antecipadamente o que o administrador poderia executar. O custo nasce nessa oferta, que atende tanto ao calendário quanto à gaveta. `app/colaboradores/services/calendario.py:201-237`, `app/colaboradores/services/drawer.py:133-143`

**(2) Quanto afeta?**

Medianas das leituras do x_2, considerando separadamente cada tela.

| Acima de 3 s | Base | Fatia 1/3 |
|---|---:|---:|
| Calendário | 0/20 | 6/20 |
| Gaveta | 0/20 | 10/20 |
| Pelo menos uma das telas | 0/20 | 11/20 |

Fonte: `x_2_tempo_medido.txt:6-45,51-90`.

Os 20 colaboradores somam 305 dias pendentes. Os três casos destacados apresentam os seguintes custos.

| Pessoa | Pendentes | Calendário base → obra | Consultas base → obra | Gaveta base → obra | Consultas base → obra |
|---|---:|---:|---:|---:|---:|
| col926 | 25 | 1.340 → 7.294 ms | 138 → 1.034 | 1.836 → 6.360 ms | 443 → 1.128 |
| col607 | 28 | 1.229 → 3.330 ms | 84 → 647 | 2.095 → 4.632 ms | 821 → 1.428 |
| col829 | 6 | 1.448 → 2.412 ms | 216 → 305 | 2.024 → 6.542 ms | 624 → 1.036 |

Fonte: `x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`. Medianas da gaveta arredondadas.

Falta medir na frota, por empresa e competência, quantos colaboradores e dias efetivamente chegam ao simulador, quantos ensaios cada dia exige, quantas testemunhas de horário são consultadas e quantas chegam ao ramo do par. O universo de retenção da folha e o universo das ofertas possuem predicados distintos. `app/folha/fora_da_folha.py:129-168`, `app/colaboradores/services/calendario.py:96-104,191-237`

Minutos de espera são a grandeza relevante nesta entrada. Alteração em minutos de jornada ou dinheiro permanece [nao verificado].

**(3) Cabe em saída que já existe?**

Cabe na alimentação das autoridades existentes, dentro da própria O121. As duas telas já compartilham `contexto_calendario`. A composição dos fechos já possui memo. A grade já aceita carga. `app/colaboradores/services/drawer.py:142`, `app/ponto/services/fechamento.py:2026-2077`, `app/escala/utils.py:1409-1445`

**(4) Depende de juiz em obra?**

Sim. A **DIA-DA-BATIDA-JUIZ-UNICO** está viva, com a causa D em construção, nos três sítios de `fechamento.py:396,1048,1090`. A causa F também alcança `escala/utils.py` e `turnos.py`. `app/docs/BACKLOG.md:1941`, `app/docs/RELATO.md:1056,1187,1193`

O corte de desempenho permanece na fatia já registrada da O121. Qualquer mudança na decisão de pertença das marcas pertence à DIA. A junção precisa respeitar essa dependência, conforme `CLAUDE.md:273-276` e `app/docs/BACKLOG.md:1414`.

**(5) Apetite**

Proponho **duas voltas**, T1 na primeira e T2 na segunda, caso necessária. O teto atende ao rito de `CLAUDE.md:277-283`. A suficiência das duas intervenções na sombra permanece [nao verificado].

## 2. Conferência do x_1 nesta árvore

| Arquivo | Conferência |
|---|---|
| `app/colaboradores/services/calendario.py` | A carga chega a `_marcos_do_dia`, mas o simulador recebe somente as marcas cruas. O memo chega à tarefa e aos vetos de Trabalhou, flip e feriado. Falta na testemunha de horário. Linhas 126, 162-184, 201-237, 432-444, 942. |
| `app/ponto/services/veredito_celula.py` | A primeira grade é reutilizada quando não há flips. O histórico apurável inteiro continua alimentando cada ensaio. Linhas 403-414, 472-489. |
| `app/ponto/services/simular_dia.py` | `grade_dia` transmite `janela_ensaio` e `historico_apuravel`, mas omite `carga`. Linhas 5-9. |
| `app/escala/utils.py` | O construtor aceita carga para vínculos e células. DNA, folgas e overlays continuam com leituras próprias. O ramo de ensaio ainda chama o pareador avulso duas vezes. Linhas 1437-1473, 1566-1625, 2022-2078. |
| `app/ponto/turnos.py` | O carregador histórico continua aceitando `batidas_lidas`, `celulas_lidas`, `escalas_ata` e marcas reapresentadas. Os sítios relevantes do x_1 estão agora em 3154-3247 e 3389-3398. |
| `app/chamados/services/materializacao.py` | A derivação já aceita carga. A testemunha permanece avulsa, inclusive nas composições de fechos. Linhas 522-606, 689-787, 890-955, 1008-1100. |
| `app/chamados/services/validacao.py` | `entrega_que_barra_a_validacao` continua sem receber memo. Linhas 214-229. |
| `app/ponto/services/fechamento.py` | A composição preserva fontes, tranca, guarda e F6 em chaves próprias, por competência. Linhas 2026-2077. |

### O que o último corte já resolveu

A contagem de **três grades no caso simples sem flip deixou de valer**. O ensaio inicial serve de base para o preenchimento. O selo registra 60 consultas para um dia pendente e 100 para três, com dois ensaios por dia. `app/ponto/services/veredito_celula.py:472-485`, `app/core/tests/test_selo_performance.py:283-288`

A distribuição atual é:

- Dia perfeito ou recusa inicial da grade: uma grade.
- Sem flips, com preenchimento ensaiado: duas grades.
- Com flips: até cinco grades, porque os candidatos precisam ser julgados novamente.

`app/ponto/services/veredito_celula.py:411-418,472-489`

O caso com flip e eco de flush possui prova específica para impedir o reaproveitamento indevido da primeira grade. `app/ponto/tests/test_resolver_f1a.py:865-942`

## 3. Menor corte que basta

### T1 — Alimentação do simulador

Consultas explícitas de **uma montagem completa** da grade, antes de alimentar.

| Fonte | Consultas por grade | Onde |
|---|---:|---|
| Vínculos com tipo de escala | 1 | `app/escala/utils.py:1440` |
| Células da janela | 1 | `app/escala/utils.py:1441` |
| Marcos do DNA | 1 | `app/escala/utils.py:1566` |
| Pausas do DNA | 1 | `app/escala/utils.py:1567` |
| Foto mensal das folgas | 1, havendo vínculos | `app/escala/utils.py:1586` |
| Células históricas, primeiro pareamento | 1 | `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, primeiro pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |
| Folgas lançadas da pessoa | 1 | `app/escala/utils.py:1247-1248` |
| Cobertura de ausência | 1 | `app/escala/utils.py:1305` |
| Catálogo de ausência | 0-1 | `app/escala/utils.py:1308` |
| Justificativas | 1 | `app/escala/utils.py:1323-1325` |
| Células históricas, segundo pareamento | 1 | `app/escala/utils.py:2078`, `app/ponto/turnos.py:3205-3215` |
| Vínculos históricos, segundo pareamento | 1-2 | `app/ponto/turnos.py:3228-3231`, `app/escala/alimentacao.py:145-158` |

São **12 a 15 consultas por grade** nesse percurso, havendo contexto histórico nos dois pareamentos. Existem ainda uma leitura condicional para a reserva intermitente e uma possível leitura da lavra CXR. `app/escala/utils.py:1615-1622,1028-1053`, `app/ponto/services/cxr_na_lista.py:152-175`

O ensaio sem flips que chega ao preenchimento percorre essa carga duas vezes, podendo alcançar 24 a 30 consultas. O candidato com cinco grades pode alcançar 60 a 75, nas mesmas condições. A carga inicial da abertura tem custo próprio e deve ser descontada da economia. `app/ponto/services/veredito_celula.py:472-485`

### T2 — Memo dos fechos na testemunha

Contagem das chamadas à composição, quando o caminho chega ao fim.

| Trecho | Hora simples | Par |
|---|---:|---:|
| Guarda inicial da pergunta | 1 | 1 |
| Fechos antes do exame das marcas | 1 | 1 |
| Fechos da irmã, incluindo K6 das duas perguntas | 0 | 3 |
| Composição final | 1 | 4 |
| **Total** | **3** | **9** |

`app/chamados/services/materializacao.py:890-955,1017-1083`, `app/chamados/services/validacao.py:214-229`

Cada composição sem memo pode pagar, por competência:

- Uma consulta aos registros de `ExportacaoDominio`, mais outra se houver registros para anotar a vigência. `app/folha/export.py:696-709`, `app/folha/models.py:203-222`
- Uma consulta ao holerite da pessoa, mediante publicação do lote. `app/folha/export.py:734-739`
- Uma consulta a `PeriodoFechado` quando o ato alcança TXT. `app/ponto/services/fechamento.py:1846-1853,2050-2056`
- Consulta adicional da guarda quando a competência pertence à `GUARDA_COMPETENCIA`. Nesse ramo, a composição de marcos consulta mensal, exportação, tranca e holerite. `app/ponto/services/fechamento.py:1890-1917,1934-1947`
- F6, quando exigida e sem TXT naquela competência: consulta à empresa pelo PK e ao fechamento mensal. `app/ponto/janelas.py:49-60,87-105`

Exemplo de uma competência aberta, sem registros de exportação, percorrendo todos os degraus: **8 consultas de fechos na hora simples e 22 no par**. Com o memo compartilhado, as fontes já lidas deixam de repetir, permanecendo apenas as chaves inéditas. `app/ponto/services/fechamento.py:2040-2077`

### T3 — Cargas das perguntas

Há custo real adicional neste caminho:

- Grade da célula na derivação do tipo, outra quando a resposta exige conferir o relógio padrão. `app/chamados/services/materializacao.py:522-606,721-739`
- Vínculo e DNA na derivação overnight. `app/chamados/juizes.py:308-344`, `app/escala/servico_jornada.py:15-91`
- Uma ou duas consultas de existência de marca, duas de vizinhança e uma condicional de célula. `app/chamados/services/materializacao.py:96-130,435-486,1091-1100`
- No par, consulta das irmãs e prefetch das decisões, nova derivação, consulta de existência e quatro consultas de vizinhança. A colisão acrescenta leitura de marcas e pode consultar geometria e escala. `app/chamados/services/materializacao.py:154-176,198-270`, `app/ponto/registro_batida.py:54-79,124-154`
- C6 avulso na primeira leitura das perguntas, embora a tarefa já disponha de carga própria. `app/colaboradores/services/calendario.py:688-702`, `app/chamados/services/tarefa_do_dia.py:690-699`

### Escolha

**T1 é o primeiro corte proposto**, pela multiplicação das consultas por montagem de grade. T2 fica como segundo corte, conforme a própria ordem registrada no backlog. `app/docs/BACKLOG.md:1414`

A atribuição exata das consultas excedentes aos três caminhos permanece [nao verificado]. O x_2 fornece totais por abertura, sem quantidade de ensaios, perguntas ou chamadas de fechos. Inclusive, um par de horário pode custar mais em fechos do que um ensaio simples custa em alimentação.

| Pessoa | Excesso no calendário | Excesso na gaveta |
|---|---:|---:|
| col926 | 896 | 685 |
| col607 | 563 | 607 |
| col829 | 89 | 412 |

`x_2_tempo_medido.txt:10-13,40-41,55-58,85-86`

É necessário medir T1 isoladamente. Se atingir o PRONTO, encerra-se o pedaço. Se faltar, entra T2. T3 fica fora deste contrato. A suficiência de T1 ou T1+T2 permanece [nao verificado].

## 4. Semântica das alimentações

| Alimentação | Contrato que deve ser preservado |
|---|---|
| `batidas`, `historico_apuravel` | Histórico completo da pessoa. O lote cru é filtrado pelo juiz de apuração. A janela substituída pelo candidato é de **instantes**, com início inclusivo e fim exclusivo `[D 00:00, D+2 00:00)`. `app/ponto/services/veredito_celula.py:399-409`, `app/ponto/turnos.py:2997-3028`, `app/escala/utils.py:1459-1473` |
| `agora`, `ate` | A apresentação usa o corte inclusivo `timestamp <= agora`. Trabalhou usa o histórico inteiro, inclusive marcas posteriores ao corte da apresentação. `app/colaboradores/services/calendario.py:432-444`, `app/ponto/turnos.py:1864-1886` |
| Células e DNA | `celulas_de` e os auxiliares de DNA usam `(colaborador_id, data)`; o pareador recebe células por `data`. A data é a do turno/célula. Os limites das datas são inclusivos. Chave ausente significa inexistência de célula dentro de uma janela comprovadamente carregada. `app/ponto/turnos.py:1848-1886,3351-3355`, `app/escala/utils.py:28-51,85-108` |
| `celulas_lidas` | Usar a chave completa do envelope histórico, incluindo seu pad. Cada candidato pode ampliar o envelope. As células e atas da montagem substituem apenas as da janela fornecida. `app/ponto/turnos.py:3194-3238` |
| `escalas_ata`, vínculos | Preservar o universo de candidatos do carregador avulso, inclusive geradoras admitidas, vigência e ordenação. A lista de geradoras da carga e a lista de vínculos próprios são interfaces distintas. `app/escala/alimentacao.py:145-158,240-299`, `app/ponto/turnos.py:3324-3364` |
| Folgas da foto | `{vinculo_id: datas}`, com meses inteiros. A existência da foto no mês interfere na decisão da fase. A foto do vínculo ativo disponível na tela pode ser insuficiente para o ensaio. `app/escala/alimentacao.py:83-104`, `app/colaboradores/services/calendario.py:729-747` |
| Folgas lançadas | `{data: [FolgaDia]}`, todas da pessoa, ordenadas por PK, janela inclusiva. A folga manual pertence à pessoa e a de calendário ao vínculo. Preservar a eleição existente. `app/ponto/precedencia.py:226-262`, `app/escala/utils.py:1244-1254` |
| Cobertura de ausência | Mapa por dia, para `folha`, somente aprovada, com desempate por `(data, pk)` mais recente. A cobertura de cobrança inclui pendentes e tem outra finalidade. `app/ponto/turnos.py:2604-2614,2872-2924`, `app/colaboradores/services/calendario.py:718,761-765` |
| Catálogo e justificativas | Catálogo `vigente(fresco=True)` quando houver cobertura. Justificativas aprovadas por `data_turno`, limites inclusivos. `app/escala/utils.py:1305-1325`, `app/ponto/catalogo/ausencias.py:240-280` |
| `memo_fechos` | Fontes e F6 por empresa, pessoa, mês e ano. Tranca e guarda por empresa e competência. O turno declarado e o dia civil local do instante plantado podem pertencer a competências diferentes. Reexecutar a composição completa em cada oferta. `app/ponto/services/fechamento.py:1950-2001,2026-2077`, `app/chamados/services/materializacao.py:890-955` |

### Incompatibilidades que o RED precisa alcançar

- O caminho existente `turnos_para_grade` usa `self.fim` e o corte da carga. O simulador deve conservar seu próprio dia de referência, suas marcas substituídas e o histórico integral. `app/ponto/turnos.py:3389-3398`, `app/escala/utils.py:1606-1611`
- A reserva intermitente pode pedir células anteriores ao pad da tela. `app/escala/utils.py:1615-1622`
- A cobertura vazia da tela pode resultar de uma falha engolida. Somente um mapa obtido com sucesso pode alimentar o simulador. `app/colaboradores/services/calendario.py:759-768`
- O primeiro e o segundo pareamento usam atas distintas. O segundo recebe a ata da própria montagem, após os overlays. `app/escala/utils.py:2022-2078`
- O pareamento modifica atributos em memória, inclusive `_eco_flush`. O ensaio seguinte precisa conservar seu julgamento próprio. `app/ponto/turnos.py:351-383,1907,1951-1966`, `app/ponto/services/veredito_celula.py:474-477`

### Frescor dentro do pedido

A carga de leitura morre na abertura da tela. O POST de horário relê a empresa e as guardas sob trava. O POST de Trabalhou faz sua própria simulação. `app/ponto/services/veredito_celula.py:274-304,514-548`

Mesmo depois da trava há mudanças possíveis dentro do ato:

- Flip ou plantio escreve marcas, seguido de nova composição das competências atingidas. `app/ponto/services/veredito_celula.py:572-617`
- A validação carimba a pergunta, chama o recálculo, materializa e consulta de novo a entrega. `app/chamados/services/validacao.py:854-890`
- O lote resolve um dia por vez e pode escrever antes de consultar o seguinte. `app/ponto/views.py:3630-3643`
- C20 já documenta que uma resposta negativa sobre toque humano pode envelhecer no próprio pedido. `app/chamados/juizes.py:1382-1414`

O contrato limita o compartilhamento à leitura. As releituras dos escritores continuam respondendo aos fatos encontrados durante o ato.

## 5. CONTRATO — O121-GERAR-TXT-F2, primeiro pedaço

decisoes:

- **D1.** Alimentar o simulador com a carga da abertura, propagada por `simular_trabalhou` e `grade_dia`, até a grade. `app/colaboradores/services/calendario.py:209-211`, `app/ponto/services/simular_dia.py:5-9`
- **D2.** Compartilhar as fontes invariantes entre os ensaios, conservando integralmente os candidatos, as duas atas e os dois pareamentos de cada montagem. `app/escala/utils.py:1459-1473,1625,2048-2078`
- **D3.** Se T1 for insuficiente, propagar o memo existente por `_opcoes_resolver_f1a`, `estado_aplicacao_pergunta`, `_estado_pelo_derivador`, `entrega_que_barra_a_validacao`, `_k6_que_barra` e `_competencia_que_barra`. `app/chamados/services/materializacao.py:890-1083`, `app/chamados/services/validacao.py:214-229`
- **D4.** Preservar composição, precedências, razões de recusa, universo das marcas e ofertas integrais. `app/ponto/services/fechamento.py:2026-2077`, `app/docs/LEIS.md:60,75-77`
- **D5.** T2 reutiliza `motivo_que_barra_ato_humano` como está. A causa D da DIA está construindo em `fechamento.py`. `app/docs/RELATO.md:1193`
- **D6.** Encerrar assim que o teto de desempenho e as provas de igualdade forem satisfeitos. Apetite máximo proposto de duas voltas. `CLAUDE.md:277-283`

leitores:

- Calendário do perfil e gaveta. `app/colaboradores/views.py:2131-2146,3155-3163`
- Oferta de Trabalhou, flip e C19 na leitura comum. `app/colaboradores/services/calendario.py:107-237`
- Grade viva, cartório e espelho, consumidores do construtor compartilhado. `app/escala/utils.py:2274-2282`, `app/ponto/services/cartorio.py:1397`, `app/ponto/services/espelho.py:512`
- Flip automático e simulação do escritor. `app/ponto/services/flip_auto.py:312-313`, `app/ponto/services/veredito_celula.py:547`
- Testemunhas do fio, explicador e porta de validação. `app/chamados/services/fio.py:463`, `app/chamados/services/explicador.py:129`, `app/chamados/services/validacao.py:817-823`

escritores:

- `veredito_celula` e `resolver_horario` pelas portas existentes. `app/ponto/views.py:3600-3643`
- `flip_tipo` e `registrar_batida`. `app/ponto/services/veredito_celula.py:572-605`
- `validar_pergunta` e materialização, com reconferência sob trava. `app/chamados/services/validacao.py:763-890`, `app/chamados/services/materializacao.py:2412-2434`
- Lavra da célula e recálculo por evento. `app/ponto/services/veredito_celula.py:653-672`

perguntas de lei: 0

leis lidas: LEI-AKITA 1-13 (`CLAUDE.md:8-60`), L-002 (`app/docs/LEIS.md:60`), L-007 (`app/docs/LEIS.md:65`), L-024 (`app/docs/LEIS.md:75`), L-025 (`app/docs/LEIS.md:76`), L-026 (`app/docs/LEIS.md:77`), L-085 (`app/docs/LEIS.md:119`), L-095 (`app/docs/LEIS.md:115`), L-110 (`app/docs/LEIS.md:138`), L-111 (`app/docs/LEIS.md:139`), L-113 (`app/docs/LEIS.md:160-161`), GERAR-TXT-NAO-FECHA-2112-1140 (`app/docs/CORTES.md:964-970`).

DECIDIDO PELA LEI L-002/L-024/L-025: alimentação das autoridades existentes, preservados universo, geometria e resultado | contestavel. `CLAUDE.md:199-207`

### ARQUIVOS

**T1**

- `app/colaboradores/services/calendario.py`
- `app/ponto/services/veredito_celula.py`
- `app/ponto/services/simular_dia.py`
- `app/escala/utils.py`
- `app/ponto/turnos.py`

**T2, se necessário**

- `app/colaboradores/services/calendario.py`
- `app/chamados/services/materializacao.py`
- `app/chamados/services/validacao.py`

**Selos existentes a estender**

- `app/core/tests/test_selo_performance.py`
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py`
- `app/ponto/tests/test_resolver_f1a.py`
- `app/ponto/tests/test_veredito_view.py`
- `app/ponto/tests/test_resolver_f1a_grade.py`
- `app/colaboradores/tests/test_drawer_caracterizacao.py`

Lista proposta a partir dos caminhos de produção e provas localizados acima. Resultado de execução [nao verificado].

### RED — Caso e resposta da regra

Para **1, 5 e 31 dias efetivamente candidatos**, usar a mesma pessoa, cadastro, histórico e relógio, variando os dias alcançados. Capturar consultas pela ferramenta de teste existente e comparar o contexto integral das duas telas. [nao verificado]

| Caso | Resposta exigida |
|---|---|
| Dia incompleto, sem flip | Mesmo preenchimento e mesma oferta, com duas grades e menos consultas. |
| Dia perfeito | Nenhum plantio, uma grade. |
| Flip que altera eco de flush | Mesmo candidato vencedor ou mesma recusa, com rejulgamento do candidato vazio. |
| Noturno na virada | Mesmo dia do turno e instante de plantio. Os fechos das du

[truncado em 20000 de 25147 caracteres]

## 22/12 20:10 · sessao 2a7d7f96b3e8 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED, mutantes e suite, seguido de opus final | onde: app/core/views_gestao_campo.py:9

## Entrega

- Endereço e quadro consultam a mesma condição de acesso. Recusa por HTTP 404 e resposta autorizada com `no-store`. `app/core/views_gestao_campo.py:9`, `app/chamados/views.py:681`.
- Quadro SUPERVISÃO conforme o padrão visual do painel. `app/templates/chamados/partials/_quadro_supervisao.html:1`.
- O exemplo contém **8 postos, 150 pessoas e 14 pessoas com problema**, calculados pela função real do exemplo. `app/core/gestao_campo_exemplo.py:31`.
- Migration reversível e sem semeadura de setores. `app/colaboradores/migrations/0058_acao_gestao_campo.py:5`.
- Comparação byte a byte do template anterior após retirar a inserção confirmou sua igualdade. Inclusores preservados nas linhas 127 e 144. `app/templates/chamados/meu_atendimento.html:50`.

AST e compilação dos seis arquivos Python conferidos. Os nove arquivos alterados pertencem à lista autorizada.

A tentativa de renderização isolada encontrou `ModuleNotFoundError: django.conf`. RED, execução dos mutantes, suite, ergonomia em 360 px e smoke do col677 permanecem [nao verificado]. [nao verificado]

**except/fallback novos no diff: 0, esperado 0**

LEI-AKITA: origem=app/core/views_gestao_campo.py:9, testemunha=app/core/utils.py:45 + app/colaboradores/mixins.py:322, RED=app/core/tests/test_gestao_campo.py:73, quem-mais-le=app/chamados/views.py:681, juizes novos=0, padrao=Single Source of Truth / Aggregate Root

## RED-CERTO

Classificação esperada na base, por leitura do código. Execução [nao verificado].

| Casos | Esperado na base | Teste | [nao verificado]
|---|---|---|
| App autorizado em Android e iOS, cookie após novo login, superusuário no app | RED, endereço ausente | `app/core/tests/test_gestao_campo.py:73,81,114` |
| Recusas por plataforma, permissão, anonimato e `?app=1` | Controle, 404 | `app/core/tests/test_gestao_campo.py:73,93,98,102,107,114` |
| Quadro presente para autorizado | RED, quadro ausente | `app/core/tests/test_gestao_campo.py:118` |
| Quadro ausente nas duas cascas sem autorização | Controle | `app/core/tests/test_gestao_campo.py:127` |
| Universo, somas, ordem e HTML | RED, funcionalidade ausente | `app/core/tests/test_gestao_campo.py:141,178,193,218` |
| Permission criada pela migration | RED, Permission ausente | `app/core/tests/test_gestao_campo.py:233` |

O teste da migration exercita sua criação com setores existentes, incluindo TI, para alcançar efetivamente M7. `app/core/tests/test_gestao_campo.py:240`.

## Mutantes

Patches independentes sobre a árvore construída, gerados com três linhas de contexto. Resultado dos testes contra os mutantes [nao verificado]. [nao verificado]

### M1 — Retirar carimbo

Teste que deve matar: navegador com permissão recebe 404, `app/core/tests/test_gestao_campo.py:93`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,10 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M2 — Retirar permissão

Teste que deve matar: app sem permissão recebe 404, `app/core/tests/test_gestao_campo.py:73`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -1,13 +1,12 @@
 from django.http import Http404
 from django.shortcuts import render
 
-from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
 from core.utils import carimbo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return carimbo_app(request) is not None
 
 
 def gestao_campo(request):
```

### M3 — Usar modo_app

Teste que deve matar: navegador autorizado com `?app=1` recebe 404, `app/core/tests/test_gestao_campo.py:98`.

```diff
--- a/app/core/views_gestao_campo.py
+++ b/app/core/views_gestao_campo.py
@@ -3,11 +3,11 @@
 
 from colaboradores.mixins import tem_acao
 from core.gestao_campo_exemplo import PESSOAS, resumir_pessoas
-from core.utils import carimbo_app
+from core.utils import modo_app
 
 
 def gestao_campo_liberada(request):
-    return carimbo_app(request) is not None and tem_acao(request.user, 'gestao_campo')
+    return modo_app(request) and tem_acao(request.user, 'gestao_campo')
 
 
 def gestao_campo(request):
```

### M4 — Quadro incondicional

Teste que deve matar: quadro ausente sem as duas condições, `app/core/tests/test_gestao_campo.py:127`.

```diff
--- a/app/templates/chamados/meu_atendimento.html
+++ b/app/templates/chamados/meu_atendimento.html
@@ -47,7 +47,7 @@
       Arquivados</button>
     {% if nova_solicitacao_no_app %}<a href="{% url 'chamados:abrir' %}" class="hx-btn hx-btn-primary" style="font-size:12px;padding:6px 14px;">+ Nova solicitação</a>{% endif %}
   </div>
-</div>{% if gestao_campo_liberada %}{% include 'chamados/partials/_quadro_supervisao.html' %}{% endif %}
+</div>{% include 'chamados/partials/_quadro_supervisao.html' %}
 
 {% if messages %}
 {% for message in messages %}
```

### M5 — Cravar total

O mutante conserva o número correto do exemplo original. Os testes com universo alterado devem matá-lo na função e no HTML. `app/core/tests/test_gestao_campo.py:178,218`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -44,7 +44,7 @@
         })
     postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
     return {
-        'total_problemas': sum(posto['problemas'] for posto in postos),
+        'total_problemas': 14,
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
         'postos': postos,
     }
```

### M6 — Inverter ordem

Testes que devem matar: ordem dos postos na lista e no HTML, `app/core/tests/test_gestao_campo.py:173,193`.

```diff
--- a/app/core/gestao_campo_exemplo.py
+++ b/app/core/gestao_campo_exemplo.py
@@ -42,7 +42,7 @@
             'problemas': sum(quebra.values()),
             'quebra': quebra,
         })
-    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']))
+    postos.sort(key=lambda posto: (-posto['problemas'], posto['nome']), reverse=True)
     return {
         'total_problemas': sum(posto['problemas'] for posto in postos),
         'total_pessoas': sum(posto['pessoas'] for posto in postos),
```

### M7 — Semear TI

Teste que deve matar: migration executada com setores existentes e verificação de ausência da permissão em todos os grupos, `app/core/tests/test_gestao_campo.py:233`.

```diff
--- a/app/colaboradores/migrations/0058_acao_gestao_campo.py
+++ b/app/colaboradores/migrations/0058_acao_gestao_campo.py
@@ -5,9 +5,12 @@
 def forward(apps, schema_editor):
     Permission = apps.get_model('auth', 'Permission')
     ContentType = apps.get_model('contenttypes', 'ContentType')
+    Setor = apps.get_model('colaboradores', 'Setor')
     ct, _ = ContentType.objects.get_or_create(app_label='colaboradores', model='setor')
-    Permission.objects.get_or_create(codename='rbac_gestao_campo', content_type=ct,
-                                     defaults={'name': 'Gestao de campo no app'})
+    permissao, _ = Permission.objects.get_or_create(
+        codename='rbac_gestao_campo', content_type=ct, defaults={'name': 'Gestao de campo no app'})
+    for setor in Setor.objects.filter(competencia='ti', group__isnull=False):
+        setor.group.permissions.add(permissao)
 
 
 def backward(apps, schema_editor):
```

**Mão única.** A migration determina o rito de verificação final. `CLAUDE.md:163-178`.

Perguntas de lei = 0.

## 22/12 20:08 · sessao fbb224ad2305 · PREVIEW-REOFERECE-RECUSADA · leitura · origem=Code

RESUMO: achado | proximo: conferir as duas revisoes e rodar a sonda na sombra | onde: app/chamados/services/validacao.py:1196

```python
import collections
import json
import time

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.test import RequestFactory
from django.utils import timezone
from django_tenants.utils import schema_context

import chamados.services.validacao as V
from chamados.catalogo.recusa import traduzir_recusa
from chamados.models import PerguntaDisputa
from colaboradores.models import Empresa
from core.models import LogAuditoria
from escala.services.leitor_celula import grade_da_celula
from ponto.janelas import janela_atual
from ponto.models import Batida
from ponto.services.dia_pago import por_dia_da_grade


TETO = 200
COMPETENCIAS = ('11/2026', '12/2026', '01/2027')
MOTIVOS = ('competencia_entregue', 'data_em_disputa', 'paridade', 'outro')


class Desfaz(Exception):
    pass


def contagens():
    return (
        PerguntaDisputa.objects.filter(validada_em__isnull=False).count(),
        Batida.objects.count(),
        LogAuditoria.objects.count(),
    )


def competencia(dia, empresa):
    if dia is None:
        return 'FORA_SEM_DATA'
    fim = janela_atual(dia, empresa)[1]
    comp = fim.strftime('%m/%Y')
    return comp if comp in COMPETENCIAS else 'FORA_' + comp


# Captura do retorno da porta real.
VISTO = {}
_val = V.validar_pergunta


def espia(pid, *a, **k):
    r = _val(pid, *a, **k)
    VISTO[int(pid)] = r
    return r


def motivo_recusa(ref, texto_lote):
    r = VISTO.get(ref, {})
    estado = r.get('estado', 'nao_chamou')
    erros = r.get('erros') or []
    texto = erros[0] if erros else (r.get('msg') or texto_lote)
    codigo, _, _ = traduzir_recusa(texto)

    if estado == 'bloqueada_competencia_entregue':
        motivo = 'competencia_entregue'
    elif codigo == 'DATA_EM_DISPUTA':
        motivo = 'data_em_disputa'
    elif codigo in ('PARIDADE', 'PARIDADE_METADES') or estado in (
        'bloqueada_paridade', 'recusada_paridade'
    ):
        motivo = 'paridade'
    else:
        motivo = 'outro'

    return motivo, estado, codigo, texto


# Ganchos do x_1, executados sob a transacao descartavel.
BASE = [None]
SOLTANDO = [False]
FALHAS = collections.Counter()
_sai = transaction.Atomic.__exit__


def solta():
    if SOLTANDO[0]:
        return
    SOLTANDO[0] = True
    try:
        while connection.run_on_commit and not connection.needs_rollback:
            fila, connection.run_on_commit = connection.run_on_commit, []
            for _sids, fn, robust in fila:
                try:
                    with transaction.atomic():
                        fn()
                except Exception as exc:
                    if not robust:
                        raise
                    nome = getattr(fn, '__qualname__', type(fn).__name__)
                    chave = (type(exc).__name__, nome)
                    FALHAS[chave] += 1
                    print('GANCHO_FALHA', *chave, 'robust=True', flush=True)
    finally:
        SOLTANDO[0] = False


def sai(self, et, ev, tb):
    r = _sai(self, et, ev, tb)
    if (
        et is None
        and BASE[0] is not None
        and connection.in_atomic_block
        and len(connection.atomic_blocks) == BASE[0]
    ):
        solta()
    return r


def minutos_do_dia(colab, dia):
    if dia is None:
        return None, 'sem_data_evento'

    grade = grade_da_celula(colab, dia, dia)
    linhas = [d for d in grade['dias'] if d['data'] == dia]
    if not linhas:
        return None, 'grade_sem_linha'

    assert len(linhas) == 1, (colab.pk, dia)

    abono, previsto, realizado = por_dia_da_grade(grade)

    if dia not in abono and dia not in previsto and dia not in realizado:
        return None, linhas[0]['tipo_dia']

    return (
        (previsto.get(dia, 0), realizado.get(dia, 0)),
        None,
    )


def imprime(tag, comp, empresa, motivo, numeros):
    pessoas, respostas, dias, previsto, realizado, falta = numeros
    print(
        f'{tag} {comp}|{empresa}|{motivo}|'
        f'{pessoas}|{respostas}|{dias}|'
        f'{previsto:.2f}|{realizado:.2f}|{falta:.2f}'
    )


def medida(tag, comp, empresa, motivo, refs, info, minutos):
    pares = {(info[ref][2], info[ref][3]) for ref in refs}
    pessoas = {cid for cid, _dia in pares}
    previsto = realizado = 0
    sem_medida = collections.Counter()

    for par in pares:
        valor, causa = minutos[par]
        if valor is None:
            sem_medida[causa] += 1
        else:
            previsto += valor[0]
            realizado += valor[1]

    numeros = (
        len(pessoas), len(refs), len(pares),
        previsto, realizado, previsto - realizado,
    )

    imprime(tag, comp, empresa, motivo, numeros)

    for causa, n in sorted(sem_medida.items()):
        print(f'SEM_MEDIDA {comp}|{empresa}|{motivo}|{causa}|{n}')

    assert len(pares) == sum(sem_medida.values()) + sum(
        minutos[par][0] is not None for par in pares
    )
    return numeros


def relatorio(refs, info, rec, nao, pend, colabs, empresas):
    motivos = {}
    minutos = {}

    for ref in sorted(rec):
        comp, emp, cid, dia = info[ref]
        motivo, estado, codigo, texto = motivo_recusa(ref, rec[ref])
        motivos[ref] = motivo

        print(f'DET {ref}|{cid}|{dia}|{comp}|{motivo}')

        if motivo == 'outro':
            print('OUTRO', ref, estado, codigo,
                  json.dumps(texto, ensure_ascii=False))

        par = (cid, dia)
        if par not in minutos:
            minutos[par] = minutos_do_dia(colabs[cid], dia)

    print('MEDIDA comp|empresa|motivo|pessoas|respostas|dias|'
          'previsto_min|realizado_min|falta_min')
    print('TOTAL_OFERTA comp|empresa|oferecidas|validadas|'
          'recusadas|validadas_sem_gravar|reoferecidas')
    print('SEM_MEDIDA comp|empresa|motivo|causa|dias')

    por_escopo = collections.defaultdict(set)

    for ref in refs:
        comp, emp, _cid, _dia = info[ref]
        for chave in (
            (comp, emp), (comp, 'TODAS'),
            ('TODAS', emp), ('TODAS', 'TODAS'),
        ):
            por_escopo[chave].add(ref)

    extras = sorted({info[ref][0] for ref in refs} - set(COMPETENCIAS))

    for comp in (*COMPETENCIAS, *extras, 'TODAS'):
        for emp in (*sorted(empresas), 'TODAS'):
            oferecidas = por_escopo[(comp, emp)]
            recusadas = oferecidas & rec.keys()
            subtotais = []

            for motivo in MOTIVOS:
                grupo = {ref for ref in recusadas if motivos[ref] == motivo}
                subtotais.append(medida(
                    'MEDIDA', comp, emp, motivo, grupo, info, minutos
                ))

            total = medida(
                'TOTAL', comp, emp, 'TODOS', recusadas, info, minutos
            )

            soma = tuple(sum(v) for v in zip(*subtotais))
            sobreposicao = tuple(a - b for a, b in zip(soma, total))

            assert soma[1] == total[1]

            imprime('TOTAL_SOMA_MOTIVOS', comp, emp, 'TODOS', soma)
            imprime('TOTAL_SOBREPOSICAO', comp, emp, 'TODOS', sobreposicao)

            print(
                f'TOTAL_OFERTA {comp}|{emp}|{len(oferecidas)}|'
                f'{len(oferecidas - recusadas)}|{len(recusadas)}|'
                f'{len(oferecidas & nao.keys())}|{len(recusadas & pend)}'
            )


with schema_context('juliani'):
    with connection.cursor() as k:
        k.execute('select current_database()')
        assert k.fetchone()[0] == 'sombra', 'NAO_E_SOMBRA'

    assert not connection.in_atomic_block
    assert not connection.run_on_commit

    agora, antes = timezone.now(), contagens()
    print('AGORA', agora.isoformat())
    print('CONTAGENS_ANTES', antes)

    ult = LogAuditoria.objects.filter(
        acao='validou_lote_tela'
    ).order_by('-pk').first()

    autor = getattr(ult, 'usuario', None)
    autor = autor or get_user_model().objects.filter(
        is_superuser=True, is_active=True
    ).order_by('pk').first()
    assert autor is not None

    transaction.Atomic.__exit__ = sai
    V.validar_pergunta = espia

    fora_ = transaction.atomic()
    fora_._from_testcase = True

    try:
        with fora_:
            t0 = time.monotonic()
            f = V.fila_validar_classificada(agora=agora)
            itens = f['por_classe'][V.LOTE_A]
            refs = [x['ref'] for x in itens]

            assert len(refs) == len(set(refs))

            print('FILA total', f['total'], 'contagem', f['contagem'],
                  'classe_A', len(refs),
                  'segundos', round(time.monotonic() - t0, 1), flush=True)

            empresas = Empresa.objects.in_bulk()
            colabs = {}
            info = {}

            for x in itens:
                p = x['pergunta']
                c = p.disputa.colaborador
                colabs[c.pk] = c
                comp = competencia(p.data_evento, empresas[c.empresa_id])
                info[x['ref']] = (comp, c.empresa_id, c.pk, p.data_evento)

            BASE[0] = len(connection.atomic_blocks)
            rec, nao, ok = {}, {}, 0

            for i in range(0, len(refs), TETO):
                t0 = time.monotonic()
                leva = refs[i:i + TETO]
                rq = RequestFactory().post('/chamados/lote/', {'refs': leva})
                rq.user = autor

                r = V.validar_lote_classe_a(rq, [str(x) for x in leva])
                solta()

                assert not r['erros'], r['erros']
                assert r['validadas'] + len(r['recusados']) == len(leva)

                ok += r['validadas']
                rec.update({x['ref']: x['motivo'] for x in r['recusados']})
                nao.update({x['ref']: x['motivo'] for x in r['nao_gravados']})

                print('LEVA', i // TETO + 1,
                      'pedidas', len(leva),
                      'validadas', r['validadas'],
                      'recusadas', len(r['recusados']),
                      'validadas_sem_gravar', len(r['nao_gravados']),
                      'segundos', round(time.monotonic() - t0, 1), flush=True)

            assert ok + len(rec) == len(refs)
            assert set(rec) <= set(refs)
            assert set(nao) <= set(refs) - set(rec)

            print('SOMA pedidas', len(refs), 'validadas', ok,
                  'recusadas', len(rec), 'confere', True)

            t0 = time.monotonic()
            pend = {
                x['ref']
                for x in V.fila_validar_classificada(agora=agora)['por_classe'][V.LOTE_A]
            }

            print('REOFERECE', len(set(rec) & pend), 'de', len(rec),
                  'classe_A_agora', len(pend),
                  'segundos', round(time.monotonic() - t0, 1))

            relatorio(refs, info, rec, nao, pend, colabs, empresas)

            print('GANCHOS com falha', sum(FALHAS.values()),
                  dict(sorted(FALHAS.items())))

            raise Desfaz

    except Desfaz:
        pass
    finally:
        BASE[0] = None
        transaction.Atomic.__exit__ = _sai
        V.validar_pergunta = _val

        depois = contagens()
        igual = depois == antes
        print('CONTAGENS_DEPOIS', depois)
        print('DESFEITO igual', igual, antes, depois)

    assert igual
    print('FIM_OK')
```

### Funções reais utilizadas

| Função | Fonte |
|---|---|
| `fila_validar_classificada`, `LOTE_A` | app/chamados/services/validacao.py:1442, 1292 |
| `validar_lote_classe_a` | app/chamados/services/validacao.py:1196 |
| `validar_pergunta` | app/chamados/services/validacao.py:708 |
| `traduzir_recusa` | app/chamados/catalogo/recusa.py:96 |
| `janela_atual` | app/ponto/janelas.py:72 |
| `grade_da_celula` | app/escala/services/leitor_celula.py:494 |
| `por_dia_da_grade` | app/ponto/services/dia_pago.py:399 |

**Minutos:** exposição do dia depois do clique, medida pela mesma derivação de previsto e realizado que alimenta a prontidão da folha. Trata-se de realizado limitado ao previsto por dia. A quantidade de minutos que a cura devolveria permanece [nao verificado]. (app/folha/export.py:329, 1270; app/ponto/services/dia_pago.py:399)

**Fechamento das somas:** cada grupo deduplica `(colaborador, data_evento)`. `TOTAL` deduplica também entre motivos. `TOTAL_SOBREPOSICAO` explica a diferença entre a soma dos grupos e o total distinto. (script acima, funções `medida` e `relatorio`)

**Motivos:** `COMPETENCIA_APROVADA` fica em `outro`, preservando o texto, pois a tradução também abrange competência aprovada. A entrega K6 tem estado específico. (app/chamados/catalogo/recusa.py:50; app/chamados/services/materializacao.py:798)

### Conferência das revisões

**Pendente.** Os dois comandos `git show`, para `b678e125c` e `main`, falharam por ausência do repositório Git. O wrapper entrega uma cópia por `git archive`. (bin/codex_pergunta.sh:34)

Na cópia, todos os nomes acima e as classes importadas existem. A compatibilidade dos imports com ambas as revisões e quais funções mudaram ficam [nao verificado]. As classes estão em app/chamados/models.py:3005, app/colaboradores/models.py:40, app/core/models.py:285 e app/ponto/models.py:12.

A cópia contém a guarda individual `ato_humano` da competência. O lote chama a validação comum pela ação do admin. (app/ponto/services/fechamento.py:2026; app/chamados/services/acoes_disputa.py:26; app/chamados/services/validacao.py:1258)

### Tempo

Podem sair as três passagens de `fora_da_folha`, as comparações de entrada na folha, as consultas de trilha histórica e o `DEPOIS_JULGADO`. A medida utiliza diretamente a grade dos dias recusados, uma consulta por par distinto. (x_1, anexo fornecido; app/folha/export.py:329)

Permanecem as duas prévias, as levas reais de 200 e os ganchos. O tempo economizado é [nao verificado].

### Limites

- O tratamento dos ganchos deixa subir as exceções não robustas. A equivalência integral com o Django 5.2.14 fica [nao verificado]. (app/requirements.txt:13)
- Existe callback do cartório que exige estar fora de `atomic`. A simulação transacional do x_1 pode deixar esse callback sem executar seu julgamento. (app/ponto/services/cartorio.py:2462)
- O aval consta no CORTES e é compatível com a medição pela autoridade real exigida no CLAUDE. (app/docs/CORTES.md:1289; CLAUDE.md:28)
- Execução da sonda, números das duas rodadas e igualdade do estado integral do banco [nao verificado]. `DESFEITO` confere as três contagens herdadas do x_1.

O conteúdo de `r.md` está integralmente nesta resposta. A regra de somente leitura foi respeitada.

## 22/12 20:05 · sessao cf9c75fd5c1a · PREVIEW-REOFERECE-RECUSADA · verificador · origem=Code

RESUMO: verde | proximo: medir antes e depois da O121 na sombra, com reversao integral | onde: app/docs/CORTES.md:1289

### 1. ENTRADA-DE-OBRA, FOLHA-ESTRATIFICA e LACO-MEDE-IMPACTO

**Cumpre como autorização para medir.** A decisão sobre a construção continua pendente, conforme o literal «nem (a) nem (b) ainda, primeiro a medida». `app/docs/CORTES.md:1289`

A medida exigida pela lei é mais completa que o PRONTO do aval.

| Exigência literal da lei | Situação no aval |
|---|---|
| «Colabs e dias medidos pela funcao real, e minutos por comp.» `CLAUDE.md:263` | Pede pessoas, respostas e minutos. Falta contar dias distintos. |
| «afetados pelo rotulo do juiz real» `CLAUDE.md:265` | Pede agrupamento por motivo. |
| «filtro so com atributo de causa (nunca id de colab)» `CLAUDE.md:265-266` | Não explicitado. |
| «filtro testado no universo inteiro da comp ate falso positivo e falso negativo zerados» `CLAUDE.md:266-267` | Não pedido. |
| «conferido na comp anterior sem ajuste» `CLAUDE.md:268` | Não pedido expressamente. |

O LACO ainda exige considerar o limite de impacto: «Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso». `CLAUDE.md:250-253`

**Fila:** completar essas exigências antes da decisão de abertura. A existência de dinheiro errado já exportado está [nao verificado]. A insuficiência atual da medida não impede realizá-la. `CLAUDE.md:258-269`

### 2. Cortes vivos

Nenhum impedimento à medida foi encontrado nos cortes pertinentes.

- MEDIR-LOTE-CLASSE-A autoriza expressamente «so sombra, com tudo desfeito no fim». `app/docs/CORTES.md:985`
- GERAR-TXT-NAO-FECHA proíbe «cron ou lote passar a escrever em mes antigo». A execução da sonda deve respeitar essa guarda. `app/docs/CORTES.md:972`
- POUSO-REGRAVA determina «em producao, sem usar a sombra» para a regravação específica do seu item (2). O novo aval autoriza expressamente a medida das competências 11, 12 e 01/2027 na sombra. `app/docs/CORTES.md:1264,1289-1291`

### 3. Antes e depois da O121

**Cumpre.** O BACKLOG registra «22/12 19:57 fatia 1/3 no ar a2a2fc9e8». O código anterior consta como «no ar b678e125c». `app/docs/BACKLOG.md:1413`, `app/docs/CORTES.md:1107`

A PARADA 5 autoriza o encaixe técnico: «desenho de encaixe, caminho de codigo». `.claude/skills/paradas-e-avais/SKILL.md:40`

O mecanismo existente suporta a comparação: «`SOMBRA_ARVORE` e a unica coisa que muda -- settings, banco, proxy morto, cpuset de teste, app read-only e a guarda `E_SOMBRA` continuam sendo os mesmos». `bin/sombra.sh:176-178`

A identidade efetiva das duas árvores e do estado inicial dos dados está [nao verificado]. O `--rodar` atualiza a lavra da sombra antes da execução, detalhe relevante para garantir a mesma fotografia nas duas medidas. `bin/sombra.sh:622-626`

### 4. Executar a gravação e desfazer

**Cabe no aval de medida**, mediante reversão integral na sombra. O precedente manda literalmente «Rodar a funcao real validar_lote_classe_a» e «so sombra, com tudo desfeito no fim». `app/docs/CORTES.md:985`

A função é efetivamente escritora: «Valida em MASSA e SO a classe A. Escritor unico das DUAS portas». Seu `atomic` interno tem «Fronteira de rollback: so este item». Portanto, o ensaio necessita da transação exterior desfeita ao final. `app/chamados/services/validacao.py:1196-1202,1245-1248`

A separação de produção está prevista pela guarda que exige `current_database()=="sombra"`. `bin/sombra.sh:67-80`

A execução e a reversão efetivas das próximas duas sondas estão [nao verificado].

### 5. Minutos do dia da resposta

A função adequada para dimensionar a jornada afetada é `minutos_previstos_do_dia(colab, data)`, cujo contrato literal é «Jornada LIQUIDA prevista (minutos) de um colaborador em uma data». `app/escala/utils.py:2427-2430`

O dia vem de `data_do_fato_de`, que devolve «`(data_evento, divergencia: bool, data_turno)`». A competência vem de `janela_atual`, que responde pelo período que contém a data. `app/chamados/services/fio.py:40-54`, `app/ponto/janelas.py:72-75`

**Rótulo honesto:** minutos de jornada prevista dos dias afetados pelas recusas, contando cada pessoa-dia uma vez. `app/escala/utils.py:2427-2430`

Existe também `realizado_do_dia`, autoridade dos minutos realizados. `app/ponto/turnos.py:757-758`

Minutos efetivamente perdidos na folha por causa da recusa estão [nao verificado]. A LEI-AKITA exige «Rotulo diz o que a conta faz». `CLAUDE.md:30`

### 6. Contradições

Nenhuma contradição impeditiva encontrada. Ambos os avais reservam a decisão ao Ronald e mantêm a construção fechada. O anterior diz «sem construtor: eu decido de manha» e o atual «O contrato do censo_1 fica guardado como esta». `app/docs/CORTES.md:985,1292-1293`

A O121 distingue o ato humano individual do lote. `_k6_que_barra` mantém `ato_humano=False` como padrão, e a casca usada pelo lote chama a validação ordinária. As duas medidas podem legitimamente produzir números iguais. `app/chamados/services/materializacao.py:890-915`, `app/chamados/services/acoes_disputa.py:27-31`

**Fila:**

- O aval anterior menciona 551 perguntas. O recorte fornecido registra 600. A causa da diferença está [nao verificado]. `app/docs/CORTES.md:985`, `app/docs/RELATO.md:8` (anexo x_2).
- A referência do censo ao corte anterior em `CORTES.md:977` está deslocada. O literal vive na linha 985. `app/docs/CORTES.md:985`
- O horário de 14:53 indicado na pergunta difere das 15:24 registradas no recorte. O horário efetivo está [nao verificado]. `app/docs/RELATO.md:8` (anexo x_2).

**Veredito verde para a medida**, com a construção subordinada à resposta do Ronald. `app/docs/CORTES.md:1292-1294`

## 22/12 19:53 · sessao ba40d89241d4 · PREVIEW-REOFERECE-RECUSADA · censo · origem=Code

RESUMO: achado | proximo: devolver contrato e medida ao chat para aval de construcao | onde: app/chamados/services/validacao.py:1404

## 1. Autorização

**A construção ainda depende de decisão do Ronald.** O item (5) do aval MEDIR-LOTE-CLASSE-A-2212-0029 diz literalmente:

> Com os numeros, brief pronto da PREVIEW-REOFERECE-RECUSADA, que esta no BACKLOG sem vez, sem construtor: eu decido de manha.

`app/docs/CORTES.md:977`

- A autorização geral da L-008 está subordinada ao escopo literal da L-004. `app/docs/LEIS.md:62,66`
- O corte da O121 autoriza o ato individual do admin e proíbe expressamente ampliar a escrita do lote em competência entregue. `app/docs/CORTES.md:956-966`
- O BACKLOG ainda registra a PREVIEW sem vez. Sua antiga obra-mãe, LOTE-VALIDAR-VIRA-JOB, consta como fechada. `app/docs/BACKLOG.md:2760,2322`

O resultado desta leitura é o contrato para apreciação no chat.

## 2. ENTRADA-DE-OBRA

**LOTE: de 600, passam 549, recusam 51, destrava 17 pessoas da 12.** (`x_1_leitura.md:3`, anexo fornecido).

O aval mencionava 551 perguntas. A causa da diferença de universo é [nao verificado]. `app/docs/CORTES.md:977`

| Pergunta | Resposta |
|---|---|
| **(1) Já faz ou é produção?** | ESTRUTURA. A classificação oferece perguntas cuja recusa já é determinável pelas guardas existentes. A classe A termina sem consultá-las. `app/chamados/services/validacao.py:1361-1404` |
| **(2) Quanto afeta?** | 41 recusas antecipáveis, 12 colaboradores. Entre as 600 respostas, 28 recusas por entrega, 13 por data e 10 por paridade. `x_1_leitura.md:3-4` |
| **(3) Cabe em saída existente?** | Sim. Conferir data, Resolver individual e lista ao DP são as saídas para os casos concretos. A incoerência da oferta exige corrigir o classificador existente. `app/chamados/services/validacao.py:1115-1174`, `app/ponto/services/veredito_celula.py:344`, `app/chamados/services/validacao.py:1404` |
| **(4) Depende de juiz em obra?** | Sim. Consome a guarda de competência cuja composição mudou na O121 e a derivação do slot utilizada pela DIA. Cabe como fatia da O121 após os pousos indicados. `app/chamados/services/materializacao.py:890-915`, `app/chamados/juizes.py:415-429`, `CLAUDE.md:273-276` |
| **(5) Apetite** | Duas voltas, conforme o anexo. Esgotado o teto, reduzir ou encerrar pela saída (3). `x_1_leitura.md:1`, `CLAUDE.md:277-281` |

### Estratificação da medida

| Causa | Perguntas | Colaboradores |
|---|---:|---:|
| Competência entregue | 28 | 8 |
| Data em disputa | 13 | 5 |
| União das duas guardas | 41 | 12 |
| Paridade | 10 | 9 |

Fonte das quatro linhas: `x_1_leitura.md:4`.

- Na competência 12, o ensaio destravou 13 colaboradores da empresa 2 e quatro da empresa 3. `x_1_leitura.md:3`
- Os 17 destravados são efeito da execução medida do lote. O número atribuível à futura correção da oferta é [nao verificado].
- Colaboradores afetados por competência, dias distintos, minutos por competência, dinheiro exportado incorreto, falsos positivos e negativos no universo integral e conferência da competência anterior são [nao verificado].

O conjunto estrutural medido tem 12 colaboradores. O cumprimento integral do item (2), inclusive seu recorte por competência, permanece pendente de medida. `CLAUDE.md:263-269`

## 3. Conferência do x_1 na árvore

### 3.1 Origem e guardas

| Sítio | Conferência |
|---|---|
| `classe_do_lote` | Agora começa em `app/chamados/services/validacao.py:1361`. O retorno A está em `:1404`. O `:1349` do anexo ficou deslocado. |
| `entrega_que_barra_a_validacao` | Está em `app/chamados/services/validacao.py:214-229`. Continua devolvendo `None` ou `(estado, texto)`. |
| `_k6_que_barra` | Está em `app/chamados/services/materializacao.py:890-915`. Distingue lote de ato humano individual. |
| `_data_em_disputa` | Está em `app/chamados/services/materializacao.py:187-195`. Consulta `data_do_fato_de` e o carimbo de conferência. |
| `validar_lote_classe_a` | Está em `app/chamados/services/validacao.py:1196-1278`. Continua descartando o detalhe da classificação nas duas recusas fora de A. |
| `acoes_disputa.py:57` | Continua compondo o aviso mediante o texto e a ação genérica do catálogo, inclusive quando a validação ficou registrada. `app/chamados/services/acoes_disputa.py:49-58` |
| `_copiloto.html:241` | Continua dizendo literalmente `tolerancia legal`. `app/templates/core/_copiloto.html:241` |

**A cura continua na origem.** Imediatamente antes de `return LOTE_A, d`, cabe perguntar as duas guardas reais e devolver B com o estado e o texto da recusa. `app/chamados/services/validacao.py:1400-1404`, `CLAUDE.md:11-16`

### 3.2 Efeito da O121

- Para o lote, `ato_humano=False` conserva o K6 das metades de intervalo. TXT vigente barra pelo dia do fato. `app/chamados/services/materializacao.py:885-915`
- `acao_validar_pergunta` chama `validar_pergunta` sem ativar `ato_humano`. A própria assinatura da validação exige `somente_pergunta` para o ato humano especial. `app/chamados/services/acoes_disputa.py:27-31`, `app/chamados/services/validacao.py:708-710,759-761`
- O Resolver chama a validação individual com `somente_pergunta=True, ato_humano=True`. A guarda desse caminho verifica competência trancada, holerite próprio publicado e GUARDA_COMPETENCIA. `app/ponto/services/veredito_celula.py:344`, `app/ponto/services/fechamento.py:2026-2074`
- A guarda K6 dispensa eleger a irmã, pois ambas pertencem à mesma disputa e ao mesmo dia do fato. `app/chamados/services/validacao.py:224-229`, `app/chamados/services/materializacao.py:140-173`
- A competência aprovada sem TXT continua fora do veto antecipado K6. A guarda de escrita F6 permanece operante. `app/chamados/services/materializacao.py:934-961`, `app/ponto/janelas.py:87-104`

Portanto, a proposta do anexo precisa preservar explicitamente o contexto de **lote** da guarda, conforme o corte da O121. `app/docs/CORTES.md:964`

### 3.3 Data e paridade

- A guarda da data usa a autoridade do dia do chamado, que prioriza a célula ligada e considera datas declaradas no contexto. Ausência de data comparável significa ausência de divergência. `app/chamados/services/fio.py:40-95`, `app/chamados/juizes.py:90-132`
- Conferir data grava a confirmação de que vale o dia do fato, com autor e justificativa. A próxima leitura da guarda libera a pergunta conferida. `app/chamados/services/validacao.py:1158-1174`, `app/chamados/services/materializacao.py:191-195`
- A DIA trouxe à classificação a aceitação da irmã física única, complementar e em instante distinto. Esse controle está antes do retorno A. `app/docs/BACKLOG.md:2954`, `app/chamados/services/validacao.py:1392-1404`, `app/chamados/services/materializacao.py:140-151`
- A recusa terminal por paridade exige lastro comprovado. A via persistida é `VIA_PARIDADE_RECUSADA`. A testemunha já possui a frase correta, orientando a corrigir a batida vizinha quando houver discordância. `app/chamados/services/materializacao.py:1689-1713,966-975`
- A instrução genérica do catálogo termina em “depois valide novamente”. Isso explica a mensagem impossível apontada no anexo. `app/chamados/catalogo/recusa.py:45-49`, `app/chamados/services/validacao.py:788-790`

### 3.4 As 17 validadas com aviso

O anexo relata 11 encerradas sem gravar o próprio ponto e seis que gravaram, recebendo aviso sobre outra pergunta. `x_1_leitura.md:5`

Há correspondência no código para os dois comportamentos:

- O service distingue erros próprios de erros das irmãs. A casca devolve `aviso` também quando a pergunta principal gravou e outra ficou impedida. `app/chamados/services/validacao.py:924-964`, `app/chamados/services/acoes_disputa.py:74-81`
- O executor do lote inclui toda validada cuja resposta da casca seja diferente de `sucesso` em `nao_gravados`. Isso permite contabilizar incorretamente o aviso da irmã. `app/chamados/services/validacao.py:1267-1276`
- A hipótese de máscara da sombra para cinco casos é [nao verificado].

Há ainda um leitor da instrução genérica no followup da recusa, escrito por `_carimbar_recusa`. A paridade terminal também pode chegar a esse escritor pelo `finally`. `app/chamados/services/materializacao.py:1962,1991-1997,2320-2330`

### 3.5 Os 30 minutos e a apresentação

- A prévia da Central já usa a expressão “tolerancia do marco do dia”. `app/templates/chamados/partials/_lote_preview.html:14`
- O envelope lê `TOLERANCIA_CONFORMIDADE_MIN`, atualmente 10. A janela de conflito é de 60 minutos. `app/chamados/services/validacao.py:1311-1316`, `app/ponto/motor_calculo_v2.py:60`
- A mensagem genérica de recusa já lê esses valores dinamicamente. `app/chamados/services/validacao.py:1191-1193`
- Resta a palavra “legal” na mensagem do copiloto. `app/templates/core/_copiloto.html:241`

**Achado de apresentação:** devolver o motivo no detalhe de B, sozinho, não o torna visível na prévia. A view envia somente rótulos agregados das classes excluídas. O resultado do POST já renderiza o motivo de cada recusada, mas das validadas sem gravar mostra somente os IDs. `app/chamados/views_cobrar.py:386-392`, `app/templates/chamados/partials/_lote_preview.html:7-15`

### 3.6 Custo das duas guardas por pergunta

A fila usa `select_related('disputa__colaborador')` e prefetch de decisões. Classifica o universo inteiro antes de cortar as primeiras 200 A. `app/chamados/juizes.py:1971-1976`, `app/chamados/services/validacao.py:1452-1467`

| Guarda | Consultas incrementais pelo código |
|---|---|
| K6, pergunta fora do intervalo | Zero consultas próprias de K6. `app/chamados/services/materializacao.py:885-907` |
| K6, metade de intervalo com dia | Uma eventual leitura de `colaborador.empresa`, uma consulta das exportações da tripla e outra de vigência se houver registros. Total de 1 a 3. `app/chamados/services/materializacao.py:908-914`, `app/folha/export.py:694-708`, `app/folha/models.py:203-226` |
| Eleição da irmã para K6 | Zero. A consulta foi dispensada. `app/chamados/services/validacao.py:224-229` |
| Data em disputa | Zero com memo. Com destino já carregado, até uma consulta da célula ligada ao chamado. Sem destino, até uma consulta do chamado-container e uma da célula dele. Total de 0 a 2. `app/chamados/services/fio.py:75-95,117-118`, `app/chamados/juizes.py:102-104` |

`delta_da_resposta` já acessa `perg.chamado_destino`, aquecendo essa relação antes do ponto proposto para as novas guardas. `app/chamados/juizes.py:2152-2154`

O custo incremental no caminho que chegaria a A pode atingir cinco consultas por metade de intervalo, considerando histórico de TXT revogado, relações frias e passagem pelas duas guardas. Em caso de veto K6, a guarda da data pode ser dispensada. O número efetivo depende das relações já carregadas. `app/folha/export.py:702-708`, `app/chamados/services/fio.py:75-95`

Na execução, há classificação inicial por item e nova classificação sob a trava. `app/chamados/services/validacao.py:1236-1260`

Cada leva de 200 levou 542 a 580 segundos na sombra, em uma requisição. Esse é o tempo da execução medida, conforme `x_1_leitura.md:14`. Tempo e consultas da prévia, antes e depois da cura, e tempo em produção são [nao verificado].

## 4. Contrato do construtor

**Padrão** — Single Source of Truth / fonte única. A classificação da oferta passa a consumir as guardas da escrita. `app/docs/GLOSSARIO.md:11`, `CLAUDE.md:11-16`

decisoes:

- **D1 — Origem.** No ponto imediatamente anterior a `return LOTE_A, d`, consumir `entrega_que_barra_a_validacao(perg)` no contexto ordinário e, se passar, `_data_em_disputa(perg)`. Cada veto retorna `LOTE_B`, preservando `d`, com `porque` igual ao estado existente e `motivo` igual ao texto da guarda. Para data, usar `bloqueada_data`, já empregado pela testemunha. `app/chamados/services/validacao.py:1404`, `app/chamados/services/materializacao.py:1017-1025`
- **D2 — Reclassificação.** Consumir o texto de D1 nos dois pontos da recusa de `validar_lote_classe_a`. Preservar `_motivo_fora_de_a()` para os demais bloqueios de classe. Manter a releitura sob a trava, a transação por item e a passagem pela porta da validação. `app/chamados/services/validacao.py:1236-1260`
- **D3 — Motivo visível.** A prévia existente deve transportar e renderizar referência e motivo das exclusões pelas duas guardas. A Central e o copiloto devem ler esse detalhe já calculado. Seus resultados devem exibir o texto devolvido pelo executor quando houver recusa entre a oferta e o clique. `app/chamados/views_cobrar.py:305-322,384-410`, `app/templates/chamados/partials/_lote_preview.html:7-15`, `app/templates/core/_copiloto.html:232-256`
- **D4 — Paridade terminal.** Transportar ao resultado da validação o desfecho já conhecido pela via persistida. Na apresentação, usar o estado e a orientação existentes para `recusada_paridade`. Preservar a ação de corrigir e validar nos casos ainda pendentes. A mesma orientação terminal deve chegar ao followup gerado pela recusa. `app/chamados/services/validacao.py:913-944`, `app/chamados/services/acoes_disputa.py:49-58`, `app/chamados/services/materializacao.py:966-975,1991-1997`
- **D5 — Aviso da irmã.** Conservar a distinção entre o desfecho da pergunta pedida e os avisos das demais. A lista `nao_gravados` deve corresponder às recusas próprias. A pergunta que gravou conserva o aviso identificando a irmã. `app/chamados/services/validacao.py:924-964,1267-1276`, `app/chamados/services/acoes_disputa.py:74-81`
- **D6 — Texto.** Substituir “tolerancia legal” por “tolerancia do marco do dia” no copiloto. `app/templates/core/_copiloto.html:241`, `app/templates/chamados/partials/_lote_preview.html:14`
- **D7 — Vigência.** Reavaliar as guardas a cada item, inclusive sob a trava. A consulta deve observar o estado produzido pela validação anterior do mesmo lote. `app/chamados/services/validacao.py:1228-1260`
- **D8 — Desempenho.** Medir tempo e consultas da prévia real antes e depois, com o mesmo universo e separação do custo incremental das guardas. A medida volta pelo ambiente com banco já existente. `x_1_leitura.md:12`, `CLAUDE.md:29-30`

leitores:

- `app/chamados/services/validacao.py:1236,1257` — executor, recusa inicial e recusa sob trava.
- `app/chamados/services/validacao.py:1453-1467` — classificador da fila, contagens, detalhes, idade e seleção das primeiras 200 A.
- `app/chamados/views_cobrar.py:305-322` — proposta JSON do copiloto.
- `app/chamados/views_cobrar.py:365-392` — contador do botão e prévia da Central.
- `app/chamados/views_cobrar.py:279-285,405-410` — resultados das duas portas web.
- `app/core/views_ia.py:135-151,172-203` — proposta do chat, confirmação e apresentação do resultado.
- `app/api/views_mensageria.py:554-566` — classe da fila exposta à mensageria. Usa `classe_do_lote` para substituir a classe do laudo auxiliar.
- `app/templates/chamados/partials/_lote_preview.html:7-27` — contagem, motivos de recusa, refs oferecidas e resultado.
- `app/templates/core/_copiloto.html:227-256` — proposta e resultado JSON.
- `app/chamados/services/validacao.py:192,288-337,379-400,1078` — leitura do `recusa_motivo` para foto, devolução e auditoria.
- `app/chamados/services/materializacao.py:1980-1997` — comparação do motivo persistido e tradução para o followup.
- `app/chamados/services/explicador.py:118` — motivo da pendência do admin.
- `app/chamados/services/passivo_validado.py:73` — campo da foto do passivo.
- `app/ponto/services/flip_auto.py:122-139` — extrai identificação e tipo da batida vizinha do motivo gravado.
- `app/chamados/management/commands/bug_par_103.py:70` — exposição do motivo da recusa.
- `app/chamados/management/commands/auditar_invariantes_chamados.py:541,1086-1091,1140-1141` — auditoria de recusas sem motivo.
- `app/templates/chamados/partials/modal_fio.html:234` e `app/templates/chamados/partials/_card_atendimento.html:193-197` — leitura do motivo persistido.
- `app/chamados/services/acoes_disputa.py:103`, `app/chamados/services/fio.py:874`, `app/ponto/services/veredito_celula.py:333` — consumidores do motivo digitado no POST.
- `app/templates/chamados/partials/modal_fio.html:62,338`, `app/templates/chamados/partials/_pergunta_card.html:133` — entrada do motivo humano.
- `app/chamados/catalogo/recusa.py:96-107`, `app/chamados/services/acoes_disputa.py:50-58`, `app/chamados/services/validacao.py:971-982` — tradução do motivo para apresentação.
- `bin/sombra_regras_pessoais.py:86` — inclusão do campo no tratamento de dados pessoais da sombra.

escritores:

- Classe do lote calculada — `classe_do_lote`, único produtor da classificação específica da oferta. `app/chamados/services/validacao.py:1361-1404`
- Projeção da classe — `fila_validar_classificada` monta o agrupamento em memória e a mensageria copia a classe retornada. `app/chamados/services/validacao.py:1453-1455`, `app/api/views_mensageria.py:559-561`
- Motivo da recusa do executor — `validar_lote_classe_a` compõe os resultados a partir das recusas iniciais, da reclassificação e da porta de escrita. `app/chamados/services/validacao.py:1230-1238,1254-1259,1271-1276`
- Motivo persistido, escape que exige decisão humana — `responder_pergunta_disputa_core`. `app/chamados/services/disputa_emissao.py:1636,1726-1732`
- Motivo persistido, pendência administrativa — `_materializar_resposta_hora`. `app/chamados/services/materializacao.py:1542,1595-1598`
- Motivo persistido, recusa da materialização — `_carimbar_recusa`. `app/chamados/services/materializacao.py:1950,1989-1997`
- Motivo persistido, duplicata — `retratar_duplicata`, pela primitiva `carimbar_identidade`. `app/chamados/services/fio.py:1954`, `app/chamados/models.py:3950,3979-3981`
- Motivo persistido, recusa humana — `recusar_pergunta`. `app/chamados/services/validacao.py:1079-1080`

Os cinco sítios de negócio que escrevem `recusa_motivo` são dívida já declarada. `app/chamados/services/validacao.py:42-45`

A fatia usa o motivo contemporâneo devolvido pelas guardas para decidir a oferta.

### Comando validar_classe_a — saldo

O comando possui classificação própria em `_classe_da_pendente`, baseada em `classificar_resposta_validacao`, após conferir ato e projeção. Usa-a na seleção e novamente sob a trava. `app/chamados/management/commands/validar_classe_a.py:30-42,78-82,124-132`

O outro juiz admite inclusive confirmação explícita como classe A, enquanto a classe da prévia põe essa resposta em C. `app/chamados/juizes.py:2244-2262`, `app/chamados/services/validacao.py:1374-1379`

**Fica de saldo.** A migração do comando alteraria seu universo de seleção e exige medida própria. A obra e o aval atuais abrangem a prévia e o botão medidos. `app/docs/CORTES.md:977`, `app/docs/BACKLOG.md:2760`

### ARQUIVOS

Caminhos propostos para o contrato submetido ao aval:

- `app/chamados/services/validacao.py`
- `app/chamados/services/acoes_disputa.py`
- `app/chamados/services/materializacao.py`
- `app/chamados/views_cobrar.py`
- `app/core/views_ia.py`
- `app/templates/chamados/partials/_lote_preview.html`
- `app/templates/core/_copiloto.html`
- `app/chamados/tests/test_fila_validar_lote.py`

Os quatro caminhos adicionais aos do anexo decorrem da conferência da apresentação: transporte do motivo, resultado da confirmação no chat, renderização da prévia e orientação terminal no followup. `app/chamados/views_cobrar.py:386-410`, `app/core/views_ia.py:191-203`, `app/templates/chamados/partials/_lote_preview.html:7-15`, `app/chamados/services/materializacao.py:1991-1997`

**Mão dupla pelo recorte previsto.** Os caminhos estão fora dos critérios de pasta, termos e arquivos especiais de `bin/mao_unica.py:25-37,233-251`. Reconferir pelo diff efetivo, nos termos de `bin/mao_unica.py:254-293`. Resultado sobre diff real [nao verificado].

### RED

| Caso | Resposta da regra | Tipo |
|---|---|---|
| Volta de intervalo coerente, competência com TXT vigente | B, motivo exato da guarda, ref ausente da oferta | RED 1 |
| Hora coerente, dia do chamado diferente e sem conferência | B, `bloqueada_data`, texto indicando Conferir data | RED 2 |
| Mesmo caso após Conferir data, com demais condições satisfeitas | A, valida e grava no dia do fato | RED 3 |
| TX

[truncado em 20000 de 25183 caracteres]

## 22/12 19:37 · sessao 4bdc2328607b · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: verde | proximo: construtor apos a O121, sobre a arvore do x_2 | onde: CLAUDE.md:255 [nao verificado]

## PARTE A — Conferência do aval

### 1. ENTRADA-DE-OBRA

| Pergunta | Veredito e trecho literal decisivo |
|---|---|
| (1) Já faz ou é produção? | **Produto novo.** A obra acrescenta uma interface de supervisão. O juiz de postos existente fornece apenas o universo de postos. `app/colaboradores/mixins.py:200`. A lei diz: “Se o sistema ja calcula certo, nao e obra: vira aviso ou cadastro.” `CLAUDE.md:260-263`. |
| (2) Quanto afeta? | **Exceção expressa.** O Ronald dispensou essa condição para avaliar a ergonomia do produto. `x_1_aval.txt:1`, `CLAUDE.md:264-270`. |
| (3) Cabe em saída existente? | **Não.** “Lista ao DP, porta do admin, validacao de cadastro, aviso simples ou caso na bateria do motor v3; cabendo, e isso.” Nenhuma dessas saídas entrega a interface solicitada. `CLAUDE.md:271-273`, `x_1_aval.txt:2-6`. |
| (4) Depende de juiz em obra? | **Não nesta fatia.** “A obra muda ou consome juiz, celula ou entrada de juiz que outra obra viva ainda esta unificando?” `CLAUDE.md:274-276`. Conferência das dependências abaixo. |
| (5) Apetite | **Cumprido.** “toda obra nasce com o teto escrito no contrato”. Está escrito o teto de uma volta, com novo aval para cada fatia seguinte. `CLAUDE.md:277-281`, `x_1_aval.txt:1`. |

Dependências do item (4):

- **ESCOPO-POR-BASE.** O contrato manda que os painéis “leem SO get_postos_visiveis”. A leitura de postos reais ficou expressamente para uma fatia posterior. `app/docs/BACKLOG.md:2934`, `x_1_aval.txt:4`.
- **APP-AVISOS-E-CHAMADOS.** O corte diz “O icone ‘Chamados’ FICA”. A entrada provisória de Supervisão cabe nessa tela, com sua transferência futura já determinada pelo aval. `app/docs/CORTES.md:853-857`, `x_1_aval.txt:5`.
- **APP-MENSAGENS.** “MSG-1 porta unica no servidor”. A casca de demonstração prescinde dessa porta. `app/docs/BACKLOG.md:2726`.
- **TELA-DO-COLAB-NAVEGADOR-V2.** Existe dependência de arquivo, pois o x_2 altera `app/templates/chamados/meu_atendimento.html`, hunk da linha 498. A ordem de construção prevista no x_1 resolve essa dependência. `app/docs/BACKLOG.md:2727`, `x_1_aval.txt:9`.

### 2. Proibições e selos

| Questão | Conferência |
|---|---|
| Rota exclusiva do app | Admitida pelo mecanismo vigente. “O param ?app=1 NUNCA entra aqui”. `app/core/utils.py:45-51`. |
| Retornar 404 sem permissão | Há precedente literal: “raise Http404”. `app/chamados/views.py:695-698`. O encaixe precisa considerar o middleware, conforme item 8. |
| Dados de exemplo | A L-119 trata de “OBRA INTERROMPIDA VOLTA SOZINHA”. É uma referência imprecisa para esta questão. `app/docs/LEIS.md:142`. |
| Nada em branco | A cláusula é “Campo de estado tem 1 escritor canonico + tripwire”. Trata de estados gravados. `CLAUDE.md:26-28`. |
| Número sem fonte | “O numero exibido sai do MESMO queryset que produz a lista e a acao.” Nesta casca, o universo declarado de exemplo deve alimentar tanto as linhas quanto o total, com identificação visível de que são exemplos. `app/docs/LEIS-UI.md:12-15`, `CLAUDE.md:29-30`. |
| Permissão sem setor semeado | Existe autorização individual. O teste declara “user SEM setor, com Permission direta” e prova seu acesso. `app/colaboradores/tests/test_j3_chave_acao.py:28-30,42-44`. |
| Concessão em produção pelo Code | A L-008 permite “cadastrar com trilha”. A L-007 exige “usuario, antes/depois e motivo”. A linha de RELATO prevista pelo aval deve conter esses elementos. `app/docs/LEIS.md:65-66`, `x_1_aval.txt:4`. |
| Quadro novo em Chamados | Compatível com “Sem acao, sem botao” e “Nenhum render imprime emoji”. O ícone tem destino efetivo, e as linhas dos postos ficam sem ação. `app/docs/LEIS-UI.md:39-42,120-123`. |

**Selos com enumerações relevantes:**

- O selo de rotas descobre os endereços dinamicamente, sem quantidade cravada. Exige que a nova rota consulte o usuário. `app/core/tests/test_rota_pede_sessao.py:121-147,255-270`.
- O selo de ícones enumera templates do espelho e do calendário. Gestão de Campo fica fora desse conjunto específico. `app/ponto/tests/test_contract_espelho_sem_emoji.py:33-52`.
- Existe uma guarda rígida dos dois inclusores do cartão de atendimento, inclusive seus números de linha. Inserir o quadro antes deles pode exigir atualização desse teste. `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260`.
- O corte PROPORCAO possui lista fechada por caminho. Uma view ou migration nova não cabe na antiga classificação B. O rito vigente também classifica migrations como mão única. `app/docs/CORTES.md:624`, `CLAUDE.md:163-165`, `bin/mao_unica.py:26`.

Nenhuma dessas guardas impede a construção prevista. A inexistência absoluta de outro selo enumerativo fica [nao verificado].

### 3. FRONT SEM SMOKE NAO SOBE

A lei distingue duas cascas HTML dos dois serviços:

| Casca | Chamados |
|---|---|
| `saas_ui` | Inclui `chamados.urls`. `app/config/urls.py:28`. |
| `saas_core` | Expõe somente saúde e o conjunto central de APIs. `app/config/urls_core.py:4-7`. |
| HTML navegador | `base.html`. `app/core/context_processors.py:210`. |
| HTML app | `base_app.html`. `app/core/context_processors.py:210`. |

**O smoke do Ronald pode ocorrer depois do pouso.** [nao verificado]

O texto literal da L-072 é “fatia que toca `static/js/`, o service worker ou template BASE nao faz push sem smoke de clique do Ronald nas DUAS cascas”. Os três caminhos estão excluídos pelo aval. A L-083 determina “Smoke em prod logo apos, com o resultado no RELATO”. `app/docs/LEIS.md:101,112`, `.claude/skills/front-ui/SKILL.md:15-16`, `x_1_aval.txt:7`.

A prova automatizada das duas cascas HTML continua devida pela L-071 e pelo Pronto do aval. `app/docs/LEIS.md:100`, `x_1_aval.txt:8`.

### 4. Contradições internas

**Nenhuma impeditiva encontrada.**

- A concessão individual é uma exceção explícita à restrição de gravação da fatia. `x_1_aval.txt:4,7`.
- A entrada provisória fica em Chamados, e a futura transferência ao painel está expressamente prevista. `x_1_aval.txt:3,5`.
- Os 150 colaboradores fictícios constituem o universo de demonstração, independente dos postos reais. `x_1_aval.txt:6-7`.

## PARTE B — Mapa para o construtor

### 5. Carimbo de plataforma

**A autoridade apropriada para o aval é `core.utils.carimbo_app`.**

| Etapa | Fonte |
|---|---|
| Emissão do token | `api_webview_token`, autenticado, recebe `X-Hasner-Client`, valida a plataforma e grava `TokenAcessoWeb`. `app/api/views.py:2985-3007`. |
| Entrada | `entrar_webview` consome o token de uso único, autentica o usuário e grava `via_app`, `plataforma_sessao` e `cliente_app`. `app/core/views.py:1231-1256`. |
| Persistência | Cookie `hasner_app`, emitido no mesmo portão, HttpOnly e deliberadamente sem assinatura. `app/core/views.py:1257-1265`. |
| Autoridade | `carimbo_app` consulta sessão e cookie, reconhecendo `app`, `apk` e `ios`. `app/core/utils.py:27,41-64`. |
| Escolha visual | `modo_app` consulta o carimbo e também aceita `app=1` por GET ou POST. `app/core/utils.py:67-75`. |

**Pela URL**, um navegador consegue obter a casca visual do app acrescentando `?app=1`. Esse parâmetro não produz carimbo em `carimbo_app`. A distinção é comprovada em `app/core/tests/test_carimbo_app_persistente.py:75-79`.

O cookie aceita valores conhecidos e não tem assinatura. Consequentemente, o carimbo representa a classificação de plataforma vigente, com a limitação de autenticidade já existente nesse mecanismo. `app/core/utils.py:58-64`, `app/core/views.py:1257-1265`.

O User-Agent participa das recusas do middleware, separadamente do carimbo. `app/core/middleware.py:272-287`.

### 6. Permissão por ação

- **Juiz:** `tem_acao(user, *acoes)`, que consulta a interseção com `user.get_all_permissions()`. O superusuário autenticado recebe `True` diretamente. `app/colaboradores/mixins.py:322-331`.
- **Modelo:** `django.contrib.auth.models.Permission`, com codename `rbac_<ação>` e ContentType `colaboradores.setor`. O precedente de declaração é uma migration de dados. `app/colaboradores/migrations/0055_acao_autorizar_he.py:20-47`.
- **Semeadura:** migrations para setores existentes e `SEMEIA_PADRAO` para setores novos, aplicado pelo signal de criação. A ação deste aval fica fora dessas duas semeaduras. `app/colaboradores/mixins.py:354-398`, `app/colaboradores/signals.py:24-30`.
- **Concessão individual:** relação `User.user_permissions`. A tabela Django correspondente é `auth_user_user_permissions`, com `user_id` e `permission_id` por convenção. O vínculo ORM está confirmado em `app/colaboradores/tests/test_j3_chave_acao.py:28-30`. O esquema físico de produção está [nao verificado].
- **Vínculo com o colaborador:** `Colaborador.usuario`, campo OneToOne para `auth.User`. O usuário efetivamente associado ao col677 em produção está [nao verificado]. `app/colaboradores/models.py:351`.

**A ação aparece automaticamente no painel? Sim**, no Quadro geral de Configurações → Usuários AD. A API busca todas as permissões `rbac_` de colaboradores, e a UI coloca ações ausentes de `FAMILIAS_ACOES` em **Outros**. `app/core/views_quadro.py:16-20,64-67`, `app/templates/core/config/usuarios_ad.html:338-366`.

As fichas individuais e de setor percorrem a lista fechada `FAMILIAS_ACOES`. Portanto, a ação só apareceria nessas fichas se fosse incluída nela. `app/core/views_usuarios.py:127-178,223-226`.

### 7. Tela de Chamados e padrão visual

| Elemento | Localização |
|---|---|
| View | `meu_atendimento`, `app/chamados/views.py:592-597`. |
| Rota | `chamados:meu_atendimento`, `/chamados/meu-atendimento/`. `app/chamados/urls.py:17`. |
| Template único | `app/templates/chamados/meu_atendimento.html:1`. |
| Casca app | `base_app.html`. `app/core/context_processors.py:210`. |
| Casca navegador | `base.html`. `app/core/context_processors.py:210`. |
| Interseção com x_2 | Sim, hunk da linha 498 do template. `x_2_tela.patch`. |

Referências visuais existentes:

- **Painel V2:** quadro branco com borda de 1,5 px e raio de 16 px. Cartão de navegação flexível, quadrado de ícone de 54×54 px, raio de 15 px e SVG de 26×26 px. `app/templates/core/dashboard_colaborador_v2.html:75-81`.
- **Painel clássico:** linha horizontal, quadrado de 36×36 px, raio de 10 px, SVG de 18×18 px e seta de 14×14 px. `app/templates/core/dashboard_colaborador.html:81-95`.
- **Meu Atendimento:** título `hx-title`, dentro de `hx-view-md`, com SVG de 16×16 px referenciando `#icon-message`. `app/templates/chamados/meu_atendimento.html:34-42`.
- **Biblioteca:** sprite SVG local `includes/icons.html` e SVGs inline. `app/templates/includes/icons.html:47-52`, `app/templates/base_app.html:85`.

O ícone **Mensagens** aparece como desenho futuro da MSG-2. O corte posterior passou a denominá-lo Avisos. Sua implementação nativa e suas dimensões efetivas estão [nao verificado]. `app/docs/BACKLOG.md:2726`, `app/docs/CORTES.md:854-856`.

### 8. Onde mora

**Encaixe indicado: app Django `core`.** Já possui rotas de painel, supervisão e entrada WebView. O padrão é caminho com hífens e nome de rota com underscores, no namespace `core`. `app/core/urls.py:10-28`.

Há um detalhe importante para cumprir literalmente o 404:

- As telas atuais usam `@login_required`, que pode redirecionar usuários anônimos. `app/chamados/views.py:146,592`.
- `@acao_required` também utiliza redirecionamento na recusa. `app/colaboradores/mixins.py:334-346`.
- `PlataformaGateMiddleware` pode retornar 403 antes que uma view sob `/chamados/` seja alcançada por navegador Android. Já existe o prefixo `/webview/`, isento desse middleware. Uma rota interna nesse prefixo permite aplicar o próprio requisito de 404 do aval, usando `tem_acao` e `carimbo_app` conjuntamente. `app/core/middleware.py:247-287`, `app/core/urls.py:21`.

O quadro e o endereço devem consumir a mesma condição de acesso, conforme L2 da UI. `app/docs/LEIS-UI.md:23-29`.

**Navegação:**

- Link interno comum, na mesma janela, como o link já existente de Chamados. `app/templates/core/dashboard_colaborador_v2.html:78`.
- Herança de `{% extends base_tpl|default:"base.html" %}`, conforme a guarda das cascas. `app/core/tests/test_tripwire_modo_app.py:62-71`.
- Cabeçalho de conteúdo e componente de retorno existentes em `app/templates/chamados/form_abertura.html:1-9` e `app/templates/core/_voltar.html:6-10`.
- O comportamento do cabeçalho e do botão de voltar nativos no aparelho do Ronald está [nao verificado].

### 9. Testes e selos alcançados [nao verificado]

**Moldes de teste existentes** [nao verificado]

| Módulo | Prova disponível |
|---|---|
| `app/core/tests/test_casca_telas_colab.py:35-60` | Usuário comum entra pelo app com sessão carimbada e pelo navegador. Inclui Meu Atendimento. |
| `app/core/tests/test_base_tpl_shell.py:29-61` | Seleção das duas bases e abertura de Chamados. |
| `app/core/tests/test_carimbo_app_persistente.py:30-79` | Portão, cookie persistente e parâmetro da URL incapaz de isentar o gate. |
| `app/core/tests/test_webview_plataforma.py:22-34` | Plataforma gravada pelo handshake. |
| `app/chamados/tests/test_meu_atendimento_caracterizacao.py:27-58` | View, template comum, casca e cache. |
| `app/colaboradores/tests/test_j3_chave_acao.py:28-44` | Permissão direta e usuário comum sem permissão. |
| `app/colaboradores/tests/test_tem_acao.py:28-41` | Decisão por ação, superusuário e anônimo. |

**Selos pertinentes ao diff previsto**

- Rotas autenticadas e descobertas dinamicamente — `app/core/tests/test_rota_pede_sessao.py:235-270`.
- Autoridade de plataforma e herança de casca — `app/core/tests/test_tripwire_modo_app.py:50-71`.
- HTML bem formado — `app/core/tests/test_contract_template_bem_formado.py:76-90,162-180`.
- Diálogos nativos — `app/core/tests/test_contract_l8_dialogo.py:52-65`.
- Caminhos estáticos — `app/core/tests/test_contract_static_no_manifest.py:45-57,102-111`.
- Compatibilidade JS de Meu Atendimento — `app/chamados/tests/test_contract_js_colab_legado.py:8-14`.
- Inclusores do cartão de atendimento — `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py:245-260`.
- Relógio congelado nos testes novos — `app/core/tests/test_selo_teste_sem_relogio.py:67-75`.
- Semeadura de setores — `app/colaboradores/tests/test_setor_semeia_acoes.py:21-40`.

A matriz nova deve usar carimbo real simulado em sessão, permissão direta e as duas bases HTML. Deve incluir o caso adversarial `?app=1` sem carimbo. `app/core/utils.py:45-75`, `x_1_aval.txt:8`.

Resultado dos testes e da suite está [nao verificado]. [nao verificado]

### 10. Arquivos previstos

Estimativa técnica para o encaixe indicado, com nomes novos sujeitos ao construtor.

| Arquivo | Situação | x_2 |
|---|---|---|
| `app/core/urls.py` | Alterar rota interna, molde em `:21-28` | Não |
| `app/core/views_gestao_campo.py` | Novo, view e condição conjunta de acesso, conforme `app/core/utils.py:45` e `app/colaboradores/mixins.py:322` | Não |
| `app/core/gestao_campo_exemplo.py` | Novo, universo fictício do `x_1_aval.txt:6` | Não |
| `app/chamados/views.py` | Alterar contexto de `meu_atendimento`, `:666-685` | Não |
| `app/templates/chamados/meu_atendimento.html` | Acrescentar quadro condicionado | **Sim** |
| `app/templates/core/gestao_campo.html` | Nova casca, herança conforme `app/core/tests/test_tripwire_modo_app.py:71` | Não |
| `app/colaboradores/migrations/0058_acao_gestao_campo.py` | Nova migration, molde `0055_acao_autorizar_he.py:27-47` | Não |
| `app/core/tests/test_gestao_campo.py` | Novo, matriz de acesso e renderização | Não |
| `app/chamados/tests/test_o318_card_nao_oferece_o_que_a_porta_recusa.py` | Ajuste condicionado à mudança das linhas dos dois includes, `:259-260` | Não |

**Contagem prevista:** sete arquivos de produção e um módulo de teste novo. Um segundo módulo de teste pode precisar de ajuste, totalizando oito ou nove arquivos. A interseção prevista com x_2 é um arquivo, `app/templates/chamados/meu_atendimento.html`.

A migration determina mão única e o correspondente rito de pouso. `CLAUDE.md:163-178`, `bin/mao_unica.py:26`.

### Fila

- L-119 citada como preocupação com dados inventados é imprecisa. A lei pertinente é L-003, junto à L1 da UI. `app/docs/LEIS.md:61,142`, `app/docs/LEIS-UI.md:12-15`.
- A ação individual aparecerá automaticamente em Outros no quadro de permissões. Esse efeito deve ser conhecido pelo construtor. `app/templates/core/config/usuarios_ad.html:345-366`.
- Estado efetivo do pouso da O121, conta associada ao col677, execução do smoke e produção estão [nao verificado]. [nao verificado]

**Parecer final:** verde para o aval, com o encaixe de plataforma e o rito da migration identificados acima. `app/core/utils.py:45-75`, `CLAUDE.md:163-178,255-283`. Nenhum arquivo foi criado, editado ou apagado.

## 22/12 19:19 · sessao 0dc225916a11 · PORTA-MEDE-A-QUE-VAI-SAIR · censo · origem=Code

RESUMO: achado | proximo: concluir a leitura da col171 e decidir a ENTRADA-DE-OBRA; sem construtor | onde: CLAUDE.md:263-278

# CONTRATO PROPOSTO — PORTA-MEDE-A-QUE-VAI-SAIR

**Parecer do censo: não abrir a construção agora.** A regravação deixou zero divergentes nas competências 11 e 12 e uma pessoa divergente na 01/2027. Ainda falta determinar a causa desse resíduo e provar quantas pessoas a porta efetivamente impede de emitir. A exceção à ENTRADA-DE-OBRA concedida ao desenho C caiu com seu encerramento. (Anexo x_3; `app/docs/CORTES.md:1246,1259-1264`; `CLAUDE.md:263-268`.)

## 1. Objetivo e contrato da porta

Se Ronald aprovar a obra, uma divergência comprovada e atribuída a uma pessoa retém somente essa pessoa. O admin recebe o TXT dos demais elegíveis e encontra, nas listas existentes, o nome completo, a rubrica, os valores discordantes e o responsável pela solução. A autoridade continua sendo `classificar_export`, pelo precedente da retenção de HE. (`app/folha/export.py:879-889,1145-1151`; `app/docs/CORTES.md:783`.)

### As testemunhas

| Testemunha | Alcance atual | Prova que já retorna | Retenção proposta |
|---|---|---|---|
| `tela_x_pdf` | Pessoa, somada por empresa | ID, campo, tela e PDF | Sim, com os dois valores. (`app/folha/porta_export.py:546-554`) |
| `topo_x_coluna` | Pessoa, somada por empresa | ID, total do relógio e soma das linhas | Sim, identificando o campo como trabalhado. (`app/folha/porta_export.py:560-564`) |
| `colabs_no_builder` | Pessoa, somada por empresa | Somente ID. A origem da grade é conhecida | Sim, mediante prova de que a grade veio do builder. O motivo apresenta a fonte usada e a esperada. Dois valores monetários estão [nao verificado]. (`app/folha/porta_export.py:565-566`; `app/ponto/services/espelho.py:590-598`) |
| `calendario_x_espelho` | Antigamente pessoa, somada por empresa | Lista atualmente sempre vazia, preservada por compatibilidade | Nenhuma retenção nova por essa chave. (`app/folha/porta_export.py:415,634-650`) |
| `minuto_em_duas_rubricas` | Pessoa e dia, somada por empresa | ID, dia, HE, intrajornada, trabalhado, previsto e teto | Sim, mostrando HE apurada e teto permitido, com os demais valores da prova. (`app/folha/porta_export.py:366-371,584-590`) |
| `cartao_x_txt` | Pessoa identificável na origem, mas contador da competência inteira | `divergencia` retorna rubrica e par cartão/gravado. O comando com `--ids` imprime ID e diferenças. A porta conserva somente o contador | Sim, depois de conservar a prova por pessoa e empresa. (`app/relatorios/cartao_pela_celula.py:207-269`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-74`; `app/folha/porta_export.py:693-698,770-780`) |

**Continuam impedindo a empresa:** medida ausente, vencida, em curso, falha técnica, prova incompleta, inconsistência do próprio resultado, configuração inválida do Domínio, layout inválido e ausência de eventos emitíveis. A proposta exige cobertura completa do universo candidato. Hoje o contador pode pular empresa com `ValueError`, pessoa desaparecida ou gravado ausente e terminar com um número aparentemente válido. (`app/folha/porta_export.py:1237-1255,1367-1406`; `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-61`; `app/relatorios/cartao_pela_celula.py:241-246`; `app/folha/views.py:167-192,262-279`.)

As testemunhas de DiaPago, lavratura e linha × badge já possuem linhas diagnósticas próprias, fora da soma impeditiva. Conservam sua visibilidade e seus contratos. (`app/folha/porta_export.py:720-742`.)

## 2. Quando se sabe quem sai

**Fonte única proposta: a comparação feita no próprio clique.** O carimbo comprova a conclusão da medição antecipada. A divergência que retém alguém precisa corresponder aos objetos da conta que o clique entregará ao montador.

Hoje `medir` classifica pelo gravado, enquanto o clique injeta a conta ao vivo. Portanto, um ID ausente do carimbo pode tornar-se elegível depois dele. A classificação final deve receber a evidência das mesmas testemunhas sobre o universo candidato e produzir o motivo individual. O montador e a aprovação recebem essa classificação. (`app/folha/porta_export.py:532-545`; `app/folha/export.py:901-906,826-856`; `app/folha/views.py:203-243,257-260`.)

A comparação deve aproveitar o mapeamento de rubricas existente e confrontar o gravado com a conta efetivamente usada no TXT. A testemunha cartão × gravado permanece visível, inclusive se também houver diferença entre cartão e conta. Uma comparação do mesmo objeto consigo próprio perderia a prova. (`app/relatorios/cartao_pela_celula.py:73-118,207-269`.)

Quem deixou de divergir volta a entrar automaticamente. Quem passou a divergir é retido pelo mesmo juiz. Se faltarem evidências atuais sobre algum candidato, a emissão aguarda medida completa. [nao verificado]

**Limite do desenho:** hoje a medição antecipada das quatro empresas custa aproximadamente 21 minutos. O corte exige que o clique acima de 20 segundos volte ao chat. A viabilidade de conferir todas as testemunhas sobre a conta do clique dentro desse limite está [nao verificado]. (`app/docs/CORTES.md:1041-1049`.)

## 3. Vigia e segundo TXT

O precedente da HE já consulta o arquivo vigente para distinguir pessoas entregues de pessoas retidas. (`app/folha/export.py:1119-1151`.)

Proposta:

- Registrar as retenções efetivas, com provas e ID do TXT, na trilha de auditoria existente, no mesmo ato da emissão. O escritor atual admite dados JSON e gravação estrita. (`app/core/models.py:298-301`; `app/core/observ.py:94-152`.)
- O vigia recompõe a entrega respeitando as exclusões comprovadas daquele arquivo. A pessoa retida que continua nessa condição não produz uma divergência artificial. Uma pessoa posteriormente liberada aparece como mudança de elegibilidade. Diferenças de valores nas pessoas entregues continuam visíveis. (`app/folha/services/vigia_txt.py:107-192,231-265`.)
- O segundo clique usa a comparação atual e pode incluir quem foi corrigido. O primeiro TXT permanece guardado, com seu conteúdo e suas retenções. (`app/folha/models.py:134-137,174-188`; `app/docs/CORTES.md:963,966`.)

A trilha atual da geração registra apenas quantidade de retidos e usa objeto ID zero. Ela ainda não oferece a prova individual vinculada ao arquivo. (`app/folha/views.py:285-300`.)

## 4. ENTRADA-DE-OBRA

| Pergunta da PARADA 3 | Resposta |
|---|---|
| (1) Já faz ou é produção? | A retenção individual já existe para HE. A defasagem causada pelo pouso agora possui solução operacional. A retenção por divergência estrutural ainda exige emenda. (`app/folha/export.py:1145-1151`; `app/docs/CORTES.md:1261`) |
| (2) Quanto afeta? | Uma pessoa continua divergente pelo contador após a regravação fornecida. A causa e o impacto de emissão permanecem [nao verificado]. O limite vigente é inferior a dez pessoas, sem dinheiro errado exportado, para encaminhamento à lista do DP. (`CLAUDE.md:263-268`; anexo x_3) |
| (3) Cabe em saída existente? | Sim. Lista nominal ao DP e leitura da causa pelo procedimento OITO-DA-01-TEM-DONO-V2-2212-1155. (`app/docs/CORTES.md:1131-1139`) |
| (4) Depende de juiz em obra? | O grupo (b) da DIA consta como pousado. A fatia 4/4 da O121 foi encerrada. A obra depende da apuração que essas obras entregam. Alterações no julgamento do turno devem ir à dona existente. (`app/docs/BACKLOG.md:1940`; `app/docs/CORTES.md:1044,1259`; `CLAUDE.md:272-275`) |
| (5) Apetite | Proposta condicional de duas voltas, somente após aval expresso e demonstração de necessidade. (`CLAUDE.md:277-285`) |

### Impacto fornecido

| Competência | Comparados na regravação | Mudaram | Elegíveis no contador | Divergentes depois |
|---|---:|---:|---:|---:|
| 11/2026 | 625 | 10 | 369 | 0 |
| 12/2026 | 610 | 6 | 195 | 0 |
| 01/2027 | 590 | 65 | 389 | 1 |

Fonte: anexo `x_3_lista_regravacao.md`, respectivas competências. Execução e cobertura integral em produção [nao verificado].

Histórico documentado:

| Marco | Resultado registrado |
|---|---|
| 17/12 | Comp. 10: 161 divergentes. Comp. 11: zero. Comp. 12: quatro. (`app/docs/CORTES.md:793`) |
| 22/12, antes da regravação geral | Seis na comp. 11 e seis na comp. 01/2027 no dossiê. (`app/docs/CORTES.md:1246`) |
| Medição anterior da sombra | Oito na comp. 01/2027. (`app/docs/CORTES.md:1132`) |
| Comp. 10 excluída do pouso | Uma pessoa, 92 minutos na medida do último dia. Competência paga à mão, com holerite publicado. (`app/docs/CORTES.md:1265`) |

**CASO-DE-ORIGEM:** emp3, col171, 01/2027. O contador aponta `atraso_diurno` com cartão de 0,00 h e gravado de 3,88 h, diferença de 232,8 minutos. A regravação registra saída antecipada de 292,8 para 232,8 minutos. A rubrica soma atraso e saída antecipada. (Anexo x_3, competência 01/2027; `app/folha/export.py:400-417`; `app/relatorios/cartao_pela_celula.py:265-269`.)

Cadastro da col171, conta efetiva do clique, causa da divergência e quantidade de empresas realmente impedidas [nao verificado].

## 5. Censo dos leitores da retenção

O motivo novo nasce no item individual do juiz, com `status='fora'`, nome, ID e detalhe. O precedente `he_sem_decisao` acrescenta os dias e minutos ao próprio item. (`app/folha/export.py:957-969,1145-1151`.)

| Leitor | O que deve apresentar ou consumir |
|---|---|
| `folha/views.py:252-312,432-447,637-642,730,783-804` | Aviso da emissão, prévia, Raio-X e CSV com nome completo, rubrica e valores. |
| `folha/porta_export.py:1420-1446` | Estado da porta e lista nominal das retenções. |
| `folha/portas_retencao.py:67-78,106,444-466` | Motivo mensal e destino existente conforme o dono. Divergência estrutural segue ao responsável técnico, sem link fictício de decisão de HE. |
| `folha/retrato_folha.py:78-101,253-260,394-434,1366-1404` | Pessoa bloqueada, rubrica e valores lavrados, inclusive sem dia identificável. O mapa atual atribui os motivos agregados ao admin e precisa contemplar o dono estrutural. |
| `folha/previa.py:97-119` | Pessoa continua fora, com os dois números, mesmo sem proposta de batida ou dia específico. |
| `folha/retidos_pdf.py:87-105` | Nome completo e todas as diferenças no detalhe, sem truncar a prova. |
| `relatorios/views.py:1725-1746` | Motivo na coluna Folha, com rubrica e valores, inclusive no PDF. |
| `folha/fora_da_folha.py:151-187,249-270,335-337` | Contagem por motivo, pessoa e evidência mensal, sem inventar dias retidos. |
| `chamados/services/tarefa_do_dia.py:1231-1256` | Publicação dos destinos existentes conforme a causa comprovada. |
| `ponto/services/fechamento_lista.py:29-49`; `templates/ponto/_fech_linha.html:16-29` | Pessoa fora da folha com detalhe legível da divergência. |
| `folha/views_retrato.py:292-293,449-450,538-539`; `colaboradores/views.py:1082-1101` | Retrato, PDF, Raio-X e gaveta com a mesma evidência publicada. |
| `api/views_mensageria.py:292-315`; `inteligencia/calculadores.py:208-224,269-286` | Contagens pelo motivo novo e exemplos pelos limites existentes. Lista completa na saída autorizada do admin. |
| `relatorios/views_pend.py:55-69` | Continua a publicar pendências de cadastro. A divergência estrutural segue ao dono correto. |
| `folha/management/commands/simular_folha.py:64-90,133-146` | Inclusão do motivo e sua prova no retrato de conferência. |
| `folha/services/vigia_txt.py:107-192,231-265` | Retenção efetiva do arquivo, rubrica e valores, com a distinção entre dinheiro movido e elegibilidade movida. |
| `folha/validacao_pdf.py:65`; `folha/export.py:826-856`; `ponto/services/dias_em_aberto.py:107` | Leem o universo final do juiz. |
| `relatorios/management/commands/cartao_x_txt_divergentes.py:53-74`; `pdf_x_espelho_divergentes.py:58`; `folha/porta_export.py:532-545` | Conservam a medição das pessoas retidas pela nova divergência, para que o contador diagnóstico possa acusar o problema até sua solução. |

O gate de cobrança e o placar continuam acusando a divergência pelo contador original. Liberar a emissão parcial não certifica a coerência estrutural. (`app/core/gate_cobranca.py:77`; `bin/placar_code.sh:330-332`; `app/docs/LEIS.md:143`.)

## 6. Emendas que Ronald precisaria avalizar

| Corte | Frase literal vigente | Emenda proposta |
|---|---|---|
| O1 COERENCIA-PORTAO | “TXT RECUSA com a lista se `pdf_x_espelho` ou `cartao_x_txt` > 0” (`app/docs/BACKLOG.md:1443`) | Divergência individual comprovada retém a pessoa. Falha da conferência impede a emissão. |
| PORTA-MEDE-O-MES-QUE-FECHA-2212-0230 | “com veredito identico ao de hoje”; “Proibido: juiz novo, mudar valor, carimbo ou veredito da porta” (`app/docs/CORTES.md:1043-1045`) | Composição e veredito das medidas novas passam a distinguir retenção individual e impedimento da empresa. Carimbos antigos guardam seu significado. |
| L-097 item (2) e HE-RETEM-SO-O-COLAB-1712-1445 | “RETEM SO O COLAB, nunca a empresa” (`app/docs/LEIS.md:117`; `app/docs/CORTES.md:783`) | Reutilizar o precedente de retenção individual. A regra de HE continua regida pela L-097. |
| FOLHA-ESTRATIFICA-1712-1845 | “A porta do export segue como rede.”; “So vira obra a causa que passar na ENTRADA-DE-OBRA.” (`app/docs/CORTES.md:793`) | A rede pode ter alcance individual. Qualquer exceção ao limite de abertura precisa de decisão explícita. |
| O292 — FALHAS-SOMA-NUMERO-DA-COMPETENCIA | “o mesmo numero para cada empresa” (`app/folha/porta_export.py:770-780`; `app/docs/BACKLOG.md:1790`) | Preservar o total diagnóstico da competência e atribuir a retenção exclusivamente à empresa da pessoa. |

L-117 proíbe propor lei nova. A FOLHA-ESTRATIFICA também proíbe reabrir a FOLHA-ONLINE com outro nome. A proposta fica condicionada aos cortes acima, sem autorização de construção neste censo. (`app/docs/LEIS.md:140`; `app/docs/CORTES.md:793,1263-1266`.)

## 7. Recorte e casos de aceite

**Arquivos de produção candidatos — 21, estimativa pelo censo.** A lista final depende da reutilização dos leitores comuns.

| Grupo | Arquivos |
|---|---|
| Medida e emissão — 6 | `folha/porta_export.py`, `folha/export.py`, `folha/views.py`, `relatorios/cartao_pela_celula.py` e os comandos `cartao_x_txt_divergentes.py`, `selo_leitores_no_mesmo_numero.py`. |
| Leitores — 13 | `folha/portas_retencao.py`, `retrato_folha.py`, `previa.py`, `retidos_pdf.py`, `fora_da_folha.py`, `views_retrato.py`, `relatorios/views.py`, `chamados/services/tarefa_do_dia.py`, `ponto/services/fechamento_lista.py`, `templates/ponto/_fech_linha.html`, `api/views_mensageria.py`, `inteligencia/calculadores.py`, `folha/management/commands/simular_folha.py`. |
| Conferência posterior — 2 | `folha/services/vigia_txt.py`, `relatorios/management/commands/pdf_x_espelho_divergentes.py`. |

Censo dos sítios e linhas na tabela anterior. Quantidade efetiva de arquivos alterados [nao verificado].

**Testes candidatos — 9 módulos existentes**, com casos adicionais pela regra. [nao verificado]

| Teste | Prova | [nao verificado]
|---|---|
| `folha/tests/test_porta_do_export.py:50-144` | Retenção individual, falha técnica e carimbo. |
| `folha/tests/test_he_retem_so_o_colab.py:203-219,371-400,592` | Mudança após a medida, segundo TXT e leitores. |
| `folha/tests/test_retrato_folha_quadros.py:443-458` | Motivo com destino declarado. |
| `folha/tests/test_previa_proposta.py:86-156` | Retido sem proposta de alteração de batida. |
| `folha/tests/test_txt_le_a_celula_e_o_juiz.py:204-308` | Conta do clique e gravado preservado. |
| `folha/tests/test_l113_a0b_vigia_do_txt.py:99-143,317-325` | Retenção efetiva e diferença monetária. |
| `relatorios/tests/test_cartao_pela_celula.py:191-234` | Comparação pela rubrica real. |
| `relatorios/tests/test_selo_leitores_no_mesmo_numero.py:46-75,176-204` | Cobertura e soma da competência. |
| `ponto/tests/test_fech_tique_pelo_juiz.py:88-104` | Lista do fechamento lê o mesmo juiz. |

### Casos de aceite propostos

Valores abaixo são dados de teste propostos, sem atribuição a pessoas reais. [nao verificado]

| Cadastro | Gravado | Conta / testemunha | Resposta |
|---|---|---|---|
| Duas pessoas aptas | Uma com 3,88 h de atraso parcial | Essa pessoa com zero | Retém essa pessoa. A outra sai. |
| Pessoa apta, antes divergente | 2 h | 2 h no clique | Entra automaticamente. |
| Pessoa apta, carimbo antes limpo | 2 h | 3 h no clique | Retém automaticamente. |
| Pessoa antes fora por `cadastro_zero`, cadastro corrigido | Zero trabalhado | Conta emitível | Precisa de prova atual antes de entrar. |
| Pessoa apta | Mensal responde | Builder comprovado na grade dessa pessoa | Retenção com fonte esperada e fonte usada. |
| Pessoas aptas | Mensais disponíveis | Testemunha falhou ou ficou incompleta | Empresa aguarda conferência. |
| Todas as pessoas retidas | Mensais disponíveis | Divergências individuais comprovadas | Lista nominal. Sem TXT vazio. |
| Retido na primeira emissão | Mensal corrigido posteriormente | Conta agora confere | Segundo TXT inclui a pessoa. Primeiro permanece guardado. |

Base dos casos: `app/folha/export.py:1028-1098,1119-1151`; `app/folha/porta_export.py:548-590,1237-1255`; `app/folha/views.py:262-300`.

**Proibidos:** escrita financeira no clique, juiz, tela, cron, cadastro ou motor novo, diminuir a tolerância para esconder divergências, tocar a 09 ou 10, alterar TXT anterior ou reabrir o desenho C. (`app/docs/CORTES.md:1261-1266`; `app/relatorios/cartao_pela_celula.py:226-230`.)

**Teto proposto de duas voltas, se autorizada a obra.**

- Volta 1 — prova individual completa, comparação no clique, cobertura dos candidatos e veredito da porta.
- Volta 2 — leitores, trilha da entrega, vigia, segundo TXT e medição do tempo.

Estourado o teto ou inviável o tempo do clique, encerrar pela lista ao DP. (`CLAUDE.md:277-285`; `app/docs/CORTES.md:1049`.)

## PERGUNTAS QUE SÓ O RONALD RESPONDE

| Pergunta | Opção A | Opção B |
|---|---|---|
| Abrir agora? | **Recomendada.** Encaminhar col171 à lista existente e concluir a leitura da causa. Custo: permanece possível uma recusa de empresa enquanto houver divergência. | Autorizar expressamente a exceção à ENTRADA-DE-OBRA. Custo: até duas voltas, alcance estimado acima e tempo do clique ainda sem prova. |
| Se uma pessoa já constava do primeiro TXT e divergir no segundo? | Retê-la no segundo e mostrar expressamente sua exclusão ao DP. Custo: conferir a substituição antes da importação. | Preservar sua entrega anterior até resolução da divergência. Custo: limitação à regra proposta de retenção individual. |

## O que ficou [nao verificado]

- Causa da col171, sua conta efetiva do clique e a classificação por dono.
- Medição integral das demais testemunhas após a regravação, inclusive a conclusão da empresa 4 na competência 11.
- Estratificação com falsos positivos e negativos zerados, exigida pela ENTRADA-DE-OBRA.
- Tempo da conferência no clique e viabilidade do recorte em duas voltas.
- Execução dos testes e identidade Git da cópia, que não contém repositório Git acessível. [nao verificado]

**Entrega em chat, conforme a regra de somente leitura.** Nenhum arquivo foi criado ou modificado.

## 22/12 19:11 · sessao 3d1157fb6171 · POUSO-REGRAVA · leitura · origem=Code

RESUMO: achado | proximo: conferir a ata de 22/12 antes e depois da lavra | onde: app/ponto/services/dia_pago.py:414

### 1. Quem escreve o previsto mensal?

`recalcular_fechamento_mes` grava os dois campos a partir do mapa produzido por `por_dia_da_grade`:

- `minutos_previstos = sum(_prev_dia_m.values())`
- `dias_previstos = len(_prev_dia_m)`

Fonte: `app/ponto/services/fechamento.py:1336-1358`.

A grade privilegia `ata.tipo_dia` e `ata.minutos_previstos` da célula. Na ausência desses dados, consulta `trabalha` e a autoridade do previsto diário. `app/escala/services/leitor_celula.py:532-547`.

| Condição | Efeito no previsto mensal | Fonte |
|---|---|---|
| Feriado | Retira quando vira folga da escala | `app/escala/models.py:1524-1553` |
| Folga lançada (`FolgaDia`) | Retira | `app/escala/utils.py:1249-1253` |
| Folga compensatória, abono, atestado comum | Conservam, pelo efeito `ABONA` | `app/ponto/catalogo/ausencias.py:95-104` |
| INSS, suspensão, feriado-folga | Retiram, pelo efeito `SUPRIME` | `app/ponto/catalogo/ausencias.py:89-94` |
| Falta aprovada | Retira, pois vira `tipo_dia='falta'` | `app/escala/utils.py:1338-1345` |
| Concorde | Nenhuma subtração direta | `app/ponto/services/dia_pago.py:414-434` |
| Dia em aberto e teto temporal | Conservam o previsto | `app/ponto/services/cartorio.py:968-992` |
| Fora do vínculo, folga, dia indefinido, sem célula | Excluídos do mapa | `app/escala/services/leitor_celula.py:527-533`, `app/ponto/services/dia_pago.py:414-415` |

Existe também a porta de restauração literal do mensal. `app/ponto/services/fechamento.py:1712-1763`.

### 2. Por que concorde às 19:00:09?

O candidato é o `vigia_de_hora`, executado a cada dez minutos. Ele julga células de trabalho quando há marcos vencidos há pelo menos 30 minutos, independentemente de nova batida. `app/config/crons.py:400-403`, `app/ponto/services/vigia_de_hora.py:170-186`, `app/ponto/services/cartorio.py:934-965`.

**Concorde significa ausência de contradições detectadas.** Os marcos ainda pendentes ficam fora do julgamento temporal. `app/escala/models.py:1782-1786`, `app/ponto/services/cartorio.py:968-992`.

O executor efetivo das 19:00:09 e as condições individuais do 938 estão [nao verificado]. Faltam o log da vigia, a ata, o DNA e as batidas apuráveis do turno inteiro.

### 3. Como um dia desaparece?

O caminho compatível com o evento informado é:

`cartório → ata → salvar_e_emitir → recalcular_por_evento → mensal individual → grade_da_celula → por_dia_da_grade`.

`app/ponto/services/cartorio.py:2201-2237`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2256-2298`.

**A perda simultânea de um dia e 720 minutos indica redução líquida do mapa de previsto.** Uma entrada de trabalho com zero minutos continua contando um dia. Para desaparecer, a entrada precisa ficar fora dos tipos `trabalho|ausencia` ou receber efeito `SUPRIME`. `app/ponto/services/dia_pago.py:414-429`.

A ata de uma célula pode dizer `folga` mesmo com `trabalha=True`, por exemplo, pelo overlay de `FolgaDia`. `app/escala/utils.py:1249-1253`.

[nao verificado] Qual entrada desapareceu efetivamente. A coincidência de horários não identifica o dia com certeza. Também falta consultar ausências pelo campo correto, `data`, inclusive registros anteriores a dezembro ainda vigentes. `app/ponto/models.py:755-759`, `app/ponto/turnos.py:2893-2924`.

### 4. Regra ou defeito?

A regra geral é expressa:

> “previsto nao depende de realizado”

`CLAUDE.md:42-43`, LEI-AKITA 13, L-110 em `app/docs/LEIS.md:138`.

Há exceções declaradas:

- `SUPRIME`: “dia sai do previsto; paga outro (INSS) ou nao ha jornada”. `app/ponto/catalogo/ausencias.py:9-19`.
- Intermitente: o previsto deriva do realizado, e dia sem convocação/batida é folga. `app/escala/utils.py:1632-1635`.
- Geradora fora da vigência: vínculo não responde pelo dia, com dono CADASTRO. `app/escala/alimentacao.py:281-298`.

Há uma inconsistência específica na falta aprovada. A documentação de `por_dia_da_grade` determina que `DESCONTA` conserva o previsto, mas seu filtro exclui `tipo_dia='falta'`. `app/ponto/services/dia_pago.py:405-425`, `app/escala/utils.py:1338-1345`. A L-088 define falta como dia previsto sem trabalho e sem justificativa. `app/docs/LEIS.md:122`.

O enquadramento do 938 permanece [nao verificado].

### 5. Muda dinheiro?

A redução isolada dos dois campos aumenta potencialmente o percentual de prontidão. `app/folha/export.py:1221-1258`.

HE, falta, atraso e banco têm apuração própria. O TXT consome essas rubricas e as datas de falta decidida. `app/ponto/services/fechamento.py:1232-1285`, `app/ponto/services/fechamento.py:1379`, `app/folha/export.py:419-475`, `app/folha/export.py:843-859`.

Pode mudar a emissão se o `concorde` liberar a única retenção do colaborador ou se a causa subjacente alterar as rubricas calculadas. `app/folha/export.py:1093-1098`, `app/folha/export.py:1468-1494`.

Impacto financeiro efetivo no 938 [nao verificado].

### 6. Classe e consulta

Se uma jornada fixa, válida e exigível desapareceu apenas pelo julgamento, a classe é **ESTRUTURA**, conforme L-099. `app/docs/LEIS.md:124`.

Uma única sonda ORM, não executada, para contar pessoas e dias atualmente nessa configuração, usando a mesma derivação do mensal (`app/folha/export.py:329-338`, `app/ponto/services/dia_pago.py:399-435`):

```python
from collections import Counter
from ponto.models import FechamentoMensal
from escala.models import CelulaDia
from folha.export import grade_do_fechamento
from ponto.services.dia_pago import por_dia_da_grade

pares, classes = set(), Counter()

for f in FechamentoMensal.objects.filter(mes=1, ano=2027):
    grade = grade_do_fechamento(f)
    _, previsto, _ = por_dia_da_grade(grade)
    dias = {d['data']: d for d in grade['dias']}

    for c in CelulaDia.objects.filter(
        colaborador_id=f.colaborador_id,
        data__in=dias,
        trabalha=True,
        origem='gerada',
        veredito='concorde',
    ):
        if c.data not in previsto:
            pares.add((c.colaborador_id, c.data))
            d = dias[c.data]
            classes[d['tipo_dia'], d.get('ausencia_efeito')] += 1

print(len({p for p, d in pares}), len(pares), classes)
```

Essa sonda mede a foto atual. A quantidade de supressões indevidas e o delta histórico exigem as atas e os insumos anteriores à lavra. [nao verificado]

## 22/12 19:09 · sessao 8c0fa743cdb8 · - · - · origem=Ronald (tmux)

**Impacto financeiro.** A diminuição isolada do previsto altera a prontidão, cujo denominador é `minutos_previstos`. HE, atraso, saída antecipada, falta decidida e banco têm fontes próprias. A montagem do TXT consome essas rubricas e datas de falta, sem emitir o previsto diretamente (`app/folha/export.py:1221-1258`, `app/ponto/services/fechamento.py:1232-1285`, `1379`, `app/ponto/motor_calculo_v2.py:3856-3899`, `app/folha/export.py:419-475`, `843-859`).

`concorde` pode liberar a retenção da pessoa no TXT se esse dia era o único impedimento e as demais condições forem satisfeitas (`app/folha/export.py:1468-1494`, `1093-1098`).

A consulta encaminhada conta pessoas e dias atualmente registrados como trabalho, gerados e concordes, que estão fora do mapa de previstos, estratificando por tipo de dia e efeito da ausência. O histórico da alteração exige a ata anterior. [nao verificado]

## 22/12 19:09 · sessao 34b875d3c925 · - · - · origem=Ronald (tmux)

- Escritor canônico é `recalcular_fechamento_mes`, que soma minutos e conta chaves do mapa previsto produzido por `por_dia_da_grade`. `app/ponto/services/fechamento.py:1300-1303,1334-1358,1419-1448`. A restauração literal também pode gravar campos fornecidos, invalidando `derivado_em` por padrão. `app/ponto/services/fechamento.py:1712-1739,1752-1763`.

- `grade_do_fechamento` lê a célula pela janela da competência. O leitor prefere `ata.tipo_dia` a `trabalha` e `ata.minutos_previstos` ao cálculo cadastral. `app/folha/export.py:329-338`; `app/escala/services/leitor_celula.py:522-559`.

- A perda simultânea de 720 minutos e uma chave exige que um dia deixe o universo `trabalho|ausencia` ou seja `ausencia` com efeito `SUPRIME`. Um dia de trabalho com zero minutos continua contando uma chave. `app/ponto/services/dia_pago.py:414-429`.

- O builder produz folga quando o vínculo ou tipo falta, a escala responde dia sem trabalho, ou a jornada intermitente não tem convocação reconhecida. Também há overlay de `FolgaDia`, inclusive manual de outro vínculo da pessoa. `app/escala/utils.py:1767-1775,1942-1981,1243-1253`; `app/ponto/precedencia.py:254-271`. Uma geradora fora da própria vigência retorna `None`, mesmo com célula `trabalha=True`, caso classificado CADASTRO. `app/escala/alimentacao.py:281-298`.

- Falta aprovada muda o tipo para `falta`, excluído do mapa, inclusive com efeito cadastral DESCONTA. Abonos e atestado comum permanecem no mapa. SUPRIME retira a chave, conforme efeito vigente. `app/escala/utils.py:1307-1316,1335-1346`; `app/ponto/services/dia_pago.py:414-429`; `app/ponto/catalogo/ausencias.py:86-104,269-283`. A própria regra declara *“suprime = dia sai do previsto; paga outro (INSS) ou nao ha jornada”*. `app/ponto/catalogo/ausencias.py:1,9-19`.

- Feriado só suprime jornada dos ciclos elegíveis sem `trabalha_em_feriado`; no 12x36 previsto entra na escala. `app/escala/models.py:1517-1553`; `app/ponto/precedencia.py:437-445`; `app/docs/CORTES.md:729`.

- Teto temporal recorta as lâmpadas, sem alterar tipo ou minutos previstos. Dispensa de ausência/justificativa altera lâmpadas e `n_missing`. `app/ponto/services/cartorio.py:968-992,881-894`. Há outra exclusão, cadastral, por pós-demissão e bordas de admissão/demissão, dependente dos fatos lavrados na ata. `app/escala/services/leitor_celula.py:39-72,527-528`.

- Caminho do evento é `cartorio.julgar_colab` → `ata_do_dia` → `lavrar_veredito` → `carimbar` → `salvar_e_emitir` → `recalcular_por_evento` após commit → mensal individual → grade da célula. `app/ponto/services/cartorio.py:1383-1394,1628-1631,2201-2238`; `app/ponto/portas/celula.py:1500,1557-1577,1817-1837`; `app/ponto/services/fechamento.py:2256-2286,2293-2298`.

- Causa concreta no colaborador 938 [nao verificado]. Faltam atas antes/depois, cadastro de vínculo, FolgaDia e cobertura de ausência. Ausência utiliza `data` e `data_fim` inclusive, podendo ser dia único ou começar antes de dezembro e permanecer aberta. `app/ponto/models.py:754-764`; `app/ponto/turnos.py:2604-2612,2631-2652,2893-2924`. A ausência de edição da célula não exclui relavra de ata pelo cartório. `app/ponto/portas/celula.py:1670-1700`.

## 22/12 19:08 · sessao 6255f606c820 · - · - · origem=Ronald (tmux)

- **Origem provável do julgamento às 19:00:09.** `vigia_de_hora --apply`, executado a cada dez minutos, seleciona células com `trabalha=True` e chama o cartório quando algum marco venceu há 30 minutos. Independe de batida nova. O instante é capturado no início da execução. `app/config/crons.py:400-403`, `app/ponto/services/vigia_de_hora.py:23-31`, `app/ponto/services/vigia_de_hora.py:170-186`, `app/ponto/management/commands/vigia_de_hora.py:23-30`.

- **Concorde** significa ausência de contradições registradas pelo classificador. Marcos pendentes ficam indeterminados. Uma batida anterior pode satisfazer os marcos vencidos enquanto a saída das 19h continua pendente até 19h30. `app/ponto/supra_juiz.py:262-274`, `app/escala/models.py:1782-1786`, `app/ponto/services/cartorio.py:934-993`.

- **Caminho da alteração do mensal.** Cartório monta a grade viva, grava `ata.tipo_dia` e `ata.minutos_previstos`, lavra e carimba. A porta emite `EventoCelula` e agenda `recalcular_por_evento` após o commit. O leitor mensal prioriza a ata sobre `trabalha` e a autoridade de minutos. `app/ponto/services/cartorio.py:1383-1394`, `app/ponto/services/cartorio.py:770-790`, `app/ponto/services/cartorio.py:2201-2237`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2255-2297`, `app/escala/services/leitor_celula.py:523-560`.

- O decréscimo simultâneo de dias e minutos exige saída da chave do mapa de previsto. Ata `tipo_dia='folga'` ou `'falta'`, ausência `SUPRIME` ou classificação `fora_vinculo` explicam essa forma. Ata de trabalho com zero minutos conserva a chave. `app/ponto/services/dia_pago.py:399-435`, `app/escala/services/leitor_celula.py:523-530`, `app/ponto/services/fechamento.py:1357-1358`.

- Causas compatíveis incluem `FolgaDia`, mesmo com célula `trabalha=True`, e ciclo intermitente, cuja exceção declara que dia sem batida é folga. O teto temporal altera marcos julgados, sem alterar previsto. Em ciclo fixo, a grade respeita `cel.trabalha` e calcula os minutos antes das batidas. `app/escala/utils.py:1228-1255`, `app/escala/utils.py:1632-1635`, `app/escala/utils.py:1767-1807`, `app/escala/models.py:1216-1245`, `app/ponto/services/cartorio.py:968-993`.

**[nao verificado]** Para determinar a causa individual de 938, faltam a ata de 22/12, ciclo e vínculo, `FolgaDia`, cobertura aprovada/justificativa, batidas apuráveis do turno inteiro e registro da execução da vigia. O horário fornecido é compatível com a vigia, mas não identifica o processo.

## 22/12 18:55 · sessao 0d261a779f58 · POUSO-REGRAVA-NA-SKILL · construtor · origem=Code

RESUMO: verde | proximo: Code confere a prova e encaminha ao opus final | onde: .claude/skills/dinheiro-e-exportacao/SKILL.md:30

**Prova executada:** selo retornou rc 1 com apenas a referência atualizada, acusando a falta dos três nomes novos. Com o parágrafo inserido, retornou rc 0, com 205 nomes preservados e 8 MORDE vermelhos (`bin/tests/test_claude_md_regras_preservadas.sh:68-72,223-224`).

**Mutante:** apagar integralmente o parágrafo POUSO-REGRAVA, mantendo a referência atualizada. [nao verificado]

**Nomes extraídos** (`bin/tests/test_claude_md_regras_preservadas.sh:54-56`):

- `ESPELHO-ONLINE` — existente.
- `L-121` — acrescentado.
- `POUSO-REGRAVA` — acrescentado. [nao verificado]
- `POUSO-REGRAVA-2212-1900` — acrescentado. [nao verificado]

**Diff**

```diff
--- a/.claude/skills/dinheiro-e-exportacao/SKILL.md
+++ b/.claude/skills/dinheiro-e-exportacao/SKILL.md
@@ -27,6 +27,12 @@
      portao (nem o (a) reversao previa nem DIFF antecipado seguram o apply); a lista do que mudou, gerada NO ATO, e o efeito e
      vai ao DP como Pauta DP, sem TXT de reposicao; a volta e o `git revert`. Vale tambem para a exportada SEM linha na
      `GUARDA_COMPETENCIA` (item 2, L-113: a comp 10 pela GUARDA-10-B). A GUARDADA (linha na GUARDA_COMPETENCIA) segue o item 2.
+     POUSO-REGRAVA (corte Ronald POUSO-REGRAVA-2212-1900; e o passo de pouso da L-121, que alcanca a competencia anterior [nao verificado]
+     tambem): todo pouso que muda conta de folha regrava no mesmo marco, por este item 1 e pelo ESPELHO-ONLINE, toda [nao verificado]
+     competencia sem TXT vigente, sem tranca, fora da `GUARDA_COMPETENCIA` e sem holerite publicado em que a conta mudou, [nao verificado]
+     com a lista do que mudou gerada NO ATO, e depois mede a porta dessas competencias. Aval de pouso so deixa competencia [nao verificado]
+     de fora dizendo `corte Ronald` e o custo. Custo escrito: cada pouso de conta carrega a regravacao e a medida da porta, [nao verificado]
+     cerca de 21 min por competencia nas quatro empresas.
   2. COMPETENCIA EXPORTADA (L-092), SO A COM LINHA NA `GUARDA_COMPETENCIA` (`ponto/services/fechamento.py`, cadastrada a
      mao; hoje 09 de 2026 -- aval DINHEIRO-2-x-L113-2511, 25/11; a 10 saiu na GUARDA-10-B): exportada SEM linha recalcula pela L-113 (caminho
      generico, TXT novo substitui e o anterior fica guardado), com DIFF de impacto publicado ANTES de ato de frota e aviso [nao verificado]
--- a/bin/tests/claude_md_regras.ref
+++ b/bin/tests/claude_md_regras.ref
@@ -113,6 +113,7 @@
 L-114
 L-116
 L-117
 L-118
+L-121
 L-123
 L-126
 L-NNN
@@ -159,6 +160,8 @@
 PONTUALIDADE-SO-CONTRA-O-DIA-DECLARADO
 PORTA-EXTRA-E-CONTADOR
 POUSO-EM-COMBOIO [nao verificado]
+POUSO-REGRAVA [nao verificado]
+POUSO-REGRAVA-2212-1900 [nao verificado]
 PRE-APROVADO
 PRE-APROVADO-AMPLIA
 PRE-APROVADOS
```

Conferência byte a byte contra a base confirmou exclusivamente as adições acima. Certificação pelo Code e opus final pendente.

## 22/12 18:51 · sessao c53016a1c744 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | proximo: conferir as guardas por empresa e competencia, gerar reversao e executar o item (2) | onde: app/ponto/services/fechamento.py:1894

O aval é executável pelo escritor existente, desde que as guardas do próprio aval sejam conferidas antes da escrita. O comando isolado não as garante integralmente. `app/ponto/services/fechamento.py:704-710,754-763`.

## 1. Cortes e leis vigentes

**As emendas nomeadas conferem.**

| Corte | Trecho literal decisivo |
|---|---|
| TETO-PAUSA-BATIDA | “A comp 11 NAO se recalcula: ela esta em homologacao com o Gabriel.” `app/docs/CORTES.md:994` |
| GRAVADO-DA-11-OPCAO-A | “para o resto da comp 11 o item (6) segue.” `app/docs/CORTES.md:1225` |
| ULTIMO-DIA V3, item (1) | “Esta obra nao manda recalcular nada; evento recalcula sozinho pela L-113”. `app/docs/CORTES.md:1105` |
| ULTIMO-DIA V3, Proibido | “recalcular competencia por ordem desta obra”. `app/docs/CORTES.md:1112` |
| HOMOLOGA-COMP11 | “diferenca ja conhecida, nao corrigir”, mantendo a lista do DP. `app/docs/CORTES.md:979` |

**Demais disposições examinadas:**

- **PORTA-MEDE-O-MES:** “Proibido: juiz novo, mudar valor, carimbo ou veredito da porta”. Recalcular pelo escritor existente e medir novamente respeita o contrato da medição. `app/docs/CORTES.md:1041-1044`.
- **COMP11-SEM-TRAVA:** “a regra nova vale para todos os meses abertos”. O evento continua autorizado e o novo aval acrescenta o pouso como ocasião de regravação. `app/docs/CORTES.md:793`.
- **GERAR-TXT-NAO-FECHA:** “mudar competencia trancada, holerite publicado do proprio colaborador ou competencia na GUARDA_COMPETENCIA; cron ou lote passar a escrever em mes antigo”. As guardas permanecem obrigatórias. O recálculo manual expressamente autorizado utiliza um comando existente. `app/docs/CORTES.md:969`, `app/ponto/management/commands/recalcular_fechamento.py:6-12`.
- **FOLHA-ESTRATIFICA:** “Proibido: tocar gravado de competencia exportada; reabrir a FOLHA-ONLINE com outro nome.” A regravação operacional cabe na L-121. `app/docs/CORTES.md:792`, `app/docs/LEIS.md:144`.
- **L-092 e L-113:** “A L-113 VENCE FORA DA GUARDA”. A guarda atual contém somente a 09/2026. `app/docs/LEIS.md:127,160-161`, `app/ponto/services/fechamento.py:39-53`.
- **L-121:** “reconstruir pela PORTA as projecoes da competencia NAO exportada”. Sustenta a regravação. `app/docs/LEIS.md:144`.
- **L-124:** “o passado fica FOTO ate fato novo”. O horizonte e o julgamento das células continuam preservados. `app/docs/LEIS.md:147`.
- **OITO-DA-01 V2:** “Proibido: construir ou curar; gravar em banco ou em arquivo de producao”. A proibição pertence àquela leitura. O item (2) constitui autorização específica de produção. `app/docs/CORTES.md:1135`.
- **HE-RETEM-SO-O-COLAB:** “RETEM SO O COLAB, nunca a empresa” refere-se à HE pendente. O degrau seguinte ainda depende de contrato e aval para construção. `app/docs/CORTES.md:782`, `app/docs/LEIS.md:140`.

Os proibidos nominais dos avais 1705 e 1720 pertencem às respectivas ordens já cumpridas. `app/docs/CORTES.md:1214-1216,1224-1227`.

Nenhuma disposição adicional impeditiva foi identificada nos cortes examinados.

## 2. DINHEIRO e cláusula pétrea

**Confere.**

- DINHEIRO 1 autoriza “apply de dinheiro (recalculo, relavratura, cura do motor)” com reversão, exportada intacta e prova de frota. `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-24`.
- ESPELHO-ONLINE determina “mudou o calculo, o numero muda” e “a lista do que mudou, gerada NO ATO”. A lista também deve chegar ao DP. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-29`.
- DINHEIRO 2 e 3 preservam a guarda e o contrato do TXT vigente. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-44`.
- A skill integra a pétrea. O rito exige “MAO UNICA, com opus final completo e `APROVA-DIFF` antes do merge”. O Codex pode construir a alteração em obra nova. `CLAUDE.md:345-356`.

A alteração textual posterior é compatível com a vigência imediata expressamente determinada pelo corte.

## 3. Comportamento do comando

**Atende à regravação da competência inteira pelo universo do escritor.**

“Vazio = a competencia inteira.” `app/ponto/management/commands/recalcular_fechamento.py:96-97,113,130-132`.

| Caso | Comportamento |
|---|---|
| Pessoa aprovada | Regrava os valores e preserva o carimbo. “`status='aprovado'` NAO barra”. `app/ponto/services/fechamento.py:725-728` |
| Holerite publicado | Pode regravar. A guarda do holerite é consultável separadamente. `app/ponto/services/fechamento.py:704-710`, `app/folha/export.py:732-737` |
| Competência trancada | Pode regravar. “nem `exportada`, nem `trancada`, nem `paga`”. `app/ponto/services/fechamento.py:710` |
| Pessoa de outra empresa | Excluída pelo `filter(empresa_id=empresa_id)`. `app/ponto/services/fechamento.py:569-572` |
| Pessoa da empresa sem vínculo de escala na janela | Integra o universo conforme situação e desligamento. A ausência de escala limita a apuração, sem excluir automaticamente o mensal. `app/ponto/services/fechamento.py:569-572,1033-1044` |

**Escritas efetivas:**

- Mensal, inclusive carimbos de atualização, mesmo sem diferença monetária. `app/ponto/services/fechamento.py:1419-1449`.
- DiaPago motor e oráculo. A lavratura executa `delete()` e `bulk_create()`. `app/ponto/services/fechamento.py:1463-1500,1511-1546`, `app/ponto/services/dia_pago.py:394-395`.
- Célula, aprovação e pergunta permanecem sem escrita direta nesse caminho. `app/ponto/services/fechamento.py:846,1401-1406,1419-1500`, anexo 3, seção 2.

A leitura coerente de “onde a conta lida ja mudou” é por empresa × competência, conforme o item (1) e o recálculo integral do item (2). O escritor relavra também o DiaPago, projeção financeira abrangida pela L-121. `app/docs/LEIS.md:144`, `app/ponto/services/fechamento.py:1459-1461`.

**Condições de execução:** consultar entrega, tranca, guarda e holerites, garantindo essas condições durante a escrita. O registro das 18:21 informa “nenhuma na 11, 12 ou 01/2027” quanto a holerites publicados. Estado atual [nao verificado]. `app/docs/RELATO.md:1022`, `app/ponto/services/fechamento.py:1894-1917`.

A reversão precisa ser anterior e incluir mensal e DiaPago. A fotografia JSON do próprio comando é gravada depois do recálculo. Existe instrumento anterior apropriado. `app/ponto/management/commands/recalcular_fechamento.py:130-151`, `bin/snapshot_o263_comp10.py:132-154`.

## 4. Competências 12 e 01/2027

A regra financeira alcança igualmente as três competências abertas. `app/docs/CORTES.md:793`, `app/docs/LEIS.md:144`.

A distinção existente é de alcance automático da medição. “A anterior primeiro”, enquanto estiver sem TXT vigente. Em 22/12, a corrente é 01/2027 e a anterior é 12/2026. A 11 exige medição explícita. `app/docs/CORTES.md:978,1041`, `app/ponto/services/he_pendente_lavrado.py:341-346`.

## 5. Números e citações

| Referência do aval | Conferência |
|---|---|
| Conferência vermelha do 1830 | Confere. `app/docs/RELATO.md:1022`. |
| Censo com 7 bloqueios | Confere, B1–B7 do anexo 3. `app/docs/RELATO.md:1020`. |
| RELATO:4 | Confere, PAREI das 18:26. `app/docs/RELATO.md:4`. |
| DECISAO 1 | Confere com a pergunta sobre alcance da L-121 às competências anteriores, no anexo 4. `app/docs/LEIS.md:144`. |
| 1 pessoa, 92 min | Confere. `app/docs/CORTES.md:1110`. |
| 161 pessoas em 17/12 | Confere. `app/docs/CORTES.md:792`. |
| Atualização da lista às 17:32 | Confere. `app/docs/RELATO.md:1039`. |
| Cerca de 21 min por competência | Confere como custo medido da porta: 21,1 min somando as quatro empresas. Custo conjunto de regravação e medição [nao verificado]. `app/docs/RELATO.md:26`. |

## 6. Fila de redação e execução

- Explicitar na regra do pouso que a competência inteira pode ser regravada quando a conta mudar, incluindo a relavratura de DiaPago. O escritor atual atualiza também linhas cujos minutos permaneceram iguais. `app/ponto/services/fechamento.py:1419-1500`.
- Precisar “sem medir o passado”, pois a ordem exige medir a própria comp 11 depois do apply. `app/docs/CORTES.md:1041,1215`.
- Distinguir o custo da medição do custo adicional da regravação. `app/docs/CORTES.md:1040,1045`.
- No degrau seguinte, considerar que o contador atual pertence à competência inteira. A proposta pode ser elaborada em somente leitura, com teto, preservando a decisão de construção para outro aval. `app/docs/CORTES.md:1042,1236`, `CLAUDE.md:277-281`.

**Verde para a ordem**, com conferência das guardas exigidas e reversão anterior à execução. O resultado efetivo de produção permanece [nao verificado]. [nao verificado]

## 22/12 18:31 · sessao 54c383b42a5e · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: registrar a lacuna de teste e seguir o aval | onde: app/core/tests/test_tela_do_colab_navegador_chromium.py:325

## 1. BLOQUEIA da volta 1 — fechado

Considerando o aceite dos termos bem-sucedido e os seguintes resultados do POST de conclusão:

| Resultado | Tela e mensagem | Segundo toque |
|---|---|---|
| 200, `ok:true` | Etapa 6, «Tudo pronto!». Redireciona após 1,5 segundo. | Botão da etapa 5 deixa de estar visível. |
| 200, `ok:false` | Permanece na etapa 5, com mensagem de erro. | Repete aceite e conclusão. |
| 403 | Mesmo comportamento de erro. | Nova tentativa. |
| 500 com HTML | Mesmo comportamento de erro. | Nova tentativa. |
| 302 para login, seguido de 200 com HTML | A leitura do JSON lança exceção. Permanece na etapa 5. | Se a sessão continuar vencida, falha novamente, já no aceite. |
| Rede fora | Permanece na etapa 5, com mensagem de erro. | Nova tentativa quando houver conexão. |

Fundamento para todos os ramos: `app/templates/core/onboarding.html:316-338`.

A mensagem é «Não foi possível concluir. Tente novamente.», exibida por seis segundos. O botão permanece habilitado durante o erro. A navegação exige sucesso HTTP e `ok === true`. `app/templates/core/onboarding.html:151-155,310-312,327-338`

O produtor real grava `onboarding_completo=True` antes de devolver `ok:true`. `app/core/views.py:486-488`

## 2. Outro caminho de retorno

O **Configurar depois** conserva a validação exclusivamente pelo status HTTP. `app/templates/core/onboarding.html:125-129`

- No sucesso real, a conclusão grava a flag e Bater ponto prossegue. `app/core/views.py:487-488`, `app/ponto/views.py:263-281`
- Em 403, 500 ou falha de rede, recarrega o primeiro acesso. `app/templates/core/onboarding.html:126-129`
- Com sessão vencida e login devolvendo HTML 200, tenta navegar para Bater ponto, cuja proteção exige autenticação. `app/core/views.py:42-76,469-471`, `app/ponto/views.py:262-265`
- Um retorno 200 com `ok:false` causaria nova ida ao primeiro acesso se a flag continuasse falsa. Produtor real desse retorno na conclusão [nao verificado]. `app/core/views.py:471-488`

Outro ciclo entre Bater ponto e primeiro acesso com produtor real [nao verificado].

## 3. Delta e repetição do aceite

As alterações do delta apresentado correspondem à validação da conclusão, à mensagem de erro e ao acréscimo do teste de recuperação. `app/templates/core/onboarding.html:324-338`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:307-403`

Dois aceites sequenciais atualizam o mesmo colaborador, sobrescrevendo a data do aceite e a versão vigente. O escritor salva campos específicos. Essa operação já existia na base, conforme o diff fornecido. `app/core/views.py:1098-1110`, `app/colaboradores/services/colaborador.py:126-137`

Duplicação de registros ou corrupção decorrente dessas duas tentativas [nao verificado].

## 4. Aval

| Item | Resultado por leitura |
|---|---|
| (1) | Ícone retirado das duas telas. Confirmação legítima e link do fio preservados. `app/templates/core/dashboard_colaborador.html:109-121`, `app/templates/core/dashboard_colaborador_v2.html:53-65`, `app/templates/chamados/meu_atendimento.html:6-32`, `app/templates/chamados/fio_colaborador.html:19` |
| (2) | Trava, texto Enviando, liberação pelo histórico e recuperação de exceção síncrona presentes. `app/templates/chamados/meu_atendimento.html:505-542` |
| (3) | Origem transportada pelas duas rotas. Destino validado e utilizado nas duas conclusões bem-sucedidas. `app/ponto/urls.py:11-12`, `app/ponto/views.py:264-265`, `app/core/views.py:444-465`, `app/templates/core/onboarding.html:125-129,331-332` |
| (4) | Asserções dos quatro comportamentos presentes. `app/core/tests/test_tela_do_colab_navegador.py:35-94`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:192-243,299-305` |

Os PROIBIDOS estão preservados nos trechos conferidos frente ao diff apresentado. `app/templates/core/onboarding.html:160,226,274`, `app/templates/ponto/bater_ponto_v2.html:366`, `app/static/sw.js:33-36`, `app/chamados/views.py:1318`, `app/chamados/views_regularizacao.py:19-30`

## 5. Teste acrescentado na volta 2 [nao verificado]

Os casos 403 e 200 falso detectam a retirada da respectiva validação. O caso de rede isoladamente já encontrava o `catch` anterior, embora a mensagem tenha mudado. `app/core/tests/test_tela_do_colab_navegador_chromium.py:325-329,390-403`, `app/templates/core/onboarding.html:327-337`

O teste usa a view e o template efetivos, executa seu handler e controla os temporizadores. As duas tentativas são sequenciais. `app/core/tests/test_tela_do_colab_navegador_chromium.py:314-323,351-379`

**FILA 1 — Cobertura da sessão vencida.** Falta o caso 200 com HTML decorrente do redirecionamento para login. O produtor real é a conclusão protegida por autenticação e a view de login que renderiza HTML. A segunda tentativa do teste recebe sucesso simulado, independentemente do estado da sessão. `app/core/views.py:42-76,469-471`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:325-348`

A comparação independente dos hashes, a execução RED/VERDE, o cumprimento da ordem FOCO, o deploy e os smokes no Safari e computador permanecem [nao verificado]. A fila anterior permanece registrada no x_4. [nao verificado]

## 22/12 18:25 · sessao d7b6c8dba5bc · O121 · censo · origem=Code

RESUMO: bloqueia 7 | fila 4 | proximo: fechar os bloqueios de concorrencia, lavratura e consumidores antes do construtor | onde: app/ponto/services/fechamento.py:1120

Censo da O121, fatia 4/4. As referências dos trechos alterados pelo anexo 3 indicam as linhas propostas no diff. A aplicação física do patch e sua execução estão [nao verificado].

O aval confere com a ENTRADA-DE-OBRA, itens (4) e (5), e declara expressamente a exceção ao item (2). O recorte é de duas voltas, com preservação da autoridade do dinheiro e do turno. `CLAUDE.md:255-285`, `app/docs/CORTES.md:1232-1240`, anexo 1.

## 1. TRAVA

A trava atual do Gerar TXT é da **empresa inteira**, inclusive entre competências distintas. É um `select_for_update(no_key=True)` mantido até o fim da transação do POST. O clique atual toma Empresa, enquanto o escritor mensal toma Colaborador por sua própria iniciativa somente no ramo da GUARDA_COMPETENCIA. `app/folha/views.py:126-175`, `app/folha/export.py:599-618`, `app/ponto/services/fechamento.py:1120-1152`.

### Inventário dos escritores concorrentes

| Produtor real | Trava | Efeito possível durante o clique |
|---|---|---|
| Botão Recalcular e comando `recalcular_fechamento` | Na competência aberta, somente as travas das linhas escritas | Sobrescrever mensal e DiaPago com uma apuração anterior à entrega. `app/ponto/views.py:1278`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/services/fechamento.py:1211-1214` |
| Evento de batida e efeito mensal de célula, com `serializar=True` | Empresa → Colaborador, antes da derivação | O efeito financeiro espera a entrega e relê os insumos. `app/ponto/registro_batida.py:267-277`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2325-2345` |
| Decisão humana de HE | Colaborador no ato. Recálculo posterior sem `serializar=True` | Decisão e mensal podem mudar entre classificação e registro do TXT. `app/ponto/portas/he.py:151-167`, `:214`, `:249-250` |
| Revogação da recusa automática de HE | Colaborador, linha de DecisaoHE e retrato HE. Empresa apenas na competência guardada | Relavra mensal e diária no próprio ato, concorrendo com a entrega da competência aberta. `app/ponto/portas/he.py:151-167`, `:501-550` |
| Consumidor financeiro do EventoCelula de regeneração | Linha do EventoCelula | Deriva e grava sem adquirir Empresa ou Colaborador na competência aberta. `app/chamados/reconciliador.py:1744-1766` |
| Cartório diário | Empresa → Colaborador, com releitura | Serializado com a entrega. `app/ponto/management/commands/processar_cartorio.py:69-71`, `app/ponto/services/cartorio.py:1064-1102` |
| Cartório unitário chamado por ato que já tomou Colaborador | Colaborador. Pode adiar a lavra que exige Empresa | A lavra ordinária ainda pode escrever durante o clique. `app/ponto/services/cartorio.py:2444-2470`, `:2486-2508` |
| Cron `gerar_celulas` | Atomic e travas das linhas criadas ou atualizadas | Nasce célula ausente ou completa DNA depois de a apuração do clique carregar as células. O mensal decorrente vem posteriormente. `app/ponto/management/commands/gerar_celulas.py:337-354`, `app/ponto/portas/celula.py:1451-1494` |
| Regeneração ordinária por cadastro ou pelo cron de hoje | Empresa → Colaborador somente quando há cobrança viva. Demais casos usam as travas das escritas | Pode mudar DNA, trabalha e vínculo gerador depois da carga do clique. `app/ponto/management/commands/gerar_celulas.py:303-326`, `app/ponto/portas/celula.py:248-282`, `:345-356` |
| Regeneração futura por cadastro | Travas das linhas CelulaDia | Pode mudar o previsto da competência corrente durante a apuração. `app/ponto/services/cadastro_futuro.py:8-31`, `:37-65` |
| Edição ordinária de célula e permuta | Colaborador e linhas de célula | Podem modificar o previsto e a elegibilidade durante o clique. `app/ponto/portas/celula.py:728-758`, `:862-886`, `:1150-1180` |
| Correção pelo Plano de Folgas | Empresa → Colaborador | Serializada, inclusive sua conclusão financeira. `app/escala/views_plano_folgas.py:115-123`, `:154`, `:214`, `app/escala/folgas.py:833-843` |
| Atos avulsos do anexo 3 | Empresa → Colaborador | Flip, Resolver horário, Trabalhou, justificativa individual, feriado vira trabalho, folga avulsa e troca de calendário passam a respeitar a ordem comum. Anexo 3, `app/ponto/services/flip_batida.py:21`, `app/ponto/services/veredito_celula.py:265-297`, `:508-538`, `app/ponto/services/justificativa.py:301-328`, `app/ponto/portas/celula.py:752-775`, `app/ponto/services/declarar_dia.py:194-222`, `app/colaboradores/services/vinculo.py:487-510` |
| Cron `lavrar_foto_folgas`, com o anexo 3 | Empresa → Colaborador → vínculo | O caminho aditivo reconfere a guarda sob as travas. Anexo 3, `app/escala/folgas.py:260-284`, `app/escala/management/commands/lavrar_foto_folgas.py:162-169` |
| REGEN-EM-EXPORTADA e restauração humana C13 | Empresa → Colaborador, seguidas pelas travas próprias | Compartilham a trava da entrega. `app/ponto/portas/regen_exportada.py:124-152`, `app/ponto/services/par_relampago_na_lista.py:176-184` |
| Invalidação de previsto e de fechamento | Update da linha mensal. Pode herdar travas do chamador | Pode apagar `previsto_em` ou `derivado_em` logo após a consolidação, ou ter sua invalidação sobrescrita pelo clique. Anexo 3, `app/ponto/services/fechamento.py:2095-2112`, base `app/ponto/services/fechamento.py:2036-2094` |
| Aprovar, reabrir e trancar | Travas das escritas correspondentes | Carimbo ou estado da competência pode mudar entre a leitura e o registro do arquivo. `app/ponto/services/fechamento.py:1635-1689`, `:1773-1825` |

**BLOQUEIA B1 — escritor mensal concorrente.** Caso concreto de intercalação, tendo col43 como exemplo do anexo 1:

1. O botão Recalcular ou o consumidor financeiro do outbox deriva a conta antes da entrega.
2. O Gerar TXT consolida a conta de 481,8 min e registra o arquivo.
3. O outro escritor termina sua lavratura com a derivação anterior.
4. O mensal e o DiaPago passam a representar aquela derivação. Se `_exportadas` foi consultado antes da entrega, também falta a Pauta DP correspondente.

A ordem é permitida porque a leitura dos insumos e `_exportadas` antecede a transação individual, e a aquisição das travas comuns está restrita à guarda. A ocorrência dessa corrida em col43 em produção está [nao verificado]. `app/ponto/services/fechamento.py:760-763`, `:881-889`, `:1004-1008`, `:1118-1152`, `:1419-1500`, `:1561-1562`.

**BLOQUEIA B2 — célula concorrente e ordem inversa das travas.** O cron das 05:50 pode criar ou enriquecer a célula depois da carga do Gerar TXT. A regeneração ordinária também pode alterar o DNA enquanto a empresa está travada, nos casos sem cobrança viva. Saem rubricas calculadas com uma versão da célula e fica gravada outra versão do fato. `app/config/crons.py:467`, `app/ponto/services/fechamento.py:846`, `app/ponto/portas/celula.py:268-282`, `:1465-1494`.

Há risco de deadlock ao acrescentar a trava de Colaborador ao clique:

- Gerar TXT segura Empresa e espera Colaborador.
- Uma validação legada segura Colaborador pelo plantio, aceita a declaração de folga e entra na regeneração que exige Empresa quando existe cobrança viva.
- Cada transação espera a outra.

O produtor consta também da árvore com a fatia 1 aplicada. `app/chamados/services/validacao.py:757-760`, `app/chamados/services/materializacao.py:2360-2366`, anexo 3, `app/ponto/services/declarar_dia.py:194-222`, `app/ponto/portas/celula.py:296-305`.

A ordem Empresa → colaboradores por PK crescente já existe e aceita um conjunto de pessoas. Segurar 250 colaboradores amplia a contenção. A duração e a ocorrência efetiva de deadlock estão [nao verificado]. `app/chamados/models.py:3277-3306`.

### Escritores extraordinários

**FILA F1.** Há ainda comandos de backfill, restauração e correção pontual, com travas próprias de linhas ou sem trava comum:

- `DiaPago.retratar_exportada` e `apurar_furo_da_exportada`. Podem modificar grade, ajuste ou furo da diária recém-lavrada. `app/ponto/services/dia_pago.py:545-550`, `:618-629`, `:759-763`.
- `restaurar_fechamento`, reversão de DNA e backfill de insumos. Podem repor valores ou insumos anteriores. `app/ponto/services/fechamento.py:1753-1765`, `app/ponto/portas/celula.py:1354-1367`, `:1856-1874`.
- Restaurações por instrumentos de produção que apagam e recriam diárias. `bin/restore_o263_comp10.py:159-168`, `bin/restore_relavratura_10_2026.py:83-86`.

São caminhos de manutenção extraordinária. Sua execução simultânea em produção está [nao verificado].

## 2. EFEITO POR SINAL

A escrita mensal em competência aberta usa `get_or_create` e depois `QuerySet.update`. A primeira criação passa pelo `save()` do modelo. A atualização financeira posterior não emite `post_save`. `app/ponto/services/fechamento.py:1211-1214`, `:1419-1448`, `app/ponto/models.py:497-508`.

| Efeito | Escrita e consequência do rollback |
|---|---|
| Mensal | Valores derivados, previsto e `derivado_em`. Desfeitos pelo rollback externo. `app/ponto/services/fechamento.py:1419-1448` |
| DiaPago motor | Substituição da lavratura, incluindo linha de ajuste. Desfeita junto do mensal. `app/ponto/services/dia_pago.py:367-395` |
| DiaPago oráculo | Segunda versão, em savepoint próprio. Tratamento da falha no item 6. `app/ponto/services/fechamento.py:1511-1560` |
| CelulaDia | O recálculo consome células e atas. As escritas de julgamento pertencem ao cartório e à porta da célula. `app/ponto/services/fechamento.py:846`, `:1000-1008`, `app/ponto/portas/celula.py:1557-1577` |
| Pauta DP | Havendo TXT na consulta inicial e movimento financeiro, publica cabeça, filhas, trilha e ContadorPauta no atomic da lavratura. Tudo volta no rollback. `app/ponto/services/fechamento.py:619-630`, `:1200-1210`, `:1561-1562`, `app/chamados/services/passivo_validado.py:256-263`, `app/pautas/services.py:203-212`, `:400-415` |
| Aviso ao DP na primeira emissão | A Pauta automática acima depende de `_exportadas`. Portanto, inexiste nesse ramo do escritor enquanto a empresa está sem TXT. `app/ponto/services/fechamento.py:1200-1210` |
| Aprovação, trilha de emissão e TXT | Escritas explícitas da view, sujeitas ao atomic externo. `app/folha/views.py:235-300` |
| Vigia do TXT | Cron posterior, que consulta o acervo e o gravado. `app/config/crons.py:1734-1736`, `app/folha/services/vigia_txt.py:207-244` |

A busca pelos registros de receivers não encontrou assinaturas de `FechamentoMensal`, `DiaPago` ou `CelulaDia` que disparem esses efeitos. Os receivers relevantes de ponto escutam Batida, Ausencia, Justificativa e EscalaColaborador. `app/ponto/signals.py:84-114`, `:167-197`, `:314-323`, `app/escala/signals.py:137-148`. Receivers ou triggers externos à cópia [nao verificado].

O `on_commit` que agenda mensal pertence ao evento de origem, e a emissão de EventoCelula pertence à escrita da célula. O recálculo mensal, por si, não percorre esses caminhos. `app/ponto/services/fechamento.py:2256-2301`, `app/ponto/portas/celula.py:1557-1577`.

Logs Python podem permanecer mesmo com rollback. A trilha de auditoria no banco é best-effort em `registrar_log`, que captura exceções. `app/ponto/services/fechamento.py:1551-1558`, `app/core/auditoria.py:17-27`.

**BLOQUEIA B7 — atualização da lista de homologação da comp 11.** O corte manda atualizar o arquivo do DP quando a nova lavratura altera os minutos. O escritor financeiro atual não possui esse consumidor no ramo aberto. O produtor identificado da lista é o procedimento de homologação documentado, cujo artefato fica em `logs/REV1-REVERSAO-11-12/arquivo_dp`. O mecanismo executável de atualização pelo clique está [nao verificado]. `app/docs/CORTES.md:978`, `:1224`, `app/ponto/services/fechamento.py:1200`, `:1561`.

Esse efeito precisa ter caminho definido, inclusive para uma emissão desfeita. A Pauta DP automática da competência exportada tem outro contrato. `app/chamados/services/passivo_validado.py:168-215`.

## 3. O QUE LEEM DEPOIS DA MUDANÇA

### Aprovação

**BLOQUEIA B3 — carimbo e guardas concorrentes.**

Hoje a view calcula a conta online, carrega `abertos_gravados` e classifica. O `classificar_export` usa essa cópia gravada para produzir a trava `turno_aberto`, e a aprovação exige também que a pessoa já possua mensal. `app/folha/views.py:203-243`, `app/folha/export.py:945-965`.

Dois casos demonstram o problema:

| Antes do clique | Conta que será gravada | Aprovação usando o mapa antigo |
|---|---|---|
| 0 turnos abertos | 1 turno aberto | Aprova indevidamente |
| 3 turnos abertos | 0 turnos abertos | Conserva indevidamente a recusa |

O teste existente comprova precisamente os dois sentidos, inclusive a pessoa sem mensal. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:14-62`.

O carimbo da primeira entrega precisa ler `turnos_abertos` do objeto que será persistido. A lista `entra` permanece a autoridade do universo e as demais travas da aprovação permanecem vigentes. `app/folha/export.py:873`, `:937-965`, anexo 1, emenda (3).

Há outra corrida concreta. O botão Aprovar a competência chama `aprovar_lote` e depois `trancar_periodo`, sem travar Empresa. Pode estabelecer a tranca depois da conferência inicial do Gerar TXT e antes da sua escrita financeira. `app/ponto/views.py:1385-1393`, `app/ponto/services/fechamento.py:1773-1802`.

A própria guarda geral cobre setembro nas empresas exportadas. A proibição da 09 inteira do novo aval exige excluir também a empresa sem TXT daquela competência. `app/ponto/services/fechamento.py:39-53`, `:1934-1946`, anexo 1.

### Medição e retenção

**BLOQUEIA B5 — cobertura da testemunha sobre quem efetivamente sai.**

A medição atual percorre `classificar_export` sobre os mensais gravados, enquanto o clique classifica os mensais calculados ao vivo. `app/folha/porta_export.py:532-554`, `app/folha/views.py:203-210`, `app/folha/export.py:901-906`.

Caso concreto permitido pelo produtor:

- Uma pessoa fica fora da medição porque o mensal antigo tem zero horas e a autoridade do cadastro acusa `cadastro_zero`.
- A conta atual do clique possui horas emitíveis e passa pela classificação.
- O carimbo verde anterior jamais examinou as testemunhas daquela pessoa. [nao verificado]

`app/folha/export.py:1028-1098`, `app/folha/porta_export.py:532-545`.

Além disso, o comando do contador ignora empresas cuja classificação levanta `ValueError` e colaboradores desaparecidos no percurso, podendo publicar um escalar apesar da cobertura incompleta. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51-76`.

A nova composição precisa comprovar a cobertura dos elegíveis, conservar os detalhes das contradições individuais e distinguir a composição nova da antiga. O carimbo atual guarda um contador escalar de cartão × TXT e listas de diferenças, sem os dois valores de todas as pessoas examinadas. A testemunha do builder guarda apenas o ID. `app/folha/porta_export.py:548-591`, `:693-780`, `:793-820`.

Logo, o construtor precisa resolver a seguinte dependência antes de usar simplesmente um carimbo positivo como autorização. A evidência da medição tem de responder pela conta e universo que efetivamente serão publicados. Os dois números da contradição de builder, por si só, estão [nao verificado]. [nao verificado]

### Gate, placar, vigia e PODE-EMITIR

**FILA F2.**

| Consumidor | Consequência |
|---|---|
| Gate de cobrança | Item 3 continua exigindo `cartao_x_txt = 0`. Pode continuar vermelho enquanto houver gravado atrasado fora da emissão. `app/core/gate_cobranca.py:76-77` |
| Coletor do gate | A função menciona `bin/gate_cobranca.sh`, mas a busca na cópia não encontrou esse script. Coletor efetivamente instalado [nao verificado]. `app/core/gate_cobranca.py:95-96` |
| Placar | Executa o contador por competência e publica esperado zero. Conserva a utilidade diagnóstica. `bin/placar_code.sh:330-332` |
| PODE-EMITIR | A publicação deve empregar o novo veredito impeditivo de medida, com retenções nominais. Os registros antigos preservam sua interpretação. `app/docs/RELATO.md:20-28`, `app/docs/CORTES.md:1216`, `app/folha/porta_export.py:1356-1407` |

O vigia exige uma adaptação dentro do **B5**. Ele recompõe o TXT pelo gravado e pela classificação vigente. Uma pessoa retida por contradição real, cujo mensal antigo permanece intacto, pode reaparecer nessa recomposição se o novo motivo estiver disponível somente antes do primeiro TXT. O arquivo pode divergir imediatamente por composição do universo. `app/folha/services/vigia_txt.py:225-265`, `app/folha/export.py:743-791`.

## 4. SEGUNDO GERAR TXT COM GRAVADO ATRASADO

**FILA F3 — saldo expressamente excluído pelo aval.**

Hoje o fluxo é este.

1. Adquire a trava Empresa e consulta o carimbo do dia. `app/folha/views.py:162-166`.
2. Se o carimbo está divergente, recusa a empresa. Se está ausente ou falhou, pede nova medição. `app/folha/porta_export.py:1394-1406`, `:1448-1462`.
3. Se está pronto, deriva novamente a conta online, classifica e aprova usando os turnos abertos gravados. `app/folha/views.py:203-243`.
4. Monta o TXT com a conta online. Os valores financeiros do mensal continuam anteriores. `app/folha/views.py:257-260`.
5. Registra outro arquivo com `reexportacao=True`, guardando o anterior. O mais recente passa a ser o vigente. `app/folha/models.py:134-137`, `:174-188`.
6. Se o arquivo divergir do que o gravado montaria, o vigia posterior aponta a diferença. `app/folha/services/vigia_txt.py:231-265`.

Após o anexo 3, atos humanos individuais em competência entregue podem relavrar mensal e diária com aviso DP. Isso diminui determinadas ocorrências de gravado atrasado, preservando a possibilidade de existência do saldo. Anexo 3, `app/ponto/services/fechamento.py:2316-2346`.

**Registro do saldo na O121:** segundo TXT com defasagem do gravado e repercussão na aprovação e no vigia. Quantidade atual de pessoas e minutos afetados [nao verificado].

## 5. OS 30 SEGUNDOS

**FILA F4 — medição do item (a), reservada à sessão.**

| Camada | Configuração encontrada |
|---|---|
| Rota | `/exportar/gerar/`, servida pela UI. `app/folha/urls.py:21`, `Caddyfile:8-10` |
| Gunicorn UI | 5 workers, `gthread`, 4 threads por worker, `timeout=30`, `graceful_timeout=30`. `app/gunicorn.conf.py:17-22` |
| Proxy | Caddy, sem timeout de resposta explícito nesse bloco. `Caddyfile:7-18` |
| Banco | PostgreSQL tenant-aware, sem `statement_timeout` ou `lock_timeout` configurados no bloco DATABASES. `app/config/settings/saas.py:83-92` |

O `timeout=30` do Gunicorn `gthread` é um timeout de silêncio do worker. Um limite efetivo de 30 segundos por requisição está [nao verificado]. Tempos efetivos do proxy, do banco e de espera por locks na instalação em produção [nao verificado].

O corte dos 20 segundos é um critério de tempo do clique. A cópia agenda a medição em `on_commit`, e a espera pela trava da medição ocorre no processo do selo, com prazo de assunção de 300 segundos. `app/docs/CORTES.md:1046`, `app/folha/porta_export.py:921`, `:1448-1462`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:208-210`.

Se uma exceção atravessar o atomic do POST antes do commit, o banco desfaz suas escritas. Se a conexão HTTP se perder isoladamente, a conclusão do processamento e do commit depende do comportamento do servidor. O rollback causado por um timeout real da instalação está [nao verificado]. `app/folha/views.py:126`, `:175`.

## 6. UMA DERIVAÇÃO SÓ

**BLOQUEIA B4 — contrato do retorno e da escrita seletiva.**

A combinação `somente_leitura=False, retornar_objeto=True` hoje devolve **um inteiro**, a quantidade de colaboradores processados. O mapa de objetos só é preenchido pelo ramo de leitura. `app/ponto/services/fechamento.py:654-689`, `:1387-1391`, `:1620-1623`.

Também não basta escrever os objetos retornados pelo modo leitura. A lavratura diária depende dos períodos, partições, regência, mapas diários de faltas, atrasos, créditos, previsto, realizado e furos que o escritor conserva durante a derivação. `app/ponto/services/fechamento.py:1463-1500`.

A ordem com

[truncado em 20000 de 25996 caracteres]

## 22/12 18:20 · sessao 0fd4e0e4ba2a · O121 · verificador · origem=Code

RESUMO: vermelho | proximo: esclarecer a guarda do holerite publicado antes do construtor | onde: app/docs/CORTES.md:968

**1. Divergência de fundo**

O aval manda gravar todos os elegíveis, mas a O121 preserva a guarda do holerite publicado do próprio colaborador. Existe teste demonstrando que pode haver holerite publicado sem TXT vigente. É preciso decidir expressamente o tratamento desse caso na primeira emissão. Ocorrência atual em produção [nao verificado]. `app/docs/BACKLOG.md:1413`, `app/folha/tests/test_raiz_disputa_col476.py:301`.

As demais regras conferem:

- L-092, L-095, L-113, L-117 e DINHEIRO 1–3 permitem o desenho pelo escritor existente, respeitada a guarda. `app/docs/LEIS.md:115,127,140,160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:20-43`.
- A exceção ao mínimo de 10 colaboradores é expressa. A estratificação continua exigível. `CLAUDE.md:263-269`.

**2. Sete emendas conferidas**

| Corte | Referência |
|---|---|
| O1 COERENCIA-PORTAO (4) | `app/docs/BACKLOG.md:1441` |
| PORTA-MEDE-O-MES | `app/docs/CORTES.md:1038-1046` |
| GERAR-TXT-NAO-FECHA | `app/docs/CORTES.md:960-968` |
| HE-RETEM-SO-O-COLAB | `app/docs/CORTES.md:781` |
| COMP11-SEM-TRAVA | `app/docs/CORTES.md:792` |
| TETO-PAUSA-BATIDA | `app/docs/CORTES.md:993,1224` |
| FOLHA-ESTRATIFICA | `app/docs/CORTES.md:791` |

**7/7 existentes, com disposições vigentes.** A FOLHA-ONLINE permanece encerrada. `app/docs/BACKLOG.md:2648-2649`.

- Seis colaboradores e **917,4 min** de movimentos absolutos. Corrigir os 917 min para a precisão registrada. Os valores de col43 e col924 conferem integralmente. `app/docs/RELATO.md:1027`.
- Nove arquivos, dez módulos e duas voltas conferem como estimativa. `app/docs/RELATO.md:1019`.
- A quarta fatia é compatível com as três registradas na O121. `app/docs/BACKLOG.md:1413-1415`.

**3. Pronto e Proibido**

Os oito casos de ACEITE conferem com o dossiê apresentado. Execução [nao verificado].

A atomicidade é coerente com o contrato. O código atual exige cura porque aprova antes de validar o layout. `app/folha/views.py:235-278`.

O teto de 20 s da espera da porta permanece, juntamente com os 30 s do servidor. O custo efetivo da nova gravação [nao verificado]. `app/docs/CORTES.md:1046`, `app/folha/porta_export.py:1452`.

A exclusão da 09 e o DIFF das três competências são compatíveis com o escopo. `app/docs/LEIS.md:161`.

**4. Ordem**

Censo antes do construtor, cópia sobre a O121 e pouso posterior à primeira fatia cabem na ordem viva. O grupo (b) da DIA já pousou. `app/docs/BACKLOG.md:8-10,1938`, `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

A correção da guarda do holerite requer resposta no chat antes do construtor. `app/docs/CORTES.md:968`, `CLAUDE.md:170-171`.

## 22/12 17:57 · sessao ef5086633dc7 · TELA-DO-COLAB-NAVEGADOR-V2 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e mutantes | onde: app/templates/core/onboarding.html:327

**BLOQUEIA 1 — Cura aplicada.** A etapa 6 e a navegação exigem sucesso HTTP e `ok: true`. Em caso de falha, a etapa 5 apresenta “Não foi possível concluir. Tente novamente.” (`app/templates/core/onboarding.html:324-337`).

O aceite repetido é operacionalmente seguro por leitura do escritor. Atualiza os campos existentes, incluindo o horário do novo aceite. A execução no servidor permanece [nao verificado]. (`app/core/views.py:1106-1108`, `app/colaboradores/services/colaborador.py:126-137`).

**RED previsto**

- HTTP 500, 403 e 200 com `ok: false` violam a asserção de ausência de navegação.
- Rede fora já era tratada pelo `catch` da base. O RED previsto exige a mensagem orientando nova tentativa.

Os quatro casos verificam também a etapa exibida, o botão habilitado e a segunda tentativa. (`app/core/tests/test_tela_do_colab_navegador_chromium.py:325-403`).

**Mutantes**

| Mutante | Patch em `app/templates/core/onboarding.html:327-329` | Asserção esperada |
|---|---|---|
| M5 | Remover `!conclusao.ok \|\|` | 403, teste linha 392 | [nao verificado]
| M6 | Manter somente `!conclusao.ok` | 200 com `ok: false`, linha 392 |
| M7 | Remover o `return` após `mostrarErro` | 403, linha 392 |

**Verificação:** sintaxe Python conferida. As tentativas de execução antes e depois da cura foram interrompidas pela ausência de `django.core` (`app/manage.py:11`). RED por asserção, VERDE e mutantes executados [nao verificado].

LEI-AKITA: origem=app/templates/core/onboarding.html:324, testemunha=app/core/views.py:487-488, RED=app/core/tests/test_tela_do_colab_navegador_chromium.py:307, quem-mais-le=Configurar depois (app/templates/core/onboarding.html:125-129), juizes novos=0, padrao=fonte unica (app/docs/GLOSSARIO.md:11)

## 22/12 17:52 · sessao 5ad95cc77ee0 · TELA-DO-COLAB-NAVEGADOR-V2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 7 | proximo: corrigir o retorno do primeiro acesso quando a conclusão falha | onde: app/templates/core/onboarding.html:324

## 1. Cumprimento do aval

| Item | Código conferido | Teste | [nao verificado]
|---|---|---|
| (1) Retirar Confirmar Batidas | `app/templates/core/dashboard_colaborador_v2.html:53-65`, `app/templates/core/dashboard_colaborador.html:109-121` | `app/core/tests/test_tela_do_colab_navegador.py:35-55` |
| (2) Travar resposta e liberar no histórico | `app/templates/chamados/meu_atendimento.html:505-542` | `app/core/tests/test_tela_do_colab_navegador_chromium.py:93-206` |
| (3) Retornar ao Bater ponto | Atendido no caminho de sucesso. Falha no caminho de erro descrita abaixo. `app/ponto/views.py:263-265`, `app/core/views.py:444-465`, `app/templates/core/onboarding.html:125-129,324-328` | `app/core/tests/test_tela_do_colab_navegador.py:57-94`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:245-305` |
| (4) RED e VERDE | Asserções presentes para os quatro comportamentos. `app/core/tests/test_tela_do_colab_navegador.py:35-94`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:192-243,299-305` | Execução antes e depois [nao verificado]. |

A confirmação legítima continua disponível no Meu Atendimento, pela consulta dos lotes pendentes e pelos formulários de confirmação e recusa. `app/chamados/views.py:656-659`, `app/templates/chamados/meu_atendimento.html:6-32`

**PROIBIDOS.** O diff fornecido é compatível com a preservação das seguintes portas.

- Câmera, selfie e GPS. `app/templates/core/onboarding.html:160,226,274`
- Service worker e envio da batida. `app/static/sw.js:33-36`, `app/static/pwa.js:153`, `app/templates/ponto/bater_ponto_v2.html:366`
- Escritor da resposta. `app/chamados/views.py:1318`, `app/chamados/services/disputa_emissao.py:1733-1740`
- Permissão da supervisão. `app/chamados/views_regularizacao.py:19-30`

A cópia não contém metadados Git. A comparação independente entre os dois hashes e a integridade integral do diff ficam [nao verificado].

## 2. Outra tela com o link de 404

Para o colaborador comum, a outra ocorrência no fio exige previamente perfil de gestor. A tela de edição também exige a guarda da supervisão. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:38-41,693-699`, `app/chamados/views_regularizacao.py:64-68`

**FILA 1 — Defeito anterior à obra.** Um gestor com competência exclusivamente de DP consegue abrir o fio e encontra o link que pode devolver 404 por falta de competência de supervisão. Produtor real identificado no fio. Sua preservação está expressamente contemplada no aval. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:696-698`, `app/chamados/utils.py:52-65`, `app/chamados/views_regularizacao.py:19-30`

## 3. Caminhos da trava

| Caminho | Resultado por leitura |
|---|---|
| Submit nativo | Trava no listener do formulário. `app/templates/chamados/meu_atendimento.html:527-529` |
| `requestSubmit()` | Chega ao mesmo listener após as confirmações. `app/templates/chamados/meu_atendimento.html:269,494,527-529` |
| `f.submit()` | Passa pela função substituída, que impede a segunda chamada. `app/templates/chamados/meu_atendimento.html:530-538` |
| Diálogo de escape | O primeiro submit é cancelado. O aceite chama `f.submit()`. `app/templates/core/_dialogo.html:240-243` |
| Hora por extenso | Interceptação na captura, antes da trava. `app/templates/chamados/meu_atendimento.html:254-271` |
| Hora implausível | Duas confirmações antes da submissão definitiva. `app/templates/chamados/meu_atendimento.html:477-497` |

A validação nativa anterior ao evento submit e o cancelamento das confirmações deixam o botão habilitado. O caminho programático que lança exceção libera a trava pelo `catch`. `app/templates/chamados/meu_atendimento.html:266-271,487-497,527-538`

**FILA 2 — Recuperação incompleta da trava.** Se o navegador interromper a navegação mantendo o documento atual, ou um listener posterior cancelar o evento, a trava permanece. O código libera apenas por exceção síncrona de `f.submit()` ou pelo tratamento de `pageshow`. O formulário nativo é o produtor real. Uma ocorrência concreta desses cancelamentos no aparelho está [nao verificado]. `app/templates/chamados/meu_atendimento.html:511-542`

Uma resposta CSRF 403 possui página de erro própria para navegação, com saída para a tela inicial. O comportamento após erro de rede e retorno pelo histórico depende do navegador. `app/core/views.py:1220-1230`, `app/templates/core/csrf_failure.html:22`

**FILA 3 — Limite anterior à obra.** A trava é individual por formulário. Uma pergunta de hora pode oferecer o formulário principal e vários formulários de escape, todos com o mesmo destino. Enviar por formulários diferentes continua possível enquanto o documento permanece aberto. A mesma resposta repetida pelo mesmo botão fica protegida. `app/templates/chamados/partials/_card_atendimento.html:80,169-179`, `app/templates/chamados/meu_atendimento.html:505-516`

## 4. Conteúdo do POST e Safari

Os botões afetados não possuem `name` nem `value`. Os campos `resposta`, `resposta_tocou` e CSRF são elementos separados. A trava altera somente `disabled` e o texto do botão. Por leitura, o escritor continua recebendo os campos que consome. `app/templates/chamados/partials/_card_atendimento.html:80-85,115,140-165,174-178`, `app/templates/chamados/meu_atendimento.html:511-516`, `app/chamados/views.py:1299-1318`

A sonda Chromium verifica a serialização de `resposta` durante `formdata`, incluindo o caminho programático. `app/core/tests/test_tela_do_colab_navegador_chromium.py:127-133,192-205`

O envio efetivo no Safari do iPhone, com o botão desabilitado durante o submit, somente fica comprovado pelo smoke no aparelho. [nao verificado]

## 5. Histórico e recarga

- **BFCache.** Com `persisted=true`, a trava é liberada, o texto original retorna e os dois marcadores são removidos. As próximas confirmações voltam a ser exigidas. `app/templates/chamados/meu_atendimento.html:260,479,519-542`
- **Página recarregada.** O HTML nasce com botão habilitado, inclusive para corrigir resposta anterior. `app/templates/chamados/partials/_card_atendimento.html:165-178`
- **Primeiro `pageshow`.** Durante um envio em curso, `persisted=false` preserva a trava. `app/templates/chamados/meu_atendimento.html:539-542`

**FILA 4 — Limitação anterior à obra sem JavaScript.** As abas Pendências e Solicitações nascem ocultas e dependem do script para aparecer. Além disso, a resposta de hora exige o marcador de interação produzido pelo JavaScript. A ausência total de script continua impedindo o uso normal dessas portas. `app/templates/chamados/meu_atendimento.html:65-72,116,133,340-346`, `app/chamados/views.py:1308-1313`

## 6. Destino do primeiro acesso

Considerando o valor já recebido em `request.GET`:

| Destino | Resultado |
|---|---|
| Ausente | `/`. `app/core/respostas.py:80-95` |
| Externo | Recusado pela validação de host. `app/core/respostas.py:64-70,89-92` |
| `//externo.invalid/` | Recusado. `app/core/respostas.py:54-61` |
| `/%2fexterno.invalid/` | Recusado após decodificação. `app/core/respostas.py:54-61` |
| Duplamente codificado | A função decodifica uma vez. Pode aceitar o caminho ainda codificado. Interpretação final pelo navegador [nao verificado]. `app/core/respostas.py:54-63` |
| `javascript:` | Recusado. `app/core/respostas.py:62-70` |
| Muito longo | A função não estabelece limite de comprimento. Limites do proxy e navegador [nao verificado]. `app/core/respostas.py:51-70,80-95` |

**BLOQUEIA 1 — Regresso ao primeiro acesso após falha na conclusão normal.**

Produtor real e sequência demonstrada pelo código:

1. Bater ponto encaminha o colaborador incompleto ao onboarding com `next`. `app/ponto/views.py:263-265`
2. Após o aceite dos termos, a conclusão faz outro `fetch` e ignora seu status HTTP. `app/templates/core/onboarding.html:318-326`
3. Se esse POST receber 403 ou 500 antes da gravação, o JavaScript ainda apresenta a última etapa e navega para Bater ponto. `app/templates/core/onboarding.html:327-328`
4. Como `onboarding_completo` continua falso, Bater ponto encaminha novamente ao primeiro acesso. `app/core/views.py:487-488`, `app/ponto/views.py:264-265`

A falsa indicação de sucesso já existia na base. O retorno imediato ao primeiro acesso é introduzido pelo diff fornecido. Trata-se de um ciclo repetível pelo colaborador, cujo caminho real exige corrigir a conclusão normal antes do próximo envio. `app/templates/core/onboarding.html:324-328`, `app/ponto/views.py:264-265`

**FILA 5 — Destino local mais amplo que o necessário.** O juiz existente admite outros caminhos internos e URLs absolutas do próprio host. Por exemplo, `next=/logout/` pode terminar na porta que encerra a sessão. Os produtores de tela encontrados encaminham exclusivamente as rotas de bater ponto ou abrem o onboarding sem `next`. Um produtor de tela que forneça outro destino está [nao verificado]. `app/core/respostas.py:62-70`, `app/core/views.py:79-84,444-447`, `app/ponto/views.py:265`, `app/templates/core/dashboard_colaborador_v2.html:120`

## 7. Configurar depois

| Resultado da requisição | Comportamento |
|---|---|
| HTTP 2xx | Navega para o destino validado. |
| HTTP de erro | Recarrega o onboarding. |
| Erro de rede | Recarrega o onboarding. |

`app/templates/core/onboarding.html:125-129`

Se a gravação ocorreu antes da perda da resposta, a recarga encontra o onboarding completo e redireciona ao destino. Se continua incompleto, renderiza novamente o cadastro. `app/core/views.py:446-465,487-488`

## 8. Outros leitores e produtores

- As duas rotas compartilham a mesma view. `app/ponto/urls.py:11-12`
- A regularização de retorno possui duas saídas para Bater ponto, que passam pela nova regra. `app/ponto/views.py:3416-3419,3458-3460`
- O comunicado de ciência continua podendo interceptar a chegada ao ponto depois do onboarding. `app/ponto/views.py:272-276`
- O middleware de plataforma pode devolver 403 antes da view. O perfil de configuração `prod` retira esse middleware. `app/core/middleware.py:253-288`, `app/config/settings/prod.py:40-46`
- O app instalado usa o dashboard como endereço inicial. A API de batida possui porta própria. `app/static/manifest.json:5-6`, `app/api/urls.py:67`
- A WebView carimbada preserva seu modo pela sessão ou cookie. O fallback exclusivamente por `?app=1` perde o parâmetro porque o novo redirecionamento guarda `request.path`. A perda do parâmetro já acontecia no redirecionamento da base. `app/core/utils.py:45-75`, `app/ponto/views.py:265`

## 9. Formulário sem botão

**FILA 6 — Fragilidade da inicialização.** Um formulário marcado sem botão produz `null` na consulta e lança exceção ao ler `textContent`, interrompendo a instalação nos formulários seguintes. Um formulário inserido após a inicialização também fica sem trava. `app/templates/chamados/meu_atendimento.html:505-509`

Os dois produtores atuais do atributo possuem botão incondicional. Um produtor real de formulário marcado sem botão ou inserido dinamicamente está [nao verificado]. `app/templates/chamados/partials/_card_atendimento.html:80,165-178`

## 10. Qualidade dos testes [nao verificado]

**FILA 7 — Limites das provas automatizadas.**

- O teste Django congela o relógio na data do caso de origem e realiza requisições às views. A casca clássica é renderizada diretamente. `app/core/tests/test_tela_do_colab_navegador.py:13,35-69`
- A sonda Chromium usa os templates reais do cartão e diálogo, mas substitui a casca por HTML mínimo, altera o destino para `about:blank` e conta serializações. A chegada ao escritor real e a gravação de uma única resposta permanecem [nao verificado]. `app/core/tests/test_tela_do_colab_navegador_chromium.py:77-91,127-133`
- O teste de histórico dispara `pageshow` sintético. O teste de recarga e script ausente troca documentos em um iframe e abre artificialmente a aba oculta. `app/core/tests/test_tela_do_colab_navegador_chromium.py:161-168,208-243`
- O teste das duas conclusões simula exclusivamente respostas de sucesso. A regressão do BLOQUEIA 1 passa despercebida. `app/core/tests/test_tela_do_colab_navegador_chromium.py:269-305`

RED executado, VERDE executado, mutantes executados, deploy e smoke Safari/computador [nao verificado]. [nao verificado]

**Próxima volta:** corrigir a conclusão normal para respeitar a resposta do servidor antes de declarar sucesso e navegar. Acrescentar a prova de erro HTTP com onboarding ainda incompleto. `app/templates/core/onboarding.html:324-328`, `app/core/tests/test_tela_do_colab_navegador_chromium.py:282-305`

## 22/12 17:49 · sessao 1e973024d1f8 · PORTA-MEDE-A-QUE-VAI-SAIR · censo · origem=Code

RESUMO: recomendo C, gravar pela autoridade existente a conta que o TXT efetivamente leva, com retenção individual pelas testemunhas reais | proximo: conferir o desenho e avalizar a fatia | onde: app/folha/views.py:203-260, app/ponto/services/fechamento.py:654

O aval confere com a ordem de leitura registrada em `app/docs/CORTES.md:1232-1240` e `app/docs/RELATO.md:16`. Entrego o dossiê no chat, conforme a instrução expressa de somente leitura.

## CASOS:

Dados das sondas fornecidas. As previsões dos candidatos decorrem dos caminhos de leitura e escrita em `app/folha/porta_export.py:693-780` e `app/folha/views.py:179-260`. Confirmação independente em produção [nao verificado].

| Competência | Empresa | Último valor / contador | A — regravar na medida | B — alarme | C — gravar na emissão |
|---|---|---|---|---|---|
| 09/2026 | 1 | Sem TXT, sem carimbo | Excluir do alcance desta obra | Sem efeito sobre o histórico | Excluir do alcance desta obra |
| 09/2026 | 2, 3, 4 | TXT vigente, sem carimbo | Respeitar guarda | Respeitar guarda | Respeitar guarda |
| 10/2026 | 1, 2, 3 | Sem TXT, sem carimbo | Pode regravar mensal antigo ao medir | Medição sem escrita financeira | Escrita se houver emissão expressa |
| 10/2026 | 4 | 12 / 6, de 22/11 | Regrava os nomes encontrados numa medida nova | Retira a defasagem da recusa | Atualiza os elegíveis da emissão |
| 11/2026 | 1–4 | 0 / 0, de 22/12 | Nenhuma cura pelo contador | Nenhuma defasagem a alarmar | Consolida a conta da emissão |
| 12/2026 | 1–4 | 0 / 0, de 21/12 | Nova medida necessária | Nova medida necessária | Nova medida necessária |
| 01/2027 | 1 | Sem carimbo | Medição pendente | Medição pendente | Medição pendente |
| 01/2027 | 2 | 6 / 6 | Regrava e mede novamente | Libera a parcela referente à defasagem | Emite com a conta atual e consolida o gravado |
| 01/2027 | 3, 4 | 5 / 5 cada | Idem | Idem | Idem |

**O caso vivo é janeiro.** Os números 6, 5 e 5 são resultados de um contador de competência executado em momentos distintos. Somá-los como 16 pessoas seria incorreto. O selo conserva o maior resultado de cada competência. `app/folha/porta_export.py:770-780`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:292-304`.

**Novembro já tem a cura pontual.** Seis pessoas regravadas às 17:30, zero divergentes entre 326 elegíveis. Ainda existem 163 dias em aberto, em 56 pessoas, segundo o anexo 4. A confirmação está em `app/docs/CORTES.md:421`. A identidade dos divergentes de janeiro [nao verificado].

**Outubro merece atenção específica.** O carimbo de 12 falhas contém somente seis na parcela `cartao_x_txt`, com as cinco outras parcelas informadas como zero. Existe tratamento para carimbo antigo que incluía HE na soma, porém essa causa no carimbo em questão está [nao verificado]. `app/folha/porta_export.py:1356-1364`.

## INVARIANTE:

1. A conta emitida, a classificação dos elegíveis e as linhas montadas devem usar a mesma derivação. `app/folha/views.py:203-260`.
2. O primeiro TXT estabelece uma fotografia que precisa ser recuperável. A correção posterior pode mudar a conta da pessoa, preservando o arquivo anterior e produzindo aviso ao DP. `app/docs/LEIS.md:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-43`.
3. O gravado mensal e a lavratura diária precisam ter procedência coerente. A L-095 exige autoridade única do dinheiro. `app/docs/LEIS.md:115`.
4. Carimbo, resultado da tentativa e veredito do selo devem concordar. Medição ausente ou incompleta continua sendo falha. `app/folha/porta_export.py:1237-1284`.
5. A guarda de setembro deve ser respeitada. A existência de TXT é avaliada por empresa e competência. `app/ponto/services/fechamento.py:779-814`, `app/docs/LEIS.md:161`.

## SITIOS:

### O achado decisivo

Já existem três números com significados distintos.

| Número | Autoridade |
|---|---|
| Conta atual entregue ao montador do TXT | `app/folha/views.py:203-208` |
| Mensal persistido | `app/ponto/services/fechamento.py:1398-1448` |
| Conteúdo efetivamente entregue e seu hash | `app/folha/models.py:174-185` |

A aprovação em lote altera `status`, `aprovado_por` e `aprovado_em`. Os valores financeiros da linha permanecem aqueles da última lavratura. Portanto, retirar somente o bloqueio permite aprovar um gravado anterior ao número enviado no arquivo. `app/folha/views.py:235-243`, `app/ponto/services/fechamento.py:1635-1646`.

### A — regravar durante a medida

- `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-76` fornece a lista de IDs e diferenças.
- `app/folha/porta_export.py:693-718` seria o ponto de chamada da cura e da nova medição.
- `app/ponto/services/fechamento.py:654-684` é o escritor a reutilizar.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:292-304` exige cuidado com a execução compartilhada por competência.

A trava atual da medição é advisory lock por empresa e competência. O contador percorre empresas ativas da competência inteira. A trava existente, isoladamente, permite que duas medições de empresas diferentes tentem regravar a mesma pessoa. `app/folha/porta_export.py:949-1005`, `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-70`.

### B — contador como alarme

- `app/folha/porta_export.py:713-780`, `:793-806`, `:1237-1255` concentram a composição da falha, o carimbo e o resultado.
- `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:336-399` precisa acompanhar a mudança do significado da parcela impeditiva.
- `app/folha/porta_export.py:1367-1462` é a autoridade da liberação consumida pela tela e pelo POST.

O contador pode continuar publicando diferenças úteis para Code. O defeito restante é financeiro e documental no momento da emissão, conforme o achado sobre `aprovar_lote`.

### C — gravar a conta da emissão

- `app/folha/views.py:162-317` concentra a entrega, classificação, aprovação, montagem, validação e registro do arquivo.
- `app/ponto/services/fechamento.py:654-684`, `:1385-1576` contém a derivação e persistência que precisam compartilhar o resultado do mesmo ato.
- `app/folha/export.py:802-853`, `:879-967` concentra montagem e classificação.
- `app/folha/fora_da_folha.py:129-151` e `app/folha/views.py:395-447` alimentam a lista visível.
- `app/folha/services/vigia_txt.py:207-244` confere posteriormente a fotografia contra o gravado.

O objeto destacado retornado pela leitura contém o mensal calculado. A persistência completa exige também os insumos da lavratura diária presentes no escritor. `app/ponto/services/fechamento.py:662-684`, `:1463-1546`.

## CONTRA-EXEMPLOS:

**A.** A empresa 4 pede a conferência de janeiro. O contador atravessa outras empresas e encontra pessoas pertencentes à empresa 2. Regravar a lista inteira transforma uma medição da empresa 4 em escrita financeira sobre outras empresas. Restringir a escrita à empresa 4 deixa as divergências externas continuarem recusando sua porta. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50-76`, `app/folha/porta_export.py:770-780`.

**B.** Considere o estado de novembro às 15:44, antes da cura das seis pessoas. A conta atual de col43 e col924 excedia o gravado em HE100. Com B, o arquivo pode sair com a conta atual enquanto a aprovação carimba o número anterior. Uma correção posterior pode então produzir uma Pauta DP cujo lado chamado pago parte desse gravado anterior. `app/docs/RELATO.md:14`, `app/folha/views.py:235-260`, `app/chamados/services/passivo_validado.py:189-215`.

**C.** Uma implementação direta que grave antes da validação do layout pode atualizar o dinheiro e depois retornar a resposta de erro sem gerar arquivo. Hoje a aprovação antecede essa validação, e os retornos de recusa são normais dentro do `atomic`. A escrita financeira precisa ser subordinada ao sucesso integral da entrega. `app/folha/views.py:235-278`.

Outro caso concreto de C é a falha do oráculo. O escritor admite sua falha como aditiva no caminho habitual. A emissão que promete consolidar toda a lavratura precisa tratar essa condição explicitamente. `app/ponto/services/fechamento.py:1547-1565`.

## ACEITE:

Proposta de prova para a construção futura, fundamentada nos testes existentes. [nao verificado]

| Prova | Resultado exigido | Teste de partida | [nao verificado]
|---|---|---|
| Gravado atrasado em janeiro | TXT sai com os elegíveis, apesar do alarme | `app/folha/tests/test_porta_do_export.py:59` |
| Primeira entrega | Rubricas emitidas conferem com o gravado da pessoa | `app/ponto/tests/test_o48_fechamento_lido.py:129` |
| Divergência real em uma pessoa | Pessoa aparece pelo nome e os demais elegíveis saem | `app/folha/tests/test_he_retem_so_o_colab.py:172-221` |
| Aprovação | Carimbo sobre a conta consolidada, respeitando as travas vigentes | `app/folha/tests/test_o48_passo3_ranking_le_online.py:132` |
| Falha no meio da emissão | Zero arquivo novo e zero alteração financeira parcial | `app/ponto/tests/test_dia_pago_soma.py`, `app/folha/views.py:257-300` |
| Correção depois do TXT | Pauta DP contém os dois números corretos | `app/ponto/tests/test_razao_sobra_fechamento.py:162-183` |
| Carimbo antigo ou medida incompleta | Veredito coerente e justificativa preservada | `app/folha/tests/test_porta_sem_beco_item2.py:101-138` |
| Setembro protegido | Hash do acervo anterior e registros financeiros iguais | `app/ponto/services/fechamento.py:779-814` |

**Medida de tempo.** A porta inteira levou 373 segundos na empresa 3 e 210 segundos na empresa 4, segundo o dado fornecido. A repetição integral em A acrescentaria aproximadamente outra duração dessa ordem, caso se repetisse o custo observado. O custo incremental efetivo [nao verificado].

O clique tem uma restrição já documentada de 30 segundos. C precisa aproveitar a derivação que já realiza e medir separadamente a persistência, a espera das travas e o tempo total. `app/folha/porta_export.py:1448-1454`.

## TABELA:

### Candidato × consumidor

As células descrevem o efeito previsto de cada desenho. Nenhum candidato foi executado.

| Consumidor | A | B | C |
|---|---|---|---|
| **Pauta DP**, DINHEIRO item 2 | Usa o gravado da última medida. Pode atrasar entre medida e emissão. | Pode usar número anterior ao TXT. | Primeira correção parte da conta consolidada na emissão. |
| **Aprovar em lote** | Carimba o mensal regravado pelo job, sujeito a alterações posteriores. | Carimba o mensal que já existia. | Carimba a conta consolidada, respeitando `travas_aprovacao`. |
| **Vigia do TXT vigente** | Pode detectar diferença ocorrida após a medida. | Pode alarmar logo após a geração. | Deve conferir a fotografia recém-entregue com o mesmo universo consolidado. |
| **Veredito do selo** | Conserva a soma atual após nova medição. | Exige revisão da composição impeditiva. | Exige revisão da composição impeditiva e prova da escrita. |
| **PODE-EMITIR** | Espera regravação e medida verde. | Pode liberar com gravado atrasado. | Libera a emissão cuja conta pode ser consolidada integralmente. | [nao verificado]
| **Recusa crítica do ESTADO** | Continua registrando tentativas divergentes. | Defasagem isolada deixa de provocar recusa crítica. | Registra falha efetiva de medida ou entrega, preservando a evidência das retenções. |
| **Carimbo** | Conserva o contador atual após a cura. | Separa alarme de falha impeditiva. | Registra a evidência da emissão e a defasagem encontrada. |
| **Placar** | Continua indicando a diferença residual. | Continua indicando a defasagem. | Mostra a diferença antes da emissão e o resultado posterior. |
| **Gate de cobrança** | Item 3 continua exigindo zero. | Continua vermelho enquanto houver defasagem. | Pode continuar vermelho por pessoas fora da emissão ou por outra empresa. |
| **Alcance** | Competência inteira, salvo recorte explícito. | Leitura da competência inteira. | Escrita circunscrita à empresa e competência do clique. |
| **Escritor** | Executado durante o job de medição. | Sem escrita financeira adicional. | Executado como parte da entrega humana. |

Autoridades da tabela:

- Aviso DP e aprovação, `app/ponto/services/fechamento.py:619-629`, `:1635-1646`, `app/chamados/services/passivo_validado.py:168-215`.
- Vigia, `app/folha/export.py:743-795`, `app/folha/services/vigia_txt.py:231-244`. O coletor está encadeado em `app/config/crons.py:1734-1776`.
- Selo e PODE-EMITIR, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373-399`, `app/docs/RELATO.md:21-24`, `app/docs/CORTES.md:1216`.
- Recusa crítica, `app/folha/porta_export.py:1073-1084`, `:1257-1284`, `bin/recusa_estado.py:60-75`.
- Placar e cobrança, `bin/placar_code.sh:330-332`, `app/core/gate_cobranca.py:76-77`.

**O gate de cobrança ainda tem a função e os testes.** A busca na cópia encontrou o comentário que remete a `bin/gate_cobranca.sh`, porém nenhum coletor correspondente vivo. Execução atual do gate [nao verificado]. `app/core/gate_cobranca.py:95-96`, `app/core/tests/test_gate_cobranca.py:69-75`.

### O que o escritor leva junto

| Componente | Evidência |
|---|---|
| Mensal, campos derivados e carimbo `derivado_em` | `app/ponto/services/fechamento.py:1398-1448` |
| `DiaPago` versão motor, régua por dia e evento de origem | `app/ponto/services/fechamento.py:1463-1500` |
| `DiaPago` versão oráculo | `app/ponto/services/fechamento.py:1527-1546` |
| Substituição das linhas diárias da versão lavrada | `app/ponto/services/dia_pago.py:367-395` |
| Pauta DP automática quando o escopo já tem TXT e sofre movimento | `app/ponto/services/fechamento.py:1200-1208`, `:1561-1572` |

Na competência aberta, a projeção recebe `derivado_em` e o dia pago registra a origem da lavratura. A pauta automática do caminho exportado depende de `_exportadas`. A trilha adicional da emissão já existe sob `export_txt`, ligada ao arquivo registrado. `app/ponto/services/fechamento.py:1398-1448`, `:1493-1500`, `app/folha/views.py:282-301`.

O escritor usa tanto `save()` quanto `update()`. A lista completa dos efeitos indiretos por sinais e respectivos consumidores [nao verificado]. `app/ponto/services/fechamento.py:1399-1419`.

### Travas e falha parcial

- **A:** a medição pode falhar depois que colaboradores anteriores já foram regravados, pois o escritor usa transação por colaborador. `app/ponto/services/fechamento.py:1114-1120`, `:1573-1580`.
- **B:** conserva o fluxo de medição em segundo plano, com a composição do resultado alterada. `app/folha/porta_export.py:1257-1284`, `:1448-1462`.
- **C:** deve aproveitar a trava Empresa → Colaborador já existente, envolver mensal, dia pago, aprovação e registro do TXT no mesmo compromisso transacional e propagar as falhas. A trava de entrega está no clique, mas a sua cobertura sobre todos os escritores concorrentes em competências abertas ainda precisa ser provada. `app/folha/export.py:599-620`, `app/folha/views.py:162-175`, `app/ponto/services/fechamento.py:682`, `:1573-1578`.

## RECOMENDADO:

**C. Consolidar a conta da primeira emissão pelo escritor existente.**

A sustentação está na L-113, na L-095 e no DINHEIRO item 3. A folha é online, o TXT é fotografia e o dinheiro possui autoridade de lavratura. `app/docs/LEIS.md:115`, `:160-161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-43`.

O desenho tem cinco condições.

1. A comparação atual entre conta e gravado continua servindo como alarme de projeção atrasada.
2. A classificação recebe a conta atual e as testemunhas reais referentes à empresa e competência que serão emitidas.
3. O escritor persiste a derivação usada pelos elegíveis, incluindo sua lavratura diária. O montador usa o mesmo resultado.
4. A aprovação segue os critérios existentes, com os turnos abertos da lavratura consolidada.
5. A validação do arquivo, a escrita financeira, a aprovação e o registro da entrega têm sucesso conjunto.

Essas condições decorrem de `app/relatorios/cartao_pela_celula.py:244-268`, `app/folha/export.py:879-967`, `app/folha/views.py:203-301` e `app/ponto/services/fechamento.py:1385-1576`.

### O nome de quem diverge

A lista já existe em dois lugares.

- O comando guarda `fora[colab.pk] = dif`. A opção `--ids` imprime o colaborador, a rubrica e os dois números. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:23`, `:68-76`.
- As testemunhas próprias guardam listas com ID, campo, valores e, quando aplicável, dia. `app/folha/porta_export.py:554-591`.

A porta atualmente extrai apenas o escalar do comando. A apresentação pode aproveitar os IDs das evidências e os nomes que `classificar_export` já retorna para a prévia. `app/folha/porta_export.py:693-698`, `app/folha/export.py:953-967`, `app/folha/views.py:432-447`.

### O que passa a ser divergência real

Para o TXT, a divergência real é a contradição entre a conta destinada à emissão e uma testemunha pertinente àquela pessoa.

- Tela × PDF.
- Topo × soma da coluna.
- Colaborador ainda dependente do builder.
- Minuto ocupado em duas rubricas.
- Diferença efetiva entre a rubrica do cartão e a rubrica destinada ao arquivo.

Essas perguntas já possuem implementação em `app/folha/porta_export.py:532-591` e `app/relatorios/cartao_pela_celula.py:244-268`. A chave histórica `calendario_x_espelho` permanece vazia por migração do leitor para a lavratura. `app/folha/porta_export.py:635-648`.

A comparação monetária preserva as tolerâncias existentes e a composição da rubrica 8069. O segundo lado precisa corresponder à conta destinada à emissão. Comparar duas vezes o mesmo objeto, sem preservar as testemunhas independentes, produziria zero por construção. `app/relatorios/cartao_pela_celula.py:210-268`.

A classificação continua sendo a autoridade que decide a entrada e publica os motivos. Já existe o precedente de HE retida individualmente. O mesmo mecanismo de lista deve receber a evidência estrutural individual, mediante emenda do corte. `app/folha/export.py:879-894`, `:1100-1153`.

### Carimbo e selo no desenho C

Proponho conservar duas informações no próprio resultado da medição.

- `cartao_x_txt`, com o significado diagnóstico atual de diferença entre conta e projeção.
- `falhas`, com significado impeditivo referente ao universo que efetivamente será publicado. [nao verificado]

A identidade `falhas = proprias + competencia` continua obrigatória. A igualdade atual entre `falhas_da_competencia` e o contador diagnóstico precisa ser emendada, porque a diferença de projeção de outra empresa deixa de ser impeditiva. O selo e a porta precisam ler a mesma composição nova. `app/folha/porta_export.py:713-780`, `:1237-1255`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:373-399`.

Os carimbos antigos conservam seu significado original. Uma medição nova, identificada inequivocamente como tal, publica o resultado com a nova composição. Existe precedente de reconhecimento de composição antiga em `app/folha/porta_export.py:1356-1405`.

### Limite da garantia ao DP

C resolve a igualdade no instante da primeira entrega. Depois dela, uma correção autorizada pode alterar o gravado. A Pauta DP automática compara o gravado imediatamente anterior com o posterior, enquanto o vigia continua comparando contra o arquivo vigente. A segunda correção, antes de uma reexportação, já pode ter como lado anterior o gravado da primeira correção. Essa distinção existe hoje. `app/ponto/services/fechamento.py:619-629`, `app/chamados/services/passivo_validado.py:189-215`, `app/folha/export.py:743-795`.

**A** compromete a medição com escrita de competência inteira e ainda deixa uma distância temporal até o clique. **B** preserva a possibilidade de aprovação de número atrasado. C enfrenta diretamente o defeito no momento em que ele se torna relevante para os consumidores. `app/folha/porta_export.py:693-780`, `app/folha/views.py:235-260`.

## EMENDA:

| Corte | A | B | C recomendado |
|---|---|---|---|
| **O1 COERENCIA-PORTAO, item 4** | Conserva a recusa global após tentar curar. | Altera o significado de `cartao_x_txt > 0`. | A recusa estrutural passa a reter a pessoa identificada; falha de medição continua impedindo em

[truncado em 20000 de 26277 caracteres]

## 22/12 17:47 · sessao 10ab76f170e4 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: confirmar o bloqueio pela sessao conforme x_3 | onde: app/chamados/services/fio.py:480

## 1. Bloqueios da volta anterior

| Achado | Veredito nesta volta |
|---|---|
| B1 — Troca entre hora e folga | **Corrigido.** A intenção do formulário é comparada com a resposta relida sob trava. `app/chamados/services/fio.py:986,997-1009` |
| B2 — Pergunta morta decide o dia | **Corrigido na escrita pelo modal.** Permanece uma divergência entre oferta e execução, descrita abaixo. `app/chamados/services/fio.py:433-443,480-494,1002-1003` |
| B3 — Publicação ou tranca concorrente | **FILA.** A última volta restringe a entrada e conserva a fronteira de escrita. `app/chamados/services/fio.py:986-1009` |
| B4 — Folga preexistente sob férias | **FILA.** Continua o desvio de `checar_declaracao` quando `ja_folga=True`. `app/chamados/services/validacao.py:591,615,631` |
| B5 — Cartões vizinhos desatualizados | **Corrigido.** O detalhe perde o aceite coletivo e o modal atualiza o fio completo. `app/chamados/templatetags/chamados_tags.py:314`, `app/chamados/views.py:534`, `app/chamados/services/fio.py:866-870` |

### B6 — BLOQUEIA. O modal pode oferecer aceite de folga que o próprio POST recusa

**Produtor real:** a aprovação do fechamento pode criar uma tranca sem exigir TXT. O encerramento das disputas pode ocorrer posteriormente, em processo próprio, ou conservar uma disputa com outras perguntas vivas. `app/ponto/views.py:1300-1393`, `app/ponto/services/fechamento.py:1773-1802`, `app/chamados/services/competencia_trancada.py:165-184,305-334`.

Caminho demonstrado pelo código:

1. O colaborador responde `FOLGA_CONTESTA` enquanto a pergunta está viva. `app/chamados/services/disputa_emissao.py:1688-1740`.
2. A competência é trancada, sem TXT nem holerite publicado. O C6 passa a considerar morta a pergunta cujo dia não recebeu toque administrativo posterior. `app/chamados/juizes.py:1092-1115,1603-1606`.
3. Enquanto a disputa permanece aberta, o modal continua carregando essa pergunta. A filtragem pelo C6 ocorre somente nas disputas fechadas. `app/chamados/services/fio.py:433-443`.
4. A guarda da O121 consulta a tranca somente quando há entrega no ato. Sem TXT e sem holerite, a testemunha chega ao estado `invalida` por ser resposta de escape. `app/ponto/services/fechamento.py:2059-2074`, `app/chamados/services/materializacao.py:707-715,1035-1040`.
5. A guarda visual permite a folga inválida e renderiza **Aceitar folga do dia**. `app/chamados/services/fio.py:488-493`, `app/templates/chamados/partials/modal_fio.html:285-326`.
6. O POST recém-alterado pergunta ao C6 e responde **Pergunta invalida.** `app/chamados/services/fio.py:1002-1003`.

O botão pode continuar aparecendo após a recusa, pois a resposta renderiza novamente o mesmo universo do modal. `app/chamados/services/fio.py:866-870,433-443`.

A regressão é da oferta de folga introduzida pela obra, combinada com a nova guarda da última volta. O caso sem TXT tem relevância própria, pois a base O121 possui testes que exigem a possibilidade de declaração e validação avulsas nessa condição. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:567-581,663-676`.

Ocorrência efetiva em produção [nao verificado].

## 2. Recorte autorizado

| Item de x_4 | Conferência |
|---|---|
| 1. Retorno de `views.py` à chamada da base | O trecho chama `acao_validar_pergunta` sem `ato_humano`. `app/chamados/views.py:534` |
| 2. Guarda do cartão exclui folga | Construído conforme pedido. `app/chamados/templatetags/chamados_tags.py:310-314` |
| 3. Formulário envia a intenção | Construído conforme pedido. `app/templates/chamados/partials/modal_fio.html:325` |
| 4. Leitura e conferência da intenção sob trava | Construído conforme pedido. `app/chamados/services/fio.py:986-1006` |
| 5. Consulta ao C6 também na disputa aberta | Construído conforme pedido, com a divergência visual B6. `app/chamados/services/fio.py:976,1002-1003` |

Os cinco pontos estão presentes. A identidade integral de `views.py` com a base, a contagem exata do delta e a ausência de outras alterações nesta volta estão [nao verificado]. A cópia não disponibiliza metadados Git.

## 3. Matriz do formulário

Considerando pergunta pertencente ao cartão, disputa no mesmo estado e demais guardas satisfeitas:

| Campo enviado | Resposta relida | Resultado |
|---|---|---|
| Ausente | Hora | Validação ordinária de horário. |
| `1` | Hora | Recusa por mudança da resposta. |
| Ausente | Folga | Recusa por mudança da resposta. |
| `1` | Folga viva | Entra no aceite individual. |
| `1` | Folga morta | Pergunta inválida. |
| Valor diferente de `1` | Hora | Validação ordinária de horário. |
| Valor diferente de `1` | Folga | Recusa por mudança da resposta. |

A matriz decorre da comparação literal do campo, da consulta ao C6 e da conferência anterior à chamada da validação. `app/chamados/services/fio.py:986-1009`.

Uma tela anterior ao deploy, cujo formulário omita o campo, segue a primeira ou a terceira linha da matriz conforme a resposta encontrada. `app/chamados/services/fio.py:986,1004-1006`.

O detalhe ignora esse campo e entra pela validação genérica, que recusa folga antes dos carimbos. `app/chamados/views.py:534`, `app/chamados/services/validacao.py:818-823`.

## 4. Escrita antes da recusa e ordem das travas

Com campo ausente e resposta transformada em folga, a porta toma a trava do colaborador, relê a pergunta e recusa antes de chamar `acao_validar_pergunta`. Portanto, preserva a validação, as decisões das irmãs e a declaração do dia. `app/chamados/services/fio.py:986-1009`.

Existe uma escrita anterior ao processamento do POST. A entrada do modal marca as notas do colaborador como lidas pelo DP. Esse comportamento já pertence à casca. `app/chamados/views.py:914-916`, `app/chamados/services/nota.py:126-133`.

Para a folga autorizada, a ordem observada é Empresa → Colaborador → Disputas → Chamados → Perguntas. As chamadas posteriores retomam as travas da mesma Empresa e do mesmo colaborador. `app/chamados/services/fio.py:992-1009`, `app/chamados/services/validacao.py:831-845,599-603`, `app/chamados/models.py:3239-3256`, `app/folha/export.py:599-618`.

## 5. Vitalidade da pergunta

Uma resposta ordinária de folga, respondida e ainda pendente, conserva a vitalidade pelo C6 enquanto estiver fora dos vetos de identidade, validação, tranca e decisão humana. A comparação com a luz do marco também conserva a resposta sem horário comparável. `app/chamados/juizes.py:1595-1639,1546-1557`.

O problema demonstrado em B6 é justamente a diferença entre essa autoridade e a guarda que desenha o botão das perguntas de disputa aberta.

O RED da pergunta retratada constrói diretamente a identidade terminal. Ele comprova o comportamento pretendido do POST sobre esse acervo. A produção específica da mesma retratação pelos chamadores de `remover_motivo` citados no laudo anterior permanece [nao verificado]. `app/chamados/tests/test_o199_botao_da_folga.py:268-297`.

## 6. Telas

| Tela | O supervisor encontra | Comportamento |
|---|---|---|
| Modal do fio | Resposta, frase sobre decisão do dia e botão **Aceitar folga do dia** quando permitido. | Aceite individual, com re-render do fio inteiro. Ressalva B6. `app/chamados/templatetags/chamados_tags.py:212-214`, `app/templates/chamados/partials/modal_fio.html:285-326`, `app/chamados/services/fio.py:866-870` |
| Detalhe | Resposta com indicação de validação pendente e possibilidade de rejeição. | O aceite foi retirado conforme o recorte. POST direto recebe recusa. `app/templates/chamados/partials/_pergunta_card.html:27-54,126-139`, `app/chamados/templatetags/chamados_tags.py:314`, `app/chamados/services/validacao.py:821-823` |
| Central | Destino para o cartão quando a pergunta está viva e possui formulário. | Abre o modal e posiciona a pergunta. O lote genérico recusa folga e conserva os pendentes. `app/chamados/services/fio.py:539-553`, `app/chamados/services/tarefa_do_dia.py:1054-1073`, `app/templates/chamados/painel_gestao.html:474-484,555-569`, `app/chamados/views_cobrar.py:226-235` |
| Drawer do calendário, Resolver dia | A resposta pode aparecer sob o rótulo de hora declarada, acompanhada do motivo da impossibilidade de validação. | O estado `invalida` impede a ação `validar_hora`. O aceite de folga fica no fio. `app/colaboradores/services/calendario.py:119-135`, `app/templates/ponto/partials/_veredito_dia.html:9-32` |

O detalhe fica sem instrução específica para abrir o aceite no fio. Isso decorre do recorte autorizado que retirou o botão daquele cartão. `app/templates/chamados/partials/_pergunta_card.html:27-55,126-139`.

## 7. Quem mais lê as guardas

- `pode_validar_no_cartao` é lida pelo partial do detalhe, tanto na carga da página quanto na devolução HTMX do cartão. `app/templates/chamados/partials/_pergunta_card.html:54`, `app/templates/chamados/detalhe_local.html:290`, `app/chamados/views.py:439`.
- `pode_validar_pergunta_no_fio` alimenta o filtro do modal, a guarda do cartão, a consulta de destinos da Central e o Resolver dia. `app/chamados/templatetags/chamados_tags.py:296-314`, `app/chamados/services/fio.py:550-552`, `app/colaboradores/services/calendario.py:110,129`.
- Central e Resolver dia filtram vitalidade antes de oferecer suas ações. O modal conserva o universo histórico das disputas abertas, origem da divergência B6. `app/chamados/services/fio.py:433-443,539-542`, `app/colaboradores/services/calendario.py:700-704`.

## 8. Testes [nao verificado]

- Os dois REDs de troca de resposta exercitam o escritor da resposta do colaborador, conferem a tela inicialmente apresentada e comparam as fotografias após a recusa. São capazes de detectar a volta da autorização pelo conteúdo encontrado no POST. `app/chamados/tests/test_o199_botao_da_folga.py:226-266`.
- O RED da pergunta morta comprova a recusa e preservação das decisões, porém verifica a oferta visual somente **antes** da retratação. Por isso não detecta o botão que continua aparecendo depois da morte. `app/chamados/tests/test_o199_botao_da_folga.py:268-297`.
- Os testes de tranca sempre semeiam TXT. Falta cobertura da divergência B6, que depende justamente da ausência de TXT. `app/chamados/tests/test_o199_botao_da_folga.py:584-614`.
- A inversão dos casos do detalhe é coerente com o corte. Os testes continuam exigindo o aceite, o encerramento das irmãs e o rollback pelo modal, acrescidos da recusa no detalhe. `app/chamados/tests/test_o199_botao_da_folga.py:179-224,305-330,362-373,414-438`.
- A exclusão de `lido_dp_em` da fotografia das notas corresponde à escrita real da entrada do modal. `app/chamados/tests/test_o199_botao_da_folga.py:129-134`, `app/chamados/views.py:914-916`.

Os três mutantes pedidos nos itens 2, 4 e 5 têm testes candidatos para matá-los. A execução vermelha dos mutantes, o RED contra a implementação anterior e os resultados da suíte inteira estão [nao verificado]. [nao verificado]

## 9. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | O reconhecimento da folga, C6 e guarda da competência continuam reutilizando suas autoridades. `app/chamados/services/validacao.py:518-520,585,604`, `app/chamados/services/fio.py:1002` |
| Segundo escritor | A validação, reabertura, silêncio e declaração continuam pelas portas existentes. `app/chamados/services/validacao.py:523-548,625-669` |
| Relógio fora da borda | Os instantes dos carimbos e do silêncio são obtidos dentro do ato travado. `app/chamados/services/validacao.py:172,542,593-626` |
| Derivação paralela | **B6.** A oferta visual deixa de reconhecer uma parte da recusa da escrita. `app/chamados/services/fio.py:480-494,1002-1003` |
| Ordem das travas | A ordem individual permanece preservada, com a concorrência externa de B3 em fila. `app/chamados/services/validacao.py:831-845,599-603` |
| Campo com dois significados | `aceite_de_folga` expressa a intenção do formulário. O código persistido comprova a natureza da resposta. `app/chamados/services/fio.py:986,1004-1006` |

A seleção das irmãs exclui conversas. As portas examinadas de emissão de conversa usam escolhas próprias ou data e hora, e a emissão de perguntas de horário sem dia do turno é recusada. `app/ponto/services/veredito_celula.py:170-180`, `app/chamados/services/acoes_disputa.py:302-308`, `app/chamados/services/disputa_emissao.py:453-469,1547-1553`.

## 10. Fila consolidada

- **FILA 1 — B3.** Publicação concorrente do holerite e tranca concorrente. Produtores reais nas portas de publicação e aprovação. A última volta restringe o aceite, sem ampliar o intercalamento anterior. `app/holerite/management/commands/processar_lote_holerite.py:124-145`, `app/ponto/views.py:1393`, `app/chamados/services/validacao.py:585-667`. Dona indicada em `app/docs/BACKLOG.md:1414`.
- **FILA 2 — B4.** Folga suprimida por férias. O produtor real é o agendamento de férias, que preserva a folga anteriormente lançada. O aceite de folga preexistente continua pulando a conferência da declaração. Defeito da base conforme o recorte, sem agravamento identificado pela última volta. `app/ferias/models.py:432-449`, `app/ponto/precedencia.py:558-580`, `app/chamados/services/validacao.py:591,615-667`.
- **FILA 3 — Oferta da principal com impedimento de irmã.** A materialização produz pendência administrativa, e o clique de folga consulta todas as irmãs vivas. A Central consulta a pergunta selecionada. A recusa preserva o ato inteiro. `app/chamados/services/materializacao.py:1609-1610`, `app/chamados/services/validacao.py:604-614`, `app/chamados/services/fio.py:539-553`.
- **FILA 4 — Recálculo ordinário após commit.** O aceite utiliza a porta de declaração que agenda o efeito mensal. Falha efetiva em produção [nao verificado]. `app/escala/folgas.py:466-467`, `app/ponto/portas/celula.py:1449-1462`, `app/ponto/services/fechamento.py:2385-2399`.
- **FILA 5 — Consultas do detalhe por cartão.** Cada cartão chama a testemunha sem compartilhar o memo usado pelo modal e pela Central. `app/templates/chamados/partials/_pergunta_card.html:47`, `app/chamados/templatetags/chamados_tags.py:161-166`, `app/chamados/services/fio.py:533,583,710-711`.
- **FILA 6 — Aviso do lote misto.** A porta retorna os avisos, porém a interface prioriza a contagem quando houve algum sucesso. `app/chamados/views_cobrar.py:226-235`, `app/templates/chamados/partials/_lista_chamados.html:156-167`.

## 11. Aval x_3

| Exigência | Resultado |
|---|---|
| (1) Última volta limitada ao recorte | Cinco alterações presentes. B6 permanece. `app/chamados/services/fio.py:480-494,986-1009`, `app/chamados/views.py:534`, `app/chamados/templatetags/chamados_tags.py:314`, `app/templates/chamados/partials/modal_fio.html:325` |
| (2) Construção sobre a árvore da O121 e pouso posterior | Compatível com a dependência técnica da O121 e com a regra de ordem de pouso. Ancestralidade e pouso efetivo [nao verificado]. `app/docs/PROMPTS.md:3677,4179` |
| (3) TELA-DO-COLAB-NAVEGADOR-V2 pode construir em paralelo | Despacho efetivo [nao verificado]. |
| RED e mutantes | Cobertura estática dos três novos casos conferida. Execução [nao verificado]. |
| Um verificador, inteira e Opus final | Este é o laudo desta volta. Demais execuções [nao verificado]. |
| Preservação da competência entregue | O código distingue ato individual autorizado pela O121 de validação genérica e consulta os vetos existentes. Preservação efetiva do TXT e dos valores de produção [nao verificado]. `app/chamados/services/validacao.py:818-834`, `app/ponto/services/fechamento.py:2059-2074` |
| Job do construtor, DESPACHO no RELATO e ausência de cancelamentos | [nao verificado]. |

A lei de bloqueio e a regra de encerramento por teto constam em `CLAUDE.md:169-177,222-237`. O aval original resumido consta em `app/docs/PROMPTS.md:4184`. A conferência integral do novo aval contra seu registro em CORTES permanece [nao verificado].

**Conclusão:** B1, o caminho de escrita de B2 e B5 foram corrigidos. B6 requer confirmação pela sessão, conforme a condição de encerramento prevista em x_3. `app/chamados/services/fio.py:433-443,480-494,986-1009`, `app/chamados/views.py:534`.

Verificação exclusivamente estática. Hash, resultados dos ensaios, contagens de produção e recontagem após o aceite [nao verificado]. Nenhum arquivo foi criado, editado ou apagado.

_6542 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
