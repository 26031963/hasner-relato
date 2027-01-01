# CODEX-ESTADO

> Ultima resposta processada: **31/12/2026 23:50** · publicado em **31/12/2026 23:53** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 31/12 23:50 · sessao 55c94db709ab · INTERVALO-PELO-ADMIN · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: guardar a peça, encaminhar lista ao DP e emitir AVISO | onde: app/ponto/services/intervalo_admin.py:73

**Os bloqueios desta volta**

- **1. Dinheiro sem explicação.** Col592, 29/12, perdeu 3,60 h trabalhadas, desaparecendo também rubricas de HE, embora `ficou_aberto=False`. O vão confirmado era de 63 minutos. A guarda compara jornadas vizinhas e abertura de turnos, mas admite essa redução dentro do próprio dia. O I-7 não explica esse caso. A correção do valor resultante permanece [nao verificado]. `x_8_ensaio.md:26` (anexo), `app/ponto/services/intervalo_admin.py:72`.
- **2. Regressão na porta antiga do GPS.** A nova F6 lança `Recusa` ao retratar uma ponta confirmada em competência aprovada sem TXT. A Resolver captura `ValueError`, mas o detalhe antigo, fio e modal deixam a exceção escapar. A transação volta, porém a resposta de recusa prevista não chega. `app/ponto/registro_batida.py:384`, `:393`, `app/chamados/services/acoes_chamado.py:424`, `app/chamados/views_resolver.py:708`, `app/chamados/views.py:607`, `:802`, `:1142`.

**Conferência dos cinco pontos anteriores**

1. **B1 — Ordem das travas curada.** Resolver adquire Posto → Empresa → Colaborador e reconfere empresa e posto. As portas antigas adquirem Empresa → Colaborador, sem adquirir Posto nesse caminho. Os demais chamadores preservam os argumentos anteriores. `app/chamados/services/acoes_chamado.py:55`, `:395`, `app/chamados/services/fio.py:1026`, `:1337`, `app/chamados/views_resolver.py:648`, `:667`.
2. **B2 — Alcance curado.** A busca HTTP restringe a pessoa, o serviço repete a conferência sob trava e ambas as pontas pertencem ao mesmo colaborador. O teste contém recusa entre empresas e controle positivo. `app/ponto/views.py:3535`, `app/ponto/services/intervalo_admin.py:134`, `app/ponto/services/par_relampago_na_lista.py:189`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:38`.
3. **B3 — Guarda compartilhada curada.** K10 e F6 alcançam a jornada e os instantes das duas pontas, inclusive a competência seguinte. Confirmar, desfazer e passada usam a mesma função. `app/ponto/registro_batida.py:374`, `:392`, `app/ponto/services/intervalo_admin.py:136`, `:177`, `app/ponto/tests/test_intervalo_admin.py:125`.
4. A passada registra a Pauta uma vez por confirmação e batida interveniente. Continua consultando o impedimento a cada minuto, sem repetir a gravação enquanto ele persistir. A oferta ficou apenas com K10, conforme permitido pelo contrato. `app/ponto/services/intervalo_admin.py:88`, `:177`, `:181`.
5. **B4 — Lote curado.** A captura exclusiva de `Recusa` envolve externamente o atomic. Contagens zeradas, motivo em `erros`, itens e batidas revertidos. Web, duas APIs e retomada consomem o resultado estruturado. `app/chamados/services/regularizacao_ext.py:105`, `:223`, `:240`, `app/chamados/views_regularizacao.py:222`, `app/api/views.py:3007`, `app/api/views_core.py:1312`.
6. **B5 — Prova sintética entregue.** 07:00–13:19 = 379 min, mais 14:19–15:20 = 61 min. Total trabalhado de 440 min. Previsto às 21:00 = 500−60 = 440. Às 20:00 = 440−60 = 380. Realizado limitado ao previsto. `app/ponto/tests/test_intervalo_admin.py:31`, `:74`, `:80`, `app/ponto/services/dia_pago.py:410`.
7. Com previsto de 380, a indenização anterior amplia o limite de HE para 440. Confirmado o intervalo, o limite volta a 380 e surgem 60 min de HE. Desfazer restaura a conta. `app/ponto/motor_calculo_v2.py:2126`, `:2164`, `:3894`.
8. No caso parcial, 20:30–21:30 contém 30 min dentro da base. Restam 60−30 = 30 min indenizáveis, acima da tolerância de dez minutos. L-031, L-097 e art. 71 §4 conforme a regra registrada. `app/ponto/tests/test_intervalo_admin.py:200`, `app/ponto/motor_calculo_v2.py:3717`, `app/docs/LEIS.md:80`.
9. O teste compara dia, soma da competência e fechamento mensal nas três etapas. Os valores esperados são independentes do resultado calculado. `app/ponto/tests/test_intervalo_admin.py:64`.

**O dia que não fecha**

- A guarda nova recusa a passagem de todos os turnos fechados para algum aberto. O teste ESEE comprova a permanência do turno aberto, mas não a existência de uma cobrança viva. `app/ponto/services/intervalo_admin.py:75`, `app/ponto/tests/test_intervalo_admin.py:169`, `:212`.
- O mecanismo do recuo nas horas é identificável. Marcar a pausa desativa a borda posicional da L-115. O motor passa a creditar somente os pares fechados que reconhece. `app/ponto/turnos.py:635`, `:671`, `app/ponto/motor_calculo_v2.py:2960`.
- Col468 recupera o trabalhado ao acertar a saída. Col243 recupera até mais que o anterior. Isso é compatível com a exceção da última entrada, condicionada à pendência viva. `x_8_ensaio.md:4` (anexo), `:15`, `app/docs/RELATO.md:348`.
- A confirmação mostra o par, o vão, o motivo e depois “Intervalo atualizado”. Não informa a redução de trabalhado. `app/templates/colaboradores/partials/_calendario_grade.html:145`, `app/ponto/views.py:3540`.
- A pendência pode aparecer no calendário, no chamado e na Resolver. Col243 merece atenção especial: tem previsto zero no ensaio, enquanto a cobrança parcial exige condições de previsão. O TXT consulta o veredito da célula para decidir retenção. Pendência efetivamente viva e retenção nesses oito dias [nao verificado]. `app/ponto/supra_juiz.py:373`, `:519`, `app/ponto/services/cartorio.py:2158`, `app/folha/export.py:1574`, `app/templates/colaboradores/partials/_calendario_grade.html:117`.
- O ensaio relata 30 confirmações, 30 reversões e nenhum vizinho alterado. Isso comprova reversibilidade no dado fornecido, deixando a correção financeira do caso col592 pendente. `x_8_ensaio.md:35` (anexo).

**Comboio, provas e teto**

- **Mudança de casa.** Os nomes têm uma definição no registrador e são importados pelo serviço. Não há dependência inversa encontrada. Comboio compatível estaticamente. `app/ponto/registro_batida.py:341`, `app/ponto/services/intervalo_admin.py:18`. Implantação efetiva [nao verificado].
- **Regressão de chão.** O registrador não consulta confirmação de intervalo na criação. Alterações de batidas comuns não acionam a derrubada. `app/ponto/registro_batida.py:175`, `:455`, `:478`, `:554`.
- **Mutantes anteriores.** O placar registra m1–m12 mortos pelas conferências correspondentes de união, dupla, limites, entrega, queda, lavra, permissão, Resolver e consultas. `x_7_placar.txt:13` (anexo), `app/ponto/tests/test_intervalo_admin.py:63`, `:95`, `:102`, `:140`, `:160`, `:177`, `app/ponto/tests/test_intervalo_admin_eventos.py:27`, `:64`.
- **Curas.** m13–m16 e m14b reproduzem os defeitos anteriores. m17 comprova a necessidade de relavrar, função que já existia antes desta volta. `x_7_placar.txt:25`, `x_2_so_a_volta.patch` (anexos). RED executado integralmente sobre a versão anterior [nao verificado].
- **Teto.** Recontagem das adições informadas: **390/390 produto, 340/340 teste**. Os quatro arquivos novos conferem com 205, 213, 68 e 47 linhas. Numstat independente [nao verificado], pois a cópia não contém metadados Git. `x_3_construtor.md` (anexo). [nao verificado]
- **Proibido.** Os diffs fornecidos preservam motor, turnos, escala, folha, crons, migrations e documentação. Sem juiz novo, exceção nominal ou afrouxamento identificado de teste. Proteção K10 presente e nenhuma barreira de chão acrescentada. `x_1_peca.patch`, `x_2_so_a_volta.patch` (anexos), `app/ponto/registro_batida.py:175`, `:374`. Rito completo do PROXIMO [nao verificado].

**Fila — seis itens**

- F1. Trava adicional de Empresa também na recusa GPS comum e no lote comum, já introduzida na peça anterior. `app/chamados/services/acoes_chamado.py:395`, `app/chamados/services/regularizacao_ext.py:115`.
- F2. Concorrência com aprovação mensal sem serialização pela empresa. `app/ponto/services/fechamento.py:1647`, `:1659`.
- F3. Cobertura da porta real do celular, calendário anterior à peça e todas as rubricas do vizinho. `app/ponto/tests/test_intervalo_admin.py:82`, `app/ponto/tests/test_intervalo_admin_eventos.py:21`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:18`.
- F4. Resultados dos mutantes `n` citados não constam no placar fornecido [nao verificado].
- F5. Dois `except Exception` permanecem da primeira peça. A última volta acrescentou somente a captura específica do lote. `app/ponto/services/intervalo_admin.py:204`, `app/ponto/views.py:3541`, `app/chamados/services/regularizacao_ext.py:109`.
- F6. Motivo de recusa pode ser sobrescrito por outra dupla examinada. `app/ponto/services/intervalo_admin.py:61`.



## 31/12 23:49 · sessao ad704f98a413 · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/he_diaria.py:127

Diff entregue na cópia, com o teto exato de **255/255 linhas de produto e 218/218 de teste**, medido por `git diff --numstat HEAD^`. [nao verificado]

### Entrega

| Ponto | Alteração |
|---|---|
| W-0 | Restaurada a dúvida integral pela volta da pausa. `app/ponto/calculador/noturno.py:69` |
| W-1 | Pendência pelo saldo autorizável, considerando tolerância, minutos legais e possível alteração da devolução. Cotas conhecidas preservadas. `app/ponto/calculador/he_diaria.py:127` |
| W-2 | Descanso entre blocos exige o piso de 15 minutos e identidade da jornada. `app/ponto/calculador/pontualidade.py:110` |
| W-3 | Abono integral preservado nas três guardas. `app/ponto/calculador/pontualidade.py:97` |
| W-4 | Recusa integral alcança indenizado zero. Causa da consulta preservada na guarda mista. `app/ponto/calculador/noturno.py:78` |
| W-5 | Retirado conforme W-0. `app/ponto/calculador/noturno.py:69` |
| W-6 | Comparação das duas hipóteses de pausa devida, considerando cadastro e ajuste individual. `app/ponto/calculador/intrajornada.py:29` |

### RED e defeitos plantáveis

Motivos do vermelho identificados por leitura. Execução na BASE e morte dos mutantes [nao verificado].

**W-1** — `test_B05_B08_tolerancia_ponta_e_classe`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:58`.

- RED esperado: pendência 20 em vez de 10.
- Mutante em `app/ponto/calculador/he_diaria.py:137`.
- Trocar `max(0,total-extra)` por `fora`.

**W-2** — `test_H13_saida_no_almoco`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:113`.

- RED esperado: o vão de dez minutos libera indevidamente a antecipada.
- Mutante em `app/ponto/calculador/pontualidade.py:115`.
- Trocar `not descanso` por `not any(r.fonte=='batida' for r in rs)`.

**W-3** — `test_B14_dia_misto_com_classificacao`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:138`.

- RED esperado: T8 apaga os zeros do abono integral.
- Mutante em `app/ponto/calculador/pontualidade.py:143`.
- Trocar a atribuição por `resposta[dia] = pendente._replace(causa=causa)`.

**W-4** — `test_V4_alcance_das_duvidas`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:150`.

- RED esperado: indenizado zero e recusa integral devolvem HE indeterminada.
- Mutante em `app/ponto/calculador/noturno.py:79`.
- Acrescentar `and getattr(intrajornada.get(dia),'indenizado',None) != 0` à condição.

**W-6** — `test_B11_B12_curta_e_folga`, `app/ponto/tests/test_v3_intrajornada_julgada.py:126`.

- RED esperado: consulta falhada devolve devido zero onde deveria existir dúvida.
- Mutante em `app/ponto/calculador/intrajornada.py:29`.
- Substituir a construção das duas hipóteses por `pisos = {piso}`.

### Ressalvas para a verificação

- O caso de origem usa janela desligada no teste. Com janela ativa, a exclusão da entrada antecipada permanece regida por `app/ponto/calculador/pausa_janela.py:124`. A resposta de trabalho nesse cenário [nao verificado].
- O teto permitiu um RED por ponto. Os casos adicionais de conversão legal, devolução incerta e equivalência da pausa efetiva ainda precisam de confirmação [nao verificado].
- AST dos seis arquivos alterados e `git diff --check` passaram. Suíte, bateria anterior, mutantes e igualdade do dinheiro [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0**

## 31/12 23:47 · sessao 39d3be9599d4 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 6 | proximo: proteger as marcas a 480 e repetir a prova | onde: app/templates/colaboradores/lista.html:18-22

### 1. Pronto, item por item

- **L-1 — Entregue.** Título `h1` com total. `app/templates/colaboradores/lista.html:29`.
- **L-2 — Entregue.** Quatro campos do modelo, sem lupas. `app/templates/colaboradores/lista.html:41-57`, `app/templates/core/_filtro_praca.html:3-7`.
- **L-3 — Entregue.** Sete colunas, letra 11, altura 28, chaves e valores preservados. `app/templates/colaboradores/partials/_lista_tabela.html:2-46`.
- **L-4 — Parcial.** Marcas corretas, porém falta proteção contra corte no celular. `app/templates/colaboradores/lista.html:18-22`.
- **L-5 — Entregue.** Três botões com medidas da casa. `app/templates/colaboradores/lista.html:30,58-59`.
- **L-6 — Entregue.** `data-nome` na linha. `app/templates/colaboradores/partials/_lista_tabela.html:16`.
- **L-7 — Entregue.** Nome e paginadores são botões nativos. `app/templates/colaboradores/partials/_lista_tabela.html:21,59,63`.
- **L-8 — Entregue.** Pelo patch fornecido, nenhuma mudança de view, permissão ou JavaScript de produto. `app/colaboradores/views.py:1256-1325`.
- **L-9 — Parcial.** Quebra dos filtros e rolagem preservadas. Proteção das marcas incompleta. `app/templates/colaboradores/lista.html:10,18-22,40`.
- **L-10 — Parcial.** Prova de navegador construída e verde no placar fornecido, com lacunas abaixo. `app/colaboradores/tests/test_lista_no_modelo.py:12-87`.
- **L-11 — Entregue.** Entrada na guarda e cobrança explícita do título. `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.
- Fotografias, RED anterior à cura e AVISO AO RONALD [nao verificado].

### 2. Informação e celular

**Bloqueio 1.** A proteção das marcas por flex só funciona a partir de 769px. A 480px, `senha` e `rev` disputam espaço com o texto, dentro de células com `overflow:hidden`. As marcas cresceram de 9 para 11px e ganharam padding. Há larguras de coluna em que a marca antiga cabia e a nova fica cortada. `app/templates/colaboradores/lista.html:15-22`, `app/static/css/hasner-ponto.css:442-456,512-519`.
- A prova de 480 termina após conferir quebra e rolagem. A ocorrência visual exata do corte nessa execução [nao verificado]. `app/colaboradores/tests/test_lista_no_modelo.py:32-33`.
- Nome, cargo, empresa, posto, situação e admissão continuam presentes. O posto conserva o truncamento anterior de 30 caracteres. `app/templates/colaboradores/partials/_lista_tabela.html:18-46`.

### 3. Gesto e nome na gaveta

- Clique no nome, clique na linha e Enter no nome chegam ao mesmo `onclick` da linha. O botão não possui segundo manipulador e seu `type="button"` impede submissão nativa. `app/templates/colaboradores/partials/_lista_tabela.html:16-21`.
- Paginadores preservam `page`, `q`, `situacao`, `empresa`, `praca`, `order` e `hx-push-url`. `app/templates/colaboradores/partials/_lista_tabela.html:59-63`.
- Aspas, apóstrofo e sinal de menor passam pelo escape normal do Django. O leitor usa `getAttribute` e o título usa `textContent`. `app/templates/colaboradores/partials/_lista_tabela.html:16,19`, `app/templates/core/_drawer_generico.html:18,118-128`.
- A prova cobra título exato e uma abertura por gesto. `app/colaboradores/tests/test_lista_no_modelo.py:24-27`.

### 4. Filtro comum e CSS

Nas nove inclusões, a mudança de praça é a mesma: borda nova e retirada da lupa. Permanecem largura de 150px, fonte, padding, canto, escolha, lista suspensa e sombra de foco. `app/templates/core/_filtro_praca.html:3-35`, `app/static/css/hasner-ponto.css:308-348`.

- Colaboradores e Postos. `app/templates/colaboradores/lista.html:57`, `app/templates/colaboradores/postos.html:36`.
- Afastados, Atestados e Absenteísmo. `app/templates/relatorios/afastados.html:18`, `app/templates/relatorios/atestados.html:22`, `app/templates/relatorios/absenteismo.html:20`.
- Benefícios, Horas do mês, Inconsistências e Férias vencendo. `app/templates/relatorios/beneficios_consolidado.html:30`, `app/templates/relatorios/horas_mes.html:26`, `app/templates/relatorios/inconsistencias.html:20`, `app/templates/relatorios/ferias_vencendo.html:24`.

O CSS novo mora no template da lista. Seus seletores correspondem aos elementos da tabela e não encontrei correspondência na gaveta. `app/templates/colaboradores/lista.html:15-22`, `app/templates/colaboradores/partials/_lista_tabela.html:20-31,59-63`.

### 5. Provas e fila

O placar fornecido registra cinco execuções da cura verdes e oito mutantes derrubados. Os totais esperados são escritos à mão, mas há seis pontos de fila. `app/colaboradores/tests/test_lista_no_modelo.py:34-85`.

1. Registrar Férias sem cor, conforme o aval. `app/templates/colaboradores/partials/_lista_tabela.html:42`.
2. IDs esperados saem da própria view testada. Uma ordenação errada comum aos dois caminhos pode passar. `app/colaboradores/tests/test_lista_no_modelo.py:69-71`.
3. Cobrar todos os filtros no endereço e nos campos após paginar. Hoje a prova confere página e IDs. `app/colaboradores/tests/test_lista_no_modelo.py:28-30`.
4. Cobrar cor computada e visibilidade integral das marcas, inclusive a 480. `app/colaboradores/tests/test_lista_no_modelo.py:32-33,43-44`.
5. Cobrar também clique direto na linha e nome com sinal de menor. `app/colaboradores/tests/test_lista_no_modelo.py:24-27,63`.
6. Medir igualdade das consultas antes e depois. O teto existente de 14 não prova igualdade. `app/core/tests/test_selo_performance.py:157,422-424`.

### 6. Teto e proibidos

Pelo patch fornecido, **36/50 linhas de produto e 90/90 de teste**. Nenhum caminho proibido alterado. `app/templates/colaboradores/lista.html:15`, `app/templates/colaboradores/partials/_lista_tabela.html:16`, `app/templates/core/_filtro_praca.html:3`, `app/colaboradores/tests/test_lista_no_modelo.py:87`.

Numstat contra o pai [nao verificado]. A cópia não contém o repositório Git.

## 31/12 23:44 · sessao 607949d310d1 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/chamados/tests/test_central_supervisor.py:33

Cura e testes entregues na cópia. HEAD confirmado em `8019f049256b34c875ebc0bcc15e4a710c12f1c3`, sem commit.

### Decisões

| Decisão | Implementação |
|---|---|
| S-1 | Conta única por `donos_dos_postos`, com postos efetivos ordenados e subconsulta de colaboradores. `app/colaboradores/services/estrutura.py:260` |
| S-2 | Consulta comum e validações de Equipe usam o mesmo recorte. `app/chamados/services/painel.py:135`, `:293` |
| S-3 | ETag incorpora o supervisor e seus postos efetivos. `app/chamados/views.py:994`, `:998` |
| S-4 | Campo opcional entre Praça e Urgência, com `autocomplete="off"`. `app/templates/core/_filtro_campos.html:33` |
| S-5 | Opções vindas da Gestão de campo, carregadas depois do retorno HTMX. `app/chamados/views.py:874`, `:878` |
| S-6 | Valor fora da lista preservado, com recorte vazio. `app/chamados/views.py:879`, `app/colaboradores/services/estrutura.py:265` |
| S-7 | Resolver guarda o supervisor atual na volta. O destino recebe lado, empresa, busca e praça. `app/templates/chamados/painel_gestao.html:590`, `:598` |
| S-8 | Memória e contador de Mensagens incorporam o supervisor. `app/templates/chamados/painel_gestao.html:202`, `:205` |
| S-9 | Provas escritas para origem, contraexemplos, navegador, Equipe, cobrança, lote e consultas. `app/chamados/tests/test_central_supervisor.py:33`, `:50`, `:63`, `:75`, `app/chamados/tests/test_e5b_cobrar_massa.py:96` |

### Censo A

| Leitor | Situação e referência |
|---|---|
| Entrada da Central | Feito. `app/chamados/views.py:864` |
| Consulta comum | Feito. `app/chamados/services/painel.py:135` |
| Universo vivo | Feito. `app/chamados/services/painel.py:157` |
| Fila | Feito. `app/chamados/services/painel.py:192` |
| Lista por pessoa | Feito. `app/chamados/services/painel.py:369`, `:551` |
| Detalhada | Feito. `app/chamados/services/painel.py:371`, `:467` |
| Contadores de estados | Herdam a consulta recortada. `app/chamados/services/painel.py:224` |
| Pílulas | Herdam a partição recortada. `app/chamados/services/painel.py:244` |
| Mensagens | Herdam a partição recortada. `app/chamados/services/painel.py:245` |
| Equipe, resoluções humanas e automáticas | Herdam a consulta comum. `app/chamados/services/painel.py:269`, `:279`, `:303` |
| Equipe, validações | Feito expressamente. `app/chamados/services/painel.py:293` |
| Placar vivo, navegador | Feito. `app/templates/chamados/painel_gestao.html:260` |
| Placar vivo, servidor | Feito. `app/chamados/views.py:994`, `:1036` |
| ETag | Feito. `app/chamados/views.py:998` |
| Gravado, página | Leitura condicionada à ausência de supervisor. `app/chamados/services/painel.py:254` |
| Gravado, placar | Feito pela tupla cumulativa. `app/chamados/views.py:1017` |
| Paginação por pessoa | Feito nos dois sentidos. `app/templates/chamados/partials/_lista_resumo.html:12`, `:17` |
| Paginação Detalhada | Feito nos dois sentidos. `app/templates/chamados/partials/_paginacao_chamados.html:6`, `:11` |
| Recorte efetivo | Feito nos dois modos. `app/templates/chamados/partials/_lista_resumo.html:2`, `app/templates/chamados/partials/_lista_chamados.html:2` |
| Volta de contexto | Herda o recorte publicado. `app/templates/core/_posicao_volta.html:66` |
| Memória de Mensagens | Feito. `app/templates/chamados/painel_gestao.html:202` |
| Pessoas retidas | A interseção existente usa os grupos recortados. `app/chamados/services/painel.py:361`, `:519` |
| Contador ao abrir fio | Feito. `app/templates/chamados/painel_gestao.html:476`, `app/chamados/views.py:1074` |
| Cobrar TODOS, navegador | Feito. `app/templates/chamados/painel_gestao.html:62` |
| Cobrar TODOS, servidor | Feito na consulta e no recorte assinado. `app/chamados/views_cobrar.py:164`, `:174`, `:236` |
| Arquivar em lote | Feito. `app/chamados/views_arquivar.py:141` |
| Busca e pedidos da lista | Incluem o nono campo pelo `hx_include` canônico. `app/chamados/views.py:889`, `app/templates/core/_filtro_busca.html:9` |
| Troca de modo, etiqueta e Limpar | Herdam `filtrosDaTela` e `pedirLista`. `app/templates/chamados/painel_gestao.html:348`, `:364`, `:624`, `:630` |

### S-10 e S-11

- **S-10:** conferência ampliada para qualquer marca com `hx-include`, independentemente de maiúsculas e minúsculas. Conferi isoladamente a expressão com as duas plantas fornecidas. As cinco afirmações permanecem no contrato. A execução do teste está [nao verificado]. `app/chamados/tests/test_contract_filtros_painel.py:29–80`
- **S-11:** `lavrado_em` passou a ser a hora fixa da cena mais uma hora, posterior à leitura inicial. `app/chamados/tests/test_central_filtro.py:100`

### Teto

Contagem obtida por `git diff --numstat HEAD`, somada ao arquivo novo.

| Categoria | Linhas que entram | Teto |
|---|---:|---:|
| Produto | 70 | 70 |
| Testes existentes | 38 | | [nao verificado]
| Novo `test_central_supervisor.py` | 93 | |
| Exceção S-10 | −1 | |
| **Total de testes** | **130** | **130** | [nao verificado]

A linha adicional de formatação da expressão de S-10 foi computada dentro do teto. Incluí a atualização da prova preexistente dos cinco campos no Modelo da Casa, conforme o item F do dossiê. `app/core/tests/test_modelo_da_casa.py:90`

A análise sintática dos Python, o limite de 160 colunas nas linhas acrescentadas e `git diff --check` passaram.

### Doze defeitos para plantar

Os testes indicados são candidatos à conferência da sessão. A queda efetiva de cada mutante está [nao verificado]. [nao verificado]

| Nº | Trecho literal → troca | Teste esperado vermelho | [nao verificado]
|---:|---|---|
| 1 | Remover `posto__ativo=True,` do filtro de vínculos. `app/colaboradores/services/estrutura.py:251` | `test_origem_e_combinacoes`, `app/chamados/tests/test_central_supervisor.py:33` |
| 2 | `donos.setdefault(vinculo.posto_id, vinculo.supervisor)` → `donos[vinculo.posto_id] = vinculo.supervisor`. `app/colaboradores/services/estrutura.py:256` | `test_origem_e_combinacoes`, `:33` |
| 3 | `aplicar = Colaborador.objects.exclude if valor == 'sem' else Colaborador.objects.filter` → `aplicar = Colaborador.objects.filter`. `app/colaboradores/services/estrutura.py:269` | `test_origem_e_combinacoes`, `:33` |
| 4 | `if f_supervisor not in ('', None):` → `if f_supervisor == 'sem' or str(f_supervisor).isdigit():`. `app/chamados/services/painel.py:133` | `test_origem_e_combinacoes`, `:33` |
| 5 | `_valid_base = _valid_base.filter(disputa__colaborador_id__in=recorte[1])` → `_valid_base = _valid_base.all()`. `app/chamados/services/painel.py:293` | `test_equipe_e_etag_por_dono`, `:50` |
| 6 | Remover `f_supervisor` da tupla em `not any(...)`. `app/chamados/services/painel.py:254` | `test_equipe_e_etag_por_dono`, `:50` |
| 7 | `recorte[0] if recorte else ()` → `()`. `app/chamados/views.py:998` | `test_equipe_e_etag_por_dono`, `:50` |
| 8 | `filtros.append(request.POST.get('supervisor_id', ''))` → `filtros.append('')`. `app/chamados/views_cobrar.py:164` | `test_filtro_colab_respeitado`, `app/chamados/tests/test_e5b_cobrar_massa.py:96` |
| 9 | `request.POST.get('supervisor_id', ''),` → `'',`. `app/chamados/views_arquivar.py:141` | `test_consultas_e_lote`, `app/chamados/tests/test_central_supervisor.py:63` |
| 10 | `'praca_id','supervisor_id','colab_id'` → `'praca_id','colab_id'` em `chaveLista`. `app/templates/chamados/painel_gestao.html:202` | `test_origem_no_navegador`, `app/chamados/tests/test_central_supervisor.py:75` |
| 11 | Remover `'f-supervisor',` da lista de campos de `abrirResolver`. `app/templates/chamados/painel_gestao.html:590` | `test_abre_com_filtros_da_tela_mesmo_sem_resposta`, `app/chamados/tests/test_smoke_central_abre_resolver.py:46` |
| 12 | Inserir `<button type="button" hx-get="?modo=lista" hx-include="#busca">Prova</button>` após o include dos campos. Repetir com tag e atributos em maiúsculas. `app/templates/chamados/painel_gestao.html:160` | `test_01_todo_hx_include_carrega_o_conjunto_completo`, `app/chamados/tests/test_contract_filtros_painel.py:29` |

### Provas pendentes

- RED nos testes sobre a base, queda dos doze mutantes e suíte [nao verificado]. [nao verificado]
- Geometria a 1920 e 1366, números 6/9, 3/4 e 5/7, e consultas constantes em execução [nao verificado]. `app/chamados/tests/test_central_supervisor.py:33`, `:63`, `:75`
- O ramo de mouse abre o seletor por clique real e usa teclas nativas para escolher a opção. A seleção diretamente no menu nativo apenas pelo mouse está [nao verificado]. `app/chamados/tests/test_central_supervisor.py:80`
- Identidade byte a byte dos demais consumidores [nao verificado]. `app/chamados/tests/test_central_filtro.py:38`

**LEI-AKITA:** origem `app/colaboradores/services/estrutura.py:260`, testemunha `app/chamados/services/painel.py:114`, RED `app/chamados/tests/test_central_supervisor.py:33`, demais leitores no Censo A, juízes novos = 0, padrão Single Source of Truth.

PERGUNTAS DE LEI: 0

## 31/12 23:37 · sessao 74eaff7bdfbd · SMOKE-SUPERVISAO-CAMPO-FOCO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED e 12 rodadas | onde: app/core/tests/test_smoke_supervisao_campo.py:53

Cura aplicada na cópia, sem commit. [nao verificado]

- **F-1.** A contagem permanece ativa até a resolução de `text()` e a próxima tarefa do navegador, após a troca do quadro. (`test_smoke_supervisao_campo.py:53-59`, `_supervisores_script.html:254-259`)
- **F-2.** Respostas 2xx e 409 chegam a `text()` nas linhas 254, 599 e 667 do script. Redirecionamento e HTTP 500 são rejeitados nas linhas 165-166. Expiração e cancelamento rejeitam a promessa antes de criar a resposta. (`test_smoke_supervisao_campo.py:44-59`)
- **F-3.** O `text()` da resposta presa é preservado pelo `bind`. (`test_smoke_supervisao_campo.py:52-56`)
- **F-4.** Prazo e conferência estrita do foco preservados. (`test_smoke_supervisao_campo.py:84,103,308`)

**Teto:** 5 inserções, 0 remoções, 1 arquivo, zero alterações de produto, conforme `git diff --numstat HEAD`. Sintaxe Python e `git diff --check` aprovados.

**RED para plantar**

Substituir temporariamente a linha 52 pelo trecho abaixo, imediatamente antes da cura. O atraso incide sobre o quinto pedido, correspondente à releitura após a recusa.

```javascript
    if (resposta.presa) retorno.text = async () => resposta.corpo;
    if (leituraPagina && resposta === respostas[4]) {
      const ler = retorno.text.bind(retorno);
      retorno.text = async () => {
        await new Promise(resolve => setTimeout(resolve, 200));
        return ler();
      };
    }
```

- **Mutante:** retirar as cinco linhas da cura, mantendo o atraso plantado.
- **RED esperado:** `Foco perdido quando o posto saiu da lista`. (`test_smoke_supervisao_campo.py:308`) [nao verificado]
- **Verde esperado:** a conferência acontece após a devolução do foco. (`_supervisores_script.html:289,325`) [nao verificado] [nao verificado]

Suíte, banco e 12/12 rodadas [nao verificado], conforme a restrição de execução. [nao verificado]

## 31/12 23:37 · sessao fdb33edcec24 · O280 · leitura · origem=Code

RESUMO: redução possível, W-1 precisa de correção | proximo: volta 3 | onde: CLAUDE.md:277–282

C = `app/ponto/calculador/`. T = `app/ponto/tests/`. Anexos conforme o texto fornecido. Numstat independente contra o pai [nao verificado].

**1. REGRA**

- O aval determina guardar quando “Passou disso, ou acabaram as voltas”. Hoje nenhuma dessas condições ocorreu. `x_3_aval_e_contratos.md:21`. [nao verificado]
- A ENTRADA-DE-OBRA diz literalmente “Dentro do teto, o LACO decide pela lei viva entre continuar, reduzir escopo ou redesenhar.” `CLAUDE.md:278–279`.
- Os achados impedem o pouso. Nenhuma linha examinada obriga a guardar antes da terceira volta. `CLAUDE.md:166–172,230–234`. [nao verificado]

**2. W-0 CONFIRMADO**

- Retirar `volta_incerta`, restaurar `if causas:` e retirar as linhas 78–93 devolve o retorno anterior à volta 2, com números indeterminados e causa escrita por rubrica. Igualdade com o pai original [nao verificado]. `C/noturno.py:69–93`.
- Saem 17 linhas de produto e quatro de teste. `T/test_v3_he_diaria_dos_julgados.py:149–152`.
- Nenhuma resposta expressa do dono exige V-4(b). A entrega retirada nasceu no contrato da sessão. `x_3_aval_e_contratos.md:6–11`.
- Alcance fornecido: 34 dias de 27.333. O alcance posterior à redução [nao verificado]. `x_5_alcance.txt:9–31`.

**3. CURAS E CONTRAEXEMPLOS**

**W-1 — A fórmula literal é insuficiente.** Uma substituição, incremento zero no numstat estimado. `C/he_diaria.py:131`.

- Base 470 + ponta 20 − previsto 480 = pendência 10. Com declarada de 10, base 480 e ponta 20, pendência 10, decidida 10, autorizada 20. `C/he_diaria.py:117–136`.
- B09 exige teto efetivo 480 e desconto do excedente legal já decidido. 617,142857 − 480 = 137,142857 decididos, pendência zero. Mais 30 minutos noturnos na saída produzem 34,285714 legais pendentes. `C/he_diaria.py:122–131`.
- Contraexemplo: escala 08–13, pausa 10–11, marcas 08:30/10/10:30/15. Base 240, fora 120, devolução atual zero. Autorizado, trabalho 360, devolução 30, HE 90. W-1 daria 120. `C/intrajornada.py:25–38,79–85`.
- A entrada excluída pode faltar nos trechos de trabalho. A conversão legal precisa considerar isso. `C/pausa_janela.py:119–130`.
- Preservar B05: cinco minutos tolerados dão zero, seis dão seis. Aplicar a tolerância também ao total autorizável. `C/he_diaria.py:129–130`; `T/test_v3_he_diaria_dos_julgados.py:38–44`.
- Redução corrigida: calcular o número quando demonstrável. Quando a autorização puder mudar a devolução ou faltar a medida legal da ponta, publicar pendência indeterminada com causa, preservando cotas decididas. Orçamento de nove linhas adicionais de produto e uma de teste [nao verificado]. [nao verificado]

**W-2 — Até seis linhas adicionais de produto.** Importar o piso e exigir pausa interna batida ou vão de pelo menos 15 minutos entre blocos da mesma identidade. `app/ponto/turnos.py:496,541–543`; `C/pausa_janela.py:82–107`.

- Vão de 45 minutos: antecipada 285. Vão de dez minutos: antecipada indeterminada com causa F5-S. Vão entre jornadas distintas também não resolve. `C/pontualidade.py:108–109,154–158`.
- Parametrizar o teste existente permite recuperar uma linha [nao verificado]. `T/test_v3_he_diaria_dos_julgados.py:111–119`.

**W-3 — Até quatro linhas adicionais de produto.** Reutilizar a base de abono nas três guardas, conservando cada causa. `C/pontualidade.py:95–96,113,125–141`.

- Previsto indisponível ou duas pausas batidas para uma cadastrada: desconto zero, teto e tolerância indeterminados, causa dupla. Sem abono, permanece a dúvida. `app/escala/utils.py:559–560`; `C/pontualidade.py:135–141`.
- Parametrização das três guardas: três linhas adicionais de teste, estimadas. `T/test_v3_he_diaria_dos_julgados.py:137–138`.

**W-4 — Até duas linhas adicionais de produto.** A recusa integral deve independer de `indenizado != 0`. Preservar também a causa da consulta falhada. `C/noturno.py:95–104`.

- Trabalho 1.140, noturno 300, HE zero se ambas recusadas. Uma recusa e silêncio deixam dúvida. `T/test_v3_he_diaria_dos_julgados.py:140–148`.
- Contraexemplo sintético: indenizado zero e duas jornadas classificadas como normais também podem alcançar a guarda de dúvida. Ocorrência pela porta real [nao verificado]. `C/noturno.py:95–103`.

**W-6 — Seis linhas adicionais de produto, estimadas.** Comparar obrigação efetiva pela base e pelo trabalho real, considerando cadastro e ajuste individual. `C/intrajornada.py:25–38`.

- Base 240, trabalho 390: devido zero ou 60; falha deixa dúvida com causa. Base 375, trabalho 390: devido 60 em ambas.
- Contraexemplo da comparação dos pisos brutos: base 300, trabalho 390, cadastro e ajuste comprovado de 30. Devido 30 em ambas. `C/intrajornada.py:28–38`.
- B04 conserva a declarada. A nova indeterminação da devolução também exige preservar sua cota antes do retorno antecipado. `C/he_diaria.py:109–146`; `T/test_v3_he_diaria_dos_julgados.py:30–36`.
- Três linhas adicionais de teste, estimadas. `T/test_v3_intrajornada_julgada.py:125–128`.

**4. SOMA**

- Produto: **255** = 245 − 17 + 9 + 6 + 4 + 2 + 6.
- Teste: **218** = 216 − 4 + 1 − 1 + 3 + 0 + 3. [nao verificado]
- São orçamentos da tentativa reduzida. Cobertura completa dos novos contraexemplos, mínimo efetivo e numstat comprovado [nao verificado].

**5. DECISÃO — `volta 3`**, pela autorização de reduzir dentro do teto. `CLAUDE.md:278–279`.

Contrato final:

- W-0. Restaurar a dúvida integral com causa da volta da pausa. Enfileirar antes da fatia 12. `C/noturno.py:67–93`.
- W-1. Conservar pendência mais decidida igual à autorizável, considerada a régua, devolução e tolerância. Onde a conservação não puder ser demonstrada, dúvida com causa e fila antes da troca. `C/he_diaria.py:117–146`.
- W-2. Exigir descanso real de pelo menos 15 minutos, da mesma jornada. `C/pontualidade.py:108–109`.
- W-3. Garantir desconto zero nas três guardas de abono integral. `C/pontualidade.py:123–141`.
- W-4. Recusa integral zera a dobra quando o dia passa pela guarda inicial. Preservar causas específicas. `C/noturno.py:95–104`.
- W-5. Sai com W-0. `C/noturno.py:78–93`.
- W-6. Comparar obrigação efetiva nas duas hipóteses e preservar B04. `C/intrajornada.py:25–38`; `T/test_v3_he_diaria_dos_julgados.py:30–36`.
- RED, defeitos plantados, bateria, suite inteira e prova de dinheiro igual continuam exigidos. `app/docs/CORTES.md:3913–3914`; `x_3_aval_e_contratos.md:25`.
- **Passou de 255/218 ou a leitura da volta 3 segurou, guarda sem nova pergunta.** `x_3_aval_e_contratos.md:21`. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 23:34 · sessao e7e3d8131264 · - · - · origem=Ronald (tmux)

W-1 funciona em relógio quando a devolução não muda. A substituição da linha 131 não aumenta o numstat informado. `he_diaria.py:117–136`.

- Base 470, fora 20, previsto 480: pendência 10.
- Base 480, fora 20, declarada 10: pendência 10, decidida 10, autorizada 20.
- Trabalho 530, devolução 30, previsto 480: pendência 20.
- B09: 617,142857 legais, teto 480, HE decidida 137,142857, pendência zero. A fórmula precisa descontar essa HE decidida e usar o teto efetivo. `test_v3_he_diaria_dos_julgados.py:63–69`.
- B09 com saída às 10:30: pendência 34,285714 legais. Os 30 minutos de relógio exigem conversão. `he_diaria.py:122–128`.
- Contraexemplo em relógio: escala 08–13, pausa 10–11, marcas 08:30/10/10:30/15. Sem autorização, base 240 e devolução zero. Autorizada, trabalho 360 e devolução 30. HE 90, enquanto W-1 retorna 120. `intrajornada.py:25–38,79–85`.
- A entrada excluída pode faltar em `trabalho`, impedindo recuperar toda a medida legal pela diferença entre trabalho e base. `pausa_janela.py:119–130`.
- B05 preserva 5 minutos tolerados e paga 6 quando ultrapassa a tolerância. `he_diaria.py:129–130`, `test_v3_he_diaria_dos_julgados.py:38–44`.

Uma projeção integralmente autorizada, reaproveitando o produtor atual, poderia resolver a conservação incluindo devolução e régua legal. Estimativa de 12–16 linhas de produto e pelo menos 4 de teste, integração e numstat [nao verificado]. Sem tal projeção, a redução precisa declarar como tratar os casos em que não consegue demonstrar o valor pendente. [nao verificado]

## 31/12 23:34 · sessao 4df59be6deff · SMOKE-SUPERVISAO-CAMPO-FOCO · leitura · origem=Code

RESUMO: corrida na espera da sonda | proximo: curar o teste | onde: app/core/tests/test_smoke_supervisao_campo.py:54

**1. Linha do tempo**

- O anexo registra cinco pedidos e somente `so_a_releitura` concluída. A queda ocorre no segundo `dar`. (x_1_queda.txt:1-2, anexo fornecido; arquivo local ausente)
- A primeira gravação funciona, a releitura falha com 500 e `relerDaGaveta()` recupera a lista. (test_smoke_supervisao_campo.py:1491-1494)
- O segundo clique põe foco no botão `+`. O POST recebe 409 porque Norte já pertence a Bruno. (test_smoke_supervisao_campo.py:302,1495-1498)
- A tela publica a recusa e inicia o GET, mantendo o quadro antigo enquanto aguarda o HTML. (_supervisores_script.html:363-389)
- A sonda decrementa `lendoPagina` assim que entrega o `Response`, antes de terminar `response.text()`. (test_smoke_supervisao_campo.py:51-54)
- **Passa:** GET → leitura do corpo → troca do quadro → devolução do foco → `gravou` → conferência.
- **Cai:** GET → `lendoPagina = 0` → `gravou` → conferência prematura → leitura do corpo ainda pendente. (test_smoke_supervisao_campo.py:98,303; _supervisores_script.html:254-259)
- O elemento efetivamente focado durante as duas quedas [nao verificado].

**2. É o teste.** [nao verificado]

A conferência exige foco no quadro enquanto o botão antigo ainda pode existir. A tela guarda o foco, substitui o HTML, redesenha e devolve o foco ao quadro se o botão desapareceu, tudo sincronamente. (_supervisores_script.html:278-289,297-326)

Uma pessoa usando teclado recebe esse foco ao terminar a releitura. A existência de perda permanente nessa corrida [nao verificado].

**3. Cura na origem**

Em `test_smoke_supervisao_campo.py:52-54`, inserir cinco linhas antes de `return retorno;`:

```javascript
    if (leituraPagina && (retorno.ok || retorno.status === 409)) {
      const ler = retorno.text.bind(retorno);
      lendoPagina++;
      retorno.text = () => ler().finally(() => setTimeout(() => lendoPagina--, 0));
    }
```

O contador passa a cobrir a leitura do corpo até a próxima tarefa do navegador. A conferência estrita do foco continua em `test_smoke_supervisao_campo.py:303`.

**4. Como provar**

Prender `Response.text()` do quinto pedido. Liberar o corpo somente na tarefa seguinte à primeira avaliação de `gravou` com o aviso de recusa. Hoje a conferência dispara antes da troca. Com a cura, espera a troca e confere o foco. (test_smoke_supervisao_campo.py:51-54,78-98,303)

Ensaio determinístico proposto, execução [nao verificado].

**5. Outro teste** [nao verificado]

`test_historico_espera_a_gravacao_e_a_releitura_mesmo_quando_falha` tem a mesma janela ao abrir o histórico imediatamente após `gravou` na recusa. (test_smoke_supervisao_campo.py:886-888,904-906) Queda efetiva nesse teste [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 23:34 · sessao 7112c30f5b94 · - · - · origem=Ronald (tmux)

W-2: cura localizada na pontualidade, até +6 adições contra o pai, estimadas. Pausa interna batida já tem piso de 15 minutos. Vão entre blocos precisa atingir o mesmo piso e pertencer à mesma jornada. `turnos.py:496,541–543`; `pausa_janela.py:82–107`; `pontualidade.py:108–109`.

- 08–11|11:45–12: trabalho 195, antecipada 285.
- 08–10|10:10–12: trabalho 230, antecipada e teto indeterminados, causa F5-S.
- Pausas entre jornadas distintas não liberam desconto.
- Teste parametrizado em `test_v3_he_diaria_dos_julgados.py:111–119`, preservando a checagem da HE, cabe em oito linhas contra nove atuais. [nao verificado]

W-3: mover `base` para depois da criação de `zeros`, reutilizá-la nas três guardas e preservar a causa individual. Até +4 adições contra o pai, estimadas. `pontualidade.py:95–96,113,125–141`.

- Previsto zero ativa a guarda de marcos/previsto.
- Duas pausas batidas para uma cadastrada ativam T8. `escala/utils.py:559–560`.
- Em ambas, abono integral implica descontos zero, teto e tolerância `None`, causa `('ausência integral', causa original)`.
- Parametrizar o teste existente em `test_v3_he_diaria_dos_julgados.py:137–138` para as três guardas custa +4 linhas com `subTest`. [nao verificado]

Juntos, W-2 e W-3 têm estimativa conservadora de +10 produto e +3 testes. Numstat efetivo contra o pai [nao verificado]. [nao verificado]

## 31/12 23:33 · sessao 82bf133ba177 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, oito mutantes e suíte | onde: app/colaboradores/tests/test_lista_no_modelo.py:85

Peça 1 construída na cópia, dentro dos dois tetos. A certificação permanece pendente. [nao verificado]

### Entrega L-1 a L-11

| Item | Entrega | Evidência |
|---|---|---|
| L-1 | Título `h1` com total | `app/templates/colaboradores/lista.html:29` |
| L-2 | Campos do modelo e retirada das lupas | `app/templates/colaboradores/lista.html:41-51`, `app/templates/core/_filtro_praca.html:3-7` |
| L-3 | Sete colunas com tipografia herdada e chaves preservadas | `app/templates/colaboradores/partials/_lista_tabela.html:2-46` |
| L-4 | Três marcas `badge-warn`, com espaço reservado junto a textos compridos | `app/templates/colaboradores/partials/_lista_tabela.html:22,31,34`, `app/templates/colaboradores/lista.html:18-22` |
| L-5 | Admitir, Filtrar e Limpar pelas classes da casa | `app/templates/colaboradores/lista.html:30,58-59` |
| L-6 | Nome entregue em `data-nome` | `app/templates/colaboradores/partials/_lista_tabela.html:16` |
| L-7 | Nome e paginadores ativáveis por teclado, com foco visível | `app/templates/colaboradores/lista.html:15-17`, `app/templates/colaboradores/partials/_lista_tabela.html:21,59,63` |
| L-8 | Reutilização da abertura existente e da consulta original | `app/templates/core/_drawer_generico.html:109-134`, `app/colaboradores/views.py:1256-1325` |
| L-9 | Quebra dos filtros e rolagem interna, com prova prevista a 480px | `app/templates/colaboradores/lista.html:10,40`, `app/colaboradores/tests/test_lista_no_modelo.py:32-33` |
| L-10 | Prova das 60 pessoas, duas cascas, dimensões, gestos, filtros, paginação, nomes e largura restaurada | `app/colaboradores/tests/test_lista_no_modelo.py:12-87` |
| L-11 | Entrada na guarda do modelo e expectativa explícita do título no smoke atrasado | `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167` |

### Teto

Contagem das linhas que entram, pelo `git diff --numstat HEAD` acrescido do arquivo novo.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| `app/templates/colaboradores/lista.html` | 17 | |
| `app/templates/colaboradores/partials/_lista_tabela.html` | 17 | |
| `app/templates/core/_filtro_praca.html` | 2 | |
| `app/colaboradores/tests/test_lista_no_modelo.py` | | 87 |
| `app/core/tests/test_modelo_da_casa.py` | | 2 |
| `app/core/tests/test_smoke_drawer_resposta_atrasada.py` | | 1 |
| **Total** | **36/50** | **90/90** |

A análise sintática dos três arquivos Python passou. A maior linha da prova nova tem 159 colunas (`app/colaboradores/tests/test_lista_no_modelo.py:35`).

### RED esperado e oito defeitos para plantar

Na base, a prova nova deve cair na cobrança do `h1`. O smoke atrasado deve cair na expectativa explícita do nome. [nao verificado]

Cada mutante abaixo deve ser plantado isoladamente após a cura.

| Nº | Arquivo e trecho literal | Troca | Cobrança que deve cair |
|---:|---|---|---|
| 1 | `lista.html:29` — `<h1>` | Restaurar `<span>` e fechamento correspondente | Título da casa, `test_lista_no_modelo.py:34` |
| 2 | `lista.html:44` — `class="hx-campo-filtro"` | Retirar a classe do campo situação | Medidas do campo, `test_lista_no_modelo.py:35-36` |
| 3 | `_lista_tabela.html:21` — `<strong>{{ c.nome }}</strong>` | Acrescentar `style="font-size:12px;"` ao `strong` | Letra 11, `test_lista_no_modelo.py:42` |
| 4 | `_lista_tabela.html:31` — `<span class="badge badge-warn">rev</span>` | Restaurar o selo rosa com `background:#fce7f3` e retirar `badge-warn` | Marca da casa, `test_lista_no_modelo.py:43-44` |
| 5 | `_lista_tabela.html:16` — `data-nome="{{ c.nome }}"` | Retirar o atributo | Nome escapado, `test_lista_no_modelo.py:25`, e smoke atrasado |
| 6 | `_lista_tabela.html:21` — `<button type="button" class="col-nome">` | Trocar o elemento completo por `span`, conservando o texto | Abertura pelo nome, `test_lista_no_modelo.py:20-27` |
| 7 | `_lista_tabela.html:63` — `<button type="button" ...>Próximo →</button>` | Restaurar a âncora sem `href`, conservando os atributos HTMX | Paginador nativo, `test_lista_no_modelo.py:29` |
| 8 | `_lista_tabela.html:2` — `data-key="colaboradores"` | Trocar por `data-key="colaboradores-mutante"` | Persistência da largura, `test_lista_no_modelo.py:53-55` |

Resultado dos oito mutantes [nao verificado].

### Pendências de comprovação

- Número exato de consultas antes e depois. A sessão precisa medir, conforme `app/colaboradores/views.py:1256-1325`. [nao verificado]
- RED executado, geometria efetiva nas duas cascas, mutantes, suíte e fotografias. [nao verificado] [nao verificado]
- Registro solicitado para a fila própria: Férias conserva `badge-info` em `app/templates/colaboradores/partials/_lista_tabela.html:42`.

**LEI-AKITA:** origem=`_lista_tabela.html:16`; testemunha=`hasner-ponto.css:448-524`; RED=`test_lista_no_modelo.py:85`; juízes novos=0; padrão=Single Source of Truth.

## 31/12 23:33 · sessao f644619ec9eb · - · - · origem=Ronald (tmux)

W-6 exige 6 linhas novas estimadas em `intrajornada.py:29–30`. Calcular o piso autorizado por `sum(r.minutos_reais for r in rs)`, considerar o ajuste individual comprovado e comparar o devido efetivo, incluindo o intervalo cadastrado (`pausa_janela.py:119–130,148–150`).

- Base 240, trabalho 390 → devido 0 ou 60. Com falha, devido e indenizado `None`, causa `decisão indisponível`.
- Base 375, trabalho 390 → devido 60 nas duas hipóteses.
- Contraexemplo da comparação dos pisos brutos: base 300, trabalho 390, mínimo e cadastro 30, ajuste comprovado → devido 30 em ambas (`intrajornada.py:28–38`).
- B04 existente conserva seus 60 minutos declarados (`test_v3_he_diaria_dos_julgados.py:30–36`). Para preservar declaradas também quando W-6 torna a devolução incerta, são necessárias substituições nas linhas 109, 128–131 e 146 de `he_diaria.py`, já comunicadas.
- Teste de falha em H-15 requer 3 linhas, mais 2 para provar diretamente a obrigação invariável (`test_v3_intrajornada_julgada.py:125–128`). [nao verificado]

Numstat contra o pai e execução dos testes [nao verificado]. [nao verificado]

## 31/12 23:29 · sessao 8dd27dbd1de5 · O280 · leitura · origem=Code

RESUMO: 6 achados sustentados, alcance desigual | proximo: guardar | onde: app/ponto/calculador/he_diaria.py:131

C = `app/ponto/calculador/`; T = `app/ponto/tests/`. Os cinco anexos não estão na cópia. Usei o texto raspado fornecido. O pai do commit e a contagem independente do diff estão [nao verificado]. [nao verificado]

**1. Os seis achados**

- **1 — Verdadeiro. Número errado.** Trabalho autorizado de 490 − 480 = 10. Sem autorização, base 470 e ponta 20. A pendência deveria ser 10, mas sai 20. O defeito já existia na volta 1, cujo `max(20,0)` também dava 20. C/he_diaria.py:117–131.
- Produção confirma 672, 125, 783 e 432 dias, respectivamente, em 222, 65, 239 e 168 pessoas por competência. São 2.012 dias e 71.772 minutos excedentes de pendência. x_5_alcance.txt:11,17,25,31.
- Ressalva sobre o exemplo raspado: 06:53:59–15:54:06 menos exatamente 59 minutos dá 481min07s. A duração precisa da pausa que explica os 444 minutos publicados está [nao verificado]. A divergência agregada permanece. [nao verificado]
- **2 — Verdadeiro. Número onde há dúvida.** 120+110=230 trabalhados. Desconto bruto 300, limitado a 480−230=250. O vão de dez minutos não comprova almoço. A volta 2 introduziu a exceção excessiva pela `fonte`. C/pontualidade.py:109,154–158.
- A porta produz blocos distintos da mesma identidade e considera qualquer vão positivo descanso. C/dia_e_pares.py:30–51; C/pausa_janela.py:82–107. O x_5 não apresenta ocorrência positiva do filtro 2. Alcance efetivo [nao verificado].
- **3 — Verdadeiro. Dúvida onde há número.** Ausência integral aprovada implica desconto zero. Duas pausas batidas para uma cadastrada levam `_alinhar_por_papel` a devolver `None`, e T8 perde o abono. C/pontualidade.py:137–141,160–164; app/escala/utils.py:559–560.
- Uma ocorrência real em novembro, exatamente com causa T8. As duas pausas desse dia não estão demonstradas. A regressão em relação à BASE é relatada em x_1, mas o pai está [nao verificado]. x_5_alcance.txt:18,21.
- **4 — Verdadeiro. Dúvida onde há número.** 720+420=1.140 trabalhados, 300 noturnos, HE recusada=0. Com volta incerta, o retorno da linha 92 impede exercer a recusa da linha 96. Defeito residual de V-4. C/noturno.py:78–98; T/test_v3_he_diaria_dos_julgados.py:140–148.
- A porta permite feriado, recusa integral e volta incerta. Recusa em uma jornada e silêncio em outra é atualmente caso sintético, pois a decisão carregada é por dia. C/dia_e_pares.py:85–91; C/pausa_janela.py:59–61. Nenhum positivo do ponto 4 foi apresentado em x_5.
- **5 — Verdadeiro. Dúvida onde há número.** Sem prorrogação, 22–05=420 minutos. As duas variações, 20:50–21:00 e 06:00–06:10, ficam fora dessa janela. A faixa única atravessa toda a noite. Nasceu na volta 2. C/noturno.py:84–89.
- O cadastro aceita duas pausas e o dia misto pode tornar a pontualidade indeterminada. app/escala/models.py:349,1436; C/pontualidade.py:121–127. O x_5 mostra cinco dias com noturno em dúvida, um com duas pausas. Quantos são efetivamente indevidos está [nao verificado]. x_5_alcance.txt:12,19,26.
- **6 — Verdadeiro. Número onde há dúvida.** 08–14:30=390 minutos. Base limitada a 240 dá devido zero. Autorização integral dá devido 60. Consulta falha não permite escolher. C/intrajornada.py:10,25–38; app/escala/models.py:10–23.
- O `except` da consulta é produtor real da condição. C/dia_e_pares.py:85–91; C/pausa_janela.py:61. Zero falhas nas quatro competências. A alteração perante a BASE está [nao verificado].

**2. Mesma classe? SIM.** Os quatro eixos anteriores reaparecem.

- x_2/1, `max` subcontava; x_1/1, a soma ignora o déficit da base. Mesma conservação incompleta. C/he_diaria.py:117–131.
- x_2/2, almoço bloqueava saída legítima; x_1/2, qualquer fonte batida libera desconto. C/pontualidade.py:109.
- x_2/3, classificação mista apagava abono; x_1/3, T8 apaga abono. C/pontualidade.py:123–141.
- x_2/4, guarda mista apagava valores certos; x_1/4–6, retornos antecipados, faixa excessiva e aviso de consulta apagam certezas ou dúvidas. C/noturno.py:78–104; C/intrajornada.py:10,28.
- O desenho menor é preservar as decisões já conhecidas por rubrica em todas as guardas, reaproveitar `_pontas` para a correspondência dos marcos e calcular a pendência pelo excedente autorizável. C/pontualidade.py:47–80; C/he_diaria.py:127–131.

**3. O que segura**

- 1 segura pelo dado real e V-1; 2 pela regressão da volta e F5-S; 3 pelo dado real e abono obrigatório; 4 pela entrega incompleta de V-4(a); 5 pela regressão e V-4(b); 6 pela porta de falha existente e dúvida indevidamente zerada. CLAUDE.md:166–172.
- Nenhum dos seis tem prova de dinheiro já pago errado ou alteração exportada. O aval mantém o pagador atual. LACO-MEDE-IMPACTO preserva os bloqueios vigentes mesmo abaixo de dez pessoas. CLAUDE.md:250–253.
- A fila anterior permanece: n03, variantes de folga, cadastro do degrau, compensação semanal, abono em jornada aberta, competência e F7-O. C/noturno.py:23,32,110; C/he_diaria.py:79–102; app/docs/BACKLOG.md:1056,1787,3468; app/ponto/services/fechamento.py:1022.

**4. Cura localizada e orçamento**

Rascunho das trocas, sem execução. Contagem pelo crescimento líquido das linhas atuais. A contagem contra o pai está [nao verificado].

```python
# 1. he_diaria.py:131 — substituir, +2
pendencia = 0
if not negada and not autorizada:
    pendencia = fora if legais else max(0, medida(base)+fora-previsto-intra.devolucao-conhecido)

# 2. pontualidade.py:15,107–109 — importar PISO_INTERVALO_SEGUNDOS de ponto.turnos
ids = julgado.jornadas_por_bloco or {}
pausa_real = any(r.fonte=='batida' and r.pausas for r in rs) or any(
    a.envelope[1] and b.envelope[0] and (b.envelope[0]-a.envelope[1]).total_seconds() >= PISO_INTERVALO_SEGUNDOS
    and ids.get((dia,a.envelope[0])) is not None and ids.get((dia,a.envelope[0]))==ids.get((dia,b.envelope[0]))
    for a,b in zip(rs,rs[1:]))
# linha 109: trocar "not any(...)" por "not pausa_real". Total +6.

# 3. pontualidade.py:96 — mover a atribuição de base de 113 para cá; retirar 125
base = zeros if dia in ausencias_inteiras_por_dia else pendente
# 136 e 140 — cada guarda usa sua causa literal original:
causa = 'marcos sem ocupação julgada (T8)'
resposta[dia] = base._replace(teto=None, causa=('ausência integral',causa) if base is zeros else causa)
# Aplicar também com 'marcos ou previsto indisponíveis'. Total +1.

# 4. noturno.py:78 — antes da guarda
recusa = len(grupos)>1 and c.feriados and c.cct.feriado_em_dobra and all(r.decisao=='nao' for r in rs)
# 92 — substituir:
if 'decisão indisponível' in pendencias_he:
    duvidas.update(dict.fromkeys(RUBRICAS,(*causas,'decisão indisponível')))
if recusa:
    resposta[dia] = Noturno(None,n,legais,0,0,0,0,{k:v for k,v in duvidas.items() if k not in RUBRICAS},0,0,0,0,0)
else:
    resposta[dia] = Noturno(None,n,legais,*([None]*4),duvidas)
# 96: trocar condição por "if recusa"; antes de 103 acrescentar:
if 'decisão indisponível' in pendencias_he:
    causa = (causa,'decisão indisponível')
# Total +8.

# 5. noturno.py:85–87 — importar _pontas de pontualidade; manter extremos
pares = sorted({(a,z) for a,z,d in julgado.pares if d==dia and z is not None
                and any(r.envelope[0]<=a<z<=r.envelope[1] for r in blocos)})
pontas = _pontas(dia,pares,cadeia_do_dia(dia,c.marcos,c.pausas),c) if pares else None
correspondencias = [(m,m+timedelta(minutes=d)) for m,d in pontas[0] if m in internos] if pontas else []
if {b for _,b in correspondencias} != voltas or {a for a,_ in correspondencias} != internos:
    correspondencias = [(min(extremos),max(extremos))]
faixas = [tuple(sorted((a,z))) for a,z in correspondencias if a!=z]
if any(a<=faixa[1] and faixa[0]<z for faixa in faixas
       for a,z in _janela(_unir((*t,faixa)),c.cct.prorrogacao_pos5h)):
    # conservar corpo original. Total +8.

# 6. intrajornada.py:28 — acrescentar
fora = sum(r.fora_entrada+r.fora_saida+r.fora_dia for r in rs)
limite = piso_intervalo_art71(segundos/60+fora)
if (any('decisão indisponível' in r.pendencias for r in rs) and limite!=piso
        and (not piso or c.regua.intra_cadastrada_min < limite)):
    return p._replace(gozado=gozo/60,causa=('decisão indisponível',)), None, None
```

**Produto:** 245+30=275, acima de 255. A conservação quando a autorização também muda a devolução e as variantes de ajuste individual do ponto 6 ainda exigem prova. [nao verificado]

**Provas**, preservando os gabaritos existentes, estimativa de crescimento:

| Ponto | Extensão do teste | Linhas | [nao verificado]
|---|---|---:|
| 1 | T/test_v3_he_diaria_dos_julgados.py:56–61, acrescentar atraso compensando ponta, com e sem declarada. Gabaritos `(470,10,0,10,10)` e `(480,10,10,20,20)` | +2 |
| 2 | Mesmo arquivo:116–119, parametrizar vão de dez minutos, antecipada e teto `None`, causa F5-S | +2 |
| 3 | :137–138, cenário 08/10/10:30/12/13/17 abonado, descontos zero, teto e tolerância `None`, causa T8 preservada | +3 |
| 4 | :140–148, variar recusa integral e consulta falha, com volta incerta e sem ela, conferir HE e causas | +8 |
| 5 | :149–152, duas pausas nas extremidades da noite, segundo bloco de outra jornada, gabarito noturno `(420,480)` | +4 |
| 6 | T/test_v3_intrajornada_julgada.py:126–128, acrescentar consulta falha, trabalho 390, devido e indenização `None`, causa escrita | +3 |

**Testes:** 216+22=238, acima de 218. RED e mutantes destas extensões [nao verificado]. [nao verificado]

**5. DECISÃO**

DECIDIDO PELA LEI CLAUDE.md, seção 7b, PRINCÍPIO e ENTRADA-DE-OBRA (5): **guardar a fatia 8**. O aval, item (5), autoriza guardar quando estourado o teto. Os reparos demonstrados excedem ambos os limites e não há redução demonstrada que preserve todas as entregas obrigatórias. CLAUDE.md:230–234,278–282.

A volta 3 conservaria a dedução correta da HE diária na semanal se aprovada. Reduzir retirando as cotas diárias obrigaria a semana afetada a ficar em dúvida. Guardar impede concluir a extra semanal dependente dessa dedução, permitindo trabalhar nas partes independentes da fatia 9, inclusive descanso normal. O reflexo dependente de HE espera. x_3_aval_e_contratos.md:5,19,21.

Registrar os seis casos como dívida da fatia 8 antes da troca de pagador. A regra existente responde ao desenho e ao teto. CLAUDE.md:199–207,278–282.

PERGUNTAS DE LEI: 0

## 31/12 23:17 · sessao a42e057c5032 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code rodar suíte e mutantes | onde: app/ponto/tests/test_intervalo_admin.py:200

### Entrega

- **N-1.** Corpo restaurado em `materializar_regularizacao_externa`, com a captura de `Recusa` por fora do bloco atômico e devolução das contagens zeradas. `app/chamados/services/regularizacao_ext.py:37`, `:109`, `:112`, `:223`.
- **N-2.** Realizado esperado de 440 e 380 minutos, conforme o fim da escala. Mantidas as comparações do dia e da competência. `app/ponto/tests/test_intervalo_admin.py:64`, `:74`.
- **N-3.** Escala diurna, janela de HE ativa, 60 minutos indenizados antes, 30 depois e um turno, conforme L-031 e L-097. `app/ponto/tests/test_intervalo_admin.py:200`.
- **N-4.** A guarda verifica todos os turnos do dia. A prova usa as quatro marcas, exige a recusa e compara a linha inteira e as flags. O teste da entrada pendente permanece. `app/ponto/services/intervalo_admin.py:75`, `app/ponto/tests/test_intervalo_admin.py:169`, `:208`.
- **N-5.** Os alvos dos mutantes foram preservados nesta volta. O m5 já chega à BASE concentrado em `if paga:`, em `app/ponto/registro_batida.py:371`. Nesse ponto, a troca continua sendo `if False:`. Execução dos mutantes [não verificado].

### Teto contra HEAD^

Primeira coluna de `git diff --numstat HEAD^`.

| Arquivo | Produto | Teste | [nao verificado]
|---|---:|---:|
| app/chamados/management/commands/consumir_eventos_celula.py | 2 | |
| app/chamados/services/acoes_chamado.py | 9 | |
| app/chamados/services/fio.py | 2 | |
| app/chamados/services/regularizacao_ext.py | 15 | |
| app/chamados/tests/test_fila_validar_lote.py | | 1 |
| app/chamados/tests/test_resolver_decide.py | | 4 |
| app/colaboradores/services/calendario.py | 16 | |
| app/colaboradores/tests/test_intervalo_admin_calendario.py | | 47 |
| app/core/tests/test_selo_espelho_sinais.py | | 3 |
| app/ponto/registro_batida.py | 111 | |
| app/ponto/services/flip_batida.py | 5 | |
| app/ponto/services/intervalo_admin.py | 205 | |
| app/ponto/tests/test_feriado_um_juiz.py | | 2 |
| app/ponto/tests/test_intervalo_admin.py | | 213 |
| app/ponto/tests/test_intervalo_admin_eventos.py | | 68 |
| app/ponto/tests/test_razao_sobra_c15n_sem_banco.py | | 1 |
| app/ponto/tests/test_resolver_f1a.py | | 1 |
| app/ponto/urls.py | 1 | |
| app/ponto/views.py | 18 | |
| app/templates/colaboradores/partials/_calendario_grade.html | 6 | |
| **Total** | **390/390** | **340/340** |

### Defeitos para plantar

**N-1 — devolver o corpo à função intermediária**

Trecho em `app/chamados/services/regularizacao_ext.py:37`:

```python
def materializar_regularizacao_externa(reg, request_user):
```

Troca:

```python
def materializar_regularizacao_externa(reg, request_user):
    return _materializar_regularizacao_externa(reg, request_user)


def _materializar_regularizacao_externa(reg, request_user):
```

RED esperado em `test_regularizacao_ext_so_fecha_sem_disputa_aberta`, pela ausência da guarda dentro da função pública. `app/chamados/tests/test_o168_fechadores_fora_do_gate.py:214`.

**N-4 — voltar a olhar somente o último turno**

Trecho em `app/ponto/services/intervalo_admin.py:75`:

```python
or (not any(t.aberto for t in turnos) and any(t.aberto for t in depois if t.data_turno == dia))):
```

Troca:

```python
or (not turnos[-1].aberto and [t for t in depois if t.data_turno == dia][-1].aberto)):
```

RED esperado em `test_janela_he_pausa_parcial_e_dia_fechado`, porque a confirmação indevida deixa de lançar `Recusa`. `app/ponto/tests/test_intervalo_admin.py:212`.

**Verificação estática concluída.** Os três arquivos compilam, o diff está no teto e respeita as 160 colunas. Suíte, RED e mutantes [não verificado]. [nao verificado]

Diff na cópia, sem commit. [nao verificado]

## 31/12 23:11 · sessao a29a12356522 · O280 · verificador · origem=Code

RESUMO: bloqueia 6 | fila 7 | proximo: corrigir e provar na volta 3 | onde: app/ponto/calculador/he_diaria.py:131

**1. Pendência — bloqueio 1.**

- Os quatro casos fecham. Pendência + decidida = autorizada: 20+10=30, 30+5=35, 28+20=48 e 25+6=31. As pontas e a base são fisicamente distintas. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:56`, `app/ponto/calculador/pausa_janela.py:119–126`.
- Saída 17:20, pausa de 30: trabalho 530, indenização/devolução 30, pendência 20. Correto. `app/ponto/calculador/he_diaria.py:128–131`, `app/ponto/calculador/intrajornada.py:84–85`.
- **Bloqueio:** 07:40/12:00/13:10/17:00, previsto 480. Base 470, fora 20, pendência 20. Autorizado, trabalha 490 e recebe 10. Viola a conservação exigida por V-1. `app/ponto/calculador/he_diaria.py:117–131`.
- Declarada de 20 na saída, trabalhada só 10: não duplica fisicamente. O mesmo defeito de conservação persiste com atraso compensando parte da ponta. `app/ponto/calculador/he_diaria.py:121–136`.
- B09 correto: 540×8/7−480=137,142857 legais, classes 120/17,142857 e extensões noturnas físicas 105/15. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:63–69`.

**2. Saída do almoço — bloqueio 2.**

- Os casos de 45 minutos de pausa fecham com antecipada 285. Só 08:00/12:00 permanece em dúvida. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:110–119`.
- Café de 10 minutos dentro do bloco fica abaixo do piso de 15, corretamente sem resolver a saída do almoço. Entre dois blocos da mesma jornada, porém, qualquer vão positivo recebe `fonte='batida'`. Assim, 08:00–10:00|10:10–12:00 pode produzir desconto de 250 sem decisão. F5-S exige dúvida. `app/ponto/turnos.py:541–563`, `app/ponto/calculador/pausa_janela.py:82–107`, `app/ponto/calculador/pontualidade.py:109,156`.
- O caminho de blocos separados existe na rotina do partido. Ocorrência efetiva na frota [nao verificado]. `app/ponto/calculador/dia_e_pares.py:34`, `app/ponto/turnos.py:1387`.

**3. Abono — bloqueio 3.**

- A guarda do dia misto agora zera o desconto integral e conserva teto e tolerância indeterminados. Crédito parcial sozinho segue sem resolver a classificação. `app/ponto/calculador/pontualidade.py:123–126`.
- **Regressão restante:** dia integralmente abonado, com duas pausas julgadas e somente uma cadastrada, pode receber desconto indeterminado quando `_pontas` devolve `None`. A BASE aplicava o abono antes dessa guarda. `app/escala/utils.py:559–560`, `app/ponto/calculador/pontualidade.py:137–141,160–164`.

**4. Feriado — bloqueio 4.**

- Nos quatro casos escritos, a recusa nas duas jornadas zera corretamente a HE. Uma recusa e silêncio deixam dúvida. Trabalho 1140 e noturno 300 permanecem calculáveis. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:140–148`, `app/ponto/calculador/noturno.py:95–104`.
- Se também houver volta da pausa indeterminada, a saída antecipada da função precede a guarda da recusa integral. HE recusada volta a `None`. Consulta falha mantém a dúvida, mas a guarda mista omite a causa específica da falha. `app/ponto/calculador/noturno.py:78–104`.

**5. Noturno — bloqueio 5.**

- 294 = 240+54, e 294×8/7=336. Na segunda variante, a volta incerta altera dez minutos noturnos. Gabaritos corretos. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:149–153`.
- A prorrogação também depende da volta. Pausa 00:00–05:00 dá 120 noturnos num turno 22–07. Volta valorada às 04:55 dá 245. A ampliação da janela contempla esse efeito. `app/ponto/calculador/noturno.py:23,87`.
- **Duas pausas:** retornos cadastrados 20:50 e 06:10, batidos 21:00 e 06:00, sem prorrogação. Os 420 minutos de 22–05 são certos. A faixa única de 20:50 a 06:10 os apaga indevidamente. `app/ponto/calculador/noturno.py:84–89`.

**6. Herança — bloqueio 6.** Turno aberto, relâmpago e cadastro indeterminado conservam as guardas. Entretanto, falha da consulta de HE tornou-se aviso na intrajornada. Em jornada 08:00–14:30 com base limitada a 240, devolve devido zero, embora a autorização desconhecida possa elevar o devido a 60. Na BASE havia causa de indeterminação. `app/ponto/calculador/intrajornada.py:10,25–38,69`. Igualdade das demais respostas [nao verificado].

**7. Provas.** Placar fornecido verde nas quatro curas, 17+7 defeitos mordidos. Os testes apontados têm asserções efetivas e gabaritos literais. Nenhum vermelho prévio identificado entre os mordedores. RED na BASE e identificação dos 14 `expected failures` [nao verificado]. `x_7_placar.txt:1–28`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:56–61`.

**8. Teto e proibidos.** Contagem das adições do x_1 consolidado: produto 245/255, testes 216/218. Dentro do teto. Hash independente [nao verificado]. [nao verificado]
- Pelo patch, v2 intocado, nenhuma troca de pagador, gravação de competência, abertura da fatia 11+, lei numerada nova, exceção pessoal, nome ou CPF. Porta nova restrita ao noturno e ao DIFF. Igualdade paga em produção [nao verificado]. `app/ponto/calculador/noturno.py:109`, `app/ponto/management/commands/diff_calculador.py:90–101`, `app/ponto/tests/test_s5b_porta_unica.py:66–98`.

**Fila preservada da leitura anterior**

- n03 original, primeira chamada da janela. `app/ponto/calculador/noturno.py:32`.
- Variantes de folga incerta, intermitente e folga-feriado. `app/ponto/calculador/he_diaria.py:79–102`.
- Cadastro do degrau e folga-feriado 12x36. `app/docs/BACKLOG.md:1056,3468`.
- Compensação e HE semanal. `app/ponto/calculador/noturno.py:110–115`.
- Abono sobre parte fechada de jornada aberta. `app/docs/BACKLOG.md:1787`.
- Composição da competência e trabalho órfão. `app/ponto/services/fechamento.py:1022`.
- F7-O, entrada 04:55 e alcance da prorrogação. `app/ponto/calculador/noturno.py:23`.

## 31/12 21:58 · sessao a997176fa51d · O280 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED-CERTO, mutantes e suíte | onde: app/ponto/calculador/he_diaria.py:131

O280, fatia 8, volta 2. Os quatro pontos foram corrigidos na cópia.

### Cura e RED previsto

| Ponto | Cura | Motivo do vermelho na BASE |
|---|---|---|
| V-1 | Soma das pendências de dentro e de fora. `he_diaria.py:131` | Caso de origem devolve 20 em vez de 30. Quatro casos conferem a propriedade de conservação. `test_v3_he_diaria_dos_julgados.py:56` |
| V-2 | Reconhecimento da pausa já julgada. `pontualidade.py:109` | Saída final às 12h fica indeterminada apesar da pausa cumprida. Esperado 285 minutos. Teste na linha 116. | [nao verificado]
| V-3 | Abono integral aplicado também no dia misto. `pontualidade.py:124` | Desconto indeterminado em vez de zero. Teste na linha 137. | [nao verificado]
| V-4a | Recusa integral antes da guarda da dobra mista. `noturno.py:96` | HE indeterminada em vez de zero, com indenização conhecida ou indeterminada. Teste na linha 143. | [nao verificado]
| V-4b | Preservação do noturno quando a volta incerta estiver fora da janela noturna. `noturno.py:78` | Noturno indeterminado em vez de 294 minutos de relógio e 336 legais. Teste na linha 149. | [nao verificado]

Os recortes de V-1 são distintos. A base já exclui `fora_entrada`, `fora_saida` e `fora_dia`. O recorte complementar opera sobre essa base. `pausa_janela.py:119`, `he_diaria.py:117`.

### Defeitos plantáveis

Todos os testes abaixo estão em `app/ponto/tests/test_v3_he_diaria_dos_julgados.py`.

| Ponto | Arquivo e troca literal | Teste que deve cair | [nao verificado]
|---|---|---|
| V-1 | `he_diaria.py:131` — `fora + (extra-conhecido if not legais else 0)` → `max(fora, extra-conhecido if not legais else 0)` | `test_B05_B08_tolerancia_ponta_e_classe` |
| V-2 | `pontualidade.py:109` — retirar `not any(r.fonte=='batida' for r in rs) and` | `test_H13_saida_no_almoco` |
| V-3 | `pontualidade.py:125` — `base = zeros if dia in ausencias_inteiras_por_dia else pendente` → `base = pendente` | `test_B14_dia_misto_com_classificacao` |
| V-4a | `noturno.py:96` — retirar o bloco `if dobra_mista and all(r.decisao=='nao' for r in rs):`, incluindo seu retorno e `continue` | `test_V4_alcance_das_duvidas` |
| V-4b | `noturno.py:70` — `if causas and not volta_incerta:` → `if causas:` | `test_V4_alcance_das_duvidas` |

### Numstat

| Arquivo | Entram | Saem |
|---|---:|---:|
| `he_diaria.py:131` | 1 | 1 |
| `noturno.py:69` | 21 | 1 |
| `pontualidade.py:109` | 4 | 2 |
| `test_v3_he_diaria_dos_julgados.py:56` | 26 | 0 |

**Produto 26/30. Testes 26/26.** [nao verificado]

Sintaxe dos quatro arquivos e `git diff --check` conferidos. Diff entregue sem commit. [nao verificado]

RED executado, mutantes, suíte inteira e preservação dos 17 defeitos anteriores: [nao verificado], conforme o rito da sessão. [nao verificado]

**Perguntas de lei: 0.**

## 31/12 21:47 · sessao cfc2b92f3f4e · O280 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: corrigir pendência, pontualidade e alcance das dúvidas | onde: app/ponto/calculador/he_diaria.py:131

**1. Contrato H-1 a H-17** — C = `app/ponto/calculador/`, T = `app/ponto/tests/`.

- H-1 cumprida. Porta exclusiva, parâmetro antigo retirado, empresa previamente carregada. C/noturno.py:39,89, C/cadastro.py:21.
- H-2 cumprida. Declarada e excedente residual ocupam trechos distintos. C/he_diaria.py:127–145.
- H-3 parcial, **bloqueio 1**. A causa distingue consulta vazia de falha, mas a pendência pode ficar subcontada. C/he_diaria.py:74–77,131.
- H-4 cumprida. Recebe a tolerância julgada pela pontualidade. C/pontualidade.py:143, C/he_diaria.py:129.
- H-5 cumprida. CLT integralmente a 50%, CCT com degrau 120. C/he_diaria.py:134, C/periodo.py:170.
- H-6 cumprida. Unidade legal e extensão física distintas. C/he_diaria.py:43–56,122–126.
- H-7 cumprida nos três estados da folga e no tratamento do intermitente. C/he_diaria.py:84–102.
- H-8 parcial, H-9 parcial e H-16 parcial, **bloqueio 4**. As dúvidas têm causa, mas podem apagar números decidíveis. C/noturno.py:67–83.
- H-10 parcial, **bloqueio 3**. Crédito não apaga HE, porém houve regressão do abono integral. C/pontualidade.py:123–135.
- H-11 cumprida. HE100 precede no empate, cota combinada conserva rateio. C/he_diaria.py:37,56.
- H-12 cumprida. Prorrogação exige trabalho na madrugada. C/noturno.py:23,37.
- H-13 parcial, **bloqueio 2**. Reconhece o almoço pelo juiz existente, mas alcança saídas finais legítimas. C/pontualidade.py:109–110.
- H-14 cumprida nos casos obrigatórios. Descanso dentro da identidade conta como gozo. C/intrajornada.py:27,57–74.
- H-15 cumprida. Caso escrito com e sem autorização. T/test_v3_intrajornada_julgada.py:96–99.
- H-17 cumprida. Selo transitivo e censo atualizado. T/test_s5b_porta_unica.py:66–98,683–706, app/core/tests/test_medida_turno_do_par.py:318.

**2. Contas refeitas, em minutos**

| Caso | Regra = código | Referência |
|---|---|---|
| B01 | T420, HE50 60, noturna 60, NL480, atraso líquido 0 | PROMPTS.md:1103, LEIS.md:113, C/he_diaria.py:127–128 |
| B03 07:30 | T510, HE50 90 = 60+30, noturna 90 | PROMPTS.md:1103, C/he_diaria.py:127–145 |
| B07 121 | CLT 121/0, CCT 120/1 | PROMPTS.md:1360, C/he_diaria.py:134–145 |
| B09 | 540×8/7−480 = 137,142857, classes 120/17,142857, noturnas físicas 105/15 | core/regua_cct.py:445, C/he_diaria.py:43–56,122–141 |
| B13 | FT/noturna 240/180, recusada 0/0, pendente 240. N180 nas três | PROMPTS.md:299, C/he_diaria.py:89–102 |
| B15 | 480−60=420, noturna da dobra 240 ou 420 | PROMPTS.md:2956, C/he_diaria.py:25–33,101–102 |
| B16 | CLT 0 de dobra, cláusula ligada 660, N360 | LEIS.md:120, core/regua_cct.py:503–507, C/he_diaria.py:79 |
| B19 | Mapa ausente = dúvida, cota 151 sobre 150 = incompatível | C/he_diaria.py:50–51,82–83 |
| B20 | Ambas as ordens 60/60, noturnas 0/30. Combinada 15/15 | x_4_aval.txt:10, C/he_diaria.py:37–56 |
| H-14 | 630 trabalhados, 30 gozados, 30 indenizados. Partido 510−480=30 HE | LEIS.md:80–82, C/intrajornada.py:25–38 |

**3–6. Achados e regressões**

- **Bloqueio 1:** escala 08–17, pausa 12–13, batidas 08:00/12:00/12:50/17:20, consulta vazia. T510, base490, fora20, supressão10 tolerada, devolução0. Pela regra são 30 minutos pendentes, código publica `max(20,10)=20`. LEIS.md:80,117, C/he_diaria.py:117–132.
- Sem duplicação física entre declarada e excedente. Devolução reduz o excesso, feriado é subconjunto da HE100, folga tem origem distinta. O limite das cotas vale na respectiva unidade, por jornada. C/he_diaria.py:50–69,128–145.
- Turno aberto e par relâmpago permanecem em dúvida. Falha sem ponta adicional permite número conhecido. Folga sem decisão mantém pendência. C/noturno.py:50–54,69–71, C/he_diaria.py:74–94.
- **Bloqueio 2:** escala 08–17, almoço 12–13, pausa comprovada 11:00–11:45, saída final 12:00. Pela L-115, saída final legítima, antecipada limitada a 285 minutos. O novo reconhecimento isolado da última marca produz dúvida mesmo após pausa fechada. LEIS.md:113,158, C/pontualidade.py:109–110.
- **Bloqueio 3:** B14 sem classificação por jornada, com ausência integral aprovada. A BASE publicava desconto zero antes da guarda do dia misto. Agora a guarda devolve `pendente` antes de aplicar o abono. C/pontualidade.py:123–128,159–161, T/test_o280_bateria_da_lei.py:6905,6921.
- B14 classificado corretamente usa o mesmo mapa. Normal630 + folga420 = T1050, teto0, FT420, atraso0. C/pontualidade.py:123–129,154, C/noturno.py:77–95.
- **Bloqueio 4:** no feriado elegível com duas jornadas, recusa expressa e intrajornada indenizada ou indeterminada, a dobra deve ser zero. A guarda `dobra_mista` devolve todas as HE em dúvida antes de exercer a recusa. Também pode apagar o noturno já decidível quando falta classificação e a volta da pausa diverge do marco. C/noturno.py:67–83, C/he_diaria.py:89–90, LEIS.md:117.
- As mudanças de H-12, H-14 e do aviso de teto são autorizadas. Demais regressões além das descritas [nao verificado].

**7–8. Provas**

- Os casos numéricos pedidos têm gabaritos literais coerentes com a regra. T/test_v3_he_diaria_dos_julgados.py:12–126. A execução RED na BASE [nao verificado].
- Placar fornecido: quatro grupos `cura` verdes, com falhas esperadas. Os 17 defeitos foram mordidos após refazer n03. O n03 original sobreviveu. x_7_placar.txt:2–25.
- n03 original: duração sem horário exige ausência de pausa batida, abaixo do piso e descanso entre blocos da mesma identidade. O produtor fornece trecho contínuo nessa situação. Sem caso alcançável identificado em que somente a primeira janela altere número. Fila, pois a segunda chamada foi efetivamente mordida. C/dia_e_pares.py:55–64, C/pausa_janela.py:80–96, C/noturno.py:32–37.

**9. Teto, proibidos e fila**

- Anexo informa 222/222 produto e 190/190 testes. A cópia não contém `.git`, portanto primeira coluna de `git diff --numstat` e hash independente [nao verificado]. [nao verificado]
- Proibidos: o patch fornecido não toca v2, fechamento, folha, espelho, PDF, TXT, competência entregue, telas, migrations ou fatias 11+. Não contém escrita de banco, lei numerada nova ou exceção individual. C/he_diaria.py:72–146, C/noturno.py:39–96, app/ponto/management/commands/diff_calculador.py:95–97. Igualdade paga campo a campo [nao verificado].
- Fila 1. n03 original, deficiência de prova da primeira chamada. C/noturno.py:32.
- Fila 2. Cobertura específica das variantes de escala incerta, intermitente e folga-feriado recusada. T/test_v3_he_diaria_dos_julgados.py:64–79.
- Fila 3. Cadastro do degrau e pergunta da folga-feriado 12x36, obras próprias. app/docs/BACKLOG.md:1056,3468.
- Fila 4. Fatia 9, compensação e exclusão das cotas diárias da HE semanal. x_4_aval.txt:12–19, C/noturno.py:91–95.
- Fila 5. Fatia 10, composição do abono e crédito sobre parte fechada de jornada aberta. app/docs/BACKLOG.md:1787.
- Fila 6. Fatia 11, composição da competência e trabalho órfão. app/ponto/services/fechamento.py:1022.
- Fila 7. F7-O, entrada 04:55 e alcance da prorrogação, antes da troca. C/noturno.py:23, alcance real [nao verificado].



## 31/12 21:47 · sessao 3be793e2d283 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 1 | proximo: seguir com a subida pelo aval (4) | onde: app/templates/core/_drawer_generico.html:16

**1. Saiu somente o caso B?**

Sim. O recorte retirou a conservação da origem externa do foco e sua conferência na Folha. Permanecem o rótulo, a abertura, a geometria, o modo somente decisão e o fechamento por Esc. `app/ponto/tests/test_smoke_gaveta_ausencia.py:40-47`

As conferências de foco e dos três modos de fechamento em Ausências continuam presentes. `app/ponto/tests/test_smoke_gaveta_ausencia.py:71-75`

**2. Sobrou código sem uso ou quebrou outra gaveta?**

Nenhum achado. A origem do foco continua sendo guardada, consumida e restaurada quando conectada ao documento. A restauração da atribuição direta elimina o erro do calendário, cujo documento simulado não possui `activeElement`. `app/templates/core/_drawer_generico.html:16,41,104-107` e `app/colaboradores/tests/test_volta_calendario_drawer.py:32-39`

A proteção do GPS permanece, inclusive sua conferência contra a resposta atrasada. `app/static/js/geo-colab-map.js:35` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:68-69`

**3. Uso pela pessoa**

- **Ausências:** abertura por clique e Enter, fechamento por X, Esc e fundo, com retorno do foco à linha. `app/templates/ponto/ausencias.html:117-120,205-206` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:71-75`
- **Folha:** os links permitem ativação por teclado e o fechamento permanece disponível. O retorno do foco à origem externa continua na fila, conforme aceito. `app/templates/folha/_retrato_lista.html:60-62`, `app/templates/folha/_retrato_o_que_fazer.html:77-85` e `app/templates/core/_drawer_generico.html:104-116`
- **Gravação:** os formulários e seus destinos permanecem. A prova confere cinco POSTs, os estados finais e as horas gravadas em Ausências. `app/templates/ponto/partials/painel_ausencia.html:26-59,328-353` e `app/ponto/tests/test_smoke_gaveta_ausencia.py:130-133`

Gravação pela Folha e percurso completo com teclado físico [nao verificado].

**4. Placar**

Os 19 defeitos apresentados foram pegos pela conferência indicada, todos com `certo=sim`. Destaque para n3, v2 e v5, referentes ao foco em Ausências, à proteção do GPS e ao calendário. `x_5_placar.txt:10-28`

A `cura_3` caiu inicialmente com uma falha e um erro no mesmo teste de permissões. O resultado repetiu-se na árvore anterior. Com as tabelas, os 68 testes passaram. Os outros sete grupos estavam verdes. `x_5_placar.txt:2-9,30-34` [nao verificado]

A execução integral da suíte [nao verificado]. [nao verificado]

**Fila deste recorte:** somente B, já aceito pelo dono. `app/templates/core/_drawer_generico.html:16,41,104-107`

## 31/12 21:38 · sessao c185aece06f9 · INTERVALO-PELO-ADMIN · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/ponto/registro_batida.py:374

Construção concluída na cópia. Validação estática por AST e `git diff --check` passou. RED, mutantes e suíte [nao verificado]. [nao verificado]

### Entrega

- **M-1** — Travas na ordem Posto → Empresa → Colaborador, com conferência da empresa após a releitura. `app/chamados/services/acoes_chamado.py:55`, `app/chamados/services/fio.py:1027`.
- **M-2** — Alcance por empresa na porta HTTP e no serviço sob trava, com recusa de texto único. `app/ponto/views.py:3535`, `app/ponto/services/intervalo_admin.py:138`.
- **M-3** — Guarda compartilhada K10 + F6 para o dia da jornada e os instantes das pontas. A passada encaminha à Pauta DP uma vez por batida interveniente. A oferta conserva a consulta K10 para respeitar o teto de consultas. `app/ponto/registro_batida.py:374`, `app/ponto/services/intervalo_admin.py:84`, `:181`.
- **M-4** — Captura de `Recusa` fora do atomic da materialização, com resultado estruturado e reversão integral do lote. `app/chamados/services/regularizacao_ext.py:37`, `:112`.
- **M-5** — Rótulo alterado para “vão entre as marcas”. `app/templates/colaboradores/partials/_calendario_grade.html:145`.
- **M-6** — Prova das marcas 13:19 e 14:19, dos 440 minutos e da concordância entre dia, mensal e soma da competência. A variante com término às 20:00 cobra HE de 0 → 60 → 0 minutos, pois seu previsto é de 380 minutos. A variante noturna cobra indenização residual de 20 minutos pela L-031 e L-097. `app/ponto/tests/test_intervalo_admin.py:63`, `:194`.
- **M-7** — Nomes e funções transferidos para o registrador, consumidos por import no topo do serviço. `app/ponto/registro_batida.py:341`, `app/ponto/services/intervalo_admin.py:18`.
- **M-8** — Provas ampliadas nos métodos existentes, incluindo aprovação sem TXT, virada do corte, alcance, ordem das travas e lote integral. `app/chamados/tests/test_resolver_decide.py:135`, `app/colaboradores/tests/test_intervalo_admin_calendario.py:29`, `app/ponto/tests/test_intervalo_admin.py:102`, `app/ponto/tests/test_intervalo_admin_eventos.py:42`.
- **M-9** — Pontos de plantio conferidos estaticamente. Adaptações abaixo. Morte dos doze mutantes [nao verificado].

### Teto

Primeira coluna de `git diff --numstat 22d94d06c74bcf0b46c1c6dd8f91742a78965472`.

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | **390** | 390 |
| Testes | **340** | 340 | [nao verificado]

Nenhuma linha Python adicionada acima de 160 colunas.

### Defeitos para plantar

| Cura | Trecho literal e troca | Teste que deve cair | [nao verificado]
|---|---|---|
| M-1 | Mover `travar_entrega(empresa_id)` e sua condição para antes da trava do Posto. `app/chamados/services/acoes_chamado.py:65` | `test_recusar_exige_motivo_e_com_ele_tira_a_batida` |
| M-2 | Trocar `if not get_colaboradores_visiveis(ator).filter(pk=colab.pk).exists():` por `if False:`. `app/ponto/services/intervalo_admin.py:138` | `test_sem_permissao_sem_botao`, na chamada direta ao serviço |
| M-3 | Trocar `conferir_f6=True` por `conferir_f6=False`. `app/ponto/registro_batida.py:384` | `test_entregas_recusam_as_duas_acoes` e `test_entrega_entre_batida_e_passada` |
| M-4 | Trocar `with _tx.atomic():` por `with nullcontext():`, importando `nullcontext` de `contextlib`. `app/chamados/services/regularizacao_ext.py:112` | `test_entregas_recusam_as_duas_acoes`, nos subcasos corrigir e remover |
| M-6 | Trocar `relavrar(colab, dia)` por `pass` no ato administrativo. `app/ponto/services/intervalo_admin.py:158` | `test_origem_par_repetir_desfazer` |

### Adaptações dos doze mutantes

- **m5** — O plantio `if paga:` → `if False:` passa a ser feito em `app/ponto/registro_batida.py:371`. A passada consome essa guarda compartilhada.
- **m7b** — Preservar a troca de lavratura do anexo, utilizando `if (colab.empresa_id, colab.pk, *tripla(colab, dia)[1:]) not in completas:`. `app/ponto/services/intervalo_admin.py:123`.
- **m10** — O plantio original permanece aplicável. A prova usa conta sem a permissão, mas com alcance sobre a pessoa, mantendo a capacidade de detectar a retirada da autorização. `app/ponto/tests/test_intervalo_admin.py:142`.

As mortes esperadas são hipóteses de RED para a sessão certificar [nao verificado]. A conta de origem já aparecia correta no anexo x_5, portanto o RED financeiro contra o HEAD anterior permanece também [nao verificado].

Perguntas de lei: 0.

## 31/12 21:28 · sessao ba9b1cde754f · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: prova e suíte pela sessão | onde: app/templates/core/_drawer_generico.html:16

**P-1 a P-4 cumpridos.**

- P-1. Atribuição direta da origem do foco restaurada. `app/templates/core/_drawer_generico.html:16`
- P-2. Conferência de fechamento por Esc preservada. `app/ponto/tests/test_smoke_gaveta_ausencia.py:47`
- P-3. Proteção do GPS preservada. `app/static/js/geo-colab-map.js:35`
- P-4. Guarda com `.closest()` retirada integralmente. `app/templates/core/_drawer_generico.html:16`

**Retirada do caso B**

- Preparações `origem.focus()` e `link.focus()`.
- Conferência `document.activeElement===origem`.

Os três modos de fechamento pela tela Ausências continuam cobertos. `app/ponto/tests/test_smoke_gaveta_ausencia.py:72-75`

**Defeitos plantados**

O mutante que elimina a guarda da origem externa deixa de valer, pois essa guarda foi retirada do produto. `app/templates/core/_drawer_generico.html:16`

A correspondência com os identificadores n1, n3, n4, n5, n6, n7, v1, v2, v3 e v4 está [nao verificado]. Os anexos não definem essas mutações.

**Diff conferido**

| Arquivo | Entram | Saem |
|---|---:|---:|
| `_drawer_generico.html` | 1 | 1 |
| `test_smoke_gaveta_ausencia.py` | 1 | 3 |

RED fornecido em x_4. Verde na árvore nova [nao verificado]. Diff entregue na cópia, sem commit. [nao verificado]

PERGUNTAS DE LEI: 0

## 31/12 21:24 · sessao 1a6942622e45 · PILULA-UMA-MEDIDA · leitura · origem=Code

RESUMO: a peça cabe em 28 linhas de produto propostas, inclusive teclado, sem alterar o CSS comum | proximo: brief da peca 1 | onde: app/templates/colaboradores/lista.html:21, app/templates/colaboradores/partials/_lista_tabela.html:16, app/templates/core/_filtro_praca.html:3

A cópia já contém as medidas da casa, o leitor de `data-nome` e a moldura da gaveta de Ausências. O aproveitamento dessas peças é suficiente para construir a lista. (`app/static/css/hasner-ponto.css:298,342,408,448,523`, `app/templates/core/_drawer_generico.html:134`).

O primeiro `cat` não encontrou `x_1_aval.txt` e os três `git grep` falharam porque a cópia não contém o repositório Git. Completei as buscas com `rg` e usei o aval fornecido no enunciado. As contagens de acesso em produção e as medidas efetivas no navegador permanecem [nao verificado].

## 1. O que muda

Para as referências abaixo, `lista` designa `app/templates/colaboradores/lista.html` e `tabela` designa `app/templates/colaboradores/partials/_lista_tabela.html`.

| Letra | Hoje | Novo | Linhas que entram |
|---|---|---|---:|
| a | `span` com letra 14, peso 700 | `<h1>Colaboradores <span ...>({{ total }})</span></h1>` | 1 em lista:21 |
| b | Busca com lupa, borda `#e2e8f0`, canto 8 e medidas inline | `class="hx-campo-filtro"`, placeholder `Nome, matrícula ou CPF...`, manter `style="width:220px;"` | 3 em lista:33-35 |
| b | Selects de situação e empresa com medidas inline | `class="hx-campo-filtro"` em ambos | 2 em lista:36,43 |
| b | Praça com lupa e borda `#e2e8f0` | `class="hx-campo-filtro"`, placeholder `Pra&ccedil;a...`, manter largura 150px | 2 em app/templates/core/_filtro_praca.html:3,6 |
| c | Matrícula com fonte própria, nome, cargo, empresa, posto e admissão com letra própria | Herdar a letra da `hx-table`, mantendo o negrito do nome e a cor do cargo | 6 em tabela:18,20,23,24,25,42 |
| d | `senha`, `rev` e `A definir` com estilos próprios | `<span class="badge badge-warn">` em cada um | 3 em tabela:21,28,30 |
| e | Admitir, Filtrar e Limpar com letra e padding inline | Suprimir o atributo `style`, conservando as classes atuais | 3 em lista:22,50,51 |
| f | `<tr class="col-row" data-volta-reabrir="calendario-{{ c.pk }}">` | Acrescentar `data-nome="{{ c.nome }}"` na abertura da linha | 1 em tabela:16 |

A regra do título já entrega 18px, peso 600. Os campos entregam letra 12, padding 5×8, canto 6, borda `#cbd5e1`, com 10px laterais na busca. O botão entrega letra 12,5 e padding 6×14. O amarelo já existe na `badge-warn`. (`app/static/css/hasner-ponto.css:298,342-368,378-392,512-524`).

### Complemento de teclado dentro do teto

Hoje a pessoa abre pelo `onclick` do `<tr>`, que não recebe foco normalmente. As duas âncoras da paginação também carecem de `href`. (`tabela:16-17,55,59`).

Proposta que reaproveita o próprio clique da linha, sem acrescentar JavaScript ao produto.

```html
<button type="button" class="col-nome"><strong>{{ c.nome }}</strong></button>
```

O clique nativo do botão propaga até a linha e entrega o mesmo `this` ao `abrirPainelColab`. A alteração ocupa a linha já contabilizada em c). Acrescentar cinco linhas de CSS local para herdar a fonte, retirar o desenho do botão e oferecer foco visível, seguindo o precedente de Vincular. (`tabela:17,20`, `app/templates/colaboradores/vincular.html:13-14`).

Na paginação, trocar as duas âncoras por `button type="button"`, preservando integralmente os atributos HTMX, textos e medidas atuais. (+2 linhas, `tabela:55,59`).

### Conta do teto

| Arquivo | a–f | Teclado | Total proposto |
|---|---:|---:|---:|
| `lista.html` | 9 | 5 | 14 |
| `_lista_tabela.html` | 10 | 2 | 12 |
| `_filtro_praca.html` | 2 | 0 | 2 |
| **Total** | **21** | **7** | **28** |

Sobram **22 linhas das 50**. A conta é de linhas propostas que entram, incluindo substituições. O diff efetivo é [nao verificado].

Economia principal. Zero linhas novas em `hasner-ponto.css`, `_drawer_generico.html`, `hasner-table.js` e na view. (`app/static/css/hasner-ponto.css:298,342,352,448,523`, `app/templates/core/_drawer_generico.html:134`, `app/colaboradores/views.py:1256-1325`).

## 2. Quem mais lê

### Filtro comum de praça

Nove inclusões confirmadas. Em todas, a troca visual esperada é a retirada da lupa do placeholder e a borda `#cbd5e1` do campo de texto. As medidas restantes já coincidem com as da classe comum. (`app/templates/core/_filtro_praca.html:3-7`, `app/static/css/hasner-ponto.css:342-348`).

| Tela | Inclusão |
|---|---|
| Colaboradores | `app/templates/colaboradores/lista.html:49` |
| Postos | `app/templates/colaboradores/postos.html:36` |
| Férias vencendo | `app/templates/relatorios/ferias_vencendo.html:24` |
| Inconsistências | `app/templates/relatorios/inconsistencias.html:20` |
| Horas do mês | `app/templates/relatorios/horas_mes.html:26` |
| Absenteísmo | `app/templates/relatorios/absenteismo.html:20` |
| Benefícios consolidado | `app/templates/relatorios/beneficios_consolidado.html:30` |
| Atestados | `app/templates/relatorios/atestados.html:22` |
| Afastados | `app/templates/relatorios/afastados.html:18` |

A escolha continua usando `fp-inp`, `fp-pk`, o campo oculto `name="praca"`, os itens `fp-item` e `fpPick`. (`app/templates/core/_filtro_praca.html:3-35`).

### Consumidores de `.hx-table`

A busca encontrou 69 declarações de tabela em 65 arquivos de template. Censo abaixo, com caminhos relativos a `app/templates/`.

| Grupo | Arquivos e linhas |
|---|---|
| Chamados | `chamados/partials/tabela_chamados.html:5`, `_he_da_central.html:4`, `_lista_chamados.html:15` |
| Colaboradores | `colaboradores/beneficios_colaborador.html:16`, `configuracao_va.html:45`, `conta_bancaria_historico.html:16`, `editar.html:185`, `empresas.html:15`, `fila_solicitacoes_beneficio.html:39`, `gestao_usuarios.html:14`, `linhas_transporte.html:45`, `pracas.html:15`, `vincular.html:54` |
| Colaboradores, parciais | `colaboradores/partials/_lista_tabela.html:2`, `_postos_tabela.html:2`, `colaboradores/uniformes/_gaveta.html:8`, `_pecas.html:16`, `lista.html:15` |
| Core | `core/dashboard_supervisor.html:37,59,81,107`, `core/log_auditoria.html:42` |
| Configurações | `core/config/_contas_setores_atividades.html:14`, `aplicacoes.html:75`, `carga_semanal.html:12`, `feriados.html:32`, `parametros.html:26`, `saude.html:25`, `sindicatos.html:11` |
| Férias | `ferias/_secao_colab.html:112`, `agendar_lote.html:32`, `cancelar_admin_massa.html:35`, `saldo.html:54`, `solicitacoes.html:7` |
| Folha | `folha/_gestao_colunas.html:62`, `_gestao_lista.html:22`, `_gestao_txts.html:4`, `_rescisao_emissoes.html:3`, `_rescisao_lista.html:4`, `_rescisao_posicao.html:46`, `_retrato_lista.html:23`, `historico_exportacoes.html:7`, `integracoes_lista.html:15`, `rubricas_quadro.html:35,68` |
| Holerite | `holerite/confirmacao.html:20`, `lista_dp.html:46` |
| Ponto | `ponto/ausencias.html:101`, `batidas_offline_pendentes.html:39`, `fechamento.html:259`, `fila_justificativas.html:86`, `flip_fila.html:7`, `gestao_he_periodo_previa.html:42`, `historico_atestados.html:32`, `importar_aej.html:35`, `motivos_retratacao.html:17`, `tipos_ausencia.html:29`, `turnos_abertos.html:66` |
| Relatórios | `relatorios/absenteismo.html:24`, `afastados.html:22`, `atestados.html:26`, `atestados_lote.html:58`, `beneficios_consolidado.html:47`, `extrato_parcial.html:47`, `ferias_vencendo.html:28`, `horas_mes.html:46`, `inconsistencias.html:24`, `ranking_furos.html:52` |

O Painel Situacional usa `.hx-table-modelo`, que compartilha as regras visuais. A supressão dos estilos inline exclusivamente na lista preserva também esse consumidor. (`app/templates/colaboradores/partials/painel_situacional.html:287`, `app/static/css/hasner-ponto.css:448-485`).

### Quem abre a ficha e quem lê o texto

- **Lista** chama `abrirPainelColab` passando o `<tr>`. (`tabela:16-17`).
- **Postos** chama a mesma função passando um botão que já possui `data-nome`. (`app/templates/colaboradores/partials/painel_posto.html:61`).
- **Folha** chama `abrirDrawer` diretamente, com nome e competência. (`app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_gestao_lista.html:36`).
- **Benefícios** tem seu próprio leitor da linha, com `data-cid` e `data-nome`, e chama `abrirDrawer`. (`app/templates/colaboradores/_tabela_beneficios.html:24,37`, `app/templates/colaboradores/beneficios_lista.html:84-86`).
- O fallback que lê o primeiro texto da linha está centralizado na função comum. (`app/templates/core/_drawer_generico.html:134`).
- O motor da tabela consome `data-value` ou texto da célula para ordenação e largura automática. (`app/static/js/hasner-table.js:35-39,193-214`).
- A volta do calendário procura `data-volta-reabrir` e executa seu clique. (`app/templates/core/_posicao_volta.html:147-151`).

## 3. A tabela

A altura de 28px já está declarada no CSS. A diferença atual está principalmente na letra escrita dentro das células. (`app/static/css/hasner-ponto.css:448-469`).

| Célula | Letra atual | Altura e conteúdo |
|---|---|---|
| Mat | 11px, monospace | Texto, altura CSS 28px. `tabela:18` |
| Nome | 12px, negrito | Selo eventual `senha`, hoje 9px. `tabela:19-21` |
| Cargo | 12px, cinza | Texto ou travessão. `tabela:23` |
| Empresa | 12px | Texto. `tabela:24` |
| Posto | 12px | Selo `rev` de 9px ou `A definir` de 11px. `tabela:25-31` |
| Situação | 11px | Badges da casa. `tabela:33-40` |
| Admissão | 12px | Data ou travessão. `tabela:42` |

Todas as células herdam padding vertical de 2px por lado, borda inferior de 1px, `line-height:1.2`, `white-space:nowrap` e altura de 28px. O cabeçalho já tem letra 10px e altura 28px. (`app/static/css/hasner-ponto.css:456-485`).

**O que pode aumentar a altura**

- O badge da casa tem 11px × 1,4 + 4px de padding, aproximadamente 19,4px. Com a folga e borda da célula, a conta simples dá 24,4px. Cabe nominalmente em 28px. A medida real com alinhamento de texto deve ser conferida no navegador. (`app/static/css/hasner-ponto.css:460-469,512-519`).
- Nenhuma das sete células de pessoa contém foto ou SVG. (`tabela:18-42`).
- O botão nativo proposto para o nome deve herdar letra e altura e ter padding e borda zerados. (`tabela:20`, `app/templates/colaboradores/vincular.html:13-14`).
- Os botões da paginação ficam após a tabela. (`tabela:48-61`).
- A linha de lista vazia tem padding de 24px e constitui um caso separado das 25 linhas de pessoas. (`tabela:45`).

A altura calculada atualmente é **28px como medida CSS**. A altura efetiva de cada linha antes e depois, inclusive as que contêm dois conteúdos alinhados, permanece [nao verificado].

### Largura arrastada

A chave é `localStorage["hx.table.v2:colaboradores"]`. Dentro dela ficam largura e visibilidade por `data-col`, ordenação e densidade. É uma preferência do navegador e da origem, compartilhada por usuários que utilizem o mesmo perfil do navegador. (`app/static/js/hasner-table.js:11,46-50,63-86`).

A restauração aplica a largura ao `th` e aos `td`, e o arrasto grava a preferência ao soltar. (`app/static/js/hasner-table.js:89-110,151-167`).

Preservar `class="hx-table"`, `data-key="colaboradores"`, todos os `data-col` e `data-value`. Assim, as preferências existentes continuam legíveis. (`tabela:2,5-11,18-42`).

Há uma limitação anterior à peça. A paginação HTMX substitui a tabela inteira, enquanto a inicialização automática do motor ocorre em `DOMContentLoaded`. A preferência continua armazenada, mas a largura visual poderá voltar à inicial durante um swap, até uma recarga completa. (`tabela:55,59`, `app/static/js/hasner-table.js:280-283,360-367`). Ocorrência efetiva no navegador [nao verificado].

## 4. O nome na gaveta

**Sim. Basta acrescentar `data-nome="{{ c.nome }}"` à linha para resolver o título nesta peça.** O leitor já prefere o atributo ao primeiro texto, e `abrirDrawer` escreve o título com `textContent`. (`app/templates/core/_drawer_generico.html:20,125-144`).

Funciona pelo desenho atual em quatro situações.

- Render inicial da lista. (`app/colaboradores/views.py:1325`, `lista:57`).
- Filtro e ordenação por endereço, que renderizam novamente as linhas. (`app/colaboradores/views.py:1259-1298`, `tabela:5-11`).
- Ordenação local, que move o próprio elemento `<tr>`. (`app/static/js/hasner-table.js:208-218`).
- Paginação HTMX, que renderiza novamente o mesmo partial. (`app/colaboradores/views.py:1323-1324`, `tabela:55,59`).

As duas cascas carregam o mesmo CSS, motor de tabela e drawer. (`app/templates/base.html:17,84,406`, `app/templates/base_app.html:17,78,154`).

Há uma particularidade importante. A lista declara literalmente `{% extends 'base.html' %}`. Os smokes existentes exercitam a segunda casca substituindo o pai durante o render do teste. É esse precedente que deve ser reaproveitado. (`lista:1`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:113-138`).

### Aspas e acento

Usar a variável Django diretamente em atributo delimitado por aspas duplas, como já faz Postos. O escape HTML padrão transforma as aspas em entidades, o DOM entrega o valor decodificado e o título usa `textContent`. Acentos permanecem no nome. (`app/config/settings/base.py:72-91`, `app/templates/colaboradores/partials/painel_posto.html:61`, `app/templates/core/_drawer_generico.html:20,134`).

Caso de prova obrigatório proposto, `col02 D'Ávila "Neto"`, com comparação exata entre nome da fixture, `getAttribute('data-nome')` e título da gaveta. Execução [nao verificado].

## 5. As provas

### Testes existentes e o que cobram [nao verificado]

Caminhos relativos a `app/`.

| Teste | Cobrança encontrada | [nao verificado]
|---|---|
| `colaboradores/tests/test_selo_situacao_e_lampada.py:139-164` | Palavra do juiz na tabela e filtro Afastados. Preservar integralmente. |
| `core/tests/test_selo_performance.py:157,354-370,421-424` | Teto de 14 consultas na fixture existente. Preservar. |
| `core/tests/test_selo_navbar_preguicosa.py:102-108` | Navbar presente e badge correto. |
| `core/tests/test_smoke_drawer_resposta_atrasada.py:71-89,163-168` | A abertura atrasada não sobrescreve a outra ficha. O título esperado é obtido dinamicamente da abertura. |
| `core/tests/test_smoke_gaveta_carrega_uma_vez.py:111,276-300` | Abre a ficha pela linha e exercita Férias. |
| `core/tests/test_smoke_escala_botao_admin.py:17-30` | Abre a ficha e chega à escala administrativa. |
| `colaboradores/tests/test_volta_calendario_drawer.py:66-77` | Reabertura do calendário pela função comum. |
| `colaboradores/tests/test_volta_calendario_chamado.py:119-138` | Origem e filtros carregados na volta. |
| `core/tests/test_selo_volta_ao_contexto.py:557-588` | A origem da ficha e os filtros sobrevivem à volta. |
| `core/tests/test_smoke_gaveta_do_posto.py:330-355` | Abre a ficha por Postos e confere a continuidade da gaveta. |
| `ponto/tests/test_smoke_gaveta_ausencia.py:79` | Depois da ausência, a ficha abre com o nome correto. Continua valendo nesta peça. |

Leitores indiretos de Postos e Benefícios encontrados pela busca original. `core/tests/test_supervisao_campo.py:597,602`, `core/tests/test_painel_campo_postos.py:238`, `colaboradores/tests/test_troca_de_posto_leva_a_escala.py:245`, `colaboradores/tests/test_j3_chave_acao.py:39,43,47`, `colaboradores/tests/test_get_sanitizado.py:34`.

**Cobranças de aparência que precisam mudar:** nenhuma asserção específica sobre os atuais 14px do título, 12px das células, lupa ou rosa do `rev` foi encontrada nos leitores diretos. O teste de resposta atrasada pode ganhar a expectativa explícita `'tituloB': self.bia.nome` no cenário de Colaboradores, tornando o título uma cobrança independente do valor recebido da abertura. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:71,163-168`).

A guarda do modelo já existe, mas sua lista de provas ainda não contém Colaboradores. (`app/core/tests/test_modelo_da_casa.py:21,101-106`). O teste de origem única das pílulas varre os templates e o CSS e permanece aplicável. (`app/core/tests/test_pilula_uma_medida.py:38-66`).

### Teste novo [nao verificado]

Reaproveitar **`Cena`**, de `app/chamados/tests/test_resolver.py:35-64`, que já fornece admin autenticado, duas empresas, duas praças, dois postos e três pessoas. Usar o relógio de 31/12/2026.

Para o navegador, reaproveitar estas três peças existentes.

- Troca do pai por `ExtendsNode.get_parent` nas duas cascas. (`app/core/tests/test_smoke_drawer_resposta_atrasada.py:117-138`).
- `NavegadorComPortas.navegar`, que aceita largura e altura e usa as portas Django reais. (`app/core/tests/navegador_com_portas.py:111-149`).
- Gestos reais CDP de mouse e teclado, já utilizados em Vincular. (`app/colaboradores/tests/test_vincular_gaveta.py:60-65,194-200`, `app/core/tests/test_smoke_supervisao_campo.py:136`).

Proposta de `prova_colaboradores` no `test_modelo_da_casa.py`, com este orçamento de implementação.

| Bloco | Linhas previstas |
|---|---:|
| Imports e associação em `PROVAS` e no conjunto de telas provadas antes da aprovação | 8 |
| Fixture de 60 pessoas, completando a `Cena` e preparando os casos especiais | 12 |
| Caracterização da consulta, IDs e totais antes da cura | 12 |
| Roteiro de navegador, medidas, filtros, paginação, ordem, largura e abertura | 36 |
| Matriz de execução nas duas cascas e dois tamanhos, mouse e teclado, veredito e pedidos | 20 |
| Expectativa explícita do título no smoke de resposta atrasada | 1 |
| **Total** | **89** |

Orçamento proposto [nao verificado]. A integração usa `app/core/tests/test_modelo_da_casa.py:21,35-48,101-106` e as peças de navegador citadas.

O roteiro precisa cobrar:

1. Universo de 60 pessoas, `situacao=todos`, com 25, 25 e 10 linhas nas três páginas. O filtro padrão é ativo, portanto o caso que inclui a pessoa desligada precisa escolher Todos explicitamente. (`app/colaboradores/views.py:1273,1291-1304`).
2. Uma pessoa sem posto, uma com senha inicial, uma desligada e um posto com `revisar=True`, distribuídos pela primeira página. Comparar os três selos amarelos e o estado desligado. (`tabela:19-40`, `app/colaboradores/models.py:271,325,355`).
3. Título `h1` e total, medidas dos quatro filtros e dos três botões, sete colunas, letra 11 nas células e descendentes de texto, cabeçalho 10 e todas as 25 linhas de 28px. (`lista:21-51`, `tabela:5-42`, `app/static/css/hasner-ponto.css:298,342-392,448-485`).
4. Filtro por busca, situação, empresa e praça, com recorte que ainda tenha duas páginas. Comparar os IDs em sequência, total, valores dos campos, endereço, ordem e página antes e depois da cura. (`app/colaboradores/views.py:1259-1324`).
5. Nome com aspas e acento na abertura inicial e após filtrar, ordenar e paginar. Clicar pelo mouse e chegar ao botão do nome por Tab e Enter reais. Conferir nome exato, URL da ficha e pessoa no corpo. (`tabela:16-20`, `app/templates/core/_drawer_generico.html:125-144`).
6. Abrir e fechar a ficha mantendo DOM da lista, ordem, filtro, página e rolagem; abrir outra gaveta depois e conferir seu título e conteúdo. (`app/templates/core/_drawer_generico.html:13-59,97-110`).
7. Arrastar uma coluna, conferir a chave de armazenamento, recarregar e conferir a aplicação da largura. (`app/static/js/hasner-table.js:46-50,89-99,151-167`).
8. Comparação exata do número de consultas nas mesmas requisições completas, HTMX e de abertura da ficha, por casca. Capturar o número na base anterior à cura, com a mesma fixture e aquecimento, por `CaptureQueriesContext`. O harness HTTP atende os pedidos Django na própria thread de teste. (`app/core/tests/test_selo_performance.py:354-363`, `app/core/tests/navegador_com_portas.py:111-127,151-169`).

O teto existente de 14 consultas não prova igualdade entre antes e depois. Os números exatos desta fixture e de cada casca permanecem [nao verificado].

Matriz obrigatória da prova proposta: 2 cascas × 2 dimensões (1920×950 e 1366×650) × 2 meios de entrada = 8 execuções. (`app/core/tests/navegador_com_portas.py:139-149`, `app/colaboradores/tests/test_vincular_gaveta.py:60-65`).

## 6. Seis defeitos para plantar

Cada defeito deve ser aplicado isoladamente pelo 

[truncado em 20000 de 28626 caracteres]

_2718 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
