# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 10:25** · publicado em **19/12/2026 10:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 10:25 · sessao e1994adde775 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | perguntas de lei: 0 | proximo: curar 5 e 11 depois do comboio e baixar 6 na APOSENTA-ORACULO | onde: app/ponto/management/commands/e6_oraculo.py:152-154

## 1. Decisão dos três sítios

| Sítio | Veredito | Destino |
|---|---|---|
| 5 — `app/ponto/calculador/nucleo.py:141` | Cura | Continua somando segmentos cujo dia foi julgado. Perde a compatibilidade com pares sem dia. |
| 6 — `app/ponto/calculador/nucleo.py:241` | Retirada | Morre com o pareamento por sequência do E6, após a migração dos leitores sobreviventes. |
| 11 — `app/ponto/services/dia_pago.py:132` | Cura | Continua lendo o mapa do resultado. A ausência de dia impede a lavratura incompleta e fica declarada nas testemunhas. |

Os três sítios estão classificados como J pela catraca. Todos atribuem dias a elementos da jornada. (`app/ponto/tests/test_contract_no_batida_date.py:249-255,326-327`)

**Achado que condiciona a ordem:** retirar apenas o comando `e6_oraculo` deixa vivo o sítio 6. O carregador `InsumosDoDono` chama o oráculo para alimentar decisões que continuam utilizadas pelas listas de Cadastro × Realidade, teto e fase. (`app/ponto/management/commands/e6_oraculo.py:128-154,182-195`, `app/escala/services/cadastro_realidade.py:240,592,1338`, `app/ponto/services/teto_na_lista.py:72`)

---

## 2. Sítio 5 — dia do segmento recebido pelo calculador

### 2.1. Pergunta e autoridade

A pergunta é a qual jornada pertencem os minutos trabalhados, a pausa, o envelope e a condição de aberto do segmento recebido. A terceira posição do par responde quando fornecida. Com dois elementos ou com o terceiro igual a `None`, `_e.date()` assume o julgamento. (`app/ponto/calculador/nucleo.py:119-159`)

A autoridade existente é `ResultadoMes.dia_da_jornada[id(periodo)]`, publicada pelo motor. A alimentação já transporta essa resposta até os segmentos. (`app/ponto/motor_calculo_v2.py:313,3011`, `app/ponto/calculador/alimentacao.py:87-102,145-175`)

### 2.2. Chamadores

| Chamador direto | Informação em mãos |
|---|---|
| `rubricas_por_dia`, soma integral | Colaborador, resultado, mapa por identidade e segmentos já carimbados. (`app/ponto/calculador/alimentacao.py:87-102,145-168,518`) |
| `rubricas_por_dia`, base da HE | Os mesmos dados, com segmentos recortados pela saída da base da HE. (`app/ponto/calculador/alimentacao.py:169-175,522-524`) |
| `diff_calculador.Command.handle`, ramo `--pares-da-autoridade` | Colaborador, resultado, mapa, batidas com PK e segmentos provenientes da alimentação. (`app/ponto/management/commands/diff_calculador.py:216-299,321-351,448`) |
| `periodo_do_dia` | Dia recebido, entrada, saída, intervalos e régua. Seu chamador `reler` dispõe do mapa do resultado. (`app/ponto/calculador/periodo.py:334-356,596-615,755-763`) |

O fechamento alimenta a lavratura paralela de DiaPago, versão `oraculo`, por `rubricas_por_dia`. Essa escrita fica em savepoint próprio. (`app/ponto/services/fechamento.py:1505-1558`)

O censo textual de `reler` encontrou chamadas de teste. Sua sobrevivência como parte do sucessor declarado precisa ser conferida antes da baixa L-111. Chamadores dinâmicos [nao verificado]. (`app/ponto/calculador/periodo.py:537,755,762`, `app/ponto/tests/test_o280_bateria_da_lei.py:3744-3780`)

### 2.3. Desenho

**Contrato final da função sobrevivente:** `minutos_do_oraculo(*, pares) → Veredito | None`. Cada par contém entrada, saída e dia julgado, admitindo a quarta posição que identifica a pausa de borda. Enquanto a APOSENTA estiver pendente, o ramo legado conserva sua entrada atual e o ramo de pares já exige o dia. (`app/ponto/calculador/nucleo.py:42,110-159`, `app/docs/PROMPTS.md:3766`)

- O chamador passa o dia publicado pelo motor. O núcleo permanece puro e faz a aritmética dos segmentos. (`app/ponto/calculador/alimentacao.py:87-102,145-175`)
- Par sem dia produz ausência de resposta para o cálculo que depender dele. Lista efetivamente vazia continua representando ausência conhecida de segmentos. (`app/docs/PROMPTS.md:3700`, `app/ponto/calculador/alimentacao.py:92-96,109-114`)
- A alimentação já conta `sem_dia_da_jornada`, porém descarta o período. O desenho exige que esse contador impeça tratar as rubricas restantes como uma apuração completa da competência. A sombra deve declarar a recusa pela porta existente. (`app/ponto/calculador/alimentacao.py:92-96,518-545`, `app/ponto/services/fechamento.py:1545-1558`)
- Se `periodo_do_dia` sobreviver, a ausência do dia deve ser tratada antes dos acessos com default zero aos mapas de minutos. (`app/ponto/calculador/periodo.py:347-356`)

**Cuidado no DIFF:** hoje o mapa de identidades é reindexado pelo instante da entrada. Isso permite colisão entre períodos distintos. A leitura primária deve conservar `id(p)`. A recuperação diagnóstica existente por PK e concordância das marcas pode transportar uma resposta efetivamente dada por `dia_das_batidas`, mantendo a declaração de erro do mapa do motor. (`app/ponto/management/commands/diff_calculador.py:216-250,263-299`, `app/ponto/turnos.py:3043-3054`)

**L-111:** morrem `_e.date()` e o contrato de pares de dois elementos. A aritmética permanece enquanto os leitores do calculador sobrevivente a utilizarem. (`app/ponto/calculador/nucleo.py:134-159`, `app/docs/LEIS.md:139`)

### 2.4. Testes que exigem ou sustentam o contrato atual [nao verificado]

| Teste | Decisão | [nao verificado]
|---|---|
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170` | Preservar 667 minutos trabalhados e 60 de pausa no dia 22/09. |
| Mesmo arquivo, `:172-185` | Inverter a exigência de divisão pela data civil. Exigir desconhecimento quando faltar o dia. |
| Mesmo arquivo, `:187-192` | Inverter a exigência de aceitar pares de dois elementos. |
| Mesmo arquivo, `:195-202` | Preservar a condição de aberto atribuída à jornada anterior. |
| `app/ponto/tests/test_calculador_regras.py:157-189` | Fornecer dia explícito aos pares fechado e aberto. Preservar a aritmética. Retirar a comparação com o ramo por sequência na APOSENTA. |
| `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:157-170` | Preservar ordenação, 540 minutos trabalhados, 60 de pausa e 600 de envelope. |
| `app/ponto/tests/test_s5b_porta_unica.py:108-135` | Adaptar o selo à assinatura estrita, conservando a proibição de pareamento próprio. |
| `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-166` | Preservar a origem do dia, a recuperação pelo juiz e a declaração de ausência. |
| `app/ponto/tests/test_ramo2b_c2t_escopo.py:40,75`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:53`, `app/ponto/tests/test_ramo2b_c2h_saida.py:275-284`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:498-516` | Preservar os contratos de segmentos, pausa de borda e base da HE recebidos do comboio. |

### 2.5. REDs pela regra

| Cadastro e batidas | Resposta esperada | Mutante |
|---|---|---|
| Jornada noturna D 18:53–D+1 07:00, pausa 01:00–02:00. E18:53, S01:00, E02:00, S07:00. | D recebe 667 minutos trabalhados e 60 de pausa. | Usar o dia civil de cada segmento, produzindo 367 e 300 em dias diferentes. |
| Cadastro D 23:50–D+1 07:50. E00:02/S07:50 em D+1. | D recebe 468 minutos. | Usar a data civil da entrada mesmo quando o juiz entregou D. |
| Mesmo plantão, período sem mapa e sem recuperação de identidade pelo juiz. | Dia desconhecido, apuração incompleta declarada. | Chave civil, chave `"None"`, descarte silencioso ou zero afirmado. |
| Pausa de borda reconhecida, transportada pela quarta posição do segmento. | Pausa e envelope recebem seus minutos conforme a resposta do motor. | Perder a quarta posição e somar a pausa como trabalho. |

Fundamentos dos casos em `app/docs/LEIS.md:79-82,119`, `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-202`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-166`, `app/ponto/calculador/nucleo.py:141-159`, `app/ponto/tests/test_ramo2b_c2h_saida.py:275-284`. Execução dos REDs e mutantes [nao verificado].

### 2.6. Dinheiro e sombra

A atribuição civil pode deslocar trabalho para folga, perder a pausa entre segmentos e mudar a base diária de HE e demais rubricas. Há relatos históricos no próprio código de −952,38 h de trabalhadas por omissão do dia e de +1.035,67 h de folga trabalhada no padrão 12x36. A ocorrência atual desses números [nao verificado]. (`app/ponto/calculador/nucleo.py:78-82,123-132`)

Medir na sombra, por competência, colaborador, dia e rubrica:

- Pares sem dia, minutos sem atribuição e competências incompletas.
- Rubricas da apuração integral e da base da HE.
- Comparação com mapa completo antes/depois e identificação das divergências produzidas por falta de cobertura.

Os instrumentos existentes já contam períodos e minutos sem dia e discriminam parcelas cegas na comparação com o gravado. (`app/ponto/management/commands/diff_calculador.py:265-299,553-578,614-633`)

### 2.7. Arquivos e conflito

Arquivos previstos:

- `app/ponto/calculador/nucleo.py:110-159`
- `app/ponto/calculador/alimentacao.py:87-175,518-545`
- `app/ponto/management/commands/diff_calculador.py:216-299,321-351,448`
- `app/ponto/services/fechamento.py:1509-1558`
- `app/ponto/calculador/periodo.py:334-356`, condicionado à sobrevivência da releitura.
- Testes enumerados e as duas catracas. [nao verificado]

MOTOR-LE-O-TURNO fornece o dia publicado, e INTERVALO-PRE-ASSINALADO-CONTRATO altera a geometria de pausa que os segmentos transportam. A construção deve partir da árvore posterior ao comboio e conferir ambos os contratos. (`app/docs/BACKLOG.md:2552,2922`, `app/docs/CORTES.md:827-831`)

---

## 3. Sítio 6 — dia do agrupamento por sequência

### 3.1. Pergunta e autoridade

O ramo reconstrói grupos por gaps de 8/14 horas, teto de 14 horas e, quando fornecido, envelope. Depois escolhe o dia de cada grupo pela primeira marca civil. Também pareia por posição par/ímpar. (`app/ponto/calculador/nucleo.py:163-258`)

A pergunta em `:241` é de jornada. O resultado alimenta minutos, horas, envelope e paridade daquele dia. A classificação J é correta. (`app/ponto/calculador/nucleo.py:241-258`, `app/ponto/tests/test_contract_no_batida_date.py:255`)

A entrada desse ramo contém timestamps. A identidade das batidas foi descartada antes da chamada ao núcleo. O juiz disponível responde por PK, colaborador e histórico apurável. (`app/ponto/management/commands/e6_oraculo.py:149-154`, `app/ponto/turnos.py:3027-3061`)

### 3.2. Chamadores e leitores sobreviventes

Há dois chamadores diretos do ramo por sequência encontrados.

| Chamador | Informação em mãos |
|---|---|
| `InsumosDoDono.__init__` | Colaborador, intervalo, histórico de batidas consultado e eventualmente espelho. A consulta conserva somente timestamps na chamada ao núcleo. (`app/ponto/management/commands/e6_oraculo.py:128-154`) |
| `diff_calculador.Command.handle`, caminho sem `--pares-da-autoridade` | Colaborador, resultado, batidas identificadas e mapa disponíveis. Escolhe `_pares=None`. (`app/ponto/management/commands/diff_calculador.py:216-250,321-361,448`) |

O primeiro continua sendo usado pelos seguintes leitores:

| Leitor | Insumos disponíveis |
|---|---|
| Comando `e6_oraculo` | Colaborador e espelho da própria medição. (`app/ponto/management/commands/e6_oraculo.py:327-330`) |
| Cadastro × Realidade, três construções | Colaborador, competência, cadastro carregado e, conforme o ramo, CXR lavrada. (`app/escala/services/cadastro_realidade.py:240,592,1338`) |
| Teto na lista | Colaborador e competência. (`app/ponto/services/teto_na_lista.py:67-83`) |
| CXR na lista | Colaborador e espelho já apurado. (`app/ponto/services/cxr_na_lista.py:99-102`) |
| Censo de fase | Colaborador por PK e dias de fase já julgados. (`app/ponto/management/commands/censo_fase_12x36.py:281-300`) |
| Férias com batida | Colaborador, competência e CXR lavrada, com `sem_motor=True`. (`app/ferias/management/commands/listar_ferias_com_batida.py:53`) |
| Pautas discordantes | Colaborador, intervalo e horas fornecidas pelo carregador. (`app/ponto/management/commands/pautas_discordantes.py:70-102`) |

Há ainda leitores diretos do juiz de propriedade da divergência, independente da reconstrução do E6, em `app/escala/services/previsto_cego.py:155` e `app/folha/portas_retencao.py:378`. Seu contrato pertence à L-099. (`app/docs/LEIS.md:124`)

### 3.3. Desenho e ordem da retirada

**O sítio 6 morre com a APOSENTA-ORACULO.** O aval retira o E6 completo como critério e autoriza sua liquidação em pouso próprio, com conferência de todos os leitores. (`app/docs/PROMPTS.md:3766`)

A ordem executável é:

1. Pousar MOTOR-LE-O-TURNO e INTERVALO-PRE-ASSINALADO-CONTRATO em comboio. (`app/docs/CORTES.md:827-831`)
2. Cumprir a espera adicional da TOLERANCIA-SEM-LEITOR, expressamente registrada para a retirada do E6. A PAR encerrou sem pouso. (`app/docs/BACKLOG.md:2924`)
3. Migrar `InsumosDoDono` para conservar as PKs das batidas apuráveis e carregar em lote o mapa do juiz. Aproveitar os turnos do mesmo carregamento quando necessários. (`app/ponto/turnos.py:3027-3061,3295-3383`)
4. Alimentar `dono_da_divergencia` com as marcas do dia julgado, preservando seus critérios de precedência. Preservar os caminhos que leem CXR lavrada sem chamar o motor por request. (`app/ponto/management/commands/e6_oraculo.py:98-110,138-195`)
5. Tornar obrigatório no DIFF o caminho dos segmentos da autoridade, retirando a escolha por sequência. (`app/ponto/management/commands/diff_calculador.py:321-361,448`)
6. Apagar o ramo legado de `minutos_do_oraculo`, seus testes exclusivos e registros nas catracas, no mesmo pouso da retirada. (`app/ponto/calculador/nucleo.py:161-258`, `app/docs/LEIS.md:139`, `app/docs/PROMPTS.md:3766`)

Se a TOLERANCIA ainda estiver pendente após o comboio, os sítios 5 e 11 podem avançar. O sítio 6 continua registrado como dívida até sua retirada efetiva. (`app/docs/CORTES.md:771-774,830`, `app/docs/BACKLOG.md:2924`)

**Contrato sobrevivente:** manter a soma dos pares julgados descrita no sítio 5. Morrerão a entrada `ts` pelo caminho de sequência, `envelopes` como instrumento desse caminho e os componentes de `Veredito` que perderem seus leitores produtivos. Os leitores encontrados da soma usam minutos, pausas e envelope. (`app/ponto/calculador/nucleo.py:28-42`, `app/ponto/calculador/periodo.py:350-353`, `app/ponto/calculador/alimentacao.py:601-603`)

Sem dia atribuído pelo juiz, o carregador declara falta de cobertura. A lista vazia de marcas tem significado próprio para `dono_da_divergencia`, portanto empregá-la para uma cobertura desconhecida poderia fabricar o dono ESTRUTURA. (`app/ponto/management/commands/e6_oraculo.py:72-75,98-110`)

### 3.4. Testes antigos [nao verificado]

| Teste | Decisão na APOSENTA | [nao verificado]
|---|---|
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:44-107` | Retirar os testes exclusivos da sequência. Transportar os casos decididos para a bateria do motor real. |
| `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:72-109,148,178` | Retirar os controles exclusivos dos cortes e da sequência. Preservar a aritmética dos pares julgados em `:157-170`. |
| `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:34-46` | Retirar a testemunha E6 e preservar a exclusão de retratadas pelo juiz existente. |
| `app/ponto/tests/test_calculador_regras.py:261-305` | Retirar os casos exclusivos do envelope e pareamento próprios. Conservar casos de cálculo com insumos julgados. |
| `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90-115` | Retirar o comparador E6 sem leitor. Preservar seus testes da L-099 em `:126-177`. |
| `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:35-65` | Retirar junto da função exclusiva do comando. Conservar o contrato de ausência versus zero nos leitores vivos. |
| `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:169-175` | Inverter a aceitação de chamada sem pares da autoridade. |
| `app/ponto/tests/test_instrumentos_dia_do_turno.py:87-100,114-183` | Adaptar o DIFF para conferir os valores e o dia mesmo quando a divergência desaparecer. |
| `app/ponto/tests/test_o320_pauta_dos_discordantes.py:191-198,255-282`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:239-320,411-431`, `app/ponto/tests/test_col129_teto_vira_lista.py:98-117`, `app/ponto/tests/test_dono_le_a_tela.py:26-59` | Preservar as decisões dos leitores sobreviventes, economia de chamadas e leitura da lavra. |

Os casos do E6 só migram como gabarito quando decididos pela regra, conforme o aval da retirada. (`app/docs/PROMPTS.md:3766`)

### 3.5. REDs pela regra

| Cadastro e batidas | Resposta esperada | Mutante |
|---|---|---|
| Dois plantões cadastrados 23:50–07:50. E/S em D+1 00:02–07:50 e D+2 00:10–07:50. | D = 468 min, D+1 = 460 min, D+2 = 0 min trabalhados. | Chavear pela primeira marca civil de cada grupo. |
| Plantão cadastrado até 21:00, marcas 12:38, 17:00 e 21:00, juiz entrega o par 12:38–21:00. | 502 minutos do par julgado. | Reintroduzir pareamento por sequência e afirmar 262 minutos. |
| Plantão que cruza meia-noite, marca retratada e PK sem resposta. | Devem permanecer distintas a marca excluída, a marca atribuída e a ausência de julgamento. | Usar timestamp como identidade, incluir retratada ou inventar dia. |
| Jornada com paridade conhecida e cadastro que descreve o dia, acompanhada de outro recorte sem cobertura. | A decisão conhecida segue pela L-099. O recorte que depende das marcas desconhecidas fica sem resposta. | Usar lista vazia para classificar automaticamente como ESTRUTURA. |

Fundamentos em `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-166`, `app/ponto/calculador/nucleo.py:64-76`, `app/docs/LEIS.md:76,119,124`, `app/ponto/management/commands/e6_oraculo.py:61-110`. Execução [nao verificado].

### 3.6. Dinheiro e sombra

O ramo de sequência alimenta diretamente diagnóstico e classificação. O efeito indireto alcança as listas de correção cadastral, teto, fase e pautas do DP. (`app/ponto/management/commands/e6_oraculo.py:150-154,182-195`, `app/ponto/services/cxr_na_lista.py:99-102,142`, `app/ponto/services/teto_na_lista.py:72-83`, `app/ponto/management/commands/pautas_discordantes.py:113-134`)

A medida de impacto deve mostrar, nas competências 10, 11 e 12:

- Valores por dia-colaborador e rubrica pelo caminho da autoridade.
- Períodos e minutos sem atribuição.
- Mudanças de dono da divergência e de composição das listas, com falta de cobertura discriminada.
- Comparação dos valores do escritor real antes/depois da retirada.

O DIFF existente dispõe dos contadores de cobertura e rubricas por dia. A certificação passa pela bateria da regra após a retirada do E6. (`app/ponto/management/commands/diff_calculador.py:263-299,563-633`, `app/docs/PROMPTS.md:3766`)

### 3.7. Arquivos e conflito

O recorte de código da retirada envolve:

- `app/ponto/calculador/nucleo.py:161-258`
- `app/ponto/management/commands/diff_calculador.py:321-361,448`
- `app/ponto/management/commands/e6_oraculo.py:53-195,327-403`
- Os chamadores sobreviventes enumerados em 3.2, para migração ou preservação do contrato.
- Registros do E6 em `app/config/crons.py:1143-1163`, `app/core/placar_estrutural.py:121-136`, `app/core/espelho_verdade.py:181-191`, sujeitos ao censo integral da APOSENTA.
- Testes enumerados e ambas as catracas. [nao verificado]

A obrigação de conferir os leitores externos ao recorte está expressa no aval da APOSENTA. A extensão completa dessa retirada, incluindo consumidores externos do CSV, permanece [nao verificado]. (`app/docs/PROMPTS.md:3766`, `app/ponto/management/commands/e6_oraculo.py:447-450`)

---

## 4. Sítio 11 — dia do período recebido pela lavratura

### 4.1. Pergunta e autoridade

`_dia_de` responde a qual dia a lavratura deve apropriar o período. O mapa por identidade fornece a resposta. Na sua ausência, a função deriva uma nova chave pela entrada civil. (`app/ponto/services/dia_pago.py:109-132`)

**Achado:** a justificativa histórica menciona `retratar_exportada`. A implementação atual dessa porta lê grade, linhas já lavradas e ajustes gravados. Ela dispensa `_dia_de`. (`app/ponto/services/dia_pago.py:123-125,440-464,49

[truncado em 20000 de 35315 caracteres]

## 19/12 10:22 · sessao febf2911fc26 · - · - · origem=Ronald (tmux)

**Sítio 6 — morre na APOSENTA-ORACULO, condicionada à retirada de todos os leitores da sequência.** `app/docs/PROMPTS.md:3766`, `app/ponto/calculador/nucleo.py:241`.

### Pergunta e leitores

O núcleo agrupa timestamps por cortes de gap, paridade e envelope. Atribui cada grupo ao dia civil da primeira marca, alimentando minutos, pausa, teto e paridade. A entrada perdeu as PKs e o colaborador, portanto não permite determinar a jornada pelo juiz existente. `app/ponto/calculador/nucleo.py:163-258`.

Há dois chamadores diretos do ramo sem pares:

- `InsumosDoDono` dispõe de colaborador e janela, mas extrai apenas timestamps. O comando E6 lê seu veredito, enquanto o carregador usa `horas` para o juiz de dono L-099. `app/ponto/management/commands/e6_oraculo.py:129-154,183-195,328-330`.
- DIFF, sem `--pares-da-autoridade`, passa `_pares=None`, embora já disponha do colaborador, PKs em `aut.batidas` e mapa publicado pelo resultado. `app/ponto/management/commands/diff_calculador.py:58-59,213-252,304-321,361,448`.

**O carregador do dono permanece necessário.** Seus chamadores indiretos encontrados são:

| Leitor de `InsumosDoDono` | Dados disponíveis |
|---|---|
| `app/escala/services/cadastro_realidade.py:240,592,1338` | Colaborador, cadastro, competência e CxR lavrada. |
| `app/ponto/services/teto_na_lista.py:66-83` | Colaborador, `data_turno`, marcas identificadas do par. |
| `app/ponto/services/cxr_na_lista.py:99-102` | Colaborador, dia e espelho. |
| `app/ferias/management/commands/listar_ferias_com_batida.py:45-58` | Colaborador, PKs das batidas e CxR lavrada. |
| `app/ponto/management/commands/censo_fase_12x36.py:288-300` | Colaborador, janela e dias de fase julgados. |
| `app/ponto/management/commands/pautas_discordantes.py:85-117` | Colaborador, janela, dias e insumos do dono. |

### Desenho e ordem

1. Aguardar o comboio MOTOR/INTERVALO e a TOLERANCIA, conforme o requisito próprio da APOSENTA. `app/docs/PROMPTS.md:4049`, `app/docs/BACKLOG.md:2924`.
2. Alimentar `InsumosDoDono` com marcas apuráveis identificadas, agrupadas pela resposta por PK da `CargaDaJanela.dia_das_batidas`. Compartilhar a carga com `turnos()`, sem chamar motor por request. Preservar as precedências do juiz L-099 existente. Ausência de cobertura vira `None` antes de chamar o juiz, distinguindo-a de dia conhecido sem marcas. `app/ponto/turnos.py:3027-3054,3295-3364,3380-3383`, `app/ponto/management/commands/e6_oraculo.py:96-110,143-195`, `app/docs/LEIS.md:124`.
3. Retirar o modo sequência do DIFF, tornando obrigatória sua alimentação pela autoridade existente. Adequar os leitores da opção de CLI. `app/ponto/management/commands/diff_calculador.py:58-59,321-371,448-460`, `app/ponto/tests/test_feriado_um_juiz_porta.py:350-351`.
4. Aposentar o E6 como critério em pouso próprio e apagar o ramo `160-258`, seu envelope auxiliar e seus testes sustentadores, pela L-111. A assinatura final, coordenada com a cura do sítio 5, recebe `pares` obrigatórios com dia julgado. Minutos, pausas e envelope aritmético ainda têm leitores. Horas, paridade, brutas e cortes perdem seus leitores produtivos após a migração do dono e retirada do E6. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:139`, `app/ponto/calculador/nucleo.py:28-42,160-258`, `app/ponto/calculador/periodo.py:350-353`, `app/ponto/calculador/alimentacao.py:518-522,541,601-603`, `app/ponto/management/commands/e6_oraculo.py:153-154,330,403`.
5. Se a TOLERANCIA ainda bloquear a APOSENTA, o sítio 6 permanece pendente mesmo com as demais fatias da DIA construídas. `app/docs/BACKLOG.md:2924`, `app/docs/LEIS.md:139`.

### Testes e mutantes [nao verificado]

- Retirar testes de paridade, piso, teto e corte do oráculo sequencial. Os casos de domínio decididos migram para a bateria do motor real. `app/ponto/tests/test_e6_oraculo_julga_impar.py:42-130`, `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:61-119`, `app/docs/PROMPTS.md:3766`.
- Conservar o invariante de ordem e pausa do ramo com pares. Migrar os casos de dedup e universo para a autoridade apurável. `app/ponto/tests/test_e6_turno_nao_cresce_sem_fim.py:142-180`, `app/ponto/tests/test_e6_oraculo_le_a_retratacao.py:33-64`, `app/docs/LEIS.md:76`.
- Retirar asserções que exigem pareamento cego e envelopes opcionais, preservar a soma dos pares oferecidos pelo juiz e a pausa. `app/ponto/tests/test_calculador_regras.py:142-191,236-310`.
- Inverter a aceitação de chamada sem pares. Preservar as guardas de janela nos chamadores reais. `app/ponto/tests/test_chamador_do_calculador_aplica_a_janela.py:124-175`.
- Retirar comparadores exclusivos do E6. Preservar os testes L-099, inclusive a precedência de cadastro e batida fora de turno, a economia de motor e a ausência de lavra. `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:90-177`, `app/ponto/tests/test_e6_nao_lavrado_nao_e_zero.py:35-65`, `app/ponto/tests/test_dono_le_a_tela.py:26-63`, `app/ponto/tests/test_o320_pauta_dos_discordantes.py:255-282`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:239-320,411-431`.
- Ajustar a extração de resultados do teste DIFF que hoje depende de linhas divergentes. Quando os lados concordarem, a ausência dessas linhas é legítima. `app/ponto/tests/test_instrumentos_dia_do_turno.py:87-183`, `app/ponto/management/commands/diff_calculador.py:563-586`.

| RED pela regra | Mutante |
|---|---|
| Cadastro noturno 23:50–07:50, E/S 00:02–07:50 em D+1 e 00:10–07:50 em D+2. Minutos D=468, D+1=460, D+2=0. | Reintroduzir `tu[0].date()` ou chave civil das marcas. `app/ponto/tests/test_instrumentos_dia_do_turno.py:137-148`, `app/docs/LEIS.md:119`. |
| Cadastro diurno 08–17, pausa 12–13, marcas 08/12/13/17. 480 minutos em D. | Deslocar marca ou voltar a parear independentemente. `app/ponto/tests/test_instrumentos_dia_do_turno.py:169-183`. |
| Período de entrada retratada sem dia publicado. Nenhum dia recebe seus minutos, contador explicita minutos omitidos. | Introduzir default civil ou transformar ausência em zero conhecido. `app/ponto/tests/test_instrumentos_dia_do_turno.py:150-167`. |
| Cadastro que sustenta o dia, contagem ímpar e CxR publicada. Dono BATIDA, sem chamada de motor. | Voltar a agrupar pela sequência civil, perder paridade ou chamar motor por request. `app/ponto/tests/test_o320_pauta_dos_discordantes.py:255-267`, `app/ponto/management/commands/e6_oraculo.py:96-110`. |

Execução de REDs e mutantes [nao verificado].

### Catracas

A baixa de `tu[0].date()` é real, mas **não equivale a menos uma B1**. A marca lexical de `_e` e `ts` propagada para `t` explica as três ocorrências B1 de `nucleo.py:117,141,239`. As listas `cur`/`turnos` alimentadas por `append` não propagam suas marcas ao detector para `cur[0].date()` e `tu[0].date()`. Estas são cobertas pelas formas legadas da catraca J. `app/core/medida_turno_do_par.py:27-30,131-184,198-227`, `app/core/tests/test_medida_turno_do_par.py:212,270`, `app/ponto/tests/test_contract_no_batida_date.py:135-137,250-255`.

No mesmo commit, retirar J de `tu[0].date`, E de `cur[0].date` e do contador morto, P das duas consultas do envelope retirado, respectivas formas legadas e a ocorrência A1 do pareamento por passo 2. Atualizar B1/B2 pela AST resultante, mantendo a ocorrência do sítio 5 enquanto existir. `app/ponto/calculador/nucleo.py:184,227,239,241,249`, `app/core/tests/test_medida_turno_do_par.py:193,251,270,391`, `app/ponto/tests/test_contract_no_batida_date.py:135-137,250-255`.

### Dinheiro e sombra

O ramo sequência alimenta instrumentos e classificação de divergência, sem escritor direto de folha demonstrado. O efeito indireto alcança listas e pautas de administração. `app/ponto/management/commands/diff_calculador.py:27,130-144,563-592`, `app/ponto/services/cxr_na_lista.py:99-102,142`, `app/ponto/services/teto_na_lista.py:72-83,110`, `app/ponto/management/commands/pautas_discordantes.py:113-134`, `app/ponto/services/pautas_dos_discordantes.py:168-173`.

Medir em sombra competências 10/11/12, por rubrica, colaborador e jornada, distinguindo os minutos sem mapa e cobertura incompleta. Comparar distribuição do dono, listas e pautas em dry-run. Conferir os valores gravados e manter exportadas intactas. Competências guardadas já estão excluídas do DIFF diário. `app/ponto/management/commands/diff_calculador.py:100-116,258-274,563-608`, `app/docs/LEIS.md:138`. Magnitude em produção [nao verificado].

**Perguntas de lei: 0.** L-085 decide a jornada, L-025 o universo, L-099 o dono, L-110 o gabarito e L-111 a retirada. APOSENTA estabelece o ato e sua ordem. `app/docs/LEIS.md:76,119,124,138-139`, `app/docs/PROMPTS.md:3766`. Nenhum arquivo alterado.

## 19/12 10:22 · sessao fe3e135f27f8 · - · - · origem=Ronald (tmux)

**Achado — três ocorrências reclassificáveis mediante prova da função civil e retirada dos usos como fallback de jornada.** (`app/ponto/tests/test_contract_no_batida_date.py:258,344-345`)

### Catracas

- A catraca J registra arquivo, escopo, expressão AST e ordinal, cobrando ocorrências novas e obsoletas. A conversão civil preservada passa de J para P com justificativa específica e continua registrada. (`app/ponto/tests/test_contract_no_batida_date.py:115-131,391-456`)
- B1 é lexical, reconhecidamente incapaz de distinguir competência, exibição e jornada. Mede duas funções e três ocorrências nestes sítios. (`app/core/medida_turno_do_par.py:29-50,195-228`, `app/core/tests/test_medida_turno_do_par.py:213,235,271,293`)
- O desenho deve preservar a contagem B1 bruta, publicar as identidades individuais das ocorrências, cruzá-las com o registro J/P/E e publicar a dívida semântica. Qualquer ocorrência nova, obsoleta ou sem classificação continua RED. Uma função mista permanece devedora enquanto tiver ocorrência J. (`app/core/tests/test_medida_turno_do_par.py:518-550,564-607,616-623,966-1004`)
- O `esperado_no_fim=0` é hoje declarativo. O corte exige especificamente zerar `DIVIDA_DIA_DA_BATIDA`, além da célula verde e 20/20. (`app/core/medida_turno_do_par.py:424-439`, `app/docs/CORTES.md:769-774`)

### Testes que precisam permanecer ou migrar [nao verificado]

| Teste | Contrato | [nao verificado]
|---|---|
| `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39` | Preservar guarda das duas competências. |
| `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-73` | Ajustes respeitam guarda, chão permanece livre. |
| `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:97-120` | Migrar assinatura mantendo dias julgados e isolamento da falha do evento. |
| `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:137-184` | Evento ordinário julgado em novembro recalcula somente novembro, ainda que a marca civil seja dezembro. |
| `app/ponto/tests/test_resolver_passa_na_frente.py:442-477` | Substituir o mock que devolve dia civil pelo julgamento real, preservando asserções da escrita e da célula. |
| `app/ponto/tests/test_revisar_par_relampago.py:153-208,820-829` | Revisão contempla as duas competências, protege a entregue e recalcula no atomic. |
| `app/ponto/tests/test_lavrar_estoque_par_relampago.py:291-307` | Vínculos divergentes entre dia civil e turno produzem não sei. |
| `app/ponto/tests/test_o48p6_projecao_carimbada.py:114-164` | Invalidação por intervalo, idempotência e valores preservados. |
| `app/ponto/tests/test_previsto_zerado_sem_guarda.py:122-141` | Linha guardada inteira permanece intacta. |
| `app/ponto/tests/test_juiz_unico_eventos.py:257-268,594-658` | Dias do salvamento, deduplicação, falha isolada por competência e HE administrativa. |

Teste explícito do ramo naive [nao verificado]. Os mocks de fuso existentes aparecem em `app/ponto/tests/test_resolver_passa_na_frente.py:138-140` e `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:67-86`.

### Mutantes

- Aware UTC 21/07 02:00 deve projetar civilmente 20/07 23:00, competência 07 no corte 21. Matar `.date()` direto.
- Naive administrativo 21/07 02:00 deve conservar 21/07, competência 08. Matar conversão que interprete fuso inexistente.
- Batida sem resposta do juiz deve retornar não sei. Matar fallback civil.
- Revisão de turno 20/07 com saída 21/07 deve contemplar ambas as competências abertas. Matar retirada de qualquer ponta, inclusive o mutante existente `app/ponto/tests/par_relampago_mutantes.py:300`.
- Matar conversão civil usada para selecionar jornada em `recalcular_por_evento`, pela prova existente em `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:137-184`.

Casos e mutantes acima são propostas, execução [nao verificado].

### Perguntas de lei — 0

L-085 determina o dia da jornada, L-002 exige leitura da autoridade, L-030 protege a batida de chão, L-111 elimina funções abandonadas e L-110 exige casos respondidos pela regra. (`app/docs/LEIS.md:60,78,119,138-139`)

A guarda civil tem prova específica na revisão e na escrita. A autoridade pode atribuir dia civil a marca sem reclamante mediante julgamento expresso, enquanto a ausência de resposta permanece `None`. (`app/ponto/turnos.py:3027-3034,3070-3096,3105-3114,3246-3292`)

O corte determina a precedência do comboio e a preservação das exportadas nesta obra. (`app/docs/CORTES.md:827-832`)

## 19/12 10:22 · sessao 1b42d3a7c13d · - · - · origem=Ronald (tmux)

### Sítios 15 e 16 — fechamento

**Classificação:** normalização civil necessária, com separação explícita dos contratos. A função `_so_a_data` normaliza datas e instantes. Os eventos de batida já entregam o conjunto dos dias julgados, enquanto a revisão C13 exige também a competência civil. (`app/ponto/services/fechamento.py:1947-1959,2224-2226,2254-2265,2355-2368`)

- Evento ordinário de batida usa os dias de `dias_do_salvamento`, inclusive os dias anteriores afetados. A exclusão preserva os dias julgados antes do delete. (`app/ponto/registro_batida.py:267-277,435-447`)
- A revisão preserva a união da competência civil e das competências dos turnos afetados, individualmente sujeitas ao K6. (`app/ponto/registro_batida.py:419-420`, `app/ponto/services/fechamento.py:2364-2368`)
- Nenhum chamador produtivo identificado entrega timestamp de batida a `recalcular_por_evento` sem informar `dias_da_jornada`. (`app/ponto/registro_batida.py:276,446`)
- Uso produtivo de datetime naive representando batida [nao verificado].

### Desenho proposto

- `recalcular_por_evento(colaborador, dia_do_fato=None, *, dias_da_jornada=None, ...)`, com `dia_do_fato` administrativo explicitamente `date`. Para eventos de batida, o conjunto informado pelo juiz governa a seleção. Conjunto vazio implica nenhuma lavra. (`app/ponto/services/fechamento.py:2254-2265`)
- `recalcular_na_revisao(colaborador, dia_civil, *, empresas_da_revisao, dias_do_fato)`, com dia físico separado dos dias julgados. Preservar as duas competências e as travas do ato. (`app/ponto/services/fechamento.py:2346-2368`)
- `competencias_do_fato` e `competencia_do_fato` recebem datas explícitas. Preservar o passeio de competências delegado à autoridade existente. (`app/ponto/services/fechamento.py:1962-1993`, `app/ponto/services/dia_pago.py:748-764`)
- A normalização civil permanece necessária para quatro usos externos, comprovados abaixo. Se renomeada, eliminar a assinatura antiga e migrar os consumidores conforme L-111. (`app/docs/LEIS.md:139`)

| Consumidor da normalização civil | Necessidade |
|---|---|
| `app/ponto/registro_batida.py:41-51` | Distância física entre timestamp e célula, dentro da margem de coalescência. |
| `app/ponto/services/par_relampago_na_lista.py:92-111` | Confronto entre vínculo civil e vínculo do turno, com PK e dia julgado disponíveis. Divergência devolve desconhecido. |
| `app/ponto/services/par_relampago_na_lista.py:314-342` | Guarda da janela física de recomposição, incluindo dias julgados. |
| `app/ponto/services/par_relampago_na_lista.py:489-507` | Reabertura da porta incluindo dia civil, turno e demais dias afetados. |

Reclassificar os dois sítios como P no registro J, com justificativa específica e preservar a detecção estrutural em B2. O B1 exige tratamento explícito da classificação por sítio e expressão, preservando a detecção de derivações novas. (`app/ponto/tests/test_contract_no_batida_date.py:344-345`, `app/core/medida_turno_do_par.py:200-227,391-442`)

### Provas

- Corte 21, plantão E20/07 19h–S21/07 02h. Evento ordinário cuja resposta do juiz seja somente 20/07 recalcula julho. Revisão contempla julho e agosto, respeitando o veto de cada competência. (`app/ponto/tests/test_juiz_unico_eventos.py:365-376`, `app/ponto/services/fechamento.py:2355-2368`)
- Mutantes civil exclusivo, turno exclusivo, fallback quando a lista julgada está vazia, substituição de localização consciente por `.date()` UTC, revisão pós-commit e vínculo pelo cadastro atual. (`app/ponto/tests/par_relampago_mutantes.py:299-301,335-338,358-360`, `app/ponto/services/fechamento.py:1957-1959,2254-2265`)
- Preservar testes de recálculo conjunto e guarda C13, inclusive `test_revisar_par_relampago.py:162-207,527-545,820-829`. Reforçar o último com apenas o dia julgado em `dias_do_fato`, para provar a contribuição civil independente. [nao verificado]
- Preservar testes dos eventos afetados e sua atomicidade. (`app/ponto/tests/test_juiz_unico_eventos.py:311-338,365-376,429-452,497-508,595-657,791-835`)
- Caso a normalização seja renomeada, adaptar extrações e dublês existentes. (`app/ponto/tests/test_e5_evento_mantem_o_gravado.py:172`, `app/ponto/tests/test_resolver_passa_na_frente.py:140,202`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:78,86`)

A medida na sombra deve confrontar, por colaborador e competência, os conjuntos de dias julgados e civis, lavras realizadas, invalidações, vetos, cifras mensais e diárias e hash do TXT exportado. Impacto monetário real [nao verificado]. Execução de REDs, mutantes e DIFF [nao verificado]. Nenhuma alteração de arquivo realizada.

## 19/12 10:22 · sessao e7971c6f6741 · - · - · origem=Ronald (tmux)

## Sítio 11 — `app/ponto/services/dia_pago.py:132`

**Decisão:** eliminar a derivação civil e manter `_dia_de` como leitor estrito do mapa `id(periodo) → dia_da_jornada`. A ausência de resposta deve produzir `None`, propagado como ausência de julgamento, com recusa da escrita incompleta. (`app/ponto/services/dia_pago.py:109-136`, `app/docs/LEIS.md:60,65,115,119,139`)

### Chamadores

| Chamador | Informação disponível |
|---|---|
| `lavrar` | Colaborador, competência, períodos normais, três partições de folga e mapa. (`app/ponto/services/dia_pago.py:160-166,198,250,262,276`) |
| `dobra_da_folga_feriado` | Períodos promovidos e mapa. Chamadores em `dia_pago.py:261`, `fechamento.py:1231`, `alimentacao.py:382`. |
| `_rubricas_da_particao_ft` | Resultado completo e partição FT. (`app/ponto/calculador/alimentacao.py:370-413,547`) |
| `dias_fora_do_dia_pago` | Colaborador, autoridade do período, mapa e DiaPago já lavrado. (`app/folha/porta_export.py:73-125`) |
| `he_acima_do_teto_por_dia` | Períodos, mapa, janela e autoridades de previsto e intervalo declarado. (`app/folha/porta_export.py:319-367,583-591`) |

O fechamento passa o mapa às lavras motor e oráculo, com os mesmos objetos de período. A partição FT já exige a identidade no mapa. O DIFF também chama a projeção FT. (`app/ponto/services/fechamento.py:1462-1498,1525-1544`, `app/ponto/calculador/regras.py:398-406`, `app/ponto/management/commands/diff_calculador.py:296-302`)

### Desenho

- `_dia_de(p, mapa) → date | None` exige entrega explícita. Mapa ausente, vazio, sem identidade ou valor nulo produz `None`. Morrem a derivação civil e a justificativa histórica de fallback. (`app/ponto/services/dia_pago.py:109-132`)
- `dobra_da_folga_feriado(ft_feriado, dia_da_jornada)` exige o mapa. Sem dia, recusa agrupamento, pois o suprimido é distribuído entre os pares do mesmo dia. (`app/ponto/services/dia_pago.py:139-157`, `app/ponto/motor_calculo_v2.py:774-812`)
- `lavrar` pode conservar mapa opcional para chamadas exclusivamente de grade, furo ou ajuste. Havendo período real, a cobertura é obrigatória. Recusar antes de substituir linhas, pela `RecusaDeProcedencia` existente. Atualmente os quatro laços descartam `None`, o que perderia minutos ao apagar e recriar a competência. (`app/ponto/services/dia_pago.py:135-136,198-201,250-253,262-265,276-279,343-396`)
- Propagar ausência à transação do fechamento, preservando a lavratura anterior. A escrita motor já possui rollback e a sombra tem savepoint próprio. (`app/ponto/services/fechamento.py:1457-1508,1525-1558`)
- A projeção FT recusa a resposta incompleta antes de criar chave `None`. As testemunhas informam `sem_dia_da_jornada` como motivo de ausência de medição. O teto precisa propagar esse estado à medição, mantendo a lista de divergências nos casos efetivamente julgados. (`app/ponto/calculador/alimentacao.py:377-413`, `app/folha/porta_export.py:106-125,344-367,586-591,623-627,713-737`)
- `retratar_exportada` já lê a grade gravada, as linhas existentes e os ajustes gravados. O argumento histórico para o fallback envelheceu. Nenhuma alteração ou execução dessa porta integra a cura. (`app/ponto/services/dia_pago.py:440-464,484-555`, `app/docs/CORTES.md:827-831`)

### Testes e mutantes [nao verificado]

Alterações necessárias nos contratos antigos:

- `test_o116_lavratura_le_o_dia_do_motor.py:55-82` — ausência de mapa e chave passa a exigir `None`. Manter mapa divergente e ausência de entrada. Fortalecer o AST em `:84-120` para conferir todos os chamadores remanescentes. Preservar mescla em `:122-163`.
- `test_dia_pago_soma.py:233,259,274-277`, `test_o140_furo_lavrado.py:81,97,107,157,160,171,175` e `app/folha/tests/test_porta_do_export.py:493-503` — fixtures com períodos devem construir e entregar mapa explícito.
- Chamadas só com furo, ajustes ou rubricas já diárias permanecem válidas. (`test_o140_furo_lavrado.py:70,116,133-134`, `test_o116_lavratura_le_o_dia_do_motor.py:197-218`, `test_feriado_um_juiz.py:596`)
- Controles existentes de atribuição, agrupamento, rollback e exportada em `test_ramo2b_turno_que_cruza.py:299-302`, `test_feriado_um_juiz_porta.py:461-475,477-498`, `test_feriado_um_juiz.py:1053-1075`, `test_feriado_sem_limite_do_suprimido.py:471-487`, `test_retrato_exportada.py:142,175,199,214,245`.

| RED proposto | Mutante |
|---|---|
| Escala 12x36, D trabalha 23:50–07:50, adjacentes folga. E D+1 00:02, S 07:51. Todo valor pertence a D. Remover chave do mapa deve recusar lavratura e informar testemunha não medida. (`app/folha/tests/test_porta_do_export.py:362-423`) | Data civil, omissão de mapa, descarte silencioso. |
| Véspera 18–22, feriado 03–07, vão de cinco horas. Ambas as lavras devem atribuir 8 h comuns à véspera. Omitir a chave de um par exige recusa integral. (`app/ponto/tests/test_feriado_um_juiz_porta.py:461-475`) | Agrupar em outro dia, perder um par, substituir parcialmente. |
| Feriado em dobra, 26 h trabalhadas e 60 minutos de suprimido. HE100 de 25 h na regra do caso existente. (`app/ponto/tests/test_feriado_um_juiz.py:1010-1027`) | Misturar dias desconhecidos, duplicar indenização. |
| Ausência real de pares com furo ou ajuste conhecido conserva a linha que cabe ao ato. (`app/ponto/tests/test_o140_furo_lavrado.py:70-73,111-119`) | Recusa indiscriminada. |

Reavaliar mutantes existentes que dependem da sintaxe antiga: `ramo2b_c2n_mutantes.py:31-35`, `ramo2b_c2u_mutantes.py:33-39`, `feriado_um_juiz_mutantes.py:315-329`. Execução de RED e mutantes [nao verificado].

### Dinheiro e medida

Além da data da rubrica, o erro pode mudar a distribuição do suprimido na dobra, o teto de HE que a testemunha fiscaliza e a soma mensal caso haja descarte de períodos. (`app/ponto/services/dia_pago.py:149-157,197-283,372-396`, `app/ponto/services/fechamento.py:1231-1242`, `app/folha/porta_export.py:344-367`)

O comentário histórico reporta 3.204 períodos em 10/2026, nenhum sem mapa, 11 discordâncias de dia em seis colaboradores e cinco realocações com efeito em três. A medição contemporânea permanece [nao verificado]. (`app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:11-18`)

Na sombra, medir gravado/hoje/novo por rubrica pelo instrumento de frota e comparar também as linhas reais de `DiaPago` por colaborador, competência e dia mediante transação desfeita. Publicar cobertura, recusas, períodos e minutos sem mapa e divergências das testemunhas. O DIFF mensal sozinho não prova a distribuição diária. (`app/ponto/services/diff_frota.py:1-25,45-98`, `app/ponto/management/commands/diff_calculador.py:265-302`, `app/folha/porta_export.py:713-737`)

### Censo fechado

Arquivos previstos: `dia_pago.py`, `fechamento.py`, `alimentacao.py`, `folha/porta_export.py`, `diff_calculador.py` se sobreviver à aposentadoria, testes enumerados e baixa simultânea das duas catracas. (`app/ponto/tests/test_contract_no_batida_date.py:327`, `app/core/tests/test_medida_turno_do_par.py:233,291`)

A implementação aguarda o comboio e deve receber a versão já pousada de mapa e períodos. A lista efetiva de arquivos em voo permanece [nao verificado]. (`app/docs/CORTES.md:827-831`, `app/docs/BACKLOG.md:2552-2554,2922`)

**Perguntas de lei: 0.** L-085 determina a jornada, L-002 determina a leitura, L-007 e L-095 guardam a escrita íntegra, L-111 exige a retirada do segundo juiz, L-099 exige nomear divergências e L-113 tem seu alcance condicionado ao corte explícito desta obra. (`app/docs/LEIS.md:60,65,115,119,124,139,160`, `app/docs/CORTES.md:827-831`)

Leitura somente estática. Nenhum arquivo alterado. Uma janela de leitura ultrapassou o limite aproximado solicitado, em `test_o116_lavratura_le_o_dia_do_motor.py:106-244`.

## 19/12 10:21 · sessao 02daf6e46c70 · - · - · origem=Ronald (tmux)

**Sítio 7 — competência da escrita.** A F6 utiliza o dia físico da marca e o dia do turno, quando fornecido, convertendo ambos em competência pelo corte da empresa. Recusa `aprovado` ou `exportado` por colaborador. A pergunta é distinta de K4 e K6. (`app/ponto/janelas.py:87-104`, `app/core/juizes.py:76-82`, `app/chamados/services/passivo_validado.py:132-145`)

**Chamadores diretos da F6**

| Chamador | Insumos disponíveis |
|---|---|
| `app/ponto/registro_batida.py:208` | Colaborador, instante, tipo, dia opcional. |
| `app/ponto/services/flip_batida.py:38-45` | Colaborador, PK da marca sob trava, dia já julgado por T1. |
| `app/chamados/services/materializacao.py:925-930` | Colaborador, pergunta, instante e dia da pergunta. |
| `app/escala/management/commands/lavrar_foto_folgas.py:90-98` | Colaborador e datas administrativas das duas pontas do mês civil. |

**Chamadores produtivos de `registrar_batida` sujeitos à F6 que deixam o dia ausente**

| Chamador | Dia disponível ou fonte existente |
|---|---|
| `app/chamados/services/acoes_chamado.py:35-51` | Colaborador, instante, tipo. T1 por tentativa. |
| `app/chamados/services/materializacao.py:1794-1821` | Pergunta, colaborador, instante da primeira entrada. Âncora declarada em `:623-643` e T1 por tentativa. |
| `app/ponto/views.py:1883-1903` | `j.data_turno`, colaborador, instante informado de saída. |
| `app/ponto/services/justificativa.py:206-223` | Justificativa, colaborador, instante informado de saída. |
| `app/ponto/services/justificativa.py:538-554` | Justificativa, colaborador, batida de entrada, instante de saída. |
| `app/ponto/services/veredito_celula.py:480-497` | Colaborador, célula do dia, nova marca. Dia ausente se `motivo is None`. |

A materialização de hora já passa o dia da pergunta em `app/chamados/services/materializacao.py:1683-1693`. T1 admite tentativa em memória com colaborador, instante e tipo, sem exigir PK. (`app/ponto/turnos.py:3070-3096`)

**Desenho.** F6 com dois modos explícitos, marca com instante e dia julgado obrigatório ou data administrativa. Guarda física e da jornada continuam no mesmo juiz. Sem resposta do dia, ajuste/flip recusado com motivo explícito. O leitor da pergunta recebe o dia existente e conserva a ordem K6/F6. Morre `_meio_dia`, cujo único chamador transforma datas administrativas em timestamps artificiais. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`, `app/chamados/services/materializacao.py:913-931`, `app/escala/management/commands/lavrar_foto_folgas.py:85-98`, `app/docs/LEIS.md:139`)

**Controles legados.** Adaptar entradas sem dia ou mocks da assinatura em `app/ponto/tests/test_f4e_ordem_batida.py:241-242`, `app/chamados/tests/test_bug_par_projetado.py:684-727,817-822,987-998`, `app/chamados/tests/test_dia_batida_c1.py:41-54,407-424`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:28-70` e `app/ponto/tests/test_registrar_batida.py:45-78`. Conservar as asserções de recusa, aceitação, dedup, colisão e rollback. Preservar os selos de flip, folga civil e K6 prioritário em `app/ponto/tests/test_dia_batida_leitores_c10.py:17-47`, `app/ponto/tests/test_flip_auto.py:29-58`, `app/escala/tests/test_foto_folga_continua.py:199-206` e `app/chamados/tests/test_bug_par_sem_banco.py:152-178`.

**REDs propostos.** Corte 21, cadastro 20/11 19h–21/11 07h, E19h e tentativa S02h: novembro fechado/dezembro aberto recusa, novembro aberto/dezembro fechado recusa, ambos abertos aceita. Mutantes por dia civil sozinho, dia do turno sozinho, dia desconhecido tomado por civil, mês civil no lugar da competência e inversão K6/F6. Uma tentativa sem resposta do T1 recusa explicitamente. A prova da execução permanece [nao verificado]. (`app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`, `app/ponto/tests/test_dia_batida_leitores_c10.py:17-47`, `app/ponto/janelas.py:36-45,87-104`)

**Dinheiro.** A alteração de permissão pode modificar marcas e períodos. Medir em sombra divergências de autorização por colaborador/PK ou tentativa, competências envolvidas, rubricas e `FechamentoMensal` por competência, além da invariância de exportadas. (`app/ponto/registro_batida.py:202-230,267-277`, `app/ponto/services/flip_batida.py:51-60`, `app/ponto/management/commands/diff_calculador.py:30-47,625`) Resultados [nao verificado].

**Perguntas de lei: 0.** L-085 resolve o dia da jornada, a F6 responde à permissão da escrita e o teste C4 sela a proteção simultânea das duas competências. (`app/docs/LEIS.md:119`, `app/core/juizes.py:80-82`, `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`)

## 19/12 10:21 · sessao 1a87f6196e9a · CAMINHO-DO-20-1912-1020 · verificador · origem=Code

RESUMO: verde | proximo: desenho dos seis sítios em leitura e comboio pela regra | onde: app/docs/CORTES.md:828-831

O aval é compatível com a lei vigente, observadas as correções de contrato abaixo. Nenhuma pergunta nova de lei foi identificada. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:769-775,828-831`)

## 1. Catraca J — confirmado 30 = 14 + 16

O registro expande cada ordinal individualmente e conta exclusivamente a classe J. (`app/ponto/tests/test_contract_no_batida_date.py:391-410`)

| Nº | Função | Sítio em `app/ponto/motor_calculo_v2.py` | Registro J |
|---:|---|---|---:|
| 1 | `_periodos_pelo_marco` | 626 — dia da batida | 299 |
| 2 | `_periodos_pelo_marco` | 734 — dia do período | 300 |
| 3 | `_periodos_pelo_marco` | 735 — dia do intervalo | 301 |
| 4 | `MotorBase._dia_do_turno_do_par` | 1054 — `_ent.date()` | 302 |
| 5 | `MotorBase._previsto_do_dia` | 1399 — `quando.date()` | 303 |
| 6 | `MotorBase._intervalo_descontado_no_dia` | 1485 — `quando.date()` | 304 |
| 7 | `MotorBase._julgar_pontualidade` | 2306 — marcos | 305 |
| 8 | `MotorBase._julgar_pontualidade` | 2346 — entrada prevista | 305 |
| 9 | `MotorBase._julgar_pontualidade` | 2371 — volta do intervalo | 305 |
| 10 | `MotorBase._julgar_pontualidade` | 2451 — início na véspera | 305 |
| 11 | `MotorBase._julgar_pontualidade` | 2453 — início no dia | 305 |
| 12 | `MotorBase._julgar_pontualidade` | 2463 — referência da saída | 306 |
| 13 | `MotorBase.calcular_mes` | 2663 — fallback civil | 307 |
| 14 | `MotorBase.calcular_mes` | 2691 — herança por distância | 310 |

Registro dos 14 em `app/ponto/tests/test_contract_no_batida_date.py:295-310`.

Os 16 restantes estão distribuídos nos dez arquivos indicados pelo censo_16. A contagem confere. (`app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251-258,314,320,324,327,338-345`)

## 2. As quatro invariantes

**Confirmado.** O item 1 incorpora expressamente as mesmas quatro invariantes do aval de 10/12. (`app/docs/CORTES.md:828`; `app/docs/PROMPTS.md:3700`)

| Invariante | Condição vigente |
|---|---|
| a | Zero juiz novo. |
| b | Sem default fora do juiz. Ausência de dia julgado significa “não sei”. |
| c | L-031/L-032 e CLT art. 58 §1º. Desconto pelo cadastro e indenização exclusivamente pela marca declarada com trilha. |
| d | DIFF na sombra por competência e opus final antes do pouso. | [nao verificado]

Continuam vinculantes o escritor único de C9 e a proibição de tocar a GUARDA_COMPETENCIA. (`app/docs/PROMPTS.md:3700`; `app/docs/CORTES.md:801,828`)

### Divergência já respondida pela invariante (b)

Há quatro sítios com fallback civil explícito.

- `app/ponto/motor_calculo_v2.py:734-735` — o filtro de períodos e intervalos recorre ao calendário quando falta a chave julgada.
- `app/ponto/motor_calculo_v2.py:1054` — devolve a data civil quando falta a resposta do juiz.
- `app/ponto/motor_calculo_v2.py:2663` — preenche a ausência do dia julgado com a data civil da entrada.

Dois testes exigem expressamente o comportamento antigo. [nao verificado]

- `app/ponto/tests/test_filtro_do_marco_pelo_dia_da_jornada.py:73-74` — exige apagar a cauda pelo dia civil quando falta o mapa.
- `app/ponto/tests/test_ramo2_heranca_vao.py:251-272` — exige `(DIA_21, None)` sem resposta geométrica.

Além disso, o sítio 2691 substitui o dia do juiz pela herança por distância, comportamento protegido pelo teste das bordas legadas. (`app/ponto/motor_calculo_v2.py:2663-2691`; `app/ponto/tests/test_ramo2_heranca_vao.py:854-864`)

**Lei e correção:** aplicar a L-085, a L-110 e a invariante (b). Alimentar os leitores com o julgamento existente e corrigir os testes que exigem fallback. Na ausência efetiva de resposta, propagar “não sei”. A marca sem reclamante pode receber o dia civil quando essa for a resposta do próprio juiz. (`app/docs/LEIS.md:119,138`; `app/docs/PROMPTS.md:3700`; `app/ponto/turnos.py:3027-3034`)

## 3. Comboio, DINHEIRO e MOTOR-879

- **RAIAS item 4.** O comboio exige uma árvore conjunta certificada, uma suite e pousos em sequência. Permanecem aplicáveis o limite de espera de 30 minutos, a separação em caso de vermelho e a exclusão por conflito de merge. A remissão expressa à regra resolve essas condições. A DIA espera ambos os pousos. (`.claude/skills/raias-e-pouso/SKILL.md:41-45`; `app/docs/CORTES.md:829-831`)
- **DINHEIRO.** O aval mantém a exigência específica de DIFF antecipado das competências 10, 11 e 12 e a proteção das exportadas. A L-113 admite recálculo fora da guarda em outros escopos. (`app/docs/CORTES.md:773,828`; `.claude/skills/dinheiro-e-exportacao/SKILL.md:25-39`)
- **GUARDA_COMPETENCIA.** A única entrada ativa no cadastro é 09/2026. A competência 10 foi retirada pelo aval GUARDA-10-B. (`app/ponto/services/fechamento.py:39-53`)
- **MOTOR-879-AO-DP.** Sem conflito de escopo. A 1/N da MOTOR pousa com o motor fechado e preserva o resultado do col879. O novo `!` pertence exclusivamente aos 14 sítios da DIA, cuja construção começa depois do comboio. Os 747 minutos seguem para redecisão do admin e o caso entra na bateria v3. (`app/docs/CORTES.md:795,828-831`; `app/docs/BACKLOG.md:2552`)

Prontidão simultânea para o comboio, ausência de conflito de merge e DIFF realizados [nao verificado].

## 4. Os seis sítios do desenho

**Conferem integralmente com x_3.**

| Censo | Sítio |
|---:|---|
| 5 | `app/ponto/calculador/nucleo.py:141` |
| 6 | `app/ponto/calculador/nucleo.py:241` |
| 7 | `app/ponto/janelas.py:96` |
| 11 | `app/ponto/services/dia_pago.py:132` |
| 15 | `app/ponto/services/fechamento.py:1958` — aware |
| 16 | `app/ponto/services/fechamento.py:1958` — naive |

O desenho deve contemplar os contratos de entrada sem dia, os dois ramos do normalizador e a guarda das duas competências. Esta última possui teste expresso que exige consultar a competência do turno e a do instante. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:186-192`; `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:55-76`; `app/ponto/tests/test_dia_batida_leitores_c4.py:19-39`; `app/ponto/janelas.py:96-104`)

## 5. ORDEM-VIVA-1912-1012

**Sem conflito de precedência.** O marcador está atualizado, a linha RAIAS coloca a cadeia na raia INSTRUMENTO e a ordem mantém a prioridade da primeira vaga andável. (`app/docs/BACKLOG.md:8-9,2023`)

- SELOS-LENTOS tem escopo declarado no `bin/tests/test_censo_antes_da_vaga.sh`. (`app/docs/CORTES.md:800`)
- B3-SOLTA tem escopo declarado no disjuntor e no selo `bin/tests/test_b3_solta_sozinho.sh`. (`app/docs/BACKLOG.md:1196`)

Os escopos registrados são de instrumento, permitindo sua precedência conforme a ordem viva. O conjunto efetivo de arquivos das candidatas em voo [nao verificado].

A fila de produto permanece INTERVALO, MOTOR e DIA, com a barreira de pousos sobre `ponto/` até completar o par. (`app/docs/BACKLOG.md:9,2023`; `app/docs/CORTES.md:829-831`)

**Conferência concluída por leitura estática.** HEAD, execução dos testes, DIFF e estado de produção [nao verificado]. [nao verificado]

## 19/12 10:21 · sessao c6df53715d5d · OS6-VOLTA-SMOKE · leitura · origem=Code

RESUMO: achado | proximo: medir colabs e dias afetados | onde: app/folha/retrato_folha.py:1101

## 1. JÁ FAZ? Parcialmente

- **Balde:** `dono_da_linha` lê o fio gravado e consulta `dono_e_acao_do_fio`, que usa `DONO_DO_FIO`. (`app/folha/retrato_folha.py:530-538`, `app/chamados/services/tarefa_do_dia.py:1222-1227`)
- **Botão:** a gaveta recupera o verbo gravado por data e consulta novamente o C19 pelo destino vigente. (`app/folha/retrato_folha.py:1101-1103`, `app/folha/portas_retencao.py:295-305`)
- **Fonte comum:** na lavra atual, `fora_da_folha` recolhe fio e ação da mesma publicação da tarefa. (`app/folha/fora_da_folha.py:256-289`)
- **Divergência:** a gaveta pode publicar o botão vigente independentemente do balde gravado. O ramo de leitura por data antecede a guarda `not tem_fio`. (`app/folha/retrato_folha.py:1096-1143`)

A BO-ROTULO compartilha os rótulos das publicações gravadas entre resumo e detalhe. (`app/folha/retrato_folha.py:580-629`, `:1190-1193`)

## 2. Os dois sintomas

### Sem ação COM botão

**Ainda alcançável pelo leitor do acervo gravado.** (`app/folha/retrato_folha.py:1101-1137`)

Estado de entrada suficiente:

- Retrato bloqueado por `furo_espelho`, com `dono='ninguem'`, data passada e ação explícita gravada nessa data. (`app/folha/retrato_folha.py:478-538`)
- C19 vigente oferece o mesmo verbo e o usuário possui permissão para abrir seu destino. (`app/chamados/services/tarefa_do_dia.py:953-956`, `:1008-1016`)

A porta real `colaboradores:painel_colaborador` entrega simultaneamente o balde gravado e o botão vigente ao template. (`app/colaboradores/views.py:1084-1093`, `app/templates/folha/_retrato_o_que_fazer.html:67-87`)

A inferência antiga de botão pelo tipo ou fio foi fechada. O teste `test_RED_retrato_gravado_nao_infere_porta_pelo_tipo_ou_fio` guarda essa correção. Outro teste preserva deliberadamente a ação explicitamente gravada mesmo em data marcada sem porta. (`app/folha/tests/test_os6_fio_unico_sem_banco.py:340-355`, `app/folha/tests/test_os6_botao_do_dia_c6.py:159-165`)

A existência desse JSON contraditório em produção e sua geração pelo lavrador atual estão [nao verificado].

### Sem leitura sem porta

**Continua alcançável pela própria lavra atual.**

Dia passado, retido, sem veredito ou com ata sem lâmpadas vencidas, sem outra ação alcançável e sem oferta de resolução. A tarefa publica `nao_sei=True`, `rota=None`. O agrupador devolve E quando nenhum dia possui ação, levando ao balde `sem_leitura_sistema`. (`app/folha/export.py:1480-1489`, `app/chamados/services/tarefa_do_dia.py:248-258`, `:837-851`, `app/folha/fora_da_folha.py:98-116`, `app/folha/retrato_folha.py:233-234`)

O teste `test_sem_porta_e_sem_leitura_nomeiam_a_data_nas_duas_partes` guarda expressamente essa apresentação. O contador estrutural continua com esperado zero. (`app/folha/tests/test_dono_cadastral_do_dia.py:1086-1099`, `app/folha/vigia_retido_calado.py:117-119`)

## 3. Contagem de produção necessária

| Sintoma | Funções reais para contar |
|---|---|
| Sem ação com botão | `dono_da_linha` + `portas_e_dias_da_linha`, contando colabs distintos e datas com `com_botao`. (`app/folha/retrato_folha.py:510`, `:1086-1137`) |
| Sem leitura sem porta | `fora_da_folha`, contando colabs do grupo E e os respectivos `dias_sem_leitura`. (`app/folha/fora_da_folha.py:279-298`) |

A sonda `sondar_botoes_do_retrato` já usa o leitor da gaveta, porém imprime identificadores. A medição solicitada deve usar o mesmo leitor e devolver somente totais. (`app/folha/management/commands/sondar_botoes_do_retrato.py:65-92`)

Registro de 03/12 — **3 colabs e 1 colab**, respectivamente. (`app/docs/BACKLOG.md:2061`). Quantidades atuais, dias afetados e dinheiro errado exportado [nao verificado].

## 4. ENTRADA-DE-OBRA

**Segue aberta para medição.** A correção do botão avançou, mas resta um caminho de divergência na leitura e permanece o estado estrutural sem leitura. (`app/folha/retrato_folha.py:1101-1137`, `app/folha/vigia_retido_calado.py:117-119`)

A aprovação como obra depende dos números atuais, do impacto financeiro e da possibilidade de correção na origem. Abaixo de dez colabs, sem dinheiro errado exportado, cabe saída simples. (`CLAUDE.md:233-238`)

Essas condições estão [nao verificado]. Testes examinados por leitura, execução [nao verificado]. [nao verificado]

## 19/12 10:21 · sessao 5153b94bbc2c · - · - · origem=Ronald (tmux)

## Sítio 5 — desenho confirmado

**Curar o ramo que recebe pares julgados.** A pergunta é qual dia recebe o trabalho, pausa, envelope e condição de aberto. Hoje a terceira posição do par responde, mas sua omissão ou `None` ativa a data civil da entrada. É dívida J efetiva, pela L-085 e pela catraca. (`app/ponto/calculador/nucleo.py:135-159`, `app/docs/LEIS.md:119`, `app/ponto/tests/test_contract_no_batida_date.py:251`)

### Chamadores

| Chamador direto | Informação disponível |
|---|---|
| `rubricas_por_dia`, integral e base HE | Colaborador, resultado, células e segmentos já julgados pelo mapa de identidades. (`app/ponto/calculador/alimentacao.py:87-102,145-175,518-524`) |
| `diff_calculador`, com `--pares-da-autoridade` | Colaborador, `aut.batidas` com PK, resultado e mapa. Já recupera ausência de dia pelo juiz quando há concordância das marcas e passa uma cópia local do resultado à alimentação. (`app/ponto/management/commands/diff_calculador.py:216-299,346-351,448`) |
| `periodo_do_dia` | Entrada, saída, intervalos, régua e dia fornecido por `reler`, que lê o mapa por identidade. (`app/ponto/calculador/periodo.py:334-356,596-615,755-763`) |

`reler` só tem chamadores de teste encontrados pelo censo textual. Sua definição e chamadas internas sobrevivem em `app/ponto/calculador/periodo.py:537,755,762`. Confirmar a baixa L-111 da releitura experimental antes de alterar seu contrato. Chamador dinâmico [nao verificado]. O caminho efetivamente lavrado chama `rubricas_por_dia` pelo fechamento e escreve a versão `oraculo` em DiaPago, isolada em savepoint. (`app/ponto/services/fechamento.py:1505-1541`)

### Desenho

- Receber obrigatoriamente pares `(entrada, saída, dia)` e permitir quarto elemento `True` para pausa de borda. A alimentação já constrói essa representação. O dia vem de `ResultadoMes.dia_da_jornada[id(p)]`. (`app/ponto/calculador/periodo.py:287-304`, `app/ponto/calculador/alimentacao.py:87-102,145-175`, `app/ponto/motor_calculo_v2.py:313,3011`)
- Par sem dia gera desconhecimento explícito. Matar a compatibilidade com pares de dois elementos e o fallback para triplas cujo terceiro elemento é `None`. A alimentação já contabiliza `sem_dia_da_jornada`. O DIFF e a lavra precisam tratar o total como incompleto, inclusive quando existem outros pares corretamente identificados no mesmo mês. (`app/ponto/calculador/nucleo.py:135-141`, `app/ponto/calculador/alimentacao.py:92-96,331,518`, `app/ponto/services/fechamento.py:1509-1550`)
- Se sobreviver à baixa L-111, `periodo_do_dia` precisa recusar dia desconhecido antes de consultar os mapas de minutos com default zero. (`app/ponto/calculador/periodo.py:347-356`)
- Após APOSENTA, tornar `pares` obrigatório também na assinatura da função sobrevivente, eliminando a entrada de sequência. (`app/ponto/calculador/nucleo.py:42,110-111,141,163`, `app/docs/PROMPTS.md:3766`)
- Custo adicional zero de consulta para os leitores que já têm o mapa. Preservar teste de pureza de `periodo_do_dia` se essa porta continuar viva. (`app/ponto/tests/test_o280_bateria_da_lei.py:3744-3770`)

### Testes e mutantes [nao verificado]

| Teste existente | Destino | [nao verificado]
|---|---|
| `test_e6_oraculo_julga_impar.py:151-170` | Preservar 667 trabalhados, 60 pausa, tudo no dia 22/09. |
| Mesmo arquivo `:172-185` | Inverter o teste que exige divisão pelo calendário. Sem dia, desconhecido. | [nao verificado]
| Mesmo arquivo `:187-192` | Inverter o teste que exige aceitação de dois elementos. | [nao verificado]
| Mesmo arquivo `:195-202` | Preservar aberto na jornada anterior. |
| `test_calculador_regras.py:157-189` | Fornecer dia explícito e manter 502 min do par fechado e zero trabalho do aberto. A comparação com 262 min por sequência morre na APOSENTA. |
| `test_e6_turno_nao_cresce_sem_fim.py:157-170` | Preservar a invariância à ordenação, com dia date, 540 trabalhados, 60 pausa, 600 envelope. |
| `test_ramo2b_c2t_escopo.py:40,75`, `test_ramo2b_c2u_escopo.py:53`, `test_ramo2b_c2h_saida.py:275-284`, `test_ramo2b_c2_base_da_he.py:498-516` | Preservar os pares já carimbados e as medidas da base HE e pausa de borda conforme o comboio. |
| `test_s5b_porta_unica.py:108-135` | Preservar proibição de segundo pareamento e adaptar ao contrato obrigatório de pares. |
| `test_instrumentos_dia_do_turno.py:114-135,150-166` | Preservar o dia publicado, a recuperação pelo juiz e a declaração de ausência. Migrar o auxiliar do DIFF, hoje executado por sequência (`:83-89`), quando esta morrer. | [nao verificado]

REDs propostos:

- Cadastro 12x36, D 18:53–D+1 07:00, pausa batida 01:00–02:00. Resultado 667 trabalhados e 60 de pausa em D. Mutante civil divide 367/300 minutos e perde os 60 de pausa entre segmentos. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:151-185`, `app/ponto/calculador/nucleo.py:141-157`)
- Cadastro D 23:50–D+1 07:50, entrada D+1 00:02 e saída 07:50. Resultado do juiz D. Mutante civil atribui 468 min a D+1. Caso de cadastro e marcas já existente. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:45-80,137-148`)
- Remover o mapa e tornar a marca de entrada não apurável. Nenhum dia recebe a parcela. Mutantes descartam a parcela sem contar, criam chave `"None"` ou afirmam zero. (`app/ponto/tests/test_instrumentos_dia_do_turno.py:150-166`, `app/ponto/calculador/alimentacao.py:92-96`)
- Pausa colada à entrada com quarto elemento `True`; conservar sua contribuição ao envelope e pausa, sem somá-la como trabalho. Mutante perde a quarta posição. (`app/ponto/calculador/periodo.py:296-304`, `app/ponto/calculador/nucleo.py:148-157`, `app/ponto/tests/test_ramo2b_c2h_saida.py:275-284`)

Execução dos REDs e mutantes [nao verificado].

### Dinheiro, sombra e pouso [nao verificado]

O erro pode mover trabalho para folga, dividir pausa e envelope, afetar rubricas, HE, dobra e teto de pontualidade. Os números históricos registrados no código são −952,38 h de trabalhadas na competência 10 por omissão do dia, +1.035,67 h de folga trabalhada e −1.231,24 h de trabalhadas. Sua ocorrência na produção atual [nao verificado]. (`app/ponto/calculador/nucleo.py:79-82,123-130`, `app/ponto/calculador/alimentacao.py:538-624`)

Medir em sombra por competência e dia-colab/rubrica, mais contagem de períodos e minutos sem atribuição. Lacunas tornam o total incompleto e o excluem da comparação. Conservar identidade do resultado publicado e comparar com o gravado sem escrita, conforme os contadores e relatório existentes. (`app/ponto/management/commands/diff_calculador.py:273-274,553-578,614-633`)

Arquivos previstos para a cura são `nucleo.py`, `alimentacao.py`, `diff_calculador.py`, controles citados e ambas as catracas. `periodo.py` e seus testes dependem do recenso L-111 da releitura experimental. O chamador de sombra em `fechamento.py:1509-1550` e a procedência de `dia_pago.py:344-352` devem coordenar a recusa de total incompleto. A INTERVALO altera a interpretação das pausas que chegam por esses caminhos, e o MOTOR altera o dia publicado. Recompor e verificar os contratos depois do comboio obrigatório. (`app/docs/PROMPTS.md:4049`, `app/ponto/calculador/alimentacao.py:129-175`, `app/ponto/tests/test_contract_no_batida_date.py:251`, `app/core/tests/test_medida_turno_do_par.py:212,270`)

**Perguntas de lei — 0.** L-085 resolve a pertença diária, L-095 estabelece leitura da lavratura e L-111 determina baixa de sítios sem chamador. (`app/docs/LEIS.md:119,115,139`)

## 19/12 10:15 · sessao a63d1a21af39 · ORDEM-VIVA-1912-1012 · verificador · origem=Code

RESUMO: verde | proximo: volta_c1b da SELOS-LENTOS-CENSO-300 | onde: BACKLOG.md:2023 [nao verificado]

**A. Registro fiel.** Marcador, IDs, ordem das raias e PAREI conferem. A ordem anterior consta substituída. A realização no mesmo commit fica [nao verificado]. (BACKLOG.md:8-11,2022-2023; CORTES.md:816-825) [nao verificado]

**B. Fatos conferidos.**

- RECALCULO pousada, O317 encerrada e PETREA pousada. A PETREA ainda tem uma fatia aberta, sem alterar sua retirada da ordem prioritária. (BACKLOG.md:3365,1812,2985)
- As cinco dependências da B3-SOLTA-INSTAVEL conferem nos PROXIMOs fornecidos. (RELATO.md:1462,11520,11510,891)
- **20/20:** última célula vermelha, 30 sítios (14 no motor e 16 fora), estes últimos distribuídos em dez fatias que esperam MOTOR e INTERVALO. (RELATO.md:1258,1269; app/core/contratos_estruturais.py:225-231)
- As referências à espera da REGISTRO-LIMPO e ao pouso_p8 estão superadas pelos registros das 10:09. A decisão permanece válida. (RELATO.md:1454-1456; BACKLOG.md:2984)
- Dial preservado em duas vagas na cópia. (bin/codex_vagas.conf:1)

**C. Lei viva.** Nenhum impedimento identificado. O corte literal autoriza a precedência e a janela de pouso nos limites escritos. (CLAUDE.md:209-212; LEIS.md:133,140; CORTES.md:820-821; .claude/skills/fila-e-dossie/SKILL.md:25-29)

EC141 e PIRAMIDE continuam com suas perguntas abertas. (RELATO.md:371,407)

**perguntas de lei: 0**

## 19/12 10:11 · sessao 275db9383de7 · ORDEM-VIVA-1912-1005 · leitura · origem=Code

RESUMO: verde | proximo: volta_c1b da SELOS-LENTOS-CENSO-300 | onde: app/docs/RELATO.md:1454

**A. Registro — confere.**

- Marcador, ID, precedência e ordem das raias fiéis ao aval. Ordem anterior fechada às 10:09. `BACKLOG.md:8-10,2020-2021`.
- A enumeração das saídas foi invertida sem efeito na prioridade. O registro no mesmo commit está [nao verificado]. `CORTES.md:807`, `BACKLOG.md:2021`. [nao verificado]

**B. Fatos — conferem.**

- RECALCULO pousada, O317 encerrada e PETREA pousada. A PETREA ainda deve o primeiro efeito e possui fatia aberta. A O317 conserva saldo histórico. O corte autoriza as três saídas. `BACKLOG.md:3363,1811,2983`.
- As cinco esperas pela B3 conferem. ESMERIL, PISTA-PESO, PUBLICADOR, EC141 e LIMPEZA. `x_2_registros.md:14,17,20,23,26`. [nao verificado]
- A precedência da SELOS sobre REGISTRO foi aplicada às 10:09. As restrições de vaga ociosa e pouso após o reset estão registradas. `RELATO.md:1407,1454-1456`, `BACKLOG.md:2021`. [nao verificado]
- A trava antiga da ESMERIL por `pouso_p8` já está corrigida no registro. A PISTA cita `volta_p9/r.rc`, embora declare esperar o pouso. Lançadores [nao verificado]. `x_2_registros.md:14,17`, `RELATO.md:1458`.
- EC141 e PIRAMIDE continuam com perguntas abertas. Dial permanece em duas vagas. `RELATO.md:371,407`, `bin/codex_vagas.conf:1`.

**C. Leis — nenhuma oposição ao corte literal.**

A precedência respeita DEPENDENCIA-PUXA. A restrição de pouso e a inversão entre c1b e g1b possuem autorização específica. Permanecem exigíveis os selos e a medição sob carga normal. `.claude/skills/fila-e-dossie/SKILL.md:35-36`, `CLAUDE.md:31`, `CORTES.md:797-798,810-811`, `LEIS.md:140,567`.

As divergências documentais acima não alteram a decisão de fila. `CORTES.md:806-814`.

perguntas de lei: 0

## 19/12 10:11 · sessao 1a7e310747f5 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde 48 | proximo: Code e opus certificarem a volta inteira | onde: app/ponto/tests/dia_batida_c1_apoio.py:145

## Cura entregue

- D1. Carregada a fonte real de `ponto.janelas` antes de executar `turnos.py`, preservando o timezone do dublê e a precedência dos atributos de `extras`. `app/ponto/tests/dia_batida_c1_apoio.py:133-149`
- D2. Registrada a composição. Contadores medidos: pareadores=9, derivações=47, A1=6, B1=44. `app/core/tests/test_medida_turno_do_par.py:131-145`
- D3. Retirada exclusivamente a linha correspondente ao teste curado. `app/core/tests/testes_sem_relogio.txt:341`

O diff contém somente os três arquivos autorizados.

## RED-CERTO

Execução local por `unittest`, sem Django, com bytecode desabilitado.

| Execução | Resultado |
|---|---|
| Antes da cura | 45 testes, 7 erros e 2 falhas | [nao verificado]
| Após a cura | 48 testes passaram | [nao verificado]
| Mutante D1 | 43 testes, os mesmos 7 erros | [nao verificado]
| Mutante D2 | Falha da composição |
| Mutante D3 | Falha da lista de dívida |

Os sete erros reproduzidos na base e no mutante são `ImportError` em `app/ponto/turnos.py:42`.

| Teste | Local | [nao verificado]
|---|---|
| Lote publica veto K6 | `app/chamados/tests/test_dia_batida_c1.py:219` |
| Lote reapresenta saída overnight | `app/chamados/tests/test_dia_batida_c1.py:237` |
| Presença na borda inicial | `app/escala/tests/test_dia_batida_c1.py:55` |
| Presença na borda final | `app/escala/tests/test_dia_batida_c1.py:62` |
| Retratada única | `app/escala/tests/test_dia_batida_c1.py:68` |
| Parou conta cinco dias | `app/ponto/tests/test_dia_batida_c1.py:241` |
| Preserva volume da pauta | `app/ponto/tests/test_dia_batida_c1.py:249` |

As duas falhas restantes foram reproduzidas em `app/core/tests/test_medida_turno_do_par.py:497` e `app/core/tests/test_selo_teste_sem_relogio.py:74`.

Volta inteira de 20.910 testes após a cura e certificação pelo Code e opus [nao verificado]. [nao verificado]

## Censo dos demais dublês

A busca estática encontrou os seguintes casos relevantes.

- `app/ponto/tests/test_feriado_l097_c11.py:399` e `:455` montam o pacote `ponto` falso com o atributo `janelas`. Exercitam `apurar_lote`, que consome esse atributo em `app/ponto/services/he_pendente_lavrado.py:188`.
- `app/ponto/tests/test_dedup_retratada_c1.py:127-129` extrai exclusivamente `batidas_apuraveis`.
- `app/chamados/tests/e3_c8b_apoio.py:134-167` extrai funções selecionadas e fornece seus próprios módulos.
- `app/chamados/tests/test_os6_relogio_memoria.py:700` e `app/ponto/tests/test_juiz_unico_eventos.py:162` usam a importação normal de `ponto.turnos`.

Nenhum caso adicional exigindo a mesma cura foi identificado nesses leitores. Execução dos demais dublês [nao verificado].

## Diff

```diff
diff --git a/app/core/tests/test_medida_turno_do_par.py b/app/core/tests/test_medida_turno_do_par.py
@@ -140,6 +140,7 @@ COMPOSICAO_REGISTRADA = [
     'escala/servico_jornada.py::turno_cruza_meia_noite',
     'escala/utils.py::donos_da_janela',
     'escala/utils.py::marcos_dna_periodo',
+    'ponto/janelas.py::limites_das_batidas_da_apuracao',
     # DIA-DA-BATIDA-JUIZ-UNICO f22: periodos_do_dia carrega a candidata da ata.
     'ponto/juiz_batida.py::_carregar_candidata_da_ata',
     'ponto/juiz_batida.py::_hhmm',
diff --git a/app/core/tests/testes_sem_relogio.txt b/app/core/tests/testes_sem_relogio.txt
@@ -338,7 +338,6 @@ ponto/tests/test_coberto_range_aberto.py
 ponto/tests/test_cobertura_caracterizacao.py
 ponto/tests/test_cobertura_followup.py
 ponto/tests/test_cobranca_suspensa_por_ausencia_aberta.py
-ponto/tests/test_colabs_em_turno_stored.py
 ponto/tests/test_contract_competencia_lavrada.py
 ponto/tests/test_credito_no_proprio_dia.py
 ponto/tests/test_declarar_dia.py
diff --git a/app/ponto/tests/dia_batida_c1_apoio.py b/app/ponto/tests/dia_batida_c1_apoio.py
@@ -130,8 +130,10 @@ def alimentacao(batidas=(), vinculo=None, dna=None, **extras):
     escala.update(extras.pop('escala.alimentacao', {}))
     servico = {'turno_cruza_meia_noite': funcao('escala/servico_jornada.py', 'turno_cruza_meia_noite')}
     servico.update(extras.pop('escala.servico_jornada', {}))
+    janelas_extras = extras.pop('ponto.janelas', {})
     with modulos(**{
         'django.utils': {'timezone': timezone},
+        'ponto.janelas': {},
         'ponto.models': modelos,
         'ponto.management.commands.detectar_par_relampago': {'DURACAO_ECO_SEG': 60},
         'ponto.motor_calculo_v2': {'MotorBase': SimpleNamespace(CADASTRO_NAO_DESCREVE_MIN=180)},
@@ -140,6 +142,10 @@ def alimentacao(batidas=(), vinculo=None, dna=None, **extras):
         'escala.utils': {'marcos_dna_periodo': lambda *_a, **_kw: dna or {}},
         **extras,
     }):
+        arquivo_janelas = 'ponto/janelas.py'
+        janelas = vars(sys.modules['ponto.janelas'])
+        exec(compile(fonte_real(arquivo_janelas), arquivo_janelas, 'exec'), janelas)
+        janelas.update(janelas_extras)
         exec(compile(fonte_real(arquivo), arquivo, 'exec'), jd)
         # O lote não tem atas. O dublê entrega somente essa alimentação.
         jd['papel_por_minuto_da_ata'] = lambda *_a, **_kw: {}
```

## Mutante D1

Executado em memória. Remove a alimentação da fonte real de `ponto.janelas` e restaura o comportamento da base.

```diff
--- a/app/ponto/tests/dia_batida_c1_apoio.py
+++ b/app/ponto/tests/dia_batida_c1_apoio.py
@@ -133,5 +133,3 @@
-    janelas_extras = extras.pop('ponto.janelas', {})
     with modulos(**{
         'django.utils': {'timezone': timezone},
-        'ponto.janelas': {},
         'ponto.models': modelos,
@@ -145,5 +143,1 @@
-        arquivo_janelas = 'ponto/janelas.py'
-        janelas = vars(sys.modules['ponto.janelas'])
-        exec(compile(fonte_real(arquivo_janelas), arquivo_janelas, 'exec'), janelas)
-        janelas.update(janelas_extras)
         exec(compile(fonte_real(arquivo), arquivo, 'exec'), jd)
```

Resultado observado: os sete erros retornaram por ausência de `limites_das_batidas_da_apuracao` em `app/ponto/turnos.py:42`.

Também foram exercitados em memória os mutantes de D2, retirando o registro da composição, e D3, reinserindo a linha de dívida. Ambos reproduziram suas respectivas falhas.

## LEI-AKITA

- Origem: `app/ponto/tests/dia_batida_c1_apoio.py:115`
- Testemunha: `app/ponto/janelas.py:12`
- RED: nove vermelhos reproduzidos localmente.
- Quem mais lê: os três `test_dia_batida_c1.py` enumerados acima.
- Juízes novos: 0.
- Padrão: juiz único.

`git diff --check` passou. Nenhum commit realizado ou `__pycache__` encontrado na conferência final. [nao verificado]

## 19/12 10:00 · sessao 3b277b5d9d20 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e RED-CERTO | onde: app/ponto/tests/test_envio_justificativa_unico.py:529

### Entrega

- D1. Três portas testadas, app por dia, web por dia e web por entrada, sem justificativa prévia. Cada cenário tem isolamento transacional. `app/ponto/tests/test_envio_justificativa_unico.py:548-566`
- D2. Percurso integral dos dois ícones, com GET sem redirecionamento, extração da opção HTML e POST pelo formulário apresentado. `app/ponto/tests/test_envio_justificativa_unico.py:568-612`
- D3. Helper compartilhado comprova justificativa pendente, texto persistido, vínculo recíproco, cobrança viva e identidade dos IDs de todos os chamados do colaborador. `app/ponto/tests/test_envio_justificativa_unico.py:90-109,529-546`

### Mutantes previstos para o RED-CERTO

| Mutante | Alteração mínima | Asserção atingida |
|---|---|---|
| A | Inserir chamado sem célula quando `entrada_pk` estiver presente. `app/ponto/services/justificativa.py:181` | Igualdade dos conjuntos de PKs. Teste:546,548 |
| B | Trocar o destino do ícone por `chamados:abrir` em cada painel. `app/templates/core/dashboard_colaborador.html:97` e `app/templates/core/dashboard_colaborador_v2.html:82` | GET e template esperado. Teste:580-582 |
| C | Suprimir o bloco que grava o ponteiro na cobrança. `app/ponto/services/justificativa.py:175-181` | Vínculo recíproco, nos dois testes novos. Teste:102,538 |

### Verificação

- Validação sintática por AST e `git diff --check` aprovadas.
- Diff restrito ao arquivo autorizado, com 86 linhas adicionadas.
- Execução Django, passagem da suíte e morte efetiva dos mutantes [nao verificado]. Certificação reservada ao Code e ao Opus verificador. [nao verificado]

## 19/12 09:58 · sessao f608837e2685 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde | proximo: validação pelo Code e opus verificador | onde: app/ponto/tests/test_e4b_c5_sem_banco.py:1262

**D1 — Cura aplicada** [nao verificado]

- Adicionada `EfeitoAusenciaRecusado(ValueError)` ao dublê, com a mesma base da exceção real. `app/ponto/tests/test_e4b_c5_sem_banco.py:1262`, `app/ponto/services/cartorio.py:1280`.
- Diff restrito a cinco linhas inseridas no arquivo autorizado, sem alterar asserções. `app/ponto/tests/test_e4b_c5_sem_banco.py:1262`.

**D2 — Outros dublês sem a classe, encontrados por leitura**

- `app/ponto/tests/test_os6_turno_aberto_saida.py:515`
- `app/chamados/tests/test_e4b_c4_tranca_memoria.py:50`
- `app/chamados/tests/test_o66_classe_c_memoria.py:124`
- `app/folha/tests/test_celulas_acumulador_sem_banco.py:37`
- `app/escala/tests/test_desfazer_corroboracao_regua_sem_banco.py:58` — `julgar_colab` simulado.

Falha nesses casos [nao verificado].

**RED-CERTO — Evidência local**

- Antes da cura, o RED existente reproduziu o `ImportError`. `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:82`.
- Após a cura, 66 testes dos dois módulos passaram via `unittest`, com importações do Django real bloqueadas. `app/ponto/tests/test_e4b_c5_sem_banco.py:983`, `app/ponto/tests/test_atela_pergunta_sem_par_lote.py:66`.
- Mutante executado em memória retirando `EfeitoAusenciaRecusado=EfeitoAusenciaRecusado`. O mesmo RED voltou a falhar pelo `ImportError`. `app/ponto/tests/test_e4b_c5_sem_banco.py:1266`.

Juízes novos: zero. A certificação pelo Code, a suíte integral e a verificação pelo opus permanecem [nao verificado]. [nao verificado]

## 19/12 09:56 · sessao 1cd10bab5667 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: verde | proximo: seguir c19 so com testes | onde: app/docs/RELATO.md:1436

**A.** Os quatro itens foram registrados sem mudança de sentido, inclusive o contador e a restrição às fases MSG-2 e MSG-3 (`BACKLOG.md:2703`, recorte x_2).

- Justificar, Chamados e Férias existem nos dois painéis (`dashboard_colaborador.html:81,97,154`; `dashboard_colaborador_v2.html:78,82,110`).
- As fases MSG-1 a MSG-3 conferem com o desenho anterior (`BACKLOG.md:2694`, cópia).
- Veto do DP, botão Atestado no desenho original e funcionamento do contador [nao verificado]. Não mudam a decisão de registro.
- A cópia local ainda apresenta a linha sem o novo corte (`BACKLOG.md:2693`). A atualização consta do recorte fornecido (`BACKLOG.md:2703`).

**B.** x_1 limita seu próprio aval ao registro. É compatível com x_3, autorizado independentemente pelo CASO-DE-ORIGEM (`PROMPTS.md:4045`; `RELATO.md:1432,1436`). Justificar desaparece nas fases MSG-2 e MSG-3. Provar seu percurso na MSG-0 continua necessário pelo aval original (`PROMPTS.md:2105`). Os dois ícones ainda apontam para `chamados:abrir` na cópia examinada. A correção na c18 e a execução dos testes estão [nao verificado]. Isso não muda a decisão de escopo. [nao verificado]

**C.** Nenhuma oposição encontrada nas leis examinadas.

- L-004 preserva o escopo literal dos dois avais (`LEIS.md:62`; `CLAUDE.md:208-211`).
- L-002, L-007 e L-061 sustentam autoridade e escritor únicos (`LEIS.md:60,65,97`).
- CASO-DE-ORIGEM exige prova até o pouso (`CORTES.md:728`; `CLAUDE.md:162-165`). [nao verificado]

**perguntas de lei: 0**

## 19/12 09:52 · sessao 331098acd173 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: vermelho | proximo: conferir a equivalencia da sonda e provar o caso literal no PRONTO | onde: CLAUDE.md:29-32, app/docs/CORTES.md:728

## 1. Conferência do aval x_1

| Item | Veredito | Amparo e conflito |
|---|---|---|
| Linha de base antes da c18 | **Verde no aval, vermelho na prova** | A medição é autorizada pela LEI-AKITA 8 e L-003. A equivalência com 11/11 e a antecedência à c18 estão [nao verificado]. CLAUDE.md:29-32, app/docs/LEIS.md:61-62. |
| CASO-DE-ORIGEM como portão do PRONTO | **Verde** | Expressamente previsto no corte vigente. app/docs/CORTES.md:728, app/docs/PROMPTS.md:3988, app/docs/LEIS.md:547. |
| Medição semanal após pouso | **Verde** | Acompanhamento do efeito em produção. O portão previsto é a prova do caso literal. app/docs/LEIS.md:159, CLAUDE.md:162-165. |
| Voltar ao chat se demonstrada queda | **Verde** | Respeita a condição literal do aval. CLAUDE.md:31-32,225-226. | [nao verificado]
| Preservar a c17 | **Verde** | Respeita construção em cópia e escopo autorizado. CLAUDE.md:33-34,189-192. | [nao verificado]
| Sonda existente, sem instrumento ou juiz novo | **Verde** | CLAUDE.md:216-218, app/docs/CORTES.md:728. |
| Limitar ao contrato MSG-0 | **Verde** | O aval original delimita a justificativa formal e seus dois leitores. app/docs/PROMPTS.md:2105, app/docs/BACKLOG.md:2693-2694. |
| Corrigir o ponteiro do BACKLOG | **Verde no aval, vermelho no registro** | BACKLOG:2693 ainda aponta para o log dado como ausente em x_1. PROMPTS:2105 contém o registro do aval original. O literal integral está [nao verificado]. | [nao verificado]
| Seguir fila, PAREI só em lei ou ! | **Verde** | CLAUDE.md:193-203,231-232. | [nao verificado]

A incorporação do CASO-DE-ORIGEM à LEI-AKITA 13 ainda consta como trabalho em construção. O corte já determina sua aplicação às obras abertas. (CLAUDE.md:39-45, app/docs/CORTES.md:343,728)

### Conferência da linha de base

| Recorte | Até 11/11 | Hoje | Sem ligação hoje |
|---|---:|---:|---:|
| Aval original | 339/579 (58,5%) | — | — |
| Turno vivo, todos os textos | 343/579 (59,2%) | 405/664 (61,0%) | 405 |
| Turno vivo, texto sobre ponto | 306/514 (59,5%) | 368/592 (62,2%) | 368 |

Fontes dos números: app/docs/BACKLOG.md:2693, x_1_aval.txt:1, x_2_linha_de_base.txt:36-52.

| Últimas quatro semanas (ULT4) | Todos os textos | Texto sobre ponto |
|---|---:|---:|
| 4 | 5/8 (62,5%) | 5/7 (71,4%) |
| 3 | 10/14 (71,4%) | 10/13 (76,9%) |
| 2 | 13/20 (65,0%) | 13/18 (72,2%) |
| 1 | 17/20 (85,0%) | 17/19 (89,5%) |

Fonte: x_2_linha_de_base.txt:39-42,54-57.

**Achado:** ambas as variantes cresceram 62 casos acumulados desde 11/11. Nenhuma reproduz os 339/579 originais. A janela de 30 dias, o predicado textual e a identidade da consulta original estão [nao verificado]. O dado fornecido não demonstra queda. (x_1_aval.txt:1-2, x_2_linha_de_base.txt:36-57)

**Ponteiro documental:** o destino localizável é `app/docs/PROMPTS.md:2105`. A correção cabe no aval x_1. (app/docs/BACKLOG.md:2693)

## 2. Caso literal por porta

A MSG-0 seleciona cobranças vivas do mesmo colaborador dos módulos `turno_aberto` e `batida_ausente`, pelo `dia_do_fato`. Envelopes são criados quando falta cobrança elegível. (app/chamados/catalogo/modulos.py:83, app/ponto/services/justificativa.py:16-44,105-123)

Na tabela, os testes citados pertencem a `app/ponto/tests/test_envio_justificativa_unico.py`.

| Porta | Arquivo:linha | Como liga a cobrança | Teste pelo estado gravado | Falta prova? | [nao verificado]
|---|---|---|---|---|
| App POST | app/api/urls.py:84, app/api/views.py:1938 | Dia informado ao serviço único | R5_E8 (:284-304), R13 (:368-431) | Execução [nao verificado] |
| Web por dia | app/ponto/views.py:1620-1642, app/templates/ponto/justificativa_form.html:34-36 | `dia:AAAA-MM-DD` resolve o dia | R5_E8 (:284-304), R10 (:492-499), R13 (:368-431) | Execução [nao verificado] |
| Web por entrada | app/ponto/views.py:1639-1642, app/templates/ponto/justificativa_form.html:31-32 | Entrada resolve o dia canônico do turno | E6/E7 (:209-246), R9 (:476-490), R13 (:368-431) | Falta conferir todos os IDs de chamados no cenário sem J prévia |
| Ícone Justificar antigo | app/templates/core/dashboard_colaborador.html:97 | Abre formulário web | R11 (:518-526), R10 (:492-499) | Percurso integral |
| Ícone Justificar v2 | app/templates/core/dashboard_colaborador_v2.html:82 | Abre formulário web | R11 (:518-526), R10 (:492-499) | Percurso integral |

**R13 contém a prova mais direta do contrato c15.** Percorre os estados terminais da origem e as três variantes de POST. Reconsulta a justificativa e a cobrança, verifica texto, mesma J, origem antiga preservada, ponteiro para a J e igualdade do conjunto de IDs de chamados antes e depois. (app/ponto/tests/test_envio_justificativa_unico.py:368-431)

### Provas faltantes

- **Web por entrada sem J prévia:** registrar os IDs de todos os chamados do colaborador. Enviar pela entrada oferecida. Reconsultar J, conferir texto, os dois ponteiros e igualdade dos IDs de chamados. E6/E7 contam chamados na célula e envelopes, deixando descoberta a criação de um chamado solto sem célula. (app/ponto/tests/test_envio_justificativa_unico.py:138-146,209-246)
- **Percurso dos dois ícones:** renderizar cada dashboard com cobrança viva, seguir o link, selecionar a opção apresentada e enviar. Conferir texto persistido, cobrança ligada, uma J e mesmos IDs de chamados. R11 encerra na verificação do endereço. (app/ponto/tests/test_envio_justificativa_unico.py:518-526)

O GET da API oferece turnos abertos dos últimos 30 dias. A disponibilidade do fluxo completo no cliente nativo em produção está [nao verificado]. O POST integra o contrato vigente. (app/api/views.py:1946-1982, x_3_contrato.md:12,21)

## 3. Entradas que permanecem

O censo encontrou dez links diretos e um redirecionamento para `chamados:abrir`.

| Entrada | Quem vê | Tela ativa para colaborador? | Arquivo:linha |
|---|---|---|---|
| Meu Atendimento, botão + Nova solicitação | Colaborador com flag ligada | Sim, condicional | app/templates/chamados/meu_atendimento.html:48 |
| Meu Atendimento, Pendências vazias | Idem, sem pendências visíveis | Sim, condicional | app/templates/chamados/meu_atendimento.html:122 |
| Meu Atendimento, Solicitações vazias | Idem, sem solicitações | Sim, condicional | app/templates/chamados/meu_atendimento.html:139 |
| Tabela de chamados vazia | Usuário autenticado | Endpoint ativo, chamador habitual [nao verificado] | app/templates/chamados/partials/tabela_chamados.html:64, app/chamados/views.py:344-373 |
| Central de Atendimento | Gestão | Restrita à gestão | app/templates/chamados/painel_gestao.html:17, app/chamados/views.py:756-760 |
| Dashboard2, Justificar Ausência | Ramo não staff do dashboard de gestão | Colaborador comum recebe v2 | app/templates/core/dashboard2.html:137, app/core/views.py:224-227,269-270 |
| Painel de justificativa, Iniciar conversa | Usuário com permissão `ver_justificativas` | Tela de gestão | app/templates/ponto/partials/painel_justificativa.html:104, app/ponto/views.py:1650-1656 |
| Bater Ponto, saída esquecida | Colaborador | Template legado | app/templates/ponto/bater_ponto.html:167, app/ponto/views.py:348-376 |
| Bater Ponto, confirmação pendente | Colaborador | Template legado | app/templates/ponto/bater_ponto.html:197, app/ponto/views.py:348-376 |
| Formulário de justificativa vazio | Colaborador sem opções oferecidas | Sim | app/templates/ponto/justificativa_form.html:21, app/ponto/views.py:1599-1615 |
| Redirecionamento de Justificar | Colaborador sem dia de cobrança elegível e sem J pendente | Sim | app/ponto/views.py:1585-1587 |

A flag das três entradas do Meu Atendimento nasce desligada por empresa. Seus valores em produção estão [nao verificado]. A aba Pendências usa um recorte que pode deixar cobranças vivas fora da lista. (app/chamados/services/solicitacoes_no_app.py:1-19, app/chamados/views.py:650-677, app/chamados/services/janela_colab.py:49-74)

Há também caminhos indiretos:

- Os dois ícones Justificar passam pelo redirecionamento acima. O dashboard atualmente selecionado para o colaborador é o v2. (app/templates/core/dashboard_colaborador.html:97, app/templates/core/dashboard_colaborador_v2.html:82, app/core/views.py:269-270)
- O push N3 aponta para o formulário de justificativa. O service worker do PWA abre a raiz ou focaliza uma janela existente. Entrega e navegação nativas [nao verificado]. (app/ponto/management/commands/processar_alertas_avancados.py:208-222, app/static/sw.js:102-109)
- A URL direta `/chamados/abrir/` permanece acessível ao autenticado. O POST próprio exige vínculo de colaborador. (app/config/urls.py:28, app/chamados/urls.py:11, app/chamados/views.py:146-219)

### O registro identifica a entrada?

**Não.** A abertura grava módulo, assunto, descrição, classificação e contexto do chamado. O registro não contém a tela ou o link de procedência. (app/chamados/views.py:168-207, app/chamados/services/abertura.py:47-65, app/chamados/models.py:52-85)

A atribuição dos 579 chamados históricos ou dos 405 casos com cobrança viva a cada uma das entradas permanece [nao verificado].

### Quais caminhos ainda produzem chamado solto?

- Meu Atendimento, se a flag permitir, inclusive com cobrança viva. (app/chamados/views.py:650-677)
- URL direta e tabela parcial, quando alcançada e enviado um formulário próprio válido. (app/chamados/views.py:167-207,344-373)
- Fallbacks de Justificar, quando há cobrança viva fora dos dois módulos cobertos ou sem dia canônico elegível. (app/ponto/services/justificativa.py:16-44, app/ponto/views.py:1585-1615)
- Entradas de gestão, se o usuário também possuir vínculo de colaborador e fizer abertura própria. (app/chamados/views.py:164-207)

A causa é comum: `abrir_chamado_local` chama `ChamadoColaborador.criar`, que insere um chamado novo. O módulo `chamados` não declara chave de dia e a abertura livre não fornece ponteiro de justificativa ou de cobrança. (app/chamados/services/abertura.py:47-65, app/chamados/models.py:1156-1196,1325-1341, app/chamados/catalogo/modulos.py:149-150)

**Conclusão:** a MSG-0 pode resolver integralmente seu caso literal e ainda deixar o contador agregado acima de zero. A meta geral depende da MSG-1, cuja porta única no servidor já está registrada. A redução efetiva após o pouso está [nao verificado]. (app/docs/BACKLOG.md:2693-2694)

## 4. Linha CASO-DE-ORIGEM do PRONTO

CASO-DE-ORIGEM: colab com cobrança viva de turno no dia do fato envia justificativa pelo app, web por dia e web por entrada (ícones Justificar) -> texto gravado na J do dia, cobrança aponta para a J, origem encerrada preservada, uma J e mesmos IDs de chamados antes/depois. app/ponto/tests/test_envio_justificativa_unico.py:368-431

---

Leitura somente. Nenhum arquivo alterado, nenhum teste executado. Identidade Git do hash e resultados de produção [nao verificado]. [nao verificado]

## 19/12 09:51 · sessao 5c231a56edc3 · - · - · origem=Ronald (tmux)

### Entradas remanescentes

| Entrada | Público e situação |
|---|---|
| Meu Atendimento, nova solicitação (`app/templates/chamados/meu_atendimento.html:48`) | Colaborador, com flag da empresa ligada. Ativa. |
| Meu Atendimento, aba Pendências vazia (`app/templates/chamados/meu_atendimento.html:122`) | Colaborador, com flag ligada e nenhuma pendência visível. Ativa. |
| Meu Atendimento, aba Solicitações vazia (`app/templates/chamados/meu_atendimento.html:139`) | Colaborador, com flag ligada e nenhuma solicitação. Ativa. |
| Lista parcial sem tickets (`app/templates/chamados/partials/tabela_chamados.html:64`) | Qualquer usuário autenticado. Endpoint ativo (`app/chamados/urls.py:14`, `app/chamados/views.py:345–373`). Chamador habitual [nao verificado]. |
| Central de Atendimento (`app/templates/chamados/painel_gestao.html:17`) | Gestão, conforme `app/chamados/views.py:38–41,756–760`. |
| Dashboard2, Justificar Ausência (`app/templates/core/dashboard2.html:137`) | Ramo não staff do dashboard de gestão. Colaborador comum recebe dashboard v2 (`app/core/views.py:224–227,269–270`). |
| Painel de justificativa sem chamado vinculado (`app/templates/ponto/partials/painel_justificativa.html:104`) | Usuário com `ver_justificativas`, tela de gestão (`app/ponto/views.py:1650–1656,1684–1687`). |
| Bater Ponto, justificar saída esquecida (`app/templates/ponto/bater_ponto.html:167,197`) | Template legado. A view atual seleciona triagem ou v2 (`app/ponto/views.py:244–253,348–376`). |
| Formulário de justificativa vazio (`app/templates/ponto/justificativa_form.html:21`) | Colaborador, sem turno oferecido nem dia de cobrança. Ativo e previsto no teste `app/ponto/tests/test_envio_justificativa_unico.py:501–505`. |
| Redirecionamento de Justificar (`app/ponto/views.py:1587`) | Colaborador sem dia de cobrança elegível e sem justificativa pendente. Ativo pelos ícones dos dashboards (`app/templates/core/dashboard_colaborador.html:97`, `dashboard_colaborador_v2.html:82`). |

As três entradas do Meu Atendimento dependem da flag por empresa, desligada por padrão (`app/chamados/views.py:650–677`, `app/chamados/services/solicitacoes_no_app.py:1–19`). Configuração efetiva [nao verificado]. O recorte das pendências admite chamados vivos fora da lista (`app/chamados/services/janela_colab.py:49–74`).

Os dois fallbacks de Justificar admitem cobrança viva fora dos módulos cobertos ou sem dia canônico (`app/chamados/catalogo/modulos.py:83`, `app/ponto/services/justificativa.py:16–44`). Uma cobrança coberta com dia válido conduz ao formulário próprio.

O formulário livre continua acessível diretamente a usuários autenticados, exigindo vínculo com colaborador no POST (`app/config/urls.py:28`, `app/chamados/urls.py:11`, `app/chamados/views.py:146–219`).

**Persistência.** A entrada de navegação não é gravada. O POST transmite módulo, assunto, descrição e classificação, e cria um chamado novo (`app/templates/chamados/form_abertura.html:19–23,76,83,114`, `app/chamados/views.py:168–207`, `app/chamados/services/abertura.py:47–65`). A trilha registra nascimento, módulo e via `criar` (`app/chamados/models.py:1197,1319–1322`). A atribuição dos 579/405 casos a entradas específicas permanece [nao verificado].

Qualquer entrada acessível que termine em POST próprio válido de módulo `chamados` pode continuar produzindo chamado solto com cobrança viva (`app/chamados/services/abertura.py:47–65`, `app/chamados/models.py:1156–1196`, `app/chamados/catalogo/modulos.py:149–150`). A MSG-0 cobre a justificativa formal. A porta única do servidor pertence à MSG-1 (`app/docs/BACKLOG.md:2693–2694`). A meta agregada de novos casos perto de zero depende dessa etapa, e a taxa pós-pouso permanece [nao verificado].

## 19/12 09:49 · sessao be2cd17538ac · - · - · origem=Ronald (tmux)

**Conferência do aval x₁**

| Item | Veredito | Amparo |
|---|---|---|
| Sonda antes da c18, com definição original | Verde na autorização, vermelho na comprovação da equivalência | CLAUDE.md:29-32; app/docs/LEIS.md:61-62 |
| CASO-DE-ORIGEM como portão | Verde | app/docs/CORTES.md:728; app/docs/PROMPTS.md:3988; app/docs/LEIS.md:547; CLAUDE.md:162-165 |
| Medição semanal após pouso | Verde, como acompanhamento do resultado | app/docs/LEIS.md:159 |
| Retorno ao chat caso demonstrada queda | Verde | CLAUDE.md:31-32,225-226 | [nao verificado]
| Preservar c17, sem script ou juiz novo | Verde | CLAUDE.md:33-34,70-72,216-218; app/docs/CORTES.md:728 |
| Respeitar contrato MSG-0 | Verde | app/docs/PROMPTS.md:2105; app/docs/BACKLOG.md:2693-2694 |
| Corrigir ponteiro | Verde na autorização, vermelho no registro atual | app/docs/BACKLOG.md:2693; app/docs/PROMPTS.md:2105 |
| Seguir fila, PAREI só em lei ou ! | Verde | CLAUDE.md:193-203,231-232 | [nao verificado]

O corte CASO-DE-ORIGEM consta como obra em construção, embora sua regra já esteja registrada. A frase específica ainda está ausente da LEI-AKITA 13 nesta cópia. app/docs/CORTES.md:343,728; CLAUDE.md:39-45.

**Linha de base**, conforme x₂ [nao verificado fora do anexo]:

| Universo | Até 11/11 | Hoje | ULT4, da mais antiga à recente |
|---|---:|---:|---|
| Portal, turno vivo, sem filtro de ponto | 343/579 | 405/664 | 5/8, 10/14, 13/20, 17/20 |
| Portal, turno vivo, fala de ponto | 306/514 | 368/592 | 5/7, 10/13, 13/18, 17/19 |

O histórico registrado é 339/579 (app/docs/BACKLOG.md:2693). Nenhuma variante reproduz esse valor. Ambas apresentam crescimento dos casos acumulados e da proporção. A identidade do predicado original, a janela de 30 dias, a execução antes da c18 e o corpo da sonda permanecem [nao verificado]. A comprovação da condição exige equivalência literal, conforme CLAUDE.md:29-32.

O ponteiro atual aparece em ambos os documentos. `app/docs/PROMPTS.md:2105` contém o registro resumido do aval de novembro e pode ser referenciado pelo BACKLOG. O literal integral e a existência do log em produção permanecem [nao verificado].

## 19/12 09:49 · sessao d1ae430c8124 · - · - · origem=Ronald (tmux)

## Caso literal

| Porta | Arquivo:linha | Ligação | Prova gravada |
|---|---|---|---|
| App | `app/api/urls.py:84`, `app/api/views.py:1938` | Dia informado | `app/ponto/tests/test_envio_justificativa_unico.py:284-304`, `:386-431` |
| Web por dia | `app/ponto/views.py:1620-1642`, `app/templates/ponto/justificativa_form.html:34-36` | Dia selecionado | `app/ponto/tests/test_envio_justificativa_unico.py:386-431`, `:492-499` |
| Web por entrada | `app/ponto/views.py:1639-1642`, `app/templates/ponto/justificativa_form.html:31-32` | Dia canônico da entrada | `app/ponto/tests/test_envio_justificativa_unico.py:209-226`, `:386-431` |

As três variantes estão presentes no R13, que confere texto persistido, origem encerrada conservada, cobrança viva apontando para a J, uma única J e igualdade dos IDs de todos os chamados antes e depois do envio (`app/ponto/tests/test_envio_justificativa_unico.py:368-431`). Execução [nao verificado].

O serviço seleciona cobranças vivas do mesmo colaborador pelo dia do fato, cria envelope somente na ausência de cobrança e desfaz o ato se o apontamento falhar (`app/ponto/services/justificativa.py:16-40`, `:75-123`, `:137-183`).

Os dois ícones Justificar também são cobertos (`app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`). R11 verifica os links renderizados e R10 verifica o formulário e o envio (`app/ponto/tests/test_envio_justificativa_unico.py:492-526`).

**Lacuna de percurso integral dos ícones:** renderizar cada dashboard com cobrança viva, seguir o link Justificar, selecionar opção oferecida, enviar e conferir texto, ligação persistida e igualdade do conjunto de IDs dos chamados. O R11 atual termina na conferência do link (`app/ponto/tests/test_envio_justificativa_unico.py:518-526`).

O GET da API oferece turnos abertos dos últimos 30 dias (`app/api/views.py:1946-1965`, `:1979-1982`). O contrato x3 cobre a gravação pelo POST. A disponibilidade das opções no cliente nativo em produção permanece [nao verificado].

## 19/12 09:44 · sessao 148fc6d1dc6a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: medir F7c e fechar o recorte f15 | onde: app/ponto/motor_calculo_v2.py:3107

São três regressões financeiras demonstradas e uma entrega faltante do aval MARCA-SEM-TRILHA. F7c é herança, com alcance ainda [nao verificado]. `CLAUDE.md:158-168`, `app/ponto/juiz_batida.py:707-725`.

## 1. Conferência da medida e decisão do LAÇO

A sonda alcançou os 698, 654 e 603 colaboradores das três competências. Não houve falta de apuração nem de contrafactual nos casos selecionados. Isso comprova a cobertura do universo pelos **predicados da sonda**, cuja abrangência tem as limitações abaixo. `x_2_alcance.txt:4-27` (anexo fornecido).

| Caso | Comp. 10 | Comp. 11 | Comp. 12 | Destino pelo LAÇO |
|---|---:|---:|---:|---|
| B1 | 0 | 0 | 0 | Lista ao DP, atualmente vazia |
| B2 | 0 | 0 | 0 | Lista ao DP, atualmente vazia |
| B3 | 0 | 7 colabs, 9 dias, 15,282 min | 1 colab, 1 dia, 0,135 min | Aviso na liquidação do oráculo |

`x_2_alcance.txt:4-27`, `app/docs/CORTES.md:717`, `app/docs/PROMPTS.md:3766`.

Nenhum candidato medido pertence a competência entregue. Dinheiro efetivamente exportado errado [nao verificado].

**O PRINCIPIO prevalece sobre o LAÇO.** A redução por incidência pequena permite encaminhar heranças ao DP ou a aviso. As regressões criadas pela volta continuam bloqueando o pouso. `CLAUDE.md:158-168,233-238`. [nao verificado]

### B1 — Medida válida para o contraexemplo, com cobertura restrita

A sonda captura a perda quando há parcelas pagas e creditadas, dobra e, simultaneamente, HE100 e déficit positivos nos créditos. Deixa de fora créditos com déficit destinado a outra parcela e o Comercial, que não passa pela mesma reapuração. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3113`.

- **Regressão criada:** HE100 feriado passa de 300 na main para 255 na f14, quando o devido é 345. A contribuição creditada calculada desaparece na publicação. `app/ponto/motor_calculo_v2.py:2045-2055,3107-3124`.
- **Cura mínima escolhida:** transportar para o portador a contribuição financeira já calculada, incluindo HE e split noturno. O gabarito fica T390, I45, HE100345 e HE100 noturna90. Isso cumpre a recomposição da parte fechada aprovada em x_5. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
- A alternativa de redução é conservar integralmente a composição financeira da main pela classe existente, preservando HE300 e I0, encaminhando o devido ao DP. `app/ponto/juiz_batida.py:225-230,1102-1139`.

### B2 — Medida válida da HE recuperável, impacto geral incompleto

O contrafactual altera somente o insumo do limite da HE, para dia com período único fechado, duração determinada, desconto positivo, déficit zero e previsto bruto identificado. Não mede todos os efeitos da alteração do previsto. `app/ponto/motor_calculo_v2.py:2057-2094,3827-3845`.

| Competência | Expostos ao previsto bruto | Dias | Minutos nominais |
|---|---:|---:|---:|
| 10 | 141 | 1.670 | 100.200 |
| 11 | 149 | 1.751 | 105.060 |
| 12 | 144 | 1.516 | 90.960 |

`x_2_alcance.txt:7,15,23`.

Esses minutos representam a exposição ao previsto bruto. O efeito sobre grade, faltas, abonos, banco e pontualidade permanece [nao verificado].

- **Regressão criada:** HE50 passa de 60 para zero. O produtor conserva previsto540 enquanto a obra reduz trabalhado de 600 para 540. `app/escala/utils.py:2391-2395,2470-2480`, `app/ponto/motor_calculo_v2.py:2153-2176`.
- A conservação integral devolveria T600/I60/HE60. Porém, para a duração não batida, o aval MARCA e a L-032 exigem o desconto. `app/ponto/juiz_batida.py:758-784`, `app/docs/LEIS.md:82`, x_5.
- **Cura mínima escolhida:** corrigir a duração na fonte existente do previsto, com seu intervalo descontado correspondente, migrando os leitores da grade e do Comercial. Medir o alcance desse delta antes do pouso. `app/escala/utils.py:1744-1785,2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`.

O zero da HE recuperável dispensa uma obra adicional para esse resíduo. A incompatibilidade introduzida pela f14 precisa ser eliminada. `CLAUDE.md:158-168`, `app/docs/CORTES.md:717`.

### B3 — Medida válida do split divergente

Mede a diferença positiva entre motor e oráculo com HE100 feriado igual, pausa batida, déficit dentro da antiga tolerância e régua noturna estrita. Outros splits e déficits maiores estão [nao verificado]. `app/ponto/calculador/regras.py:938-955`.

- **Regressão criada:** main publica 362 minutos noturnos, f14 motor mantém 362, mas o oráculo passa a 360. Essa rubrica chega à versão paralela lavrada. `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/services/dia_pago.py:353-365`.
- **Cura mínima escolhida:** a projeção existente de `rubricas_por_dia` consome o split final já calculado pelo escritor da dobra, como faz com a composição aberta. Gabarito I2/T482/HE100480/noturna362. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/motor_calculo_v2.py:2039-2055`.
- Os resíduos históricos seguem como aviso na aposentadoria do oráculo, cujo pouso próprio já foi determinado. `app/docs/PROMPTS.md:3766`.

A comparação direta executada contra a main permanece [nao verificado]. As três regressões acima são demonstradas pela referência reconstruída em x_1 e pelo código da cópia.

## 2. F7c — Herança no ponto único

A reprodução está preservada na f14.

1. Presença 07h–13h corresponde a 360 minutos.
2. Pausa reconhecida de 60 minutos.
3. `_valorar_pausa` encontra família 12x36, bruto `<= 360` e desconto positivo, retornando `EFEITO_RESERVADO_FATIA_1`.
4. `_valoracao_intervalo_main` exige bruto `> 360` para descontar, logo devolve desconto zero.
5. `_consumir_intervalo` entrega 360 ao escritor de trabalhado.

`app/ponto/juiz_batida.py:285-307,758-784`, `app/ponto/motor_calculo_v2.py:2254-2273,3325-3334`.

**Pela regra, T300 e I0.** O teste F7c registra a mesma herança para 330 minutos de presença e 60 de pausa, com gabarito270. O diff x_4 confirma a origem histórica do portão de 360 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110`.

Cabe no ponto único existente, `_valorar_pausa`. A eventual cura aproveita o desconto já calculado do gozo comprovado. A fronteira de quatro horas para duração **não batida** continua regida pelo corte específico. `app/ponto/juiz_batida.py:285-324`, `app/docs/CORTES.md:719`.

A decisão de incluir essa cura depende da sonda do item 5.

## 3. INTERVALO-MARCA-SEM-TRILHA

**Já feito na f14:** `_pausa_duracao` carrega a marca e inicia déficit zero. `_valorar_duracao_b1` desconta o nominal acima de quatro horas, primeiro da base e do diurno. Em decisão determinada sem batidas internas, isso vale inclusive com marca verdadeira. `app/ponto/juiz_batida.py:255-273,825-831`.

**Falta a pergunta.** `_periodos_da_ata` identifica faltas de pontas fixas, mas dispensa expressamente perguntas no modo duração. `_decisao_intervalo_motor` encaminha esse modo à geometria. `app/ponto/juiz_batida.py:707-725,967-979`.

O caminho de emissão existente é:

- Cartório, `FURO_PARCIAL` e `_marcos_do_furo_parcial`, chamando `emissor._abrir_chamado`. `app/ponto/services/cartorio.py:2120-2156,2261-2324`.
- Fábrica `criar_disputa_a_partir_de_chamados_orfaos`, `_complementar_marcos_faltantes` e `_criar_pergunta_se_couber`. `app/ponto/management/commands/detectar_ausencias.py:808-830`, `app/chamados/services/disputa_emissao.py:901-992`.
- Porta `PerguntaDisputa.abrir`, com identidade pelo colaborador, motivo e dia julgado. `app/chamados/models.py:3424-3440`.

A f15 precisa fazer esses leitores consumirem a falta de batida declarada pelo juiz, mesmo sem hora nominal. Os leitores atuais exigem marco com hora, mas a porta da pergunta e os textos de `intervalo_saida` e `intervalo_volta` permitem solicitar o horário ao colaborador. `app/chamados/services/declaracao_texto.py:87-144`, `app/chamados/models.py:4587-4601`.

Uma ponta conserva a resposta histórica. `app/ponto/juiz_batida.py:294-320,484-504,805-821`.

Pelo aval x_5, após o pouso, a Pauta DP deve conter escala, colaboradores, dias e horas por competência, perguntando se essas escalas recebem hoje a indenização no Domínio. Os quantitativos específicos dessa classe estão [nao verificado]. [nao verificado]

## 4. Contrato reduzido da f15 — 13 linhas

1. `ponto/juiz_batida.py::periodos_do_dia` permanece juiz da pausa, com `intervalo_cadastrado` como fonte do nominal. `app/core/juizes.py:1220-1221`, `app/ponto/juiz_batida.py:136`.
2. `motor_calculo_v2.py::_consumir_intervalo` consome a resposta única; conservar main em L-084, uma ponta, famílias fora do escopo e falta de autoridade, sem default, data civil ou guarda nova. `app/ponto/juiz_batida.py:862-979`.
3. B1, publicar integralmente a HE da composição já julgada pelo escritor da dobra; manter a régua histórica de HE por par. `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
4. B2, casar `escala/utils.py::minutos_previstos_do_dia` e `intervalo_declarado_do_dia` para duração, migrando grade e limite do Comercial. `app/escala/utils.py:1744-1785,2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`.
5. B3, `calculador/alimentacao.py::rubricas_por_dia` lê o split final da dobra existente. `app/ponto/calculador/alimentacao.py:729-741`.
6. MARCA, juiz declara falta de batida sem fabricar horário; cartório e fábrica existentes emitem pelas portas atuais. `app/ponto/services/cartorio.py:2261-2324`, `app/chamados/services/disputa_emissao.py:901-992`.
7. F7c, incluir a retirada do gozo comprovado conforme a medida do item 5; se reduzida, manter main e lista ao DP. `app/ponto/juiz_batida.py:300-307`, `app/docs/CORTES.md:717`.
8. RED B1, cadastro17–23h45, pausa19–20, dobra, E17/S22/E22h15/E23h45 → T390/I45/HE100345/noturna90. `app/docs/LEIS.md:154`, `app/ponto/motor_calculo_v2.py:782-819`.
9. RED B2/MARCA, cadastro07–16 duração60, ambas flags, E07/S17 → P480/T540/I0/HE50 60; E07/S16 → T480/I0; marca verdadeira gera perguntas; E07/S11 → T240/I0. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`.
10. RED B3, cadastro22–07 pausa01–02, dobra estrita, E22/S01/E01h58/S07 → T482/I2/HE100480/noturna362 em ambas flags e leitores. `app/docs/LEIS.md:80,85`, `app/docs/PROMPTS.md:2956`.
11. RED F7c, condicional, 12x36 cadastro07–19 pausa11–12, E07/S11/E12/S13 → T300/I0; controles de uma ponta, janela autorizada, duas pausas e jornada aberta. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210-217,425-468`.
12. Mutantes obrigatórios de perda da HE creditada, previsto bruto, reconstrução do split, tolerância na intra, flag sem trilha, pergunta omitida/duplicada, horário inventado, contador duplicado e, se F7c entrar, portão360. `CLAUDE.md:172-174`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.
13. DIFF sombra 10–12 por rubrica e dono, lista DP dos afetados e pendentes, aviso B3, inteira e opus final, sob as quatro invariantes do `!`; gravado e exportadas intocados. `app/docs/PROMPTS.md:3700-3704`, `app/docs/CORTES.md:767`.

**Arquivos do contrato modificados pela main desde a base da f14:** [nao verificado]. A cópia não contém repositório Git acessível para essa comparação.

## 5. Sonda Django somente leitura — F7c

Três passagens pelo fechamento real. A primeira mede a f14, a segunda altera em memória somente a resposta financeira da classe reservada F7c, a terceira mede também o alcance potencial da retirada do gozo nas demais classes conservadas. Usa os segmentos reconhecidos pela autoridade existente, sem fabricar uma pausa. `app/ponto/juiz_batida.py:758-784`, `app/ponto/turnos.py:485-529`.

Portas conferidas em `app/ponto/services/fechamento.py:648-675,1222-1226`, `app/ponto/juiz_batida.py:1102-1139`, `app/folha/export.py:668-704`. Execução [nao verificado].

```python
from collections import defaultdict
import logging
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto import juiz_batida as j
from ponto.motor_calculo_v2 import MotorBase
from ponto.calculador import regras
from ponto.services import fechamento as f

orig_j = j.periodos_do_dia
orig_p = regras.particionar_ft
EPS = 1e-7
logging.disable(logging.CRITICAL)


def julgar(*args, **kw):
    resp = orig_j(*args, **kw)
    ctx = kw.get('contexto_intervalo') or {}
    d = resp.get('decisao_intervalo') or {}
    v = d.get('valoracao')

    if fase == 0 or ctx.get('familia') != '12x36' or not v:
        return resp

    if fase == 1 and d['classe'] != 'EFEITO_RESERVADO_FATIA_1':
        return resp

    e, s, s_he, bruto, _, _ = j._medidas_intervalo(ctx)
    if not 0 < bruto <= 360 or v['desconto'] or not v['segmentos']:
        return resp

    gozo = MotorBase._intra_real(v['segmentos'])
    base = MotorBase._intra_real(
        MotorBase._intervalos_na_janela(e, s_he, v['segmentos'])
    )

    return dict(
        resp,
        decisao_intervalo=dict(
            d,
            valoracao=dict(v, desconto=gozo, desconto_base=base),
        ),
    )


def particao(c, resultado, contexto, cache, **vigencia):
    ft = orig_p(c, resultado, contexto, cache, **vigencia)
    empresas[c.pk] = c.empresa_id
    vistos[fase].add(c.pk)

    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada[id(p)]
        totais[fase][c.pk, dia] += p.minutos_trabalhados or 0

    return ft


def contar(mes, rotulo, medidas):
    ids = sorted({cid for cid, _ in medidas})
    print(
        mes, rotulo,
        'colabs', len(ids),
        'dias', len(medidas),
        'min', round(sum(medidas.values()), 3),
        'ids', ids,
    )


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    for mes in (10, 11, 12):
        universo = set(
            f.universo_da_competencia(mes, 2026)
            .values_list('pk', flat=True)
        )
        empresas = {}
        vistos = [set() for _ in range(3)]
        totais = [defaultdict(float) for _ in range(3)]

        with (
            patch.object(j, 'periodos_do_dia', julgar),
            patch.object(regras, 'particionar_ft', particao),
        ):
            for fase in range(3):
                f.recalcular_fechamento_mes(
                    mes, 2026,
                    somente_leitura=True,
                    lavrar_dias_pagos=False,
                    calcular_devido=True,
                    propagar_falha=True,
                    agora=agora,
                )

        entregues = {
            eid for eid in set(empresas.values())
            if competencia_entregue(eid, mes, 2026)
        }

        for rotulo, x, y in (
            ('F7c_reserva', 0, 1),
            ('outras_classes', 1, 2),
            ('F7c_total_potencial', 0, 2),
        ):
            antes, depois = totais[x], totais[y]
            comuns = antes.keys() & depois.keys()

            delta = {
                k: antes[k] - depois[k]
                for k in comuns
                if antes[k] - depois[k] > EPS
            }
            exp = {
                k: v for k, v in delta.items()
                if empresas[k[0]] in entregues
            }
            aumentou = {
                k: depois[k] - antes[k]
                for k in comuns
                if depois[k] - antes[k] > EPS
            }
            sem_contra = antes.keys() ^ depois.keys()

            contar(mes, rotulo, delta)
            contar(mes, rotulo + '_entregues', exp)
            contar(mes, rotulo + '_aumentou', aumentou)

            print(
                mes, rotulo, 'sem_contra', len(sem_contra),
                'ids', sorted({cid for cid, _ in sem_contra}),
            )

        faltantes = universo - set.intersection(*vistos)
        print(
            mes, 'universo', len(universo),
            'sem_apuracao', len(faltantes),
            'ids', sorted(faltantes),
        )
```

**Decisão após a medida**

- Menos de 10 colaboradores por competência e nenhum dinheiro exportado errado → herança F7c em lista ao DP, conservando main nessa fatia.
- A partir de 10 colaboradores ou dinheiro exportado errado → segue o rito de cura em `_valorar_pausa`, limitada aos casos com gozo comprovado, cadastro suficiente e déficit resolvido pela regra.
- `outras_classes` indica exposição adicional. Cada pendência conserva sua autoridade e exige conferência antes de qualquer inclusão na cura.

`app/docs/CORTES.md:717,767`, `CLAUDE.md:233-238`, `app/ponto/juiz_batida.py:285-324`.

A sonda mede minutos trabalhados publicados pelo motor. O valor financeiro correspondente e a diferença efetivamente exportada permanecem [nao verificado]. [nao verificado]

## Perguntas de lei

**perguntas de lei: 0**

| Candidata lida | Resposta encontrada |
|---|---|
| L-024 e L-032 | Fonte única do previsto e desconto da pausa cadastrada. `app/docs/LEIS.md:75,82` |
| L-031 e complemento | Déficit exato da pausa batida, independentemente da flag. `app/docs/LEIS.md:79-81` |
| MARCA-SEM-TRILHA | Desconto, indenização zero, pergunta e conservação de uma ponta. x_5, `app/docs/PROMPTS.md:38,2901` |
| L-035, L-085 e L-086 | Régua noturna, dia da jornada e condição da dobra. `app/docs/LEIS.md:85,119-120` |
| FERIADO-C1-LEIS-2511 e L-131 | Retirada prioritária do diurno e destinatário do déficit. `app/docs/PROMPTS.md:2956`, `app/docs/LEIS.md:154` |
| INTERVALO-TURNO-CURTO | Fronteira de quatro horas para duração não batida. `app/docs/CORTES.md:719` |
| L-099, L-110 e L-114 | Destinação dos resíduos, gabaritos pela regra e distinção entre impacto e certificado. `app/docs/LEIS.md:124,138,159` |

Resta decisão técnica condicionada à medida de F7c e à eliminação das três regressões. `CLAUDE.md:158-168`, `app/docs/CORTES.md:717`.

_4945 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
