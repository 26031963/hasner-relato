# CODEX-ESTADO

> Ultima resposta processada: **01/01/2027 16:06** · publicado em **01/01/2027 16:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 01/01 16:06 · sessao 936c93b1707e · O280 · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os achados, RED e mutantes | onde: app/ponto/tests/test_v3_lavratura_dia.py:34

**Troca aplicada integralmente.** Os cinco hashes dos arquivos resultantes coincidem com os do `x_1_troca.patch`. Nenhuma alteração adicional. AST válido nos cinco arquivos e `git diff --check HEAD` sem erros. [nao verificado]

### Teto

| Arquivo | Linhas inseridas |
|---|---:|
| `ajustes_semanais.py` | 5 |
| `lavratura_dia.py` | 6 |
| `pontualidade.py` | 2 |
| **Produto** | **13/13** |
| `test_v3_ajustes_semanais.py` | 22 |
| `test_v3_lavratura_dia.py` | 14 |
| **Testes** | **36/36** | [nao verificado]

### Achados

1. O anexo contém três linhas acima de 200 colunas, com 244, 306 e 206 caracteres. Preservei o anexo literalmente, conforme pedido. `app/ponto/tests/test_v3_lavratura_dia.py:34,93,146`.
2. A conferência da causa da semana aberta passou a aceitar qualquer sufixo após a primeira causa. Discordo desse afrouxamento. `app/ponto/tests/test_v3_ajustes_semanais.py:156`.
3. O arredondamento a seis casas pode fazer 0,9999998 segundo contar como um segundo. A ocorrência desse valor em uma apuração completa permanece [nao verificado]. `app/ponto/calculador/pontualidade.py:73`.

### Decisões

- **D-1.** Uma função `sobra`, compartilhada pelos três arquivos. `app/ponto/calculador/pontualidade.py:73`.
- **D-2.** Tolerância diária, excedente semanal, laço, pendência, saldo, abono, extra e resto usam a mesma conta. `pontualidade.py:183`, `ajustes_semanais.py:60,87,92,99`, `lavratura_dia.py:60,88,90,96`.
- **D-3.** O corte temporal já existente exclui batidas futuras. O teste passa a exigir zero de valor conhecido no domingo aberto. `app/ponto/calculador/dia_e_pares.py:82,90`, `app/ponto/tests/test_v3_ajustes_semanais.py:155–157`.
- **D-4.** As batidas preservam seus instantes. O arredondamento da função atua na comparação. Leitores para a fila em `noturno.py:73,107` e `he_diaria.py:132`.

### Censo das comparações

Caminhos abaixo relativos a `app/ponto/calculador/`.

| Local | Comparação | Tratamento |
|---|---|---|
| `pontualidade.py:89,104,106` | Variação por marco | Não precisa. Marcação individual. |
| `pontualidade.py:138,144` | Duração de par e intervalo | Não precisa. Limites temporais próprios. |
| `pontualidade.py:170,196,203` | Teto de desconto | Limitação aritmética exata da L-093. |
| `pontualidade.py:174,194` | Previsto e duração cadastrada | Não precisa. Condições cadastrais. |
| `pontualidade.py:183` | Tolerância por marca | Não precisa. Limite individual. |
| `pontualidade.py:183` | Tolerância acumulada | Passa pela conta. |
| `pontualidade.py:190,197–200` | Cobertura e rateio do teto | Limitação aritmética exata, com limpeza posterior na lavratura. |
| `ajustes_semanais.py:24` | Noturno para fator de conversão | Não precisa. Proteção da divisão. |
| `ajustes_semanais.py:47` | Média da carga cadastrada | Não precisa. Formação do limite. |
| `ajustes_semanais.py:60` | Noturno sem cadastro | Passa pela conta. |
| `ajustes_semanais.py:87` | Excedente semanal | Passa pela conta. |
| `ajustes_semanais.py:88,92` | Saldo após parcelas pagas | Passa pela conta no laço. |
| `ajustes_semanais.py:94` | Tamanho do trecho | Não precisa. Limitação da parcela física. |
| `ajustes_semanais.py:99` | Pendência semanal | Passa pela conta. |
| `lavratura_dia.py:21–22` | Interseção de períodos | Não precisa. Atribuição temporal. |
| `lavratura_dia.py:57` | Pausa devida | Não precisa. Obrigação cadastrada. |
| `lavratura_dia.py:60,83,97` | Saldo | Passa pela conta. |
| `lavratura_dia.py:72,81,88,100,106` | Existência de previsto, trabalho ou falta | Condições factuais da composição. |
| `lavratura_dia.py:86–90` | Disponível, abono, atraso, antecipada e extra | Passa pela conta na linha 90. |
| `lavratura_dia.py:88` | HE pendente | Passa pela conta. |
| `lavratura_dia.py:92,95` | Sinal do resíduo | Seleção aritmética da tolerância. |
| `lavratura_dia.py:96–101` | Tolerado, resto, descoberto e furo | Passa pela conta. |

### RED-CERTO

| Testemunha | Mutante a aplicar pela sessão |
|---|---|
| `test_v3_lavratura_dia.py:129–139` | Restaurar `sum(magnitudes) <= td` ou retirar a limpeza de `sobra`. |
| `test_v3_ajustes_semanais.py:51–62` | Restaurar o corte antigo do excedente, do laço ou do noturno sem cadastro, individualmente. |
| `test_v3_ajustes_semanais.py:127–128` | Restaurar `if pendente:`. |
| `test_v3_ajustes_semanais.py:131–157` | Retirar o corte das batidas em `agora`. |

A primeira asserção do RED diário na BASE também pode falhar pela ausência da função `sobra`. O Code deve conferir separadamente o RED comportamental com a função presente e a regra retirada. `app/ponto/tests/test_v3_lavratura_dia.py:130`.

Suíte, RED executado, mutantes mortos e prova do dinheiro: [nao verificado]. A certificação permanece com a sessão e o opus final. [nao verificado]

**Perguntas de lei: 0.**

## 01/01 16:06 · sessao f9b08b16dc41 · AEJ-GERADOR · leitura · origem=Code

RESUMO: achado | proximo: incorporar P3-20 e os casos ao contrato | onde: app/static/pwa.js:107-169

## 1. O caso pela regra

Horários locais, supondo servidor na hora legal, diferença previamente calculada e ausência de colisão com outra batida.

| Celular no toque às 08:00 | Diferença calculada | Navegador guarda | Servidor grava hoje | Deve gravar |
|---|---:|---|---|---|
| Adiantado, 08:07 | −420.000 ms | 08:00 corrigida, 08:07 crua | 08:07 | 08:00 |
| Atrasado, 07:53 | +420.000 ms | 08:00 corrigida, 07:53 crua | 07:53 | 08:00 |

Fonte: app/static/pwa.js:83-119,163; app/api/hora_do_aparelho.py:141-153.

- Às 09:30, o navegador envia somente a hora crua. Ambas as batidas cabem na janela de 48 horas. A correção calculada fica na fila local. app/static/pwa.js:146-176.
- Pela regra proposta, ficam registrados a hora corrigida 08:00, a hora crua, a diferença aplicada e a chegada às 09:30. Aval fornecido, item 8; app/ponto/models.py:80-82.
- **Diferença com mais de 30 minutos:** tenta consultar o servidor novamente. Sem rede, reaproveita a diferença antiga, mesmo vencida. Se o relógio continuar estável, a conta ainda produz 08:00. app/static/pwa.js:83-109.
- **Diferença nunca calculada:** usa zero. Guarda 08:07 como corrigida e crua, no primeiro exemplo. Hoje grava 08:07. A hora verdadeira permanece [nao verificado]. app/static/pwa.js:95-119.
- **Hora mudada à mão:** se o celular adiantado sete minutos for acertado antes do toque, a diferença antiga de −420.000 ms produzirá 07:53 indevidamente. O servidor hoje recebe 08:00. A correção antiga precisa ser sinalizada como inconfiável. app/static/pwa.js:100-116.
- Atualmente a tela de confirmação também mostra a hora crua do celular. app/templates/ponto/bater_ponto_v2.html:417-420.

## 2. O que precisa voltar a ir

- **Envio:** `timestamp_dispositivo`, `timestamp_gap_ms` e hora corrigida, esta última podendo recuperar o campo antigo `timestamp_real`. Preservar também o instante do cálculo da diferença, fuso, condição offline e identificador do toque. app/static/pwa.js:91-119,160-169; app/ponto/tests/test_batida_offline.py:49-57.
- **Servidor:** nas duas APIs, validar a diferença e calcular a hora efetiva a partir da crua. Hoje ambas passam somente `timestamp_dispositivo` à função de horário. app/api/views_core.py:510-513; app/api/views.py:532-535.
- **Banco:** já existem `timestamp_dispositivo`, `timestamp_gap_ms` e `sincronizado_em`, todos opcionais. As APIs atualmente gravam apenas o primeiro. `sincronizado_em` deve receber a primeira chegada ao servidor. app/ponto/models.py:80-85; app/api/views_core.py:662-675; app/api/views.py:679-692.

**Histórico encontrado:**

- Os três campos nasceram na migration datada de **10/04/2026**. app/ponto/migrations/0009_offline_campos_batida.py:1-32.
- A antiga porta `/ponto/batida-offline/` foi aposentada na S108.8. O código legado foi removido na F8-3C, com histórico indicado até `e9d252c`. Hoje retorna HTTP 410. app/ponto/views.py:432-443.
- O escritor da hora crua voltou na O204, em **08/10/2026**, commit `d2cf6606`. app/docs/RELATO-ARQUIVO.md:31913-31925.
- A tela de pendências ainda lê os três campos. O painel lê a diferença. O ping geográfico também recebe a diferença e gera alerta. app/templates/ponto/batidas_offline_pendentes.html:71-93; app/core/views.py:1040; app/api/views_core.py:863-902.
- Executei `git log -S` para os três campos. A cópia não contém o repositório Git. Data e commit exatos da retirada do escritor antigo [nao verificado]. [nao verificado]

## 3. Riscos e limites existentes

- **Diferença enorme ou inventada:** a casa já sinaliza `|gap| > 300.000 ms` (cinco minutos). É alerta, portanto os sete minutos do exemplo exigem conferência, mesmo quando a correção estiver certa. app/api/views_core.py:893-902; app/templates/ponto/batidas_offline_pendentes.html:79-82.
- **Futuro:** hoje qualquer hora posterior à chegada é substituída pela hora do servidor. Até três minutos de diferença, a trilha de descarte é suprimida. app/api/hora_do_aparelho.py:63-67,141-153.
- **Mais de 48 horas:** hoje grava a chegada. Pelo aval, a hora original confiável deve permanecer no registro fiscal, cabendo ao DP decidir o efeito na folha. app/api/hora_do_aparelho.py:141-153; aval fornecido, item 1.
- **Repetido:** a API procura batida do mesmo tipo até cinco minutos antes ou depois da hora efetiva. A porta de gravação também possui proteção de 60 segundos e de instante idêntico. app/api/views_core.py:531-545; app/ponto/registro_batida.py:187-203.
- **Tipo oposto:** janela de 60 ou 300 segundos, conforme a escala, com exceção quando a batida corresponde ao próprio marco. Pode resultar em `ignorada_intervalo`. app/ponto/registro_batida.py:55-80,136-154,218-225; app/api/views_core.py:676-690.
- **Identidade:** a fila possui uma chave local autoincrementada que não acompanha o envio. A parte 3 precisa de identificador persistente, criado antes da primeira tentativa e reutilizado em todo reenvio. app/static/pwa.js:53-54,160-173.

## 4. Android

- Sim, há evidência de envio de `timestamp_dispositivo` e `device_id`. O servidor classifica como APK pela presença de `device_id` e grava a hora recebida. app/ponto/registro_batida.py:83-91; app/api/views.py:679-692.
- A sonda encontrou hora do aparelho nas **51.236 de 51.236 batidas APK**.
- O histórico documenta envio em epoch de milissegundos. app/docs/BACKLOG.md:1678.
- Se o Android calcula ou aplica uma diferença antes de enviar, e se o horário recebido corresponde ao relógio cru em todos os casos, [nao medido].

## 5. Números desde 27/10/2026

Fonte das duas tabelas: sonda fornecida, até 01/01/2027 às 16:03. Conferência independente em produção [nao verificado]. Cada célula contém batidas/pessoas.

| Canal | Total | Chegou entre 3 min e 48h | Mais de 48h | Hora do aparelho no futuro |
|---|---:|---:|---:|---:|
| APK | 51.236/538 | 1.267/237 | 9/9 | 5.379/241 |
| PWA | 5.482/65 | 4/3 | 0/0 | 0/0 |
| Sem canal | 235/170 | 3/1 | 0/0 | 20/13 |

São **1.274 batidas** recebidas com atraso entre três minutos e 48 horas, outras **9** acima de 48 horas e **5.399** com hora do aparelho no futuro. O total de pessoas distintas entre grupos não foi medido.

**Diferença entre chegada e hora do aparelho, em segundos:**

| Canal | Amostra | P1 | P5 | Mediana | P95 | P99 |
|---|---:|---:|---:|---:|---:|---:|
| APK | 49.960 | −52,5 | −0,5 | 0,7 | 3,4 | 40,2 |
| PWA | 7 | 0,9 | 0,9 | 15,2 | 33,1 | 33,1 |
| Sem canal | 205 | −0,8 | −0,1 | 0,6 | 2,1 | 16,7 |

A diferença inclui o tempo de transmissão. A condição realmente offline e o erro absoluto do relógio nas batidas atrasadas estão [nao medido]. Das 5.482 batidas PWA, 5.471 sequer possuem hora do aparelho na sonda.

## 6. Texto para colar no contrato

**P3-20.** O navegador preserva, no instante do toque, a hora crua, o fuso, a diferença calculada em relação ao servidor, o momento desse cálculo, a condição offline e a identidade única do toque. Na reconexão, envia esses dados e a hora corrigida. O servidor confere a correção, sinaliza diferenças suspeitas, vencidas ou incompatíveis com mudança do relógio e guarda a melhor hora sustentada pela evidência, junto da crua e da primeira chegada. Sem evidência suficiente, preserva o toque para conferência. A correção confiável permanece fiscalmente válida após 48 horas, conforme P3-6. O reenvio conserva a mesma identidade e o mesmo NSR. Aval fornecido, itens 1 e 8; app/static/pwa.js:83-173; app/ponto/models.py:80-82. Proposta de construção [nao verificado].

| Caso | Entrada → resposta |
|---|---|
| 13 | Celular 08:07, diferença confiável −420.000 ms, chegada 09:30 → marcação 08:00, crua 08:07, gravação 09:30, alerta de diferença. P3-20. |
| 14 | Celular 07:53, diferença confiável +420.000 ms → marcação 08:00, crua 07:53, alerta de diferença. P3-20. |
| 15 | Diferença vencida, sem rede → preservar diferença e idade; corrigir somente com evidência de continuidade. P3-20. |
| 16 | Diferença nunca calculada → preservar hora crua e indicar correção desconhecida. P3-20. |
| 17 | Relógio alterado após cálculo → sinalizar diferença inconfiável e preservar o toque. P3-20. |
| 18 | Diferença inventada ou hora corrigida no futuro → conferência, com dados originais preservados. P3-7,20. |
| 19 | Hora corrigida confiável recebida após 72 horas → hora fiscal original preservada; DP decide efeito na folha. P3-6,20. |
| 20 | Dois toques distintos que colidem na apuração → dois registros fiscais, com identidades próprias. P2-11. |
| 21 | Reenvio do mesmo toque, inclusive após 48 horas → recuperar o NSR original. P3-15,20. |

Casos propostos, execução [nao verificado]. Leitura encerrada sem criar, editar ou apagar arquivos.

## 01/01 16:05 · sessao 6a8122bd1a3a · - · - · origem=Ronald (tmux)

Todas as linhas investigadas têm correção registrada e caminho correspondente no código. O249 foi absorvida pela lista do admin. Nenhuma recorrência em dezembro ou janeiro foi comprovada. CORTES.md:3691-3709,3750-3756 congela novas alterações do juiz e motor até autorização do Ronald. Consultas e evidências específicas encaminhadas ao agente principal.

## 01/01 16:05 · sessao 72739d55b5df · - · - · origem=Ronald (tmux)

- **1906 — JA FAZ (6 crons), FECHAR resíduo do termômetro.** A catraca confirma seis migrações. Termômetro mantém `ativa=True`, embora consulte a vigência no universo de colaboradores. Erro atual e dano [nao verificado]. Corte de prazo preserva o cron diário. `app/ponto/tests/test_c3_crons_perguntam_a_juiza.py:27-42`, `app/escala/management/commands/termometro_regua.py:35`, `app/docs/CORTES.md:801`.
- **1907 — JA FAZ.** Juíza única, C6 na lista administrativa e recusa de regeneração sem vigência. Em 25/10, 22 vínculos, 18 pessoas, 143 células preservadas. `app/escala/alimentacao.py:205-246`, `app/ponto/portas/celula.py:184-200`, `app/docs/RELATO-ARQUIVO.md:50304-50311`.
- **1911 — JA FAZ.** C7 lê a lavra sem estado de chamado. Em 25/10, correção de 58 para 66 colaboradores na lista e zero avisos antigos vivos. `app/escala/services/regua_na_lista.py:41-62`, `app/docs/RELATO-ARQUIVO.md:50230-50235`.
- **1914 — JA FAZ.** Contador, placar e verificador presentes. Atual cadastro de juízes por varredura está vazio. Em 26/10, 09:14, foram medidas 1.528 escritas em sete dias. `app/chamados/services/vigia_loop.py:71-100`, `app/config/crons.py:2196-2260`, `app/docs/RELATO-ARQUIVO.md:50053-50067`.
- **1915 — JA FAZ.** Filtro múltiplo, agrupamento em memória, coluna Posto primeiro no CSV agrupado e totais no PDF. Em 26/10, 10:16, 560 registros em 180 grupos, totais iguais. Não há período no relatório. `app/relatorios/views.py:1495-1559`, `app/docs/RELATO-ARQUIVO.md:50071-50075`.

Consultas, campos confirmados, referências complementares e ressalvas encaminhados ao agente principal. Nenhuma construção indicada nestes itens, teto zero. `CLAUDE.md:259-283`.

## 01/01 16:05 · sessao fe070d02471d · - · - · origem=Ronald (tmux)

- **1875 — LISTA AO DP.** Regra não cadastrada, PDF e impacto ausentes. Consulta candidata por cargo, posto de lotação mínima 1 e células de trabalho. Não demonstra prontidão devida. `app/docs/LEIS.md:965`, `app/folha/models.py:17-67`, `app/escala/models.py:1978-1993`.
- **1878 — JA FAZ.** Em 15/06/2026, entrada às 19h, às 06h do dia 16 o turno continua aberto. Teto antigo respondia encerrado=1, atual=0. A exceção por data civil sem vínculo está autorizada. `app/ponto/tests/test_c1_dias_encerrados.py:48-51`, `app/ponto/tests/test_juiz_dia_encerrado.py:33`, `app/config/crons.py:2163-2167`.
- **1879 — FECHAR.** Lápide corrigida, juiz registrado. `app/core/placar_estrutural.py:543-548`, `app/core/juizes.py:234-247`.
- **1880 — JA FAZ.** Checkbox, gravação e auditoria presentes, provas de desmarcar e preservar. `app/core/views_config.py:304-341`, `app/templates/core/config/sindicato_form.html:98`, `app/core/tests/test_smoke_clique_sindicato_p5h.py:141-161`.
- **1881 — LISTA AO DP.** Corte literal 19/10, 21h determina medição, preserva regra e exige aprovação para alterar folha paga. Jornada comum CLT 18/09 18h–19/09 06h: sem extensão 420 min, com extensão 480 min. `app/docs/PROMPTS.md:1294`, `app/ponto/tests/test_prorrogacao_pos5h_por_cadastro.py:105-112`.
- **1883 — JA FAZ.** Escritor recarimba derivação, vigia conta projeções vencidas e invalidador respeita competência guardada. `app/ponto/services/fechamento.py:1403,1453,2177-2185,2201-2250`, `app/docs/LEIS.md:160-161`.

Consultas e ressalvas detalhadas enviadas ao agente principal. Produção atual [nao verificado].

## 01/01 16:04 · sessao 0585da2b23a9 · - · - · origem=Ronald (tmux)

- 1862 — **ESPERA !**. 64 arquivos, 28 fora dos diretórios auxiliares, em 19/10. Sem caso financeiro. Apagar exige ! (app/docs/BACKLOG.md:1862; app/docs/LEIS.md:67).
- 1863 — **FECHAR**. Arquivada 18/12, sem prova de dano. O leitor distingue ausência de carimbo explicitamente. Consulta `DiaPago.objects.filter(ano=a,mes=m,tipo='dia',versao='motor',versao_motor='')` (app/docs/BACKLOG.md:1863; app/folha/porta_export.py:289–318; app/ponto/models.py:379; app/docs/CORTES.md:1094).
- 1864 — **JA FAZ**. REV1-REVERSAO-11-12 absorveu o defeito, pousada 21 e 24/12. Script novo inclui campos concretos tipados e restaura pela porta, com prova de ida e volta. O script antigo ainda tem deficiência (app/docs/BACKLOG.md:1788; bin/snapshot_o263_comp10.py:79–106; bin/restore_o263_comp10.py:18–37,122–156; app/ponto/tests/test_reversao_mensal.py:39–45,212–231; bin/snapshot_relavratura_10_2026.py:23–40).
- 1865 — **ESPERA PALAVRA**. Aplicação continua sem vigência própria. Pergunta pendente: a mudança válida no meio da competência passa a valer por trechos desde a data declarada? Exige ! de migration. Teto em voltas [nao verificado] (app/core/models.py:146–166; app/core/regua_cct.py:240–278; app/docs/RELATO.md:17810).
- 1868 — **LISTA AO DP**. 272/446 em conflito territorial, 3 bombeiros, 26 RS em 19/10. Em 11/12, 271/560 com hora de 60 min, 188/402 Londrina/região. PR000687 cl.8 exige 420 min reais equivalentes a 8h e cadastro pode dar 7h. Faltam três PDFs (app/docs/LEIS.md:965,1012,1068; app/docs/RELATO.md:12687; app/docs/BACKLOG.md:1868).
- 1869 — **FECHAR**, podendo reabrir pela medida de dano. Percentual cadastrado sem consumidor, TXT entrega horas, efetivo em dinheiro [nao verificado]. Consulta de exposição usa `regua_para(d.colaborador,d.data,incluir_carga=False)['adicional_noturno_pct']!=20` para `DiaPago` com `horas_noturnas__gt=0` (app/core/regua_cct.py:78–95,442; app/folha/export.py:507–522).
- 1870 — **ESPERA !**. Você autoriza que o administrador cadastre o horário noturno de cada convenção? A faixa fixa 22h–05h permanece, inclusive no motor novo que chama o atual. CCT alternativa com faixa distinta [nao verificado] (app/docs/RELATO.md:19440–19445; app/ponto/motor_calculo_v2.py:44–45,79–116; app/ponto/calculador/regras.py:35, app/ponto/calculador/periodo.py:487–509).

Consultas adicionais e ressalvas sobre as medidas encaminhadas ao agente principal. Nenhuma consulta de produção executada.

## 01/01 16:02 · sessao 3a72ea8cc8ae · O280 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: construtor da juncao 9/10 | onde: app/docs/CORTES.md:5005

**a) Conferência do aval**

- **(0) Verde.** A volta conjunta de 17/38 linhas está expressamente autorizada. Permanecem a prova pela regra e o B3. `app/docs/CORTES.md:5005-5009`; anexo x_1.
- **(1) Verde.** A composição mensal em memória respeita a autoridade única. Tetos 205/200 e 145/80, duas voltas cada. `CLAUDE.md:14-16,39-45`; anexo x_1. [nao verificado]
- **(2) Verde.** Banco de horas fora, dúvidas explícitas e campos administrativos excluídos. `app/docs/CORTES.md:4998`; `app/ponto/models.py:374-375`.
- **(3) Verde.** Média mensal da 12x36 e descanso antigo do horista continuam pendentes. `app/docs/CORTES.md:4989,4997-4999`.
- **(4) Verde.** Reutilizar a comparação única autorizada no anexo x_5. Implementação guardada [nao verificado]. [nao verificado]
- **(5) Verde.** Papéis recebem a resposta candidata em teste. Tetos 75/50 e 75/150, uma volta cada, mais 20 linhas de teste autorizadas. `app/docs/LEIS.md:115`; anexo x_1.
- **(6) Verde.** Medida de impacto por rubrica e dono, com repetição final expressamente autorizada se houver erro do candidato. `app/docs/LEIS.md:124,138`.
- **(7) Verde.** AVISO final e preparação da 13, cuja abertura continua dependendo de autorização. `CLAUDE.md:39-59,189-193`; anexo x_1. [nao verificado]

**b) Rito**

A sequência proposta confere, inclusive o encadeamento antes do pouso e a guarda dos onze testes caso 9/10 parem. `app/docs/CORTES.md:3935,5005-5009`; anexo x_1, VEZ.

Observações:

1. Os anexos não estão como arquivos na cópia. Usei os textos fornecidos. A árvore guardada, as 17/38 linhas, os 385 testes e os 14 mutantes [nao verificado]. [nao verificado]
2. Antes de cada verificador, cabe a volta intermediária. Mutantes na cadeia que abre o opus final. Conferência registrada pelo escritor do recibo, quando exigível. `CLAUDE.md:150-155`; `app/docs/CORTES.md:1041`; `bin/disjuntor.py:3395-3414`.
3. Continua obrigatória a medida de desempenho da batida e do recálculo individual. A suite e a bateria certificam a árvore do comboio. `app/docs/CORTES.md:3934,3244`; `.claude/skills/raias-e-pouso/SKILL.md:41-49`.
4. O AVISO anterior das 64 regras, 26 itens e medida semanal permanece devido. O recibo externo do holerite e as contagens destinadas ao jurídico [nao verificado]. `app/docs/CORTES.md:5007`.
5. **A competência do caso de origem exige cuidado.** O juiz atual limita o corte a 2–28. Corte 1 em 02/2027 devolve 02/01–01/02. O caso civil expressamente autorizado pode usar a janela fornecida em memória. A integração deve provar também a janela oficial, sem alterar seu juiz. `app/ponto/janelas.py:22-34,48-70`; `app/ponto/tests/test_periodo_apuracao.py:43-44`.

**c) As onze contas da A4**

1. Comum: 20 × (240 + 264) = **10.080 min**, quatro semanas com descanso devido. `app/docs/CORTES.md:4989,5001`.
2. **Origem correta.** 17 × 504 + 3 × 624 = **10.440 trabalhados**. As três saídas acrescentam 120 cada. Autorizada 120 pagos, recusada zero de HE, indecisa 120 pendentes. Na semana, 2.880 − 2.520 = 360 excedentes brutos. Nenhuma duplicação dos 120 já pagos. Reflexo = 120 ÷ 6 = **20 min**. `app/docs/LEIS.md:117`; `app/docs/CORTES.md:4989,5001`.
3. Falta e abono: 17 × 504 + 384 = 8.952. Falta 504, abono 504 + 60 = 564, atraso 60. Soma 10.080. Perde um descanso. `app/docs/LEIS.md:113,122-123`; `app/docs/CORTES.md:4997`.
4. 12x36: 14 × (300 + 360) = 9.240. CLT dobra zero. Com cláusula expressa, dobra 660 e reflexo dessa dobra zero. `app/docs/LEIS.md:120`; `app/core/regua_cct.py:505-508`; `app/docs/CORTES.md:3883`.
5. Noturno: 20 × (240 + 180) = 8.400 de relógio. 8.400 × 8/7 = 9.600 legais, com a jornada declarada do exemplo. `app/docs/LEIS.md:85`; `app/docs/CORTES.md:4991`.
6. Fronteira: março 23 × 504 + 120 = 11.712. Abril 22 × 504 = 11.088. Reflexo 20 atribuído ao domingo 04/04, nos intervalos civis fornecidos. `app/docs/CORTES.md:4989`.
7. Admissão/desligamento: dez dias × 504 = 5.040. `app/folha/export.py:1506-1510`.
8. Troca: 5.040 + 4.620 = 9.660 previstos. Plantão incompleto perde 60 + 120 = 180. Trabalho 9.480. `app/docs/LEIS.md:113`; `app/ponto/calculador/cadastro.py:27-90`.
9. Isento: zero eventos de ponto, prontidão não aplicável. `app/folha/export.py:495-497,1287-1292`.
10. Dúvida: 19 × 504 + 240 = 9.816 conhecidos. Restam 264 em dúvida. `app/docs/CORTES.md:4992`; `app/docs/LEIS.md:122`.
11. Órfão entre vínculos: acréscimo de 120 trabalhados, sem adicional presumido. `app/ponto/services/fechamento.py:1022-1042`.

As onze contas fecham nos intervalos e cadastros descritos. A ressalva de integração é a observação 5.

**d) Entradas e composição que faltam na cópia**

- Porta mensal em memória e composição diária nova. Hoje o DIFF imprime respostas parciais. `app/ponto/management/commands/diff_calculador.py:69-99`.
- Uso do universo oficial e semanas completas nas bordas. Hoje a rota V3 seleciona colaboradores diretamente e usa somente a janela mensal. `app/ponto/services/fechamento.py:511-572`; `app/ponto/management/commands/diff_calculador.py:73-86`.
- Carregador de fatos por jornada, inclusive classificação normal/folga e ajuste individual. Os parâmetros existem, mas o DIFF ainda não os fornece. `app/ponto/calculador/intrajornada.py:7,62-85`; `app/ponto/management/commands/diff_calculador.py:89-96`.
- Trabalho conhecido dos órfãos, separado das rubricas indeterminadas. A composição atual do noturno perde a resposta na presença de causas. `app/ponto/calculador/noturno.py:55-70`; `app/ponto/services/fechamento.py:1022-1042`.
- Para 11b, composição das anomalias, dias incertos, causas e procedência. O juiz de retenção existente precisa receber os fatos carregados, pois hoje ignora a grade recebida e consulta novamente. `app/ponto/services/fechamento.py:1291-1388`; `app/folha/export.py:1524-1533,1574-1580`; `app/core/regua_cct.py:463`.

São entregas da própria 11. As portas anteriores de cadastro, pares e créditos já existem. `app/ponto/calculador/cadastro.py:27`; `app/ponto/calculador/dia_e_pares.py:17,73`; `app/ponto/calculador/pontualidade.py:20`.

**e) Selo da porta única**

Proposta usando o nome técnico `fechar_mes_v3`, ainda a definir pela sessão. Alterações em `app/ponto/tests/test_s5b_porta_unica.py`:

- Após linha 30, declarar `PORTA_MES = os.path.join(RAIZ, 'ponto/calculador/fechamento.py')`.
- Na linha 58, localizar `fechar_mes_v3` em `PORTA_MES`, mantendo a exigência das duas cargas. Acrescentar a exigência de que `_dia_e_pares_v3` chame `fechar_mes_v3`.
- Na linha 68, acrescentar ao conjunto `portas`:

```python
portas |= {'fechar_mes_v3', 'carga_dia_e_pares', 'cadastro_dos_dias'}
```

- Substituir a seleção das linhas 80–83 por:

```python
ramos = {
    DIFF: ('_dia_e_pares_v3', {'fechar_mes_v3'}),
    PORTA_MES: ('fechar_mes_v3', portas - {'he_diaria', 'fechar_mes_v3'}),
    noturno: ('noturno_dos_julgados', {'he_diaria'}),
}
```

- Usar essa seleção com as mesmas asserções das linhas 84–85. Transferir a conferência de `classificacao` das linhas 86–88 para `PORTA_MES`. Preservar a varredura residual e por apelidos das linhas 89–98, acrescentando os nomes finais das portas 9/10 ao conjunto.
- Preservar integralmente as conferências da porta antiga, linhas 100–205. Acrescentar defeitos plantados de chamada direta às parcelas pelo DIFF e de chamada da porta mensal por leitor de produção. `app/ponto/tests/test_s5b_porta_unica.py:79-98,683-705`.

## 01/01 16:01 · sessao 3ee647ba6df1 · AEJ-GERADOR · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 8 | proximo: abrir P2A com o livro no ar | onde: CLAUDE.md:175 [nao verificado]

## A. Conferência dos oito itens

1. **Verde.** As seis escolhas cabem no corte de Ronald. As escolhas 3, 5 e 6 ficam em papel até a parte 3. CLAUDE.md:28-29. [nao verificado]
2. **Verde.** P2A autorizada, com escritor único, tabela fiscal imutável e numeração por CNPJ. CLAUDE.md:23-25. [nao verificado]
3. **Verde.** P2B autorizada após P2A. Responsável sem CPF recebe indicação de ausência, conforme determinação expressa do aval. [nao verificado] [nao verificado]
4. **Verde.** Marco desligado, sem interface de ativação, por determinação expressa que excepciona a regra geral de cadastro. CLAUDE.md:36-37. [nao verificado]
5. **Verde.** Preservar a batida mesmo com falha fiscal respeita a zona inviolável. CLAUDE.md:125-126. [nao verificado]
6. **Verde.** CPF na tabela fiscal autorizado expressamente, com obrigação de mascaramento na sombra. bin/sombra_regras_pessoais.py:1-8.
7. **Verde.** Código centralizado, com representação provisória expressamente autorizada. CLAUDE.md:34-35. [nao verificado]
8. **Verde.** A perda da correção do relógio no envio offline está confirmada. app/static/pwa.js:107-119,160-169.

**O1.** O dossiê anterior consta da cópia. Os avais de 01/01 e os cinco anexos foram conferidos pelo texto fornecido. Seu registro no repositório e o pouso do livro estão [nao verificado]. app/docs/CORTES.md:4950.

## B. Rito

Correto quanto aos tetos, duas voltas, sequência das fatias e construção pelo Codex. `models.py` comum é permitido. CLAUDE.md:329-333.

**O2.** Completar o rito com:

- Volta intermediária antes do verificador. CLAUDE.md:151-154.
- Mutantes na cadeia que abre o opus final. app/docs/CORTES.md:1041.
- Suite inteira verde, opus final, APROVA-DIFF do diff efetivo e deploy pela porta existente. .claude/skills/cura-e-selos/SKILL.md:50-57, .claude/skills/codex-e-agentes/SKILL.md:28-32.
- Linha LEI-AKITA no commit, com padrão existente. CLAUDE.md:62-69. [nao verificado]
- Preservar as precedências de telas novas e dos construtores já abertos, conforme VEZ do aval fornecido. Estado atual da fila [nao verificado].

**O3.** Campo do marco com valor nulo e `editable=False`. O admin de Empresa permite editar campos comuns. Provar o limite de uma consulta adicional com o marco desligado. app/colaboradores/admin.py:20-36.

## C. Tabela fiscal e máscara

**O4.** O menor desenho é manter o gatilho fiscal fechado em produção e prever a exceção exclusiva da máscara no banco de ensaio. A flag Python `BANCO_DE_ENSAIO`, sozinha, é insuficiente para uma guarda SQL. app/ponto/registro_batida.py:480-493.

- Conferir a flag, o banco efetivamente conectado (`current_database() = 'sombra'`) e o destino de ensaio. Já existe precedente da dupla conferência. bin/sombra_mascara.py:32-39.
- Restringir a exceção SQL aos campos pessoais, durante a transação da máscara, com marcador local específico. Preservar a recusa de UPDATE em produção mesmo com marcador presente. Proposta técnica [nao verificado].
- Inventariar CPF e nome, aplicar máscara determinística e conferir valores mascarados no selo. bin/sombra_regras_pessoais.py:190-194, bin/sombra_selo_pessoal.py:23-34.
- Para testar a cadeia, gerar registros sintéticos depois da máscara, pois a troca do CPF altera os bytes do SHA. Anexo x_2, P2-7 [nao verificado].
- O gatilho de TRUNCATE do livro não está na cópia. Sua implementação está [nao verificado].

**O5.** Cuidado com o erro engolido. O registrador atual imprime a exceção e o traceback, que podem trazer CPF em detalhes de erro do banco. Registrar código de falha sanitizado e testar o sigilo. app/core/observ.py:73-92.

## D. Trava por CNPJ e transações

**O6.** Proposta de encaixe, a provar na P2A [nao verificado].

- Primeiro preservar a linha do livro. Depois, em transação fiscal própria e curta, obter a trava por schema e CNPJ normalizado, conferir reenvio, ler último NSR, calcular SHA e inserir. Precedente de trava em app/core/services/carga_semanal.py:35-40.
- Usar tentativa de aquisição sem bloqueio, com prazo total curto para eventuais novas tentativas e comandos SQL. Esgotado o prazo, registrar a falha e deixar a batida seguir.
- Capturar a exceção fora do `atomic()` fiscal, para que o rollback não contamine a transação seguinte.
- O NSR deve estar confirmado antes do julgamento da batida. Se a transação posterior da batida desfizer sua escrita, o registro fiscal permanece.
- Se houver uma transação externa envolvendo ambos, sair do savepoint não confirma nada. Seu rollback desfaz também o NSR, sem consumir número. Provar essa fronteira nas três portas. app/api/views_core.py:392, app/api/views.py:414, app/ponto/views.py:264.
- Medir a concorrência real, inclusive dois sucessos simultâneos e falha sob contenção. Resultado de latência [nao verificado].

## E. Casos corrigidos da P2A

Anexo x_2, seção 3, ajustado à ausência dos registros cadastrais da P2B [nao verificado].

| Caso | Resposta esperada |
|---|---|
| 4 | Dois postos do mesmo CNPJ batem simultaneamente → NSR 1 e 2. |
| 5 | Outro CNPJ faz o primeiro toque → NSR 1 próprio. |
| 6 | Reenvio do NSR 2 → conserva NSR 2. |
| 7 | Novo toque do mesmo tipo → NSR 3. |
| 8 | Toque oposto colado, recusado → NSR 4. |
| 9 | Trabalhador em férias → NSR 5, mantendo a recusa. |
| 10 | Falha antes da confirmação → nenhum número consumido; próximo NSR 6. |
| 15 | Toque anterior ao marco → livro, sem NSR. |

**O7.** O escritor anexado usa `bulk_create(ignore_conflicts=True)` e devolve duração. A P2A precisa recuperar a identidade da linha realmente gravada, inclusive no reenvio, preservando a regra de cada chegada sem hora. O número recuperado fica interno, mantendo a resposta da batida. Anexo x_5 [nao verificado].

## F. Censo para o construtor

- Livro: escritor único `registra_toque`, chamado pelas duas APIs e pelo navegador, conforme anexo x_5. Implementação integrada [nao verificado]. Portas na cópia: app/api/views_core.py:392, app/api/views.py:414, app/ponto/views.py:264.
- Empresa: criação, alteração e normalização. app/colaboradores/services/estrutura.py:81-111. Admin de Empresa admite exclusão sujeita às proteções dos relacionamentos. app/colaboradores/admin.py:21-44, app/colaboradores/models.py:222,323.
- Colaborador: admin somente leitura, inclusive exclusão. app/colaboradores/admin.py:73, app/core/admin.py:66-79. Desligamento e transferência em app/colaboradores/services/desligamento.py:229, app/colaboradores/views.py:1587,1679.
- Fusão ou exclusão física por instrumentos externos [nao verificado]. Preservar identificadores históricos e impedir cascata sobre o livro fiscal.
- Cópia de ensaio: `bin/sombra.sh` restaura os dumps e chama máscara e selo. bin/sombra.sh:329-350,391-401. O incremental também chama ambos, mas usa relação própria de tabelas. bin/sombra.sh:202-207, bin/sombra_incremental.sh:34-37.
- Declarar entidades e respectivos escritores em `FAMILIA_DE` e `PORTAS`, com contrato que morde. app/core/portas.py:13-16,40-44,108-115.
- Inscrever módulos novos com `@bolha`, `@entra`, `@sai`, `@invariante`. app/core/tests/test_selo_mapa_contrato.py:44-52.
- Livro e escritor fiscal são portas de gravação. Juiz novo exige corte literal. CLAUDE.md:73-76.
- Contratos que varrem fonte devem usar o leitor canônico. app/core/tests/test_o20_contrato_julga_codigo.py:204-208.

**O8.** A PWA guarda o horário corrigido e a diferença, mas transmite apenas a hora crua. app/static/pwa.js:109-119,163-169. Pessoas afetadas desde 27/10/2026 e comportamento do Android **não medidos** [nao verificado]. A pergunta ao Ministério deve fechar a codificação, caixa hexadecimal, registro antecessor e precisão dos segundos, conforme P2-7 a P2-9 do anexo [nao verificado].

## 01/01 16:01 · sessao c8823006495e · ENTRADA-LOTE44-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma confirmada [nao verificado] | onde: BACKLOG.md:1902-1927

A leitura do código e da lei viva permanece pendente. Não há base verificada para emitir o julgamento dos 20 itens, formular consultas de produção ou autorizar uma obra construtora. [nao verificado]

## 01/01 15:59 · sessao b5e3727a6023 · SMOKE-CONTAS-SETORES-INTERMITENTE · construtor · origem=Code

RESUMO: verde | proximo: sessão rodar o RED e o mutante | onde: app/core/tests/test_smoke_contas_setores.py:360

Concordo com a troca. `atualizarLista()` usa o formulário do filtro como origem do pedido HTMX (`app/templates/core/config/contas_setores.html:111`).

Apliquei exatamente o anexo. Diff de **+2/−1 no teste**, zero no produto, nenhuma conferência alterada (`app/core/tests/test_smoke_contas_setores.py:359`).

Não identifiquei outro ponto sujeito à mesma corrida na lista. As três gravações aguardam `acao`, inclusive antes do encerramento. A concorrência intencional permanece preservada (`app/core/tests/test_smoke_contas_setores.py:383–391`).

**Mutante:** retirar `#filtro-contas-setores.htmx-request` do seletor da linha 360, restaurando a corrida original.

RED e execução do mutante pela sessão [não verificado].

## 01/01 15:59 · sessao d78b68627665 · ENTRADA-LOTE42-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/core/services/aplicacao_convencao.py:51

As 23 linhas conferem com `app/docs/BACKLOG.md`. O arquivo avulso `x_1_linhas.md` não está na cópia, por isso usei o anexo da mensagem. Hash Git e estado atual da produção [nao verificado].

**Critério de entrada.** Abaixo de dez colaboradores, sem dinheiro exportado errado, cabe saída simples. Toda construção exige teto. Instrumentos têm pouso próprio. `CLAUDE.md:255-283`, `app/docs/LEIS.md:60-61,133,140`. Nos itens encerrados, teto de construção zero. Novo ato sobre motor, exportada ou dado de escala/vínculo exige `!`. `CLAUDE.md:123,193-195`.

## Leitura dos 23 registros

- **1693 — O243.** ESPERA PALAVRA. O corte ESMERIL-V2-DISPARO-2912-0330 mantém expressamente a O243 parada e o estrutural em 19/20. O censo dos 30 testes individuais mais lentos continua [nao medido]. SELOS-LENTOS mede selos de host, outro universo. Em 01/01, 148/149 selos levaram até 200s. Cruzamento com livro dos toques, motor novo e PIRAMIDE-DOS-JUIZES conforme a família. Pergunta: **Autoriza liberar somente a medição da O243?** `app/docs/CORTES.md:3746-3754`, `app/docs/BACKLOG.md:1550,1693`, `app/docs/LEIS.md:138-140`.
- **O243(a–d).** (a) Em 18/10, 210 dias, 559 perguntas pela FK contra 542 pelo fio. Ainda existem as duas travessias, com usos distintos; dano atual [nao verificado]. (b) Em 23/10, 16 residuais: 12 DP, 3 batida/porta, 1 cadastro. O vigia já classifica. (c) Os 25 sem pai têm lista de cadastro; os 30 curados sem rejulgamento dependem de prova atual. (d) `disputa_so_de_falta` foi eliminada pela L-111. Consultas abaixo. `app/docs/BACKLOG.md:1271,1693`, `app/ponto/services/cartorio.py:1644-1659`, `app/chamados/services/vigia_fio.py:438-469`, `app/escala/services/cadastro_realidade.py:575-608`, `app/chamados/juizes.py:2935-2938`.
- **1701 — O250.** Instrumento já construído na cópia. Declaração pelo escritor e leitura pelo gerador. Em 11/10 17:3x, 30 cópias/raias, 9 raias reais, 7 sem agente e 6 velhas. Pouso atual [nao verificado]. Cabe pouso próprio, sem nova construção ou `!`. `bin/raia_agente.sh:47-78`, `bin/raias_estado.py:89-135`, `bin/gerar_estado.py:197-211`.
- **1784 — O279.** Ainda há defeito estrutural no religador. Em 15/10, 03:00–09:22, os 37 ticks disseram parada legítima, embora a sessão precisasse retomar. O corte LIMPEZA-2-ALARME-1212-0850 retirou justamente a autoridade proposta em outubro. Hoje a ocorrência [nao verificado]. **Ronald quer manter a O279 após a retirada daquele alarme?** Espera palavra, sem teto liberado. `bin/keepalive.sh:3-9`, `app/docs/BACKLOG.md:1784`, `app/docs/CORTES.md:1029`.
- **1795 — O286.** Fechada. A sombra usa PostgreSQL próprio. Em 15/10, 9/10→0/10 conexões no banco cliente e CPU 22–54%→0–2,77%. Estado atual dos containers [nao verificado]. Instrumento de infraestrutura encerrado. `bin/sombra.sh:72-74,350`, `app/config/settings/sombra.py:47-51`, `app/docs/BACKLOG.md:1795`.
- **1799 — O290.** Feita em 16/10 03:0x. Antes apresentava 13 de 24 medidas. Hoje deriva as chaves e preserva os motivos de ausência de medição. Instrumento encerrado, sem alteração de dinheiro. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:298-320,349-357`, `app/docs/BACKLOG.md:1799`.
- **1800 — O291.** Fechada em 16/10. O ensaio de 01:07–01:37:27 executou 75 comandos; a documentação antiga dizia 64. Hoje a duração e o início são derivados. Instrumento encerrado. `app/config/crons.py:156-160,276,403`, `app/docs/BACKLOG.md:1800`.
- **1804 — O295.** No ar desde 16/10 14:1x. O selo antigo dizia zero nomes às 13:38:26; o novo acusou o vazamento às 14:02:51 e passou após republicação às 14:05:26. Máscara e conferência compartilham o predicado, e o selo lê os arquivos rastreados. A decisão de 17/10 mantém a história publicada. `bin/nome_no_texto.py:96-114,169-215`, `bin/raspar_publico.py:30-37`, `bin/tests/test_publicacao_sem_nome.sh:62-78`, `app/docs/PROMPTS.md:1250`.
- **1805 — O296.** Aberta. Em 16/10 havia dez comentários com identificação, nove fora da zona protegida e um no motor. Hoje [nao medido]. Cabe substituição textual nos nove durante os marcos respectivos. O décimo exige `!` nominal. Cruza o motor protegido. **Autoriza retirar a identificação também do comentário em `motor_calculo_v2.py`?** `app/docs/BACKLOG.md:1805`, `app/docs/RELATO.md:19611-19617`, `CLAUDE.md:123`.
- **1814 — O305.** Ainda há referência quebrada em `periodo.py:680`, apontando para o antigo offset 1604. A função está em 2039. `intervalo_cadastrado` está em 518-519 e as chamadas do teto em 3184,3658,3995. Dano de execução zero segundo o registro de 17/10. Corrigir referência por nome no próximo marco da O280, teto proposto de uma volta, sem tocar a zona protegida sem `!`. `app/ponto/calculador/periodo.py:518-519,680`, `app/ponto/motor_calculo_v2.py:2039,3184,3658,3995`, `app/docs/LEIS.md:134`.
- **1815 — O306.** No ar desde 18/10. Em 17/10 23:2x, sete respostas do col1805/#32179 reapareciam. A porta atual valida o marco e devolve sucesso após o recibo. Foram 85 entradas e 21 saídas na cura. Saldo encaminhado à O317/DP; integração específica com Haiku e smoke atual [nao verificado]. Cruza `app/api/views.py` e livro dos toques pelo vigia. `app/chamados/juizes.py:643-669`, `app/api/views.py:2627-2639`, `app/docs/BACKLOG.md:1815,1835`.
- **1816 — O307.** No ar desde 18/10 03:3x. Em 17/10, o pedido repetido criou job 6 após o 5 terminar. Isso é permitido pelo contrato O284. Hoje o rodapé informa a criação de novo caderno quando o anterior terminou. `app/relatorios/lote_espelho.py:87-116`, `app/templates/relatorios/_lote_espelho_progresso.html:71-81`, `app/docs/BACKLOG.md:1793,1816`.
- **1817 — O308.** No ar desde 13/12 10:57; às 11:00, 15/15 vínculos corretos. Origem de 17/10: tela mostrava 17/10, vínculo 18/10. Hoje o gravado e a proposta de alteração aparecem separadamente. Cruza aparência/VINCULAR-UI em `_fase_12x36.html`. Alteração de vínculo exigiria `!`. `app/colaboradores/views_fase.py:48-53,124-129`, `app/templates/colaboradores/partials/_fase_12x36.html:8-18`, `app/docs/LEIS.md:162`.
- **1818 — O309.** Aviso correto no ar desde 18/10 03:3x. O juiz aplica piso no empate de nível e a tela explica a regra. Enquadramento Vigilantes/SINEEPRES segue ao DP, inclusive a exclusão territorial de Londrina e de atividade de vigilância da PR000573/2026. Efeito financeiro atual [nao medido]. `app/templates/core/config/aplicacoes.html:36-49`, `app/core/regua_cct.py:252-293`, `app/docs/LEIS.md:1012,1059`.
- **1819 — O310.** Ambas as partes resolvidas. Em 17/10, o bloco sumia na aba Espelho. Hoje está antes das abas; Raio-X da Folha pousou em 19/10 12:48. A retirada de dezembro foi do Raio-X da Central. Cruza PILULA-UMA-MEDIDA em `painel_colaborador.html`. `app/templates/colaboradores/partials/painel_colaborador.html:26,51`, `app/docs/BACKLOG.md:1828`, `app/folha/urls.py:46`, `app/docs/LEIS.md:905`, `app/docs/CORTES.md:5032-5046`.
- **1820 — O311.** Fechada sem prova em 18/12. Em 17/10 23:2x, #32184 tinha ida e volta aprovadas. FCM possui envio, mas recebimento nativo e cobrança efetiva [nao verificado]. REGISTRO-LIMPO-1812-1830 permite retorno somente com caso real. `app/chamados/services/disputa_emissao.py:2065-2090`, `app/chamados/fcm_utils.py:90-113`, `app/docs/CORTES.md:1094`.
- **1822 — O313.** Fechada. Em 13/10, O261 foi interrompida às 15:37; quatro dias depois ainda não havia voltado. Hoje o medidor integrado ao ESTADO alarma pelo prazo de 24h. Instrumento L-119. `bin/interrompidas_estado.py:86-137`, `bin/gerar_estado.py:212-232`, `app/docs/LEIS.md:142`.
- **1829 — L7-AJUDA.** A prosa continua no template. Sem dano demonstrado desde 18/10, [nao medido]. A caixa existente responde ao usuário. A mudança cruzaria O280 em `core/regua_cct.py`. Fecha sem refatoração. `app/templates/core/config/aplicacoes.html:36-49`, `app/docs/LEIS-UI.md:77-85`, `app/docs/BACKLOG.md:1829,3597`.
- **1830 — EMPATES-SEM-VIGENCIA.** **Ainda erra no código.** Exemplo sintético em 01/01: duas aplicações ativas de mesmo nível, uma vencida e uma vigente. Tela acusa 1 empate/piso legal; juiz seleciona 1 CCT vigente. Pessoa e horário reais [nao verificado]. Saída simples pelo contador; cruza O280 em `core/regua_cct.py`. LATERAIS-SEGUNDA-LEVA-1611, de 16/11, exige censo e decisão da referência. Texto literal no CORTES [nao verificado]. **Usamos a competência selecionada como referência da vigência?** Teto proposto de uma volta após resposta, sem alteração financeira. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:277-293`, `app/core/views_config.py:377-389`, `app/docs/BACKLOG.md:1830`, `app/docs/PROMPTS.md:2410`.
- **1837 — O318-DIA-MISTO.** Feita, arquivada em 18/12. No #27329, 29/09, oferecia 08:00 já validada e omitia 12:00, 13:00 e 17:00 aceitas. Hoje projeta cada marco com a guarda real. Cruza livro/ESMERIL-V2 em `app/api/views.py:1083-1104`. `app/chamados/services/declaracao_texto.py:468-545`, `app/chamados/services/fio.py:797-800`, `app/docs/BACKLOG.md:1837`.
- **1842 — A2.** Fechada em 16/11 sem construir. Unidade carimba, lote preserva a chave que pode envelhecer. Medição histórica: 3.656/124.774 tinham a chave, com zero leitor de produção registrado. Reabre se nascer leitor. Corte LATERAIS-SEGUNDA-LEVA-1611 registrado em `PROMPTS.md`; literal no CORTES [nao verificado]. `app/ponto/portas/celula.py:103-115,2072-2078`, `app/ponto/services/cartorio.py:2398-2421`, `app/docs/BACKLOG.md:1842`.
- **1843 — CARD-SEM-DIA.** Defeito latente. Sem dia derivável, oferece Enviar hora e a porta responde `sem_data`; correto seria aviso da impossibilidade. Em 13/12, zero de 3.550 chamados. Hoje [nao medido]. Fecha pela medida disponível. Cruza a projeção consumida pela API. `app/chamados/services/declaracao_texto.py:338-341,502-508,537-547`, `app/docs/BACKLOG.md:1843`.
- **1844 — API-CHAMADOS-V2.** Fechada sem construir em 13/12 20:40. A API já consulta perguntas vivas e a porta recusa pergunta morta com 404/400. Cliente [nao medido]. Arquivo comum com livro e ESMERIL-V2, `app/api/views.py`. `app/chamados/services/pergunta_no_app.py:72-92`, `app/api/views.py:1027-1041,2609-2639`.
- **1861 — EXCECAO-IMPORT-TARDIO.** A necessidade histórica de uma exceção em 19/10 foi superada pela saída existente de dois pousos da P14, em 21/12. O verificador permanece. Novo bloqueio dessa classe [nao verificado]. Instrumento encerrável. `app/docs/BACKLOG.md:1153,1861`, `app/docs/CORTES.md:2501-2514`, `bin/import_tardio_contra_o_ar.py:150-213`.

## Sondas somente leitura — 12/2026 e 01/2027

Nenhuma executada. Resultados atuais [nao medido]. Contar para cada `(m,a)` em `[(12,2026),(1,2027)]`, usando `cf = ponto.services.fechamento.competencia_do_fato`. Para cada conjunto de pares `(c,d)` de colaborador e dia, filtrar `d is not None and cf(c,d)==(m,a) and d<=hoje`; contar IDs distintos e pares distintos. `app/ponto/services/fechamento.py:2015-2024`.

| Item | Consulta ou sonda mínima |
|---|---|
| O243(a) | Por `CelulaDia`, comparar conjuntos de `PerguntaDisputa.objects.filter(celula=cel)` e `.filter(chamado_destino__celula=cel)`, aplicando `pergunta_viva(p)` aos dois. Contar pares divergentes. `app/chamados/models.py:3037-3044,4337-4342` |
| O243(b) | `r=vigia_fio.censo(limite=CelulaDia.objects.count()); CelulaDia.objects.filter(pk__in=r['celulas_do_fio_morto'])`. Contar por classe de `r['classes_do_fio_morto']`. `app/chamados/services/vigia_fio.py:296-303,438-469` |
| O243(c) | `beco_em_lote([(e,*janela_fechamento(m,a,e)) for e in Empresa.objects.filter(ativa=True)],hoje,agora=agora)`; selecionar retornos com `perguntas` e sem `pai_limbo`. Para os 30, selecionar células `veredito='indefinida',protestos__contains=['PREVISTO_COM_DIA_INDEFINIDO']` e testar `not cadastro_do_dia_carregado(cel.colaborador_id,cel.data,agora=agora)['folga_nao_definida']`. Esta última é sonda de candidatos. `app/escala/services/cadastro_realidade.py:501-608`, `app/ponto/supra_juiz.py:195-212`, `app/escala/models.py:2066-2075` |
| O306 | `[(p.colaborador,p.celula.data if p.celula_id else p.data_evento) for p,k,_ in vigia_carimbo.classificar() if k!='com_registro']`. Separar por `k`. Sucesso exibido sem gravação exige trilha do cliente. `app/chamados/services/vigia_carimbo.py:82-128` |
| O308/O309/1830 | Universo comum `CelulaDia.objects.select_related('colaborador__empresa').filter(data__range=(ini,fim))`, com `janela_fechamento(m,a,e)` por empresa. Para cada célula, `v=vinculo_do_dia_carregado(cel.colaborador_id,cel.data)`. `app/escala/alimentacao.py:309-337`, `app/escala/models.py:1974-1988`, `app/ponto/janelas.py:66-69` |
| O308 | No universo acima, selecionar `v and v.tipo_escala.tipo_ciclo in CICLOS_COM_FASE`. Mede alcance. Cliques históricos [nao verificado]. `app/escala/models.py:1130-1135`, `app/escala/services/fase_na_tela.py:20` |
| O309 DP | No mesmo universo, `s,mot=_aplicacao_vigente(e,v.posto.praca_id if v else None,cel.data)`; selecionar regime CCT e `s.cct_registro_mte=='PR000573/2026'`. Separar por praça/cargo para conferência do DP. `app/core/models.py:37-46,148-166`, `app/colaboradores/models.py:323-329` |
| 1830 | `G=empates()`; para cada célula de regime CCT e chave `k` em `{(e.pk,praca_id),(e.pk,None)}` presente em G, selecionar `_aplicacao_vigente(e,praca_id,cel.data,aplicacoes=G[k])[1] != ('empate:praca' if k[1] else 'empate:empresa')`. Mede pessoas/dias alcançados pelo falso alerta. `app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:252-293` |
| O310 | `R=RetratoFolha.objects.filter(mes=m,ano=a)`; para `r in R`, ler `linhas_do_retrato(r)`, contar `l['colab']` distintos e pares `(l['colab'],d)` para `d in l.get('datas') or []`. Mede alcance, não visualizações do defeito. `app/folha/models.py:389-456`, `app/folha/retrato_folha.py:137-150` |
| O311 | Por colaborador, `consulta_do_app(c)['pendentes']`, contando dia da célula ou `data_evento`. Separar `bool(c.fcm_token)`. Recebimento nativo [nao verificado]. `app/chamados/services/pergunta_no_app.py:76-92`, `app/colaboradores/models.py:356` |
| O318 e 1843 | Por colaborador, `montar_chamados_fio(c)`, selecionar `ch.status_local in ('aberto','em_analise') and not ch.ticket_id_glpi and ch.eh_furo and not ch.tem_pergunta_viva`. Para O318, `{x['aceita'] for x in ch.marcos_projetados}=={True,False}`. Para 1843, `dia_do_fato(ch) is None`. Neste último, só data de criação é contável; dia do fato desconhecido. `app/chamados/services/fio.py:695-719,797-800` |
| A2 | `CelulaDia.objects.filter(ata__has_key='precedencia')`. Contar estoque de pessoas/dias; dano não demonstrado. `app/escala/models.py:2077`, `app/ponto/portas/celula.py:2072-2078` |
| 1844 | Por colaborador, `f={}; list(chamados_visiveis_colab(c,fotografia=f))`; selecionar perguntas de `f['consulta']['pendentes']+f['consulta']['historico']` de disputa aberta com `not pergunta_viva(p)`. Contar pessoas/dias. `app/api/views.py:1027-1041` |
| O290/O307 | O290: `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa')`, última foto por `escopo_id`, ler motivos em `detalhe`. O307: `LoteEspelho.objects.filter(mes=m,ano=a).values('chave','estado','criado_em','concluido_em','alvo')`. Pessoas/dias efetivamente afetados não são recuperáveis desses campos. `app/inteligencia/models.py:81-95`, `app/relatorios/models.py:113-143` |
| O295/O296 | Repetir o predicado sobre publicação e comentários Python com `Colaborador.objects.values_list('nome',flat=True)`, retornando somente localização e contagem. Dia de folha inaplicável. `app/colaboradores/models.py:322`, `bin/nome_no_texto.py:198-215` |

Para os demais instrumentos e problemas exclusivamente textuais, contagem de pessoas/dias de folha é inaplicável. A medida pertinente é duração, ocorrência ou sítio documental, conforme cada registro acima.

## Fecho

| Linha | Item | Saída | Motivo | Onde |
|---:|---|---|---|---|
| 1693 | O243 geral/(a) | ESPERA PALAVRA | Corte mantém parada; duas travessias exigem censo. | app/docs/CORTES.md:3750-3751 |
| 1693 | O243(b) | LISTA AO DP | Vigia já distingue os destinos. | app/chamados/services/vigia_fio.py:438 |
| 1693 | O243(c) | ESPERA PALAVRA | Cadastro tem lista; rejulgamento exige prova atual. | app/docs/BACKLOG.md:1693 |
| 1693 | O243(d) | FECHAR | Juiz órfão eliminado. | app/chamados/juizes.py:2935 |
| 1701 | O250 | JA FAZ | Instrumento presente; falta comprovar pouso. | bin/gerar_estado.py:197 |
| 1784 | O279 | ESPERA PALAVRA | Autoridade proposta foi retirada. | app/docs/CORTES.md:1029 |
| 1795 | O286 | FECHAR | Sombra separada do banco cliente. | bin/sombra.sh:72 |
| 1799 | O290 | JA FAZ | Contadores incluem motivos de ausência de medição. | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:309 |
| 1800 | O291 | FECHAR | Duração derivada. | app/config/crons.py:276 |
| 1804 | O295 | FECHAR | Predicado compartilhado e selo presentes. | bin/raspar_publico.py:31 |
| 1805 | O296 | ESPERA ! | Décimo comentário está na zona protegida. | CLAUDE.md:123 |
| 1814 | O305 | FATIA DE O280 | Referência documental ainda envelhecida. | app/ponto/calculador/periodo.py:680 |
| 1815 | O306 | JA FAZ | Porta valida; passivo tem destino próprio. | app/api/views.py:2627 |
| 1816 | O307 | JA FAZ | Rodapé concorda com deduplicação. | app/templates/relatorios/_lote_espelho_progresso.html:71 |
| 1817 | O308 | JA FAZ | Tela apresenta o vínculo gravado. | app/colaboradores/views_fase.py:124 |
| 1818 | O309 aviso | JA FAZ | Aviso permanente presente. | app/templates/core/config/aplicacoes.html:36 |
| 1818 | O309 enquadramento | LISTA AO DP | Enquadramento depende da categoria e território. | app/docs/LEIS.md:1012 |
| 1819 | O310 | JA FAZ | Bloco e Raio-X entregues. | app/docs/BACKLOG.md:1828 |
| 1820 | O311 | FECHAR | Sem novo caso real comprovado. | app/docs/CORTES.md:1094 |
| 1822 | O313 | FECHAR | Medidor integrado ao ESTADO. | bin/gerar_estado.py:218 |
| 1829 | L7-AJUDA | FECHAR | Ajuda existente; dano não demonstrado. | app/docs/BACKLOG.md:1829 |
| 1830 | EMPATES-SEM-VIGENCIA | ESPERA PALAVRA | Falta decidir referência temporal do contador. | app/docs/BACKLOG.md:1830 |
| 1837 | O318-DIA-MISTO | JA FAZ | Projeção distingue cada marco. | app/chamados/services/declaracao_texto.py:468 |
| 1842 | A2 | FECHAR | Chave sem leitor de produção demonstrado. | app/docs/BACKLOG.md:1842 |
| 1843 | CARD-SEM-DIA | FECHAR | Última medida registrou zero casos. | app/docs/BACKLOG.md:1843 |
| 1844 | API-CHAMADOS-V2 | JA FAZ | Vitalidade consultada pela API. | app/api/views.py:1027 |
| 1861 | EXCECAO-IMPORT-TARDIO | FECHAR | Dois pousos resolveram a dependência. | app/docs/BACKLOG.md:1153 |

**Nenhum pedido de construtor abre neste lote.** O erro de empate permanece condicionado à palavra do Ronald e ao censo. `app/docs/BACKLOG.md:1830`, `CLAUDE.md:259-283`.

## 01/01 15:58 · sessao 4b0b64a5eb1f · ENTRADA-LOTE41-0101 · leitura · origem=Code

RESUMO: achado | proximo: O285, corrigir a passagem de --lido | onde: bin/simular_folha.sh:73

O arquivo `x_1_linhas.md` não existe na cópia. Usei o anexo da mensagem e as linhas correspondentes do `app/docs/BACKLOG.md`. O hash do checkout e o estado efetivo de produção são [nao verificado].

**Régua da entrada** — Abaixo de 10 colaboradores, sem dinheiro errado exportado, cabe lista ao DP ou cadastro. Alterações no v2, exportada, escala, vínculo e migration exigem autorização. CLAUDE.md:164,194-196,255-283.

**Sondas comuns, exclusivamente propostas para leitura**

- Para cada `(m,a)` em `[(12,2026),(1,2027)]`, use `U=universo_da_competencia(m,a)`, `J(c)=janela_fechamento(m,a,c.empresa)`, `D=DiaPago.objects.filter(mes=m,ano=a,tipo='dia',versao='motor')`, `F=FechamentoMensal.objects.filter(mes=m,ano=a)`. Conte cada conjunto `S` de pares pessoa-dia por `len({c for c,d in S}),len(S)`. app/ponto/services/fechamento.py:511-574; app/ponto/janelas.py:66; app/ponto/models.py:318-352,410-484.
- `E(c)=espelho_do_colab(c,timezone.localdate(),*J(c),agora=timezone.now(),periodo_exato=True)`. Para o motor novo, carregue cadastro, pares julgados e créditos pela sequência de `diff_calculador.py:69-98`. Separe respostas indeterminadas. app/ponto/services/espelho.py:1293,1425; app/ponto/management/commands/diff_calculador.py:69-98.
- Nenhuma sonda foi executada. Incidência atual em 12/2026 e 01/2027 [nao medido]. Exemplos abaixo identificados como sintéticos demonstram a regra pela leitura.

**Exame das 23 linhas**

- **1690 — O231.** Já faz. Hoje o comando é vigia e usa um único quadro. A divergência de 09/10, `(a)=0` quando fechava 6, perdeu a causa original. Sonda `S={(ch.colaborador_id,d) for ch,_,d in com_lastro_sem_evento(julgar()) if J(ch.colaborador)[0]<=d<=J(ch.colaborador)[1]}`. Teto 0. app/ponto/management/commands/fechar_cobranca_com_lastro.py:40-78; app/ponto/services/lastro.py:512-524.
- **1774 — O269.** Viva, setembro guardado. (1) O número pago ainda tem leitor de `DiaPago`; (2) `retratar_exportada` existe e tem chamadores; (3) quatro diferenças exigidas [nao medido]; (4) Pauta DP já existe. Sonda `q1_vigente_x_gravado()['linhas']`, filtrada por `mes,ano`, contando `diff['matriculas_com_valor_movido']` por empresa. Dia apenas quando consta em `datas_por_chave`; rubrica mensal não permite repartir por dia. O269 exige `!`, cruza O280 no fechamento. app/ponto/services/autorizacao_he_periodo.py:150; app/ponto/services/dia_pago.py:478-527; app/folha/services/vigia_txt.py:187-192,207-267; app/docs/LEIS.md:161.
- **1775 — O270.** Erro ainda possível no v2. Exemplo sintético 02/12, 07h–12h, intervalo indenizável de 15 min, pausa zero: v2 dá 0, regra dá 15 min. O280 fatia 6 já implementa o piso. Medida 13/10: 15 dias/4 pessoas; CCT [nao verificado]. Sonda `intrajornada_dos_julgados`, selecionando partes `240<trabalho<=360`, indenização devida e diferença contra `60*D.horas_intra_indenizada`. Cadastro de 60 min vai ao admin. Teto da fatia existente, troca com `!`. app/ponto/motor_calculo_v2.py:3712-3732; app/ponto/calculador/intrajornada.py:25-96; app/docs/CORTES.md:4823.
- **1780 — O275.** Corte posterior de 20/11 restringe aos ciclos semanais; plantão conserva precedência. O vínculo já tem `trabalha_em_feriado`. Feriado fora do ciclo permanece folga, mesmo com flag ligada. Sonda, por `cadastro_dos_dias`, `S={(cid,d) for (cid,d),c in C.items() if c.ciclo in ('6x1','5x2','semanal') and d in c.feriados and c.vinculo and c.vinculo.feriado_vira_folga(d)}`. Conta cadastro existente, erro atual [nao verificado]. **Espera palavra:** autoriza abrir O275 após conferir a cobertura de FERIADO-POR-POSTO? Registro até aval próprio. Migration/vínculo exigem `!`. app/docs/CORTES.md:981; app/escala/models.py:1155-1184,1538-1695.
- **1791 — O282.1.** Aprovação sobreviver ao recálculo é regra P2, carimbo do ato. Sonda `F.filter(status='aprovado',derivado_em__gt=F_expr('aprovado_em'))`, usando `F_expr=django.db.models.F`; conta pessoas e datas de derivação, sem provar erro monetário. Teto 0. app/ponto/services/fechamento.py:1406-1430.
- **1791 — O282.2.** Já faz pela restauração C13. Exemplo sintético: batida de 12/12 às 08h retratada volta à apuração pela decisão humana. Sonda `pendentes(agora=timezone.now())`, competência `[m,a]`, ramo histórico, verbo `restaurar`; contar `colab_id,dia`. Teto 0. app/ponto/services/par_relampago_na_lista.py:369-405,510-539.
- **1791 — O282.3.** Ainda existem dois postos para o mesmo alerta. Origem usa posto da batida, revisão usa posto atual. Sonda `AlertaGeofence.objects.filter(obsoleto_em__isnull=True,batida__isnull=False)` e separar `a.batida.posto_para_calculo!=a.colaborador.posto`; confirmar pelo juiz `classificar_posicao` e dia do turno. Dano atual [nao medido]. **Espera palavra:** autoriza a revisão automática dos alertas e do tipo pelo juiz existente? Corte 30/12 deixa essa peça registrada; cruza GPS. app/ponto/services/geofence.py:95,258; app/ponto/models.py:232-274; app/docs/CORTES.md:4156.
- **1794 — O285.** Erro confirmado pela leitura: `foto` injeta `--recalcular`; `par` chama duas fotos. O command já responde `--lido` sem gravar. Em outubro, medir destruía a fotografia gravada da sombra. Sonda de pessoas/dias em produção inaplicável: instrumento exclusivamente de ensaio. Sem arquivo comum com as obras informadas. Teto proposto 1 volta. bin/simular_folha.sh:66-98; app/folha/management/commands/simular_folha.py:95-131.
- **1796 — O287.** (1) Catálogo × lei; (2) casos independentes; (3) censo de leitores. Todos absorvidos pela O280 no corte de 29/12. Há teste de cobertura da matriz e bateria de fronteira. Zero item aberto ainda [nao verificado]. Sonda de código por regra/caso/chamador, sem atribuição pessoa-dia. Teto do mapa: duas leituras e uma conferência. Troca somente com `!`. app/docs/CORTES.md:3800; app/ponto/tests/test_o280_bateria_da_lei.py:1138-1145.
- **1801 — O292.** Já faz. RED de 16/10 acusava 16 divergências para 4 reais; hoje parcelas têm identidade própria. Sonda `cartao_x_txt_divergentes --mes M --ano A --ids`, conta colaboradores; divergência de rubrica mensal sem dia [nao verificado]. Teto 0. app/folha/porta_export.py:721,787-789; app/relatorios/management/commands/cartao_x_txt_divergentes.py:20-24,68-76.
- **1802 — O293.** Persiste omissão das parcelas no snapshot, porém 17/12 comprovou soma certa e somente 100 carimbos antigos. Fecha sem obra. Sonda `MetricaSnapshot.objects.filter(chave=chave_do_carimbo(m,a),escopo='empresa').exclude(detalhe__has_keys=['falhas_proprias','falhas_da_competencia'])`; unidade empresa/data de carimbo, sem pessoa-dia. app/folha/porta_export.py:793-830,948; app/inteligencia/models.py:81-104; app/docs/BACKLOG.md:1802.
- **1803 — O294.** Setembro: 16/10 às 13h04, duas matrículas trocaram 0270→0243; 17/12 às 04h47, TXT vigente 1 linha contra 13 calculadas, sem aquela troca. Quem moveu [nao verificado]. Sonda Q1 de O269. Lista ao DP pela L-113, alteração da 09 somente com `!`. Teto 0. app/docs/BACKLOG.md:1803; app/docs/LEIS.md:160-161.
- **1809 — O300.** Parcialmente curada no v2 e absorvida na alimentação do motor novo. Outubro: 48/144 consultas, 24 dos marcos, 10→248 no reler; alimentado, zero em 28 dias. Sonda mínima `CaptureQueriesContext` sobre o carregamento real por competência, registrar pessoas/dias processados e consultas; impacto monetário histórico zero. FATIA O280, sem cache ou volta independente. app/ponto/motor_calculo_v2.py:1087-1098,2243; app/ponto/calculador/cadastro.py:27-84.
- **1813 — O304.** Alimentação antiga ainda emite cópias; fatia 5 nova já deduplica. Outubro: um par col382, encoberto pelo invertido; zero caso manifesto. Sonda `Counter((p.entrada,p.saida,E(c)['resultado'].dia_da_jornada[id(p)]) for p in periodos_do_resultado(E(c)['resultado']) if p.saida is not None)`; selecionar repetição e conferir atraso/antecipada. FATIA O280, bateria. app/ponto/calculador/alimentacao.py:258-346; app/ponto/calculador/pontualidade.py:86-99.
- **1824 — O315.** Já faz, arquivada. Em outubro, 34 casos, incluindo 7 P, 17 C e 1 N. P diz Em aberto, N fica sem número, C conserva realizado e encaminha cadastro. Sonda `S={(c.pk,d['data']) for c in U for d in E(c)['dias'] if d['veredito_dia'] in (EM_ABERTO,SEM_TURNO_PAREADO)}`, separar cadastro pelo resultado real. Teto 0. app/ponto/services/dia_decidido.py:218-244; app/docs/LEIS.md:130-131; app/relatorios/tests/test_palavra_do_dia.py:369-402.
- **1825 — O316.1/2.** I14 já faz: parâmetro restrito à escala partida. I17: teto fixo 20 superado pelo cadastro, vazio 5/10; exemplo do teste, quatro pontas de 10 min perdoavam 40 min. Motor novo já usa soma das magnitudes e limite diário. Sonda `pontualidade_dos_julgados` por dia, comparar `atraso,antecipada` com `60*(horas_atraso,horas_saida_antecipada)` de D, estratificar pela tolerância cadastrada. app/core/regua_cct.py:98-119; app/ponto/calculador/pontualidade.py:148-152; app/docs/CORTES.md:4640.
- **1825 — O316.3/4/5.** I16b: corte de 17/12 transforma previsto+4h em aviso. Exemplo sintético 08h→01h, previsto 12h: geometria antiga fica aberta, nova admite os 1.020 min brutos, sujeitos à janela HE. Sonda `R[cid].pendencias` com `previsto mais 4h excedido`, conferir aberto antigo. B13/B14: par até 60s já recusado; 17/09 col468, 1→926 min. Sonda `pares_relampago(c,fim,(fim-ini).days)`, `0<=(s.timestamp-e.timestamp).total_seconds()<=60`. B21: abono integral já não duplica trabalho; `D.filter(horas_trabalhadas__gt=0,minutos_abonados__gt=0)` são candidatos, conferir apenas previsto descoberto. app/docs/CORTES.md:1042,784; app/ponto/calculador/dia_e_pares.py:37-45; app/ponto/turnos.py:124-138,1487-1515; app/ponto/motor_calculo_v2.py:3073.
- **1826 — O140.** Absorvida. Composição agora agrega faltas e abonos de todas as fatias. Teste: duas faltas/15,33h e três abonos/23,33h. Sonda conjunta com 1848 abaixo. Teto 0. app/ponto/services/fechamento.py:120-128,430-445; app/ponto/tests/test_composicao_de_fatias_e_total.py:71-99.
- **1827 — CARIMBO-POR-ORIGEM.** Ainda erra na reabertura. Exemplo sintético 12/12 às 10h: carimbo anterior de 11/12 às 09h permanece. Medida 18/10: 23 modelos, 105 sítios, 98 cegos à AST. Sonda `LogAuditoria.objects.filter(modelo='FechamentoMensal',acao='reabrir_fech_colab',objeto_id=f.pk)` para cada `f` em F; contar pessoa/data do ato onde `f.atualizado_em<l.criado_em`. Limite inferior, pois toque posterior apaga evidência. Cruza O280 no fechamento e potencialmente livro dos toques e vários modelos; censo fechado falta. **Espera palavra:** libera o desenho do carimbo na origem após ESPELHO-VERDADE? app/ponto/services/fechamento.py:1690-1701; app/ponto/models.py:484; app/core/models.py:349-375; app/docs/CORTES.md:3701; app/docs/PROMPTS.md:2410.
- **1838 — RÉGUA DO PERÍODO.** Encerrada 23/12 sem novo pouso. Em 19/10, 41/609 divergiam no ciclo, TXT zero; 17/12, comp12 zero. Espelho apura por fatia, vigia ainda consulta vínculo do fim. Sonda por `CelulaDia` na janela J usando `vinculo_do_dia_carregado(c.pk,d)` versus vínculo no fim, confirmar A1/A6 por `assinaturas_do_colab(c,*J(c))`. Lista ao DP/admin. Teto 0. app/ponto/services/espelho.py:1257; app/ponto/services/esmeril_espelho.py:181-225; app/ponto/management/commands/vigiar_motor_autoridade.py:47-57; app/docs/BACKLOG.md:1838.
- **1839 — TELA MENOR.** Já faz. Em 19/10, 9 pessoas/269,57h; maior caso 33,30h contra 122,84h. Sonda `S={(c.pk,d['data']) for c in U for d in E(c)['dias'] if (p:=D.filter(colaborador=c,data=d['data']).first()) and d.get('pago_h') is not None and round(d['pago_h'],2)!=round(pago_do_dia(p),2)}`; confirmar causa pelo fechamento lido. Teto 0. app/ponto/services/fechamento.py:1264-1270; app/ponto/services/espelho.py:1402-1408; app/ponto/services/dia_pago.py:964.
- **1846 — O320.** Já faz: 19/10, 36 dias discordantes tinham zero marcos faltantes. Pauta DP por dono, zero chamado ao colaborador nesse caminho. Sonda `Command().apurar(m,a,None,timezone.localdate(),agora=timezone.now())` de `pautas_discordantes`; contar `colaborador_id,data` com dono CADASTRO/BATIDA. Teto 0. app/ponto/management/commands/pautas_discordantes.py:54-120; app/ponto/services/pautas_dos_discordantes.py:147-219.
- **1847 — O322.** Duas metades já fazem: exclui afastado nos dois portões e C4 lista ausência sem registro. Medida 19/10, 2 dias/1 pessoa. Exemplo de teste 12/10, 08h–18h, pausa 12h–13h: afastado, zero chamados. Sonda `CelulaDia.objects.filter(veredito='furo')`, janela J, aplicar predicados da C4 `afastado_na_batida` e `cobertura_ausencia_periodo(...,para='cobranca')`. Teto 0. app/ponto/services/cartorio.py:1582-1604,2092-2172; app/escala/services/cadastro_realidade.py:700-755.
- **1848 — FURO APURADO.** Origem curada; dado antigo pode permanecer. Em 19/10, 20.378 False e zero True; 17/12, comp10 zero divergência, 09 com 14 dias/3 pessoas. Sonda `furos={}; recalcular_fechamento_mes(m,a,somente_leitura=True,coletar_furos=furos)`; comparar conjunto `{(cid,d) for cid,ds in furos.items() for d in ds}` com `D.filter(furo_apurado=True).values_list('colaborador_id','data')`, separar NULL. Instrumento existente só corrige NULL. Setembro espera `!`; cruza O280/ESMERIL-V2 no fechamento. app/ponto/services/dia_pago.py:709-739; app/ponto/services/fechamento.py:801-818; app/docs/BACKLOG.md:1951,1967.
- **1852 — BO ESTRELA.** Fechada sem prova atual. Caso original 29/08: escala 21h30–05h42, saída *06h32 com 9h03 somadas, outra pessoa sem estrela. (a,d) Sonda `CelulaDia` em J, `sobras_da_ata(e.ata or {})` com realizado positivo, confirmar pelos pares; (b) comparar os carimbos do retrato e célula; (c) régua pela empresa e vigência. Impacto atual [nao medido]. Volta somente com caso real. app/relatorios/cartao_pela_celula.py:277-295; app/relatorios/pdf_espelho.py:592-620; app/docs/CORTES.md:1094.
- **1853 — GRAVADO NÃO CARIMBA RÉGUA.** Falta ainda campo próprio no mensal. Em 19/10 às 12h3x, 17/17 sem lavra nomeável. Sonda `F.annotate(tem=Exists(D.filter(colaborador_id=OuterRef('colaborador_id')))).filter(tem=False)` conta pessoas; `D.filter(versao_motor='').values_list('colaborador_id','data').distinct()` conta linhas sem impressão. Dias do mensal sem lavra [nao verificado]. Pauta DP já contorna. Cruza O280, eventual migration exige `!`. **Espera palavra:** libera carimbar a régua no próprio ato da lavra mensal? app/ponto/models.py:379,403-484; app/folha/porta_export.py:288-319; app/docs/CORTES.md:3701.

**Fecho**

| BACKLOG | Item | Saída | Motivo | Fonte |
|---:|---|---|---|---|
| 1690 | O231 | JA FAZ | Uma medição | app/ponto/management/commands/fechar_cobranca_com_lastro.py:44 |
| 1774 | O269.1 | ESPERA ! | Leitor do pago ainda usa DiaPago | app/ponto/services/autorizacao_he_periodo.py:150 |
| 1774 | O269.2 | ESPERA ! | Retrato permanece | app/ponto/services/dia_pago.py:478 |
| 1774 | O269.3 | ESPERA ! | Quatro números pendentes | app/docs/BACKLOG.md:1774 |
| 1774 | O269.4 | LISTA AO DP | Saída de retificação existente | app/ponto/services/autorizacao_he_periodo.py:144 |
| 1775 | O270 | FATIA DE O280 | Piso curto incorporado à fatia 6 | app/ponto/calculador/intrajornada.py:25 |
| 1780 | O275 | ESPERA PALAVRA | Corte exige aval próprio | app/docs/CORTES.md:981 |
| 1791 | O282.1 | JA FAZ | Aprovação é trilha | app/ponto/services/fechamento.py:1406 |
| 1791 | O282.2 | JA FAZ | Restauração C13 | app/ponto/services/par_relampago_na_lista.py:510 |
| 1791 | O282.3 | ESPERA PALAVRA | Revisão automática reservada | app/docs/CORTES.md:4156 |
| 1794 | O285 | OBRA | Script força escrita durante medição | bin/simular_folha.sh:73 |
| 1796 | O287.1 | FATIA DE O280 | Mapa incorpora catálogo | app/docs/CORTES.md:3800 |
| 1796 | O287.2 | FATIA DE O280 | Bateria pela regra | app/ponto/tests/test_o280_bateria_da_lei.py:1138 |
| 1796 | O287.3 | FATIA DE O280 | Censo integra troca | app/docs/CORTES.md:3800 |
| 1801 | O292 | JA FAZ | Parcelas separadas | app/folha/porta_export.py:787 |
| 1802 | O293 | FECHAR | Sem dano demonstrado | app/docs/BACKLOG.md:1802 |
| 1803 | O294 | LISTA AO DP | Divergência de competência guardada | app/docs/LEIS.md:161 |
| 1809 | O300 | FATIA DE O280 | Alimentação nova em lote | app/ponto/calculador/cadastro.py:27 |
| 1813 | O304 | FATIA DE O280 | Deduplicação já no motor novo | app/ponto/calculador/pontualidade.py:86 |
| 1824 | O315 | JA FAZ | Classes respeitadas | app/ponto/services/dia_decidido.py:218 |
| 1825 | O316.1 | JA FAZ | TP restrito | app/core/regua_cct.py:98 |
| 1825 | O316.2 | FATIA DE O280 | Tolerância diária cadastrada | app/ponto/calculador/pontualidade.py:148 |
| 1825 | O316.3 | FATIA DE O280 | Excesso virou aviso | app/docs/CORTES.md:1042 |
| 1825 | O316.4 | JA FAZ | Par degenerado recusado | app/ponto/turnos.py:124 |
| 1825 | O316.5 | JA FAZ | Abono sem duplicação | app/ponto/motor_calculo_v2.py:3073 |
| 1826 | O140 | JA FAZ | Composição integral | app/ponto/services/fechamento.py:430 |
| 1827 | Carimbo | ESPERA PALAVRA | Desenho registrado, censo falta | app/docs/CORTES.md:3701 |
| 1838 | Régua | LISTA AO DP | Saldo sem impacto no TXT | app/docs/BACKLOG.md:1838 |
| 1839 | Tela menor | JA FAZ | Autoridade comum | app/ponto/services/espelho.py:1402 |
| 1846 | O320 | JA FAZ | Pauta por dono | app/ponto/services/pautas_dos_discordantes.py:147 |
| 1847 | O322.a | JA FAZ | Portões excluem afastado | app/ponto/services/cartorio.py:2092 |
| 1847 | O322.b | JA FAZ | C4 existente | app/escala/services/cadastro_realidade.py:700 |
| 1848 | Furo | ESPERA ! | Saldo conhecido em setembro | app/docs/BACKLOG.md:1848 |
| 1852 | BO a–d | FECHAR | Só reabre com caso real | app/docs/CORTES.md:1094 |
| 1853 | Régua gravada | ESPERA PALAVRA | Carimbo aguarda desenho | app/docs/CORTES.md:3701 |

**Pedido do construtor — O285**

- CASO-DE-ORIGEM — Em 15/10, medir duas árvores sobrescrevia o gravado da sombra. app/docs/BACKLOG.md:1794.
- ARQUIVOS — `bin/simular_folha.sh`, teste host específico. Command existente como referência. app/folha/management/commands/simular_folha.py:95.
- decisoes — Aceitar `--lido` ou `--recalcular` em `foto/par`, mutuamente exclusivos, preservando o padrão atual e `--antes`. bin/simular_folha.sh:66-98.
- RED — Teste com container substituído, `par --lido` encaminha duas vezes `--lido`. Hoje encaminha duas vezes `--recalcular`. bin/simular_folha.sh:73,97-98.
- leitores — `comparar` e chamadores atuais. bin/simular_folha.sh:79-100.
- escritores — Os próprios escritores de JSON e da trava. bin/simular_folha.sh:73-77.
- perguntas de lei (número) — 0. L-105 e L-117. A moratória FOCO teve baixa registrada em 13/12 às 14h45, embora cortes posteriores ainda mencionem exceções. app/docs/RELATO.md:11054; app/docs/CORTES.md:5157.
- PROIBIDO — Segundo encanamento, juiz novo, motor, migration, produção ou deploy. app/docs/BACKLOG.md:1794.
- TETO — Proposta de uma volta, pouso próprio de instrumento. Provar mesmo DIFF_FOLHA entre os pares e carimbo gravado intacto após `--lido`. app/docs/LEIS.md:133; app/docs/BACKLOG.md:1794.

## 01/01 15:57 · sessao ffb52a8852e1 · - · - · origem=Ronald (tmux)

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1693 | O243 | ESPERA PALAVRA | Corte de 29/12 mantém parada, placar 19/20. | CORTES.md:3750-3751 |
| 1701 | O250 | JA FAZ | Medidor e escritor existem, pouso atual não verificado. | bin/gerar_estado.py:197 |
| 1784 | O279 | ESPERA PALAVRA | Autoridade antiga retirada por corte posterior. | CORTES.md:1029 |
| 1795 | O286 | FECHAR | Ensaio separado do PostgreSQL do cliente. | bin/sombra.sh:72-74 |
| 1799 | O290 | FECHAR | Contadores e motivos derivados do retorno. | app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:309 |
| 1800 | O291 | FECHAR | Horário derivado e números retirados da prosa. | RELATO-ARQUIVO.md:1455 |
| 1822 | O313 | FECHAR | Medidor de interrupções integrado ao ESTADO. | bin/gerar_estado.py:218 |
| 1861 | Exceção de import tardio | FECHAR | P14 pousou pela saída existente, sem novo instrumento. | BACKLOG.md:1153 | [nao verificado]

O243 permanece parada por ordem expressa. A medição dos selos de host (BACKLOG.md:1550) tem escopo diferente do censo de testes individuais da O243. O item (d) já foi eliminado pela L-111 (app/chamados/juizes.py:2935). A lista ao DP e cadastro absorvem classes do item (b), e a lista de cadastro absorve o item (c1).

O279 exige nova decisão porque a função que seria reutilizada foi retirada por corte Ronald de 12/12 (app/docs/CORTES.md:1029). **Mantém o pedido O279 após a retirada do alarme antigo?**

Nenhuma obra independente abre deste grupo. As sondas e referências detalhadas foram enviadas ao agente principal.

## 01/01 15:56 · sessao da133010c6c1 · - · - · origem=Ronald (tmux)

- O269 — ESPERA !. A porta de retrato permanece e há leitor de pago pelo DiaPago (`ponto/services/dia_pago.py:478`, `ponto/services/autorizacao_he_periodo.py:150`). Comparação mensal pelo `q1_vigente_x_gravado`, dias monetários não individualizados no TXT (`folha/services/vigia_txt.py:187-192,207-267`).
- O270 — FATIA O280. Motor atual ainda exige mais de 360 minutos (`motor_calculo_v2.py:3712-3732`). Motor novo mede piso e indenização efetivos (`calculador/intrajornada.py:25-57,87-96`). Outubro: 15 dias, quatro pessoas (`BACKLOG.md:1775`).
- O275 — ESPERA PALAVRA. Corte de 20/11 restringe a escala semanal e exige aval próprio (`CORTES.md:981`). Feriado já possui cadastro no vínculo (`escala/models.py:1155-1184,1665-1695`).
- O287 — três itens absorvidos pela O280, conforme mapa de 29/12, teto de duas leituras e uma conferência, zero pendência antes do ! (`CORTES.md:3800`).
- O300 — FATIA O280. Feriados injetados já resolvem a consulta (`motor_calculo_v2.py:1087-1098`). Cadastro v3 alimentado em lote (`calculador/cadastro.py:27-84`).
- O304 — FATIA O280. Caminho antigo duplica tuplas (`calculador/alimentacao.py:258-346`). Novo deduplica pares e parcelas (`calculador/pontualidade.py:86-99`).
- O315 — JA FAZ. Três classes confirmadas no código e teste (`dia_decidido.py:218-244`, `relatorios/tests/test_palavra_do_dia.py:317-402`).
- O316.1 — JA FAZ, efeito restrito ao turno partido (`core/regua_cct.py:98-119`).
- O316.2 — FATIA O280. Teto fixo de 20 substituído pelo cadastro ou 5/10 (`CORTES.md:4640`), aplicado no novo (`calculador/pontualidade.py:148-152`).
- O316.3 — FATIA DIA/O280. Corte de 17/12 muda teto para aviso (`CORTES.md:1042`), implementado no novo (`calculador/dia_e_pares.py:37-45`). Motor atual ainda corta (`turnos.py:1487-1515`). Lista de 30 dias, sete na comp12 (`BACKLOG.md:2589`).
- O316.4 — JA FAZ, recusa pares de até 60 segundos (`turnos.py:124-138`).
- O316.5 — JA FAZ, abono integral só sem trabalho (`motor_calculo_v2.py:3073`, `CORTES.md:784`).

Sondas detalhadas enviadas à sessão principal. Produção atual [nao verificado].

## 01/01 15:56 · sessao 792c43c8eecf · - · - · origem=Ronald (tmux)

- O231 — JA FAZ. O vigia usa uma única medição e não fecha chamados (`app/ponto/management/commands/fechar_cobranca_com_lastro.py:40-78`).
- O282.1 — aprovação preservada por regra explícita P2 (`app/ponto/services/fechamento.py:728-730,1406-1430`). Invalidação exige esclarecimento da regra.
- O282.2 — JA FAZ. Restauração disponível pela revisão C13 (`app/ponto/services/par_relampago_na_lista.py:510-539`).
- O282.3 — ESPERA PALAVRA. Revisão automática separada da gaveta e registrada pelo corte (`app/docs/CORTES.md:4156`).
- O285 — OBRA, primeira candidata. Encaminhar `--lido` para ambas as fotos, preservando a comparação e a trava compartilhada (`bin/simular_folha.sh:73,97-98`).
- O292 — JA FAZ (`app/folha/porta_export.py:787-789`).
- O293 — FECHAR. Ausência de parcelas no carimbo permanece, sem dano demonstrado no dado de 17/12 (`app/docs/BACKLOG.md:1802`).
- O294 — LISTA AO DP, competência guardada (`app/docs/LEIS.md:161`).
- CARIMBO-POR-ORIGEM — ESPERA PALAVRA. Reabertura ainda omite carimbo (`app/ponto/services/fechamento.py:1690-1701`).
- GRAVADO-NAO-CARIMBA-A-REGUA — ESPERA PALAVRA. A lavra simultânea existe, mas o mensal continua sem campo próprio da régua (`app/ponto/services/fechamento.py:1460-1500`, `app/ponto/models.py:403-484`).

Consultas propostas e contrato do construtor enviados ao agente principal. Nenhuma consulta à produção foi executada.

## 01/01 15:55 · sessao 95dc461789c8 · - · - · origem=Ronald (tmux)

- **1817 O308 — JA FAZ.** Pouso 13/12 10:57, 15 vínculos conferidos às 11:00, zero erros. A tela distingue vínculo gravado da proposta de alteração (`app/templates/colaboradores/partials/_fase_12x36.html:8-18`; `app/colaboradores/tests/test_o308_a_reabertura_le_o_gravado.py:72-87`). A proposta permanece padrão deliberadamente. L-112, `app/docs/LEIS.md:162`. Consulta histórica de cliques [nao verificado].
- **1818 O309 — JA FAZ + LISTA AO DP.** Aviso permanente no ar desde 18/10 03:3x (`app/templates/core/config/aplicacoes.html:36-49`). Enquadramento sindical continua decisão do DP (`app/docs/LEIS.md:1012,1017,1059`). A seleção vigente hoje [nao verificado].
- **1819 O310 — JA FAZ.** Bloco fora das abas (`app/templates/colaboradores/partials/painel_colaborador.html:26`), Raio-X da Folha no ar 19/10 12:48, absorvido (`app/docs/BACKLOG.md:1828`, `app/folha/urls.py:46`). O Raio-X retirado em dezembro foi o da Central (`app/docs/LEIS.md:905`). Arquivo comum com PILULA-UMA-MEDIDA, `app/docs/CORTES.md:5032-5046`.
- **1829 L7-AJUDA — FECHAR.** Prosa ainda no template, porém sem dano medido e sem selo da L7 (`app/docs/LEIS-UI.md:77-85`, `app/templates/core/config/aplicacoes.html:36-49`). Cruzaria `core/regua_cct.py` com O280 (`app/docs/BACKLOG.md:3597`).
- **1830 EMPATES-SEM-VIGENCIA — ESPERA PALAVRA.** Divergência persiste (`app/core/services/aplicacao_convencao.py:51-64`, `app/core/regua_cct.py:277-293`). Em caso sintético, duas linhas ativas de mesmo nível, uma vigente, tela acusa um empate; juiz aplica uma CCT. Produção atual [nao medido]. Registro de 16/11 obriga censo antes de construir e precedência do ESPELHO-VERDADE (`app/docs/BACKLOG.md:1830,2921`; `app/docs/PROMPTS.md:2410`). Corte literal em CORTES.md [nao verificado]. Pergunta: **Usamos a competência selecionada como referência da vigência no contador de empate?** Teto proposto de uma volta, aviso pelo contador, sem alterações financeiras. Consulta encaminhada ao agente principal.

## 01/01 15:55 · sessao 81e6f79cc2c7 · - · - · origem=Ronald (tmux)

- **1815 O306 — JA FAZ.** Cura registrada no ar em 18/10. Pergunta #40209 declarara 13:00, plantara 01/10 às 08:00 (trilha 06/10 05:56:22); hoje o marco de outro motivo retorna `None`. API retorna sucesso após porta com recibo. 17/10: sete respostas perdidas, 18/10: 85 entram/21 saem. Smoke atual [nao verificado]. Saldo O317 foi destinado à porta/DP; alarme de passivo depende de zero. `app/chamados/juizes.py:631-669`, `app/api/views.py:2627-2639`, `app/config/crons.py:1917`, `app/docs/BACKLOG.md:1815,1835`. Cruza livro pelo vigia e API. Zero voltas; `!` para novo plantio em exportada.
- **1820 O311 — FECHAR.** Ida e volta aprovada #32184; recebimento nativo e cobrança efetiva [nao medido]. FCM envia, sem confirmação de recebimento identificada. Corte de 18/12 permite reabrir exclusivamente com caso real. `app/docs/BACKLOG.md:1820`, `app/docs/CORTES.md:1094`, `app/chamados/services/disputa_emissao.py:2065-2090`, `app/chamados/fcm_utils.py:90,108-113`. Zero voltas.
- **1837 O318-DIA-MISTO — JA FAZ.** #27329 em 29/09, antes oferecia 08:00 já validada, omitindo 12:00, 13:00, 17:00 aceitas. Agora projeção por marco e aviso individual, mesma guarda na API, fio e porta. Arquivada feita em 18/12. `app/chamados/services/declaracao_texto.py:468-545`, `app/chamados/services/fio.py:797-800`, `app/templates/chamados/partials/_card_atendimento.html:187-197`, `app/api/views.py:1083-1104`, `app/docs/BACKLOG.md:1837`. Impacto atual [nao medido]. Cruza API/livro/ESMERIL-V2. Zero voltas.
- **1842 A2 — FECHAR.** 16/11 sem construir porque chave sem leitor de produção. Unidade ainda carimba, lote preserva chave potencialmente velha. Medição de 18/10: 3.656/124.774 com chave e 8/8 que antes a perderam. `app/ponto/portas/celula.py:103-115,2072-2078`, `app/ponto/services/cartorio.py:2398-2421,2525-2528`. Corte LATERAIS-SEGUNDA-LEVA-1611 consta em `app/docs/PROMPTS.md:2410`, `app/docs/BACKLOG.md:1842,2921`; texto em CORTES.md [nao verificado]. Reabre se nascer leitor. Zero voltas.
- **1843 CARD-SEM-DIA — FECHAR.** Defeito latente: formulário mostra Enviar hora sem dia e porta recusa `sem_data`; correto aviso de supervisão. Em 13/12, 0/3.550. [nao medido] hoje. `app/chamados/services/declaracao_texto.py:338-341,502-508,537-547`, `app/docs/BACKLOG.md:1843`. Cruza projeção usada pela API. Zero voltas.
- **1844 API-CHAMADOS — JA FAZ.** Fechada 13/12; consulta filtra pela vitalidade, POST recusa morta com 404 ou erro com 400. `app/chamados/services/janela_colab.py:93-105`, `app/chamados/services/pergunta_no_app.py:72-92`, `app/api/views.py:1027-1041,2609-2639`. Impacto no cliente [nao medido]. Cruza API/livro/ESMERIL-V2. Zero voltas.

Consultas exatas e campos foram enviados ao agente principal. Todas as consultas são propostas, sem execução.

## 01/01 15:55 · sessao 20544f8a648a · - · - · origem=Ronald (tmux)

- O140-FURO-COMPOSTO — JA FAZ, absorvida em 18/12. Composição integral comprovada em `app/ponto/services/fechamento.py:120-128,430-445`, com teto pelo encerramento do turno em `:453-510`. Selo sintético soma 2 faltas, 15,33h, 3 abonos e 23,33h em `app/ponto/tests/test_composicao_de_fatias_e_total.py:71-99`.
- FURO-APURADO-FALSO — ESPERA ! para setembro. Medida 17/12: outubro 0 dias, setembro 14 dias/3 colaboradores (`app/docs/BACKLOG.md:1848`). O backfill existente altera exclusivamente NULL, portanto não corrige o False já lavrado (`app/ponto/services/dia_pago.py:709-739`). Guardada setembro pela `app/docs/LEIS.md:161`. Dezembro/janeiro [nao medido].
- REGUA-DO-PERIODO — LISTA AO DP, encerrada sem pouso em 23/12. Novembro 1 colaborador, outubro/dezembro 0, TXT 0 (`app/docs/BACKLOG.md:1838`). Espelho já apura por fatia (`app/ponto/services/espelho.py:1250-1262`), mas esmeril e vigia ainda usam vínculo do fim (`app/ponto/services/esmeril_espelho.py:181-225`, `app/ponto/management/commands/vigiar_motor_autoridade.py:47-57`). Exportação desde novembro consome feriado classificado no mensal (`app/folha/export.py:448-455`).
- TELA-MENOR-QUE-O-GRAVADO — JA FAZ; 19/10, 9 colaboradores e 269,57h (`app/docs/BACKLOG.md:1839`). A tela consome `folha_manda` (`app/ponto/services/espelho.py:1402-1408`), que lê `fechamento_lido` (`app/relatorios/cartao_pela_celula.py:59-75`); o escritor incorpora adicionais (`app/ponto/services/fechamento.py:1264-1270`).
- O320 — JA FAZ, 36 dias com zero marcos faltantes. Pauta DP por dono, sem chamado ao colaborador (`app/ponto/services/pautas_dos_discordantes.py:46-98,147-219`, `app/ponto/management/commands/pautas_discordantes.py:54-120`). Corte de 19/10, item 9, `app/docs/PROMPTS.md:1276`.
- O322 — JA FAZ ambas as metades. Dois dias/1 colaborador em 19/10. Dois portões consultam `afastado_na_batida`; C4 lista furo sem ausência que o cubra (`app/ponto/services/cartorio.py:1582-1604,2092-2110,2161-2172`, `app/escala/services/cadastro_realidade.py:700-755`). Corte 19/10 item 10, `app/docs/PROMPTS.md:1276`.
- BO-CARTAO-ESTRELA — FECHAR, sem prova atual. Em 29/08 col1128 saída 06:32 com estrela e 9h03 somadas; col1102 mesma saída sem estrela. Cartão lê a ata (`app/relatorios/cartao_pela_celula.py:277-295`), PDF lê sobra e pago (`app/relatorios/pdf_espelho.py:592-620`). Só volta com caso real (`app/docs/CORTES.md:1094`).

Sondas exatas e casos sintéticos encaminhados ao agente principal. Alterações novas em `fechamento.py` cruzariam O280 e ESMERIL-V2 (`app/docs/BACKLOG.md:1951,1967`). Nenhuma construção aberta por estes sete itens.

## 01/01 15:52 · sessao ee528fef6148 · AEJ-GERADOR · construtor · origem=Code

RESUMO: achado | proximo: sessão rodar RED e mutantes | onde: app/ponto/services/triagem_batida.py:647

Apliquei exatamente `x_1_troca.patch`. Os seis hashes resultantes coincidem com o anexo. [nao verificado]

### Teto

Medido por `git diff --numstat HEAD~1`.

| Categoria | Entraram | Teto |
|---|---:|---:|
| Produto | 200 | 200 |
| Testes | 318 | 320 | [nao verificado]

Maior linha da peça com 190 colunas. Sintaxe e paridade das APIs conferidas estaticamente.

### Decisões

- D-1. Retorno da duração do livro e do par erro/duração. `app/ponto/livro_marcacao.py:25`
- D-2. Desconto nas quatro leituras do relógio. `app/api/views.py:530`, `app/api/views_core.py:508`, `app/ponto/services/triagem_batida.py:128,645`
- D-3. Prazo da confirmação calculado no ramo de entrada. `app/ponto/services/triagem_batida.py:646`
- D-4. Normalização do zero para texto. `app/ponto/livro_marcacao.py:32`
- D-5. Ordem das recusas preservada. `app/api/views_core.py:403-438`

**Ressalva:** a linha 647 estabelece o prazo antes da consulta de duplicidade da linha 689. Se a confirmação reutilizar uma batida anterior, o prazo será calculado pela hora da tentativa. A ocorrência desse caso está [nao verificado]. Mantive a troca literal solicitada.

### RED-CERTO

| Conferência | Mutante a executar |
|---|---|
| Zero numérico e textual — `test_livro_da_marcacao.py:126` | Restaurar a leitura do valor cru sem normalização. |
| Hora nas APIs e navegador — `test_livro_da_marcacao.py:139` | Restaurar a captura antecipada ou retirar o desconto do livro. |
| Confirmação aos 299 segundos — `test_livro_da_marcacao.py:196` | Restaurar a escrita do prazo na visão. |

O vigia da manhã também lê a chegada e a hora interpretada em `app/ponto/livro_marcacao.py:69-77`.

Diff entregue na cópia, sem commit. Suíte, RED e morte dos mutantes [nao verificado], reservados à sessão certificadora. [nao verificado]

## 01/01 15:50 · sessao a0388770dc34 · ENTRADA-LOTE39-0101 · leitura · origem=Code

RESUMO: achado | proximo: nenhuma | onde: app/ponto/views.py:1324

**Alcance.** O arquivo `x_1_linhas.md` não estava na cópia. Usei o anexo da mensagem. O BACKLOG está em `app/docs/BACKLOG.md`. Hash conferível, implantação atual e incidência em dezembro/janeiro [nao verificado]. Nenhuma consulta de produção ou suíte executada.

**Convenção das sondas.** Todas são propostas de leitura, sem execução.

- Para cada empresa `e` em `Empresa.objects.filter(ativa=True,em_rollout=True)` e `(m,a)` em `[(12,2026),(1,2027)]`, usar `ini,fim=janela_competencia(e,m,a)`. O corte é cadastral. `app/colaboradores/models.py:40`, `app/folha/export.py:51`.
- `C=CelulaDia.objects.filter(colaborador__empresa=e,data__range=(ini,fim))`; `P=PerguntaDisputa.objects.filter(colaborador__empresa=e,data_evento__range=(ini,fim),conversa=False)`; `F=FechamentoMensal.objects.filter(colaborador__empresa=e,mes=m,ano=a)`; `D=DiaPago.objects.filter(colaborador__empresa=e,mes=m,ano=a,tipo='dia',versao='motor')`. Campos conferidos em `app/escala/models.py:1978`, `app/chamados/models.py:3051`, `app/ponto/models.py:320` e `:410`.
- `N(S)` conta colaboradores distintos e pares distintos `(colaborador_id,dia)`. Para aberta, excluir `competencia_fechada_para_celula(e.pk,m,a,cid)` e separar competências trancadas por `competencia_trancada(e.pk,m,a)`. `app/folha/export.py:772`, `app/ponto/services/fechamento.py:1862`.
- Impactos atuais de todas as sondas [nao medido]. Casos sintéticos demonstram comportamento do código. Teto dos itens cumpridos ou fechados: zero voltas. Alterações futuras seguem L-009, L-094, L-092 e L-113. `app/docs/LEIS.md:67`, `:114`, `:127`, `:160`.

## Leitura dos 20 registros

- **1697 — O246.** Arquivada sem prova, 18/12. O aceite atual passa por `checar_declaracao` e `declarar_dia`, com rollback se recusado. O caso antigo col951, 24/09, quatro perguntas e nenhuma folga, tem porta hoje. Residual validado que acusa vai para Cadastro x Realidade. Em 10/10, 112 dias/60 pessoas, 103 aceitos, nove vetados. Sonda `N((p.colaborador_id,p.data_evento) for p in P if p.estado==p.VALIDADA and p.resposta_colab=='FOLGA_CONTESTA' and not o_dia_ja_e_folga(p.colaborador,p.data_evento))`, separar pelo resultado de `checar_declaracao`. Lista ao admin. Cruza o vigia do fio. Reabertura somente com caso real, conforme `app/docs/CORTES.md:1094`. `app/chamados/services/validacao.py:520`, `:584`, `app/chamados/services/vigia_fio.py:109`, `app/docs/BACKLOG.md:1697`.
- **1698 — O247.** Fechada 12/10. A porta aceita janela opcional e exclui retratadas. Os três consumidores migraram. B5-j exige zero universos crus e limita copiadores a oito. Medida de 12/10: órfãs 463→440. Exemplo sintético, entrada retratada em 10/12 às 08h, antigo universo podia abrir um turno, atual exclui a marca. Sonda por colaborador, diferença dos dias `t.data_turno` com `t.aberto` entre `parear_turnos(Batida.objects.filter(colaborador=c))` e `parear_turnos(batidas_apuraveis(c))`, recortada à janela. Dívida futura de geometria pertence à DIA. L-025. `app/ponto/turnos.py:3126`, `app/ponto/utils_turno_orfao.py:28`, `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/ponto/services/triagem_batida.py:172`, `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:206`.
- **1703 — O252(1). ACHADO.** O botão consulta o juiz, mas usa somente `travas_aprovacao`. Exemplo sintético: demissão em 07/12 às 17h, oito horas gravadas, zero turnos abertos e nenhuma trava de âncora. Juiz responde `fora/rescisao_modulo_proprio`; botão pode aprovar. O corte de 12/10 manda ficar fora. Medida histórica: 524/993 discordantes, 352 passavam indevidamente, 95 rescisões; às 16h40, 28 contas vazias liberáveis e 53 com turno aberto. Sonda `I=classificar_export(e,m,a,fechamentos=F.filter(status='aberto'))`; comparar `not trava_do_grupo(i['travas_aprovacao'])` com `i['status']=='entra' and not set(i['travas_aprovacao'])&{'turno_aberto','sem_ancora_12x36'}`; repetir modo selecionado com `IGNORA_NO_SELECIONADO`. Contar pessoas por motivo, dias causais de furo por `motivos_retencao_celula(...,com_dias=True)`; carimbo mensal sem dia próprio. Cruza **livro dos toques**, `app/ponto/views.py`. Teto a definir após medida. `app/folha/export.py:1016`, `:1061`, `app/ponto/views.py:1324`, `:1389`, `app/ponto/services/fechamento.py:1647`, `app/docs/BACKLOG.md:1703`.
- **1703 — O252(2).** Carimbo do TXT conforme: quem entra, dispensada conta vazia, preservadas demais travas. Corte 12/10 às 18h50, 157/202 carimbáveis. Sonda sobre `I`, contar os `entra` cujas travas restantes após retirar `conta_vazia` sejam vazias. Dias não se aplicam ao carimbo mensal. `app/folha/views.py:269`, `app/docs/CORTES.md:755`.
- **1705 — O254 A/B.** A matriz tem leitor, teste e pendentes vazios. B executa L-033: furo somente de pausa não retém. Em 12/10, 58 pessoas-competência liberadas, 545 dias. Sondas `len(PENDENTES_BATIDA)` e a de O259(2). Registro em comum com PIRAMIDE; cálculo futuro com O280. `app/core/contratos_estruturais.py:381`, `app/core/juizes.py:1305`, `app/folha/export.py:1409`, `app/docs/BACKLOG.md:1705`.
- **1706 — O257.** Absorvida por K6/K9. TXT vigente e holerite publicado da própria pessoa são julgados pelas autoridades atuais. As três funções de `gerar_celulas` leem delas. Medida histórica de 24/10: sete triplas, zero mudança de janela. Sonda sobre C inteira, comparar `(ini,fim,m,a) in _competencias_exportadas(e.pk,c.colaborador_id)` com `competencia_fechada_para_celula(e.pk,m,a,c.colaborador_id)`; `N` das divergências. Cruzamento PIRAMIDE, `app/core/juizes.py:354`. `app/folha/export.py:731`, `:772`, `app/ponto/management/commands/gerar_celulas.py:137`, `:194`, `:219`, `app/docs/CORTES.md:782`, `:783`.
- **1707 — O258(1).** No ar desde 13/10, DIFF zero. `flip_auto` pergunta `dia_encerrado`. Caso do teste: 15/06, entrada 19h, às 06h de 16/06 ainda aberto; regra antiga encerrava pela data, atual responde falso. Sonda `N((c.colaborador_id,c.data) for c in C if dia_encerrado(c.colaborador,c.data,agora=t)!=(c.data<timezone.localdate(t)))`. Cruza DIA, `turnos.py`. `app/ponto/services/flip_auto.py:292`, `app/ponto/tests/test_juiz_dia_encerrado.py:99`, `app/docs/CORTES.md:758`.
- **1707 — O258(2–3).** Par completo no ar desde 27/10, ambas as portas consultam o juiz. Teste de 20/07: marcas 07h,12h,12h01,12h03,13h,19h; às 18h zero candidato, no dia seguinte às 12h um. Sonda `N((c.pk,d) for c in Colaborador.objects.filter(empresa=e) for d,_ in varrer_pares_embutidos(c,fim,(fim-ini).days,agora=t) if ini<=d<=fim)`; candidatos são sinais ao admin. Os demais crons saíram da varredura e as duas listas do contrato zeraram. Sonda estrutural `len(JUIZES_POR_VARREDURA),len(PENDENTES_CHAMADO)`. `app/ponto/management/commands/detectar_par_relampago.py:169`, `:240`, `app/ponto/tests/test_par_relampago_pelo_turno.py:55`, `app/config/crons.py:2201`, `app/core/contratos_estruturais.py:265`.
- **1708 — O259(1–2).** Fechada 13/10. PAR declarado em `MotorBase.calcular_periodo`; troca pelo v3 pertence à O280. A retenção isenta a pausa pela L-033, com baixa pela L-118. Em 13/10, zero barrados somente pela pausa, 580 dias isentos. Sonda `folha.services.vigia_pausa.censo(empresas=[e],competencias=[(m,a)])`, conferir `barrados_so_por_pausa` e `dias_retidos_que_sao_pausa`. Para pessoas/dias, cruzar os `celula_id` retornados por `motivos_retencao_celula(...,com_dias=True)` com `nao_retem_pela_pausa(c)`. `app/core/juizes.py:1227`, `:1279`, `app/folha/services/vigia_pausa.py:100`, `app/docs/LEIS.md:83`, `:141`.
- **1709 — O260.** Corrigida na origem. Isento e janela colapsada devolvem `([],[])`. Em 12/10, 90 retornos malformados, 14 isentos e 298/312 janelas colapsadas. Sonda para cada `f in F`: verificar `isinstance(r,tuple) and len(r)==2`, com `r=motivos_retencao_celula(f.colaborador,ini,fim,com_dias=True)`. Contar pessoas com retorno inválido; janela colapsada tem zero dias. `app/folha/export.py:1454`, `:1510`, `app/docs/BACKLOG.md:1709`.
- **1710 — LINHA-X-BADGE.** Fechada, carimbo da régua por dia e vigia existentes. Caso col418, 22/08: 9,05h contra 5,92h. Comp.10 zerada em outubro; 72 casos da 09 entregues tinham dona O269. Sonda `r=folha.porta_export.medir(e,m,a)`; pessoas distintas em `r['linha_x_badge_divergentes']`; dias de trabalhadas em `N((x['colab'],x['dia']) for x in r['espelho_x_dia_pago'])`. Para noturnas/atraso, agrupar `D` dessas pessoas por `versao_motor`; dias causais exatos [nao verificado]. L-095/L-099. `app/ponto/services/dia_pago.py:357`, `app/folha/porta_export.py:260`, `:288`, `:744`.
- **1713 — O261 fases 1–3.** Fechada 24/10, registrado zero fio morto. Medida de origem 12/10: 94 pessoas, 133 dias; 73 de hoje, três sem emissão e 57 com pergunta morta. O vigia atual distingue porta viva, cadastro, ausência pendente, admin e DP. Sonda `r=censo(empresas=[e],agora=t,limite=10**9)`; `N(C.filter(pk__in=r['celulas_do_fio_morto']).values_list('colaborador_id','data'))`; estratificar pelas `classes_do_fio_morto` e `P.via_resolucao`. Complementar `censo_alcance(competencia=(m,a),agora=t)` e contar `(x[1],x[2])` dos `alcance_dias` com `x[4]=='sem_porta'`. Reparos somente pelas portas. Cruza livro, `vigiar_fio_morto.py`. L-039/L-061/L-110. `app/chamados/services/vigia_fio.py:296`, `:423`, `:524`, `app/docs/CORTES.md:760`.
- **1714 — BO-FERIADO(1–4).** Arquivada feita em 18/12. Os 11 colaboradores de 12/10 eram cadastro. Porta de alterar vínculo e reavaliar ausência existe, exige `!` para nova alteração. Sonda de efeito `N((ch.colaborador_id,d) for ch,d in espurios(universo(e.pk)) if ini<=d<=fim)`, cruzar vínculo vigente, `trabalha_em_feriado` e `posto.opera_em_feriado`; divergência cadastral vai ao DP. Sem caso atual comprovado. `app/chamados/services/feriado_reavaliar.py:15`, `:24`, `app/escala/models.py:1164`, `app/colaboradores/services/vinculo.py:977`, `app/docs/BACKLOG.md:1714`.
- **1721 — BO-B.** Curas autorizadas feitas. Caso col349, 07/10, 07h02–12h59 e entrada 13h53 sem saída: antes zero, regra 357 min. Origem 1.305 dias/268 pessoas/56.293 min. Há casos residuais na bateria, destinados à O280 e DIA. Sonda `N((d.colaborador_id,d.data) for d in D if abs(d.minutos_realizados-60*d.horas_trabalhadas)>10)`, somar diferença em minutos, estratificar ZERO/ATE_PREVISTO e confrontar `realizado_do_dia`. Divergência bruta não prova dano. Motor v2 exige `!`. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:18`, `:166`, `app/ponto/tests/test_o280_bateria_da_lei.py:3338`, `app/docs/CORTES.md:784`.
- **1725 — VARREDURA A/B/C/D.** Lista de juízes por varredura vazia. A virou vigia; B migrou para evento, porta ou prazo; C e D ganharam delegação de prazo. O registro de cada saída está em `app/config/crons.py:2201-2331`. Sonda estrutural `len(JUIZES_POR_VARREDURA)`; pessoas/dias não se aplicam a esse contador. Para o resíduo D+7, `N((u.colaborador_id,d) for u in Ausencia.objects.filter(colaborador__empresa=e,status='aguardando_documento',prazo_documento__lt=hoje).exclude(tipo='ferias') for d in dias_da_ausencia(u.tipo,u.data,u.data_fim,ini,fim))`. Vencimento vai ao DP. Variação de prazo entre empresas [nao verificado]. `app/ponto/models.py:792`, `app/ponto/services/ausencia.py:1452`, `app/docs/LEIS.md:129`.
- **1726(1) — E1.** Migração feita e contrato verde. Ressalva: sem geradora, `vinculo_do_dia` escolhe o mais recente, enquanto `vinculo_que_cobre` admite ambiguidade. Exemplo sintético, 25/12 às 08h, dois vínculos inativos com vigência sobreposta, inícios 01/10 e 01/11: primeiro juiz escolhe 01/11, segundo devolve `ambiguo`. Sonda `N((c.colaborador_id,c.data) for c in C if not c.escala_geradora_id and vinculo_que_cobre(c.colaborador_id,c.data)[1]=='ambiguo' and vinculo_do_dia_carregado(c.colaborador_id,c.data) is not None)`. Lista de inconsistências já existe. Dano atual [nao verificado]. `app/escala/alimentacao.py:305`, `app/escala/folgas.py:674`, `app/escala/services/vinculos_inconsistentes.py:16`, `app/docs/CORTES.md:791`.
- **1726(2–3) — E2 e K6/Folha.** E2 usa `vinculo_cobre_a_data`; sonda por C com geradora, comparar `_outro_vinculo_cobre(c.escala_geradora,c.data)` com existência de outro vínculo aceito pelo juiz. K6 cumprido, sonda O257. Quanto ao TXT sem tranca, O121 teve F1 no ar e restante encerrado. Sonda por C inteira, `motivo_que_barra_ato_humano(c.colaborador,c.data)`, separar TXT vigente, holerite e tranca. Corte 21/12, teto três voltas, `!` limitado ao ato individual; legado genérico protegido. `app/ponto/management/commands/gerar_celulas.py:271`, `app/docs/CORTES.md:794`, `:1225-1240`, `app/docs/BACKLOG.md:1419-1421`.
- **1726(4–5).** Escritor de chamado C7 tem teste e idempotência; sonda `trilha_x_banco()['chamados']`, consultar `ChamadoColaborador` por esses PKs, contar com `dia_do_fato`. Os dois selos por efeito existem: `vigia_pareador_celula.censo(m,a,empresas=[e])['casos']` e `vigia_ausencia_veredito.censo(empresas=[e])['casos']`; contar pares pelos dias da janela. Futuro desvio do pareador segue DIA. `app/core/contratos_estruturais.py:501`, `app/chamados/services/vigia_loop.py:102`, `app/ponto/services/vigia_pareador_celula.py:42`, `app/ponto/services/vigia_ausencia_veredito.py:30`.
- **1727 — E6-NONE.** Feita 24/10, R1 312 (92/74/146). Sem vínculo é CADASTRO. Sonda `N((c.colaborador_id,c.data) for c in C if cadastro_do_dia_carregado(c.colaborador_id,c.data)['sem_vinculo_no_dia'])`. Saída existente é lista do cadastro. `app/ponto/supra_juiz.py:195`, `:244`, `app/ponto/management/commands/e6_oraculo.py:92`, `app/docs/BACKLOG.md:1727`.
- **1728 — GRADE-E1.** Feita, arquivada. As duas grades leem a juíza. Caso histórico col309, comp.09, previsto onde a juíza calava. Sonda anterior, trocando a chave por `sem_vinculo_em_dia_de_trabalho`. Revisão cadastral pela porta. `app/escala/utils.py:1083`, `:1447`, `app/ponto/supra_juiz.py:244`.
- **1731 — AUSÊNCIA X VEREDITO.** Curada 25/10, falta decidida evita `nunca_bateu`, L-039. Oito casos de origem; frota dez, quatro em exportada. Sonda `vigia_ausencia_veredito.censo(empresas=[e])['casos']`, recortar competência e contar pares. Exportadas para DP e eventual `!`. `app/ponto/services/cartorio.py:1480`, `:1537`, `app/ponto/services/vigia_ausencia_veredito.py:30`.
- **1736 — CONCORDE B.** Fechada 24/10. De 255 dias/66 pessoas, 183/44 para cadastro. Sonda `N((c.colaborador_id,c.data) for c in C.filter(veredito='concorde') if (c.ata or {}).get('n_missing',0)>0 and (c.ata or {}).get('minutos_realizados',0)>0 and cadastro_do_dia_carregado(c.colaborador_id,c.data)['folga_nao_definida'])`. Lista do admin já contempla dono CADASTRO. `app/ponto/management/commands/e6_oraculo.py:77`, `:104`, `app/docs/BACKLOG.md:1736`.
- **1738 — VIVA-DELEGA.** Arquivada feita. Caso col549, 14h40, capturou divergência temporal. `.viva` delega, SQL é pré-filtro abrangente. Sonda `N((p.colaborador_id,p.data_evento) for p in P.exclude(PerguntaDisputa.q_vivas()) if pergunta_viva(p))`; esperado zero. Cobrança e escritor refinam pelo juiz; eventual novo leitor divergente pertence à PIRAMIDE/ESMERIL. `app/chamados/models.py:4266`, `:4317`, `app/chamados/services/cobranca.py:238`, `app/ponto/services/veredito_celula.py:215`.
- **1744 — CÉLULA SEM VEREDITO (a/b).** Cancelada. Os 25 dias sem veredito e os 14 após demissão eram colaboradores de teste; frota real zero em 24/10. Sondas `N((c.colaborador_id,c.data) for c in C.filter(veredito__isnull=True) if dia_encerrado(c.colaborador,c.data,agora=t))` e `N((c.colaborador_id,c.data) for c in C if c.colaborador.data_demissao and c.data>c.colaborador.data_demissao)`. `app/docs/BACKLOG.md:1744`, `app/escala/models.py:2069`, `app/ponto/turnos.py:2135`.

## Fecho

| BACKLOG | Item | Saída | Motivo | Prova |
|---|---|---|---|---|
| 1697 | O246 | LISTA AO DP | Passivo cadastral, reentrada somente com prova | `app/docs/CORTES.md:1094` |
| 1698 | O247 | JA FAZ | Universo e tripwire existentes | `app/ponto/turnos.py:3126` |
| 1703 | 1 | FATIA DE LIVRO DOS TOQUES | Botão ainda admite fora do TXT; medir | `app/ponto/views.py:1324` |
| 1703 | 2 | JA FAZ | Carimbo conforme ao juiz | `app/folha/views.py:269` |
| 1705 | A | JA FAZ | Matriz ganhou leitor | `app/core/contratos_estruturais.py:381` |
| 1705 | B | JA FAZ | Pausa isolada não retém | `app/folha/export.py:1409` |
| 1706 | O257 | JA FAZ | K6 e K9 absorveram | `app/folha/export.py:772` |
| 1707 | 1 | JA FAZ | Fato encerrado rege flip | `app/ponto/services/flip_auto.py:292` |
| 1707 | 2 | JA FAZ | Par completo rege ambas as portas | `app/ponto/management/commands/detectar_par_relampago.py:240` |
| 1707 | 3 | JA FAZ | Varredura e pendentes zerados | `app/core/contratos_estruturais.py:265` |
| 1708 | 1 | JA FAZ | Juiz do par declarado; sucessor O280 | `app/core/juizes.py:1227` |
| 1708 | 2 | JA FAZ | Isenção e contador da pausa | `app/folha/services/vigia_pausa.py:100` |
| 1709 | O260 | JA FAZ | Retorno com dois elementos | `app/folha/export.py:1454` |
| 1710 | Linha/badge | JA FAZ | Régua lavrada e contador | `app/ponto/services/dia_pago.py:357` |
| 1713 | Fase 1 | JA FAZ | Censo pela autoridade | `app/chamados/services/vigia_fio.py:296` |
| 1713 | Fase 2 | JA FAZ | Portas e donos identificados | `app/chamados/services/vigia_fio.py:423` |
| 1713 | Fase 3 | JA FAZ | Vigia de alcance existente | `app/chamados/services/vigia_fio.py:524` |
| 1714 | 1 | LISTA AO DP | Divergência de vínculo mensurável | `app/chamados/services/feriado_reavaliar.py:24` |
| 1714 | 2 | LISTA AO DP | Cadastro é dono | `app/docs/LEIS.md:124` |
| 1714 | 3 | JA FAZ | Porta existente; novo apply exige ! | `app/colaboradores/services/vinculo.py:977` |
| 1714 | 4 | FECHAR | Registro arquivado feito | `app/docs/BACKLOG.md:1714` |
| 1721 | BO-B | FATIA DE O280 | Resíduos de cálculo na bateria | `app/ponto/tests/test_o280_bateria_da_lei.py:3338` |
| 1725 | A | JA FAZ | Vigias declarados | `app/config/crons.py:2201` |
| 1725 | B | JA FAZ | Eventos e portas migrados | `app/config/crons.py:2201` |
| 1725 | C | JA FAZ | Prazo delegado | `app/config/crons.py:2271` |
| 1725 | D | JA FAZ | Prazo gravado e decisão do DP | `app/ponto/services/ausencia.py:1452` |
| 1726 | 1 | LISTA AO DP | Ambiguidade cadastral sem dano atual medido | `app/escala/folgas.py:674` |
| 1726 | 2 | JA FAZ | Cobertura centralizada | `app/escala/alimentacao.py:221` |
| 1726 | 3 Folha | JA FAZ | Ato individual pela O121 | `app/docs/CORTES.md:1225` |
| 1726 | 3 K6 | JA FAZ | TXT vigente é autoridade | `app/folha/export.py:731` |
| 1726 | 4 | JA FAZ | C7 com teste e idempotência | `app/core/contratos_estruturais.py:501` |
| 1726 | 5 par 1 | JA FAZ | Vigia de pareamento existe | `app/ponto/services/vigia_pareador_celula.py:42` |
| 1726 | 5 par 2 | JA FAZ | Vigia de ausência existe | `app/ponto/services/vigia_ausencia_veredito.py:30` |
| 1727 | E6 | JA FAZ | Vínculo ausente vira cadastro | `app/ponto/supra_juiz.py:244` |
| 1728 | Grade | JA FAZ | Leitura da juíza | `app/escala/utils.py:1083` |
| 1731 | Contador | JA FAZ | Falta decidida e vigia | `app/ponto/services/cartorio.py:1537` |
| 1736 | Concorde | LISTA AO DP | Folga indefinida é cadastro | `app/ponto/management/commands/e6_oraculo.py:104` |
| 1738 | Viva | JA FAZ | Property delegada | `app/chamados/models.py:4328` |
| 1744 | a | FECHAR | Caso de teste | `app/docs/BACKLOG.md:1744` |
| 1744 | b | FECHAR | Caso de teste após desligamento | `app/docs/BACKLOG.md:1744` |

**Cortes vigentes.** DIA congelada em 29/12, 14 locais do motor e três do fechamento aguardam v3; seis aguardam outra palavra. PIRAMIDE reabriu mapa e guarda, P4 segue fechada. O280 fatias 11/12 liberadas somente para contrato em papel em 01/01. Pergunta para eventual retomada desses resíduos: Ronald libera sua construção após a medida de dezembro e janeiro, sim ou não? `app/docs/CORTES.md:3748`, `:4693`, `:5087-5101`.

**Nenhuma obra independente abre.** O achado prioritário é O252(1), ainda sem medida atual e cruzando arquivo do livro dos toques. O próximo passo é a sonda de divergência do botão, antes de qualquer construtor. `CLAUDE.md:259-279`, `app/ponto/views.py:1324`.

_3018 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
