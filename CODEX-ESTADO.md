# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 00:37** · publicado em **01/01/2027 00:38** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 00:37 · sessao 84a406a58b1a · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e verificação | onde: app/templates/chamados/painel_gestao.html:312

Diff entregue na cópia, sem commit. Sintaxe conferida estaticamente. [nao verificado]

### V-1 a V-7

| Item | Entrega | Referência |
|---|---|---|
| V-1 | Placar acompanha mudanças de recorte, preservando a proteção contra respostas atrasadas. | `app/templates/chamados/painel_gestao.html:263,318` |
| V-2 | Prévia e envio usam os seis filtros efetivos. Ausência do recorte interrompe a cobrança com aviso. | `app/templates/chamados/painel_gestao.html:62` |
| V-3 | Origem da ficha conserva recorte, página e modo. | `app/templates/chamados/painel_gestao.html:455` |
| V-4 | Resolver pula campos ausentes. | `app/templates/chamados/painel_gestao.html:604` |
| V-5 | Grade de duas colunas exclusivamente na Central até 600 px. | `app/templates/chamados/painel_gestao.html:27` |
| V-6 | Import deslocado para o topo. | `app/chamados/views.py:14` |
| V-7 | Provas da Equipe, paginação, cobrança com B pendente, origem da ficha e Resolver sem supervisor. | `app/chamados/tests/test_central_supervisor.py:50`, `app/chamados/tests/test_smoke_central_abre_resolver.py:47` |

### Teto conferido

| Categoria | Adições | Teto |
|---|---:|---:|
| Produto | 19 + 1 import deslocado, isento | 20 |
| Testes | 30 | 30 | [nao verificado]

Nenhuma linha Python acrescentada acima de 160 colunas.

### Seis defeitos para plantar

| Mutante | Trecho literal e troca | Prova que deve cair |
|---|---|---|
| 1 | Retirar `atualizarPlacar();` de `painel_gestao.html:318`. | `test_central_supervisor.py:60`, Equipe permanece desatualizada. |
| 2 | Trocar `supervisor_id: filtros.supervisor_id \|\| ''` por `supervisor_id: document.getElementById('f-supervisor').value` em `painel_gestao.html:66`. | `test_central_supervisor.py:73`, prévia e envio passam a B. |
| 3 | Retirar `if (fe) new URLSearchParams(fe.dataset.voltaFiltrosPagina).forEach((v,k) => origem.searchParams.set(k,v));` de `painel_gestao.html:456`. | `test_central_supervisor.py:67`, origem incorreta. |
| 4 | Retirar `if (!campo) return;` de `painel_gestao.html:604`. | `test_smoke_central_abre_resolver.py:47`, navegação interrompida. |
| 5 | Retirar `@media(max-width:600px){ #toolbar-chamados .hx-filtro-uma-linha{grid-template-columns:repeat(2,minmax(0,1fr))!important;}}` de `painel_gestao.html:27`. | As três provas a 375 px de `test_smoke_central_limpa.py:145,192,349`. |
| 6 | Voltar `from colaboradores.services.estrutura import recorte_supervisor` para dentro de `placar_json`, retirando-o de `views.py:14`. | `bin/import_tardio_contra_o_ar.py:196`, mediante o hash em produção anterior ao símbolo. |

### Sem prova executada

- RED, mutantes, suíte e os três smokes a 375 px [nao verificado]. [nao verificado]
- Voltar real da ficha, resposta atrasada durante paginação e subida real [nao verificado].
- Cobrança na ausência do recorte possui a guarda em `app/templates/chamados/painel_gestao.html:63`, mas ficou sem prova específica.

Nenhuma decisão ficou de fora do teto. Certificação pendente pela sessão.

## 01/01 00:32 · sessao 05f5860c7ee6 · PIRAMIDE-DOS-JUIZES · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, medir pista/VM e encaminhar ao verificador | onde: app/core/tests/test_piramide_dos_juizes.py:60

Diff entregue na cópia. **O medidor ficou com zero ligações novas, zero erros e zero dívidas de ligação.** As demais catracas também ficaram zeradas. O medidor ampliado final levou 39,81 segundos (`saldo_selos_final.txt:4` e `:9`).

## P-1 — Sete ligações reclassificadas

Conferidas as chamadas às autoridades e inscritos os caminhos de produção no registro.

| Origem → destino | Caminho | Registro |
|---|---|---|
| `tarefa_do_dia → aplicar_tolerancia` | Calendário, espelho, apuração comercial | `app/core/juizes.py:2062` |
| `reconciliar_por_ausencia → motivo_do_veto` | Fecho por ausência, sinal, cartório | `app/core/juizes.py:2065` |
| `reconciliar_por_ausencia → fio_vivo` | Sinal, consulta aos fios vivos do dia | `app/core/juizes.py:2068` |
| `ChamadoColaborador.abrir → competencia_entregue` | Reabertura, sinal, cartório, guarda da entrega | `app/core/juizes.py:2071` |
| `reconciliar_por_ausencia → dia_da_pergunta_trancado` | S143, S128, consulta à tranca | `app/core/juizes.py:2074` |
| `ChamadoColaborador.abrir → dia_da_pergunta_trancado` | Cartório, E2, pergunta absolvida | `app/core/juizes.py:2077` |
| `ChamadoColaborador.abrir → periodo_trancado` | E2, consulta às perguntas frescas | `app/core/juizes.py:2080` |

Essas são as sete expectativas reclassificadas no selo guardado (`app/core/tests/test_piramide_dos_juizes.py:73`).

## P-2 e P-3 — Limites

Os oito cortes permanecem inscritos.

- Órfã → períodos, vínculo e virada da meia-noite. Retorno antecipado por `fortes=True` (`app/core/juizes.py:2136`).
- Tarefa → tipo estrito, competência fechada, eventos do fechamento e dia encerrado. Cortes pelos parâmetros da consulta (`app/core/juizes.py:2148`).
- CSF → tranca da pergunta. `ignorar_tranca=True` (`app/core/juizes.py:2164`).

As duas ligações para `pode_agir_chamado`, de Abrir e Reconciliar, estão marcadas **a conferir**, com os motivos respectivos (`app/core/juizes.py:2168`).

O ponto cego do leitor conserva o destino ESMERIL-V2 (`app/core/juizes.py:2133`, `app/docs/CORTES.md:1854`).

## P-4 e P-5 — Registro e dívidas

As quatro perguntas receberam as camadas pedidas (`app/core/juizes.py:1644`).

| Pergunta | Camada |
|---|---:|
| `vao_da_jornada` | 1 |
| `abono_oferecido_no_dia` | 2 |
| `dias_uteis_decorridos` | 1 |
| `escala_descreve_a_pessoa` | 2 |

Além das sete reclassificadas, entraram 11 composições declaradas de Resolver, Folha e Escala, com os caminhos registrados (`app/core/juizes.py:2083`).

O saldo dos 34 limites ficou assim (`app/core/juizes.py:2135`).

| Grupo | Quantidade | Destino |
|---|---:|---|
| Limites anteriores conservados | 10 | ESMERIL-V2 |
| Ramos cortados do motor V3 | 23 | O280 / ESMERIL-V2 |
| Tarefa → oferta de abono | 1 | FOLGA-NO-RESOLVER-DIA / ESMERIL-V2 |

**Lista de dívidas de ligação errada** — vazia (`app/core/juizes.py:2273`).

A catraca confere entrada nova, entrada morta, motivo do limite, dona da dívida e duplicidade com composição declarada (`app/core/management/commands/gerar_diagrama.py:1035`).

## P-6 a P-8 — Guarda e testes [nao verificado]

- **P-6.** A mensagem identifica a ligação, o arquivo, a linha, o percurso até a autoridade e a declaração pronta para colar. A entrada de dívida histórica exige preencher a dona (`app/core/management/commands/gerar_diagrama.py:1050`).
- **P-7.** Fontes, AST e grafo são reutilizados. A busca de ciclos descarta caminhos sem retorno à raiz. A travessia dos nós lexicais também elimina uma passagem completa pela AST (`app/core/tests/test_piramide_dos_juizes.py:43`, `app/core/management/commands/gerar_diagrama.py:694`, `:1067`).
- **P-8.** Os selos cobrem ascensão proibida, omissão de composição, recálculo, ciclo, limite sem motivo, dívida sem dona, dívida morta e mensagem de inscrição (`app/core/tests/test_piramide_dos_juizes.py:278`, `:331`, `:348`, `:363`, `:379`, `:459`).

O mapa já lê o valor efetivo de `JUIZES`. O seu passivo foi conferido com 96 arquivos no universo e saldo zero (`app/core/mapa/contrato.py:158`, `app/core/tests/test_selo_mapa_contrato.py:87`).

## Teto

Contagem final por `git diff --numstat HEAD`.

| Arquivo | Adições | Remoções | Total |
|---|---:|---:|---:|
| `app/core/juizes.py` — declarações | 175 | 55 | Isento |
| `app/core/management/commands/gerar_diagrama.py` | 46 | 14 | **60/60** |
| `app/core/tests/test_piramide_dos_juizes.py` | 101 | 18 | **119/120** |

Nenhuma linha adicionada ultrapassa 160 colunas. `git diff --check HEAD` sem apontamentos.

## Saldo do medidor

| Item | Antes | Depois |
|---|---:|---:|
| Erros de classificação | 4 | 0 |
| Ligações novas sem inscrição | 35 | 0 |
| Limites inscritos | 17 | 34 |
| Dívidas de ligação errada | — | 0 |

Fonte dos números: `saldo_antes.txt:2`, `saldo_final.txt:2` e `saldo_selos_final.txt:4`.

Ciclos, recálculo, respondedores sem chamador e incertezas também ficaram com diferença vazia (`saldo_selos_final.txt:5` a `:8`).

## Dez defeitos para plantar

As referências de código abaixo são de `app/core/management/commands/gerar_diagrama.py`, salvo indicação. Os testes estão em `app/core/tests/test_piramide_dos_juizes.py`.

| Nº | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `violacoes.update(('1 le 2', o, d) for o, d in proibidas)` — linha 1031 | Apagar | `test_M1_aresta_ascendente_mesmo_com_declaracao:331` |
| 2 | `violacoes = {('aresta sem declaracao', o, d) for o, d in efetivas - declaradas - proibidas}` — linha 1029 | `violacoes = set()` | `test_M5_composicao_decorativa_e_omissa:459` |
| 3 | `if _predicado_agendamento(m[1]):` — linha 1138 | `if False:` | `test_M3_template_volta_ao_predicado_proprio:363` |
| 4 | `ciclos.add(tuple(caminho + [raiz]))` — linha 1078 | `pass` | `test_M2_ciclo_de_duas_composicoes_declaradas:348` |
| 5 | `if len(entrada) != 4 or not isinstance(entrada[3], str) or not entrada[3].strip() or entrada[3] == '<dona>':` — linha 1039 | `if False:` | `test_catraca_limite_sem_motivo_e_divida_sem_dona:278` |
| 6 | `mortas = Counter(passivo) - Counter(atuais)` — linha 1174 | `mortas = Counter()` | `test_catraca_divida_nova_e_morta:288` |
| 7 | `linhas.append(f'    {entrada!r},')` — linha 1063 | `pass` | `test_mensagem_da_composicao_omissa_e_ascendente:295` |
| 8 | `elif destino in alcancam and destino not in caminho:` — linha 1079 | `elif destino > raiz and destino not in caminho:` | `test_ciclos_conservam_dois_caminhos_ate_o_mesmo_juiz:307` |
| 9 | `arv = (arvores or {}).get(rel) or ast.parse(src)` — linha 1143 | `arv = ast.parse(src)` | `test_censo_e_recalculo_reusam_as_arvores:320` |
| 10 | `('turno/marcos', 'o vao entre dois blocos continua a mesma jornada?', 1),` — `app/core/juizes.py:1644` | Apagar | `test_camadas_das_quatro_perguntas_do_dia:112` |

Os mutantes 5 a 10 foram exercitados pontualmente em memória e produziram RED. Os mutantes 1 a 4 aguardam a conferência da sessão.

## O que ficou sem prova

- Tempo dos testes isolados na pista e na VM [nao verificado]. A medida de 39,81 s refere-se ao medidor ampliado. [nao verificado]
- Ocorrência efetiva das ligações em produção [nao verificado].
- Suíte, bateria, certificação do RED-CERTO e aprovação do opus verificador [nao verificado]. [nao verificado]

**PERGUNTAS DE LEI: 0.**

## 01/01 00:23 · sessao ec51735a06b8 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: achado | proximo: sessão executar RED, mutantes e suíte | onde: app/chamados/tests/test_smoke_central_historico.py:14

**Construção entregue na cópia, dentro dos dois tetos.** Certificação pelo navegador e pela suíte pendente [nao verificado]. [nao verificado]

## E-1 a E-8

| Item | Entrega |
|---|---|
| E-1 | Quadro clicável por mouse, Enter e Espaço, com seta, borda e devolução de foco. `app/templates/chamados/painel_gestao.html:135,358,367` |
| E-2 | Clique condicionado a `ver_gestao_de_campo`. `app/chamados/views.py:894` |
| E-3 | Dica conforme o aval, nas duas condições de permissão. `app/templates/chamados/painel_gestao.html:135` |
| E-4 | Partial compartilhado para troca do dia, preservando o ramo de supervisor. `app/templates/core/partials/_campo_trocar_dia.html:2`, `app/templates/core/partials/_supervisores_script.html:692` |
| E-5 | Retirada do botão e do script exclusivos do Raio-X da Central. A rota permanece em `app/chamados/urls.py:28`. |
| E-6 | Dica Cobrar preenchida na abertura e atualizada pelo placar, com tratamento dos seis zeros e do gravado incompleto. `app/chamados/services/painel.py:202,316`, `app/templates/chamados/painel_gestao.html:53,287` |
| E-7 | Resolver com contorno azul, negrito e novo SVG de 18 px. `app/templates/chamados/partials/_acoes_filtro.html:48`, `app/templates/includes/icons.html:86` |
| E-8 | Provas de navegador, permissão, histórico, PDF e aceite escritas. `app/chamados/tests/test_smoke_central_historico.py:14,63`, `app/chamados/tests/test_central_filtro.py:124,169` |

## Teto conferido

| Categoria | Entradas brutas | Movidas literalmente | Cobradas | Teto |
|---|---:|---:|---:|---:|
| Produto | 52 | 2 | **50** | 50 |
| Testes | 100 | 0 | **100** | 100 | [nao verificado]

Linhas movidas literalmente de `_supervisores_script.html`, na base, para `_campo_trocar_dia.html:2–3`:

- `const urlDia = (secao, dia) => secao.dataset.urlDia + '?dia=' + dia + secao.dataset.parametrosVolta;`
- `const drawerVisivel = () => document.getElementById('drawer-geral-backdrop').style.display !== 'none';`

`git diff --check` e análise sintática Python concluídos. As linhas Python introduzidas respeitam 160 colunas.

## Dez defeitos para plantar

Os testes indicados são os que devem cair. A execução dos mutantes está [nao verificado]. [nao verificado]

| Nº | Trecho literal | Troca | Teste esperado | [nao verificado]
|---|---|---|---|
| 1 | `?aba=historico&parcial=1` | Acrescentar `&dia=2026-12-30` | Histórico, linha 14 |
| 2 | `event.key==='Enter'\|\|event.key===' '` | `event.key==='Enter'` | Histórico, linha 14 |
| 3 | `document.getElementById('quadro-equipe').focus()` | `void 0` | Histórico, linha 14 |
| 4 | `tem_acao(request.user, 'ver_gestao_de_campo')` | `True` | Sem direito, linha 63 |
| 5 | `{% include "core/partials/_campo_trocar_dia.html" %}` na Central | Apagar o include | Histórico, linha 14 |
| 6 | `Resolver` seguido de `</button>` | Acrescentar novamente `<button id="btn-raiox">Raio-X</button>` | Central rápida, linha 253 |
| 7 | `return aceite if completo else placar_aceite(empresa if empresa.isdigit() else None)` | `return placar_aceite(empresa if empresa.isdigit() else None)` | Central filtro, linha 169 |
| 8 | `aceite_do_placar(lavrado, f_empresa) if so_placar or not so_lista else None` | `aceite_do_placar(lavrado, f_empresa)` | Central filtro, linha 169 |
| 9 | `${d.aceite.respondidos.d7}` | `${d.aceite.respondidos.hoje}` | Aceite vivo, linha 30 |
| 10 | `<use href="#icon-resolver"/>` | `<use href="#icon-check-circle"/>` | Histórico, linha 14 |

Endereços dos testes acima: [nao verificado]

- `app/chamados/tests/test_smoke_central_historico.py:14,63`
- `app/chamados/tests/test_central_rapida.py:253`
- `app/chamados/tests/test_central_filtro.py:169`
- `app/chamados/tests/test_aceite_placar_vivo.py:30`

## Pendências de certificação

- RED executado na base e morte dos dez mutantes [nao verificado].
- Caso de origem no Chromium, medidas reais, hover, download do PDF e fotos antes/depois [nao verificado].
- Tetos de consultas, provas da Gestão de campo e suíte do comboio [nao verificado]. [nao verificado]

**LEI-AKITA** — origem=`app/templates/chamados/painel_gestao.html:135`, testemunha=`app/core/views_painel_campo.py:93` e `app/chamados/services/verbos.py:287`, RED=`app/chamados/tests/test_smoke_central_historico.py:14`, quem-mais-le=Central e Gestão de campo, juízes novos=0, padrão=Single Source of Truth.

**AVISO AO RONALD, para a subida:** o quadro Equipe ganhou a porta do Histórico, o Resolver ganhou destaque e o aceite passou à dica Cobrar. `app/templates/chamados/painel_gestao.html:53,135`, `app/templates/chamados/partials/_acoes_filtro.html:48`.

## 01/01 00:19 · sessao cf2936cc447c · O280 · leitura · origem=Code

RESUMO: 10 | proximo: abrir a lavratura diária independente, com causas nas rubricas ainda pendentes | onde: app/docs/CORTES.md:5003

Os sete anexos foram lidos pelo conteúdo fornecido. Os arquivos locais dos anexos e a confirmação independente do hash ficaram [nao verificado].

## 1. Fatia 9, primeira parte — extra semanal

**Bloqueada pela 8.** A carga semanal já existe, mas faltam as parcelas definitivas que devem ser retiradas do excedente. `app/ponto/calculador/cadastro.py:53–54`, `app/docs/CORTES.md:5001`.

| Entrada necessária | O que existe na cópia |
|---|---|
| Cotas definitivas de HE50 e HE100 | Cotas condicionais, com vários casos ainda em dúvida. `app/ponto/calculador/noturno.py:57–87` |
| Trechos já remunerados | `_he` recorta os trechos, mas devolve somente quatro totais. `app/ponto/calculador/noturno.py:89–109` |
| Folga trabalhada e dobra de feriado | A cota fica indeterminada. `app/ponto/calculador/noturno.py:63–64` |
| Extra em minutos legais | O noturno legal está disponível, mas as cotas opcionais chegam em minutos de relógio. `app/ponto/calculador/noturno.py:111,144–159` |

No caso de origem da 9a, 2.700 minutos trabalhados menos 2.520 de limite e 60 já pagos resultam em 120 adicionais. Sem os 60 definitivos, existe risco de pagar novamente esses minutos. `app/docs/CORTES.md:5001`.

A causa da extra semanal deve permanecer **HE diária definitiva e trechos já remunerados indisponíveis**. `app/ponto/calculador/noturno.py:148–159`.

## 2. Fatia 9, segunda parte

### (a) Perda do descanso por falta — independente

**Pode andar sem a 8 e sem a 9a**, quanto à decisão de perder um descanso por semana. A conversão financeira integral do descanso do horista pode exigir a identificação das horas normais. `app/docs/CORTES.md:4987,4997`.

Entradas existentes:

- Dias obrigatórios, previsto, ciclo e repousos cadastrados. `app/ponto/calculador/cadastro.py:53–89`.
- Falta aprovada e condições para retirar a parcela coberta. `app/folha/export.py:149–170`.
- Cobertura integral vencedora. `app/ponto/turnos.py:2946–2958,3035–3053`.
- Encerramento do dia e turno ainda em curso. `app/ponto/turnos.py:2208–2225`.
- Vigência do emprego. `app/colaboradores/models.py:326–327`.
- Semana de segunda a domingo e competência da empresa. `app/escala/services/semana_do_posto.py:51`, `app/ponto/janelas.py:66–75`.

A falta decidida perde um descanso. O abono vencedor preserva o descanso por aquele evento. O furo permanece em dúvida. `app/docs/CORTES.md:4987,4997,3381`, `app/docs/LEIS.md:89,122`.

### (b) Reflexo das extras no descanso — dependente

**Bloqueado pela 8 e pela 9a.** O reflexo é um sexto das extras decididas da semana, excluída a dobra do feriado, nas semanas alcançadas pela norma. `app/docs/CORTES.md:4987,4997`, `app/docs/LEIS.md:869`.

A exceção já decidida é a semana com perda confirmada por falta, cujo reflexo é zero pelo caso de origem do aval. `app/docs/CORTES.md:4986`.

## 3. Fatia 10, ponto por ponto

| Regra do estudo | Dependência |
|---|---|
| 36 — Falta decidida | Grade e decisão administrativa. Independente. `app/docs/LEIS.md:89,122` |
| 37 — Falta coberta | Cobertura vencedora, competência e guarda. Independente. `app/folha/export.py:135–170` |
| 38 — Abono limitado | Previsto e trabalho conhecido. A classificação remuneratória da HE é dispensável para essa conta. `app/ponto/services/dia_pago.py:386–421` |
| 39 — Justificativa aprovada | Aprovação, previsto e trabalho financeiro. Independente quando o trabalho está decidido. `app/docs/CORTES.md:920` |
| 40 — Justificativa pendente ou rejeitada | Estado administrativo. Independente. `app/ponto/services/dia_decidido.py:464–479` |
| 41 — Crédito parcial | Pontualidade líquida, período e dia da jornada. Independente quando essas entradas estão decididas. `app/ponto/calculador/pontualidade.py:86–152` |
| 42 — Furo | Cadastro, pares, decisão e encerramento. Independente. `app/ponto/turnos.py:2208–2225`, `app/docs/LEIS.md:122` |

O dia sem par precisa de **zero informação da fatia 8** para decidir falta, abono integral, crédito aprovado ou furo. O realizado recebe zero declarado pela L-103. `app/docs/LEIS.md:131`.

Num dia comprovadamente sem trabalho, HE, noturno e intrajornada são zero. Num turno aberto ou com marca órfã, o realizado declarado zero não resolve a duração desconhecida do trabalho. `app/ponto/calculador/dia_e_pares.py:51–70`, `app/ponto/calculador/noturno.py:114–140`.

**A entrega é parcial quanto à lavratura financeira completa.** As sete regras administrativas podem avançar, preservando as dúvidas dos dias trabalhados e dos ajustes semanais. `app/ponto/calculador/noturno.py:148–159`, `app/ponto/calculador/regras.py:550–575`.

## 4. Ordem — abrir a fatia 10

A lavratura administrativa da 10 fornece à futura regra 50 justamente a falta decidida, a cobertura e os dias ainda em dúvida. Assim, evita construir duas vezes essa alimentação. `app/ponto/calculador/pontualidade.py:20–40`, `app/folha/export.py:149–213`.

A abertura independente está autorizada pelo item (5) do aval. `app/docs/CORTES.md:5003`.

# CONTRATO PARA O CONSTRUTOR — FATIA 10

**Objeto:** lavratura diária em memória, incluindo pessoas sem batidas na competência, exclusivamente pela porta `--dia-e-pares-v3`. `app/ponto/management/commands/diff_calculador.py:69–101`.

Casos sintéticos abaixo. Cadastro padrão: 08:00–17:00, pausa 12:00–13:00, previsto 480 minutos, competência aberta alcançada pelo corte. Resultados futuros [nao verificado].

### Decisões

1. **Universo completo — L-024 e L-103.** Percorrer todos os dias da vigência pela grade. Segunda-feira sem batidas, falta aprovada: previsto 480, realizado zero declarado, falta 480, HE zero. Folga reconhecida sem batidas: previsto e rubricas zero. `app/ponto/calculador/cadastro.py:27–35,69–89`, `app/docs/LEIS.md:75,131`.

2. **Furo e encerramento — L-039, L-088 e F5-S do aval.** Sem batidas e sem decisão, dia encerrado: falta decidida zero, descoberto 480, furo e dúvida. Antes do encerramento, em curso. Batidas 08:00–12:00 sem retorno: conservar o trabalho conhecido e reservar o desconto. Aplicar a isenção pelo juiz existente. `app/ponto/turnos.py:2208–2225`, `app/ponto/services/dia_decidido.py:277–358`, `app/docs/CORTES.md:4990`.

3. **Falta pelo previsto daquele dia — L-088 e H06.** Dois dias sem batidas, falta aprovada de 720, troca de vínculo de 480 para 240 minutos: falta 480 e 240 respectivamente. Suspensão integral em dia de 480: falta 480. Cadastro de suspensão incompatível com o corte gera causa de cadastro. `app/docs/LEIS.md:122`, `app/docs/PROMPTS.md:1861`, `app/docs/CORTES.md:714`, `app/ponto/catalogo/ausencias.py:89`.

4. **Cobertura vencedora — FALTA-COM-ABONO.** Três dias sem batidas, faltas de 480 cada, abono integral vencedor no segundo: faltas 480/0/480, abono 480 no segundo. Respeitar horizonte, guarda e precedência existentes. `app/docs/CORTES.md:3381–3385`, `app/folha/export.py:135–170`.

5. **Abono integral — L-089.** Atestado aprovado, batidas 08:00–12:00 e 13:00–15:00: realizado 360, abono 120, falta zero. Férias aprovadas sem batidas: abono 480 na composição diária. Atestado sobre folga comprovada: zero. `app/docs/LEIS.md:123`, `app/ponto/services/dia_pago.py:386–421`.

6. **Justificativa — corte JUSTIFICATIVA-COMPLETA-ATE-O-PREVISTO.** Batidas 08:00–10:00, aprovação válida: trabalho 120, complemento 360. Sem aprovação: abono zero e conservar dúvida. Atestado aguardando documento também não abona. `app/docs/CORTES.md:920`, `app/ponto/turnos.py:2733–2742`.

7. **Realizado e trabalho financeiro — L-032.** Batidas 08:00–15:00, pausa livre válida de 60 sem batida, justificativa aprovada: realizado 420, trabalho financeiro 360, abono 120. Se faltar julgamento do trabalho, o complemento fica indeterminado. `app/docs/LEIS.md:82`, `app/ponto/turnos.py:704–718`, `app/ponto/calculador/pausa_janela.py:127–149`.

8. **Pontualidade líquida — CLT art. 58, §1, L-093 e PARCIAL-NAO-E-DIA.** Batidas 08:05, 12:00, 13:00, 16:55: desconto zero. Jornada 08:00–12:00, entrada 08:06 e crédito solto de três minutos: atraso líquido três, falta zero. Transportar a resposta da fatia 5 uma única vez. `app/docs/PROMPTS.md:3636`, `app/ponto/calculador/pontualidade.py:132–152`, `app/docs/CORTES.md:4212`.

9. **Parcial com período — ABONO-MOTOR-TETO.** Batidas 08:30–12:00 e 13:00–16:00, parcial 15:30–17:00: abono 60, atraso 30, antecipada zero. Sem batidas, parcial 11:00–13:00: abono 60, descoberto 420, pontas em dúvida. `app/docs/PROMPTS.md:3031,3086`, `app/docs/LEIS.md:82`.

10. **Crédito e madrugada — L-085 e L-132.** Plantão de 20/12, batidas 19:00, 21:00, 22:00 e saída 01:00; parcial 01:00–03:00 de 21/12: crédito 120 na jornada de 20/12, antecipada 240. Duas jornadas concorrentes sem batidas: conservar os 120 aprovados com destino indeterminado e causa para o DP. Crédito solto pertence ao dia correspondente. `app/docs/PROMPTS.md:3074`, `app/docs/LEIS.md:119,155`, `app/ponto/services/credito_parcial.py:86–96`.

11. **Rubricas conhecidas e dúvida — item (5) do aval.** Jornada com batidas 08:00–12:00 e 13:00–18:00 em feriado: conservar trabalho e demais resultados julgados, com a causa da cota de HE de feriado. Dia vazio integralmente abonado, sem trabalho: abono 480, HE zero. `app/ponto/calculador/noturno.py:63–64,148–159`, `app/docs/CORTES.md:5003`.

12. **Resposta diária e alimentação semanal — Lei 605/49, L-039 e aval F9-8.** Quatro dias normais e quinta-feira sem batidas, falta aprovada: entregar quinta-feira com falta 480 e evento de falta descoberta para a futura conta semanal. Publicar previsto, realizado, trabalho, abono, falta, crédito, pontualidade, descoberto, furo e causas. `app/docs/LEIS.md:89,122`, `app/docs/CORTES.md:4987,4997`.

### Arquivos, escritores e leitores

| Arquivo | Contrato |
|---|---|
| `app/ponto/calculador/lavratura_dia.py` | Novo. Escritor dos resultados em memória e carga administrativa. [nao verificado] |
| `app/ponto/calculador/pontualidade.py:20–40` | Aproveitar a carga existente de ausências, preservando o retorno dos leitores atuais. |
| `app/ponto/calculador/cadastro.py:27–89` | Aproveitar cadastro, células e previsto por dia. |
| `app/ponto/calculador/dia_e_pares.py:73–107` | Alimentar o encerramento com os mesmos blocos julgados e horizonte explícito. |
| `app/ponto/management/commands/diff_calculador.py:69–101` | Único chamador de produto proposto e publicador da resposta. |
| `app/ponto/tests/test_v3_lavratura_dia.py` | Novo, RED dos casos. [nao verificado] |

**Autoridades consumidas por leitura:** aprovação e cobertura em `app/ponto/turnos.py:2733–2742,2946–2958,3035–3053`; falta em `app/folha/export.py:149–213`; justificativa em `app/escala/utils.py:1320–1327`; realizado em `app/ponto/turnos.py:704–769`.

**Cuidado especial:** o rateio existente devolve 360/360 no caso da troca de vínculo. Consumir dele as parcelas descontáveis e a cobertura, usando o previsto diário para o custo da falta pela L-088. `app/folha/export.py:99–128,149–170`, `app/docs/LEIS.md:122`.

A carga atual admite batidas posteriores ao instante da apuração e consulta a última batida sem corte. O construtor deve uniformizar esse horizonte na porta nova, sem segundo pareamento. `app/ponto/calculador/dia_e_pares.py:73–86`, `app/ponto/turnos.py:3161–3167`.

Selos e leitores estruturais: `app/ponto/tests/test_s5b_porta_unica.py:49–87,627–660`, `app/core/tests/test_medida_turno_do_par.py:313–323`, `app/ponto/tests/test_o280_bateria_da_lei.py:6615–6645,6832–6835`.

### RED obrigatório

- B01–B03, B05–B07, B10 e B19: falta, vazio, cobertura, suspensão e pendência com resultados distintos.
- B04, B09 e B20: complementos de 120, 360 e 120.
- B08: folga trocada com previsto zero no cedido e 480 no assumido.
- B11–B14: tolerância, líquido e abono parcial de 60.
- B15–B17: crédito sem batida, pausa dentro do período e madrugada cruzando competência.
- B18: falta de 480/240 e, após abono do segundo dia, 480 restantes.

Gabaritos fundamentados nas decisões 1–12. Na BASE falta a resposta diária composta, conforme `app/ponto/management/commands/diff_calculador.py:86–97`. Execução dos RED [nao verificado].

Provar também repetição, ordem dos dados, zero consultas na composição e consultas em lote para uma e 30 pessoas. `app/ponto/tests/test_o280_bateria_da_lei.py:6615–6645,6832–6835`.

### Seis defeitos para plantar

| Defeito proposto | RED que deve morder |
|---|---|
| Percorrer somente dias pareados | B01 e B03 |
| Transformar dia vazio em falta automática | B02 |
| Abonar ausência pendente ou rejeitada | B05 e B10 |
| Abonar o previsto inteiro sobre trabalho conhecido | B04 e B20 |
| Reaplicar o crédito sobre a pontualidade líquida | B12 e B14 |
| Ratear uniformemente a falta após troca de vínculo | B18 |

Execução dos defeitos [nao verificado]. Fundamentos nas decisões 1–10.

### Tamanho estimado

| Produto | Linhas |
|---|---:|
| Lavratura e carga administrativa | 125 |
| Carga de créditos | 10 |
| Cadastro | 4 |
| Carga de pares e horizonte | 17 |
| Porta DIFF | 18 |
| **Total** | **174/174** |

Testes: 130 de casos, 20 de alimentação e integração, 15 de selos. **165/165**. Estimativas [nao verificado]. [nao verificado]

O teto da 9 segunda parte permanece 75/66. Ambos os tetos, três voltas e a folga de 15% estão no item (5) do aval. `app/docs/CORTES.md:5003`.

### O que sai desta entrega

- HE diária definitiva, folga trabalhada, dobra e suas parcelas noturnas. Causa existente de cota indisponível, inclusive a classificação de dia misto. `app/ponto/calculador/noturno.py:64,148–159`, `app/ponto/calculador/pontualidade.py:124–126`.
- Extra semanal e reflexo. Causa de parcelas definitivas indisponíveis. `app/docs/CORTES.md:4987,5001`.
- Banco de horas. Indeterminado por falta das condições necessárias, conforme o aval. `app/docs/CORTES.md:4998,5003`.
- Correções das fatias anteriores que estavam destinadas à 8. Permanecem na fila. `app/docs/CORTES.md:4989–4993`.

A medida de 174 pessoas e 254 semanas é a referência histórica do aval. A recontagem exigida para a 9 está [nao verificado]. `app/docs/CORTES.md:5002`.

## 5. Lei

As cinco questões do estudo da 10 têm resposta escrita ou tratamento administrativo definido. A dúvida sobre o destino de uma parcial sem jornada identificada pode ser encaminhada ao DP, conservando o crédito. `app/docs/PROMPTS.md:3031,3074,3086,1861`, `app/docs/CORTES.md:920,4216`, `app/docs/LEIS.md:89,122`.

A construção deve seguir RED, defeitos plantados, verificador, suíte, bateria e leitura final, com prova de igualdade do dinheiro pago. `app/docs/CORTES.md:5007–5010`.

PERGUNTAS DE LEI: 0

## 01/01 00:13 · sessao 53e74b43d8f5 · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 9 | proximo: guardar a fatia 8, terceira volta esgotada | onde: app/ponto/calculador/he_diaria.py:133

**1. W-1 — Bloqueio 1**

- Trabalho 490, base 470, ponta 20, previsto 480: pendência 10. Autorizado, HE 10. Com dez declarados e feitos na saída: trabalho 500, decidida 10, pendência 10, autorizada 20. `app/ponto/calculador/he_diaria.py:117–137`.
- Escala 08–13: trabalho 360, previsto 240, devolução autorizada 30, HE 90. Com janela ativa, a guarda corretamente deixa a pendência indeterminada. `app/ponto/calculador/intrajornada.py:25–45`, `app/ponto/calculador/he_diaria.py:133`.
- Partido: 540 × 8/7 − 480 = 137,142857 decididos. Mais 30 minutos noturnos produzem 34,285714 pendentes. Correto. `app/ponto/calculador/he_diaria.py:122–137`.
- Dia comum com pausa gozada de 60 minutos e cadastro de 60 passa pela guarda sem dúvida adicional. `app/ponto/calculador/he_diaria.py:133`.
- **Contraexemplo próprio:** escala 08–14:55, pausa 11–11:55, previsto 360, saída 15:00. Base 360, trabalho 365, devido passa de 55 para 60. A supressão de cinco minutos é tolerada, devolução continua zero. A HE autorizável é zero pela tolerância, mas a guarda produz pendência indeterminada. `app/ponto/calculador/intrajornada.py:45–93`, `app/ponto/calculador/he_diaria.py:132–139`.
- Segundo caso próprio: escala 08–13:30, pausa de 30, saída 15:00, ajuste individual de 30 comprovado. Devido 30 nas duas hipóteses, devolução zero, pendência correta 90. A guarda usa piso bruto de 60 e produz dúvida excedente. `app/ponto/calculador/intrajornada.py:32–44`, `app/ponto/calculador/he_diaria.py:133`.

**2. W-2 — Conforme.** Vão de dez minutos, vão entre jornadas diferentes e duração sem batida deixam a antecipada indeterminada com a causa do almoço. Vão de 45 minutos da mesma jornada dá 285. Identidade ausente pode retirar o número anteriormente calculado pela fatia 5, conforme exigência expressa de W-2. `app/ponto/calculador/pontualidade.py:109–119`.

**3. W-3 — Conforme.** As três guardas preservam atraso, antecipada e total zero, teto e tolerância indeterminados e causa dupla. Sem abono, preservam a dúvida. `app/ponto/calculador/pontualidade.py:95–97,129–144`.

**4. W-4 — Bloqueio 2.** Ambas recusadas dão zero, inclusive com indenizado zero. Recusa e silêncio dão dúvida. `app/ponto/calculador/noturno.py:78–88`.
- Contraexemplo: feriado 5x2, jornada normal 08–17 com pausa integral e recusa, seguida de folga 18–22 autorizada, ambas classificadas corretamente, indenizado zero. A volta 2 entregaria 240 de HE100 na segunda jornada. A guarda `any` da volta 3 apaga esse número decidido. W-4 autorizou a dúvida para recusa com silêncio. `app/ponto/calculador/noturno.py:82–94`, `app/ponto/calculador/he_diaria.py:88–104`.

**5. W-6 — Conforme nos casos conferidos.** Base 240/real 390 dá dúvida, 375/390 dá 60, e 300/390 com cadastro e ajuste de 30 dá 30. Sem comprovação do ajuste, dúvida fundamentada. `app/ponto/calculador/intrajornada.py:25–44`.
- Pode haver piso potencial com trabalho publicado zero, quando toda a entrada foi excluída. A comparação com a base zero preserva a dúvida na consulta falhada. `app/ponto/calculador/pausa_janela.py:119–130`, `app/ponto/calculador/intrajornada.py:29–44`.
- B04 conserva a cota declarada de 60, inclusive quando a devolução está indeterminada. `app/ponto/calculador/he_diaria.py:126–152`, `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:30–36`.

**6. W-0 — Conforme.** Restaurada a dúvida integral, com `valoração da volta da pausa indeterminada`. `app/ponto/calculador/noturno.py:66–71`.

**7. Ordem.** Somas e uniões independem da ordem anterior. `rs[0].extras` recebe cadastro comum ao dia. Ordenação cronológica favorece a verificação dos descansos. Empates entre blocos distintos com a mesma entrada [nao verificado]. `app/ponto/calculador/pausa_janela.py:75–77,130–131`, `app/ponto/calculador/pontualidade.py:93–113`.

**8. Herança — Bloqueio 3.** A retirada do retorno antecipado do abono integral altera respostas da fatia 5 fora das três guardas de W-3.
- Folga trabalhada com abono integral passa da causa `ausência integral` para `folga sem previsto`. Na escala por duração do B14, acrescentar abono integral muda o teto anterior de 89 para 29, pela dedução dos 60 minutos cadastrados. `app/ponto/calculador/pontualidade.py:135–136,156–168`, `app/ponto/tests/test_o280_bateria_da_lei.py:6914–6920`.
- Equivalência integral das demais respostas das fatias 5–7 [nao verificado].

**9. Testes.** As quatro curas passaram e os 26 defeitos plantados foram mordidos, conforme placar fornecido. `x_7_placar.txt:1–30`. As asserções principais têm gabaritos literais. A injeção de indenizado zero verifica a guarda, mas deixa descoberta a combinação recusa/autorização. `app/ponto/tests/test_v3_he_diaria_dos_julgados.py:143–152`. RED integral na BASE [nao verificado].

**10. Teto e proibidos.** Produto 152+14+41+8+39+1 = **255/255**. Testes 161+1+22+7+27 = **218/218**, contados pelo x_1 fornecido. `x_3_construtor.md:3`. Hash e numstat independentes [nao verificado]. [nao verificado]
- Pelo patch fornecido, v2, fechamento, espelho e folha intocados. Nenhum campo, tela, migration, fatia 9+, lei numerada nova, exceção pessoal, nome ou CPF acrescentados. Porta nova restrita ao DIFF e ao noturno. `app/ponto/management/commands/diff_calculador.py:90–97`, `app/ponto/tests/test_s5b_porta_unica.py:66–98`.
- Sem novos `noqa` ou `type: ignore` no patch. Retirada dos testes de V-4(b) expressamente autorizada por W-0. Igualdade do dinheiro pago e da competência gravada [nao verificado]. [nao verificado]

**Fila preservada e ampliada**

- n03, primeira chamada da janela. `app/ponto/calculador/noturno.py:32`.
- Folga incerta, intermitente e folga-feriado. `app/ponto/calculador/he_diaria.py:79–104`.
- Cadastro do degrau e folga-feriado 12x36. `app/docs/BACKLOG.md:1056,3468`.
- Compensação e HE semanal. `app/ponto/calculador/he_diaria.py:127`.
- Abono sobre parte fechada de jornada aberta. `app/docs/BACKLOG.md:1787`.
- Composição da competência e trabalho órfão. `app/ponto/services/fechamento.py:1022`.
- F7-O, entrada 04:55 e prorrogação. `app/ponto/calculador/noturno.py:23`.
- Volta da pausa indeterminada, redução W-0. `app/ponto/calculador/noturno.py:67–71`.
- Pendência realmente indeterminável por devolução ou medida legal da ponta. `app/ponto/calculador/he_diaria.py:131–139`.

## 01/01 00:13 · sessao 1bedb2486bff · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: corrigir e voltar à prova | onde: app/templates/chamados/painel_gestao.html:332

**O que segura**

1. **Equipe mente ao trocar supervisor.** A troca HTMX não calcula Equipe nem atualiza seus seis números. A lista de A pode coexistir com o placar gravado de Todos até o próximo polling. `app/chamados/services/painel.py:257` `app/templates/chamados/painel_gestao.html:316,332`
2. **Cobrar TODOS pode atingir outro recorte.** A lista ainda mostra A, mas, durante uma troca pendente ou malsucedida para B, a cobrança lê o seletor B diretamente. A prévia e o envio podem alcançar B. `app/templates/chamados/painel_gestao.html:62,67,81`
3. **Ficha completa perde o supervisor.** Depois de escolher A por HTMX, o atalho usa o endereço antigo como origem. O Voltar da ficha pode devolver Todos. `app/templates/chamados/painel_gestao.html:369,444` `app/chamados/views.py:818`
4. **Subida quebra Resolver.** Código Python antigo com template novo não cria `f-supervisor`. `abrirResolver` tenta acessar `campo.value` de um elemento inexistente e interrompe a navegação. `app/templates/core/_filtro_campos.html:33` `app/templates/chamados/painel_gestao.html:590`

**Conferência do aval e do Pronto**

- Campo, posição, ordem de Tab, nomes, opção Todos e Sem supervisor entregues no código. `app/templates/core/_filtro_campos.html:32` `app/chamados/views.py:877`
- Origem A 6/9, B 3/4, Sem 5/7 e Todos 14/20 coberta no servidor e no navegador nas duas larguras. `app/chamados/tests/test_central_supervisor.py:33,75`
- Combinação com empresa, praça, urgência e busca confere os chamados e a soma das pílulas. `app/chamados/tests/test_central_supervisor.py:46`
- Cobrança de A e valor torto confere destinatários efetivos. Arquivamento de A confere os nove chamados e os seis colaboradores. `app/chamados/tests/test_e5b_cobrar_massa.py:108` `app/chamados/tests/test_central_supervisor.py:65`
- Resolver escreve B na origem e abre o destino sem supervisor. A volta real pelo navegador está [nao verificado]. `app/chamados/tests/test_smoke_central_abre_resolver.py:71,77`
- Aviso ao Ronald na subida ainda [nao verificado].

**Uma conta só e valores difíceis**

- Dono efetivo vem da autoridade existente. Posto ativo, vínculo ativo, supervisor não desligado e desempate pelo maior PK. `app/colaboradores/services/estrutura.py:242,256`
- Sem supervisor inclui pessoa sem posto, posto solto e posto inativo. Supervisor desligado perde a titularidade, prevalecendo outro vínculo elegível se houver. Valor torto ou supervisor sem postos produz conjunto vazio. `app/colaboradores/services/estrutura.py:251,270`
- Lista, pílulas, Mensagens, Equipe e placar consultam o mesmo recorte no servidor. Equipe conta ações realizadas e Mensagens conta pessoas. `app/chamados/services/painel.py:208,245,293,307`
- Paginação nos dois modos, troca de modo, etiqueta, memória de Mensagens e contador do fio transportam supervisor. `app/templates/chamados/partials/_lista_resumo.html:12` `app/templates/chamados/partials/_paginacao_chamados.html:6` `app/templates/chamados/painel_gestao.html:202,205,348,364`
- Formulários de volta mesclam o recorte efetivo. O `sessionStorage` desse mecanismo guarda posição de rolagem. `app/templates/core/_posicao_volta.html:13,66`
- Cobrança assinada conserva filtros, chamados e destinatários. Se o posto mudar de dono entre prévia e envio, o envio refaz o recorte e intersecta os confirmados. Não incorpora recém-chegados à prévia. `app/chamados/views_cobrar.py:168,175,179,222,237`
- Arquivar em lote respeita o supervisor recebido. Não encontrei acionador correspondente na Central [nao verificado].

**Consultas, outras telas e teto**

- Custo adicional previsto na página inteira de quatro consultas para as opções e mais uma para A ou `sem`. O lavrado pode alterar a diferença total. Sem crescimento de consultas por posto ou supervisor no código. `app/core/views_supervisao_campo.py:24,56` `app/colaboradores/services/estrutura.py:267,471`
- Outras telas preservam o ramo anterior do template quando a opção está desligada. Existe prova por hash de dez consumidores. `app/templates/core/_filtro_campos.html:31` `app/chamados/tests/test_central_filtro.py:38`
- Pelo patch fornecido, teto de 70 linhas de produto e 130 de teste mais uma da exceção S-10. Nenhuma alteração proibida identificada. `x_1_peca.patch:1` [nao verificado]
- A página inteiramente antiga já aberta conserva seus quatro campos. O comportamento durante a subida real está [nao verificado].

**Fila**

1. ETag muda quando A perde ou ganha postos. Se mudar apenas o posto da ficha de uma pessoa, pode devolver 304 dentro do mesmo intervalo de 120 segundos. S-3 cobre a primeira situação. `app/chamados/views.py:998` `app/chamados/services/painel.py:65,91`
2. A gaveta Arquivados continua sendo uma busca avulsa global, inclusive quando sua pílula está recortada. Confirmar esse alcance com o aval. `app/templates/chamados/painel_gestao.html:357` `app/chamados/views_arquivar.py:174`
3. A prova de mouse abre o seletor por clique e escolhe a opção por teclas. Falta seleção exclusivamente por mouse. `app/chamados/tests/test_central_supervisor.py:80`
4. Falta prova real de Voltar da Resolver e endereço colado novamente no navegador. `app/chamados/tests/test_smoke_central_abre_resolver.py:77`
5. A prova de consultas acrescenta vínculos para o mesmo supervisor, sem aumentar a quantidade de supervisores distintos. `app/chamados/tests/test_central_supervisor.py:68,73`
6. A prova 2 registra a cura verde e os mutantes esperados vermelhos. Restam três falhas de `cura_nav2` da prova 1 sem causa demonstrada e a identificação da execução específica do contrato universal. `x_6_placar.txt:8,33` [nao verificado] [nao verificado]

S-10 mantém as cinco afirmações e detecta ambos os botões plantados. S-11 fixa o carimbo posterior à leitura inicial. `app/chamados/tests/test_contract_filtros_painel.py:29,71` `app/chamados/tests/test_central_filtro.py:100`

## 01/01 00:13 · sessao 2a1f1b0676b1 · SMOKE-SUPERVISAO-CAMPO-FOCO · verificador · origem=Code

RESUMO: verde | fila 3 | proximo: leitura final | onde: app/core/tests/test_smoke_supervisao_campo.py:53

1. **Espera o estado certo.** O contador permanece ativo até o término de `text()` e a próxima tarefa do navegador. A conferência exige contador zerado, tela liberada e aviso esperado. (`app/core/tests/test_smoke_supervisao_campo.py:53-59,103`)
   - Se o foco continuar errado, a comparação estrita lança erro. Se a leitura nunca terminar, a espera expira. (`app/core/tests/test_smoke_supervisao_campo.py:84-89,308`)
   - O placar fornecido registra 31 testes verdes, quatro navegações verdes e duas falhas no mutante sem cura. (`x_3_placar.txt:1-7`, anexo fornecido) [nao verificado]

2. **A demora da internet, por si só, não produz essa perda de foco.** A tela aguarda o HTML, guarda o foco atual, substitui o conteúdo e devolve o foco ao quadro caso o controle tenha desaparecido. (`app/templates/core/partials/_supervisores_script.html:254-259,278-289,321-326`)

3. **Fila de verificação**

   - `test_o_caso_de_origem_inteiro_nas_duas_larguras_e_cascas` — mesma espera compartilhada antes da conferência do foco. Reprodução isolada [nao verificado]. (`app/core/tests/test_smoke_supervisao_campo.py:206,742`)
   - `test_escape_antes_da_resposta_de_dar_devolve_foco` — mesma espera compartilhada antes da conferência do foco. Reprodução isolada [nao verificado]. (`app/core/tests/test_smoke_supervisao_campo.py:1088-1093`)
   - Conclusão das 12 rodadas previstas [nao verificado]. (`x_2_construtor.md:1`, anexo fornecido)

## 01/01 00:11 · sessao 78fe69bde776 · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: cabe | proximo: recompor P3, atualizar declarações e rodar RED | onde: app/docs/CORTES.md:4701

**Saldo das 17 ligações:** sete têm caminho demonstrado, oito conservam corte e duas ficaram inconclusivas. Ocorrência efetiva em produção [nao verificado]. A estimativa de tamanho cabe no teto, conforme item 6.

## 1. As quatro que seguraram

**1. `tarefa_do_dia → aplicar_tolerancia` — SIM. Declarada.**

- Porta: `app/config/urls.py:28` → `app/colaboradores/urls.py:34` → `app/colaboradores/views.py:2264` → `app/colaboradores/services/calendario.py:1085,275` → `app/chamados/services/tarefa_do_dia.py:1328,787`.
- Dia anterior sem rota → calendário → resumo de abertos → motor comercial → tolerância. `app/colaboradores/services/calendario.py:369,833`, `app/ponto/services/espelho.py:399,1257`, `app/core/regua_cct.py:517`, `app/ponto/services/fechamento.py:419`, `app/ponto/motor_calculo_v2.py:3793,2914,2642`.
- O corte continua depois da apuração, em `resumo_abertos_do_periodo`. `app/ponto/services/espelho.py:393,407`.

**2. `reconciliar_por_ausencia → motivo_do_veto` — SIM. Declarada.**

- Sinal da ausência, depois do commit → reconciliação por ausência aprovada → callback → gravação do estado → sinal síncrono do chamado → cartório → impressão do veto. `app/ponto/signals.py:305,318`, `app/chamados/services/silencio_ausencia.py:105,131`, `app/chamados/services/fecho_runtime.py:158`, `app/chamados/models.py:708,338`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2510,1130,1657,1580`.

**3. `reconciliar_por_ausencia → fio_vivo` — SIM. Declarada.**

- Mesmo caminho da anterior. Havendo outro chamado vivo no dia, o cartório consulta o fio. `app/ponto/services/cartorio.py:1645,1648`, `app/chamados/juizes.py:1734`.
- Nas duas ligações, `_pular_lavra_em_competencia_fechada` protege agora a lavra fora do vínculo. O caminho dentro do vínculo permanece. `app/ponto/services/cartorio.py:1313-1329`. Data exata dessa alteração [nao verificado].

**4. `ChamadoColaborador.abrir → competencia_entregue` — SIM. Declarada.**

- Sinal da batida → reconciliador → reatar pergunta órfã → reemissão C2 → reabertura → save → sinal do chamado → cartório → guarda da entrega. `app/ponto/signals.py:245,254`, `app/chamados/reconciliador.py:1877,1996,2091,1209`, `app/chamados/models.py:1022,1122,1552,338`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2510,1130,1674,1426`, `app/chamados/services/vigia_fio.py:861`, `app/folha/export.py:731`.
- Ata anterior sem marca e ponta sem par recém-detectada permitem `exigir_trava=False`. A proteção da ordem inversa conserva esse caminho. `app/ponto/services/cartorio.py:1066,1679,2455-2473`.

## 2. As outras treze

| Ligação | Caminho | Corte ou prova na main | Lista |
|---|---|---|---|
| Órfã → `periodos_do_dia` | Não | `fortes=True`. `app/escala/services/regeneracao.py:138,151`, `app/chamados/juizes.py:133` | Limite |
| Órfã → `vinculo_do_dia` | Não | Mesmo retorno. `app/chamados/juizes.py:133` | Limite |
| Órfã → `turno_cruza_meia_noite` | Não | Mesmo retorno. `app/chamados/juizes.py:133` | Limite |
| Tarefa → `decidir_tipo_estrito` | Não | Simulação desligada. `app/colaboradores/services/calendario.py:369,404,1085` | Limite |
| Tarefa → `competencia_fechada` | Não | `conferir_f6=False`. `app/chamados/services/tarefa_do_dia.py:635`, `app/ponto/services/fechamento.py:2049,2097` | Limite |
| Tarefa → `eventos_do_fechamento` | Não | `somente_abertos=True` pula `_ler_folha`. `app/ponto/services/espelho.py:407`, `app/relatorios/cartao_pela_celula.py:363-367` | Limite |
| Tarefa → `dia_encerrado` | Não | Mesmo corte da leitura mensal. `app/relatorios/cartao_pela_celula.py:363`, `app/ponto/services/fechamento.py:494-506` | Limite |
| Reconciliar → `dia_da_pergunta_trancado` | **Sim** | Sinal S143 → S128. `app/chamados/signals.py:99,127`, `app/chamados/services/disputa_emissao.py:2323,2352` | Declarada |
| CSF → `dia_da_pergunta_trancado` | Não | `ignorar_tranca=True`. `app/ponto/supra_juiz.py:759`, `app/chamados/models.py:2150` | Limite |
| Abrir → `dia_da_pergunta_trancado` | **Sim** | Sinal → cartório → E2. `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:2254-2258`, `app/chamados/reconciliador.py:855` | Declarada |
| Abrir → `pode_agir_chamado` | Não deu para dizer lendo | Reabertura automática sem autor ou motivo. `app/chamados/models.py:1122,1483`, `app/chamados/services/trilha_reabertura.py:35` | Limite provisório |
| Abrir → `periodo_trancado` | **Sim** | E2 abre consulta com perguntas frescas. `app/chamados/reconciliador.py:748`, `app/chamados/juizes.py:1355,1228` | Declarada |
| Reconciliar → `pode_agir_chamado` | Não deu para dizer lendo | Callback retorna antes da transição humana. `app/chamados/services/fecho_runtime.py:158-173` | Limite provisório |

**Três ligações adicionais saem do limite por caminhos que a leitura de 24/12 deixou passar.**

- S143 recebe o fecho por ausência com pergunta validada ainda sem materialização. Ela passa pelo filtro do S128, C6 responde falso e a tranca é consultada diretamente. `app/chamados/models.py:2149`, `app/chamados/services/disputa_emissao.py:2224,2348,2352`.
- Uma reabertura pode acordar o cartório enquanto outra cobrança do mesmo dia foi absolvida. O E2 consulta perguntas do colaborador inteiro e alcança tanto a tranca da pergunta quanto a do período. `app/ponto/services/cartorio.py:1854,1862,2254`, `app/chamados/reconciliador.py:748,804,855`.

## 3. Volta do patch

Cinco arquivos conservam exatamente o hash da base do anexo. O registro mudou. A aplicação integral do patch [nao verificado].

| Arquivo | Situação e resolução |
|---|---|
| `app/core/juizes.py:1524` | Hash diferente. Contexto final preservado, quatro linhas adiante. Reaproveitar a inserção sobre o registro atual. |
| `app/core/management/commands/gerar_diagrama.py:435` | Hash igual. Reaproveitar. |
| `app/core/mapa/contrato.py:157` | Hash igual. Reaproveitar leitura do valor de `JUIZES`. |
| `app/core/tests/test_piramide_dos_juizes.py` | Arquivo novo do anexo, ausente na cópia. |
| `app/core/tests/test_selo_mapa_contrato.py:34` | Hash igual. Reaproveitar. |
| `bin/tests/test_juiz_novo_tem_corte.sh:28` | Hash igual. Reaproveitar a leitura corrigida e a base somente conferida. |
| `bin/tests/juizes_antes_da_trava.txt:38` | Hash igual. Entram as duas autoridades históricas do motor. |

O conflito previsto é de conteúdo. O registro ganhou quatro perguntas e baixou dois pendentes. O teste guardado ainda exige ligações reais no limite. Atualizar essas expectativas e as coordenadas das provas. `app/core/juizes.py:217,769,772,825,833,1350`, `app/docs/CORTES.md:4702`.

## 4. Ligações novas, por família

| Família e dona | Achado | Destino |
|---|---|---|
| Turno, O280 | Novo `vao_da_jornada`. `app/core/juizes.py:217`, `app/ponto/turnos.py:393` | Camada 1 |
| Tela, FOLGA-NO-RESOLVER-DIA | Novo `abono_oferecido_no_dia`. `app/core/juizes.py:769`, `app/colaboradores/services/calendario.py:115` | Camada 2 |
| Tela, UNIFORMES | Novo `dias_uteis_decorridos`. `app/core/juizes.py:772`, `app/colaboradores/services/uniformes.py:215` | Camada 1 |
| Escala, ESCALA-BOTAO-ADMIN | Novo `escala_descreve_a_pessoa`. `app/core/juizes.py:1350`, `app/escala/services/escala_descreve.py:19` | Camada 2 |

- **Motor O280:** o V3 consome vínculo, marcos, períodos e pausa pelas autoridades existentes. Leituras certas de consumidor. `app/ponto/calculador/dia_e_pares.py:31,38,100`, `app/ponto/calculador/cadastro.py:40,68`, `app/ponto/calculador/pausa_janela.py:39,56`.
- **Limites novos do motor:** `turnos_do_colab`, `turno_aberto_de` e `classificar_export` alcançam estaticamente `vao_da_jornada`. O argumento `jornada_v3=False` corta esses percursos. Dona O280, limite ESMERIL-V2. `app/ponto/turnos.py:1193,1341,1582,2092,2444`, `app/folha/export.py:587,995`.
- **Resolver:** abono → janela, vínculo, K9, K4 e F6. Certas, declarar. `app/colaboradores/services/calendario.py:128,134,142`, `app/ponto/services/fechamento.py:2076,2083,2110`. Tarefa → abono fica no limite pelos parâmetros padrão. `app/colaboradores/services/calendario.py:404,1052,1075`.
- **Folha, AUSENCIA-UMA-VIGENTE:** `classificar_export` → janela e cobertura de ausência. `status_do_dia_lavrado` → janela. Certas, declarar. `app/folha/export.py:1179,1258,139,168`, `app/ponto/turnos.py:2963`, `app/ponto/status_dia.py:328`.
- **Escala:** `escala_descreve_a_pessoa` → vínculo. Certa, declarar. `app/escala/services/escala_descreve.py:38`, `app/core/feriados.py:159`.
- **Central:** novos consumidores de pergunta respondida, entrega e mensagem não lida. `app/chamados/services/resolver_lavrado.py:110`, `app/chamados/views_resolver.py:251`, `app/chamados/services/fio.py:677`.
- **Folha gestão:** consumidores de prontidão, tranca e classificação. `app/folha/services/gestao_fechamento.py:114,125,144`.
- **Contas, ESCOPO-POR-BASE:** novos leitores de desligamento e permissões. `app/core/views_contas_setores.py:193,269`, `app/colaboradores/services/estrutura.py:252,354`.

Os três últimos são consumidores. A guarda de composições trabalha entre autoridades. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:21,27-35`.

Nenhuma nova ligação proibida foi demonstrada nesses casos. Saldo completo de dívidas, ciclos e incertezas da primeira rodada [nao verificado].

## 5. Tempo

- O custo maior é ler e analisar a árvore, resolver os imports e percorrer auxiliares até cada autoridade. A base já permite indexação por arquivo. `app/core/management/commands/gerar_diagrama.py:435,520,610,723`.
- No guardado, o selo de recálculo analisa novamente os Python e a enumeração de ciclos percorre caminhos repetidos. Reutilizar fontes, AST, índice e grafo entre os quatro selos. Referência de encaixe `app/core/management/commands/gerar_diagrama.py:579`.
- Medir o recorte isolado nas duas máquinas. O teto é 60 segundos em cada uma. `app/docs/CORTES.md:4705`. Tempo efetivo na pista e VM [nao verificado].

## 6. Tamanho e ordem

Estimativa além do guardado, sem contar declarações [nao verificado].

| Trabalho | Guarda | Testes | [nao verificado]
|---|---:|---:|
| Dívidas nominais, catraca e mensagem de erro | 21 | 28 |
| Reclassificação das ligações e expectativas | 0 | 26 |
| Reutilização das leituras e procura de ciclos | 27 | 22 |
| Conferência das novas perguntas e regressões | 0 | 24 |
| **Total estimado** | **48/60** | **100/120** |

Ordem: reaplicar, reconciliar as sete ligações e os limites, classificar o registro atual, apurar o saldo estático, inscrever dívidas com dona, RED, defeitos plantados, medir os 60 segundos, verificador, suíte, bateria e leitura final. `app/docs/CORTES.md:4701-4714`.

A vez obedece às esperas registradas, incluindo as posteriores da gaveta e dos colaboradores. `app/docs/CORTES.md:4829,4860,5038`.

PERGUNTAS DE LEI: 0

## 01/01 00:10 · sessao 1012fc37a629 · PILULA-UMA-MEDIDA · verificador · origem=Code

RESUMO: verde | fila 6 | proximo: suite do comboio | onde: app/templates/colaboradores/lista.html:18

**1. Bloqueio anterior curado a 480, 600 e 768px.** A mesma regra atende às três larguras. `app/templates/colaboradores/lista.html:18-23`.

Sejam Tₙ a largura do texto normal de n pixels e Eₙ o espaço em branco entre texto e marca.

| Marca | Antes da peça | Agora |
|---|---|---|
| senha | T₉ + 8 + 4 + E₁₁ | T₉ + 8 + 4 + E₁₁ |
| rev | T₉ + 8 + 2 + E₁₂ | T₉ + 8 + 2 + E₁₁ |
| A definir | T₁₁ + 12 | T₁₁ + 12 |

Fonte da conta: anexo x_2, `app/templates/colaboradores/partials/_lista_tabela.html:19-34`, `app/templates/colaboradores/lista.html:19-22`, `app/static/css/hasner-ponto.css:434-456`.
A borda soma zero, o nome começa a 6px e o espaço entre nome e marca não cresce. As larguras absolutas e a visibilidade integral de todas as marcas [nao verificado]. `app/colaboradores/tests/test_lista_no_modelo.py:33-35`.

**2. Escopo.** Somente nome e posto dentro de `#col-tabela`. Situação, Férias, gaveta e outras telas ficam fora dos seletores. `app/templates/colaboradores/lista.html:18-23,70`, `app/templates/colaboradores/partials/_lista_tabela.html:37-44`, `app/templates/core/_drawer_generico.html:4`.
Chrome desde 104 e Safari desde 16.4 aceitam essa sintaxe [nao verificado]. Navegador antigo sem esse suporte ignora o bloco estreito e volta às marcas maiores da volta 1. `app/static/css/hasner-ponto.css:498-506`.

**3. A partir de 769px, igual à volta 1.** Flex, intervalo de 4px e proteção das marcas preservados. `app/templates/colaboradores/lista.html:24-28`.

**4. Nenhuma regressão nova identificada.** O anexo x_5 registra cinco execuções verdes e onze mutantes derrubados. A nova prova cobre as três larguras nas duas cascas. `app/colaboradores/tests/test_lista_no_modelo.py:31-35,76-83`.
Consultas antes/depois iguais: 14/14 na lista e página 2, 13/13 em Postos. Fotos conferidas pela sessão. `x_8_medidas.txt:1-2` (anexo fornecido).

**5. Teto respeitado.** Produto 42/50. Teste 90/90 (87 + 2 + 1), contando as adições do x_2. `app/templates/colaboradores/lista.html:18`, `app/colaboradores/tests/test_lista_no_modelo.py:87`, `app/core/tests/test_modelo_da_casa.py:22,37`, `app/core/tests/test_smoke_drawer_resposta_atrasada.py:167`.

**Fila de teste:** permanecem os seis pontos anteriores, inclusive a cobrança automatizada da igualdade de consultas, agora medida pela sessão. `x_3_leitura_anterior.md` (anexo), `app/core/tests/test_selo_performance.py:157`.
RED cronologicamente anterior à cura [nao verificado].

## 01/01 00:09 · sessao 67d66f0dd92d · - · - · origem=Ronald (tmux)

**Novas perguntas.** Quatro inclusões no registro comparado ao anexo de 24/12:

- `vao_da_jornada`, camada 1, O280. `app/core/juizes.py:217`, `app/ponto/turnos.py:393`, `app/docs/CORTES.md:3928`.
- `abono_oferecido_no_dia`, camada 2, FOLGA-NO-RESOLVER-DIA. `app/core/juizes.py:769`, `app/colaboradores/services/calendario.py:115`, `app/docs/CORTES.md:3424`.
- `dias_uteis_decorridos`, camada 1, UNIFORMES. `app/core/juizes.py:772`, `app/colaboradores/services/uniformes.py:215`, `app/docs/CORTES.md:3864`.
- `escala_descreve_a_pessoa`, camada 2, ESCALA-BOTAO-ADMIN. `app/core/juizes.py:1350`, `app/escala/services/escala_descreve.py:19`, `app/docs/CORTES.md:3730`.

Não identifiquei pergunta antiga retirada. Trocas de referência antigas [nao verificado].

**Composições novas certas**

- Abono → `janela_atual`, `vinculo_do_dia`, K9, K4 e F6. `app/colaboradores/services/calendario.py:128`, `:134`, `:142`, `app/folha/export.py:139`, `app/ponto/services/veredito_celula.py:45`, `app/ponto/services/fechamento.py:2079`, `:2086`, `:2112`. TT11 também entrega sua resposta ao abono pelo dicionário (`calendario.py:131`, `:1067`), leitura que o detector AST guardado pode omitir.
- Folha: `classificar_export` → `janela_atual` e `cobertura_ausencia_periodo`. `app/folha/export.py:1179`, `:1258`, `:245`, `:241`, `:162`, `:139`, `:168`, `app/ponto/turnos.py:2963`. Dona AUSENCIA-UMA-VIGENTE, `app/docs/CORTES.md:3377-3385`.
- `status_do_dia_lavrado` → `janela_atual`, mesma dona. `app/ponto/status_dia.py:221`, `:328`, `app/folha/export.py:144-146`, `:139`.
- `escala_descreve_a_pessoa` → `vinculo_do_dia`, `app/escala/services/escala_descreve.py:38`, `app/core/feriados.py:159`. Lê também turnos da carga em `escala_descreve.py:40`; resolução estática [nao verificado].

**Limites novos**

- `turnos_do_colab`, `turno_aberto_de`, `classificar_export` → `vao_da_jornada`. Os auxiliares alcançam o pareador (`app/ponto/turnos.py:2009`, `:3367`, `:2092`, `:2485`, `:2444`, `app/folha/export.py:995`, `:587`, `app/ponto/turnos.py:3194`), mas `jornada_v3=False` corta a leitura (`turnos.py:1193`, `:1320`, `:1568`). Ativação exclusiva pelo motor novo `app/ponto/calculador/dia_e_pares.py:38`. Dívida de duplicação tem dona O280, fatia 13 (`app/docs/CORTES.md:3928`). Limite do leitor, ESMERIL-V2.
- `tarefa_do_dia` → `abono_oferecido_no_dia`. `app/chamados/services/tarefa_do_dia.py:795` alcança `app/colaboradores/services/calendario.py:369`, mas os parâmetros padrão `:404-405` conservam `com_abono=False` em `:1052`, impedindo `:1075-1077`.

**Novos consumidores**

- Motor O280: vínculo e marcos (`app/ponto/calculador/dia_e_pares.py:31-38`, `:100`, `cadastro.py:40`, `:68`), períodos e pausa (`pausa_janela.py:39`, `:56`), leituras autorizadas em `app/docs/CORTES.md:3928-3932`.
- Central: `pergunta_respondida` (`app/chamados/services/resolver_lavrado.py:110`), `competencia_entregue` (`app/chamados/views_resolver.py:251`), `mensagem_nao_lida` (`app/chamados/services/fio.py:677`). Baixas de passivo registradas em `app/core/juizes.py:825-826`, `:833-835`.
- Folha-GESTAO-ETAPA-4 lê `prontidao`, `periodo_trancado`, `classificar_export` em `app/folha/services/gestao_fechamento.py:114`, `:125`, `:144`. Dona em `app/docs/CORTES.md:3826`.
- Contas, ESCOPO-POR-BASE: lê `esta_desligado` em `app/core/views_contas_setores.py:269` e `app/colaboradores/services/estrutura.py:252`, `:354`. Direitos por `tem_acao`, `views_contas_setores.py:193`, `app/colaboradores/mixins.py:348`. C4 segue por competências do usuário e setor ativo (`app/chamados/utils.py:63-80`, `mixins.py:115-139`). Nenhuma composição nova de C4 demonstrada.

A guarda de composições opera entre autoridades, portanto consumidores novos isolados não geram arestas entre juízes (`app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:21`, `:27-35`, `:68`). Saldo completo e incertezas novas [nao verificado].

## 01/01 00:08 · sessao 43e126aeaa41 · - · - · origem=Ronald (tmux)

| Ligação | Caminho | Lista | Prova |
|---|---|---|---|
| Órfã → períodos | Não | Limite | `app/escala/services/regeneracao.py:138,151`; `app/chamados/juizes.py:133` |
| Órfã → vínculo | Não | Limite | Mesmo corte `fortes=True`, `app/chamados/juizes.py:133` |
| Órfã → virada | Não | Limite | Mesmo corte `fortes=True`, `app/chamados/juizes.py:133` |
| Tarefa → decidir tipo | Não | Limite | `app/colaboradores/services/calendario.py:369,404,1085`; `app/ponto/services/veredito_celula.py:434` |
| Tarefa → F6 | Não | Limite | `app/chamados/services/tarefa_do_dia.py:635`; `app/colaboradores/services/calendario.py:993,1052,1075`; `app/ponto/services/fechamento.py:2049,2097` |
| Tarefa → eventos | Não | Limite | `app/ponto/services/espelho.py:407`; `app/relatorios/cartao_pela_celula.py:363–367` |
| Tarefa → dia encerrado | Não | Limite | Mesmo corte da leitura mensal. `app/relatorios/cartao_pela_celula.py:363–367`; `app/ponto/services/fechamento.py:494–506` |
| Reconciliar → tranca da pergunta | **Sim** | Declarada | Signal S143 em `app/chamados/signals.py:99–127`; `app/chamados/services/disputa_emissao.py:2323,2352` |
| CSF → tranca da pergunta | Não | Limite | `app/ponto/supra_juiz.py:714,759`; `app/chamados/models.py:2150` |
| Abrir → tranca da pergunta | **Sim** | Declarada | `app/chamados/models.py:1552,338`; `app/chamados/signals.py:233`; `app/ponto/services/cartorio.py:2254–2258`; `app/chamados/reconciliador.py:748,855` |
| Abrir → período trancado | **Sim** | Declarada | Mesmo sinal e E2; `app/chamados/reconciliador.py:748`; `app/chamados/juizes.py:1355–1356,1228` |
| Abrir → permissão | Não deu para dizer lendo | Limite provisório | `app/chamados/models.py:1122,1483`; `app/chamados/services/trilha_reabertura.py:35–38` |
| Reconciliar → permissão | Não deu para dizer lendo | Limite provisório | `app/chamados/services/silencio_ausencia.py:105`; `app/chamados/services/fecho_runtime.py:158–173`; `app/chamados/services/disputa_emissao.py:2175,2385` |

Ocorrência dos caminhos em produção [nao verificado].

## 01/01 00:08 · sessao 97cd6cde7541 · - · - · origem=Ronald (tmux)

**As quatro ligações continuam alcançáveis.**

- `tarefa_do_dia → aplicar_tolerancia`: calendário do colaborador (`app/colaboradores/urls.py:34`, `app/colaboradores/views.py:2264`) → `_ligar_resolver_f1a` (`app/colaboradores/services/calendario.py:1085`, `:275`) → tarefa sem rota (`app/chamados/services/tarefa_do_dia.py:1328`, `:787`) → calendário de competência anterior (`app/colaboradores/services/calendario.py:369`, `:833`) → apuração antes de `somente_abertos` (`app/ponto/services/espelho.py:399`, `:407`, `:1257`) → motor antigo (`app/core/regua_cct.py:517`, `app/ponto/services/fechamento.py:419`) → motor comercial (`app/ponto/motor_calculo_v2.py:3793`, `:2914`, `:3784`, `:2642`). Também alcançável pelo corpo do juiz no cron da Folha que lavra a competência anterior (`app/config/crons.py:1801`, `app/folha/management/commands/lavrar_retrato_folha.py:172`, `app/folha/retrato_folha.py:1473`, `:1645`, `app/folha/fora_da_folha.py:263`, `:76`). A otimização da competência corrente permanece (`app/colaboradores/services/calendario.py:349-359`).
- `reconciliar_por_ausencia → motivo_do_veto` e `→ fio_vivo`: sinal de ausência, depois do commit (`app/ponto/signals.py:305-318`) → reconciliação de chamado vivo, ausência aprovada, premissa morta e sem conversa pendente (`app/chamados/services/silencio_ausencia.py:95-106`, `:125-131`) → callback (`app/chamados/services/fecho_runtime.py:158-173`) → reconciliar e salvar (`app/chamados/models.py:704-710`, `:338`) → sinal síncrono do chamado (`app/chamados/signals.py:205-238`) → cartório (`app/ponto/services/cartorio.py:2510`, `:1130`) → `fio_vivo` quando resta chamado vivo (`:1648`), e veto da impressão (`:1657`, `:1580`). A proteção O66 do cartório só corta a lavra fora do vínculo em competência fechada (`:1313-1329`).
- `ChamadoColaborador.abrir → competencia_entregue`: sinal da batida, depois do próprio cartório (`app/ponto/signals.py:245-254`) → reconciliador (`app/chamados/reconciliador.py:1877`, `:1996`, `:2091`) → reemissão C2 (`:1209`) → renascimento do chamado encerrado (`app/chamados/models.py:1022`, `:1122`, `:1552`, `:338`) → mesmo sinal de chamado → cartório (`app/ponto/services/cartorio.py:2510`, `:1130`, `:1674-1679`) → consulta da entrega (`:1426-1434`, `app/chamados/services/vigia_fio.py:853-861`, `app/folha/export.py:731`). A ata anterior sem marca de ponta e uma ponta agora descoberta permitem `exigir_trava=False`, inclusive em ordem inversa (`app/ponto/services/cartorio.py:1066-1073`, `:2473`). Outra porta, pelo nascimento, é a justificativa do colaborador (`app/ponto/urls.py:38`, `app/ponto/views.py:1665`, `app/ponto/services/justificativa.py:77-107`). Uma entrada selecionável ainda sem saída pode já estar expirada pelo relógio (`app/ponto/turnos.py:2100-2133`).

**Limite adicional que tem caminho:** `reconciliar_por_ausencia → dia_da_pergunta_trancado`. O sinal S143 do fecho chama S128 (`app/chamados/signals.py:99-127`, `app/chamados/services/disputa_emissao.py:2189-2210`). Pergunta validada ainda sem materialização pertence à carga (`:2224-2229`), não prende CSF (`app/chamados/models.py:2149`), nem a guarda de viva (`app/chamados/juizes.py:1627-1629`, `app/chamados/models.py:470-474`). No S128, C6 responde falso pela validação e a linha seguinte consulta diretamente a tranca (`app/chamados/services/disputa_emissao.py:2348-2352`). Declarada.

`reconciliar_por_ausencia → pode_agir_chamado` e `abrir → pode_agir_chamado` permanecem limite pelos percursos examinados. O callback encerra sem transição humana (`app/chamados/services/fecho_runtime.py:158-173`). As reaberturas do renascimento e do S143 não fornecem autor nem motivo (`app/chamados/models.py:1122`, `app/chamados/services/disputa_emissao.py:2174`, `:2385`). O retorno antecede a permissão (`app/chamados/services/trilha_reabertura.py:34-38`).

Ocorrência efetiva em produção e data exata de introdução das proteções atuais [nao verificado].

## 31/12 23:59 · sessao 3f1b0b39a785 · CENTRAL-DE-ACAO-LISTA-F5 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED e mutantes | onde: app/chamados/tests/test_central_supervisor.py:70

- **T-1 — linha 70.** Cada combinação de rota e supervisor aquece o cache antes da medição. As exigências originais permanecem na linha 72.
- **T-2 — linhas 81–83.** Espaço abre o seletor após Tab. O adaptador DevTools fornece o texto da tecla em `app/core/tests/test_smoke_supervisao_campo.py:145`. Home, setas e Enter completam a escolha.
- **T-3 — linhas 81–92.** Ramo do mouse e conferências preservados, inclusive console sem erros.

**Mutantes para o Code:** remover o aquecimento da linha 70 reproduz a queda da contagem. Remover a abertura por Espaço da linha 81 reproduz a navegação que cancela pedidos.

**Teto:** 93 → 93 linhas. Somente o arquivo autorizado foi alterado. Sintaxe Python e `git diff --check` conferidos.

Resultado no Chromium e na suíte: [nao verificado]. [nao verificado]

## 31/12 23:54 · sessao 2284e415c806 · PILULA-UMA-MEDIDA · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED e mutantes | onde: app/colaboradores/tests/test_lista_no_modelo.py:31

**Cura entregue na cópia.**

- **C-1:** restauradas as medidas anteriores abaixo de 769px. `app/templates/colaboradores/lista.html:18-23`
- **C-2:** proteção e letra de 11px preservadas no desktop. `app/templates/colaboradores/lista.html:24-28`
- **C-3:** borda zerada e margens restauradas. `app/templates/colaboradores/lista.html:19-21`
- **C-4:** prova das três marcas e do nome curto a 480, 600 e 768px. `app/colaboradores/tests/test_lista_no_modelo.py:31-35,67,76`
- **C-5:** diff restrito aos dois arquivos autorizados. `app/templates/colaboradores/lista.html:18` e `app/colaboradores/tests/test_lista_no_modelo.py:31`

### Teto

| Arquivo | Adições | Remoções |
|---|---:|---:|
| Produto | 6 | 0 |
| Teste | 7 | 7 | [nao verificado]

Produto **6/8**. Teste **87/87 linhas**. `git diff --numstat` conferido. [nao verificado]

### Conta da largura a 480px

T representa a largura do texto na fonte e no peso indicados. Valores incluem padding e margem esquerda.

| Marca | Antes da volta 1 | BASE atual | Após a cura |
|---|---|---|---|
| senha | T₉ + 12px | T₁₁ seminegrito + 16px | T₉ + 12px |
| rev | T₉ + 10px | T₁₁ seminegrito + 16px | T₉ + 10px |
| A definir | T₁₁ + 12px | T₁₁ seminegrito + 16px | T₁₁ + 12px |

`app/templates/colaboradores/lista.html:19-22`, `app/static/css/hasner-ponto.css:498-506` e anexo `x_2_volta1.patch`. Larguras efetivas no navegador [nao verificado].

### Dois defeitos para plantar

| Trecho literal | Troca |
|---|---|
| `font-size:9px` | `font-size:11px` |
| `border:0` | `border:1px solid transparent` |

Ambos em `app/templates/colaboradores/lista.html:19`. A falha esperada é `senha medida`, pela prova em `app/colaboradores/tests/test_lista_no_modelo.py:34`.

Sintaxe Python e `git diff --check` conferidos. RED, mutantes e execução no navegador [nao verificado].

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

_2732 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
