# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 09:31** · publicado em **12/12/2026 09:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 09:31 · sessao f14ab98b9198 · LIMPEZA-1-1212-0850 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certifica a suite e Opus verifica | onde: bin/tests/test_mapa_juizes.sh:53

Retirei os 22 arquivos autorizados. Antes de cada exclusão, repeti a busca em `bin/`, `app/` e `.claude/skills`. O chamador executável encontrado era o serviço do fabricante, retirado antes do script. O selo do replay copia arquivos por glob e executa `suite_impacto.py`. `bin/hasner-fabricante.service:14`, `bin/tests/test_suite_impacto.py:94`, `bin/tests/test_suite_impacto.py:125`

### Apagados e grep final

As linhas dos arquivos apagados referem-se à base. A coluna do grep conta ocorrências do nome completo nos três diretórios.

| Arquivo apagado | Grep final |
|---|---|
| `bin/aplicar_o263_comp10.py:2` | 0 |
| `bin/censo_folha.py:2` | 0 |
| `bin/converter_baixa.py:16` | 1 em `app/docs/RELATO-ARQUIVO.md:16435` |
| `bin/diff_o119_frota.py:1` | 0 |
| `bin/diff_o124_frota.py:75` | 0 |
| `bin/gate_cobranca.sh:76` | 5 em docs, incluindo `app/docs/TICKETS.md:2` e `app/docs/RELATO-ARQUIVO.md:1498` |
| `bin/pista_lock.sh:14` | 2 em `app/docs/RELATO.md:5375` e `app/docs/RELATO-ARQUIVO.md:39289` |
| `bin/r3_turno_aberto_alcanca.py:2` | 0 |
| `bin/rejulgar_o118_col221.py:1` | 1 em `app/docs/BACKLOG.md:2226` |
| `bin/relavrar_o118_col221.py:1` | 0 |
| `bin/relavrar_o119_col221.py:1` | 0 |
| `bin/relavrar_o120_col221_09.py:1` | 0 |
| `bin/remedir_congelados_placar_e.py:1` | 0 |
| `bin/restore_badge_linha_09_10.py:24` | 3 em `app/docs/BACKLOG.md:2663`, `app/docs/RELATO-ARQUIVO.md:42716` e `app/docs/RELATO-ARQUIVO.md:57740` |
| `bin/reverter_o122.sh:2` | 3 em `app/docs/BACKLOG.md:1644`, `app/docs/RELATO-ARQUIVO.md:29625` e `app/docs/RELATO-ARQUIVO.md:30246` |
| `bin/snapshot_badge_linha_09_10.py:39` | 0 |
| `bin/snapshot_o118_col221.py:13` | 0 |
| `bin/txt_antes_badge_linha.py:31` | 3 em `app/docs/RELATO-ARQUIVO.md:42685`, `app/docs/RELATO-ARQUIVO.md:42718` e `app/docs/RELATO-ARQUIVO.md:45091` |
| `bin/suite_impacto_replay.py:2` | 0 |
| `bin/hasner-fabricante.timer:8` | 6 em docs, incluindo `app/docs/ARVORE-NAO-COMMITADA.md:65` e `app/docs/TICKETS.md:1267` |
| `bin/hasner-fabricante.service:14` | 4 em `app/docs/ARVORE-NAO-COMMITADA.md:64`, `:65`, `:123` e `:249` |
| `bin/fabricante.sh:21` | 32 em docs, incluindo `app/docs/TICKETS.md:595`, `app/docs/RELATO.md:75` e `app/docs/FABRICANTE.md:79` |

A busca sem extensão também encontrou o nome do CSV do censo e o módulo Python do gate, que continua importado pelo selo. `app/docs/ARVORE-NAO-COMMITADA.md:296`, `app/core/tests/test_gate_cobranca.py:13`

### Alterados

- Retirei a leitura da Fábrica, o título, o marcador `%s` e o argumento correspondente. `bin/gerar_estado.py:192`, `bin/gerar_estado.py:328`, `bin/gerar_estado.py:380`
- A trava A vazia conserva o diagnóstico e a contagem de presas. Retirei a indicação de cura pelo fabricante e a leitura que calculava os itens livres. `bin/esteira.sh:71`
- A proveniência do gate passou a indicar uma fotografia histórica. Os marcadores `INICIO` e `FIM` foram preservados. `app/core/gate_cobranca.py:18`, `app/core/gate_cobranca.py:19`, `app/core/gate_cobranca.py:95`
- Atualizei a frase do prompt e as quatro referências históricas à execução do fabricante. `bin/fabricante_prompt.md:3`, `bin/tests/test_trava_teste.sh:65`, `app/core/tests/test_no_relato_tem_secao_pinada.py:13`, `app/core/tests/test_selo_pronta_nao_e_residuo.py:121`, `app/core/esteira_vigia.py:251`
- Acrescentei o caso ao selo que já renderiza o ESTADO e confere os contadores na saída. `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`

### Provas

- **RED na base:** a geração retornou `0` e o caso novo retornou `1` ao encontrar `## Fabrica`. **Na cópia:** geração e caso retornaram `0`, com as duas linhas de contadores esperadas. O ensaio usou saída e log sintético em memória. `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`
- **Mutantes em memória:** restaurar só o título fez a asserção falhar. Restaurar só o argumento da Fábrica fez a interpolação rejeitar o argumento extra. Restaurar só o `%s` fez a interpolação falhar por falta de argumento. `bin/gerar_estado.py:328`, `bin/gerar_estado.py:377`, `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`
- **Execução direta verde:** `bin/tests/test_smoke_lancadores.sh:65` (2 casos), `bin/tests/test_recursos_sourced.sh:107` e `bin/tests/test_relato_guarda_pedido_de_patch.sh:361` (4 mutantes rejeitados). **RED preexistente reproduzido:** o selo do mapa retornou `1` pela ausência de `dia_aberto_descontada_a_sobra`. O gerador do mapa fica. `bin/tests/test_mapa_juizes.sh:53`, `app/core/juizes.py:221`, `bin/gerar_mapa_juizes.py:66`
- **Ensaios com fixtures em memória:** passaram trava da suíte, delegação ao RELATO, artefatos de estado e painel. Passaram também 10 casos do gate, 5 de seção pinada e 19 de prontidão, com `unittest` no lugar de `django.test.SimpleTestCase` onde necessário. `bin/tests/test_trava_teste.sh:141`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:88`, `bin/tests/test_artefato_de_estado.sh:171`, `bin/tests/test_painel_e_do_code.sh:28`, `app/core/tests/test_gate_cobranca.py:41`, `app/core/tests/test_no_relato_tem_secao_pinada.py:43`, `app/core/tests/test_selo_pronta_nao_e_residuo.py:25`

**Sem prova integral:** suite, bateria do replay, selo de recusa rodado do início ao fim e os demais testes que exigem fixtures em disco, Git de teste, Django ou serviços do host. Produção, logs, unidades instaladas e crontab efetivo ficam `[nao verificado]`. `bin/tests/test_suite_impacto.py:60`, `bin/tests/test_recusa_estado.sh:219`, `bin/tests/test_raia_declarada_no_estado.sh:48`

**Leitores preservados:** API e HAIKU pela lavra, placar pelo seletor e pelo log histórico, medidor pela pausa e pela memória do vigia. `app/config/crons.py:313`, `app/api/views_mensageria.py:322`, `mensageria/nucleo/ferramentas.py:395`, `bin/censo_registro.py:43`, `bin/trava_a_vazia.sh:21`, `bin/fabrica_estado.py:26`, `bin/fabrica_estado.py:46`

`LEI-AKITA: origem=brief.md:21 e limpeza_1_1212_0850.txt:1, testemunha=ESTADO renderizado em bin/gerar_estado.py:398, RED=bin/tests/test_recusa_estado.sh:236, quem-mais-le=app/api/views_mensageria.py:322 e bin/censo_registro.py:43, juizes novos=0, padrao=n/a (instrumento)`

## 12/12 09:16 · sessao deb8d1ce5e19 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: c5 na copia, rebase no main pos-comboio | onde: app/ponto/motor_calculo_v2.py:2836

# TOLERANCIA-SEM-LEITOR — conferência do aval 2045, item (2)

**Veredito: CONFERE com a cópia examinada.** O dia necessário já existe no fluxo mensal, inclusive no caminho que interrompeu o c4. A ampliação por regra cobre os repasses identificados sem exigir juiz novo. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2740-2742,2795-2806,2836`.

A ancestralidade Git permanece [nao verificado].

## 1. Conferência do PAREI do c4

**Sim. A chamada existe exatamente como relatada.** `app/ponto/motor_calculo_v2.py:2836`

```python
_pc = self.calcular_periodo(_e_a, _s_a, _itv_a)
```

O caminho principal já passa `dia_jornada=data_jornada`. O crédito dos pares fechados de turno aberto omite o argumento. `app/ponto/motor_calculo_v2.py:2740-2741,2836`.

**O juiz é o de turno.** A cadeia efetivamente utilizada é:

| Etapa | Arquivo:linha |
|---|---|
| Autoridade declarada `turnos_do_colab` | `app/core/juizes.py:216` |
| Porta para batidas já carregadas `turnos_de_batidas` | `app/ponto/turnos.py:1526-1544` |
| Decisão do dia em `_data_do_turno`, publicada por `_mk` | `app/ponto/turnos.py:255,292-330` |
| Motor recebe os turnos e monta o mapa por entrada | `app/ponto/motor_calculo_v2.py:956-984,2597-2600` |
| Resolução mensal, inclusive herança e virada | `app/ponto/motor_calculo_v2.py:2661-2690` |
| Publicação do dia por período | `app/ponto/motor_calculo_v2.py:2742` |
| Agrupamento dos abertos e recuperação de `_d_a` | `app/ponto/motor_calculo_v2.py:2795-2803` |
| Seleção dos turnos do juiz com `t.data_turno == _d_a` | `app/ponto/motor_calculo_v2.py:2804-2806` |

Portanto, em `:2836`, a alimentação disponível é **`dia_jornada=_d_a`**. O laço já descartou `_d_a is None` e selecionou os turnos correspondentes. `app/ponto/motor_calculo_v2.py:2801-2806,2823-2836`.

## 2. Censo pela regra

Nas tabelas seguintes, **M** significa `app/ponto/motor_calculo_v2.py`.

“Dinheiro” indica possibilidade de alteração pelo caminho do código. Ocorrência e valores efetivos em produção são [nao verificado].

### 2.1. Repasses e consumidores de pontualidade

| Arquivo:linha | Leitura ou chamada atual | Origem disponível | Dinheiro |
|---|---|---|---|
| M:2836 | `calcular_periodo` sem dia | `_d_a`, já conferido em M:2801-2806 | Indireto, conforme ressalva abaixo |
| M:3601 | Comercial chama `_julgar_pontualidade` sem dia | `dia_jornada` de M:3501, `dia_par` de M:3560 | Sim |
| M:3859 | 12x36 com escala chama `_julgar_pontualidade` sem dia | `dia_jornada` de M:3848-3849 | Sim |
| M:2255 | Assinatura de `_julgar_pontualidade` não recebe dia | Dois chamadores acima | Transporte |
| M:2296 | `_md(e.date())` | Dia recebido pela assinatura | Sim, escolhe os marcos |
| M:2335-2340 | `combine(e.date(), hora_prev)` | Mesmo dia | Sim, determina o desvio de entrada |
| M:2361-2365 | Recupera novamente o dia por `_dia_do_turno_do_par` | Dia mensal já recebido | Sim, tolerância e identificação da volta |
| M:2440-2447 | Reconstrói o início previsto pela hora e data civil | Dia recebido e juiz de cruzamento | Sim, saída antecipada |
| M:2456-2458 | `localizar(entrada).date()` no turno sem cruzamento | Mesmo dia | Sim, saída antecipada |
| M:2462-2464 | `pontas_no_motor` recebe o dia recuperado em M:2361 | Dia mensal recebido | Sim |
| M:2466-2467 | `aplicar_tolerancia` recebe tolerância pronta, sem `dia_jornada` | Mesmo dia | Repasse isolado neutro para a tolerância já fornecida |

A consulta de tolerância usa a convenção aplicável ao dia de início da jornada. O cálculo das pontas também consulta os marcos desse dia. `app/core/regua_cct.py:389-411`, `app/ponto/tolerancia.py:24-30,48-63,74-78`.

O juiz existente para determinar o avanço da saída prevista é `turno_cruza_meia_noite`. `app/escala/servico_jornada.py:104-111`.

**Ressalva de dinheiro em M:2836.** O crédito aproveita trabalhado, minutos fora da janela, base de HE e respectiva saída. Descarta a pontualidade individual do par. O teto ainda zera atraso e antecipada do dia aberto. Repassar o dia exclusivamente à pontualidade não altera diretamente esse crédito. Uma mudança na janela que alimenta aqueles minutos pode alterá-lo. M:2784-2792,2837-2852,1244-1247.

### 2.2. Outros consumidores que ainda usam o instante civil

O censo por regra encontra **seis chamadas adicionais** relacionadas a previsto, intrajornada e limite de HE. M:3074,3144,3149,3283,3541,3579-3580.

| Arquivo:linha | Chamada atual | Dia disponível | Dinheiro |
|---|---|---|---|
| M:3074 | `_intra_minima(e, duracao)` | `dia_jornada` de M:3042 | Sim, intrajornada indenizada |
| M:3144 | `_jornada_do_dia(e)` | `dia_par` de M:3105 | Sim, previsto e HE |
| M:3149 | `_limite_com_suprimido(..., e)` | `dia_par` de M:3105 | Sim, limite da HE |
| M:3283 | `_intra_minima(localizar(p_atual.saida), ...)` | `dia` do agrupamento de M:3238,3249,3253-3256 | Sim, intra do Partido |
| M:3541 | `_intra_minima(e, ...)` | `dia_jornada` de M:3501 | Sim, intra do Comercial |
| M:3579-3580 | `_limite_com_suprimido(..., e)` | `dia_par` de M:3560 | Sim no par avulso. A HE ordinária mensal é recalculada |

Os consumidores internos que transformam esses instantes em data civil são `_previsto_do_dia` e `_intervalo_descontado_no_dia`. Ambos já aceitam uma data diretamente. M:1385,1471.

As cadeias são `_intra_minima → _previsto_do_dia`, `_jornada_do_dia → _previsto_do_dia` e `_limite_com_suprimido → _intervalo_descontado_no_dia`. M:2064,1431,2042.

No Comercial, o mensal zera a HE individual e a recalcula pelo dia publicado. A indenização de intrajornada permanece relevante para o resultado. M:3620-3634,3703-3707,370-377. [nao verificado]

### 2.3. Janela de HE e diferença entre o dia do mapa e o dia publicado [nao verificado]

**Achado importante para o rebase.** A janela já consulta o juiz, mas recebe a resposta geométrica do mapa original. Essa resposta pode diferir da jornada publicada após herança ou virada. M:1025-1040,1705,2661-2690. [nao verificado]

| Arquivo:linha | Caminho | Origem disponível | Dinheiro |
|---|---|---|---|
| M:3051-3052 | Janela do 12x36 | `dia_jornada` de M:3042 | Sim |
| M:3195-3196 | Janela do Partido | `dia_jornada` de M:3186 | Sim |
| M:3510-3511 | Janela do Comercial | `dia_jornada` de M:3501 | Sim |
| M:3854-3855 | Entrada efetiva do 12x36 com escala | `dia_jornada` de M:3848 | Sim, pela pontualidade |
| M:1951,1861,1913 | Chamadas de `_janela_do_dia` | Dia recebido dos caminhos anteriores | Transporte com efeito potencial |
| M:1705-1723,1733 | Dia, marcos e distâncias da janela | Mapa geométrico já existente ou jornada recebida | Sim |
| M:1755-1774 | L-084 do dia inteiro | Mapa e turnos do juiz | Sim, pode desativar a janela |
| M:1816-1823 | Extra declarada e autorização | Dia selecionado pela janela | Sim |

A diferença entre mapa geométrico e jornada publicada aparece expressamente nos testes da cópia. `app/ponto/tests/test_ramo2_heranca_vao.py:251-272,466-477`.

Esses pontos precisam ser reconciliados com a PAR e a INTERVALO no rebase, considerando a precedência do comboio. `x_leis.txt:1,5-6`.

### 2.4. Origem, degradações existentes e chamadas já alimentadas

| Arquivo:linha | Situação verificada |
|---|---|
| M:612,645-650 | A ata ainda enumera datas civis para procurar células. O mapa do juiz já é disponibilizado em M:2603-2605. Pode alterar a montagem dos períodos. |
| M:718-721 | O filtro da ata consulta o mapa, com data civil quando falta a chave. |
| M:1038-1040 | `_dia_do_turno_do_par` consulta o mapa e devolve data civil quando falta resposta. |
| M:2235 | O relato L-084 lê diretamente o mapa bruto. Pode divergir do dia publicado. É campo de relato. | [nao verificado]
| M:2249-2250 | `aplicar_tolerancia` já aceita dia, mas ainda possui recurso à data civil da referência quando não recebe tolerância nem encontra dia. |
| M:2661,2686-2689 | A origem mensal contém recurso à data civil e regra de herança preexistentes. |
| M:2740-2741,3836-3837,3848-3849 | Caminho principal, Plantão e delegação do 12x36 com escala já encaminham o argumento. |
| M:3105,3153-3154,3560 | Feriado e tolerância de HE do 12x36 já usam `dia_par`. |
| M:3324,3364-3372,3432-3435,3458 | Partido já usa o dia agrupado para marcos e tolerância. |
| M:3689,3703-3707 | Comercial mensal já usa o dia agrupado. |
| M:3010,3481,3805 | Os três caminhos do teto já recebem o mapa da jornada. |

A própria catraca da cópia classifica as derivações civis relativas a jornada e separa as leituras físicas legítimas do relógio, como o cálculo noturno e a carga de batidas. `app/ponto/tests/test_contract_no_batida_date.py:330-345`.

### 2.5. Chamadores avulsos de teste [nao verificado]

O censo estático encontrou **45 chamadas diretas de teste a `calcular_periodo` sem o argumento**, distribuídas nestes arquivos sob `app/ponto/tests/`. [nao verificado]

| Arquivo | Linhas |
|---|---|
| `test_12x36_atraso_pela_autoridade.py` | 56, 61, 66, 70, 74 |
| `test_12x36_com_escala_noturna.py` | 41, 53, 66 |
| `test_a6_12x36_tolerancia.py` | 33 |
| `test_antecipada_intervalo_12x36.py` | 53, 59, 65, 70, 79 |
| `test_feriado_um_juiz.py` | 217, 847, 876, 964, 989 |
| `test_l084_vence_o_t8.py` | 65, 173 |
| `test_motor_escala_marcos_do_dia.py` | 31 |
| `test_noturno_desconta_intervalo.py` | 195, 198 |
| `test_o271_pontualidade_no_comercial.py` | 60, 175 |
| `test_plantao_he_8a_hora.py` | 38 |
| `test_plantao_he_distribuicao.py` | 27 |
| `test_premarcacao_sem_marcos.py` | 123, 158, 296, 494 |
| `test_ramo2b_c2_base_da_he.py` | 285, 414, 457, 498 |
| `test_ramo2b_c2h_saida.py` | 88, 245 |
| `test_ramo2b_c2l_red_motor.py` | 81, 174 |
| `test_ramo2b_c2t_motor.py` | 31 |
| `test_ramo2b_c2u_escopo.py` | 33, 46 |
| `test_ramo2b_c2x_janela.py` | 47 |
| `test_ramo2b_motor_reds.py` | 76 |

Há testes que alimentam explicitamente o mapa do juiz e outros que constroem o motor avulso. A origem disponível precisa ser respeitada conforme cada cenário. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:409-414`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54-61`.

Há ainda três substituições de `_julgar_pontualidade` por funções que aceitam argumentos posicionais, sem `**kwargs`. O repasse por keyword pode quebrá-las. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:493`, `app/ponto/tests/test_ramo2b_c2h_saida.py:87,244`.

## 3. Exige juiz novo ou default fora do juiz?

**Não para os repasses mensais identificados.** Há `data_jornada`, `_d_a`, `dia_jornada`, `dia_par` ou `dia` agrupado nas respectivas origens. M:2740-2742,2801-2806,3042,3105,3253-3256,3501,3560,3848.

A ressalva é que **a cópia já contém degradações civis antigas**. Não é possível afirmar que toda jornada publicada corresponde sempre a uma resposta positiva do juiz geométrico. M:718-721,1038-1040,2249-2250,2661,2689. [nao verificado]

O c5 pode transportar a resposta disponível sem inventar uma regra adicional. Criar outro `or e.date()`, presumir uma véspera ou introduzir um novo default de tolerância contrariaria o item (2). `x_aval.txt:1`, `app/core/regua_cct.py:401-411`.

## 4. Competência exportada

**Nenhuma das chamadas censadas grava diretamente uma competência exportada.** As rubricas calculadas pelo motor chegam ao escritor de fechamento. `app/ponto/services/fechamento.py:413-418,1187-1193,1237-1243`.

- A única chave ativa de `GUARDA_COMPETENCIA` é **09/2026**. A competência 10 consta apenas no comentário de retirada. `app/ponto/services/fechamento.py:39-53`.
- A guarda exige competência cadastrada e empresa exportadora. `app/ponto/services/fechamento.py:1866-1878`.
- A escrita exclui empresas guardadas e reconfirma a proteção dentro da transação. `app/ponto/services/fechamento.py:747-749,829-831,1079-1087,1100-1104`.
- A leitura ordinária recupera o gravado. `calcular_devido=True` admite derivação em memória. `app/ponto/services/fechamento.py:647-651,766-779`.

**Não há garantia geral de imutabilidade de toda competência exportada apenas por essa guarda.** O escritor possui tratamento específico para exportadas fora da guarda. `app/ponto/services/fechamento.py:674-685,728-739`.

Empresas efetivamente exportadoras, diferenças monetárias e alcance em produção são [nao verificado].

**Achado lateral fora do motor.** O fechamento chama `atraso_por_dia(resultado.periodos)`, cujo leitor ainda agrupa pela data civil da entrada. Pode afetar o abatimento de créditos. Fica registrado separadamente do aval do motor. `app/ponto/services/fechamento.py:1237-1240`, `app/ponto/services/credito_parcial.py:73-101`.

## 5. Pouso depois do comboio [nao verificado]

A não ancestralidade de `66685c2ad` em relação a `0cf69a849` foi informada no enunciado. A confirmação independente é **[nao verificado]**. A cópia não contém repositório Git e a consulta de ancestralidade retornou código 128 [nao verificado].

Para o c5:

1. Construir sobre os trabalhos c1+c2 preservados na cópia. O c4 declara parada sem alterações. `x_r_c4.md:1-5`.
2. Aguardar o pouso do comboio e fazer rebase sobre o main pós-comboio. `x_leis.txt:5-6`. [nao verificado]
3. Reconciliar especialmente janela, pontualidade, crédito do aberto, intrajornada e limites de HE. M:1705-1733,2255-2467,2836,3074,3144-3149,3283,3541,3579-3580.
4. Reconferir as caracterizações de B-I28 e as catracas de derivação civil. A cópia ainda registra a caracterização de 11 minutos de HE na releitura e uma ocorrência de cadastro versus realidade. `app/ponto/tests/test_o280_bateria_da_lei.py:5227-5254`, `app/core/tests/test_medida_turno_do_par.py:290-297`, `x_leis.txt:1`.

Conflitos efetivos do rebase e resultado das suítes são [nao verificado].

---

**VEREDITO FINAL: CONFERE — PAR-E-TOLERANCIA-1012-2045, item (2).** O PAREI de `:2836` está confirmado e coberto pelo aval por regra. Nenhum dos repasses mensais exige juiz novo. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2740-2742,2801-2806,2836`.

Leitura estática realizada. Nenhuma edição, execução de suíte, consulta ao banco ou alteração de competência. Resultados de execução e produção [nao verificado]. [nao verificado]

## 12/12 09:12 · sessao 524128403aa4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: rebasear c5 sobre o main pos-comboio e refazer o censo | onde: app/ponto/motor_calculo_v2.py:2836

1. **A chamada descrita por c4 existe.** Em `app/ponto/motor_calculo_v2.py:2836`, o crédito dos pares fechados chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem passar `dia_jornada`. Na vizinhança, o agrupamento usa `_d_a` em `app/ponto/motor_calculo_v2.py:2801`; o dia vem do mapa preenchido com `data_jornada` em `app/ponto/motor_calculo_v2.py:2740-2742`. Esse mapa recebe o dia do juiz? **[nao verificado]** — o código mostra que `data_jornada` é passado e guardado, mas o trecho não identifica quem o julgou. O anexo c4 também aponta `_d_a` como dia disponível (`x_r_c4.md`, sem numeração de linha fornecida).

2. **Censo das chamadas de produção que precisam do dia e não o recebem nessa chamada:** encontrei uma: `app/ponto/motor_calculo_v2.py:2836`. O dia pode vir de `_d_a`, já disponível no agrupamento (`app/ponto/motor_calculo_v2.py:2801`), mas a chamada não o repassa. Passar o dia pode mudar o cálculo de dinheiro: `_julgar_pontualidade` consulta tolerância pelo dia em `app/ponto/motor_calculo_v2.py:2361-2365`, e o método calcula atraso e saída antecipada do período (`app/ponto/motor_calculo_v2.py:2255-2256`). A quantia efetivamente alterada neste caso: **[nao verificado]**.

   A chamada principal já passa `dia_jornada=data_jornada` (`app/ponto/motor_calculo_v2.py:2740-2742`). As chamadas em `app/ponto/motor_calculo_v2.py:3836-3837` e `:3849` também repassam o argumento recebido. Os chamadores de `_julgar_pontualidade` em `:3601` e `:3859` não recebem `dia_jornada` como argumento; o método resolve o dia internamente em `:2361`. Se essa resolução coincide com o dia julgado pelo juiz em todos os casos: **[nao verificado]**. As chamadas diretas nos testes não são chamadas de produção pelo juiz (`app/ponto/tests/test_o271_pontualidade_no_comercial.py:60`; `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56`).

3. **Juiz novo ou default fora do juiz:** não é necessário criar juiz novo para repassar o `_d_a` disponível em `:2836` (`app/ponto/motor_calculo_v2.py:2801`). Se os chamadores `:3601` e `:3859` exigirem uma fonte de dia além da resolução interna em `:2361`, se essa fonte seria juiz novo ou default: **[nao verificado]**. O aval proíbe ambos (`x_aval.txt`, sem numeração de linha fornecida).

4. **Competência exportada:** não encontrei chamada do motor em `ponto/services/fechamento.py` nos trechos do censo; a guarda de competências exportadas existe nesse serviço (`app/ponto/services/fechamento.py:39`, `:747-769`). Se alguma execução específica dessas chamadas alcançaria uma competência exportada: **[nao verificado]**.

5. **Ancestralidade e c5:** o dado fornecido afirma que `66685c2ad` não é ancestral de `0cf69a849` (`x_aval.txt`, sem numeração de linha fornecida). Não consegui confirmar pelo Git: esta cópia não expõe diretório `.git` (`git rev-parse` falhou: não é repositório). Para c5, o anexo determina pousar após o comboio e rebasear sobre o main pós-comboio (`x_leis.txt`, BLOCO-1012-1942, item 1; `x_aval.txt`, item 2). Se há mais passos de integração além desse rebase: **[nao verificado]**.

**Veredito: DIVERGE no item 2.** A chamada `:2836` existe e omite o dia disponível em `_d_a`; o aval inclui explicitamente essa linha, mas c4 parou antes de alterá-la (`app/ponto/motor_calculo_v2.py:2801`, `:2836`; `x_r_c4.md`, sem numeração de linha fornecida).

## 12/12 09:12 · sessao 71ece716bdc7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: conferir ancestralidade e rebase no repositorio com historico | onde: app/ponto/motor_calculo_v2.py:2836

1. **A chamada existe como descrita:** o crédito dos pares fechados de turno aberto chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem `dia_jornada`. O laço já dispõe de `_d_a` e seleciona turnos do juiz com `t.data_turno == _d_a`. Há uma ressalva: `_d_a` vem do dia atribuído ao período aberto, e esse dia pode ter vindo do mapa do juiz, de herança entre períodos ou do fallback civil existente; não é demonstrável que **todo** `_d_a` tenha sido exclusivamente respondido pelo juiz. O juiz de turno usado pelo motor é `ponto.turnos.turnos_de_batidas`, acessado por `_turnos_do_juiz`. [motor:956](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:956), [motor:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661), [motor:2795](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2795).

2. **Censo das chamadas de produção do motor que ainda não propagam explicitamente o dia:**

   | Chamada ou leitor | Origem disponível e efeito |
   |---|---|
   | [motor:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) `calcular_periodo` | `_d_a` está disponível, com a ressalva de origem acima. O dia pode alterar feriado e pontualidade no cálculo do par; nesse crédito, porém, o código copia do resultado minutos trabalhados, fora da janela e base de HE, não os campos de atraso e feriado. Efeito financeiro concreto da passagem de `_d_a` nesse caminho: **[nao verificado]**. [motor:2833](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2833), [motor:2845](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2845), [motor:3560](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3560). |
   | [motor:3601](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3601) e [motor:3859](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3859) `_julgar_pontualidade` | Os dois chamadores recebem `dia_jornada`, mas não o repassam; a assinatura também não o aceita. Marcos e tolerância podem alterar atraso e saída antecipada, portanto dinheiro. [motor:2255](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2255), [motor:2296](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2296), [motor:2469](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2469). |
   | [motor:2466](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2466) `aplicar_tolerancia` | Não passa `dia_jornada`; `dia_pontualidade` está disponível após leitura do mapa do juiz com fallback civil. A tolerância já é passada pronta, então acrescentar apenas o argumento não muda essa consulta de tolerância. A acusação de cadastro continua lendo o mapa diretamente; efeito financeiro adicional da passagem isolada: **[nao verificado]**. [motor:2361](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2361), [motor:2235](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2235), [motor:2247](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2247). |

   Além das chamadas, o leitor de marcos usa `e.date()` em [motor:2296](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2296); há também montagem de marcos por data civil em [motor:2335](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2335) e [motor:2443](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2443). Sua correção precisa respeitar a geometria do turno; o efeito concreto em dinheiro é **[nao verificado]**.

   Para delimitar o censo: o caminho mensal principal já passa `data_jornada` em [motor:2740](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2740), as delegações em [motor:3836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3836) e [motor:3849](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3849) propagam o argumento recebido, e o turno partido já passa `dia` em [motor:3370](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3370). Chamadas avulsas de teste também existem sem argumento, por exemplo [teste Comercial:60](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_o271_pontualidade_no_comercial.py:60) e [teste 12x36:56](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56); nelas, a existência de dia previamente julgado depende da preparação do teste. [nao verificado]

3. **Juiz novo ou default novo:** não identifiquei necessidade demonstrada para transportar as variáveis já disponíveis. Contudo, o código já possui fallback civil quando falta chave no mapa; a leitura não prova que todos os caminhos avulsos disponham de resposta do juiz. Não se deve introduzir outro default para preencher essa lacuna. [motor:1025](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1025), [motor:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661).

4. **Competência exportada:** a guarda da cópia inclui setembro de 2026 e condiciona o bloqueio de escrita à competência e às empresas guardadas. Nenhuma alteração ou recálculo foi executado nesta conferência; se uma futura execução alcançaria dados exportados, isso depende do escopo e dos dados de produção. **[nao verificado]** [fechamento:39](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/services/fechamento.py:39), [fechamento:747](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/services/fechamento.py:747).

5. **Comboio:** o enunciado informa que `66685c2ad` não é ancestral de `0cf69a849`; a cópia fornecida não contém metadados Git, então não pude verificar essa relação nem identificar os commits ou conflitos concretos. **[nao verificado]** Para o c5 pousar depois do comboio, será necessário rebasear seu trabalho sobre o main pós-comboio, ou integrar as histórias por merge se esse for o procedimento adotado, e então conferir o resultado. **[nao verificado]**

**Veredito: [nao verificado].** O aval cobre expressamente `:2836` segundo o texto fornecido, e a chamada existe no vivo; falta verificar a ancestralidade e a integração pós-comboio para afirmar **CONFERE**. A leitura não demonstrou uma divergência que justifique declarar **DIVERGE**. Nenhum arquivo foi criado, alterado ou apagado. **[nao verificado]**

## 12/12 09:10 · sessao 0fe1fad76b96 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: rebasear c5 sobre o main pos-comboio e repetir o censo antes do pouso | onde: app/ponto/motor_calculo_v2.py:2836

**1. A parada da c4 confere.** A chamada `self.calcular_periodo(_e_a, _s_a, _itv_a)` existe exatamente na linha 2836, sem `dia_jornada`. `_d_a` já está disponível. Vem do dia atribuído ao período aberto, e os pares candidatos ao crédito são extraídos de turnos cujo `t.data_turno == _d_a`. O motor obtém esses turnos por `MotorBase._turnos_do_juiz` → `ponto.turnos.turnos_de_batidas` → `parear_turnos`. É `_data_do_turno`, em `app/ponto/turnos.py`, que decide o `data_turno` gravado por `_mk`. A porta pública da mesma família é `dia_do_turno_da_batida`. [app/ponto/motor_calculo_v2.py:2798] [app/ponto/motor_calculo_v2.py:2801] [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:956] [app/ponto/turnos.py:1526] [app/ponto/turnos.py:255] [app/ponto/turnos.py:325] [app/ponto/turnos.py:3077]

**2. Censo pela regra.** No mensal, `data_jornada` parte do mapa do juiz, passa pela resolução de herança e virada, chega a `calcular_periodo` e fica no mapa por período. A tabela distingue esse dia resolvido da releitura do mapa pela entrada crua e das escolhas diretas pela data civil. O efeito financeiro abaixo é o que o caminho permite pelo código. A incidência e o valor em produção ficam [nao verificado]. [app/ponto/motor_calculo_v2.py:2654] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/motor_calculo_v2.py:2685] [app/ponto/motor_calculo_v2.py:2740]

| Local | Dia disponível e efeito de repassá-lo |
|---|---|
| **Crédito do aberto — `calcular_periodo`** | `_d_a` já julgado. Só acrescentar o argumento hoje pode mudar o feriado ou a HE calculados no par temporário, cujas rubricas são descartadas. O crédito copia trabalhado, fora da janela e base de HE. Se a janela também consumir `_d_a`, esses valores podem mudar. [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:2845] [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3560] |
| **Comercial e 12x36 com escala — `_julgar_pontualidade`** | Ambos recebem `dia_jornada` em `calcular_periodo` e o perdem na chamada. A assinatura em `:2255` precisa recebê-lo. Com os leitores internos ligados a esse dia, podem mudar atraso e saída antecipada. No par temporário de `:2836`, essas duas rubricas ficam fora do crédito. [app/ponto/motor_calculo_v2.py:2255] [app/ponto/motor_calculo_v2.py:3501] [app/ponto/motor_calculo_v2.py:3601] [app/ponto/motor_calculo_v2.py:3848] [app/ponto/motor_calculo_v2.py:3859] [app/ponto/motor_calculo_v2.py:2845] |
| **Pontualidade — célula, data dos marcos e tolerância** | `:2296` busca a célula por `e.date()`. `:2336` ancora a entrada prevista nessa data. `:2444`, `:2446` e `:2456` deduzem a data da saída prevista pela entrada civil. O mesmo `dia_jornada` deve alimentar a célula e ancorar os marcos, com a saída no dia seguinte quando o turno cruza. `:2361` relê a geometria pela entrada, com queda civil, e alimenta a tolerância, o reconhecimento da volta do intervalo e as pontas. Tudo isso pode mudar descontos. [app/ponto/motor_calculo_v2.py:2296] [app/ponto/motor_calculo_v2.py:2336] [app/ponto/motor_calculo_v2.py:2361] [app/ponto/motor_calculo_v2.py:2444] [app/ponto/motor_calculo_v2.py:2456] [app/ponto/motor_calculo_v2.py:2462] [app/ponto/motor_calculo_v2.py:2469] |
| **Pontualidade — `aplicar_tolerancia`** | `:2466` já recebe a régua montada em `:2362`. Passar também o dia, sozinho, não troca essa régua. `:2235` ignora o argumento `dia_jornada` ao publicar a acusação e relê o mapa. Isso muda o dia do diagnóstico, sem alterar os minutos devolvidos nesse ramo. `:2249–2250` já aceitam o dia explícito quando precisam buscar a régua, mas recorrem à data civil sem dia e sem chave. Nesse caminho a troca pode mudar o desconto. [app/ponto/motor_calculo_v2.py:2235] [app/ponto/motor_calculo_v2.py:2249] [app/ponto/motor_calculo_v2.py:2362] [app/ponto/motor_calculo_v2.py:2466] |
| **Janela de HE — 12x36, Partido, Comercial e releitura do 12x36 com escala** | `_janela_do_par` em `:3051`, `:3195` e `:3510`, e `_entrada_efetiva` em `:3854`, deixam de repassar o `dia_jornada` disponível. A perda atravessa `:1951` e `:1861`. `_saida_efetiva` tem a mesma leitura quando chamada sem `_j`; no caminho normal recebe o resultado de `:1951`. Em `:1705` a janela relê o mapa pela entrada; `:1755` faz outra leitura para selecionar os turnos da L-084. Havendo `data_jornada` ou `_d_a`, o dia pode mudar célula, autorização, recorte, trabalhado, noturno e base da HE. [app/ponto/motor_calculo_v2.py:3051] [app/ponto/motor_calculo_v2.py:3195] [app/ponto/motor_calculo_v2.py:3510] [app/ponto/motor_calculo_v2.py:3854] [app/ponto/motor_calculo_v2.py:1951] [app/ponto/motor_calculo_v2.py:1861] [app/ponto/motor_calculo_v2.py:1913] [app/ponto/motor_calculo_v2.py:1705] [app/ponto/motor_calculo_v2.py:1755] [app/ponto/motor_calculo_v2.py:1816] |
| **Intrajornada mínima** | 12x36 `:3074` e Comercial `:3541` passam a entrada efetiva `e`, cuja data civil vira chave para o previsto. O dia viria do argumento `dia_jornada`. No Partido, `:3283` passa a saída civil mesmo tendo `dia` no laço e `_t_saida.data_turno` no turno que confirmou a pausa. Pode mudar a indenização. [app/ponto/motor_calculo_v2.py:3074] [app/ponto/motor_calculo_v2.py:3541] [app/ponto/motor_calculo_v2.py:3253] [app/ponto/motor_calculo_v2.py:3271] [app/ponto/motor_calculo_v2.py:3283] [app/ponto/motor_calculo_v2.py:2064] [app/ponto/motor_calculo_v2.py:1385] |
| **Limite de HE por par** | 12x36 usa `e` para `_jornada_do_dia` e `_limite_com_suprimido`, embora já tenha `dia_par`. Comercial também usa `e` para `_limite_com_suprimido`. Pode mudar a HE por par. No Comercial, o mensal zera essa HE e a recompõe por `dia`, já com o dia da jornada. [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3144] [app/ponto/motor_calculo_v2.py:3149] [app/ponto/motor_calculo_v2.py:3560] [app/ponto/motor_calculo_v2.py:3579] [app/ponto/motor_calculo_v2.py:1471] [app/ponto/motor_calculo_v2.py:3625] [app/ponto/motor_calculo_v2.py:3706] |
| **Montagem pela ata e atribuição mensal — cobertura parcial do mapa** | `:612` enumera datas civis para localizar células e chamar `periodos_do_dia` em `:650`; `_dia_juiz_para_marco` já está disponível nesse caminho mensal. `:720–721` usam o mapa quando há chave e caem na data civil quando falta. `:2661` faz o mesmo na atribuição principal, antes de herança e virada. Esses pontos podem mudar os pares, o dia ou a competência que recebe os minutos. `:504`, por sua vez, usa datas civis para delimitar a busca de dados, com margem nas duas bordas. [app/ponto/motor_calculo_v2.py:504] [app/ponto/motor_calculo_v2.py:612] [app/ponto/motor_calculo_v2.py:645] [app/ponto/motor_calculo_v2.py:720] [app/ponto/motor_calculo_v2.py:2603] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/motor_calculo_v2.py:2711] |

As passagens de `calcular_periodo` em `:2740`, `:3836` e `:3849` já carregam ou encaminham o argumento. Os leitores de feriado por par em `:3105` e `:3560` já o preferem quando presente. A Zona 5 do Partido e o calculador em `regras.py` já passam `dia_jornada` a `aplicar_tolerancia`. O teto mensal e a correção de pontas O73 já recebem o mapa do dia da jornada. [app/ponto/motor_calculo_v2.py:2740] [app/ponto/motor_calculo_v2.py:3836] [app/ponto/motor_calculo_v2.py:3849] [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3560] [app/ponto/motor_calculo_v2.py:3370] [app/ponto/calculador/regras.py:276] [app/ponto/motor_calculo_v2.py:2983] [app/ponto/motor_calculo_v2.py:3010]

**3. Juiz novo ou default.** Os repasses do mensal têm fonte no julgamento existente. Onde a chave falta, o dia julgado não está demonstrado pelo mapa atual. Isso inclui chamadas avulsas como as dos testes de Comercial e 12x36. Elas precisam receber o dia de quem tem o contexto do turno para exercitar esse contrato. `:1040`, `:2250`, `:720–721` e `:2661` registram quedas civis existentes. O aval permite levar a resposta do juiz e veda usar essas quedas como solução para alimentar um leitor sem resposta. [app/ponto/motor_calculo_v2.py:973] [app/ponto/motor_calculo_v2.py:1040] [app/ponto/motor_calculo_v2.py:2250] [app/ponto/motor_calculo_v2.py:720] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/tests/test_o271_pontualidade_no_comercial.py:60] [app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56] [x_aval.txt:1] [nao verificado]

**4. Competência exportada.** Há alcance indireto de escrita. O fechamento chama o cálculo mensal por fatia e persiste trabalhado, HE, pontualidade e intra. A `GUARDA_COMPETENCIA` da cópia lista **09/2026** e pula, antes da apuração de escrita, as empresas que exportaram essa competência. Há reconfirmação antes da gravação. Uma exportada fora da lista pode seguir pelo escritor com trilha e Pauta DP. Portanto, a guarda existente protege o recorte listado e, sozinha, não prova que um recálculo geral respeitaria o veto do aval. Competências, empresas e valores efetivamente atingidos em produção ficam [nao verificado]. [app/ponto/services/fechamento.py:39] [app/ponto/services/fechamento.py:413] [app/ponto/services/fechamento.py:747] [app/ponto/services/fechamento.py:829] [app/ponto/services/fechamento.py:1079] [app/ponto/services/fechamento.py:1385] [app/ponto/services/fechamento.py:1521] [app/ponto/services/fechamento.py:1874] [x_aval.txt:1]

**5. Pouso da c5.** Pela premissa fornecida, `66685c2ad` deixou de ser ancestral de `0cf69a849`. A cópia veio sem metadados Git para comprovar a relação [nao verificado]. O BLOCO pede rebase da c5 sobre o **main pós-comboio**. Nesse rebase, reaplicar o delta próprio da TOLERÂNCIA de c1+c2 e o repasse da c5, reconciliar os trechos compartilhados de janela, dia e cálculo mensal com o que pousar no comboio, e repetir este censo na numeração resultante antes do merge. O estado do comboio e os conflitos exatos ficam [nao verificado]. [x_leis.txt:4] [x_r_c4.md:1] [app/ponto/motor_calculo_v2.py:1936] [app/ponto/motor_calculo_v2.py:2658] [app/ponto/motor_calculo_v2.py:2836]

**Veredito final: CONFERE — item (2) do aval.** A linha da c4 existe, `_d_a` já está julgado e o censo vai além da lista do BLOCO. O verde vale para a conferência em leitura. O aval mantém o pouso depois do comboio e o veto a tocar exportadas, inclusive onde a guarda da cópia não barra a escrita. [x_aval.txt:1] [app/ponto/motor_calculo_v2.py:2801] [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:3283] [app/ponto/services/fechamento.py:1874] [nao verificado]

## 12/12 09:08 · sessao d216c8e175b7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rebasear a c5 no main pós-comboio e comprovar efeito zero no gravado das exportadas antes do pouso | onde: app/ponto/services/fechamento.py:1874

**1. A parada da c4 confere.** A linha [app/ponto/motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem `dia_jornada`. `_d_a` já está disponível. Ele vem do mapa mensal do período aberto, e o laço só credita pares extraídos de turnos cujo `t.data_turno == _d_a`. O juiz é `ponto/turnos.py::turnos_de_batidas`, que publica `Turno.data_turno` via `_data_do_turno`. `MotorBase._dia_do_turno` adapta a resposta para um mapa por instante de entrada. `app/ponto/motor_calculo_v2.py:956`, `:973`, `:2742`, `:2795`, `:2801`, `:2804`, `:2809`, `:2824` · `app/ponto/turnos.py:255`, `:325`, `:1526`.

**2. Censo pela regra.** As linhas `:N` abaixo são de `app/ponto/motor_calculo_v2.py`. A coluna de efeito descreve o que o código permite mudar. O delta em produção é [nao verificado].

| Linha | De onde vem o dia | Efeito no cálculo |
|---|---|---|
| `:2836` — `calcular_periodo` no crédito de turno aberto | `_d_a`, já confirmado pelos turnos selecionados em `:2804`. | O keyword sozinho pode mudar feriado e HE do par temporário em `:3105` e `:3560`. O crédito aproveita trabalhado, fora da janela e base de HE. Esses valores podem mudar se a janela também consumir `_d_a`. A pontualidade do par temporário é descartada. `:2836`, `:2852`, `:3091`, `:3551`. |
| `:3601`, `:3859` — chamadas a `_julgar_pontualidade` | `dia_jornada` já entra no Comercial e no 12x36 com escala. A chamada principal fornece `data_jornada`; o crédito pode fornecer `_d_a`. A assinatura de `:2255` precisa receber o argumento. `:2740`, `:2801`, `:3501`, `:3848`. | Pode mudar atraso e saída antecipada dos períodos fechados. `:2462`, `:2470`, `:2477`. |
| `:2296`, `:2336`, `:2443–2447`, `:2456–2458` — leitura e montagem de marcos | O dia recebido em `:2255`. Hoje os marcos vêm de `e.date()`, e a saída prevista deriva o início pela hora ou pela data civil da entrada. `:2296`, `:2336`, `:2433`, `:2456`. | Pode mudar a célula consultada, o marco encontrado e o desconto. `:2308`, `:2340`, `:2466`, `:2470`, `:2477`. |
| `:2361–2365`, `:2462`, `:2466–2467` — tolerância, volta do intervalo e pontas | O mesmo dia recebido em `:2255`. Hoje `:2361` relê o mapa por entrada, podendo perder a herança ou a virada já resolvida. O último ramo passa a tolerância pronta a `aplicar_tolerancia`, mas omite o dia. `:1038`, `:2661`, `:2685`. | Unificar o dia pode alterar os descontos. Acrescentar só o keyword em `:2466`, mantendo tolerância e marcos iguais, tem efeito no dia do relato da L-084 apenas se `:2235` também passar a usar o argumento. O fallback civil de tolerância em `:2250` só roda quando a tolerância chega ausente. `:2235`, `:2247`, `:2251`, `:2467`. |
| `:3051`, `:3195`, `:3510`, `:3854` — entradas da janela de HE | `dia_jornada` está nas assinaturas. A cadeia passa por `:1936`/`:1951` ou pelo caminho direto de `:1861` e `:1913`. Em `:1705` e `:1755` a janela relê o mapa cru. | Pode mudar a vigência, os marcos, a extra declarada, a autorização, os minutos trabalhados e a base de HE. A releitura de `:3854` alimenta a pontualidade do 12x36, depois de o pai calcular o trabalhado. `:1713`, `:1723`, `:1816`, `:1872`, `:1931`, `:3055`, `:3197`, `:3514`, `:3849`. |
| `:3074`, `:3541`, `:3283` — `_intra_minima` | `dia_jornada` nos cálculos por par. No Partido, `dia` já está no agrupamento e `_t_saida.data_turno` está disponível após a confirmação do turno. Hoje entram `e` ou `p_atual.saida`, reduzidos à data civil pelo leitor. `:1385`, `:2064`, `:3253`, `:3271`. | Pode mudar o previsto consultado, o piso aplicável e a intrajornada indenizada. `:2064`, `:2070`, `:3090`, `:3284`, `:3550`. |
| `:3144`, `:3149`, `:3579` — previsto e limite com suprimido | `dia_par` já existe no 12x36 e no Comercial. Hoje entra `e`, convertido em data civil nas consultas de previsto e intervalo. `:1385`, `:1471`, `:2042`, `:3105`, `:3560`. | Pode mudar o limite e a HE por par. O Comercial recalcula a HE no mensal com o `dia` já agrupado. `:3154`, `:3155`, `:3581`, `:3620`, `:3631`, `:3707`. |
| `:612`/`:650`, `:720–721`, `:2661` — seleção de ata, substituição de pares e publicação do dia | `:612` escolhe células pela data civil. `:720–721` e `:2661` usam o mapa quando há chave e a data civil quando falta. O cálculo mensal já alimenta o mapa antes de montar períodos. Para chaves ausentes, há turnos e batidas julgados pelo juiz existente, embora a cobertura de cada par real seja [nao verificado]. `:978`, `:2597`, `:2603` · `app/ponto/turnos.py:3077`, `:3112`. | Pode mudar qual ata substitui o par, quais pausas seguem com ele e em qual dia ou competência o período entra. `:650`, `:720`, `:755`, `:2711`, `:2742`. |

A chamada mensal de `:2740` e as delegações de `:3836` e `:3849` já passam o argumento. O Partido já passa `dia` à tolerância e ao cálculo diário de HE em `:3364`, `:3371` e `:3435`. As datas usadas para percorrer as faixas reais do adicional noturno e carregar os marcos que alimentam o próprio pareador cumprem outra função. `app/ponto/motor_calculo_v2.py:83`, `:504`, `:537`.

**3. Juiz e defaults.** Os caminhos mensais têm como consultar o juiz existente ou repassar o dia já resolvido. `_dia_do_turno_do_par()[0]` pode devolver a data civil mesmo quando o juiz ficou sem resposta, e `:2250` e `:2661` também têm quedas civis no motor. A c5 precisa preservar essa distinção ao propagar o dia. Chamadas avulsas de teste, como Comercial e 12x36 com escala, têm datas de fixture e não alimentam o mapa mensal. Podem receber o dia declarado no teste sem introduzir um default no motor. `app/ponto/motor_calculo_v2.py:1033`, `:1040`, `:2250`, `:2661` · `app/ponto/turnos.py:1526`, `:3077` · `app/ponto/tests/test_o271_pontualidade_no_comercial.py:52`, `:60`, `:175` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41`, `:56`.

**4. Competência exportada.** O alcance existe. O fechamento chama o motor e grava atraso, saída antecipada, horas trabalhadas, HE e intrajornada. A guarda cadastra `09/2026` e barra a escrita para as empresas que exportaram essa competência. A leitura do devido em memória tem caminho próprio. Fora da guarda, o recálculo pode gravar uma competência exportada e publicar a diferença em Pauta DP. Atraso e saída antecipada também alimentam a rubrica `8069`. Quais exportadas teriam delta com a c5 é [nao verificado]. `app/ponto/services/fechamento.py:39`, `:413`, `:728`, `:747`, `:766`, `:829`, `:1085`, `:1385`, `:1521`, `:1874` · `app/folha/export.py:400`, `:466`.

**5. Pouso depois do comboio.** Pelo dado fornecido, `66685c2ad` não é ancestral de `0cf69a849`. A cópia veio sem metadados Git, então a ancestralidade e os conflitos exatos são [nao verificado]. Para a c5, o BLOCO-1012-1942 item 1 manda rebasear sobre o **main pós-comboio**. Reaplicar ali o delta de c1+c2 ainda ausente, reconciliar os leitores com as versões pousadas de PAR e INTERVALO e refazer o censo no resultado do rebase. A c4 declarou zero edição no motor. `x_leis.txt:5` · `x_r_c4.md:1`, `:5` · `app/docs/RELATO.md:1165`.

**Veredito: DIVERGE no item (2), na condição de preservar as exportadas.** A propagação do dia em `:2836` cabe no aval e usa o juiz existente. O bloqueio para o pouso é o caminho de escrita em exportadas fora da guarda, com efeito zero [nao verificado]. A conferência foi só de leitura. `app/ponto/motor_calculo_v2.py:2801`, `:2836` · `app/ponto/services/fechamento.py:1385`, `:1874`.

## 12/12 09:04 · sessao 6b26f816ab69 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Motor :2255 | Grava `delta_entrada_min`. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:2255` |
| (a) Motor :2296 | Executa `return periodo` quando não há escala. A leitura `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:2295-2296` |
| (a) Motor :3601 | Linha vazia. A chamada do Comercial está em `app/ponto/motor_calculo_v2.py:3600`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:3600-3602` |
| (a) Motor :3859 | Declara `MotorTurnoPartidoNoturno`. A chamada do 12x36 está em `app/ponto/motor_calculo_v2.py:3856`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:3856-3859` |
| (b) Juiz do dia | `turnos_de_batidas`, `MotorBase._dia_do_turno` e `_dia_do_turno_do_par`. O mensal resolve e entrega `dia_jornada=data_jornada`. `app/ponto/turnos.py:1526-1532`, `app/ponto/motor_calculo_v2.py:970-998,1039-1054,2663-2692,2742-2743`. | CONFERE |
| (c) Cobertura literal do pedido c3 | Os mesmos quatro números, sem acréscimo nem omissão. `x_c3.md:3-5`, `x_parei.txt:3`, `x_aval.txt:1`, `x_vivo.txt:26` (PROMPTS:3689). | CONFERE quanto ao pedido literal. Ressalva do item (a). |
| (d) Seis comportamentos do núcleo | Os seis estão individualmente nomeados na seção FORA. `x_nucleo.md:43-48`, `x_parei.txt:4`. Congelamento determinado em `x_aval.txt:1`. | CONFERE |
| (e) PAR e INTERVALO | `PAR-PELO-TURNO` e `INTERVALO-PRE-ASSINALADO-CONTRATO`. Comboio e ordem de pouso registrados. `x_vivo.txt:12,17,20,24,39` (PROMPTS:3651,3672,3676,3682 e BACKLOG:2867). | CONFERE | [nao verificado]

**Divergência literal do item (a)**

O aval e o laudo apontam `:2255 :2296 :3601 :3859`. Na cópia fornecida, os quatro pontos correspondentes são **`:2265 :2306 :3600 :3856`**. `x_aval.txt:1`, `x_c3.md:3-5`, `app/ponto/motor_calculo_v2.py:2265,2306,3600,3856`.

Também divergem as duas referências auxiliares do laudo. `:2361` é um import e a chamada de `aplicar_tolerancia` está em `:2470`. `:2740` é comentário e a entrega de `dia_jornada` está em `:2743`. `x_c3.md:3-5`, `app/ponto/motor_calculo_v2.py:2361,2470,2740-2743`.

**Assinatura necessária para (b)**

- Assinatura proposta — `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`. `app/ponto/motor_calculo_v2.py:2265,3500,3845`.
- Ambas as chamadas precisam repassar `dia_jornada=dia_jornada`. `app/ponto/motor_calculo_v2.py:3600,3856`, `x_c3.md:5`.
- Para cálculo avulso, o precedente existente é `dia_jornada or self._dia_do_turno_do_par(entrada)[0]`. `app/ponto/motor_calculo_v2.py:3107,3559`.

**Seis comportamentos confirmados em (d)**

1. Marco anterior ao pouso do núcleo. `x_nucleo.md:43`. [nao verificado]
2. Negativa sem aval vinculado à obra. `x_nucleo.md:44`.
3. Cabeçalho citado vira aval exigível. `x_nucleo.md:45`.
4. Exigência além do aval mais recente. `x_nucleo.md:46`.
5. Restrição de posição da dispensa. `x_nucleo.md:47`.
6. Citação do rito vira veredicto vermelho (`rc=1`). `x_nucleo.md:48`.

**PAREI — aval nao confere nas quatro coordenadas do motor.** A contagem considera os cinco itens (a–e), com divergência no item (a). `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2255,2296,3601,3859`.

A identidade Git do HEAD é [nao verificado], pois a cópia disponibilizada não contém `.git`. Nenhuma alteração, teste, construção ou pouso foi realizado. [nao verificado]

## 12/12 09:03 · sessao 1e724d17f064 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Linhas do motor citadas pelo c3 e o que fazem hoje | `app/ponto/motor_calculo_v2.py:2255,2296,2306,3600,3845–3856` | **Diverge.** Na cópia, `:2255` é o campo `delta_entrada_min`, não a assinatura do método; `:2296` retorna quando não há escala, e a leitura dos marcos com `e.date()` está em `:2306`. A chamada comercial está em `:3600`, não `:3601`; `:3601` está em branco. `:3845` é a assinatura de `calcular_periodo` do 12x36 com `dia_jornada=None`; `:3856` chama `_julgar_pontualidade`, sem repassar `dia_jornada`. Portanto, a numeração do c3 não corresponde ao código atual. |
| (b) Juiz do dia da jornada e assinatura necessária | `app/ponto/motor_calculo_v2.py:2732–2743,3020,3845` | **Confere em parte.** O cálculo mensal resolve `data_jornada` e a repassa como `dia_jornada` em `:2742–2743`; as assinaturas de `calcular_periodo` incluem esse argumento em `:3020` e `:3845`. Mas o dado fornecido não identifica o nome e a localização do juiz que resolve esse dia: **[nao verificado]**. |
| (c) Aval cobre exatamente o pedido do c3 | `app/docs/PROMPTS.md:3689`; aval raspado: `x_aval.txt:19` **[nao verificado no código]** | **Confere quanto ao escopo textual.** O aval enumera `:2255 :2296 :3601 :3859`, que são exatamente os quatro pontos pedidos no relato c3; não há ponto adicional. A numeração desses pontos, porém, diverge do código atual, conforme item (a). |
| (d) Seis comportamentos do `x_nucleo.md` nomeados | `x_nucleo.md:5` e seção “FORA”, itens 1–6 **[nao verificado no código]** | **Confere como nomes no laudo fornecido:** marco anterior ao pouso; negativa sem aval vinculado à obra; cabeçalho citado em bloco cercado; exigência além do aval mais recente; restrição de posição da dispensa; citação do rito que grava `rc=1`. Presença desses nomes no código não é verificável pelo material disponível. | [nao verificado]
| (e) PAR e INTERVALO como obras vivas em `x_vivo.txt` | `x_vivo.txt:3672,3677,3682` **[nao verificado no código]** | **Confere no vivo fornecido.** PAR aparece em `:3672`, `:3677` e `:3682`; INTERVALO aparece no comboio em `:3672`. |

Não consegui confirmar o hash do HEAD: o diretório acessível não contém metadados Git, então a associação do código lido ao hash informado é **[nao verificado]**.

## 12/12 09:03 · sessao d1839865f7ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Quatro linhas do motor | **:2255** calcula `delta_entrada_min`; a assinatura apontada pelo c3 está em **:2265**. **:2296** retorna `periodo` quando não há escala; a leitura com `e.date()` está em **:2306**. **:3601** está vazia; a chamada Comercial está em **:3600**. **:3859** declara `MotorTurnoPartidoNoturno`; a chamada 12x36 está em **:3856**. [motor_calculo_v2.py:2255](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2255), [motor_calculo_v2.py:2265](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2265), [motor_calculo_v2.py:2296](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2296), [motor_calculo_v2.py:2306](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2306), [motor_calculo_v2.py:3600](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3600), [motor_calculo_v2.py:3856](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3856), [motor_calculo_v2.py:3859](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3859). | **Não.** As quatro referências literais diferem dos sítios descritos pelo c3. |
| (b) Juiz e argumento | `_dia_do_turno` produz o mapa de entradas para `data_turno` do juiz; o cálculo mensal passa `data_jornada` como `dia_jornada` a `calcular_periodo`. As chamadas Comercial e 12x36 precisariam repassar esse argumento a `_julgar_pontualidade`, cuja assinatura também precisaria recebê-lo. Uma forma proposta é `def _julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)` e, nas chamadas, `dia_jornada=dia_jornada`. [motor_calculo_v2.py:987](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:987), [motor_calculo_v2.py:2742](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2742), [motor_calculo_v2.py:3500](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3500), [motor_calculo_v2.py:3845](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3845). | Sim, quanto ao mecanismo; as linhas literais divergem conforme (a). |
| (c) Aval contra o pedido c3 | Ambos enumeram **:2255, :2296, :3601 e :3859**, sem linha adicional ou omitida; ambos descrevem repassar o dia à assinatura e à leitura da célula. `x_vivo.txt` / PROMPTS:3689; `x_parei.txt`:3. | Sim, **na comparação literal dos números**. Isso não resolve a divergência desses números contra a cópia em (a). |
| (d) Seis comportamentos | `x_nucleo.md`, seção 5 “FORA”: marco anterior ao pouso; negativa sem aval vinculado; cabeçalho citado; exigência de empatados e ilegíveis; restrição de posição da dispensa; citação do rito que grava `rc=1`. Numeração de linhas do anexo [nao verificado]. | Sim: os seis estão nomeados no dado fornecido; o aval os remete à próxima versão, com decisões individuais e pré-morte. `x_vivo.txt` / PROMPTS:3689. | [nao verificado]
| (e) PAR e INTERVALO vivos | PAR-PELO-TURNO aparece nos avais do comboio; INTERVALO-PRE-ASSINALADO-CONTRATO aparece no BACKLOG. `x_vivo.txt` / PROMPTS:3672, 3682; `x_vivo.txt` / BACKLOG:2867. | Sim. |

**O que difere literalmente:** o aval autoriza as linhas **:2255 :2296 :3601 :3859**, mas, na cópia examinada, os quatro sítios descritos pelo c3 estão em **:2265 :2306 :3600 :3856**, respectivamente. `x_vivo.txt` / PROMPTS:3689; [motor_calculo_v2.py:2265](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2265), [motor_calculo_v2.py:2306](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2306), [motor_calculo_v2.py:3600](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3600), [motor_calculo_v2.py:3856](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3856).

A identidade Git do HEAD da cópia é **[nao verificado]**: a cópia disponibilizada não contém metadados Git consultáveis. A conferência acima usa seus arquivos e o dado raspado; não houve execução da obra.

## 12/12 09:02 · sessao cb765c4fca7f · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Motor `:2255` | Hoje registra `delta_entrada_min` arredondado ou `None`. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:2255`. | **DIVERGE** |
| (a) Motor `:2296` | Hoje executa `return periodo` quando falta escala. A consulta dos marcos com `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:2296`. | **DIVERGE** |
| (a) Motor `:3601` | Hoje é uma linha em branco. A chamada do Comercial a `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:3600`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:3601`. | **DIVERGE** |
| (a) Motor `:3859` | Hoje declara `class MotorTurnoPartidoNoturno(MotorTurnoPartido)`. A chamada do 12x36 com escala a `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:3856`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:3859`. | **DIVERGE** |
| (b) Juiz e assinatura | `MotorBase._dia_do_turno` mapeia a entrada para o `data_turno` do juiz. `MotorBase._dia_do_turno_do_par` lê esse mapa pela entrada crua. O mensal já passa `dia_jornada=data_jornada`. A assinatura proposta para receber esse valor é `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada)`, com repasse pelas duas chamadas nas posições reais. No avulso, o Comercial já resolve `dia_par` pelo helper, que também está disponível ao 12x36 com escala. `app/ponto/motor_calculo_v2.py:987`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2265`, `app/ponto/motor_calculo_v2.py:2743`, `app/ponto/motor_calculo_v2.py:3559`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856`. | **CONFERE** |
| (c) Escopo literal do pedido | O c3 pede exatamente `:2255 :2296 :3601 :3859`. O aval lista as mesmas quatro linhas, manda construir na cópia e condiciona o pouso ao comboio e ao rebase sobre o `main` pós-comboio. O desencontro com o código está no item (a). `x_c3.md:3`, `x_c3.md:5`, `x_aval.txt:1`, `x_vivo.txt` (PROMPTS vivo `:3689`). | **CONFERE** | [nao verificado]
| (d) Seis comportamentos do núcleo | A seção **FORA** de `x_nucleo.md` nomeia os seis: marco anterior ao pouso do núcleo, negativa sem aval vinculado à obra, cabeçalho citado que vira aval exigível, exigência de empatados e ilegíveis além do aval mais recente, rejeição da dispensa antes do cabeçalho e citação de `aval nao confere` que grava `rc=1`. O topo do RELATO reproduz os seis. O aval remete à lista completa, destaca dois e congela o núcleo até depois da homologação da comp 11. `x_parei.txt:4`, `x_aval.txt:1`. | **CONFERE** | [nao verificado]
| (e) Obras vivas do comboio | `PAR-PELO-TURNO` aparece com ordem de relançamento do c25. `INTERVALO-PRE-ASSINALADO-CONTRATO` aparece com ordem de retomada e registro próprio no BACKLOG vivo. O aval das 19:23 põe o pouso da TOLERANCIA depois das duas. `x_vivo.txt` (PROMPTS vivo `:3651`, `:3677`, `:3689` e BACKLOG vivo `:2867`). | **CONFERE** | [nao verificado]

As quatro divergências de linha pertencem ao item (a). A referência adicional do c3 a `:2361` também difere na cópia: ali está o `import` de `cumpriu_a_volta_do_intervalo`. A chamada a `aplicar_tolerancia` está em `:2470`. O mensal entrega `dia_jornada` em `:2743`, enquanto `:2740` é comentário. `x_c3.md:3`, `x_c3.md:5`, `app/ponto/motor_calculo_v2.py:2361`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2743`.

A correspondência entre a cópia lida e o SHA `cbb30a9572f3be3f24ed0fc197dd06bd002fe689` fica **[nao verificado]**.

## 12/12 09:01 · sessao d657ab721d48 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=4

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) `:2255` — assinatura | A linha grava `delta_entrada_min` no registro de divergência entre cadastro e realidade. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. `app/ponto/motor_calculo_v2.py:2255`, `x_c3.md:5` | **Diverge.** `:2255` → `:2265`. |
| (a) `:2296` — leitura dos marcos | A linha faz `return periodo` quando falta escala. A leitura dos marcos com `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. `app/ponto/motor_calculo_v2.py:2295`, `app/ponto/motor_calculo_v2.py:2296`, `x_c3.md:3` | **Diverge.** `:2296` → `:2306`. |
| (a) `:3601` — chamada do Comercial | A linha está em branco. `MotorComercial.calcular_periodo` chama `_julgar_pontualidade(periodo, entrada, saida, e)` em `app/ponto/motor_calculo_v2.py:3600`. `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3601`, `x_c3.md:5` | **Diverge.** `:3601` → `:3600`. |
| (a) `:3859` — chamada do 12x36 | A linha declara `class MotorTurnoPartidoNoturno(MotorTurnoPartido):`. A chamada de `Motor12x36ComEscala.calcular_periodo` está em `app/ponto/motor_calculo_v2.py:3856`. `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3859`, `x_c3.md:5` | **Diverge.** `:3859` → `:3856`. |
| (b) Juiz e assinatura | O juiz de turno é `turnos_de_batidas` (`app/ponto/turnos.py:1526`). `MotorBase._dia_do_turno` lê seu `data_turno` (`app/ponto/motor_calculo_v2.py:987`). `MotorBase.calcular_mes` resolve o dia final do período, incluindo herança e virada, e já chama `calcular_periodo` com `dia_jornada=data_jornada` (`app/docs/JUIZES.md:30`, `app/ponto/motor_calculo_v2.py:2743`). | **Confere.** Ambos os `calcular_periodo` já recebem `*, dia_jornada=None`. O repasse pedido pelo c3 é `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`, com `dia_jornada=dia_jornada` nas duas chamadas reais, para que a leitura dos marcos use esse dia. `app/ponto/motor_calculo_v2.py:2265`, `app/ponto/motor_calculo_v2.py:2306`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856`, `x_c3.md:5` |
| (c) Escopo do aval | O aval repete os quatro números pedidos pelo c3, sem sobra nem falta no texto. Manda construir na cópia e pousar só depois de PAR+INTERVALO, com rebase sobre o `main` pós-comboio. `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5`, `x_vivo.txt` (PROMPTS vivo `:3689`) | **Confere no texto.** Na cópia, sobram `:2255`, `:2296`, `:3601`, `:3859` e faltam `:2265`, `:2306`, `:3600`, `:3856`. São as quatro divergências de (a). |
| (d) Núcleo | Os seis comportamentos estão nomeados: marco anterior ao pouso do núcleo (`x_nucleo.md:43`), negativa sem aval vinculado à obra (`x_nucleo.md:44`), cabeçalho citado vira aval exigível (`x_nucleo.md:45`), exigência além do aval mais recente (`x_nucleo.md:46`), dispensa anterior ao cabeçalho recusada (`x_nucleo.md:47`) e citação do rito grava `rc=1` (`x_nucleo.md:48`). | **Confere.** O aval congela o núcleo até depois da homologação da comp 11 e remete os seis à próxima versão, para decisão um a um. `x_aval.txt:1`, `x_parei.txt:4` | [nao verificado]
| (e) Comboio | `PAR-PELO-TURNO` tem retomada registrada no PROMPTS vivo `:3677`. `INTERVALO-PRE-ASSINALADO-CONTRATO` tem retomada no PROMPTS vivo `:3651` e entrada no BACKLOG vivo `:2867`. A ordem de pouso da TOLERANCIA após os dois consta no PROMPTS vivo `:3676`. `x_vivo.txt` | **Confere.** | [nao verificado]

Duas referências auxiliares do laudo também estão deslocadas na cópia. Em `:2361` há um import, e a chamada de `aplicar_tolerancia` está em `:2470`. Em `:2740` há um comentário, e o repasse mensal está em `:2743`. `x_c3.md:3`, `x_c3.md:5`, `app/ponto/motor_calculo_v2.py:2361`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2743`

A cópia inspecionada veio sem metadados Git. A correspondência com o HEAD `cbb30a9572f3be3f24ed0fc197dd06bd002fe689` fica [nao verificado].

## 12/12 08:59 · sessao 638a6ef1b8dc · LIMPEZA-2-ALARME-1212-0850 · censo · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o diff do crontab, impedir a volta da chave de duração e transferir a cobertura do alarme de fábrica | onde: bin/crons.sh:40, bin/crons_duracao.py:93, bin/tests/test_alarme_conta_fato.sh:23

### Antes do corte

1. **O `install` integral levaria mudanças fora do aval.** Ele substitui o crontab inteiro pelo render. O anexo tem as duas linhas de ACORDA fora do render, e a cópia declara mais três linhas de `supra_juiz --alarme` que as do anexo. Além disso, o render puro da cópia levantou `CronNaoCabe` para `sombra.sh` antes e depois da retirada simulada. A exceção do instalador pode preservar a linha da sombra dentro do prazo, mas continua renderizando o restante. O diff de aceite do host deve ter uma única remoção, a linha `*/20` do alarme. `crontab.txt:6`, `crontab.txt:63–68`, `crontab.txt:104–105`, `app/config/crons.py:599–604`, `app/config/crons.py:266–277`, `app/config/crons_duracao.json:78`, `app/core/management/commands/crons.py:93–119`, `app/core/tests/marca_cron15.py:30`, `bin/crons.sh:35–40`
2. **Apagar a chave do JSON uma vez pode deixá-la voltar.** `corrida_no_horario()` aceita nomes ausentes de `CRONS`. Uma amostra antiga ainda na janela de sete dias recria a chave, e a junção com o JSON anterior a conserva. Reproduzi em memória: com o RAW retirado e o JSON anterior sem a chave, uma amostra sintética a recriou com `30`. Edição mínima proposta: excluir só essa chave de `out` depois da junção e antes de montar `doc`. No selo de medição, semear a chave tanto no JSON anterior quanto no placar e exigir ausência na saída, mantendo os controles de medida antiga e nova. Presença de amostras reais na janela: [nao verificado]. `app/config/crons.py:2364–2387`, `bin/crons_duracao.py:54–99`, `bin/tests/test_medicao_de_cron_nao_expira.sh:26–64`
3. **Os dois selos retirados também cobrem o alarme de fábrica.** `test_alarme_conta_fato.sh` executa `alarme_sem_fatia.sh --estado` e cobre reimpressão sem carimbo, `cadeia.done` com `rc=0` e cadeia caída com `rc=1`. Transfira as guardas e os três casos para o selo existente `test_fabricante_seco.sh`, antes do veredito final, para retirar os dois arquivos da bateria e conservar essa cobertura. O outro selo também barra a reativação do alarme de fábrica. Transfira a varredura de chamadas executáveis em `bin/` para o mesmo selo, confira a ausência no render e preserve a conferência da ausência no crontab no aceite do host, onde `crontab -l` é a fonte. `bin/tests/test_alarme_conta_fato.sh:23–65`, `bin/alarme_sem_fatia.sh:40–79`, `bin/tests/test_fabricante_seco.sh:91–96`, `bin/tests/test_alarme_vigia_a_sessao.sh:30–60`, `bin/suite_impacto_host.sh:47`

### Citações do aval e edição exata

| Sítio | Classificação e edição |
|---|---|
| Cron e duração | **Executa e enumera.** Retirar o RAW inteiro, incluindo o argumento de log, e só a chave de 30 s em `dur_s`. O redirecionamento do cron vivo sai com a linha inteira. `app/config/crons.py:311–312`, `app/config/crons_duracao.json:4`, `crontab.txt:6` |
| `test_alarme_vigia_a_sessao.sh` | **Exige o arquivo** em `:11`, **importa** em `:16`, **verifica o crontab** em `:31–38` e **lê o fonte** em `:63–64`. Os cinco casos de `decidir`, a exigência de presença do cron e os dois greps do fonte saem com o selo. A guarda do alarme de fábrica tem o destino acima. `bin/tests/test_alarme_vigia_a_sessao.sh:11–38`, `bin/tests/test_alarme_vigia_a_sessao.sh:48–69` |
| `test_alarme_conta_fato.sh` | **Executa outro script.** Apagar o arquivo depois de transferir as guardas e a fixture de `--estado`. A mensagem de `:67` é a saída do selo. `bin/tests/test_alarme_conta_fato.sh:23–67` |
| `placar_code.sh` | **Executa e publica.** Apagar `:362–369` inteiro, incluindo a captura por `tail -1`, o fallback `minutos_sessao_ociosa=?` e o comentário antigo. `noites_sem_fatia` vem de outra execução. `bin/placar_code.sh:362–371`, `bin/placar_code.sh:539–541` |
| `hook_stop_fila1.py` | **Prosa.** Em `:912`, deixar Stop e handoff. Em `:954`, tirar `alarme` do parêntese de leitores. Em `:967–970`, deixar `rc_sem_colher.ociosas` como leitor de `censos_provados` por obra. Em `:1749`, terminar a frase em `rc_sem_colher.ociosas` (`OBRA OCIOSA`). `bin/hook_stop_fila1.py:910–922`, `bin/hook_stop_fila1.py:949–972`, `bin/hook_stop_fila1.py:1745–1752` |
| `test_hook_esperando_com_prova.sh` | **Enumera, importa e testa.** Tirar o arquivo da cópia de `:199`, ajustar a prosa de `:197–198` e apagar `_alarme`, suas 11 chamadas e a menção aos 11 no `OK`. Ficam os testes diretos do Stop com produtor vivo, ausente, forma inválida e produtor morto, mais os três do handoff real. Para preservar a matriz de posição e formatação, usar os leitores diretos no selo abaixo. `bin/tests/test_hook_esperando_com_prova.sh:196–267` |
| `test_parei_estaciona_so_a_obra.sh` | **Importa, enumera e testa.** Apagar o caso `(11)` e `AL`: A travada com B livre, todas travadas e `!` abaixo da colheita já passam pelo Stop em `(3)`, `(5)`, `(9)` e `(13)`. Em `:206`, deixar `('disjuntor', 'rc_sem_colher')`. Em `:230`, deixar só o leitor `rc_sem_colher` no comentário. Em `(15)`, conservar as fixtures e trocar `AL._tem_parei()` por testes separados: `HH.censos_provados(HH._topo(io.StringIO(rt)))` deve dar `['PARK-B']` na faixa e `[]` na citação, no negrito e abaixo da janela. Para CLEAR e COTA, conferir `_estacionadas` e `_relato_parou` sobre os mesmos textos: só A está estacionada e o turno segue. Ficam os casos de `rc_sem_colher`, a igualdade do bloco com `TopoB3.inteiro`, a fronteira do segundo `# RELATO` e a escrita do disco. `bin/tests/test_parei_estaciona_so_a_obra.sh:70–147`, `bin/tests/test_parei_estaciona_so_a_obra.sh:157–267`, `bin/tests/test_parei_estaciona_so_a_obra.sh:268–302` |
| `test_b3_solta_sozinho.sh` | **Exige, importa e tem mutante.** Tirar o arquivo de `:23` e ajustar a prosa de `:16–19` e `:65–66`. Em `c_rearma_responde`, conservar `_bl OBRA-Y`, a leitura `H._linha_do_topo()` e o `True` esperado, agora de `H._relato_parou()` no mesmo `HOOK_STOP_RAIZ`. Isso preserva a prova de que o rearme marcou só X e que o Stop ainda lê a trava viva de Y. Retirar `c_alarme_respondida`, seu nome de `CASOS` e o mutante `alarme-le-respondida`. A baixa `RESPONDIDA` já passa pelo Stop nos casos `(7)` e `(7b)` e por `rc_sem_colher` com mutante próprio. `bin/tests/test_b3_solta_sozinho.sh:514–584`, `bin/tests/test_b3_solta_sozinho.sh:1355`, `bin/tests/test_b3_solta_sozinho.sh:2064–2076`, `bin/tests/test_parei_estaciona_so_a_obra.sh:112–127`, `bin/tests/test_rc_sem_colher.sh:701`, `bin/tests/test_rc_sem_colher.sh:1322` |
| `test_disco_estado.sh` | **Importa, copia e tem mutante.** Em `H`, retirar o carregamento de `AL` e usar o `hook` já importado. Para os dois pares de BACKLOG e RELATO, chamar `hook._estacionadas(bt, relato=rt)` e `hook._relato_parou(bt, est)`: quatro travas de obras devolvem o turno, `DISCO-VIGIA` sozinho deixa `OBRA-ANDA` despachável. Conservar o handoff real e a asserção da linha de disco inteira, fora do corte de quatro. Retirar o arquivo do `cp` de `morde()` e apagar só `alarme_disco` com seu comentário. Ficam `topo_fim` e `hand_disco`, que mordem os leitores e escritores que permanecem. `bin/tests/test_disco_estado.sh:485–591`, `bin/tests/test_disco_estado.sh:640–684`, `bin/handoff_sessao.sh:96–135` |

### Fora da lista do aval

- **`crons.py:2302` é cadastro vivo.** Tirar `'alarme_sessao_ociosa.py'` da tupla de papel `alerta`. Em `:304–310` e `:2333–2335`, reduzir a prosa ao histórico de `fabrica_estado.py`, cuja entrada continua em `:313–314` e `:2336`. `app/config/crons.py:304–314`, `app/config/crons.py:2301–2302`, `app/config/crons.py:2333–2336`, `app/config/crons.py:2395–2400`
- **`esteira_vigia.py:512` e `:835` são prosa.** A primeira passagem descreve a pausa com dono e a segunda, a preservação do topo pelo escritor. A referência às “40 primeiras linhas” também está desatualizada: `_tem_parei` já delega o recorte ao Stop. Por estar em outro vigia, a errata do arquivo fica para fora deste corte. No teste de seção pinada, reduzir `:58–59` a “o topo escrito à mão fica byte-idêntico”, preservando as asserções de posição e conteúdo. `app/core/esteira_vigia.py:509–529`, `app/core/esteira_vigia.py:819–847`, `app/core/tests/test_no_relato_tem_secao_pinada.py:51–61`, `bin/alarme_sessao_ociosa.py:133–147`
- **O279 é proposta em prosa.** O BACKLOG sugere usar `_tem_parei` no `keepalive`; o script da cópia lê `PAREI` no painel. Para a referência de O279, o destino do leitor é o juiz do Stop. As demais citações são registros históricos, inclusive a autorização temporária do vermelho do selo. Registrar o encerramento no RELATO e em uma linha de LAPIDES conforme o aval, preservando o texto literal das ordens anteriores. A linha exata do `PAREI: !` da obra encerrada e o conteúdo de `c22a2e0ce` estão [nao verificado]. `app/docs/BACKLOG.md:1496`, `app/docs/BACKLOG.md:1560`, `app/docs/BACKLOG.md:1749`, `bin/keepalive.sh:5–8`, `app/docs/TICKETS.md:596`, `app/docs/TICKETS.md:611`, `app/docs/FABRICANTE.md:92`, `app/docs/PROMPTS.md:1232`, `app/docs/PROMPTS.md:3613`, `app/docs/RELATO.md:345`, `app/docs/RELATO-ARQUIVO.md:10013`, `limpeza_2_alarme_1212_0850.txt:1`
- **As duas `.claude/worktrees/agent-*` constam do anexo de citações.** As referências ali classificam-se pela mesma operação indicada no texto: RAW executável, JSON e papel enumerados, `placar_code.sh` executável, selo que exige e importa, comentários de vigia em prosa. Estado atual e uso dessas árvores: [nao verificado]. `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons.py:204`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons.py:1417`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons_duracao.json:4`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/core/esteira_vigia.py:495`, `.claude/worktrees/agent-a0b86d19b9bcbbb4d/bin/placar_code.sh:296`, `.claude/worktrees/agent-a0b86d19b9bcbbb4d/bin/tests/test_alarme_vigia_a_sessao.sh:16`

### Saída, estado e função compartilhada

- **`minutos_sessao_ociosa`** é stdout do script; o placar captura e reimprime. O cron arquiva stdout e stderr no log próprio. O único leitor específico do contador localizado foi `placar_code.sh`. Para o log, a retenção genérica pode examinar um `.log` elegível para procurar a assinatura de suite, sem interpretar o contador. Leitura específica ou existência do arquivo no host: [nao verificado]. `bin/alarme_sessao_ociosa.py:150–171`, `bin/placar_code.sh:368–369`, `crontab.txt:6`, `bin/retencao_disco.py:376–412`
- **Estado.** O script lê transcript, painel, BACKLOG e RELATO e emite stdout e push. O envelope do cron é quem grava `app/logs/placar.jsonl`, carimbo de fim, marca transitória de execução e, condicionalmente, flag e Pauta de quebra. O medidor e os dois placares de cron leem o JSONL. Depois da retirada, uma corrida histórica do mesmo dia pode aparecer como `ORFAO`; uma última corrida com erro pode pesar no contador por até 26 h. O deploy lê marcas em curso, e o encadeador lê carimbos de gatilhos declarados, sem elo do alarme identificado. A via FCM pode limpar um token declarado inválido pelo provedor. Ocorrência desses efeitos no host ou no banco: [nao verificado]. `bin/alarme_sessao_ociosa.py:49–94`, `bin/alarme_sessao_ociosa.py:133–171`, `bin/cron_run.sh:5–35`, `bin/crons_duracao.py:61–75`, `app/core/management/commands/pipeline_placar.py:61–81`, `app/core/management/commands/pipeline_placar.py:110–157`, `app/core/services/crons_quebrados.py:17–47`, `app/core/services/crons_quebrados.py:57–82`, `bin/deploy.sh:108`, `bin/encadeado.sh:74–94`, `app/chamados/fcm_utils.py:30–42`, `app/chamados/fcm_utils.py:89–106`
- **`_tem_parei`** tem importadores de teste na cópia. `decidir` também é importada pelo selo próprio. A busca não encontrou importador de produção. Se aparecer um leitor externo que precise da mesma composição, a casa é `bin/hook_stop_fila1.py`, junto de `_relato_parou` e `censos_provados`, recebendo os mesmos textos e usando `bloco_do_topo` pelo juiz existente. Hoje o handoff e `rc_sem_colher` já consultam o hook diretamente. Dependência fora da cópia: [nao verificado]. `bin/alarme_sessao_ociosa.py:120–147`, `bin/tests/test_alarme_vigia_a_sessao.sh:16–18`, `bin/tests/test_hook_esperando_com_prova.sh:227`, `bin/tests/test_parei_estaciona_so_a_obra.sh:177`, `bin/tests/test_b3_solta_sozinho.sh:526`, `bin/tests/test_disco_estado.sh:553`, `bin/hook_stop_fila1.py:965`, `bin/hook_stop_fila1.py:1788`, `bin/handoff_sessao.sh:126–147`, `bin/rc_sem_colher.py:799–817`

### Selos, contagens e lista fechada

- **Contagens medidas na cópia e ao retirar em memória:** `CRONS` **89 → 88**, RAW **13 → 12**, `todas_as_entradas()` **105 → 104**, `PAPEL_DO_CRON` **103 → 102**, nomes com papel `alerta` **14 → 13**, chaves de `dur_s` **102 → 101**. O bloco da manhã dá **82 → 82**. No anexo são **104 → 103** linhas ativas se sair só a linha autorizada. O placar de pipeline perde uma linha esperada e 72 disparos programados por dia para ela. `app/config/crons.py:281`, `app/config/crons.py:311`, `app/config/crons.py:1853–1864`, `app/config/crons.py:1974–1988`, `app/config/crons.py:2301–2302`, `app/config/crons_duracao.json:4`, `crontab.txt:6`, `crontab.txt:105`, `app/core/management/commands/pipeline_placar.py:30–50`
- **Selos de host:** o glob da régua e da volta leva **136 → 134** scripts na proposta acima. O selo da lista fechada mede **60 de 149 → 60 de 147** entradas de `bin/tests`. Em `test_disco_estado`, **63 → 62** mutantes e oito seções. Em `test_b3_solta_sozinho`, **102 → 101** chamadas de mutante declaradas. A varredura AST do topo passa a ler um `bin/*.py` a menos. Os três `.ref` conferem nomes e linhas de lei ou blocos de pista, sem ajuste pelo corte. `bin/regua.sh:134–145`, `bin/suite_impacto_host.sh:5–23`, `bin/suite_impacto.py:256–278`, `bin/tests/test_wrapper2_lista_fechada.sh:39–44`, `bin/tests/test_disco_estado.sh:36`, `bin/tests/test_disco_estado.sh:663–732`, `bin/tests/test_b3_solta_sozinho.sh:2076`, `bin/tests/test_parei_estaciona_so_a_obra.sh:431–452`, `bin/tests/test_claude_md_regras_preservadas.sh:44–47`, `bin/tests/test_claude_md_regras_preservadas.sh:118–138`
- **Contratos em `app/`:** `test_contract_crons.py` percorre a lista, exige mais de 40 linhas renderizadas e duração para cada RAW. `test_contract_tabuleiro.py` exige papel para cada entrada. `test_contract_crons_duracao_horario.py` cobra horário livre e nome desconhecido e usa cartório e núcleo nos casos de horário fixo. Os selos da medição das 04:05, da marca de instalação, do cron longo e de crons quebrados cobrem os demais contratos. O `test_selo_testes_no_git.py` confere a publicação de `crons_declarados_nao_instalados`. Esses contratos continuam aplicáveis sem trocar seus valores esperados por causa do alarme. `app/chamados/tests/test_contract_crons.py:49–64`, `app/chamados/tests/test_contract_crons.py:369–384`, `app/core/tests/test_contract_tabuleiro.py:15–19`, `app/core/tests/test_contract_crons_duracao_horario.py:16–57`, `app/core/tests/test_cron_mede_as_0405.py:14–24`, `app/core/tests/test_crons_marca_cobre_install.py:14`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:253–275`, `app/core/tests/test_crons_quebrados.py:33–52`, `app/core/tests/test_selo_testes_no_git.py:81–88`
- **Diagrama e mapa:** os três blocos de cron do gerador deram saída idêntica na simulação em memória. O pipeline diário filtra RAW, o tabuleiro exibe contagens de vigias, prazos e juízes, e o bloco de vigias filtra pelo papel `vigia`. O MAPA aponta para as fontes. O selo compara os dois artefatos com o gerador. Nenhum delta foi identificado nesses artefatos por este corte. `app/core/management/commands/gerar_diagrama.py:161–184`, `app/core/management/commands/gerar_diagrama.py:229–268`, `app/core/management/commands/gerar_diagrama.py:393–410`, `app/core/management/commands/gerar_diagrama.py:861–906`, `app/core/tests/test_selo_diagrama_do_codigo.py:29–59`
- **JUIZ-FECHADA:** os 12 são `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/deploy.sh`, `bin/pista_certifica.sh`, `bin/mao_unica.py`, `bin/raspar_publico.py`, `bin/commit_msg.sh`, `bin/hooks.sh`, `bin/pre-push.sh`, `bin/codex_admissao.py` e `bin/codex_vagas.conf`. O juiz também fecha qualquer arquivo de `bin/tests/` que nomeie um dos 12 pelo arquivo ou módulo Python, no texto da cópia **ou da base**, inclusive em comentário. Executei o predicado em memória sobre os alvos: fechados `hook_stop_fila1.py` e os quatro selos mistos; fora desse predicado o script do alarme, `placar_code.sh` e os dois selos a apagar. `app/config/crons.py` tem tag própria, assim como `.claude/` e `CLAUDE.md`, que entram na pétrea. O diff com os arquivos fechados vai para Opus na construção e no final. `bin/codex_pergunta.sh:283–302`, `bin/codex_pergunta.sh:347–357`, `bin/tests/test_hook_esperando_com_prova.sh:25`, `bin/tests/test_parei_estaciona_so_a_obra.sh:6`, `bin/tests/test_b3_solta_sozinho.sh:13`, `bin/tests/test_disco_estado.sh:30`, `CLAUDE.md:270–275`, `CLAUDE.md:284–293`

A conferência foi somente leitura. A cópia não tinha metadados Git disponíveis para confirmar o hash. Bateria de host, voltas do comboio e crontab posterior ao corte estão [nao verificado].

### CENSO fechado

leitores:

- crontab.txt:6 — executa o alarme via envelope.
- bin/placar_code.sh:368 — executa e lê o contador.
- bin/tests/test_alarme_vigia_a_sessao.sh:11 — exige, importa, lê fonte e confere agenda.
- bin/tests/test_hook_esperando_com_prova.sh:199 — copia e importa no selo.
- bin/tests/test_parei_estaciona_so_a_obra.sh:177 — importa e inclui na enumeração.
- bin/tests/test_b3_solta_sozinho.sh:23 — exige, importa e muta no selo.
- bin/tests/test_disco_estado.sh:553 — importa, copia e muta no selo.
- bin/tests/test_alarme_conta_fato.sh:23 — leitor do alarme de fábrica.
- app/config/crons.py:146 — lê o JSON de duração.
- bin/crons_duracao.py:61 — lê corridas e a duração anterior.
- app/core/management/commands/pipeline_placar.py:61 — lê as corridas.
- app/core/services/crons_quebrados.py:24 — lê a última corrida de cada chave.
- bin/deploy.sh:108 — lê marcas em curso.
- bin/retencao_disco.py:391 — varre logs elegíveis genericamente.
- [nao verificado] — leitores específicos externos à cópia, do log ou da função.

escritores:

- bin/alarme_sessao_ociosa.py:157 — imprime e encaminha o push.
- bin/placar_code.sh:369 — republica a linha.
- app/config/crons.py:311 — declara o cron e o destino do log.
- crontab.txt:6 — redireciona a saída ao log.
- bin/cron_run.sh:9 — grava marca em curso, linha no placar, carimbo de fim e flag condicional.
- bin/crons_duracao.py:93 — consolida e grava o JSON de duração.
- app/core/services/crons_quebrados.py:57 — registra a Pauta condicional.
- app/chamados/fcm_utils.py:89 — trata falha do push e pode acionar limpeza de token inválido.
- bin/crons.sh:40 — instala o crontab completo pela porta existente.

**ARQUIVOS A APAGAR**

- `bin/alarme_sessao_ociosa.py` — `bin/alarme_sessao_ociosa.py:150`, `limpeza_2_alarme_1212_0850.txt:1`
- `bin/tests/test_alarme_vigia_a_sessao.sh` — `bin/tests/test_alarme_vigia_a_sessao.sh:11`, `limpeza_2_alarme_1212_0850.txt:1`
- `bin/tests/test_alarme_conta_fato.sh` — após a transferência dos casos. `bin/tests/test_alarme_conta_fato.sh:23`, `limpeza_2_alarme_1212_0850.txt:1`

**ARQUIVOS A ALTERAR**

- `app/config/crons.py:311` e `app/config/crons_duracao.json:4` — cron, papel e chave de duração. `app/config/crons.py:2302`
- `bin/hook_stop_fila1.py:912` e `bin/placar_code.sh:362` — prosa do hook e saída do placar.
- `bin/tests/test_hook_esperando_com_prova.sh:197`, `bin/tests/test_parei_estaciona_so_a_obra.sh:175`, `bin/tests/test_b3_solta_sozinho.sh:521` e `bin/tests/test_disco_estado.sh:541` — retirar a dependência e conservar os leitores restantes.
- `bin/crons_duracao.py:93` e `bin/tests/test_medicao_de_cron_nao_expira.sh:26` — impedir e testar a recriação da chave.
- `bin/tests/test_fabricante_seco.sh:91` — receber a cobertura do alarme de fábrica.
- `app/core/test

[truncado em 20000 de 20379 caracteres]

## 12/12 08:59 · sessao c3f301a05423 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver item (4) ao chat por conflito com testes avulsos | onde: app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58

**DIVERGE — item (4) do 2120.** Existe mecanismo para declarar pontualidade não julgada. O conflito está nos testes que exigem desconto sem fornecer dia do juiz. `x_aval.txt:2` · `app/ponto/motor_calculo_v2.py:1244–1257` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58,69–71`

## 1. Repasse de `_d_a` — CONFERE

- `:2801–2806` — `_d_a` é a chave do agrupamento dos abertos. O laço pula `None` e seleciona os turnos do juiz com `t.data_turno == _d_a`. `app/ponto/motor_calculo_v2.py:2795–2806`
- `:2836` — hoje chama `self.calcular_periodo(_e_a, _s_a, _itv_a)`. Pode receber `dia_jornada=_d_a` diretamente. Todas as implementações aceitam esse argumento. `app/ponto/motor_calculo_v2.py:2833–2836,3018,3042,3186,3501,3834–3849`

## 2. Mecanismo existente de “não sei” — CONFERE com ressalva

| Mecanismo | Evidência |
|---|---|
| `PeriodoCalculo.alertas` | O motor já mantém as duas rubricas zeradas e registra expressamente “pontualidade nao julgada” para turno aberto ou par nulo. `app/ponto/motor_calculo_v2.py:212–213,248,1244–1257` |
| `inconsistente` no espelho | O leitor considera os alertas dos períodos, ressalvada a isenção, e contabiliza os dias inconsistentes. `app/ponto/services/espelho.py:660–680,788–789` |
| `Rubricas.nao_decide` | O calculador já declara a ausência de `dia=`, registra a causa e retira as duas rubricas. `app/ponto/calculador/regras.py:672–677,963–983` |
| `Censo.sem_dia` | A releitura contabiliza períodos sem dia e pula o julgamento. Preserva, porém, os valores anteriores do v2. `app/ponto/calculador/periodo.py:582–586,607–610` |

**Há precedente reutilizável no motor:** `PeriodoCalculo.alertas`, com abstinência expressa e sem desconto. O próprio `aplicar_tolerancia` retorna somente a dupla numérica, portanto o registro precisa alcançar o período pelo chamador. `app/ponto/motor_calculo_v2.py:1244–1257,2190–2191,2243–2253,2466–2477`

A célula também possui `trabalha=None` e veredito `indefinida`, mas representam indeterminação do previsto e têm escritores próprios. Usá-los para ausência do dia do turno extrapolaria o significado atual. `app/escala/models.py:1649–1654,1696–1700,1759–1765` · `app/ponto/status_dia.py:129–146`

Pendência específica de tolerância persistida na célula ou retenção automática da folha por esse motivo [nao verificado].

## 3. Todos os chamadores de `aplicar_tolerancia`

| Chamador | Cobertura pelo 2120 |
|---|---|
| `_julgar_pontualidade` — Comercial e 12x36 com escala | **Coberto pela regra, exige alteração.** Os dois chamadores descartam `dia_jornada`. O método consulta a tolerância antes e a entrega pronta, sem dia. `app/ponto/motor_calculo_v2.py:2255,2361–2362,2466–2467,3501,3601,3848–3859` |
| Zona 5 — Partido e Partido Noturno | **Cobertura condicionada à origem.** Passa `dia_jornada=dia`, mas o mapa publicado admite preenchimento civil e herança. Precisa distinguir ausência do juiz antes de consultar a régua. `app/ponto/motor_calculo_v2.py:2661,2686–2690,2742,3009,3238–3249,3364–3374,3862–3869` |
| `_ContextoPontualidade.aplicar_tolerancia`, em `pontualidade_do_dia` | **Coberto com dia válido.** Recebe `dia_jornada=dia` e tolerância. Os caminhos são `do_dia` e `pontualidade_no_dia`. A procedência depende do mapa recebido. `app/ponto/calculador/regras.py:114,276–279,965–983` · `app/ponto/calculador/periodo.py:464–466,607–613,808–813` |
| Dois testes diretos L-084 | **Cobertos.** Ambos alimentam `_dia_turno_juiz_calc`. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **DIVERGE.** Repassa a chamada real sem dia julgado e exige 40 minutos de atraso. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58` |

### Segunda via civil

`_dia_do_turno_do_par` devolve `(dia_do_juiz ou data_civil, dia_do_juiz)`. A segunda posição já distingue ausência. `_julgar_pontualidade` consome a primeira posição em `:2361` e consulta a régua em `:2362`. `app/ponto/motor_calculo_v2.py:1033–1040,2360–2365`

Além disso, `:2462–2464` pode decidir diretamente por `pontualidade_das_pontas`, sem sequer chamar `aplicar_tolerancia`. A abstinência precisa anteceder ambos os caminhos e a leitura civil dos marcos. `app/ponto/motor_calculo_v2.py:2296,2335–2337,2440–2458,2461–2467` · `app/ponto/tolerancia.py:48–55`

### TypeError da CCT

**Coberto pelo aval mediante abstinência antes da consulta.** Apagar somente o fallback de `:2250` produz dois comportamentos incompatíveis com o 2120.

- Regime CCT recebe `None` em `regua_para` e levanta `TypeError`. `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–405`
- Demais regimes recebem `REGUA_LEGAL` e ainda podem descontar. A tolerância previamente fornecida também contorna a consulta. `app/core/regua_cct.py:401–411` · `app/ponto/motor_calculo_v2.py:2247–2253`

No fechamento, a exceção pula o colaborador ou é propagada como `RuntimeError`. Esse tratamento não representa pendência de pontualidade. `app/ponto/services/fechamento.py:1529–1537`

## 4. Contradições e alcance

**Bloqueio 1 — contrato dos testes avulsos.** Além do espião, há exigências explícitas de 120 minutos de antecipada no 12x36 e de 77 minutos de atraso e 20 de antecipada no Comercial, sem alimentação do dia julgado. A compatibilização exige fornecer dia julgado nesses cenários e preservar as expectativas numéricas. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58,69–71` · `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–78`

**Achado adicional — tolerância das extras.** Há consultas independentes da tolerância no 12x36, Partido diário/semanal e Comercial. Também podem consumir dia de origem civil. Devem entrar na conferência da proibição geral do 2120. `app/ponto/motor_calculo_v2.py:3105,3152–3154,3432–3435,3458–3460,3620–3626,3702–3707`

A retirada das leituras civis também exige atualizar o inventário contratual das ocorrências removidas, que rejeita registros obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:340–345,453–473`

**Conclusão:** o mecanismo de abstinência existe e o repasse de `_d_a` confere. O item retorna ao chat pelo conflito dos testes avulsos com a nova exigência de dia julgado. `x_aval.txt:2` · `app/ponto/motor_calculo_v2.py:1244–1257,2801–2806,2836` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58`

Ocorrência e impacto em produção [nao verificado]. Hash Git independente da identificação fornecida [nao verificado].

## 12/12 08:56 · sessao ba1b6d1259dd · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: devolver os itens divergentes ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE.** A cópia não implementa a regra do item (4) do aval 2120. O anexo pede que a tolerância sem dia julgado fique “não sei”/pendente e proíbe data civil como fallback; o código ainda usa data civil em `aplicar_tolerancia` e escolhe uma régua antes de chegar a ela. [x_aval.txt:1](x_aval.txt) [app/ponto/motor_calculo_v2.py:2247–2251,2360–2362)

1. **Repasse a `:2836`: diverge.** O laço agrupa por `_d_a` em `:2801` e seleciona turnos com `data_turno == _d_a` em `:2804–2806`, mas chama `calcular_periodo` sem `dia_jornada` em `:2836`. O parâmetro é aceito em `:3018` e `:3042`. [app/ponto/motor_calculo_v2.py:2801–2806,2833–2837,3018,3042]

2. **“Não sei”/pendência: não encontrei mecanismo no caminho do motor.** `aplicar_tolerancia` resolve a tolerância por `dia_jornada` ou pelo mapa do juiz; se ambos faltam, passa uma data civil à consulta, em `:2247–2251`. O precedente da célula em `regras.py` só registra a ausência quando `dia is None` e remove as rubricas de atraso e saída antecipada, em `:963–983`; isso não é um mecanismo mostrado para `aplicar_tolerancia`. **DIVERGE:** implementar a pendência no motor exigiria mecanismo que não aparece nesse caminho. [app/ponto/motor_calculo_v2.py:2247–2251] [app/ponto/calculador/regras.py:963–983]

3. **Chamadores e segunda via civil:**

   - Comercial e 12x36 passam por `_julgar_pontualidade`: a régua é obtida em `:2361–2362`; a via sem `pontas` chama `aplicar_tolerancia` sem `dia_jornada` em `:2461–2467`. Como a consulta da régua já ocorre antes, não fica coberto pelo aval de “passa dia julgado ou cai em não sei”. [app/ponto/motor_calculo_v2.py:2360–2362,2461–2467,3601,3859]
   - Zona 5 passa `dia_jornada=dia` e uma tolerância consultada para `dia`, em `:3364–3372`; esse trecho está coberto quando `dia` é o dia julgado. [app/ponto/motor_calculo_v2.py:3364–3372]
   - O caminho do calculador passa `dia_jornada=dia` em `regras.py:276–279`; quando não há dia, a célula registra a ausência e retira as rubricas em `:978–983`. [app/ponto/calculador/regras.py:276–279,963–983]
   - A segunda via civil permanece: `:2456` deriva `data_ref` de `localizar(entrada).date()` e `:2466–2467` chama `aplicar_tolerancia` sem `dia_jornada`. [app/ponto/motor_calculo_v2.py:2448–2458,2461–2467]
   - **CCT/TypeError:** `tolerancia_do_dia` chama `regua_para` para regime CCT, em `tolerancia.py:401–410`; `regua_para` levanta `TypeError` se a competência não for `date` válida, em `regua_cct.py:318–321`. O fallback atual evita esse caso usando data civil; removê-lo sem um estado “não sei” não fica coberto pelo aval. [app/ponto/tolerancia.py:24–30,401–410] [app/core/regua_cct.py:318–321]

4. **Contradição do vivo com o aval:** além do fallback civil em `:2250`, `_julgar_pontualidade` consulta a tolerância com o dia que `_dia_do_turno_do_par` fornece (`:2361–2362`), e conserva a via civil em `:2456–2467`. O aval 2120 proíbe data civil como fallback e determina que `:2836` receba `_d_a`. [x_aval.txt:1] [app/ponto/motor_calculo_v2.py:2247–2251,2360–2362,2448–2467,2801–2806,2833–2837]

O `r.md` e os anexos não foram encontrados como arquivos no workspace; considerei o conteúdo raspado da mensagem como fonte do aval e do relatório anterior. [nao verificado]

## 12/12 08:55 · sessao 7e1d15374f0f · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: devolver item 4 ao chat para definir a representacao da pendencia | onde: app/ponto/motor_calculo_v2.py:212

**DIVERGE no item (4).** O aval exige que, sem dia do juiz, a tolerância não decida e deixe uma pendência; não encontrei no motor ou na célula uma representação existente verificada para essa pendência específica. O precedente `Rubricas.nao_decide` existe no calculador, mas não está demonstrado como estado do resultado do motor ou da célula. Portanto, usá-lo nesses lugares exigiria uma integração ou representação ainda não verificada. `x_aval.txt:2` · [regras.py](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:672) · [motor_calculo_v2.py](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:212) · [models.py](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/escala/models.py:1626)

1. **Repasse de `_d_a`: coberto pelo aval, ainda ausente no vivo.** O laço recebe `_d_a`, pula `None` e seleciona turnos cujo `data_turno` coincide; a chamada de crédito em `:2836` ainda não o passa. A assinatura aceita `dia_jornada`, portanto o repasse é compatível com a interface existente. [motor_calculo_v2.py:2801](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2801) · [motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) · [motor_calculo_v2.py:3018](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3018)

2. **“Não sei”: precedente existente no calculador, bloqueio no motor/célula.** Quando `do_dia` recebe pontualidade sem `dia`, registra as duas rubricas em `Rubricas.nao_decide`, com causa, e as remove dos valores. Esse é um mecanismo já existente para a mesma ausência no calculador. No `PeriodoCalculo`, porém, os dois minutos começam em `0.0`; o veredito `indefinida` da célula está associado a outras causas. Não está verificado que algum deles represente a pendência de tolerância exigida pelo aval. [regras.py:963](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:963) · [regras.py:978](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:978) · [motor_calculo_v2.py:212](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:212) · [models.py:1626](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/escala/models.py:1626)

3. **Chamadores e vias civis:**

   | Caminho | Conferência |
   |---|---|
   | `_julgar_pontualidade` → `aplicar_tolerancia` | **Diverge no vivo:** obtém o primeiro elemento de `_dia_do_turno_do_par`, que pode ser civil, consulta a tolerância e a passa pronta, sem `dia_jornada`. Há também o ramo `pontualidade_das_pontas`, que usa essa mesma tolerância. O aval cobre levar o dia do juiz ou não decidir, mas a pendência no motor permanece bloqueada. [motor_calculo_v2.py:1040](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1040) · [motor_calculo_v2.py:2361](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2361) · [motor_calculo_v2.py:2461](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2461) |
   | Comercial e 12x36 com escala → `_julgar_pontualidade` | **Mesma divergência:** ambos encaminham ao método sem argumento de dia julgado. [motor_calculo_v2.py:3601](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3601) · [motor_calculo_v2.py:3859](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3859) |
   | Zona 5 do Partido, herdada pelo Partido Noturno | **Diverge quando falta a chave do juiz:** passa `dia_jornada=dia` e tolerância pronta, mas o mapa publicado pode ter recebido data civil. O aval cobre a correção; a representação da pendência segue bloqueada. [motor_calculo_v2.py:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661) · [motor_calculo_v2.py:3009](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3009) · [motor_calculo_v2.py:3370](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3370) · [motor_calculo_v2.py:3862](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3862) |
   | Calculador `pontualidade_do_dia` | **Coberto no caminho de `do_dia`:** encaminha `dia` e tolerância; `do_dia` declara `nao_decide` se falta `dia`. A proveniência de todo `dia` fornecido ao calculador é [nao verificado]. [regras.py:276](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:276) · [regras.py:965](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/calculador/regras.py:965) |
   | Dois testes diretos L-084 | **Cobertos pelo mapa do juiz nos testes:** não passam o argumento de dia. [test_l084_acusa_com_dia.py:22](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_l084_acusa_com_dia.py:22) |
   | Espião do teste 12x36 | **Segue o caminho divergente de `_julgar_pontualidade`:** repassa os argumentos recebidos. [test_12x36_atraso_pela_autoridade.py:47](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47) · [motor_calculo_v2.py:2466](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2466) |

   Retirar apenas `:2250` não satisfaz o aval: com regime CCT, `None` passado à régua provoca `TypeError`; fora desse regime, usa-se `REGUA_LEGAL`, e uma tolerância já fornecida também evita a consulta. No fechamento, a exceção é registrada e o colaborador é pulado, ou é propagada conforme a opção. A guarda de ausência de dia precisa ocorrer antes dessas decisões. [motor_calculo_v2.py:2244](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2244) · [tolerancia.py:24](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tolerancia.py:24) · [regua_cct.py:318](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:318) · [regua_cct.py:401](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/core/regua_cct.py:401) · [fechamento.py:1529](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/services/fechamento.py:1529)

4. **Contradições atuais com o aval:** além das duas vias civis acima, `_julgar_pontualidade` consulta marcos usando `e.date()`. A chamada de `:2836` também ainda omite `_d_a`. São pontos cobertos pela mudança autorizada, mas o estado de pendência necessário para completá-la permanece sem mecanismo verificado no motor ou na célula. `x_aval.txt:2` · [motor_calculo_v2.py:2295](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2295) · [motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836)

Identidade da cópia pelo Git: [nao verificado]. Ocorrência e impacto em produção: [nao verificado].

## 12/12 08:54 · sessao cc5dccdf587a · LIMPEZA-1-1212-0850 · censo · origem=Code

RESUMO: bloqueia 5 | proximo: preservar a lavra do HAIKU e fechar os ajustes de retirada | onde: app/api/views_mensageria.py:322

Auditoria somente leitura. O aval registra a sonda das 08:43, e o crontab anexado confirma o agendamento de `fabrica_estado.py --lavrar`. O hash Git da cópia, os logs, os snapshots atuais, as unidades systemd instaladas e a suite inteira ficam `[nao verificado]`. (limpeza_1_1212_0850.txt:1, crontab.txt:7) [nao verificado]

## 1. Os 19 scripts e o replay

Na busca pelo nome completo, pelo nome sem extensão e pelos imports da cópia, encontrei zero chamadores diretos dos 20 candidatos. Nenhum aparece no crontab fornecido. O replay é enumerado por glob em um teste, sem exigência de presença ou contagem. As duas ressalvas são os artefatos gerados pelo gate e pelo gerador do MAPA-JUIZES. (universo.txt:2–21, crontab.txt:1–108, bin/tests/test_suite_impacto.py:94–96, bin/gate_cobranca.sh:74–76, bin/gerar_mapa_juizes.py:66)

| Arquivo | Veredito e classificação das citações |
|---|---|
| `aplicar_o263_comp10.py` | **APAGA**. Fonte do próprio alvo em `bin/aplicar_o263_comp10.py:2`. |
| `censo_folha.py` | **APAGA**. Auto-uso em `bin/censo_folha.py:2`. O nome também identifica o CSV em `bin/censo_folha.py:44` e na prosa de `app/docs/ARVORE-NAO-COMMITADA.md:296`. |
| `converter_baixa.py` | **APAGA**. Auto-uso em `bin/converter_baixa.py:16`. Prosa em `app/docs/RELATO-ARQUIVO.md:16435`. |
| `diff_o119_frota.py` | **APAGA**. Fonte do próprio alvo em `bin/diff_o119_frota.py:1`. |
| `diff_o124_frota.py` | **APAGA**. Auto-uso em `bin/diff_o124_frota.py:75`. |
| `gate_cobranca.sh` | **APAGA COM AJUSTE**. O shell é o escritor encontrado do bloco do TICKETS. Marcar o bloco como fotografia histórica em `app/docs/TICKETS.md:2` e corrigir a proveniência que o módulo ainda imprime em `app/core/gate_cobranca.py:95`. O selo importa o módulo Python e testa a preservação do bloco pelo placar. Auto-uso e import de saída em `bin/gate_cobranca.sh:4–8,50,78`. Prosa em `app/docs/TICKETS.md:2–3,1083`, `app/docs/BACKLOG.md:1759` e `app/docs/RELATO-ARQUIVO.md:1498,1503,32985,47883`. (bin/gate_cobranca.sh:74–76, app/core/tests/test_gate_cobranca.py:13,97–102,106–115) |
| `gerar_mapa_juizes.py` | **APAGA COM AJUSTE**, condicionado a manter uma via de geração. O script é o escritor encontrado do MAPA-JUIZES. O publicador lê o artefato e o selo exige os juízes declarados e a marca `GERADO de`. A instrução de regeneração está em `app/docs/MAPA-JUIZES.md:3–5` e em um pendente aberto, `app/docs/PENDENTES_RONALD.json:497–504`. Auto-uso em `bin/gerar_mapa_juizes.py:5–7`. Prosa em `app/docs/TICKETS.md:584`, `app/docs/BACKLOG.md:1626` e `app/docs/RELATO-ARQUIVO.md:37631,42810`. (bin/gerar_mapa_juizes.py:66, bin/relato.sh:234, bin/tests/test_mapa_juizes.sh:43–61) |
| `pista_lock.sh` | **APAGA**. Auto-uso e nome do lock em `bin/pista_lock.sh:7–14`. Prosa em `app/docs/RELATO.md:5375` e `app/docs/RELATO-ARQUIVO.md:39289`. |
| `r3_turno_aberto_alcanca.py` | **APAGA**. Fonte do próprio alvo em `bin/r3_turno_aberto_alcanca.py:2`. |
| `rejulgar_o118_col221.py` | **APAGA**. Prosa em `app/docs/BACKLOG.md:2226`. |
| `relavrar_o118_col221.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o118_col221.py:1`. |
| `relavrar_o119_col221.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o119_col221.py:1`. |
| `relavrar_o120_col221_09.py` | **APAGA**. Fonte do próprio alvo em `bin/relavrar_o120_col221_09.py:1`. |
| `remedir_congelados_placar_e.py` | **APAGA**. Fonte do próprio alvo em `bin/remedir_congelados_placar_e.py:1`. |
| `restore_badge_linha_09_10.py` | **APAGA**. Lê o JSON v3 do snapshot que sai junto. Prosa em `app/docs/BACKLOG.md:2663` e `app/docs/RELATO-ARQUIVO.md:42716,57740`. (bin/restore_badge_linha_09_10.py:24–26, bin/snapshot_badge_linha_09_10.py:38–39) |
| `reverter_o122.sh` | **APAGA**. O cron antigo é prosa histórica em `app/docs/BACKLOG.md:1644`. Outras citações em `app/docs/RELATO-ARQUIVO.md:29625,30246`. O crontab anexado vai de `crontab.txt:1` a `crontab.txt:108`. |
| `snapshot_badge_linha_09_10.py` | **APAGA**. O restore que sai junto lê a foto v3 que o snapshot escreve. (bin/snapshot_badge_linha_09_10.py:38–39,71–72, bin/restore_badge_linha_09_10.py:24–26) |
| `snapshot_o118_col221.py` | **APAGA**. Fonte e escrita da foto em `bin/snapshot_o118_col221.py:13,30`. |
| `txt_antes_badge_linha.py` | **APAGA**. Prosa em `app/docs/RELATO-ARQUIVO.md:42685,42718,45091`. Escrita da foto em `bin/txt_antes_badge_linha.py:80–81`. |
| `suite_impacto_replay.py` | **APAGA**. O teste copia `suite_impacto*` por glob e executa `suite_impacto.py`. O import em `suite_impacto_replay.py` sai do replay em direção à suite. A citação abreviada é prosa em `app/docs/RELATO-ARQUIVO.md:58954`. (bin/tests/test_suite_impacto.py:94–96,125–129, bin/suite_impacto_replay.py:10) |

**Bloqueio do MAPA-JUIZES.** Rodei o selo em leitura. A cópia já retorna `RED (1)` por faltar `ponto/juiz_dia_aberto.py::dia_aberto_descontada_a_sobra`. A geração em memória inclui esse juiz, mas troca a frase `lavra C13` por `LAVRA o sinal de BATIDA (C13)`, que falharia na asserção textual de outro teste. Antes de retirar o gerador, acertar a prosa na fonte, gerar o mapa e testar os dois contratos. A busca não encontrou substituto para essa geração. (app/core/juizes.py:221,1239–1241, app/docs/MAPA-JUIZES.md:27, bin/gerar_mapa_juizes.py:49–53,66, bin/tests/test_mapa_juizes.sh:43–61, app/ponto/tests/test_guardas_par_relampago.py:34–41)

## 2. FABRICANTE

**Bloqueio da lavra.** O cron das `:25` chama o medidor de host, que lê `esteira.pausada` e `logs/vigia_esteira.estado` e entrega JSON a `lavrar_fabrica`. Esse é o único escritor específico encontrado de `fabricante_estado` e `pacotes_caidos` em `MetricaSnapshot`, no escopo `frota`, por data. `HAIKU-A-FABRICA-ESTA-LIGADA` é a justificativa de `FORA_DE_PIPELINE['lavrar_fabrica']`. O agendamento efetivo é o RAW e seu papel é `lavra`. O aval preserva essa cadeia enquanto houver leitor vivo. (limpeza_1_1212_0850.txt:1, crontab.txt:7, app/config/crons.py:313–314,769,1170–1177,2333–2336, bin/fabrica_estado.py:24–76, app/inteligencia/management/commands/lavrar_fabrica.py:21–22,44–64)

| Leitor | Chamador e efeito sem a fonte |
|---|---|
| **Vivo. API e chat HAIKU** | `/chat/` e `/api/perguntar/` chamam `contexto_do_chat`, que sempre acrescenta `como_esta_a_fabrica`. A ferramenta chama `/api/mensageria/fabrica/`. Sem novas lavras, continua vindo o último snapshot com sua data. Sem `fabricante_estado`, a API responde `desconhecido`. Sem `pacotes_caidos`, omite contagem, motivos e data dos caídos. Apagar `lavrar_fabrica.py` também quebra o import das constantes pela view. Se a consulta HTTP falhar, a ferramenta entrega `desconhecido` com `core_indisponivel`. (mensageria/config/urls.py:13–14, mensageria/nucleo/views.py:101–102,146–147, mensageria/nucleo/ferramentas.py:333–352,395, mensageria/nucleo/core_client.py:145–149,385–394, app/api/urls.py:22, app/api/views_mensageria.py:319–349) |
| **Vivo. ESTADO**, com retirada expressa da seção | Timer → serviço → `relato.sh` → `gerar_estado.py`. A seção lê o medidor direto e mostra ligada ou desligada, com dono, motivo, saída e caídos no ramo desligado. Apagar o módulo primeiro derruba a geração do ESTADO inteiro. Retirar o bloco, o título e o argumento de interpolação juntos. (limpeza_1_1212_0850.txt:1, bin/hasner-relato.timer:6, bin/hasner-relato.service:15, bin/relato.sh:53,229, bin/gerar_estado.py:192–211,347–349,403) |
| **Vivo. Censo do placar**, bloqueio de `fabricante_alvo.py` | `placar_code.sh` executa `censo_registro.py`, que importa `ja_commitadas` e `declarados`. A primeira tem fallback vazio. O segundo import falha se o módulo sumir, e o placar imprime vazios `itens_livres_por_familia` e `alvos_mortos`. Os três selos do seletor também o importam, carregam ou executam. (bin/placar_code.sh:336–338, bin/censo_registro.py:23–48,84–90, bin/tests/test_fabricante_seco.sh:17–24,92, bin/tests/test_fabricante_backlog.sh:21,53–54, bin/tests/test_fabricante_le_a_ordem.sh:22,58–62) |
| **Vivos. Golden e inventários do HAIKU** | O golden testa estado, ausência, idade, caídos por motivo e ligação ao contexto. `HAIKU-DENTES.md` e `PROMPT_GERADO.md` inventariam a ferramenta. O dashboard de inteligência consulta seus próprios KPIs. Outro dashboard ligado às duas chaves `[nao verificado]`. (mensageria/nucleo/tests/test_fabrica_ligada.py:37,48,60,67,75, app/docs/HAIKU-DENTES.md:43, mensageria/nucleo/PROMPT_GERADO.md:80, mensageria/nucleo/tests/test_prompt_gerado.py:20–26, app/inteligencia/views.py:55–126) |

| Arquivo ou saída | Escritores e leitores |
|---|---|
| `esteira.pausada` | `pausar.sh` lê, grava e solta. O medidor sem a flag relata ligada. O cron do vigia da árvore e a trava perdem a guarda de pausa. O vigia da esteira pode voltar a alarmar sem pausa alternativa com dono. O veredito do CLI perde `PAUSADA` e o contador do placar volta ao diagnóstico pelo log. O leitor `fabricante.sh` sai com o executor. **Preservar a flag.** (bin/pausar.sh:44–48,63,81–92, bin/fabrica_estado.py:26–39, app/config/crons.py:296, bin/vigia_arvore.sh:16, bin/trava.sh:41, app/core/esteira_vigia.py:476–494,522–536, bin/esteira.sh:62–66, bin/trava_a_vazia.sh:52–65, bin/fabricante.sh:49) |
| `logs/vigia_esteira.estado` | `passada` e `auto_revert` leem e gravam a memória pelo vigia. Sem o arquivo, o vigia parte de memória vazia e o medidor devolve zero caídos e motivos vazios. **Preservar.** (bin/hasner-esteira.timer:7, bin/hasner-esteira.service:15, bin/vigia_esteira.sh:11, app/core/esteira_vigia.py:46,769–773,813–816,1316,1340,1532,1649, bin/fabrica_estado.py:44–58) |
| `logs/fabricante.log` | O executor e o serviço escrevem. O placar chama `trava_a_vazia.sh`, que, sem o log, imprime `horas_trava_A_vazia=?`. Sem novas escritas, o resultado continua baseado no último carimbo disponível. O alarme antigo usa o log como razão auxiliar e segue exercitado por teste. O selo do comboio exige o alarme de sessão no crontab e veda a chamada de rotina ao antigo. **Preservar o log que o placar lê.** (bin/fabricante.sh:21,28–29,164,186, bin/hasner-fabricante.service:15–16, bin/placar_code.sh:354–369, bin/trava_a_vazia.sh:21–41, bin/alarme_sem_fatia.sh:36,91–96, bin/tests/test_alarme_conta_fato.sh:23, bin/tests/test_alarme_vigia_a_sessao.sh:30–60) |
| `logs/fabricante_usados.txt` | O executor cria e anexa IDs. O sorteio do seletor perde o histórico se o arquivo faltar. `esteira.sh` lê e calcula `_livres`, que fica sem uso na saída. O censo do placar usa `ja_commitadas` e `declarados`. (bin/fabricante.sh:22,27,173, bin/fabricante_alvo.py:42–47,287–289, bin/esteira.sh:74–82, bin/censo_registro.py:27,43) |
| `logs/fabricante_secas.txt` e `/tmp/fabricante.lock` | Contador e lock são lidos ou gravados pelo executor. As dependências encontradas morrem com a corrida. Estado atual desses arquivos `[nao verificado]`. (bin/fabricante.sh:28,105–116) |
| `logs/fila_esteira.txt` e `.esteira/` | O executor e o prompt põem fatias na fila. O vigia também escreve a fila. Vigia, integrador, slots, seletor, status e placar de tickets leem a população de fatias. Sem a fonte, perdem a fila explícita. **Preservar.** (bin/fabricante.sh:150–186, bin/fabricante_prompt.md:27–42,67–69, app/core/esteira_vigia.py:1352,1483–1486,1531, app/core/integrador_lote.py:533,574,604, bin/fabricante_alvo.py:122, bin/esteira_slots.sh:49, bin/esteira.sh:23, bin/esteira_status.sh:12,40, app/core/placar_tickets.py:75) |
| `pacotes_caidos=` do CLI | `esteira_classes.py` escreve em stdout. `esteira_status.sh` perderia a linha de classes, e `refabricar.sh --todas` perderia o resumo final. O leitor `fabricante.sh` sai com o executor. Uso atual dos CLIs `[nao verificado]`. (bin/esteira_classes.py:261–268, bin/esteira_status.sh:121–124, bin/refabricar.sh:75–79, bin/fabricante.sh:136) |
| `logs/fabrica_estado.log` e rastros do cron | O crontab redireciona stdout e stderr. Leitor específico desse log `[nao verificado]`. O envelope escreve o JSONL, a marca em curso e o carimbo de fim. O deploy lê marcas em curso. O placar e a medição de duração leem o JSONL. Depois de retirar o cron, uma corrida remanescente no dia pode aparecer como `ORFAO`. (crontab.txt:7, bin/cron_run.sh:5–25, bin/deploy.sh:108–113, bin/crons_duracao.py:54–75, app/core/management/commands/pipeline_placar.py:39–51,110–137,151–157) |
| `app/docs/RELATO.md` | O executor envia alarmes pela porta compartilhada `no_relato`, que continua sendo usada pelo vigia. O publicador lê o RELATO, e o alarme de sessão lê seu topo. Sai a emissão do executor quando ele sair. O RELATO recebe a nota dos leitores sobreviventes pedida pelo aval. (bin/fabricante.sh:44,113, app/core/esteira_vigia.py:819–847,1638, bin/relato.sh:231, bin/tests/test_alarme_vigia_a_sessao.sh:63–64, limpeza_1_1212_0850.txt:1) |

O prompt do fabricante continua exigido pela guarda de commit/push, pelo selo de baixa diferida e pelo de lançadores. `FABRICANTE.md` é o histórico do sorteio. `CLAUDE.md` e a skill de RELATO orientam a trilha e a separação dos pendentes. A regra de filtro tem selo próprio. Esses pontos continuam no recorte preservado. (bin/fabricante.sh:158, bin/pre-push.sh:38, bin/tests/test_lei_akita.sh:33,61, bin/tests/test_baixa_diferida_host.sh:34, bin/tests/test_smoke_lancadores.sh:17–50, app/docs/FABRICANTE.md:1–5, CLAUDE.md:94,282, .claude/skills/relato-e-pendentes/SKILL.md:3,21–22, app/core/fila_pendentes.py:25–44, app/core/tests/test_selo_pendentes_so_decisao.py:39–55)

**Bloqueio do executor.** O `.service` ainda declara `ExecStart=.../bin/fabricante.sh`, e o `.timer` declara execução a cada 30 minutos com `Persistent=true`. O aval e o RELATO histórico registram o desligamento. O estado atual da unidade instalada é `[nao verificado]`. Retirar o chamador systemd antes do shell, e no mesmo pacote corrigir o veredito de `esteira.sh` que ainda indica o shell como cura. (limpeza_1_1212_0850.txt:1, app/docs/RELATO-ARQUIVO.md:9941, bin/hasner-fabricante.timer:7–12, bin/hasner-fabricante.service:14–16, bin/esteira.sh:74–82)

## 3. Comboio e proibições

A interseção **de caminhos a editar ou apagar** com o comboio listado é zero. As referências abaixo cruzam a fronteira do comboio como leitura, import ou verificação. (universo.txt:2–76, limpeza_1_1212_0850.txt:1)

| Arquivo protegido | Cruzamento |
|---|---|
| `app/chamados/models.py` | Importado por `censo_folha.py` e `snapshot_o118_col221.py`. O replay lê o objeto Git e imprime patch em stdout. (universo.txt:23, bin/censo_folha.py:12, bin/snapshot_o118_col221.py:9, bin/suite_impacto_replay.py:30–32,45–46) |
| `app/folha/export.py` e `app/folha/porta_export.py` | O censo importa o primeiro. `txt_antes_badge_linha.py` importa ambos. (universo.txt:37–38, bin/censo_folha.py:9, bin/txt_antes_badge_linha.py:25–27) |
| `app/ponto/services/fechamento.py` | Importado por `aplicar_o263_comp10.py`, pelos dois diffs de frota e pelas três relavras candidatas. (universo.txt:47, bin/aplicar_o263_comp10.py:23, bin/diff_o119_frota.py:15, bin/diff_o124_frota.py:30, bin/relavrar_o118_col221.py:16, bin/relavrar_o119_col221.py:15, bin/relavrar_o120_col221_09.py:17) |
| `bin/suite_impacto_host.sh`, `bin/tests/test_furo_encadeado_ao_cartorio.sh` | O primeiro descobre a bateria automaticamente. O segundo lê o encadeado do Cartório e dispensa ajuste pela retirada do RAW da Fábrica. (universo.txt:58,71, bin/suite_impacto_host.sh:5–23, bin/tests/test_furo_encadeado_ao_cartorio.sh:30–43) |
| `bin/acorda.py`, `/home/ronald/despertador/acorda_code.sh`, `bin/alarme_sessao_ociosa.py` | Protegidos pelo aval e presentes no crontab raspado. O selo de sessão e o teste do B3 têm dependência do alarme. (limpeza_1_1212_0850.txt:1, crontab.txt:6,107–108, app/config/crons.py:311–312,2301–2302, universo.txt:60–61, bin/tests/test_alarme_vigia_a_sessao.sh:30–38, bin/tests/test_b3_solta_sozinho.sh:23) |
| `esmeril_espelho`, `pautas_do_esmeril` e os cinco `bin/esmeril_*_censo.py` | Os dois commands de produto têm crons próprios. Os censos de batida, célula, chamado, turno e vínculo, seus artefatos e os selos do comboio ficam fora da retirada. (limpeza_1_1212_0850.txt:1, crontab.txt:85–86, app/config/crons.py:640,643, bin/esmeril_familias.py:38, universo.txt:65–70) |

Nove caminhos do comboio constam do anexo e estão ausentes na cópia. A proteção do aval segue valendo. Seu conteúdo fica `[nao verificado]`, inclusive o de `bin/tests/test_alarme_crontab.sh`. (universo.txt:29,34–36,42–43,50–51,59, limpeza_1_1212_0850.txt:1)

## 4. Selos, diagrama e crontab

- **Bloqueio da instalação.** `install` substitui o crontab inteiro. No ensaio em memória com a sombra às `04:11` do anexo, retirar o RAW reduziu o render de 105 para 104 linhas gerenciadas. Ambos os renders omitem as duas entradas protegidas de despertador e ACORDA. O render puro também recusou a sombra da cópia: 5188 s exigiriam `03:56`, antes do piso `04:05`. A exceção de instalação preserva somente a linha da sombra enquanto a marca estiver vigente. O diff de uma eventual instalação precisa preservar as duas entradas protegidas e retirar só a linha autorizada. (crontab.txt:7,11,107–108, bin/crons.sh:23–40, app/config/crons.py:259–277,1928–1959,2008–2009, app/config/crons_duracao.json:78, app/core/management/commands/crons.py:91–119, app/core/tests/marca_cron15.py:30,63–65)
- **Contrato da lista.** Quando houver destino aprovado para a lavra, a retirada do agendamento alcança `app/config/crons.py:313–314` e `:2333–2336`. O B6.1 exige `FORA_DE_PIPELINE` enquanto `lavrar_fabrica` existir fora do pipeline e rejeita entrada órfã se o command sair. O selo do Tabuleiro cobra papel para cada entrada. O selo de duração cobre os RAW. A chave `fabrica_estado.py` no JSON de duração é histórica e o medidor preserva medições antigas. (app/config/crons.py:1170–1177, app/chamados/tests/test_contract_crons.py:214–237,369–383, app/core/tests/test_contract_tabuleiro.py:15–28, app/config/crons_duracao.json:29, bin/crons_duracao.py:77–98)
- **Diagrama.** O selo compara `ARQUITETURA.mmd` e `MAPA.md` com o gerador. A comparação dos blocos afetados em memória deu saída idêntica com e sem esse RAW. O pipeline seleciona `cmd` e o Tabuleiro e os vigias desenham outros papéis. Assim, a retirada desse agendamento dispensa edição nos dois documentos e no selo. O MAPA-JUIZES tem o contrato próprio descrito no item 1. (app/core/management/commands/gerar_diagrama.py:164–172,242–268,376–408,903–924, app/core/tests/test_selo_diagrama_do_codigo.py:29–60, bin/tests/test_mapa_juizes.sh:13–19,43–61)
- **Pasta `bin/`.** Régua e runner de host descobrem `test_*.sh` automaticamente. `test_parei_estaciona_so_a_obra`, `test_grep_q_sem_sigpipe`, `test_rm_com_guarda`, `test_vigia_arvore_delega_no_relato`, `test_trava_teste`, `test_recursos_sourced`, `test_artefato_de_estado`, `test_montagem_vem_do_arvore_do_push`, `test_fonte_unica_antes_do_uso` e `test_ensaio_fora_do_postgres_de_prod` varrem o conjunto existente. A allowlist de artefatos exige os caminhos nela nomeados, e nenhum dos 20 está nela. O diff de `bin/` seleciona suite inteira, e a proporção julga também deleções como classe A quando o caminho está fora da allowlist. (bin/regua.sh:138, bin/suite_impacto_host.sh:5–23, bin/tests/test_parei_estaciona_so_a_obra.sh:432–434, bin/tests/test_grep_q_sem_sigpipe.sh:17–27, bin/tests/test_rm_com_guarda.sh:43–60, bin/tests/test_vigia_arvore_delega_no_relato.sh:65–72, bin/tests/test_trava_teste.sh:40–60, bin/tests/test_recursos_sourced.sh:38–44, bin/tests/test_artefato_de_estado.sh:45–48,110–139, bin/tests/test_montagem_vem_do_arvore_do_push.sh:35,48–65, bin/tests/test_fonte_unica_antes_do_uso.sh:54,74–75, bin/tests/test_ensaio_fora_do_postgres_de_prod.sh:65–73, bin/suite_impacto.py:93–100, bin/selo_proporcao.py:110–119,151–174)

## 5. Wrapper e ordem

- **Só Opus, se houver mudança.** `app/config/crons.py` é vedado diretamente pelo wrapper. `CLAUDE.md` e `.claude/` também. `bin/tests/test_lei_akita.sh` cai no JUIZ-FECHADA porque nomeia `c

[truncado em 20000 de 23257 caracteres]

## 12/12 08:53 · sessao 88e850fdd2a1 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4) do aval 2120.** A cópia já tem um canal para declarar “pontualidade não julgada”. Falta ligá-lo à ausência do dia do juiz. Retirar só o fallback de `:2250` deixa a via civil de `_julgar_pontualidade`, a da Zona 5 e o erro da CCT. `x_aval.txt:1–2` · `app/ponto/motor_calculo_v2.py:1244–1257,2244–2253,2361–2365,2461–2467,2661,3364–3374` · `app/core/regua_cct.py:318–321,401–405`

**1. Repasse de `_d_a`.** Em `:2801`, `_d_a` é a chave do grupo de períodos abertos. O laço pula `None` e seleciona os turnos do juiz cujo `t.data_turno == _d_a`. Em `:2836`, a chamada ainda omite `dia_jornada`. O repasse `dia_jornada=_d_a` cabe na assinatura existente. `app/ponto/motor_calculo_v2.py:2795–2806,2833–2839,3018`

**2. Mecanismo existente para “não sei”.** O motor já usa `PeriodoCalculo.alertas` para declarar **“pontualidade não julgada”** quando o turno está aberto ou o par é nulo. O espelho lê esses alertas como inconsistência. Esse é o canal existente para sinalizar a pendência sem criar um campo. O zero sozinho é indistinguível do valor inicial de atraso e antecipada. No calculador, `Rubricas.nao_decide` já registra exatamente a falta de `dia=` e retira as duas rubricas do resultado. Na célula, `trabalha=None` significa trabalho/folga indeterminado. `app/ponto/motor_calculo_v2.py:212–213,248,1244–1257,2388–2393` · `app/ponto/services/espelho.py:659–667` · `app/ponto/calculador/regras.py:672–677,963–989` · `app/escala/models.py:1696–1700`

**3. Chamadores de `aplicar_tolerancia` e efeito de retirar `:2250`.**

| Caminho | Conferência |
|---|---|
| `_julgar_pontualidade`, chamado pelo Comercial e pelo 12x36 com escala | **Diverge.** Os dois chamadores deixam `dia_jornada` para trás. `:2361` usa `[0]` da tupla cujo fallback é civil e `:2362` já escolhe a tolerância. Com pontas, `:2464` julga diretamente. Sem pontas, `:2466–2467` passa a tolerância pronta, sem passar o dia. A guarda precisa vir antes dos dois ramos. `app/ponto/motor_calculo_v2.py:1033–1040,2255,2361–2365,2461–2467,3501,3601,3848–3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Coberto quando o dia veio do juiz. Diverge quando veio do fallback.** Passa `dia_jornada=dia` e a tolerância pronta, mas o mapa publicado pode carregar a data civil de `:2661`. `app/ponto/motor_calculo_v2.py:2661,2740–2742,3009,3238–3249,3316–3319,3364–3374,3862–3869` |
| `pontualidade_do_dia`, pelo método emprestado, via `do_dia` e `pontualidade_no_dia` | **Coberto quanto ao repasse.** Encaminha `dia_jornada=dia`. `do_dia` registra `nao_decide` quando recebe pontualidade sem dia. A releitura que chama `pontualidade_no_dia` conta `Censo.sem_dia` e pula o período sem chave antes de julgar. Os dois caminhos leem o mapa publicado, portanto a ressalva de `:2661` também vale aqui. `app/ponto/calculador/regras.py:114,276–279,963–989` · `app/ponto/calculador/alimentacao.py:275–280,595–607,627–633` · `app/ponto/calculador/periodo.py:464–467,604–611,808–813` · `app/ponto/motor_calculo_v2.py:2661,2742,3009` |
| Duas chamadas diretas dos testes L-084 | **Cobertas quanto ao dia.** Ambas preenchem `_dia_turno_juiz_calc` pela entrada. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste avulso 12x36 | **Diverge.** Repassa a chamada real sem dia julgado e exige 40 minutos de atraso. O aval exige pendência nesse cenário. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:30–42,47–58` · `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467` · `x_aval.txt:1–2` |

**CCT — diverge.** Se a remoção do fallback deixar `None` chegar a `regua_para`, a validação levanta `TypeError`. No fechamento, a exceção é registrada e o colaborador é pulado, ou a falha é propagada como `RuntimeError`. Fora de CCT, a consulta com `None` usa `REGUA_LEGAL` e ainda pode calcular desconto. A condição do aval precisa ser aplicada antes de consultar a régua ou usar uma tolerância pronta. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/services/fechamento.py:1529–1537`

**4. Outras contradições no vivo.** `_julgar_pontualidade` também usa data civil para ler os marcos e ancorar os previstos de entrada e saída. Ainda no motor, a HE avulsa do 12x36 consulta a tolerância com `dia_par`, que aceita a mesma via civil quando falta `dia_jornada`. O repasse em `:2836` resolve a entrada desse caminho para o crédito do aberto, e os demais pontos continuam dependendo da origem do dia. `app/ponto/motor_calculo_v2.py:1033–1040,2291–2299,2334–2340,2433–2459,2836,3103–3106,3151–3154`

Ocorrência, impacto e visibilidade da pendência em produção [nao verificado].

## 12/12 08:51 · sessao 98aef78bd62a · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver o item (4) ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE no item (4) do aval 2120.** O repasse de `_d_a` cabe na assinatura atual. A tolerância ainda pode decidir pela data civil, e a falta do dia do juiz ainda não gera uma pendência de pontualidade no motor. `x_aval.txt:1–2` · `app/ponto/motor_calculo_v2.py:2244–2253,2361–2365,2461–2467,2801–2806,2836,3018`

**1. Repasse de `_d_a`.** Em `:2801`, `_d_a` é a chave do período aberto. O laço pula `None` e seleciona os turnos do juiz com `t.data_turno == _d_a`. Em `:2836`, `calcular_periodo` ainda recebe só o par e os intervalos. A assinatura já aceita `dia_jornada=_d_a`. `app/ponto/motor_calculo_v2.py:2795–2806,2833–2836,3018`

**2. “Não sei” existente.** O motor já representa a **ausência do dia** com o `None` do segundo elemento de `_dia_do_turno_do_par`. Para sinalizar uma **recusa de pontualidade**, já existe `PeriodoCalculo.alertas`, usado quando falta informação para identificar a cabeça do turno. O caso específico de dia ausente ainda carece desse sinal: `aplicar_tolerancia` devolve dois números e recorre à data civil quando precisa buscar a régua. Na célula, `trabalha=None` e o veredito `indefinida` expressam dúvida sobre trabalho ou folga. A recusa explícita para a falta de `dia=` já existe no **calculador**, em `Rubricas.nao_decide`: `do_dia` registra o motivo e retira as duas rubricas. `app/ponto/motor_calculo_v2.py:212–213,248,1025–1040,2244–2253,2388–2393` · `app/escala/models.py:1696–1700,1764–1765` · `app/ponto/status_dia.py:128–134` · `app/ponto/calculador/regras.py:672–677,963–989`

**3. Todos os chamadores de `aplicar_tolerancia` na cópia.**

| Chamador | Conferência com o aval |
|---|---|
| `_julgar_pontualidade`, via Comercial e 12x36 com escala | **Diverge.** Os dois repasses omitem `dia_jornada`. Em `:2361–2362`, `[0]` de `_dia_do_turno_do_par` admite data civil. A régua já resolvida decide diretamente em `pontualidade_das_pontas` quando há pontas, ou entra pronta em `aplicar_tolerancia` em `:2466–2467`. Retirar `:2250` deixa ambos os ramos ativos. `app/ponto/motor_calculo_v2.py:1038–1040,2255,2361–2365,2461–2467,3601,3848–3859` |
| Zona 5 do Partido, herdada pelo Partido Noturno | **Coberto quando o dia vem do juiz. Diverge quando vem do fallback.** Passa `dia_jornada=dia` e a régua pronta. O mapa publicado que alimenta esse `dia` pode receber a data civil em `:2661`. `app/ponto/motor_calculo_v2.py:2661,2740–2742,3009,3238–3249,3316–3319,3364–3374,3862–3869` |
| `pontualidade_do_dia`, via `pontualidade_no_dia` e `do_dia` | **Coberto para dia julgado e para a recusa explícita de `do_dia`.** O método emprestado recebe `dia_jornada=dia`. A releitura por período pula e conta a chave ausente em `Censo.sem_dia`. Se o mapa já vier preenchido com data civil, esse caminho também a aceita. `app/ponto/calculador/regras.py:114,276–279,965–983` · `app/ponto/calculador/periodo.py:464–467,604–613,808–810` · `app/ponto/motor_calculo_v2.py:2661,2742,3009` |
| Duas chamadas diretas dos testes L-084 | **Cobertas.** Os testes preenchem o mapa do juiz antes da chamada. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **Diverge.** O espião repassa os argumentos da chamada avulsa, que roda sem dia julgado. O teste exige chamada e atraso de 40 minutos. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58` · `app/ponto/motor_calculo_v2.py:2361–2362,2466–2467,3848–3859` |

**CCT.** Se a única mudança for retirar o fallback de `:2250` e deixar `None` chegar à consulta, `regua_para` levanta `TypeError` em regime CCT. No fechamento, a falha é registrada e o colaborador é pulado, ou a falha sobe como `RuntimeError` com `propagar_falha=True`. Nos demais regimes, a régua legal ainda permite calcular desconto. A guarda de dia ausente precisa anteceder também o uso de tolerância já fornecida. `app/ponto/motor_calculo_v2.py:2244–2253` · `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–411` · `app/ponto/services/fechamento.py:1529–1537`

**4. Outras leituras civis.** `_julgar_pontualidade` ainda busca e ancora marcos pela data da batida. A tolerância de HE também recebe um dia potencialmente civil no 12x36 avulso e nos agrupamentos mensais de Partido e Comercial. A retirada de `:2250` deixa essas leituras ativas. Nas consultas rastreadas, a régua passa por `tolerancia_no_motor` e `tolerancia_do_dia`. `app/ponto/motor_calculo_v2.py:2295–2296,2334–2337,2440–2459,2661,3105,3151–3154,3247–3249,3432–3436,3454–3460,3620–3626,3702–3708` · `app/ponto/tolerancia.py:24–30`

Identidade Git da árvore, ocorrência em produção e impacto para o operador [nao verificado].

## 12/12 08:51 · sessao 57632fbc16d7 · - · - · origem=Ronald (tmux)

**Crontab.** No anexo numerado a partir de `# GERADO`, o alarme está em `crontab.txt:6`, a Fábrica em `:7`, a sombra em `:11`, os dois crons de esmeril em `:85–86`, e despertador e ACORDA em `:107–108`. A cópia tem as mesmas 105 identidades de cron gerenciado na mesma ordem, usando em memória o horário da sombra fornecido. Retirar o RAW remove uma linha do render, que segue sem as duas entradas protegidas. O `install` sobrescreve o crontab todo e o render recebe do host somente a linha da sombra quando a marca se aplica. O diff do pouso deve preservar `:107–108`. `bin/crons.sh:23–40`, `app/config/crons.py:2008–2009`, `app/core/management/commands/crons.py:91–119`. O render puro da cópia recusa a sombra de 5188 s, com início calculado às 03:56 e piso 04:05. A marca vale até 12/12 inclusive. `app/config/crons_duracao.json:78`, `app/config/crons.py:259–277`, `app/core/tests/marca_cron15.py:30,63–65`.

**Selos.** Retirada do agendamento envolve RAW e papel `lavra`, `app/config/crons.py:313–314,2333–2336`. `FORA_DE_PIPELINE['lavrar_fabrica']` tem de acompanhar a permanência ou retirada do command segundo `app/chamados/tests/test_contract_crons.py:214–237`. O Tabuleiro cobra papel para cada cron em `app/core/tests/test_contract_tabuleiro.py:15–28`. A prova em memória confirmou igualdade antes/depois em `bloco_pipeline`, `bloco_tabuleiro`, `bloco_vigias` e `contadores_declarados`. O RAW fica fora do pipeline por ter apenas `raw`, e seu papel `lavra` fica fora das contagens desenhadas. `app/config/crons.py:102–109`, `app/core/management/commands/gerar_diagrama.py:164–172,242–268,376–408,903–924`, `app/core/tests/test_selo_diagrama_do_codigo.py:29–60`. `app/config/crons_duracao.json:29` é medição histórica preservada pelo mesclador e pode reaparecer durante a janela a partir de log antigo. `bin/crons_duracao.py:54–75,77–98`, `app/config/crons.py:2370,2386–2387`.

**Pasta bin/.** Os runners descobrem selos do host por `test_*.sh`, sem lista nominal. `bin/regua.sh:138`, `bin/suite_impacto_host.sh:5–23`. Os selos genéricos que varrem os scripts existentes são `bin/tests/test_parei_estaciona_so_a_obra.sh:432–434`, `test_grep_q_sem_sigpipe.sh:17–27`, `test_rm_com_guarda.sh:43–60`, `test_vigia_arvore_delega_no_relato.sh:65–72`, `test_trava_teste.sh:40–60,85`, `test_recursos_sourced.sh:38–44`, `test_artefato_de_estado.sh:45–48,80–90,99–139`, `test_montagem_vem_do_arvore_do_push.sh:35,48–65`, `test_fonte_unica_antes_do_uso.sh:54,74–75` e `test_ensaio_fora_do_postgres_de_prod.sh:65–73`. Nenhum exige alteração pela retirada dos alvos verificados. O selo de proporção inclui deleções e classifica como A ao achar arquivo de `bin/` fora da allowlist. `bin/selo_proporcao.py:110–119,151–174`.

**Comboio e Opus.** Interseção nominal zero entre os 20 candidatos, os arquivos da Fábrica e os ajustes concretos, e os caminhos protegidos em `universo.txt:23–76`. `bin/suite_impacto_host.sh` permanece protegido em `universo.txt:58`, `test_alarme_vigia_a_sessao.sh` em `:60` verifica o alarme no crontab em `:30–60`, e `test_furo_encadeado_ao_cartorio.sh` em `:71` lê `crons.py` somente para o encadeado do Cartório em `:30–43`. Os cinco censos, bases e selos do esmeril permanecem pelos comandos de `crontab.txt:85–86`, `bin/esmeril_familias.py:38` e `universo.txt:65–70`. `test_alarme_crontab.sh` em `universo.txt:59` está ausente na cópia, seu conteúdo fica [nao verificado].

Pelo wrapper, Opus em `app/config/crons.py`, eventual `CLAUDE.md:282` e `.claude/skills/relato-e-pendentes/SKILL.md:3,21–22`, e eventual `bin/tests/test_lei_akita.sh:444` por citar `commit_msg.sh`. Os hashes dessas linhas de CLAUDE/skill estão em `bin/tests/claude_md_linhas.ref:190,563,652,598` e são cobrados em `bin/tests/test_claude_md_regras_preservadas.sh:116–147`. Nenhum dos 20 alvos, `bin/hasner-fabricante.{timer,service}`, `bin/esteira.sh`, `bin/gerar_estado.py`, `bin/censo_registro.py` ou `app/docs/{RELATO,LAPIDES,MAPA,MAPA-JUIZES}.md` casa a restrição. `bin/codex_pergunta.sh:283–302,347–357`. Unit e timer têm dependência encadeada, mas ativação no host é [nao verificado]. `bin/hasner-fabricante.service:1,14–16`, `bin/hasner-fabricante.timer:7–12`. O aviso operacional ainda aponta a cura para o script em `bin/esteira.sh:74–82`. O ESTADO é artefato gerado, com seção em `bin/gerar_estado.py:192–211,347–349,403,422` e publicação em `bin/relato.sh:53,229`. O registro solicitado cabe em `app/docs/RELATO.md:1` e `app/docs/LAPIDES.md:977`.

## 12/12 08:49 · sessao c7469b5ef268 · - · - · origem=Ronald (tmux)

**A lavra da lâmpada e o seletor têm leitores vivos.** O aval preserva essas peças. Retire a seção do ESTADO separadamente. A retirada do executor requer resolver a unidade systemd e o diagnóstico que o recomenda. (limpeza_1_1212_0850.txt:1, app/api/views_mensageria.py:322–349, mensageria/nucleo/ferramentas.py:395, bin/censo_registro.py:27,43, bin/gerar_estado.py:192–211,347–349,403, bin/hasner-fabricante.service:14, bin/esteira.sh:81)

### Escrita e consumo da lâmpada

- O cron vivo `crontab.txt:7` chama `bin/fabrica_estado.py --lavrar`. O medidor lê `esteira.pausada` e `logs/vigia_esteira.estado` e chama o comando Django com JSON. O comando grava `fabricante_estado` e `pacotes_caidos` em `MetricaSnapshot`, por data, no escopo `frota`. (app/config/crons.py:313–314, bin/fabrica_estado.py:24–58,61–76, app/inteligencia/management/commands/lavrar_fabrica.py:21–22,44–64)
- A entrada `HAIKU-A-FABRICA` documenta `lavrar_fabrica` em `FORA_DE_PIPELINE`. A classificação `lavra` é do cron RAW. O JSON de duração tem a chave `fabrica_estado.py`. O selo B6.1 acusa command sem casa e entrada órfã. (app/config/crons.py:758–769,1170–1177,2333–2336, app/config/crons_duracao.json:29, app/chamados/tests/test_contract_crons.py:212–236)
- Leitor vivo. `/api/mensageria/fabrica/` chama a view. O cliente HTTP alimenta `como_esta_a_fabrica`, usado por `contexto_do_chat` nas duas portas de pergunta. A view retorna o snapshot mais recente com a data da medida. Sem atualizações, conserva a última medição datada. Sem snapshot de estado, retorna `desconhecido`. Sem snapshot de caídos, omite contagem, motivos e data. Sem rota ou se a view falhar, o copiloto recebe `desconhecido` com `core_indisponivel`. Apagar o command quebra também o import de suas constantes na view. A resposta em linguagem natural e as linhas atuais do banco são `[nao verificado]`. (app/config/urls.py:37, app/api/urls.py:22, app/api/views_mensageria.py:319–349, mensageria/nucleo/core_client.py:145–149,385–394, mensageria/config/urls.py:13–14, mensageria/nucleo/views.py:101–102,146–147, mensageria/nucleo/ferramentas.py:333–352,395, mensageria/nucleo/copiloto.py:379)
- Leitor vivo, seção em retirada expressa pelo aval. O timer do RELATO chama `relato.sh`, que gera e publica `ESTADO.md`. Apagar primeiro o medidor causa falha de import e interrompe a publicação. A alteração no gerador remove cálculo, título e argumento de interpolação juntos. (limpeza_1_1212_0850.txt:1, bin/hasner-relato.timer:6, bin/hasner-relato.service:15, bin/relato.sh:53,226–230, bin/gerar_estado.py:192–211,347–349,403)
- Teste vivo da lâmpada em `test_fabrica_ligada.py`, com cinco casos. `HAIKU-DENTES.md` e `PROMPT_GERADO.md` inventariam a ferramenta e só precisam ser regenerados se ela sair. O selo de decorador e o contrato de mensageria são genéricos. Dashboard web adicional ligado às chaves `[nao verificado]`. O painel de inteligência implementa KPIs próprios e o placar público do RELATO sai de `placar_grade.py`. (mensageria/nucleo/tests/test_fabrica_ligada.py:37,48,60,67,75, app/docs/HAIKU-DENTES.md:43, bin/gerar_haiku_dentes.py:147–170,249–260, bin/pre-push.sh:26, mensageria/nucleo/PROMPT_GERADO.md:80, mensageria/nucleo/management/commands/gerar_prompt_copiloto.py:29–49,79–85, mensageria/nucleo/tests/test_prompt_gerado.py:20–26, app/api/tests/test_selo_helper_nao_tem_decorador_de_view.py:55–61, app/api/tests/test_contract_mensageria_le_o_juiz.py:136–147, app/inteligencia/views.py:55–126, bin/relato.sh:90–114)

### Fontes e arquivos do host

| Arquivo | Escrita e leitura |
|---|---|
| `esteira.pausada` | `pausar.sh` lê, grava atomicamente e solta. O medidor sem flag relata `ligada`. `vigia_arvore.sh`, agendado, deixa de pausar por esse sinal. `trava.sh` libera essa guarda. O vigia pode voltar a alarmar `trava_a_vazia` e `sem_efeito` se também faltar pausa alternativa com dono. O CLI `esteira.sh` perde o motivo `PAUSADA`. `trava_a_vazia.sh` perde dono/saída e passa ao diagnóstico pelo log. `fabricante.sh` deixa de ser consumidor quando o executor sair. Preserve a fonte. (bin/pausar.sh:44–48,63,81–92, bin/artefatos_de_estado.txt:32, bin/fabrica_estado.py:26–39, app/config/crons.py:296, bin/vigia_arvore.sh:16, bin/trava.sh:41, app/core/esteira_vigia.py:476–494,522–536,588–589, bin/esteira.sh:62–66, bin/trava_a_vazia.sh:52–65, bin/fabricante.sh:49) |
| `logs/vigia_esteira.estado` | `passada` e `auto_revert` leem e gravam a memória do vigia. Sem ela, o vigia parte de `{}` e o medidor devolve zero caídos e mapa vazio. A cadeia declarada é timer → serviço → wrapper → `passada`. Preserve a fonte. (bin/hasner-esteira.timer:7, bin/hasner-esteira.service:15, bin/vigia_esteira.sh:11, app/core/esteira_vigia.py:46,559–566,769–773,813–816,1316,1340,1532,1649,1692, bin/fabrica_estado.py:44–58) |
| `logs/fabricante.log` | Escrita do executor e do serviço. `trava_a_vazia.sh` continua sendo chamado pelo PLACAR Code e imprimiria `horas_trava_A_vazia=?` sem o log. `alarme_sem_fatia.sh` perde apenas a razão auxiliar sem log, e sua chamada de rotina foi retirada em favor de `alarme_sessao_ociosa.py`. O CLI antigo ainda é chamado por seu selo e o selo do comboio protege a substituição. Preserve o log para o PLACAR. (bin/fabricante.sh:21,28–29,164,186, bin/hasner-fabricante.service:15–16, bin/trava_a_vazia.sh:21–35,52–65, bin/placar_code.sh:354–369, bin/alarme_sem_fatia.sh:36,91–96, bin/tests/test_alarme_conta_fato.sh:23, bin/tests/test_alarme_vigia_a_sessao.sh:30–58) |
| `logs/fabricante_usados.txt` | O executor cria e anexa os IDs. `fabricante_alvo.py` recua para conjunto vazio e perde a exclusão do histórico de sorteios. `esteira.sh` ainda lê e calcula `_livres`, que não participa do texto emitido. (bin/fabricante.sh:22,27,173, bin/fabricante_alvo.py:42–47, bin/esteira.sh:76–82) |
| `logs/fabricante_secas.txt`, `/tmp/fabricante.lock` | Contador lido e escrito pelo executor e trava adquirida pelo mesmo script. Consumidores da corrida morrem com o executor identificado. Existência e uso real atuais `[nao verificado]`. (bin/fabricante.sh:28,105–116) |
| `logs/fila_esteira.txt` | Escrita pelo executor e pela autocura do vigia. Leitura pelo seletor, controlador de vagas, vigia, integrador, placar de tickets e CLI da esteira. Sem fila, perdem a população explícita de pacotes. Preserve. (bin/fabricante.sh:90,179–186, app/core/esteira_vigia.py:43,1352,1483–1486,1531, bin/fabricante_alvo.py:122, bin/esteira_slots.sh:49, app/core/integrador_lote.py:533,574,604, app/core/placar_tickets.py:75, bin/esteira.sh:23) |
| `logs/fabrica_estado.log` | Redirecionamento do cron para saída e erro. Leitor específico `[nao verificado]`. (crontab.txt:7, app/config/crons.py:313–314) |

`pacotes_caidos=` também é uma saída da classificação de pacotes do diretório `.esteira/`. Seus leitores são `esteira_status.sh` e `refabricar.sh`, além do executor que sai. Sem essa saída o status perde a linha e `refabricar.sh` perde a contagem final. Frequência de uso dos CLIs `[nao verificado]`. (bin/esteira_classes.py:261–268, bin/esteira_status.sh:121–124, bin/refabricar.sh:75,79, bin/fabricante.sh:136)

### Retirada

1. Altere `bin/gerar_estado.py:192–211,347–349,403` e publique pelo fluxo do RELATO. Registre os leitores sobreviventes em `app/docs/RELATO.md:1` e a lápide em `app/docs/LAPIDES.md:1`. (limpeza_1_1212_0850.txt:1, bin/relato.sh:53,226–231)
2. Preserve `fabricante_alvo.py`. `censo_registro.py` importa `ja_commitadas` e `declarados`. O segundo import é obrigatório e derruba os valores de `itens_livres_por_familia` e `alvos_mortos` no PLACAR Code se o módulo sumir. Uma futura retirada do seletor pede migração prévia desses dois leitores e revisão dos selos `test_fabricante_seco.sh`, `test_fabricante_backlog.sh` e `test_fabricante_le_a_ordem.sh`. (bin/censo_registro.py:23–48,84–90, bin/placar_code.sh:333–338, bin/tests/test_fabricante_seco.sh:17,18,24,92, bin/tests/test_fabricante_backlog.sh:21,53,54, bin/tests/test_fabricante_le_a_ordem.sh:22,58,62)
3. Para retirar `fabricante.sh`, retire primeiro seu chamador `.service` e o timer associado, e retire a recomendação do comando no veredito da esteira. O aval declara o desligamento desde 26/09, registrado no histórico como timer `disabled`. A instalação e o estado atual de systemd são `[nao verificado]`. O prompt fica porque há três selos vivos, dois deles com contratos compartilhados. (limpeza_1_1212_0850.txt:1, app/docs/RELATO-ARQUIVO.md:9941, bin/hasner-fabricante.timer:8–9, bin/hasner-fabricante.service:14, bin/esteira.sh:76–82, bin/tests/test_lei_akita.sh:33,61, bin/tests/test_baixa_diferida_host.sh:34, bin/tests/test_smoke_lancadores.sh:17–50)
4. Preserve medidor, cron, comando, chaves e leitores do Haiku enquanto a lâmpada continuar no contexto. O requisito de crontab sem a fábrica fica bloqueado pelo leitor vivo com o desenho atual. Opus é necessário para edição futura de `app/config/crons.py` ou da Mensageria, fora das raízes permitidas pelo wrapper. (limpeza_1_1212_0850.txt:1, app/config/crons.py:313, app/inteligencia/management/commands/lavrar_fabrica.py:49–64, app/api/views_mensageria.py:322–349, mensageria/nucleo/ferramentas.py:395, bin/codex_pergunta.sh:283–290)

A trilha histórica aparece em `app/docs/TICKETS.md:610–611`, `app/docs/PROMPTS.md:33`, `app/docs/RELATO-ARQUIVO.md:9941–9977` e `app/docs/FILA.md:4`. As referências de orientação estão em `CLAUDE.md:94,282` e `.claude/skills/relato-e-pendentes/SKILL.md:3,21–22`. A regra viva de filtrar trilha histórica do fabricante dos pendentes é executada por `app/core/fila_pendentes.py:25–44`, com selo que testa o JSON dos pendentes em `app/core/tests/test_selo_pendentes_so_decisao.py:30–55`.

_12631 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
